# 19 · Android Platform Internals

> Every other chapter in this guide describes an API. This one describes **the machine that API is a façade over**: the kernel, `init`, Zygote, Binder, ART, the memory manager, the frame pipeline, the input stack, storage encryption, power policy, and the package manager. Read it once and the "why" in every other chapter stops being folklore — a `Bundle` size limit, a 5-second ANR, a cold start, a mid-scroll GC pause and a killed background process all turn out to be the same handful of mechanisms seen from different angles.

**In this chapter:** [The Android stack](#the-android-stack) · [Boot & process creation](#boot--process-creation) · [system_server](#system_server--the-framework-services) · [Binder](#binder) · [ART: dex & compilation](#art-dex--compilation) · [ART memory & GC](#art-memory--garbage-collection) · [OS-side memory](#os-side-memory-management) · [Rendering](#the-rendering-pipeline) · [Input](#input-dispatch) · [Looper at OS level](#handler-looper--messagequeue-at-the-os-level) · [Storage](#storage--filesystem) · [Power](#power-management) · [Security](#security-enforcement) · [Packages & install](#package-management--install) · [Explore it yourself](#how-to-explore-this-yourself) · [Precise definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Best practices](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine an Android device as a **high-security airport**. Every app runs inside its own sealed terminal gate (a Linux process with a dedicated UID and SELinux label) and cannot walk into another gate's back office. **`Zygote`** is the pre-stocked master kitchen that clones new gates in milliseconds by sharing read-only blueprints (`copy-on-write` memory). **`system_server`** is Air Traffic Control — the central tower that decides which plane gets the runway (`ActivityTaskManagerService`), who has security clearance (`PackageManagerService`), and which gate receives passenger luggage (`InputManagerService`). **`Binder`** is the pneumatic tube network connecting every gate to the control tower: every capsule is stamped with an unforgeable badge ID by the kernel, copied exactly once into a fixed 1 MiB receiving bin, and handled by a worker pool on the other side.

If you are reading this chapter for the first time, anchor on these five questions before diving into the subsystem sections:

| Everyday symptom you have seen | Which OS subsystem actually caused it | Where to jump in this chapter |
|---|---|---|
| `TransactionTooLargeException` on rotation or navigation | Your `Bundle` + in-flight IPC exceeded the process's shared **1 MiB minus 2 pages** `/dev/binder` `mmap` arena | [Binder](#binder) |
| 5-second ANR even though your Kotlin code only called a one-line SDK getter | That SDK getter was a synchronous `BinderProxy.transact()` waiting on a contended lock inside `system_server` | [system_server](#system_server--the-framework-services) |
| App restarted from scratch in the background with zero Crashlytics report | `ActivityManagerService` raised your `oom_score_adj` to `900+` (cached), and `lmkd` sent `SIGKILL` under PSI memory stall | [OS-side memory](#os-side-memory-management) |
| Dropped frames (`jank`) while scrolling even though the main thread took 2 ms | `RenderThread`, GPU shader work, or `SurfaceFlinger` BufferQueue back-pressure missed the VSYNC deadline | [Rendering](#the-rendering-pipeline) |
| First launch after install feels sluggish, then speeds up over a few days | ART started in interpreter/JIT mode and `artd` later compiled hot methods using profile-guided AOT or Baseline Profiles | [ART: dex & compilation](#art-dex--compilation) |

| Honesty tag | Meaning in this chapter |
|---|---|
| ✅ Canonical | Documented in AOSP or developer.android.com. |
| 🟡 Approximate | Device-, kernel-, OEM- or ART-module-dependent. Verify on your fleet. |
| 🔵 Historical | Dalvik, `sdcardfs`, the paranoid-network patch, legacy MultiDex. |
| 🔴 Anti-pattern | Multi-megabyte `Bundle`s, hidden APIs, raw shared paths, per-frame IPC. |

Four platform constraints explain almost every design decision below. Keep them in view:

| Constraint | Mechanism it forced |
|---|---|
| RAM is small and conventional disk swap is avoided | Zygote copy-on-write sharing, PSS accounting, `lmkd`, zram (with optional device-configured writeback), the cached-app freezer |
| Frames have a hard deadline | `Choreographer` + display deadlines, RenderThread, buffered `BufferQueue`s, synchronous Binder priority inheritance |
| Every app is mutually untrusted | per-app UID, SELinux domains, per-call Binder identity, FBE, verified boot |
| The device must survive a day on battery | suspend/resume, kernel wakeup sources, Doze, standby buckets, device-specific heterogeneous-CPU policy, thermal throttling |

---

## The Android stack

🟢 **Do this:** when a symptom does not make sense at the SDK layer, name the layer it actually lives in before you start guessing.

### 1 · In one line
Android is a Linux kernel with a mobile-specific contract bolted on — **Binder** for IPC, **ashmem/memfd** for shared memory, **`lmkd`** for memory policy, **wakelocks** for suspend policy, per-UID network gating, and **`logd`** — with ART, `system_server` and per-UID app processes stacked on top.

### 2 · The problem it solves
Desktop Linux assumes a multi-user machine with conventional swap, general-purpose IPC, and a user who can be asked to close programs. A phone instead runs mutually untrusted apps under distinct identities, must suspend aggressively, and cannot rely on a user to manage resident processes. POSIX sockets can expose peer credentials, but they do not provide Binder's integrated per-transaction identity, object capabilities, death notification, framework-aware memory policy, or Android's power controls. Android added those mechanisms because a generic desktop policy was not enough for a phone.

### 3 · Why it was designed this way
The trade-off is **policy placement**. Android pushes mechanism into the kernel (Binder driver, cgroups, SELinux, wakeup sources) but keeps *policy* in userspace where it can know about apps: `lmkd` decides who dies, `system_server` decides what "foreground" means, `netd` decides which UID may open a socket. That split is what allows the policy half to be updated — through Project Treble (vendor/system separation) and Mainline/APEX modules — without shipping a new kernel. It is also why **ART itself is an updatable module** (`com.android.art`) since Android 12: runtime behaviour can change on a device whose platform version never moved.

### 4 · 🏗️ How it works internally

| Layer | What lives there | Android-specific detail |
|---|---|---|
| Kernel | scheduler, cgroups/cpusets, page cache, SELinux, drivers | `/dev/binder` driver (upstreamed into mainline Linux), memfd (replaced `/dev/ashmem`, deprecated in Android 11), wakeup sources, PSI, eBPF per-UID network gating |
| HAL / vendor | camera, audio, sensors, graphics, radio | HIDL 🔵 (Treble, Android 8) is increasingly superseded by **stable AIDL for HALs**; the Binder domain is interface-dependent (`/dev/binder`, `/dev/hwbinder`, or vendor Binder) |
| Native daemons | `init`, `ueventd`, `servicemanager`, `vold`, `netd`, `installd`, `artd`, `logd`, `lmkd`, `statsd`, `surfaceflinger` | privileged, each with its own SELinux domain; they own the resources `system_server` brokers |
| Runtime | ART: interpreter, JIT, `dex2oat`, GC, JNI | shipped as an APEX/Mainline module and independently updatable on supported devices |
| Framework | `system_server` hosting many framework services | the policy decision point for activities, windows, packages, power, input |
| Apps | ordinary app processes, usually one default process per package, forked from a Zygote | `ActivityThread` + main `Looper` + a Binder thread pool; many SDK managers are proxies |

Two additions deserve naming because they show up in app-visible symptoms:

- **`logd`** — logging became a userspace daemon in Android 5.0 (previously a kernel `/dev/log` driver). Its buffers are finite and pruning policy is implementation-dependent; heavy logging can shorten retained history.
- **Per-UID network gating** — the original "paranoid networking" kernel patch 🔵 refused `socket()` unless the process belonged to the `inet` GID. Modern devices express the same rule as eBPF programs installed by `netd`, which is how data saver, Doze network restrictions and per-app firewalling are enforced without app cooperation.

```mermaid
flowchart TB
K["Linux kernel<br/>sched · cgroups · SELinux · binder driver · memfd · PSI · wakeup sources"]
H["HAL / vendor processes (AIDL HALs)"]
N["Native daemons<br/>init · servicemanager · netd · installd · artd · logd · lmkd · surfaceflinger"]
A["ART (APEX, updatable)"]
F["system_server — framework services"]
P["App process (UID 10xxx)"]
K --> H
K --> N
K --> F
K --> P
A --> F
A --> P
P -. "Binder transactions" .-> F
F -. "Binder / HAL IPC" .-> H
F -. "Binder / native IPC" .-> N
P -. "buffers + vsync/input channels" .-> N
```

### 5 · Example
```kotlin
// Four facts, four different layers of the stack — useful in a bug report because each
// one narrows the search to a different owner.
fun platformFingerprint(context: Context): String {
    val kernel = System.getProperty("os.version")            // kernel release, e.g. 6.6.x
    val platform = "${Build.VERSION.RELEASE}/API ${Build.VERSION.SDK_INT}"
    val abi = Build.SUPPORTED_ABIS.first()                   // primary ABI decides which Zygote forked us
    val uid = Process.myUid()                                // per-app UID assigned by PackageManagerService
    // PackageManager's feature state originates in PMS, though client-side caching may apply.
    val vulkan = context.packageManager
        .hasSystemFeature(PackageManager.FEATURE_VULKAN_HARDWARE_VERSION)

    return "platform=$platform kernel=$kernel abi=$abi uid=$uid vulkan=$vulkan"
}
```

### 6 · ⚠️ Caveats & gotchas
- AOSP is the *reference*, not the device. OEM kernels, memory managers and power daemons diverge, and several of the most aggressive background-killing behaviours exist only downstream.
- `/proc` is largely closed to apps since Android 9–10: you can read your own process, not other apps'. Code that scraped `/proc` for a process list silently returns just itself.
- **Non-SDK interface restrictions** (Android 9+) block reflection into `frameworks/base` internals. Everything in this chapter is for *reasoning and diagnosis*; almost none of it is a supported app API.
- A Mainline module update can change runtime behaviour on a device that never took a platform upgrade — so "Android 15 behaves like X" is a weaker statement than it used to be.

### 7 · 🧠 Misconceptions
- *"Android is just Java on Linux."* The Java-visible API is a thin skin; the interesting behaviour lives in the Binder driver, `system_server`, ART and SurfaceFlinger.
- *"The kernel is stock Linux."* It carries Binder, wakeup sources, and a large vendor patch set; app-visible behaviour can depend on kernel version and vendor config.
- *"System apps are ordinary apps with more permissions."* They run in different SELinux domains (`platform_app`, `priv_app`), may share the platform signature, and can hold permissions with `protectionLevel="signature|privileged"` that no third-party app can obtain.

### 8 · ✅❌ Pros & cons
| ✅ Pros of the layered design | ❌ Costs |
|---|---|
| Kernel-enforced isolation has low marginal overhead and cannot be bypassed by app code | Cross-process layer calls add context switches you cannot see in Java source |
| Treble + Mainline let security and runtime fixes ship without an OEM release | Behaviour becomes a matrix of platform × module × vendor versions |
| Policy in userspace can be app-aware (`lmkd` knows what "foreground" means) | Policy daemons are OEM-customisable, so field behaviour differs from the emulator |
| One process model for apps and system code makes tooling uniform | Debugging crosses four toolchains: `dumpsys`, Perfetto, `logcat`, AOSP source |

### 9 · 🎯 When to use / avoid
| Reason at this layer when… | Do something else when… |
|---|---|
| A symptom contradicts the SDK contract (app "restarted itself", ANR with an idle main thread) | The question is API usage — the SDK reference answers it faster |
| You must explain a device-specific regression to another team | You are tempted to *depend* on internals: use the public API and cross-link [18 · Security & Privacy](18-security-and-privacy.md) instead |
| You are choosing between architectures whose costs are IPC, memory or process count | A profiler measurement would settle it — measure first, theorise second |
| Writing a diagnostic that ships to a small internal audience | Shipping reflection into hidden APIs to production 🔴 |

### 10 · 🔍 How to observe it
- `adb shell service list` — registered Binder services, including internal/non-SDK ones; presence is not an app API contract.
- `adb shell ps -A -o PID,USER,NAME` — Zygote, `system_server`, daemons and every app process with its UID.
- `adb shell getprop | grep -E "ro.build|dalvik.vm"` — platform build and runtime configuration in one shot.
- Perfetto with the `sched`, `binder_driver`, `gfx`, `am` and `dalvik` categories shows all layers on one timeline.

### 11 · 📚 References
- <https://source.android.com/docs/core/architecture/ipc/binder-overview>
- AOSP *Architecture overview* and *Modular system components* (source.android.com), cited by name.
- Android developer guide, *Non-SDK interfaces* — cited by name; see also [18 · Security & Privacy](18-security-and-privacy.md).

---

## Boot & process creation

🟢 **Do this:** treat "app start" as *specialising a pre-warmed process*, and keep everything that runs before your first frame on a diet.

### 1 · In one line
`init` starts one or more **Zygotes**, which preload framework classes, resources and native libraries once; ordinary app processes are then forked from a Zygote (or taken from its USAP pool), sharing clean pages **copy-on-write**.

### 2 · The problem it solves
Starting a runtime from scratch per app would mean mapping ART, loading and verifying framework classes, decoding framework resources, linking native libraries and building resource tables before app code runs. Repeating that work for every process would add substantial latency and would not share the resulting initialized memory. Users tap an icon and expect a frame.

### 3 · Why it was designed this way
`fork()` without `exec()` is the trick: the child inherits the parent's address space, and Linux marks the shared pages copy-on-write. Everything the Zygote initialised — the ART boot image, preloaded framework classes, preloaded resources, linked native libraries — is *already there* in the child and stays physically shared until someone writes to it. The cost of this design is a hard rule: **the Zygote must fork while effectively single-threaded**, because a forked child inherits locks held by threads that do not exist in the child. ART therefore stops its daemon threads in `ZygoteHooks.preFork()` and restarts them in the child, and the same discipline is why native libraries loaded pre-fork must be fork-safe.

### 4 · 🏗️ How it works internally

| Stage | What happens |
|---|---|
| Bootloader → kernel | Verified boot (AVB) validates the boot chain; kernel mounts partitions and starts `/system/bin/init` as PID 1 |
| `init` | Parses `init.rc` and `/system/etc/init/*.rc`: creates the property service, starts `ueventd`, `servicemanager`, `vold`, `netd`, `logd`, `surfaceflinger`, and the Zygote (`app_process`) via a `service` stanza with a trigger |
| Zygote startup | ART maps its **boot image** as the runtime starts; `ZygoteInit.main` then preloads classes from `preloaded-classes`, framework resources and shared libraries, forks **`system_server`**, and listens on the Zygote socket. Artifact names/locations (`boot.art`/OAT/VDEX) vary by release and ART-module configuration 🟡 |
| Process request | `ActivityManagerService` decides a package needs a process and writes a start request to the Zygote socket |
| Fork or specialise | Without the USAP pool: Zygote `fork()`s and the child specialises. With the pool enabled, `system_server` connects to an already-forked **unspecialised app process (USAP)** and asks it to configure itself |
| Specialisation | Set UID/GID and supplementary GIDs, apply the app's SELinux domain, install the seccomp filter, join cgroups/cpusets, set the process name, close inherited descriptors |
| App bootstrap | `ActivityThread.main()` → `Looper.prepareMainLooper()` → `attach()` → AMS calls back `bindApplication` → **`installContentProviders()`** → `Application.onCreate()` → first component |

**Copy-on-write is the whole budget.** A freshly forked app process shares framework heap and mapped code with the Zygote; those pages count fully in RSS but are divided across sharers in PSS. A write to a preloaded page creates a private copy for that process; it remains unshared while that private page stays mapped.

**USAP** ✅ — the Zygote can keep a pool of pre-forked processes that have done app-independent setup, so a launch avoids a synchronous fork but still performs app-specific specialization. It is configuration-gated (`dalvik.vm.usap_pool_enabled`), so never assume it on a device.

**WebView Zygote** ✅ — a specialised Zygote that preloads WebView code and resources and forks WebView renderer processes. Its clean pages are shared among those renderer processes; it does not make the host apps' own processes share all WebView state.

```mermaid
flowchart TD
I["init (PID 1) parses .rc"] --> Z["Zygote: map boot image,<br/>preload classes + resources + JNI libs"]
Z --> SS["fork → system_server"]
SS --> AMS["AMS: package needs a process"]
AMS --> Q{"USAP pool enabled?"}
Q -- yes --> U["take pre-forked USAP → specialise"]
Q -- no --> FK["Zygote fork() → specialise"]
U --> AT["ActivityThread.main()"]
FK --> AT
AT --> CP["installContentProviders()"] --> APP["Application.onCreate()"] --> C1["first component + first frame"]
Z -. "COW: preloaded pages stay physically shared" .-> AT
```

**What a process start actually costs** is device- and build-dependent. Fork/USAP specialisation is only one part; app dex loading, `ContentProvider` initialization, resource setup, dependency construction, and first inflation or composition commonly dominate. Measure the phases in Perfetto rather than assigning portable millisecond values.

#### Step-by-Step Cold App Launch OS Trace: From Launcher Tap to First Frame

| Step | Process & Thread | System / Runtime Operation | IPC & Memory Boundary | Perfetto Slice / `logcat` Signal to Inspect |
|---:|---|---|---|---|
| **1 · Icon tap** | **Launcher** (`UI thread`) | Touch up resolves shortcut `Intent` and calls `startActivity(intent)` | Synchronous **Binder** call into `system_server` (`IActivityTaskManager.startActivity`) | `Launcher` UI slice → `BinderProxy.transactNative` |
| **2 · Task & process check** | **`system_server`** (`Binder thread` → `ATMS` / `AMS` / `WMS`) | `ActivityTaskManagerService` validates `<activity>` / permissions, creates `ActivityRecord`, tells `WMS` to show the **Starting Window** (splash screen), and sees target UID has no running process | `AMS` writes start command over UNIX domain socket `/dev/socket/zygote64` (or claims a pre-forked **USAP**) | `wm_create_activity`, `am_proc_start` (`events` log); `startProcess` slice in `system_server` |
| **3 · Fork & specialise** | **Zygote64** → **New App Process** (`main` thread) | `fork()` clones Zygote's address space **copy-on-write** (boot image + preloaded framework classes/resources already mapped); child sets UID/GID, SELinux domain, `seccomp` filter, and cgroups | Kernel page tables marked COW; zero `exec()`, zero re-parsing of `boot.art` | `Start proc` slice; `ZygoteConnection` / `usap` specialization |
| **4 · Main looper & attach** | **App Process** (`main` thread) | Invokes `ActivityThread.main()` → `Looper.prepareMainLooper()` → calls `IActivityManager.attachApplication(appThread)` and enters `Looper.loop()` | **Binder** callback registration from app into `AMS`; `AMS` responds asynchronously via `IApplicationThread.bindApplication` | `ActivityThreadMain` → `am_proc_bound` (`events` log) |
| **5 · `bindApplication` & providers** | **App Process** (`main` thread, `H.BIND_APPLICATION`) | Loads app DEX/OAT + Baseline Profile code, constructs `LoadedApk` & `Application`, runs **every declared `ContentProvider.onCreate()`** (including Jetpack Startup / Firebase / WorkManager initialisers), then runs **`Application.onCreate()`** | First app-specific disk I/O + class verification; dirtying Zygote statics splits COW pages into private PSS | `bindApplication` → `providerInit` → `Application.onCreate` slices (the #1 app-caused cold-start bottleneck) |
| **6 · Activity launch** | **App Process** (`main` thread, `ClientTransaction` `LaunchActivityItem`) | `AMS` schedules `LaunchActivityItem` + `ResumeActivityItem`: instantiates `Activity`, attaches `PhoneWindow`, runs `Activity.onCreate()` (`setContent {}` / `setContentView`) → `onStart()` → `onResume()` | Registers window & `InputChannel` with `WindowManagerService` over Binder | `activityStart` / `activityResume` slices |
| **7 · First frame & swap** | **App Process** (`main` → `RenderThread`) → **`surfaceflinger`** | `Choreographer.doFrame()` runs initial composition/measure/layout/draw into `RenderNode` display lists → `syncAndDrawFrame` → `RenderThread` submits GPU work and `queueBuffer()` → `SurfaceFlinger` swaps out splash Starting Window for app buffer | `BufferQueue` acquire fence signalled by GPU; `ActivityTaskManager` logs `Displayed` (`Time To Initial Display` / TTID) | `Choreographer#doFrame` + `DrawFrame` + `wm_on_resume_called` + `ActivityTaskManager: Displayed <pkg>/<activity>: +XXXms` |

### 5 · Example
```kotlin
// Application.onCreate runs once PER APP PROCESS, not once per package. A `:work`,
// `:remote` service or crash-handler process all execute it. Initialising
// analytics/DI/logging blindly in every process is a classic hidden startup cost —
// and it dirties pages that were shared with the Zygote.
class CheckoutApp : Application() {

    override fun onCreate() {
        super.onCreate()

        val processName = getProcessName() // API 28+; this guide targets current Android.
        val isMainProcess = processName == packageName

        // Install process-aware crash reporting wherever you require coverage.
        CrashReporter.install(this, processName)

        if (!isMainProcess) return   // the rest is main-process-only

        // Anything below this line delays the first frame. Keep it measurable.
        Analytics.start(this)
        WorkManagerInitializer.enqueuePeriodicSync(this)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`ContentProvider.onCreate()` runs before `Application.onCreate()`.** Libraries that "need no initialisation" usually ship an auto-init provider; they are on your startup path whether you call them or not. Remove them with a `tools:node="remove"` manifest merge and initialise explicitly (App Startup) when you need the milliseconds.
- Do not hardcode boot-image paths. Android 17 ART Service documentation includes system artifacts under `/system/framework` and generated artifacts under `/data/misc/apexdata/com.android.art/dalvik-cache`; exact names/locations follow ART-module and device configuration.
- Mutating data on a shared COW page creates a private page: the memory cost can exceed the size of the field because copying happens at page granularity.
- The primary system Zygote preloads framework code, not an ordinary app's classes. App-Zygote/specialized-process cases are exceptions; Baseline Profiles are the normal lever for app code.
- A process that is force-stopped or killed loses everything in memory; the next launch is a full cold start, including provider init.
- Do not call `fork()` from app native code and assume a safe child runtime: ART and libraries are multithreaded, and only the platform's Zygote path performs the required coordination.

### 7 · 🧠 Misconceptions
- *"Each app gets a fresh VM."* It gets a **fork of a warm one**. The runtime, boot image and framework classes are already initialised and shared.
- *"Startup begins at `Application.onCreate`."* It begins at the fork; by the time your code runs, providers have already executed.
- *"USAP means process creation is free everywhere."* It is a device-configuration option, and it removes the fork cost, not your class loading.
- *"A multi-process app doubles nothing but memory."* It also doubles startup work, splits statics, and turns intra-app calls into Binder transactions.

### 8 · ✅❌ Pros & cons
| ✅ Pros of Zygote + COW | ❌ Costs |
|---|---|
| Each relevant Zygote preloads common classes/resources once for its children | Multiple ABIs/specialized Zygotes exist; ordinary app classes are not in the system preload |
| App start is a fork, not a runtime bootstrap — milliseconds, not seconds | Fork-safety constrains the runtime (single-threaded fork, daemon restart) |
| Shared clean pages keep per-app PSS far below RSS | A write creates a private page for as long as that copy remains resident/mapped |
| USAP/WebView Zygote extend the same trick to more of the launch path | Device-dependent; cannot be relied on in measurements |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Measure cold start with `am start -W` and Macrobenchmark `StartupMode.COLD` | Judging startup from a warm relaunch on a dev device |
| Use `androidx.startup` and remove third-party auto-init providers you do not need | Letting every library's `ContentProvider` run before your code |
| Split a genuinely huge, isolatable workload into `:process` | 🔺 Multi-process by default — you pay a second startup and lose shared statics |
| Keep `Application.onCreate` to registration only | Building the whole dependency graph eagerly at startup |

### 10 · 🔍 How to observe it
- `adb shell am start -W -n <pkg>/<activity>` — `TotalTime` / `WaitTime` for one launch.
- `adb logcat -b events | grep -E "am_proc_start|am_proc_bound"` — the exact moment AMS asked for a process and when it bound.
- `adb shell ps -A | grep zygote` — the active primary/secondary Zygotes and, when in use, the WebView Zygote.
- Perfetto with the `am` and `sched` categories: the fork, the specialisation, provider init and the first frame appear as adjacent slices.

### 11 · 📚 References
- <https://source.android.com/docs/core/runtime/zygote>
- Android developer guide, *App startup time* and the *App Startup* library — cited by name.
- [14 · Performance & Memory](14-performance-and-memory.md#app-startup) for the startup optimisation workflow.

---

## system_server & the framework services

🟢 **Do this:** assume a manager call is a Binder round trip into a shared, contended process until you have proved otherwise.

### 1 · In one line
`system_server` is a single privileged process hosting many framework services — including AMS, ATMS, WMS, PMS, PowerMS, IMS and NMS — so synchronous manager calls can contend in one process and a severe stall can delay many apps at once.

### 2 · The problem it solves
Policy that must be consistent across all apps — which activity is on top, who owns focus, which package holds which permission, whether the screen may sleep — cannot live in the app that asks the question, because that app is untrusted and may be killed at any moment. Before a central arbiter existed, "who is in the foreground?" would have no truthful answer. Centralising the decision makes it authoritative, auditable and enforceable at a boundary where the caller's UID is known.

### 3 · Why it was designed this way
The trade-off is **consistency versus contention**. One process provides shared authoritative state and a common enforcement boundary — and also a place where unrelated work can queue. AOSP hedges the risk rather than removing it: services use their own locks, calls are dispatched on Binder threads, and a **`Watchdog`** monitors selected threads and locks. Its AOSP default timeout is 60 seconds, but settings, hardware multipliers and checker-specific timeouts can change it 🟡; a fatal Watchdog event restarts `system_server`, which appears as a soft reboot.

### 4 · 🏗️ How it works internally

`SystemServer.main()` starts services in bootstrap, core and "other" phases. Many publish Binder interfaces through `servicemanager`; others are local-only dependencies inside `system_server`.

| Service | Owns | You feel it as |
|---|---|---|
| `ActivityManagerService` | process records, `oom_score_adj`, services, broadcasts, providers, ANR detection | cold starts, background limits, "process died", ANR dialogs |
| `ActivityTaskManagerService` | activities, tasks, back stack, recents, launch transactions | `startActivity` latency and task/launch-mode behaviour |
| `WindowManagerService` | windows, surfaces, focus, insets, rotation, transitions | edge-to-edge insets, IME behaviour, "window not focused" input loss |
| `PackageManagerService` | parsed packages, signing state, components, package visibility; coordinates permission/package policy services | install/update behaviour, `<queries>` filtering, resolve failures |
| `PowerManagerService` | wakefulness, wakelocks and screen state; coordinates with `DeviceIdleController` and thermal services | wakelock accounting, screen-off behaviour, power-policy interactions |
| `InputManagerService` | `InputReader`/`InputDispatcher`, input channels, focus-based targeting | touch delivery and the 5-second input-dispatch ANR |
| `NotificationManagerService` | posting, ranking, channels, DND, listeners | channel policy, rate limiting, notification drops |

**The key insight.** `context.getSystemService(...)` returns a manager object created by `SystemServiceRegistry` in *your* process. That manager is mostly a thin wrapper holding a `BinderProxy` to the real service. So this:

```kotlin
packageManager.getPackageInfo(...)   // looks like a local call
```

is a synchronous Binder transaction: your thread blocks, a `system_server` Binder thread wakes, takes whatever lock the service uses, does the work, and replies. Under load — a package scan, a big broadcast fan-out, a WMS transition storm — that reply is late, your main thread is blocked waiting for it, and your app ANRs on an input event **whose handler never got a chance to run**. The stack trace blames your code; the cause is elsewhere.

### 5 · Example
```kotlin
// ❌ Broken: one Binder round trip per row, on the main thread, during a scroll.
class AppRowAdapter(private val pm: PackageManager) : RecyclerView.Adapter<AppRowHolder>() {
    override fun onBindViewHolder(holder: AppRowHolder, position: Int) {
        val info = pm.getApplicationInfo(packages[position], 0)   // IPC into system_server
        holder.label.text = pm.getApplicationLabel(info)          // may hit the resource loader too
    }
}

// ✅ Fixed: query once, off the main thread, and bind from an in-memory snapshot.
class AppListViewModel(private val pm: PackageManager) : ViewModel() {
    private val _rows = MutableStateFlow<List<AppRow>>(emptyList())
    val rows: StateFlow<List<AppRow>> = _rows.asStateFlow()

    fun load() = viewModelScope.launch {
        val snapshot = withContext(Dispatchers.IO) {
            // One logical query; BaseParceledListSlice may fetch it over several Binder
            // transactions. Keep all of this work and label loading off the main thread.
            pm.getInstalledApplications(PackageManager.ApplicationInfoFlags.of(0))
                .map { AppRow(it.packageName, pm.getApplicationLabel(it).toString()) }
                .sortedBy { it.label }
        }
        _rows.value = snapshot
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Your ANR can be someone else's fault.** If `system_server` is contended, every app blocked on a synchronous transaction is a candidate. Read ANR traces for `android.os.BinderProxy.transactNative` frames on the main thread before blaming your own code.
- Package queries are filtered by **package visibility** (Android 11+): without a matching `<queries>` entry, `getInstalledApplications` and `resolveActivity` legitimately return less than you expect — that is policy, not a bug.
- `ContextImpl` generally caches manager instances; obtaining one is cheap. Remote methods and resource loading are what must be budgeted.
- OEMs modify these services. Background-execution behaviour, in particular, is one of the least AOSP-faithful areas in the field.
- Never poll a system service per frame (battery level, connectivity, package state). Register a callback or listener and cache.

### 7 · 🧠 Misconceptions
- *"`getSystemService` is expensive."* Acquiring the manager is cheap; the remote *calls* are what you must budget.
- *"An ANR means my main thread ran slow code."* It means the main thread failed to *finish an input event in time* — including time spent blocked in a Binder reply, a lock, or a disk read.
- *"`startActivity()` starts an Activity."* It sends a request to `ActivityTaskManagerService`, which decides everything: whether a process is needed, which task, which transition, whether you are even allowed.
- *"Framework services are libraries in my process."* Only their client-side shims are.

### 8 · ✅❌ Pros & cons
| ✅ Pros of a central `system_server` | ❌ Costs |
|---|---|
| One authoritative answer to global questions; permission checks at one boundary | One process's contention becomes device-wide latency |
| Cross-service operations (launch = PMS + ATMS + WMS + AMS) need no extra IPC hops | Coarse locks create head-of-line blocking |
| Watchdog turns a deadlock into a recoverable soft reboot | A soft reboot kills every app's state |
| Uniform diagnosis: `dumpsys <service>` for everything | `dumpsys` output is not a stable interface |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Batch framework queries and cache the result | One query per list row / per frame |
| Move `PackageManager`, `UsageStats`, and media-store queries off the main thread | `runBlocking` on the main thread around an IPC |
| Subscribe to callbacks (`ConnectivityManager.NetworkCallback`, `BatteryManager` broadcasts) | Polling a manager on a timer |
| Read ANR traces for blocked Binder frames before optimising app code | Assuming the top stack frame is the culprit |

### 10 · 🔍 How to observe it
- `adb shell dumpsys activity` (add `processes`, `activities`, `broadcasts`, `oom`) — AMS's whole world view.
- `adb shell dumpsys window`, `dumpsys package <pkg>`, `dumpsys power`, `dumpsys input`, `dumpsys notification`.
- `adb shell dumpsys activity lastanr` and the ANR files included in `adb bugreport` for blocked-thread evidence (direct `/data/anr` access is build-dependent).
- `adb logcat -s Watchdog` — proof that `system_server` itself was stuck.
- Perfetto `binder_driver` category: your app's transaction and the `system_server` thread that served it appear on the same timeline.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/anr>
- AOSP `frameworks/base/services/java/com/android/server/SystemServer.java` on cs.android.com — cited by name (the path is stable; the line numbers are not).
- [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) for reading ANR traces properly.

---

## Binder

🟢 **Do this:** treat Binder as a **control channel** for small arguments, identifiers, commands and file descriptors — not as a bulk-data channel.

### 1 · In one line
Binder is object-oriented, kernel-mediated IPC that stamps incoming calls with a **verified caller identity**, tracks cross-process object references and death, dispatches remote calls on Binder threads, applies priority inheritance to synchronous transactions, and copies payloads once into a fixed per-process transaction mapping.

### 2 · The problem it solves
Pipes and sockets provide streams or datagrams, and local sockets can expose peer credentials, but they do not provide Android's object-capability model: typed handles that can be transferred, kernel-tracked reference/death semantics, per-transaction identity, fd translation, and a standard dispatch protocol. Building those pieces independently in every framework service would duplicate security- and lifecycle-critical code. Binder also avoids the conventional sender → kernel → receiver double-copy payload path by writing into a driver-managed mapping in the target process.

### 3 · Why it was designed this way
Binder (inherited from BeOS/OpenBinder) puts the core cross-process guarantees in the **kernel driver**, where app code cannot forge them:

| Guarantee | How the driver provides it | What it buys the framework |
|---|---|---|
| Caller identity | The driver stamps each transaction with the sender's real UID/PID | `Binder.getCallingUid()` is trustworthy — the entire permission model rests on it |
| Object lifetime | Per-node reference counts across processes; death notifications | `linkToDeath` instead of heartbeats; no leaked handles when a process is killed |
| Threading | Server processes register a thread pool the driver dispatches into | Services do not implement concurrency; the driver picks a free thread |
| Transfer/scheduling | The payload is copied **once** into the receiver's driver-managed `mmap` region; synchronous calls can inherit caller priority | Avoids an extra payload copy and reduces priority inversion on blocking request/reply calls |

The price of the single-copy design is that the destination buffer is **fixed and shared**: one process, one region, all in-flight transactions. That single decision is the origin of `TransactionTooLargeException`.

### 4 · 🏗️ How it works internally

**The pieces.** `IBinder` is the interface; a **`Binder`** object is a local node (the server side); a **`BinderProxy`** is a handle to a node in another process (the client side). `servicemanager` is the well-known node (handle 0) that maps names → nodes, which is what `ServiceManager.getService("activity")` walks. AIDL generates two classes from your interface: a `Stub` (extends `Binder`, implements `onTransact`) and a `Proxy` (implements the interface, writes a `Parcel`, calls `transact`). `Parcel` is the wire format — it marshals primitives, `Parcelable`s, **binder objects** and **file descriptors** (which the driver translates into valid fds in the receiving process; this is how `ParcelFileDescriptor`, `SurfaceControl`, and shared-memory handoffs work).

**The numbers that bite** (Android 17 AOSP defaults/configuration; a process or device may override them):

| Limit | Value | Consequence |
|---|---|---|
| Transaction mapping per process | **1 MiB − 2 pages** in AOSP `ProcessState` | shared by live incoming transaction/reply allocations in that process; aggregate occupancy matters |
| Async (`oneway`) accounting | no separate buffer: the same arena has async free-space accounting initialized to half its size | a `oneway` flood can exhaust its async allowance without consuming every byte available to synchronous work |
| Binder pool default | standard `ProcessState`: max 15 driver-spawned threads plus one initial pool thread; `system_server` sets 31 plus its initial thread | not a universal “15 threads”: processes can configure the maximum, and blocked handlers still exhaust the configured pool |
| `CursorWindow` | device-configurable; Android 17 AOSP defaults to **2048 KiB** | result sets can page through multiple windows, but an individual row/window must fit; cursor data uses shared memory rather than the transaction payload |

#### A Binder transaction, end to end

`IOrderService.getOrderSummary(orderId)` from an app to a service in another process:

```text
APP PROCESS  (main thread, priority = UI)
 1  orderService.getOrderSummary("A-4471")
      └─ generated Proxy writes a Parcel:
           data.writeInterfaceToken("com.shop.IOrderService")   // identity of the interface
           data.writeString("A-4471")
      └─ BinderProxy.transact(TRANSACTION_getOrderSummary, data, reply, flags = 0)
           flags = 0  ⇒ SYNCHRONOUS: this thread now blocks
      └─ ioctl(binderFd, BINDER_WRITE_READ, ...)

KERNEL  /dev/binder
 2  Look up the target node from the handle in the proxy.
 3  Stamp the transaction with the caller's real UID/PID (unforgeable).
 4  copy_from_user() the Parcel ONCE, directly into the TARGET process's
    mmap'ed transaction buffer  ← AOSP maps 1 MiB − 2 pages, shared by live
    transactions in that process. Too big, or too much already in flight,
    and the transaction is rejected here → TransactionTooLargeException.
 5  Pick a free thread from the target's Binder thread pool
    (none free ⇒ queue). For a synchronous call, apply priority inheritance.

SERVER PROCESS  (Binder thread)
 6  Stub.onTransact(code, data, reply, flags)
      └─ data.enforceInterface(DESCRIPTOR)         // validates the interface token, not authorisation
      └─ val id = data.readString()
      └─ SECURITY CHECK HERE: Binder.getCallingUid() / checkCallingPermission()
      └─ val summary = getOrderSummary(id)         // your implementation, on a Binder thread
      └─ reply.writeNoException(); reply.writeTypedObject(summary, 0)

KERNEL
 7  Copy the reply buffer back into the caller's transaction buffer; free the
    request buffer; drop the priority boost; wake the caller's thread.

APP PROCESS
 8  transact() returns; Proxy reads the reply Parcel; the value is returned.
    On failure: a RemoteException subtype, TransactionTooLargeException
    (request or reply buffer pressure), or a re-thrown service exception.
```

**Where the mapping applies:** a request occupies the target's transaction arena; a reply occupies the caller's. Each arena is shared by that process's live Binder allocations, so either direction can fail under aggregate pressure. `TransactionTooLargeException` does not reliably tell the caller whether the request or reply was the oversized side.

> 🌍 **Real-world analogy:** Think of a process's `/dev/binder` `mmap` region as a **1 MiB locker wall at a hotel front desk**. Every incoming courier package (transaction) must fit into an empty locker on that wall while a bellhop (Binder thread) carries the slip to the guest room. Because the courier places the package directly into the hotel's locker (`copy_from_user()` once into the mapped kernel/user pages), no second copy is needed — but if one giant suitcase (`onSaveInstanceState` with a 600 KB `Bitmap`) and twenty smaller envelopes arrive at the same moment, the locker wall runs out of contiguous slots and the front desk rejects the delivery (`TransactionTooLargeException`).

#### Step-by-Step Dry Run: Binder IPC Transaction & Arena Accounting

| Step | Actor & Thread | Operation | Caller State | Target `/dev/binder` `mmap` Arena (`1,040,384 B` total) | Kernel / Security Invariant |
|---:|---|---|---|---|---|
| **1** | App (`main`, UI prio / nice `-10`) | Marshals `orderId = "A-4471"` into user-space `Parcel` (`128 B`) | Running in user mode | `48 KiB` currently in flight from unrelated calls (`968 KiB` free of `1,016 KiB` arena) | `Parcel` is still mutable user memory; no identity attached yet |
| **2** | App (`main`) → `/dev/binder` | `ioctl(binderFd, BINDER_WRITE_READ)` with `BC_TRANSACTION` (`flags = 0`) | Enters kernel; blocks in `binder_thread_read()` waiting for `BR_REPLY` | Kernel reserves `128 B` slice inside target's `mmap` arena (`967.875 KiB` free) | Driver stamps `sender_euid = 10247` and `sender_pid = 18422` from kernel `current` task struct |
| **3** | `/dev/binder` kernel driver | `copy_from_user()` copies `128 B` directly from App `Parcel` into Target's mapped page | Sleeping on wait queue | `128 B` payload is now readable in Target virtual address space without a second copy | Single-copy invariant holds because target pages are mapped read-only in user space and writable by kernel |
| **4** | Target (`Binder:4110_3` pool thread) | Wakes on `BR_TRANSACTION`; inherits App's UI scheduling priority; runs `Stub.onTransact()` | Still blocked waiting on reply | `128 B` request slice remains pinned until `BC_FREE_BUFFER` | Priority inheritance prevents a background priority server thread from starving the caller's UI frame |
| **5** | Target (`Binder:4110_3`) | Verifies `Binder.getCallingUid() == 10247`; writes `OrderSummary` (`512 B`) to reply `Parcel` | Woken when kernel posts `BR_REPLY` | Target frees `128 B` request slice; App's own `mmap` arena receives `512 B` reply copy | Caller unmarshals `OrderSummary`, frees its `512 B` reply buffer, and Target thread drops priority boost |

**Why `onSaveInstanceState` is a common crime scene.** When an Activity is stopped, rotated or backgrounded, `ActivityThread` marshals its state to `system_server` for later restoration. A large bitmap/list can consume the shared transaction arena and be rejected, often far from the earlier `put...` call that built the Bundle.

**Oneway.** `flags = FLAG_ONEWAY` makes the call fire-and-forget: the caller returns once the driver accepts the transaction, and there is no reply. It is *not* delivery insurance — the target may be frozen, dead, or out of async allowance — and AIDL/Binder guarantees that asynchronous calls to the same node are delivered serially, so a slow handler backs up that node's queue.

**Death.** On a remote binder, `binder.linkToDeath(recipient, 0)` registers for driver death notification; the callback normally arrives on a Binder thread. Calls on a dead proxy fail with `DeadObjectException`, but that exception may also represent other low-level Binder failures. Death notification plus a rebind path is reliable; polling `isBinderAlive()` alone races.

```mermaid
sequenceDiagram
    participant M as App main thread
    participant P as BinderProxy (Proxy)
    participant K as /dev/binder driver
    participant T as Server Binder thread
    participant S as Stub → service impl
    M->>P: getOrderSummary("A-4471")
    P->>P: Parcel: token + args
    P->>K: transact(code, data, reply, 0) — blocks
    K->>K: stamp UID/PID · single copy into target transaction arena
    K->>T: dispatch + priority inheritance
    T->>S: onTransact → enforceInterface → getCallingUid check
    S-->>K: reply Parcel
    K-->>P: copy back, free buffer, wake caller
    P-->>M: OrderSummary (or DeadObject / TooLarge)
```

### 5 · Example
```kotlin
// A bound-service client that can recover when the remote service process dies.
class OrderServiceClient(private val context: Context) {

    @Volatile private var service: IOrderService? = null

    // binderDied() is delivered on a Binder thread, not the main thread.
    private val deathRecipient = IBinder.DeathRecipient {
        service = null
        Log.w(TAG, "order service died; will rebind on next use")
    }

    private val connection = object : ServiceConnection {
        override fun onServiceConnected(name: ComponentName, binder: IBinder) {
            service = IOrderService.Stub.asInterface(binder)
            binder.linkToDeath(deathRecipient, 0)   // throws RemoteException if already dead
        }
        override fun onServiceDisconnected(name: ComponentName) { service = null }
    }

    fun summary(orderId: String): OrderSummary? = try {
        service?.getOrderSummary(orderId)
    } catch (e: DeadObjectException) {
        service = null                              // rebind, do not retry on this proxy
        null
    } catch (e: RemoteException) {
        Log.w(TAG, "order lookup failed", e); null
    }

    private companion object { const val TAG = "OrderServiceClient" }
}
```

```kotlin
// ❌ Broken: saved state is marshalled through the shared Binder transaction arena.
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putParcelableArrayList("orders", ArrayList(viewModel.loadedOrders)) // hundreds of rows
    outState.putParcelable("receiptPreview", receiptBitmap)                      // megabytes
}

// ✅ Fixed: identifiers only. The data is re-read from the store on restore.
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("selectedOrderId", viewModel.selectedOrderId)
    outState.putInt("scrollIndex", listState.firstVisibleItemIndex)
    // receiptBitmap is regenerated from the cache keyed by selectedOrderId
}
```

### 6 · ⚠️ Caveats & gotchas
- **Binder is fast, not free.** A round trip is a syscall, a copy, a thread wake and a context switch — fine occasionally, fatal in `onBindViewHolder` or a per-frame loop.
- **Remote service methods run on Binder threads** and may execute concurrently. (A local in-process Binder call runs on the caller's thread.) Remote implementations must be thread-safe and must not block the pool.
- **Do not call back into a client while holding a lock.** Synchronous callbacks across Binder are the classic Android deadlock (server holds lock → calls client → client calls back into server).
- `TransactionTooLargeException` is not a precise size assertion on your argument. It can reflect aggregate request or reply pressure, and the framework cannot reliably identify which side was too large.
- **Cursor rows are not all in one transaction.** A `Cursor` pages through shared-memory `CursorWindow`s; the AOSP default window is 2 MiB, but it is configurable and an oversized individual row can still fail.
- One-way calls to a **frozen** cached process can queue; excessive queued calls can overflow async accounting. A synchronous call can instead fail and cause the frozen target to be killed.
- `Binder.getCallingUid()` is meaningful during an incoming Binder transaction. Outside one it returns the process's own UID; use `getCallingUidOrThrow()` where a remote caller is required.

### 7 · 🧠 Misconceptions
- *"Binder is just serialisation."* Serialisation is the smallest part. Identity, refcounting, death notification, fd translation and thread dispatch are the reasons it exists.
- *"`oneway` avoids the buffer."* It uses the same transaction arena, with separate async-space accounting initially set to half the arena.
- *"The limit is 1 MB per transaction."* AOSP maps **1 MiB minus two pages per process**, shared by live allocations. There is no universally safe payload threshold below that mapping size.
- *"`DeadObjectException` proves the server process died."* Usually that is the cause, but the API also uses it for some low-level Binder failures; recover by discarding the proxy and rebinding where appropriate.
- *"A UID can be spoofed over Binder."* It cannot — the driver stamps it. The mistake is not enforcing policy: an exported service with no manifest permission or method-level check is broadly callable.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Unforgeable per-call identity makes authorization inexpensive | Each privileged surface must actually enforce its manifest/method policy |
| One payload copy and synchronous priority inheritance reduce IPC overhead | Latency depends on payload, scheduling, locks and server work; measure it rather than quoting a universal microsecond figure |
| Refcounting and `linkToDeath` remove heartbeat protocols | Clients must implement rebinding paths |
| Standard Binder dispatch pool avoids a custom transport loop | The pool is bounded and configurable; service code still owns synchronization and can stall every caller |
| File descriptors and shared memory pass through cleanly | Encourages unsafe direct transfer of bulk payloads through the bounded arena |

### 9 · 🎯 When to use / avoid
| Use Binder/AIDL when… | Use something else when… |
|---|---|
| Two processes must exchange **commands and small state** | Bulk data: pass a `ParcelFileDescriptor`, `content://` URI, or shared memory instead |
| You need caller identity for authorisation | The peers are in the same process: a plain interface call is far cheaper and simpler |
| A long-lived cross-process object with lifetime semantics is required | Fire-and-forget notification of your own app: `LocalBroadcastManager` is 🔴 deprecated — use a `Flow`/`SharedFlow` |
| Exposing an API to other apps deliberately | You just want background work: `WorkManager` (see [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)) |

### 10 · 🔍 How to observe it
- `adb shell dumpsys binder_calls_stats` 🟡 — per-UID/per-method call counts and latencies (detailed tracking may need `adb shell cmd binder_calls_stats --enable-detailed-tracking`; availability differs on user builds).
- `adb logcat | grep -E "FAILED BINDER TRANSACTION|TransactionTooLarge"` — the marker that precedes the exception.
- Perfetto with the `binder_driver` category — client thread, driver, and the exact server thread that ran `onTransact`, on one timeline.
- `adb shell service list` to see who exists; `/sys/kernel/debug/binder/` (root/`userdebug` only) for per-process buffer and thread statistics.
- `adb shell dumpsys activity services <pkg>` for bound-service records and connections.

### 11 · 📚 References
- <https://source.android.com/docs/core/architecture/ipc/binder-overview>
- The `TransactionTooLargeException`, `IBinder`, `Parcel` and `CursorWindow` API references (developer.android.com) — cited by name.
- AOSP *AIDL* documentation and `frameworks/native/libs/binder/ProcessState.cpp` — cited by name.

---

## ART: dex & compilation

🟢 **Do this:** ship a Baseline Profile, and state the `CompilationMode` next to every startup number you quote.

### 1 · In one line
ART executes **dex**, whose common 16-bit method-reference operands constrain one dex file to **65,536 method references**, and combines interpretation, JIT and profile-guided AOT to balance install cost, storage, warm-up and steady-state speed.

### 2 · The problem it solves
Historically, **Dalvik** added a trace JIT to interpretation, paying warm-up again in each process. Android 5/6 ART instead emphasized install/OTA-time AOT with `dex2oat`, improving early execution at the cost of longer package/OTA optimization and more compiled-code storage. Android 7 introduced the current interpreter + JIT + profile-guided AOT direction to avoid paying either cost for all code.

### 3 · Why it was designed this way
The compromise, introduced in Android 7.0 and refined since, is to **compile selected hot code**. Other code remains dex and can be interpreted. The JIT compiles hot methods in-process and records usage in a profile; install-time or background dexopt can later run `dex2oat` against profiles so future processes start with selected methods already native. **Baseline Profiles** supply useful selections before organic usage exists. Whether compilation finishes before the first launch depends on the installer and platform path, so a shipped profile is not a universal promise of install-time AOT.

### 4 · 🏗️ How it works internally

**Dex.** A dex file has indexed pools for strings, types, prototypes, fields and methods, followed by class definitions and bytecode. Common invoke instructions encode a method index in **16 bits**, producing the familiar limit of **65,536 distinct method references per dex file**. The count includes app definitions and referenced library/framework methods; repeated calls to the same method reuse one entry. MultiDex 🔵 emits `classes.dex`, `classes2.dex`, … API 21+ loads them natively, while `androidx.multidex` installs secondary dex files on older runtimes. R8 can reduce the reference set by removing unreachable code.

**Artefacts.** `dex2oat` produces up to three files per APK/split:

| File | Contains | Effect |
|---|---|---|
| `.vdex` | verification metadata and, in some configurations, uncompressed dex | avoids repeating applicable verification/extraction work |
| `.odex` (OAT) | native code for the selected methods | those methods skip the interpreter and the JIT |
| `.art` | optional app image containing resolved runtime objects | can reduce startup resolution/allocation work |

**Compilation filters** (`adb shell pm compile` or `adb shell cmd package compile`): Android 17 ART Service documents `verify` (verification, no app AOT), `speed-profile` (compile profile-selected methods) and `speed` (compile all methods eligible for AOT). Use `pm art dump <pkg>` or package dexopt dumps for the actual status and reason per split; do not rely on historical filter names.

**The lifecycle of one method** — `CheckoutViewModel.loadCart()`:

```text
INSTALL
  ART applies the install scenario's filter. With no usable profile, a
  speed-profile request can fall back to verification/no app AOT.

FIRST COLD START (no profile, no .odex)
  ART interprets loadCart() bytecode. Correct, and markedly slower than compiled code.

RUNNING (method becomes hot)
  The JIT compiles loadCart() into the in-process code cache; subsequent calls in
  THIS process run native code. The profile daemon records the method as hot in
  /data/misc/profiles/cur/<userId>/<pkg>/primary.prof   (the current profile).

BACKGROUND DEXOPT (under one common idle/charging policy)
  dex2oat re-runs with -m speed-profile, reading primary.prof, and compiles the
  profiled methods only → updated .odex/.vdex and, when used, an .art image.

NEXT COLD START
  The .odex is mmap'ed; loadCart() is native from the first invocation.
  Selected methods that were successfully AOT-compiled skip interpretation/JIT warm-up.
```

**How a shipped Baseline Profile short-circuits warm-up.** It lists startup-critical classes and methods, is generated with `BaselineProfileRule`, and is packaged in the APK/AAB under `assets/dexopt/`. When the installer/platform consumes and compiles it before launch, those paths skip interpretation and JIT warm-up immediately. Other paths (including some sideload, older-platform or ProfileInstaller flows) can defer compilation until after installation/background dexopt. Play can also supply aggregated **Cloud Profiles** once field data exists.

### 5 · Example
```kotlin
// Compilation state is a benchmark input, not a detail. Measuring both modes is how
// you prove a Baseline Profile is worth its size.
@RunWith(AndroidJUnit4::class)
class CheckoutStartupBenchmark {

    @get:Rule val benchmarkRule = MacrobenchmarkRule()

    // Worst case for a user who just installed and has no profile at all.
    @Test fun startupNoCompilation() = measureStartup(CompilationMode.None())

    // The condition where the shipped Baseline Profile has been compiled.
    @Test fun startupWithBaselineProfile() =
        measureStartup(CompilationMode.Partial(baselineProfileMode = BaselineProfileMode.Require))

    private fun measureStartup(mode: CompilationMode) = benchmarkRule.measureRepeated(
        packageName = "com.shop.checkout",
        metrics = listOf(StartupTimingMetric()),
        compilationMode = mode,
        startupMode = StartupMode.COLD,
        iterations = 10,
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Debug builds are not representative.** Their packaging, shrinking, runtime flags and instrumentation differ from release builds. Never quote a production startup number from one.
- `pm compile`/`cmd package compile` **changes device state**. `--reset` restores an install-like state, but the platform may immediately reuse a supplied or cloud profile; it does not necessarily mean “all code is uncompiled.”
- Background dexopt scheduling is platform- and device-policy-dependent (commonly constrained by idle/charging conditions). Do not assign a portable “one day” convergence time.
- MultiDex is a *reference* limit, not a byte-size limit. Enabling it solves the format ceiling but does not remove excess code/startup cost; shrink with R8 and audit dependencies where practical.
- Reflection adds lookup/invocation overhead and impedes R8/static analysis, but reflected methods can still be JIT-compiled and recorded in runtime profiles. Dynamically loaded code may simply lack coverage in the profile shipped with the base app.

### 7 · 🧠 Misconceptions
- *"ART is AOT."* / *"ART is JIT."* It is interpreter + JIT + profile-guided AOT, simultaneously, in proportions that change over the app's life on that device.
- *"Baseline Profiles compile the app."* They *seed the profile* that dexopt compiles from, targeting startup and other critical paths — not the whole app.
- *"The 64K limit is 64K methods in my code."* It is 65,536 distinct method **references** per dex file, including referenced library/framework methods.
- *"MultiDex slows startup."* On modern runtimes the dex split itself is not the cost; the legacy support-library path on ancient devices was. Excess code is the real cost.
- *"An app is either compiled or not."* Compilation is per-method and per-split, and it changes over time.

### 8 · ✅❌ Pros & cons
| ✅ Pros of the hybrid design | ❌ Costs |
|---|---|
| Install avoids mandatory full-app AOT | Uncompiled paths still pay interpretation/JIT warm-up |
| `speed-profile` focuses native-code storage on profile-selected paths | Performance is device- and history-dependent — hard to benchmark honestly |
| JIT can specialise on real usage; profiles persist that knowledge | Requires a benchmarking discipline (`CompilationMode`) most teams skip |
| Baseline Profiles can put day-one users on compiled hot paths | Benefit depends on installer/platform compilation; profiles must track code changes |
| ART Mainline updates can improve supported devices without a full OS release | Behaviour differs by ART module version, not just platform version |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Generate and ship a Baseline Profile for startup + top scroll paths | Assuming background dexopt will save the first-run experience |
| Benchmark with `CompilationMode.None()` **and** `Partial()` | Quoting one number with no compilation context |
| Reduce method references with R8 | Enabling MultiDex and moving on 🔺 |
| Let Macrobenchmark establish `CompilationMode`, or use `pm compile --reset` with its profile-reuse semantics understood | Measuring on a device you manually compiled |
| Keep startup paths statically visible where practical so they shrink and ship-profile cleanly | Heavy reflective DI/serialisation on the launch path |

### 10 · 🔍 How to observe it
- `adb shell pm art dump <pkg>` (ART Service releases) and `adb shell dumpsys package dexopt` — compilation artifacts, filters and reasons; exact formatting is release-dependent.
- `adb shell pm compile -m speed-profile -f <pkg>` (equivalently `cmd package compile`) — force compilation from the current profile; `--reset` restores install-like state.
- `adb shell pm dump-profiles <pkg>` — writes readable profile snapshots such as `/data/misc/profman/<pkg>-primary.prof.txt`; pulling/reading them can depend on build permissions.
- `adb logcat -s dex2oat -s artd` during install or background dexopt; which process/tag appears depends on the ART release.
- Perfetto `dalvik` category: JIT compilation and class-loading slices during startup.

### 11 · 📚 References
- AOSP *Android Runtime (ART)* and *Configure ART* documentation — cited by name.
- Android developer guides for *Baseline Profiles*, *Macrobenchmark* and *MultiDex* — cited by name.
- [14 · Performance & Memory](14-performance-and-memory.md#baseline-profiles--startup-profiles) · [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## ART memory & garbage collection

🟢 **Do this:** cut allocation *rate* on hot paths. It is the most reliable GC lever an app author controls.

### 1 · In one line
ART can satisfy eligible small allocations by bumping a pointer in a thread-local buffer, enforces a managed-heap growth limit, and uses collectors selected by the **ART Mainline module and device configuration** — Concurrent Copying became the default in Android 8, generational CC in Android 10, and Android 16 QPR2 introduced **Generational Concurrent Mark-Compact (CMC)**.

### 2 · The problem it solves
Dalvik's non-moving collectors could impose long pauses and leave fragmented heaps in long-lived processes. Reducing allocation pressure helps, but the runtime still needs bounded pauses and a way to reclaim fragmented space on interactive devices.

### 3 · Why it was designed this way
Two goals pull against each other. **Compaction** removes fragmentation by moving objects; **concurrency** lets app threads run while collection proceeds. Concurrent Copying uses read barriers to keep references coherent during relocation. ART source in Android 14 also contains `userfaultfd`-backed Concurrent Mark-Compact support for compatible kernels/configurations, but that does **not** make it the universal Android 14 collector. The generational refinement exploits the fact that most objects die young; Android 16 QPR2's Generational CMC announcement reports lower GC CPU, jank and power cost.

> 🟡 *Do not claim a single universal collector.* ART is updatable through Mainline, so the collector on a given device follows the **ART module** version, not only the platform release. Read what is actually running (see block 10) before attributing a pause to a named algorithm.

### 4 · 🏗️ How it works internally

**Heap spaces** — the heap is several regions with different rules:

| Space | Contents | Collected? |
|---|---|---|
| Image space | the boot image (`boot.art`): pre-resolved framework classes/strings | no — clean, file-backed, shared by ART processes that map that image |
| Zygote space | objects allocated before the fork | non-moving and normally retained/shared copy-on-write; writes create private pages |
| Main allocation space | your objects (region-based for the copying/compacting collectors) | yes — this is where GC happens |
| Large object space | large allocations, notably big primitive arrays | yes, but not compacted the same way |
| Non-moving space | objects that must not move (class objects, some JNI-pinned data) | yes, never relocated |
| JIT code cache | JIT-compiled code and runtime metadata | managed/evicted separately from the managed object heap |

**Fast-path allocation is a pointer bump.** Eligible small objects can be allocated from a thread's **TLAB** (thread-local allocation buffer) by advancing a pointer. Large objects, special spaces and TLAB refills take other paths; crossing the heap's target footprint can trigger collection.

**Objects move — so JNI cannot retain raw heap pointers.** A `jobject` is an indirect reference the runtime can keep valid across relocation. Use `NewGlobalRef` for lifetime beyond the current native call/frame. `GetPrimitiveArrayCritical` may pin or copy; the JNI contract forbids blocking/long critical sections because they can impede collector progress.

> 🔗 **Deep dive — NDK, JNI & 16 KB memory pages:** For the complete native-layer guide — local vs global JNI reference tables, `JavaVM::AttachCurrentThread` daemon thread rules, native `malloc`/`mmap` profiling with `heapprofd`, ELF `LOAD` segment alignment, and why Android 15+ **16 KB virtual memory pages** break 4 KB-aligned `.so` binaries — see [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md).

**Triggers and pauses.** Collection can start when allocation crosses the current target footprint, during background compaction policy, or after an explicit request (`System.gc()` is advisory, never a fix). Concurrent collectors still have stop-the-world phases such as thread transitions/root work; their duration and mechanism depend on the active collector 🟡. Allocation bursts also consume GC CPU concurrently with rendering.

**Why `OutOfMemoryError` happens on a device with free RAM.** Three independent reasons:

1. **A per-app ceiling.** `dalvik.vm.heapgrowthlimit` bounds the normal heap (`ActivityManager.getMemoryClass()`, in MB); `android:largeHeap="true"` raises its class (`getLargeMemoryClass()`). Free RAM at one instant does not raise that configured limit.
2. **Contiguity.** A single large array needs a contiguous run in the large-object space.
3. **The wrong heap.** Native and graphics allocations do not consume the managed heap. Since Android 8.0/API 26, software `Bitmap` pixels are native allocations; `Bitmap.Config.HARDWARE` was also added in API 26 and uses graphics/hardware buffers. A process can therefore have a modest Java heap but a large total footprint.

### 5 · Example
```kotlin
// The GC-visible difference between two implementations of the same drawing code.
// Neither tunes the collector: one creates at least a Paint and Path per frame; one reuses them.

// ❌ At 120 Hz, Paint + Path alone means about 14,400 short-lived objects per minute.
class SparklineViewBad(context: Context) : View(context) {
    override fun onDraw(canvas: Canvas) {
        val paint = Paint(Paint.ANTI_ALIAS_FLAG)      // new object every frame
        val path = Path()                             // and another
        values.forEachIndexed { i, v -> path.lineTo(x(i), y(v)) }
        canvas.drawPath(path, paint)
    }
}

// ✅ Allocate these objects once; mutate them in place.
class SparklineView(context: Context) : View(context) {
    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply { style = Paint.Style.STROKE }
    private val path = Path()

    override fun onDraw(canvas: Canvas) {
        path.rewind()                                 // reuse the same buffers
        values.forEachIndexed { i, v -> path.lineTo(x(i), y(v)) }
        canvas.drawPath(path, paint)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **A frozen process cannot GC.** If an eligible cached process is frozen (device/configuration dependent), its threads do not run, so collection waits for unfreeze; the system may request GC/compaction beforehand.
- `largeHeap` 🔺 raises the ceiling and can increase collection/working-set cost; a larger resident process is also less attractive under memory pressure. It is a stopgap for a measured large working set, not a leak fix.
- Java heap is not the process. `Runtime.maxMemory()` tells you nothing about native, graphics or code memory, and cannot predict a low-memory kill.
- Weak/soft references are not a cache design. Soft references are cleared unpredictably; an LRU bounded by bytes (`LruCache`) is the honest tool.
- Native memory allocated through JNI or NDK libraries is invisible to the Java heap profiler — chase it with `heapprofd` or native allocation tracking.

### 7 · 🧠 Misconceptions
- *"`System.gc()` frees memory."* It requests a collection. It cannot reclaim anything reachable, and calling it on the frame path adds a pause you asked for.
- *"Free device RAM means my app cannot OOM."* The ceiling is per-app; see block 4.
- *"A moving collector means JNI references break."* Proper JNI references remain valid; a raw heap pointer has no cross-GC guarantee unless the specific JNI operation pins/protects it.
- *"Every Android version uses the same collector."* ART is Mainline; the collector follows the module.
- *"GC pauses are the only cost."* Concurrent marking/relocation also consumes CPU and memory bandwidth, and some collectors add barriers; either pauses or concurrent contention can miss a frame.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Bump-pointer TLAB allocation is nearly free per object | Encourages churn that shows up as GC CPU later |
| Compaction reduces fragmentation-driven allocation failures | Mechanism-dependent overhead: CC uses read barriers; CMC uses different relocation/fault machinery |
| Mostly concurrent work reduces stop-the-world time | Pauses still exist, and GC threads contend for CPU/memory bandwidth |
| Generational focus reclaims most garbage cheaply | More heap metadata and more complex failure analysis |
| Mainline can deliver collector changes to supported devices without a full OS update | "Which GC do I have?" is now a real question |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Reduce allocations in `onDraw`, `onBindViewHolder`, and hot Flow operators | Calling `System.gc()` or "tuning" the collector 🔺 |
| Bound caches in bytes with `LruCache` and trim on `onTrimMemory` | Unbounded `HashMap` caches "because the GC will handle it" |
| Use `NewGlobalRef`/`DeleteGlobalRef` correctly in JNI, and test with CheckJNI | Caching raw pointers to Java objects in native code 🔴 |
| Profile with the Memory Profiler / `heapprofd` before drawing conclusions | Inferring GC behaviour from `logcat` lines alone |
| `largeHeap` only with a measured working set that justifies it | `largeHeap` as a response to an `OutOfMemoryError` |

### 10 · 🔍 How to observe it
- `adb logcat -s art` — GC lines naming the collector, the cause, bytes freed and the pause: `Background concurrent mark compact GC freed …` tells you which algorithm is actually running.
- `adb shell dumpsys meminfo <pkg>` — Java, native, graphics, code and PSS diagnostics; these describe footprint, not LMKD's primary victim-selection key.
- Android Studio **Memory Profiler** for allocation tracking and heap dumps; Perfetto `java_hprof`/`heapprofd` for field-grade captures.
- `adb shell getprop dalvik.vm.heapgrowthlimit` and `dalvik.vm.heapsize` — this device's ceilings.
- `adb shell setprop debug.checkjni 1` (then force-stop/relaunch the app; availability depends on build policy) to enable CheckJNI diagnostics.

### 11 · 📚 References
- <https://android-developers.googleblog.com/2025/09/android-16-qpr2-beta-2-is-here.html> — the Generational CMC announcement.
- AOSP *Debugging ART garbage collection* and the developer guide *Manage your app's memory* / *JNI tips* — cited by name.
- [14 · Performance & Memory](14-performance-and-memory.md#art-garbage-collection) for leak-hunting and heap analysis.

---

## OS-side memory management

🟢 **Do this:** measure your process in **PSS with the native and graphics lines included**, and design every screen to survive being killed.

### 1 · In one line
Android normally swaps anonymous pages to compressed **zram**, ranks processes with **`oom_score_adj`**, can freeze cached apps, and lets **`lmkd`** react to kernel pressure-stall information. Conventional disk swap is not the normal model, although Android 17 supports optional, device-configured zram writeback to flash.

### 2 · The problem it solves
Keeping many apps warm makes switching fast, but aggressive flash-backed paging would add latency and write cost. Android therefore compresses anonymous memory and applies app-aware process policy before relying on the kernel's last-resort OOM behavior.

### 3 · Why it was designed this way
The design separates **mechanism** (kernel: cgroups, PSI, zram, the cgroup freezer) from **policy** (userspace: `ActivityManagerService` assigns importance, `lmkd` acts on it). The in-kernel low-memory-killer driver was removed upstream at kernel 4.12 precisely because *"which app matters"* is Android knowledge, not kernel knowledge. From Android 10, `lmkd` prefers **PSI monitors** — which measure how long tasks were actually delayed by memory shortage — over `vmpressure` signals, which produced enough false positives to require expensive filtering. Freezing came later (Android 11) as the cheaper alternative to killing: keep the app in RAM, take it off the CPU.

### 4 · 🏗️ How it works internally

**Accounting.** Three numbers, constantly confused:

| Metric | Definition | Use it for |
|---|---|---|
| **RSS** | every resident page the process maps, counted in full | "how much is mapped" — overstates a Zygote-forked process badly |
| **PSS** | private pages + each shared page divided by the number of sharers | proportional attribution and diagnostics such as `dumpsys meminfo` |
| **USS** | private resident pages only | an estimate of uniquely resident footprint, not an exact “bytes reclaimed on kill” value |

Because app processes share Zygote/ART pages, summing their RSS double-counts shared residency. PSS divides shared pages for proportional attribution. Every kernel mapping, COW fault, and `.so` segment operates at **hardware virtual-memory page granularity** — historically `4 KB`, and **`16 KB`** on modern arm64 devices running a 16 KB kernel (required for Play submissions targeting API 35+; see [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) for how page size changes `mmap` alignment, ELF `LOAD` padding, and native library compatibility).

**zram is swap.** Cold anonymous pages can be compressed into a RAM-backed block device; compression ratio depends on the data and selected algorithm, so there is no portable “2–3×” figure. Faulting a zram page normally costs decompression; devices may additionally enable recompression or zram writeback, in which case I/O is possible. Clean file-backed pages can instead be dropped and later reread.

**Importance landmarks.** AMS recomputes `oom_score_adj` as component/process state changes and writes it to `/proc/<pid>/oom_score_adj`. Higher is more expendable. These are AOSP landmarks, not exhaustive fixed bands: Android 17 can ladder visible processes through 100–199 and previous processes through 700–799.

| `oom_score_adj` | State | Meaning |
|---:|---|---|
| −1000 / −900 | native / system | strongly protected landmarks; normally outside LMKD's app targets |
| −800 … −700 | persistent | persistent apps and their services |
| **0** | **foreground** | what the user is interacting with |
| **100** | **visible** | visible but not focused |
| **200** | **perceptible** | user is aware: foreground service, audio playback |
| **500** | **service** | a running background `Service` |
| **600** / **700** | **home** / **previous** | the launcher; the app the user was in just before |
| **900–999** | **cached** | no active components — the pool `lmkd` eats first |

**Kill.** Where PSI is supported/configured, `lmkd` uses pressure events to choose a minimum eligible adjustment and selects from processes at or above that importance threshold. `oom_score_adj` eligibility comes first; optional `kill_heaviest_task` can prefer a larger resident victim and defaults off in current AOSP. PSS is diagnostic attribution, not the primary selection key. There is **no reliable callback before SIGKILL**.

**Freeze.** ✅ Android 11/API 30 introduced cached-app freezing, but use is device/configuration dependent and processes can be exempt. Android 14's documented behavior freezes eligible cached apps after a short delay (10 seconds in AOSP):

- processes are frozen **10 seconds** after entering the cached state;
- a lifecycle event (an intent, a job start, the user resuming an activity) unfreezes immediately;
- context-registered broadcasts are **queued** until unfreeze, while manifest-declared broadcasts unfreeze the app to deliver;
- the system may request GC/compaction before freezing, which can reduce or reorganize the resident working set; later reclaim may move cold anonymous pages to zram;
- when **all** of an app's processes are frozen, the system **terminates its TCP sockets**, so the server side stops sending keepalives that would wake the modem.

A frozen process cannot run timers or GC. Oneway Binder calls can queue (subject to async limits); synchronous calls can fail and may cause the frozen server to be killed, so designs that poll a cached peer are unsafe.

> Android 17 additionally applies a **Memory Limiter** to background tiers — see [14 · Performance & Memory](14-performance-and-memory.md#android-17-memory-limiter) for the app-facing consequences and exit reasons.

> 🌍 **Real-world analogy:** Think of `ActivityManagerService` (`oom_score_adj`) and `lmkd` as an **emergency triage ward during a power shortage**. Every process wears a color-coded wristband numbered `-1000` (life-support equipment: kernel/native daemons) up to `999` (discharged patients waiting in the lobby: cached apps). Ten seconds after a patient sits in the lobby, the hospital puts them in suspended animation (**cgroup freezer**: zero CPU pulse, TCP phone lines hung up, cold luggage compressed into **zram** lockers). When the generator actually stalls (**PSI memory stall threshold breached**), `lmkd` does not poll the patients for permission — it checks the highest-numbered wristbands first (`900–999`) and immediately evicts one (`SIGKILL`) to keep the operating room (`oom_score_adj = 0`, foreground app) running at 120 Hz.

#### Step-by-Step State Trace: Process Lifecycle → `oom_score_adj` → Freezer → `lmkd` Reclaim

| Step | User / System Trigger | AMS Component State | `/proc/<pid>/oom_score_adj` | cgroup Freezer & Network State | Memory & Survival Consequence |
|---:|---|---|---:|---|---|
| **1** | User taps app icon and scrolls feed | Top resumed `Activity` (`TOP`) | **`0`** (Foreground) | Unfrozen; full CPU scheduling & active sockets | Protected from normal `lmkd` sweeps; UI + RenderThread get foreground cpuset |
| **2** | User switches to a Picture-in-Picture / split window or starts music playback FGS | Perceptible (`FOREGROUND_SERVICE` / `VISIBLE`) | **`100 – 200`** (Visible / Perceptible) | Unfrozen; background or foreground-service cpuset | Strongly protected; killed only under severe system-wide thrashing |
| **3** | User presses Home (`onStop()` completes, `onSaveInstanceState` parcelled to AMS) | Previous app in recents (`LAST_ACTIVITY`) | **`700`** (Previous) | Unfrozen initially; receives `TRIM_MEMORY_UI_HIDDEN` | App should release UI/bitmap caches immediately; still warm for fast task switch |
| **4** | User opens 4 other apps; our app has zero active components | Cached (`CACHED_ACTIVITY`) for **≥ 10 s** | **`900 – 999`** (Cached) | **Frozen** (`cgroup.freeze = 1`); all threads halted; active TCP sockets terminated | Zero CPU usage; timers/coroutines pause mid-flight; cold anonymous pages compress into `zram` |
| **5** | Camera app launches; kernel reports PSI `some`/`full` memory stall > threshold | Cached victim selected by `lmkd` | **`950`** (Eligible ≥ min score) | Kernel delivers uncatchable **`SIGKILL`** (`REASON_LOW_MEMORY`) | Process vanishes without `onDestroy()`; next launch must restore from `SavedStateHandle` + Room and can inspect `ApplicationExitInfo` |

```mermaid
flowchart LR
FG["foreground · 0"] --> VIS["visible · 100"] --> PER["perceptible · 200"] --> SVC["service · 500"] --> PREV["home 600 / previous 700"] --> CACHED["cached · 900–999"]
CACHED --> FRZ["frozen cgroup<br/>(≈10 s after cached, Android 14+)"]
FRZ --> ZR["cold anonymous pages may move ↔ zram"]
CACHED --> LMK["lmkd (PSI): choose an eligible high-adj victim"]
```

### 5 · Example
```kotlin
// A process-level memory diagnostic. Java heap alone does not describe total footprint.
fun memorySnapshot(): String {
    val info = Debug.MemoryInfo()
    Debug.getMemoryInfo(info)

    // These summary keys mirror buckets printed by `dumpsys meminfo`, in kB.
    fun stat(key: String): Int = info.getMemoryStat(key)?.toIntOrNull() ?: 0

    return buildString {
        append("totalPss=${info.totalPss}kB ")          // what the system attributes to us
        append("privateDirty=${info.totalPrivateDirty}kB ")   // private dirty only; not USS/reclaim exactly
        append("java=${stat("summary.java-heap")}kB ")
        append("native=${stat("summary.native-heap")}kB ")    // software Bitmap pixels moved native in API 26
        append("graphics=${stat("summary.graphics")}kB ")     // GL/EGL buffers, textures
        append("code=${stat("summary.code")}kB ")             // mapped dex/odex/so — file-backed
        append("swap=${stat("summary.total-swap")}kB")        // swap attribution; normally zram
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **No reliable notification precedes a kill.** A trim callback may arrive earlier or not at all; treat in-memory singletons as caches and persist required state independently.
- Graphics/native allocations contribute to process/system pressure without consuming the managed heap, so a bitmap-heavy app can have a small Java heap and a large total footprint.
- `onTrimMemory` levels are advisory and delivery changed with the freezer: an app that is about to be frozen may receive `TRIM_MEMORY_UI_HIDDEN` and nothing else.
- OEM "memory managers" layer proprietary killing on top of AOSP. Field behaviour on some vendors is far more aggressive than the emulator.
- A cached process that survives is not necessarily fast to resume: it may have been compacted and swapped into zram, so the first interaction pays decompression.

### 7 · 🧠 Misconceptions
- *"No Java crash means the app was not killed."* Low-memory and other SIGKILL exits produce no Java exception. Use `getHistoricalProcessExitReasons(...)` to classify the exit rather than assuming the cause.
- *"`lmkd` always kills the biggest process."* Eligibility is driven first by `oom_score_adj`/pressure policy; an optional current-AOSP mode considers resident size among eligible tasks.
- *"Freezing is a kill."* It is the opposite — the system chose to keep you in RAM. But your threads are stopped.
- *"RSS is my attributable memory."* RSS counts shared pages in full. Use PSS for proportional attribution and USS only as an estimate of unique residency, not guaranteed reclaim.
- *"A foreground service makes me safe."* It commonly moves a process near the perceptible landmark, subject to state/policy. That is protection, not immortality.

### 8 · ✅❌ Pros & cons
| ✅ Pros of the design | ❌ Costs |
|---|---|
| Foreground/visible processes receive strong protection | Protection is not immortality; processes can still die for memory or other reasons |
| Warm app switching on memory-constrained devices | Developers must implement state restoration correctly, always |
| PSI-driven kills react to real stalls, not free-page guesses | Requires kernel PSI support; older devices fall back to `vmpressure` |
| Freezing preserves warm processes while stopping background CPU drain | Background timers, sockets and IPC to cached peers stop working |
| zram trades CPU for RAM; writeback is optional and configurable | Compression/decompression costs CPU, and enabled writeback also costs I/O/endurance |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Persist user-authored data immediately; keep `Bundle` state to identifiers | Relying on a static cache surviving to the next launch |
| Classify field restarts with `ApplicationExitInfo` | Guessing from crash-free-rate dashboards |
| Trim bitmap/graphics caches on `TRIM_MEMORY_UI_HIDDEN` | Holding full-resolution decodes while backgrounded |
| `WorkManager` / `JobScheduler` for anything that must outlive the UI | Background threads or timers in a cached process 🔴 |
| Measure PSS with the native + graphics breakdown | Watching only the Java heap in the profiler |

### 10 · 🔍 How to observe it
- `adb shell dumpsys meminfo <pkg>` — the full PSS breakdown; `dumpsys meminfo` alone ranks every process on the device.
- `adb shell dumpsys activity oom` — the live LRU list with each process's `oom_score_adj` and state.
- `adb shell cat /proc/<pid>/oom_score_adj` for one process; `adb shell dumpsys procstats --hours 3` for time-weighted history.
- `adb logcat -b all -s lmkd` — kill lines with the score they were killed at.
- `getHistoricalProcessExitReasons(...)` is the supported app API; `adb shell dumpsys activity exit-info <pkg>` is an unstable shell diagnostic whose subcommand/output can vary by release/build 🟡.
- `adb shell cmd activity make-uid-idle <pkg>` and `am send-trim-memory <pid> RUNNING_CRITICAL` to rehearse pressure paths.

### 11 · 📚 References
- <https://source.android.com/docs/core/perf/lmkd>
- <https://source.android.com/docs/core/perf/cached-apps-freezer>
- Developer guides *Manage your app's memory* and *Processes and app lifecycle* — cited by name.
- [14 · Performance & Memory](14-performance-and-memory.md#the-low-memory-killer) for the survival workflow.

---

## The rendering pipeline

🟢 **Do this:** before optimising anything, find out *which* stage missed the deadline — app, RenderThread, GPU or SurfaceFlinger. They have nothing in common but the symptom.

### 1 · In one line
A hardware-accelerated frame flows from `Choreographer` callbacks through traversal and **`RenderNode`** display-list recording, then RenderThread/HWUI/GPU work into a `Surface`/`BufferQueue`; SurfaceFlinger composes the resulting layer through HWC and/or GPU against display deadlines.

### 2 · The problem it solves
Android 4.1's Project Butter aligned more of input, animation and drawing to vsync and expanded buffering to improve frame pacing. The modern pipeline is **periodic, pipelined and deadline-driven**: app and compositor work are scheduled from display timing, but their stages overlap across different frames.

### 3 · Why it was designed this way
Three constraints. **(a)** The display consumes frames on a cadence, so production is paced from display timing. **(b)** HWC can scan out eligible layers without SurfaceFlinger rendering every pixel, so apps submit buffers plus layer metadata through `Surface`/`BufferQueue`/`SurfaceControl`. **(c)** Hardware-accelerated Views record display lists on the main thread while RenderThread issues rendering work. App and SurfaceFlinger phase offsets/deadlines arrange the pipeline, but they are configurable and can be dynamically adjusted; there is no universal millisecond separation between “VSYNC-app” and “VSYNC-sf.”

### 4 · 🏗️ How it works internally

| Stage | Owner | What happens |
|---|---|---|
| App frame signal | `DisplayEventReceiver` | wakes `Choreographer` according to the display-event/deadline schedule |
| `doFrame` | main thread | callbacks run in fixed order: **input → animation → insets animation → traversal → commit** |
| Traversal | `ViewRootImpl.performTraversals` | `measure()` → `layout()` → `draw()`; `draw()` records into `RenderNode` display lists (Compose records the same way after recomposition, which is dispatched on the Choreographer via `AndroidUiDispatcher`) |
| Sync | main + RenderThread | `syncAndDrawFrame` synchronizes the display-list tree and RenderThread state; it can itself wait rather than always returning immediately |
| HWUI | RenderThread | Skia translates display lists into GL/Vulkan commands; a buffer is dequeued from the `BufferQueue` |
| GPU | driver | executes commands asynchronously; the producer-provided acquire fence signals when writes are complete |
| Queue | RenderThread/`Surface` | queues the buffer plus its acquire fence into the `BufferQueue` |
| Compositor phase | SurfaceFlinger | latches eligible buffers for layers against its composition deadline |
| Composition | SurfaceFlinger + HWC | HWC assigns **device composition** where supported or requests **client composition** by SurfaceFlinger; overlays still consume planes, bandwidth and power |
| Present | display | the composed frame is scanned out |

**Buffers and fences.** Three-buffer operation is common, but a `BufferQueue`'s slot/dequeued counts are negotiated by producer and consumer and are not a universal fixed triple. The producer queues a buffer with an **acquire fence** that tells the consumer when writes are complete. After the consumer is done, a **release fence** governs when that slot can safely be reused. Extra buffering can improve throughput while adding latency; it cannot guarantee that one slow frame is invisible.

**Budgets.** Present intervals are 16.67 ms at 60 Hz, 11.11 ms at 90 Hz and 8.33 ms at 120 Hz, but those numbers are not a simple serial sum for main thread + RenderThread + GPU + SurfaceFlinger: adjacent frames overlap and each stage has its own deadline. Variable refresh rate and frame-rate matching further change the schedule (`Surface.setFrameRate(...)` expresses intent, not sole control).

#### One frame, traced — and where jank comes from

This 60 Hz trace is **schematic only**. Real phase offsets are device/configuration dependent, and work for adjacent frames overlaps:

```text
T = 0.0 ms   VSYNC-app  → Choreographer.doFrame(frameTimeNanos)
             ├─ CALLBACK_INPUT      : deliver batched MotionEvents
             ├─ CALLBACK_ANIMATION  : advance animators, run Compose frame clock awaiters
             └─ CALLBACK_TRAVERSAL  : ViewRootImpl.performTraversals()
                    measure → layout → draw   (draw records display lists; it does not paint)
                                    ↑ JANK #1: inflation, deep layout passes, image decoding,
                                      disk or Binder work on the main thread
T ≈ 3 ms     syncAndDrawFrame() — synchronize display lists with RenderThread
T ≈ 3–10 ms  RenderThread: dequeueBuffer(); Skia → GL/Vulkan; queueBuffer()
             with an acquire fence that may still be unsignalled
                                    ↑ JANK #2: too many draw calls/layers, expensive shaders,
                                      large texture uploads, dequeue blocked (no free buffer)
T ≈ 10–13 ms GPU executes; signals the producer-provided acquire fence
                                    ↑ JANK #3: GPU-bound frame, or the GPU is throttled/thermal
T ≈ 14 ms    VSYNC-sf → SurfaceFlinger latches the newest buffer of each layer
             HWC: overlay-capable layers go to hardware planes;
             the rest fall back to GPU (client) composition
                                    ↑ JANK #4: too many layers, unsupported formats/blending,
                                      so SurfaceFlinger must composite on the GPU
T ≈ 16.67 ms Present. ✅  If the buffer was not ready for the compositor's latch,
             the previous frame is re-presented → a dropped frame the user sees.
             After consumers finish, a release fence allows the slot to be reused.
```

| What you see in Perfetto / `gfxinfo` | The stage that missed | Typical fix |
|---|---|---|
| Long `Choreographer#doFrame` / `performTraversals` slice | main thread | flatten layouts, defer work, move I/O and IPC off the UI thread |
| Main thread short, long `DrawFrame` on RenderThread | HWUI/GPU | fewer layers and overdraw, cheaper shaders, smaller textures |
| RenderThread blocked in `dequeueBuffer` | back-pressure | the consumer (SurfaceFlinger) is behind — often GPU composition |
| Long SurfaceFlinger/composition work | client composition, HWC/display or layer-state cost | inspect composition type/fences; simplify separately composed layers/effects where evidence points |
| Frame Timeline shows the deadline missed with all app slices short | scheduler/thermal | check CPU frequency, cpuset placement and thermal tracks |

### 5 · Example
```kotlin
// FrameMetrics gives the per-stage breakdown of a real frame on a real device (API 24+),
// which is what turns "it feels janky" into "the RenderThread is the problem".
class FrameStageReporter(private val budgetMs: Float) : Window.OnFrameMetricsAvailableListener {

    override fun onFrameMetricsAvailable(
        window: Window,
        metrics: FrameMetrics,
        metricsReportsDroppedSinceLastInvocation: Int,
    ) {
        fun ms(id: Int) = metrics.getMetric(id) / 1_000_000f   // nanoseconds → ms

        val total = ms(FrameMetrics.TOTAL_DURATION)
        if (total <= budgetMs) return

        Log.w(
            "FrameStage",
            "jank ${"%.1f".format(total)}ms " +
                "input=${"%.1f".format(ms(FrameMetrics.INPUT_HANDLING_DURATION))} " +
                "anim=${"%.1f".format(ms(FrameMetrics.ANIMATION_DURATION))} " +
                "measureLayout=${"%.1f".format(ms(FrameMetrics.LAYOUT_MEASURE_DURATION))} " +
                "draw=${"%.1f".format(ms(FrameMetrics.DRAW_DURATION))} " +          // display-list recording
                "sync=${"%.1f".format(ms(FrameMetrics.SYNC_DURATION))} " +          // handover to RenderThread
                "gpuIssue=${"%.1f".format(ms(FrameMetrics.COMMAND_ISSUE_DURATION))} " +
                "swap=${"%.1f".format(ms(FrameMetrics.SWAP_BUFFERS_DURATION))} " +
                // This counts dropped FrameMetrics callback reports, not rendered frames.
                "metricsReportsDropped=$metricsReportsDroppedSinceLastInvocation",
        )
    }
}

// Registration on a background Handler minimizes reporting work on the UI thread.
private val metricsThread = HandlerThread("frame-metrics").apply { start() }

override fun onStart() {
    super.onStart()
    window.addOnFrameMetricsAvailableListener(reporter, Handler(metricsThread.looper))
}

override fun onStop() {
    super.onStop()
    window.removeOnFrameMetricsAvailableListener(reporter)
}
```

### 6 · ⚠️ Caveats & gotchas
- **A "long frame" is not automatically the main thread's fault** — app, RenderThread/GPU and compositor/display stages can each be late, and most are absent from a main-thread stack.
- A `SurfaceView` creates a separately composed layer and can affect HWC planning. A `TextureView` instead feeds a texture into the app's UI layer; it has copy/offscreen costs but is not a separate window layer like `SurfaceView`.
- `View.setLayerType(LAYER_TYPE_HARDWARE, …)` can retain an offscreen hardware layer; useful for some animations, but a persistent GPU-memory/update cost when left on without evidence.
- At 120 Hz presents are 8.33 ms apart and app deadlines are tighter, even though pipeline stages overlap. Code that met 60 Hz deadlines may miss at high refresh.
- Frame timing measured with the profiler attached, or on a debug build, is not the frame timing users get.

### 7 · 🧠 Misconceptions
- *"Hardware-accelerated rendering happens entirely on the UI thread."* The UI thread records/updates the scene; RenderThread and the GPU perform later work. Software-rendered paths differ.
- *"Triple buffering removes jank."* Additional buffering can improve pipeline utilization and adds latency; a consistently late producer still misses presents.
- *"SurfaceFlinger always composites with the GPU."* HWC validates a mix of device and client composition based on the current layer stack and hardware capabilities.
- *"`invalidate()` redraws the screen."* It schedules a traversal on the next vsync — the frame boundary, not the call site, is where the work happens.
- *"Compose bypasses this."* Compose performs recomposition/layout/draw work within the same app frame/root rendering pipeline; it still reaches RenderThread/HWUI, buffers and SurfaceFlinger.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| vsync pacing and buffered composition improve tear-free frame pacing | Missing a stage deadline can defer presentation even when other stages were short |
| RenderThread reduces coupling between scene recording and GPU submission | Synchronization/back-pressure can still reach the UI thread |
| HWC device composition can avoid some GPU client-composition work | Overlay planes and formats are limited; layer stacks can require GPU composition |
| Multiple buffers keep producer and consumer pipelined | More queued work can add latency and still cannot hide sustained slowness |
| `FrameMetrics` / Frame Timeline give per-stage attribution | Requires actually collecting it — none of it is on by default |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Attribute jank per stage (`gfxinfo framestats`, Perfetto Frame Timeline) before changing code | Randomly flattening layouts and hoping |
| Keep `onDraw`/composition allocation-free and layout shallow | Doing image decoding, disk or Binder work inside traversal 🔴 |
| Use hardware layers only for the duration of an animation | Leaving `LAYER_TYPE_HARDWARE` on permanently |
| Test on a 120 Hz device and a low-end 60 Hz device | Assuming a flagship result generalises |
| Use separate `SurfaceView`/external layers only when their semantics are needed | Stacking independently composed surfaces for convenience |

### 10 · 🔍 How to observe it
- `adb shell dumpsys gfxinfo <pkg> framestats` — per-frame stage timings straight from HWUI.
- Perfetto with `gfx`, `view`, `sched` and `freq`: main thread, RenderThread, SurfaceFlinger and the **Frame Timeline** track (expected vs actual deadline per frame) on one timeline.
- `adb shell dumpsys SurfaceFlinger` — layer/composition state; flags such as `--timestats` are release-, permission- and build-dependent 🟡.
- Developer options: *Profile GPU rendering*, *Debug GPU overdraw*, *Show refresh rate*.
- `androidx.metrics` `JankStats` for a field-grade jank signal on real users.

### 11 · 📚 References
- <https://source.android.com/docs/core/graphics>
- <https://developer.android.com/topic/performance/vitals/anr> — the responsiveness counterpart to frame timing.
- Developer guides *Slow rendering*, *Frame Timeline in Perfetto*, and the `FrameMetrics` reference — cited by name.
- [05 · Compose UI Performance](05-compose-ui-performance-and-adaptive.md) · [08 · View System & RecyclerView](08-view-system-and-recyclerview.md)

---

## Input dispatch

🟢 **Do this:** keep every touch handler trivial, and read the whole `MotionEvent` history when you draw from gestures.

### 1 · In one line
Touches and keys are read by native **`InputReader`** and routed by **`InputDispatcher`** in the `system_server` input stack, then delivered over per-window input channels. Eligible motion moves may be batched for a frame; dispatched events must be finished, and the default input-dispatch timeout is 5 seconds unless the target window supplies another timeout.

### 2 · The problem it solves
Input must be delivered to *the right window* — which depends on window geometry, z-order, focus, overlays, the IME and accessibility — and no app can be trusted to work that out for itself, or to be honest about it. It must also be delivered with low latency and back-pressure, so that a slow app cannot cause the system to buffer input indefinitely or block other apps' input.

### 3 · Why it was designed this way
Centralising in `system_server` puts targeting next to the authoritative window state (WMS), so an app cannot steal touches from another app by lying about its bounds. The per-window **input-channel pair** gives flow control and completion signaling, letting the dispatcher detect an app that stopped consuming/finishing events. The default five-second timeout makes unresponsiveness attributable, while window-specific policy can override that value.

### 4 · 🏗️ How it works internally

```text
/dev/input/event*  ──►  EventHub  ──►  InputReader thread
                                          │  maps raw evdev codes through key layout/
                                          │  character maps; emits normalized motion/key entries
                                          ▼
                                    InputDispatcher thread
                                          │  touch → the window under the pointer
                                          │  keys  → the focused window   (window state from WMS)
                                          ▼
                     InputChannel (socketpair, registered with the app's Looper epoll set)
                                          ▼
APP PROCESS   InputEventReceiver ──► ViewRootImpl input stage chain ──► View/Compose dispatch
                                          │
                                          └─ finishInputEvent(handled)  ── completion back to dispatcher
                                             ▲ default dispatch timeout expires ⇒ ANR evaluation
```

**Batching and vsync.** For batchable motion sources, multiple move samples can be consumed with a frame and exposed through one `MotionEvent`'s **history** (`getHistorySize()`, `getHistoricalX/Y(...)`). Keys, non-batchable sources and some delivery paths do not follow that rule. Touch resampling toward frame time exists, but depends on source/device/configuration 🟡. Drawing code should consume history when it is present.

**Object pooling.** `MotionEvent`/`KeyEvent` come from a pool (`obtain()`/`recycle()`). The instance handed to your listener is recycled after dispatch: storing it and reading it later returns another gesture's data. Copy what you need, or `MotionEvent.obtain(event)` to take your own.

**The ANR, precisely.** Responsiveness is tracked by `InputDispatcher`, not by `onClick` itself. A connection whose oldest dispatched event is not finished before its effective timeout can be declared unresponsive. If the main thread is blocked in Binder, disk, a lock or an earlier message, the input timeout is the symptom; the stack shows where the thread is when traces are captured.

### 5 · Example
```kotlin
// ✅ Consume history when present: high-rate touch sources can provide several samples
// in one callback. Drawing only the final point discards those intermediate coordinates.
class InkView(context: Context) : View(context) {

    private val path = Path()
    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        style = Paint.Style.STROKE; strokeWidth = 6f; strokeJoin = Paint.Join.ROUND
    }

    override fun onTouchEvent(event: MotionEvent): Boolean = when (event.actionMasked) {
        MotionEvent.ACTION_DOWN -> {
            path.moveTo(event.x, event.y)
            true                                  // claim the gesture, or you get no MOVEs
        }
        MotionEvent.ACTION_MOVE -> {
            for (i in 0 until event.historySize) {          // intermediate samples first…
                path.lineTo(event.getHistoricalX(i), event.getHistoricalY(i))
            }
            path.lineTo(event.x, event.y)                    // …then the current one
            invalidate()                                     // schedules a traversal on the next vsync
            true
        }
        MotionEvent.ACTION_UP -> { performClick(); true }
        MotionEvent.ACTION_CANCEL -> true
        else -> super.onTouchEvent(event)
    }

    override fun performClick(): Boolean = super.performClick()
}
```

### 6 · ⚠️ Caveats & gotchas
- **If this View returns `false` from `ACTION_DOWN`, it normally forfeits that gesture** and will not receive its later `MOVE`/`UP`.
- Never retain a `MotionEvent` past the handler; it is recycled. Use `MotionEvent.obtain(event)` if you must keep it.
- Touch targets below the recommended 48 dp are difficult for many users; use `TouchDelegate` (Views) or padding/`minimumInteractiveComponentSize` (Compose).
- Under gesture navigation, edge gestures have system priority unless a permitted exclusion region applies; exclusion is limited and should be rare.
- An ANR trace's main-thread stack shows *where the thread is now*. The cause may be an earlier message, a lock holder, or a blocked Binder call into a busy `system_server`.

### 7 · 🧠 Misconceptions
- *"Every touch sample becomes a callback."* Batchable moves can carry multiple samples in history; batching is not universal.
- *"The 5 seconds is for my `onClick`."* It is for **acknowledging the event**, measured by the dispatcher.
- *"Input is delivered by the OS directly to my View."* It arrives on a socket, is read by the `Looper`, passes through `ViewRootImpl`'s input stages (including the IME stage), and only then reaches your view tree.
- *"Input always queues and replays after a freeze/ANR."* Events may queue briefly, be canceled/dropped, or disappear when the process is killed. Never build semantics around replay.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Targeting lives with authoritative window state — apps cannot steal input | Focus/overlay bugs must be debugged in `dumpsys input`/`window`, not in your app |
| Per-window channels give flow control and precise attribution | A prolonged main-thread stall can become an input ANR attributed to your window |
| Batching can amortize high-rate motion delivery | Paths that assume batching or ignore available history behave inconsistently |
| The default 5 s timeout converts an unresponsive connection into a reportable event | The reported waiting event is often a symptom, not the root cause |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Do work in the handler only if it is trivially bounded; otherwise offload appropriately | Blocking network/disk or unbounded synchronous IPC inside `onTouchEvent`/`onClick` 🔴 |
| Use `historySize` for anything drawn from a gesture path | Sampling only the latest coordinate |
| Use `GestureDetector`/`ViewConfiguration` thresholds | Hand-rolled slop and fling constants |
| Instrument main-thread stalls (see [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md)) | Waiting for Play Vitals to tell you |

### 10 · 🔍 How to observe it
- `adb shell dumpsys input` — devices, input channels, focused window, and pending/unresponsive connections.
- `adb shell getevent -lt` — raw evdev events with timestamps, before any framework interpretation.
- `adb shell dumpsys window` — focus, touchable regions and z-order when events go to the "wrong" window.
- ANR traces via `adb bugreport`: the `Input dispatching timed out` reason names the window and the waiting event.
- Perfetto `input` + `view` categories to see delivery, the frame it landed in, and what the main thread was doing.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/anr>
- AOSP *Input* documentation (`inputflinger`, `InputReader`/`InputDispatcher`) and the `MotionEvent` reference — cited by name.
- [08 · View System & RecyclerView](08-view-system-and-recyclerview.md) for touch dispatch through the view tree.

---

## Handler, Looper & MessageQueue at the OS level

🟢 **Do this:** remember that the main thread is normally **asleep in `epoll_wait`** — everything it does is a wake-up you can account for.

### 1 · In one line
A `Looper` is not a spin loop: `MessageQueue.next()` blocks through native `epoll_wait` on a wake eventfd plus registered descriptors. Enqueuing writes the eventfd only when the poller must wake; sync barriers let asynchronous frame work overtake queued synchronous messages.

### 2 · The problem it solves
A UI thread must service several fundamentally different sources — timed messages from Java, vsync signals from the display, input from a socket — with low latency and *zero* CPU while idle. Polling in a loop would burn battery; one blocking read per source would need a thread per source and reintroduce all the locking the single-threaded UI model exists to avoid.

### 3 · Why it was designed this way
The single-threaded UI model avoids general cross-thread locking around view mutation and gives lifecycle/input work a serial order. The wait must be multiplexed, and frame scheduling needs ordering beyond plain FIFO. `epoll` provides the first; a sync barrier blocks synchronous messages while allowing eligible asynchronous messages through. It cannot preempt the callback already running, and other asynchronous work can still precede traversal.

### 4 · 🏗️ How it works internally

| Piece | Mechanism |
|---|---|
| `Looper.loop()` | `for (;;) { msg = queue.next(); msg.target.dispatchMessage(msg) }` |
| `MessageQueue.next()` | computes the timeout to the next due message, then calls `nativePollOnce(ptr, timeoutMs)` |
| `nativePollOnce` | native `Looper::pollOnce` → **`epoll_wait`** on an eventfd (the wake fd) plus every registered fd |
| Registered fds on a windowed app main thread | input-channel and `DisplayEventReceiver` descriptors, among others; native readiness drives delivery |
| `enqueueMessage` | inserts by `when` (timestamp order); if the queue was blocked, calls `nativeWake` → `write()` to the eventfd |
| Binder transactions | arrive on **Binder threads**, not here; `ApplicationThread` posts them onto the main `Handler` so lifecycle callbacks run on the UI thread |
| `postSyncBarrier()` | inserts a message with a **null target**; `next()` then skips synchronous messages and returns the first **asynchronous** one until the barrier is removed |
| `Choreographer` / `ViewRootImpl` | frame delivery uses asynchronous messages/callback queues; ViewRoot traversal is scheduled with a sync barrier so queued synchronous work cannot pass it |
| `IdleHandler` | runs only when the queue is empty *or* the next message is not yet due — on a busy thread it may never run |

Three consequences that explain real bugs:

- **`post {}` changes ordering, not cost.** A block posted to the main `Looper` still runs on the main thread and still blocks input, vsync callbacks and lifecycle dispatch for its duration.
- **One slow message starves everything.** Between `dispatchMessage` entry and exit, the thread cannot poll — no input, no frame, no posted lifecycle callback.
- **`Handler.createAsync(looper)`** (API 28+) creates a handler whose messages bypass sync barriers. Useful in rare cases; dangerous by default, because it lets your work overtake frame production.

### 5 · Example
```kotlin
// A main-thread stall detector built on the Looper's own instrumentation. This is the
// mechanism behind BlockCanary-style tools: setMessageLogging brackets every dispatch.
// Debug builds only — the printer runs on every message.
object MainThreadStallWatcher {

    private const val STALL_THRESHOLD_MS = 300L

    fun install() {
        var startedAtMs = 0L
        var current: String? = null

        Looper.getMainLooper().setMessageLogging { line ->
            when {
                line.startsWith(">>>>> Dispatching") -> {   // a message is about to run
                    startedAtMs = SystemClock.uptimeMillis()
                    current = line
                }
                line.startsWith("<<<<< Finished") -> {      // …and it just finished
                    val elapsed = SystemClock.uptimeMillis() - startedAtMs
                    if (elapsed >= STALL_THRESHOLD_MS) {
                        // 300 ms spans about 18 frame intervals at 60 Hz and 6% of 5 seconds.
                        Log.w("Stall", "main thread blocked ${elapsed}ms by $current")
                    }
                    current = null
                }
            }
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- `setMessageLogging` costs a string concatenation per message — never ship it enabled.
- `IdleHandler` is not "later": on a busy main thread idle may never arrive, so deferred initialisation hidden behind it can be delayed indefinitely.
- Posting a sync barrier without removing it wedges the thread for all synchronous messages; the API for doing so is not public for good reason.
- Delayed messages retain their `Handler` and callback. If either captures an Activity/View tree, the delay extends that graph's lifetime.
- `Looper.myQueue()` on a thread with no Looper throws; worker threads need `Looper.prepare()` (or, far better, a coroutine dispatcher — see [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)).

### 7 · 🧠 Misconceptions
- *"The main thread spins."* It sleeps in `epoll_wait` and consumes no CPU until something wakes it.
- *"The message queue is strictly FIFO."* It is time-ordered, and async messages behind a sync barrier overtake ordinary ones.
- *"Vsync and input are Java messages."* They arrive as fd events in the same `epoll` set, dispatched by native code.
- *"`Handler` is a scheduler."* It is a same-process, same-thread queue that dies with the process. Durable scheduling is `WorkManager`/`AlarmManager`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Zero CPU while idle; one thread multiplexes timers, input and vsync | Everything is serialised behind whatever is running now |
| Single-threaded UI removes locking from the entire view layer | A single slow callback degrades input, frames and lifecycle at once |
| Sync barriers give frames priority without a second thread | Non-obvious ordering that surprises people reading the queue |
| Message reuse (`Message.obtain`, pool of ~50) avoids per-post allocation | Pooled objects must not be retained after dispatch |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Use coroutines with `Dispatchers.Main` for UI work and `Default`/`IO` for the rest | `Handler.post {}` as a "make it fast" reflex 🔺 |
| Cancel owned callbacks/jobs with lifecycle cleanup (use `removeCallbacksAndMessages` only on a Handler you own) | Long `postDelayed` chains holding view references |
| Keep individual main-thread messages under a few milliseconds | Batching "one big init" onto the main thread at startup |
| `WorkManager` for anything that must survive the process | `postDelayed` for background scheduling 🔴 |

### 10 · 🔍 How to observe it
- Perfetto/`atrace` `view` + `sched`: each main-thread message appears as a slice; long ones are visually obvious.
- `adb shell dumpsys activity <pkg>` shows framework process/activity state, but it does not provide a stable inventory of arbitrary app `Handler` queues.
- StrictMode (`detectCustomSlowCalls`, `detectDiskReads`) with `penaltyLog` catches main-thread offenders in development.
- The `MainThreadStallWatcher` above in debug builds; `JankStats` in the field.

### 11 · 📚 References
- AOSP `frameworks/base/core/java/android/os/MessageQueue.java` and `system/core/libutils/Looper.cpp` on cs.android.com — cited by name.
- The `Handler`, `Looper` and `MessageQueue` API references — cited by name.
- [13 · Concurrency & Background Work](13-concurrency-and-background-work.md) for the API-level treatment.

---

## Storage & filesystem

🟢 **Do this:** store app data in your own directory, and reach everything else through a **URI** you were granted.

### 1 · In one line
Android uses **file-based encryption**, splitting app data into **credential-encrypted (CE)** storage whose keys are unavailable until unlock and **device-encrypted (DE)** storage available during **Direct Boot**; app-private paths are isolated by UID/SELinux, while shared content is increasingly mediated through `MediaStore`, SAF and URI grants.

### 2 · The problem it solves
Full-disk encryption forced an unpleasant choice: until the user typed their PIN, *nothing* worked — no alarms, no accessibility services, no incoming calls beyond the emergency dialler. Meanwhile the old shared `/sdcard` model gave any app with one broad permission the ability to read every other app's photos, documents and downloads, and to leave orphaned files behind forever.

### 3 · Why it was designed this way
FBE (Android 7.0; **required on devices launching with Android 10+**) encrypts files with per-file keys that can be unlocked independently, which is what makes the CE/DE split possible: DE keys are available at boot so the device can be useful before unlock, while CE keys — and therefore all real user data — remain unavailable until credentials are entered. It also makes multi-user and work profiles genuinely separable, because protection is no longer a single boot-time password. On the shared-storage side, the shift from paths to URIs moves permission checking to a **single mediated point**: a URI can carry a scoped, revocable, per-grant right, whereas a path implies ambient authority over everything reachable from it.

### 4 · 🏗️ How it works internally

| Area | Mechanism |
|---|---|
| CE storage | `/data/user/<userId>/<pkg>` (`/data/data/<pkg>` is the user-0 alias) — the default for `Context` file APIs; keys unlocked at first credential entry |
| DE storage | `/data/user_de/<userId>/<pkg>` — reached via `createDeviceProtectedStorageContext()`; available in Direct Boot |
| Direct Boot | components marked `android:directBootAware="true"` may run before unlock; `ACTION_LOCKED_BOOT_COMPLETED` fires first, `ACTION_BOOT_COMPLETED` after unlock; `UserManager.isUserUnlocked()` tells you where you are |
| Isolation | normal apps get an app UID plus an SELinux app context/MLS categories; mount namespaces and filesystem policy hide other apps' private data |
| Shared storage | Android 11 reintroduced **FUSE + MediaProvider** and deprecated `sdcardfs`; new Android 11 devices with kernel 5.4+ cannot use `sdcardfs`, while some upgraded devices can layer FUSE over it |
| Scoped storage | enforced for target API 30+: app-specific directories remain private; shared media is accessed through `MediaStore`/app permissions, and arbitrary user-chosen documents through SAF or a granted URI |
| Grants | `FileProvider` + `FLAG_GRANT_READ_URI_PERMISSION` for outgoing shares; `ContentResolver.takePersistableUriPermission(...)` to keep an incoming SAF grant across reboots |

**Why paths are being retired.** A `content://` URI carries an authority, document identity and a grant checked when the provider opens it. It works across profiles and cloud providers that have no filesystem path and can be revoked. FUSE/path performance is workload- and device-dependent: random shared-storage I/O can pay mediation overhead, while tuned sequential or passthrough paths may be comparable.

### 5 · Example
```kotlin
// Two storage decisions that people usually get wrong: what belongs in DE storage,
// and how to keep access to a user-chosen document after a reboot.

class DirectBootReadyPrefs(context: Context) {
    // Only what is needed BEFORE unlock belongs here: alarm metadata, feature flags,
    // enough to render a notification. Never user content — DE data is readable
    // without the user's credential.
    private val deContext = context.createDeviceProtectedStorageContext()
    private val prefs = deContext.getSharedPreferences("boot_state", Context.MODE_PRIVATE)

    var nextAlarmAtMillis: Long
        get() = prefs.getLong("next_alarm", 0L)
        set(value) { prefs.edit { putLong("next_alarm", value) } }
}

class DocumentPicker(private val activity: ComponentActivity) {

    private val state = activity.getSharedPreferences("document_picker", Context.MODE_PRIVATE)

    private val openDocument = activity.registerForActivityResult(
        ActivityResultContracts.OpenDocument(),
    ) { uri: Uri? ->
        if (uri == null) return@registerForActivityResult
        // A temporary grant does not necessarily end with this Activity, but it is not
        // durable. Persist both the permission and the URI needed to use it later.
        activity.contentResolver.takePersistableUriPermission(
            uri,
            Intent.FLAG_GRANT_READ_URI_PERMISSION,
        )
        state.edit { putString(KEY_IMPORTED_URI, uri.toString()) }
    }

    fun pickCsv() = openDocument.launch(arrayOf("text/csv", "text/comma-separated-values"))

    // Read through the resolver — never through a reconstructed file path.
    fun readImported(context: Context): String? =
        state.getString(KEY_IMPORTED_URI, null)?.let(Uri::parse)?.let { uri ->
            context.contentResolver.openInputStream(uri)?.bufferedReader()?.use { it.readText() }
        }

    private companion object { const val KEY_IMPORTED_URI = "imported_uri" }
}
```

### 6 · ⚠️ Caveats & gotchas
- **CE files exist while locked, but their keys are unavailable.** A `directBootAware` component must use a device-protected `Context` until `UserManager.isUserUnlocked()` is true.
- A temporary SAF grant can outlive an Activity/task in some flows but is not durable across all lifecycle/reboot cases. For long-term access, take a persistable grant **and** store the URI; the provider/user can still revoke or remove the document.
- Never persist a `file://` path derived from a URI. The document may live in a cloud provider, another profile, or be renamed.
- `MANAGE_EXTERNAL_STORAGE` (All files access) is policy-restricted on Play and rejected for most app categories — design for scoped storage rather than requesting it.
- Cache directories are reclaimed by the system under storage pressure without warning; never keep anything you cannot recreate in `cacheDir`.
- Encryption at rest protects the locked-device threat model. Once your process can decrypt data, compromise of that process/session can expose plaintext — see [18 · Security & Privacy](18-security-and-privacy.md).

### 7 · 🧠 Misconceptions
- *"Encrypted means unreadable while running."* Once the user unlocks, CE data is transparently readable **by your UID**. FBE protects across the lock boundary, not against your own process.
- *"Direct Boot means my app runs before unlock."* Only components explicitly marked `directBootAware`, and only with DE data.
- *"Scoped storage removed shared storage."* It mediated it: `MediaStore` and SAF still reach shared content, with per-item permission.
- *"`/sdcard` is an SD card."* It is a path on internal storage, mediated by FUSE/MediaProvider.
- *"App-private files need encryption."* They are already encrypted at rest and unreadable by other apps; add crypto for threats that survive that, not by reflex.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Per-file keys make CE/DE and per-user separation possible | Two storage areas to reason about, and a lifecycle event between them |
| Direct Boot keeps alarms, accessibility and calls working before unlock | `directBootAware` components must be written against DE-only data |
| URI grants are scoped, revocable and provider-agnostic | More ceremony than opening a path, and grants must be persisted deliberately |
| FUSE + MediaProvider allow policy changes without a kernel change | Performance varies by workload/device; random mediated I/O can be slower, while passthrough/sequential paths may be close 🟡 |
| App data isolation hides other apps' directories entirely | Debugging tools that assumed a global view stopped working |

### 9 · 🎯 When to use / avoid
| Use | Instead of |
|---|---|
| `filesDir`/Room/DataStore for app data (CE by default) | Writing app data to shared storage "so it survives uninstall" 🔴 |
| DE storage for the minimum needed pre-unlock | Putting user content in DE for convenience 🔴 |
| SAF (`OpenDocument`, `CreateDocument`) for user-chosen files | Requesting broad storage permissions |
| `MediaStore` for photos/video/audio the user should see | Writing media to arbitrary directories |
| `FileProvider` + a grant to share a file with another app | Passing a `file://` URI (throws `FileUriExposedException`) 🔴 |

### 10 · 🔍 How to observe it
- `adb shell run-as <pkg> ls -l /data/user/0/<pkg>` — your CE tree; add `/data/user_de/0/<pkg>` for DE.
- `adb shell dumpsys package <pkg> | grep -E "dataDir|legacy"` — the resolved data directories.
- `adb shell dumpsys activity providers` and `dumpsys content` can expose provider/grant state; fields and permissions vary by build 🟡.
- `adb shell sm list-volumes` for storage-volume state; MediaProvider package/service diagnostics vary by release and device.
- Reboot without unlocking, then `adb logcat`, to test Direct Boot paths for real.

### 11 · 📚 References
- <https://source.android.com/docs/security/features/encryption/file-based>
- Developer guides *Support Direct Boot*, *Data and file storage overview*, *Storage access with SAF* — cited by name.
- [11 · Data & Persistence](11-data-and-persistence.md) · [18 · Security & Privacy](18-security-and-privacy.md)

---

## Power management

🟢 **Do this:** record the thermal state and CPU placement next to every performance number, or the number means nothing.

### 1 · In one line
Android suspends the SoC aggressively when idle; wakelocks delay suspend, Doze and standby buckets defer/batch app work, device-specific scheduler/cgroup policy influences CPU placement, and thermal throttling changes performance over time.

### 2 · The problem it solves
A phone spends much of its life with the screen off but must still deliver messages, alarms and scheduled work with low standby drain. Uncoordinated timers would repeatedly wake the CPU/modem. A benchmark that ignores placement, clocks and heat is likewise difficult to reproduce.

### 3 · Why it was designed this way
Android suspends aggressively when no wakeup source requires the SoC to remain active. Wakelocks make userspace requests attributable by UID. Doze and standby policy then batch/defer eligible work. CPU placement and frequency are device policy (scheduler, task profiles/cgroups, topology and OEM tuning), not a universal “background equals little cores” rule. Thermal APIs expose enough state for apps to reduce sustained work before severe throttling.

### 4 · 🏗️ How it works internally

| Layer | Mechanism |
|---|---|
| Kernel | autosleep: with no active **wakeup source**, the kernel suspends. Wakeup sources are held by drivers and, on behalf of userspace, by `PowerManagerService` |
| Framework wakelock | `PowerManager.WakeLock` (`PARTIAL_WAKE_LOCK` keeps the CPU alive with the screen off); PMS holds a kernel wakeup source while any userspace lock is held, and attributes time to the holding UID |
| Doze | under screen-off, unplugged idle conditions the device enters light/deep idle according to platform/device policy; jobs, ordinary alarms, network and app wakelock activity are restricted, with maintenance windows |
| App standby buckets | `ACTIVE` → `WORKING_SET` → `FREQUENT` → `RARE` → `RESTRICTED`, assigned from usage; the bucket caps job/alarm frequency (`UsageStatsManager.getAppStandbyBucket()`) |
| CPU frequency | governor/EAS behavior is device-specific; load, boost policy and thermals influence frequency, so short bursts may see different clocks |
| Core placement | task profiles/cgroups/cpusets can restrict process/thread groups. `Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)` changes Linux niceness; it does **not by itself** move the thread to a cpuset |
| Thermal | `getThermalHeadroom(forecastSeconds)` returns a forecast where **1.0 is the severe-throttling threshold** and values may exceed 1.0; listeners report `THERMAL_STATUS_*` |

**Why placement and heat invalidate comparisons.** Niceness, scheduling group/cpuset, core topology, clocks and thermal state are separate variables. A background-priority thread merely has a less favorable nice value unless system policy also changes its task profile. Compare traces and repeated measurements under controlled foreground/thermal conditions rather than attributing a result to “big” or “little” cores by assumption.

### 5 · Example
```kotlin
// WorkManager owns the execution wakelock for doWork(); do not acquire a redundant one.
// Sample thermal headroom at coarse work-unit boundaries and back off when needed.
class OfflineExportWorker(
    appContext: Context,
    params: WorkerParameters,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        val power = applicationContext.getSystemService(PowerManager::class.java)
        var lastThermalSampleAtMs: Long? = null
        var headroom = Float.NaN

        for (chunk in chunks()) {
            if (isStopped) return Result.retry()

            // Official API contract: calls more frequent than once per second can return NaN.
            // 1.0 is the severe-throttling threshold; values can be greater than 1.0.
            val nowMs = SystemClock.elapsedRealtime()
            if (lastThermalSampleAtMs == null ||
                nowMs - lastThermalSampleAtMs!! >= THERMAL_SAMPLE_INTERVAL_MS
            ) {
                headroom = if (Build.VERSION.SDK_INT >= 30) {
                    power.getThermalHeadroom(FORECAST_SECONDS)
                } else Float.NaN
                lastThermalSampleAtMs = nowMs
            }

            if (!headroom.isNaN() && headroom > 0.85f) {
                // 0.85 is this app's early-backoff policy, not a platform threshold.
                return Result.retry() // configure an appropriate WorkManager backoff policy
            }
            encode(chunk)
        }
        return Result.success()
    }

    private companion object {
        const val FORECAST_SECONDS = 10
        const val THERMAL_SAMPLE_INTERVAL_MS = 1_000L
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- A wakelock keeps the **CPU** awake. It does not stop `lmkd` from killing you, does not exempt you from Doze deferral, and does not keep the network up.
- `getThermalHeadroom` is a forecast. The API documents `NaN` when called more often than about once per second; sample at coarse work-unit boundaries.
- A device on a charger never enters Doze, so background behaviour tested on a plugged-in desk device is not the behaviour users get. Force it with `dumpsys deviceidle`.
- Standby buckets are invisible until they bite: an app the user opens rarely lands in `RARE`/`RESTRICTED` and its jobs are throttled far below what testing showed.
- Record process state, thread niceness, actual CPU scheduling/frequency and thermal state for benchmarks. Running foreground removes one major confounder but does not pin a universal cpuset or clock.

### 7 · 🧠 Misconceptions
- *"Doze only blocks network."* It defers alarms, jobs, syncs and wakelocks too; network is just the most noticed.
- *"A foreground service is exempt from everything."* It changes importance and Doze treatment, not physics or thermal limits, and it carries its own permission/type policy.
- *"Battery drain is measured per app."* Attribution is per **UID**, aggregated over wakelocks, CPU time, wakeups, radio and sensors — shared UIDs and system-triggered work blur the picture.
- *"The CPU runs at its advertised clock."* It runs where the governor, the cpuset and the thermal budget put it — often not on a big core, often not at boost.
- *"Releasing a wakelock in `onDestroy` is enough."* `onDestroy` is not guaranteed. Acquire with a timeout and release in `finally`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Aggressive suspend plus batching enables low standby drain | Background code must be written to be deferrable |
| Wakelocks make battery blame attributable per UID | A leaked wakelock is one of the most damaging bugs you can ship |
| Standby buckets adapt limits to real usage | Behaviour varies per user and is hard to reproduce |
| Thermal APIs let apps degrade deliberately | Requires designing a degraded mode at all |
| Task profiles/cpusets can protect foreground responsiveness | Policy varies by device; background benchmarks need observed placement |

### 9 · 🎯 When to use / avoid
| Use | Instead of |
|---|---|
| `WorkManager` with constraints (charging, idle, unmetered) | A `PARTIAL_WAKE_LOCK` plus a loop 🔴 |
| `setExactAndAllowWhileIdle` / `AlarmManager` only for true user-visible deadlines | Exact alarms for periodic sync (they defeat batching) |
| `getThermalHeadroom` to shed work in long compute/camera/game loops | Ignoring heat and letting the system throttle mid-frame |
| Macrobenchmark on a foreground, unplugged, thermally settled device | Microbenchmarks on a background thread 🔺 |
| `dumpsys deviceidle force-idle` in CI to test Doze paths | Assuming plugged-in behaviour generalises |

### 10 · 🔍 How to observe it
- `adb shell dumpsys power` — wakefulness, active wakelocks and their owners.
- `adb shell dumpsys batterystats --charged <pkg>` (after `--reset`) → **Battery Historian** for the timeline.
- `adb shell dumpsys deviceidle` (`force-idle`, `step`, `unforce`) and `adb shell am set-standby-bucket <pkg> rare` to rehearse restricted states.
- `adb shell cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq` 🟡 (path varies) and Perfetto's `freq`, `sched` and thermal tracks for the truth about placement and clocks.
- `adb shell dumpsys thermalservice` — current status and thresholds.

### 11 · 📚 References
- Developer guides *Optimize for Doze and App Standby*, *App Standby Buckets*, and the `PowerManager` / thermal API references — cited by name.
- AOSP *Power management* documentation — cited by name.
- [13 · Concurrency & Background Work](13-concurrency-and-background-work.md) · [14 · Performance & Memory](14-performance-and-memory.md#battery--network-efficiency)

---

## Security enforcement

🟢 **Do this:** protect exported components declaratively, and validate caller identity/permission inside every exported Binder method before clearing identity.

### 1 · In one line
Enforcement is layered: normal apps run under app UIDs and SELinux domains with seccomp filters; verified boot protects the OS chain; Android Keystore can use KeyMint in a TEE or StrongBox; framework services combine Binder caller identity with permissions, AppOps and operation-specific policy.

### 2 · The problem it solves
Every app on the device is potentially hostile, may be updated by someone else's release process, and runs code you never reviewed. There is no administrator to consult, no per-app VM, and no acceptable per-call security interpreter budget. Enforcement must therefore be cheap, mandatory and impossible for the calling app to influence.

### 3 · Why it was designed this way
The layering is deliberate defence in depth, and each layer answers a different question. **DAC (UID)**: can this process touch this file? **MAC (SELinux)**: is this *domain* permitted to touch this *type*, even if it is root? **seccomp**: is this syscall in the app's allowed set at all? **Verified boot**: is the code enforcing all of the above the code Google/the OEM signed? **Binder identity + permissions + AppOps**: is this specific caller allowed this specific operation *right now*, given what the user has toggled and whether the app is in the foreground? A single mechanism could not cover that range — file permissions cannot express "only while in the foreground", and a framework check cannot stop a compromised native process.

### 4 · 🏗️ How it works internally

| Layer | Detail |
|---|---|
| UID / GID | normally each installed package gets an appId from 10000 upward; effective UID is `userId × 100000 + appId`. Multi-process packages share it, legacy shared-UID packages are an exception, and isolated processes receive separate ephemeral identities |
| SELinux | every process runs in a domain (`untrusted_app`, `priv_app`, `platform_app`, `isolated_app` for `android:isolatedProcess`); every file and service has a type; the policy is mandatory and applies to root |
| seccomp | the Zygote installs a syscall filter during specialisation, so app processes cannot reach syscalls the platform never intends them to use |
| Verified boot | AVB validates the boot chain; **dm-verity** verifies system/vendor blocks against a signed hash tree *as they are read*, with rollback protection |
| Keystore / KeyMint | hardware-backed keys are generated/used inside a TEE or StrongBox and expose handles rather than key material; support/security level must be queried. `setIsStrongBoxBacked(true)` requests StrongBox and can fail when unavailable |
| Framework check | described below |

**How a permission is actually checked** — `ACCESS_FINE_LOCATION` is representative:

```text
App: fusedLocationClient.requestLocationUpdates(...)
  └─ client-side Context.checkSelfPermission() may pre-check (advisory only)
  └─ Binder transaction into system_server
         └─ driver stamps caller UID/PID  ← unforgeable
         └─ service: checkPermission("android.permission.ACCESS_FINE_LOCATION", pid, uid)
                └─ PermissionManagerService: is it granted for that package/user?
         └─ AppOpsManager.noteOp(OPSTR_FINE_LOCATION, uid, package, attributionTag, …)
                └─ user toggles, foreground/background state, one-time grants,
                   automatic revocation, and the access record for the privacy dashboard
         └─ additional gates: is there a foreground requirement? a role? a device policy?
  ⇒ result, or SecurityException  — and the access is attributed to the *calling* package
```

Two framework-side rules follow from this, and both are routinely violated:

- **`Binder.clearCallingIdentity()` is a loaded gun.** After clearing, `getCallingUid()` returns *your* UID, so any permission check now passes as *you*. Forget the `restoreCallingIdentity()` in a `finally`, or clear before you validated the caller, and you have built a confused deputy that lends your privileges to any app that calls you.
- **`Context.checkCallingPermission()` fails deliberately for local calls.** With no Binder transaction in progress there is no caller, so it returns `PERMISSION_DENIED`. Use `checkCallingOrSelfPermission` only where you genuinely intend "or me", and never as a way to make the check stop complaining.

### 5 · Example
```kotlin
// An exported bound service that authorises its callers. Everything here relies on the
// Binder driver having stamped the transaction — nothing depends on the client's honesty.
class ReceiptService : Service() {

    private val binder = object : IReceiptService.Stub() {

        override fun exportReceipt(orderId: String): ParcelFileDescriptor {
            // 1. Is the caller allowed the operation at all?
            if (checkCallingPermission(PERMISSION_EXPORT) != PackageManager.PERMISSION_GRANTED) {
                throw SecurityException("caller lacks $PERMISSION_EXPORT")
            }

            // 2. Which package is it, really? UID → packages, from PackageManager, not the client.
            val callingUid = Binder.getCallingUid()
            val callerPackages = packageManager.getPackagesForUid(callingUid).orEmpty()
            if (callerPackages.none { it in ALLOWED_PARTNERS }) {
                throw SecurityException("uid $callingUid is not a partner app")
            }

            // 3. Only now drop to our own identity to touch our own files — and restore it.
            val token = Binder.clearCallingIdentity()
            return try {
                ParcelFileDescriptor.open(receiptFile(orderId), ParcelFileDescriptor.MODE_READ_ONLY)
            } finally {
                Binder.restoreCallingIdentity(token)   // never optional
            }
        }
    }

    override fun onBind(intent: Intent): IBinder = binder

    private companion object {
        const val PERMISSION_EXPORT = "com.shop.permission.EXPORT_RECEIPT"
        val ALLOWED_PARTNERS = setOf("com.partner.accounting")
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **A granted permission is not the end of the check.** AppOps, foreground state, roles, device policy and package visibility can each deny an operation that `checkSelfPermission` says is granted.
- Hardware-backed keys protect **key material**, not the plaintext you decrypt into your own heap. An attacker running as your UID sees the plaintext.
- Rooted/modified software or an unlocked boot chain can weaken device integrity and attestation, but unlocking alone is not the same as granting every app root. Treat a compromised client as untrusted and enforce consequential authorization on a server.
- `getPackagesForUid` can return several packages (shared UID 🔵 or the same UID reused); check membership, do not take `[0]`.
- An exported component with no manifest permission or operation-specific authorization is reachable by other apps. Binder caller identity is available inside incoming Binder calls; asynchronous component callbacks delivered by the framework must rely on manifest/API-specific identity mechanisms instead.

### 7 · 🧠 Misconceptions
- *"Permissions are the sandbox."* The sandbox exists first; permissions are narrow, revocable exceptions granted on top of it.
- *"The caller's UID can be spoofed."* It cannot — the driver stamps it. What fails is code that never reads it.
- *"SELinux only matters to OEMs."* It is why your app cannot read another app's data even when file modes look permissive, and why some `/proc` and `/sys` reads that worked years ago now fail.
- *"StrongBox is just a flag."* It requires hardware; requesting it on a device without a secure element fails, so you need a fallback path.
- *"Encrypting locally protects the user from me being compromised."* It protects data at rest against a different threat model. Be precise about which one you are addressing — see [18 · Security & Privacy](18-security-and-privacy.md).

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Kernel enforcement has low marginal overhead and is mandatory | Denials surface as opaque `SecurityException`s or EACCES far from the cause |
| Layers fail independently: one bypass is rarely sufficient | Diagnosis spans UID, SELinux, seccomp, AppOps and package visibility |
| Per-call Binder identity enables precise service-side authorization | Exported surfaces still need manifest and/or operation-specific checks |
| Hardware-backed key material resists extraction from the app/OS | A compromised client may still invoke allowed key operations; availability and attestation vary |
| Verified boot anchors measured OS integrity | Unlocking permits alternate software and changes the trust/attestation model |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Protect exported components with manifest permissions; check `getCallingUid()`/permissions in exported Binder methods | Assuming an exported service is internal because only your app normally calls it 🔴 |
| Define a `signature`-level permission for app-to-app APIs within your own suite | Ad-hoc package-name checks alone (package names are not identities; signatures are) |
| Clear the calling identity only after authorisation, and restore in `finally` | `clearCallingIdentity()` at the top of a method 🔴 |
| Enforce authorisation on your server | Trusting a client-side check for anything that matters |
| `setUserAuthenticationRequired` + Keystore for keys that must follow the lock state | Rolling your own key storage in SharedPreferences 🔴 |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package <pkg>` — declared/granted permissions, appId, signatures, exported components.
- `adb shell cmd appops get <pkg>` — the AppOps mode for every operation your app has touched.
- `adb logcat | grep -i avc` — SELinux denials (`avc: denied { … } scontext=… tcontext=…`).
- `adb shell dumpsys package queries` 🟡 for package-visibility filtering decisions.
- `adb shell ps -AZ | grep <pkg>` — the SELinux context your process actually runs in.

### 11 · 📚 References
- AOSP *Security* documentation: application sandbox, SELinux, verified boot, and the Keystore/KeyMint guides — cited by name.
- Developer guides *Permissions on Android*, *App ops*, *Android Keystore system* — cited by name.
- [18 · Security & Privacy](18-security-and-privacy.md) · [23 · Authentication & Identity](23-authentication-and-identity.md)

---

## Package management & install

🟢 **Do this:** test install, update and restore as three separate flows — they are not the same code path and they fail differently.

### 1 · In one line
For Play delivery, an **AAB** is turned into device-specific split APKs. Installation uses a transactional `PackageInstaller` session that PackageManager validates and commits; an update kills the package's running processes so they cannot continue with stale code/resources and package state.

### 2 · The problem it solves
A single universal APK carries every density, every ABI and every language for every device, so users download tens of megabytes they can never use, and developers cannot ship optional features without paying for them on every install. Installation also has to be *transactional*: a device that loses power mid-install must not end up with a half-written app, and a package whose signature does not match the installed one must never silently replace it.

### 3 · Why it was designed this way
Splits move packaging decisions to **delivery time**: Play generates a device-specific APK set from one upload. Sessions stage, validate and atomically commit a coherent base+split set. On update, existing mappings may continue to refer to old inodes, but keeping the process alive would mix old code/resources and in-memory package state with the newly installed version. PackageManager therefore kills the package and lets the next component start cleanly.

### 4 · 🏗️ How it works internally

| Step | What happens |
|---|---|
| Build | AGP produces an **AAB**; Play (or `bundletool`) derives **base + config splits** (density, ABI, language), **feature modules** and **asset packs** |
| Session | `PackageInstaller.createSession(...)` → `openWrite()` streams APKs → `commit()`. Transactional staging is guaranteed; the concrete staging path/layout is an implementation detail 🟡 |
| Parse | PMS parses the manifests of base and splits, reconciles them, and rejects mismatched or inconsistent sets |
| Verify | APK signing is verified and updates must match the installed identity (or accepted rotation lineage). Android 16 QPR2 added **developer-verification** APIs/testing; announced regional enforcement begins in September 2026 |
| Policy | `minSdk`/`targetSdk` gates apply — from 31 Aug 2026, Play requires phone/tablet new apps and updates to target **API 36+** (other form factors have separate floors) |
| Prepare code | ART/PackageManager prepares code according to the install scenario; a supplied profile can guide compilation when the installer/platform consumes it |
| Commit | appId assigned (or preserved), permissions reconciled, data directories created, `ACTION_PACKAGE_ADDED` / `ACTION_PACKAGE_REPLACED` broadcast |
| Update | every process of the package is killed; components restart cold on next use |

**Splits at runtime.** A feature module's code is **not present** until it is installed, so `Class.forName`/direct references into it fail on a device that never downloaded it. `SplitInstallManager` requests it, and `installedModules` is the honest way to ask what is actually there. Config splits are transparent — but they are also why "it works on my device" can hide a missing-language or missing-ABI bug.

**What an update does to a running app.** The process is killed, so in-memory state and pending `Handler` work disappear and running services stop. Foreground-service notification/restart details follow service/system policy; do not assume continuity across replacement.

### 5 · Example
```kotlin
// Feature modules mean "this code might not exist yet". Treat the module boundary as an
// availability check, not as an import.
class CheckoutLauncher(private val context: Context) {

    private val splitInstallManager = SplitInstallManagerFactory.create(context)

    fun openCheckout(onReady: () -> Unit, onProgress: (Int) -> Unit, onFailed: () -> Unit) {
        if (MODULE_CHECKOUT in splitInstallManager.installedModules) {
            onReady()                                  // already on the device
            return
        }

        val request = SplitInstallRequest.newBuilder()
            .addModule(MODULE_CHECKOUT)
            .build()

        val listener = object : SplitInstallStateUpdatedListener {
            override fun onStateUpdate(state: SplitInstallSessionState) {
                if (MODULE_CHECKOUT !in state.moduleNames()) return
                when (state.status()) {
                    SplitInstallSessionStatus.DOWNLOADING -> {
                        val total = state.totalBytesToDownload()
                        if (total > 0) onProgress((100 * state.bytesDownloaded() / total).toInt())
                    }
                    SplitInstallSessionStatus.INSTALLED -> {
                        splitInstallManager.unregisterListener(this)
                        onReady()
                    }
                    SplitInstallSessionStatus.FAILED,
                    SplitInstallSessionStatus.CANCELED -> {
                        splitInstallManager.unregisterListener(this)
                        onFailed()
                    }
                    else -> Unit
                }
            }
        }
        splitInstallManager.registerListener(listener)

        splitInstallManager.startInstall(request)
            .addOnFailureListener {
                splitInstallManager.unregisterListener(listener)
                onFailed()
            }
    }

    private companion object { const val MODULE_CHECKOUT = "checkout" }
}
```

### 6 · ⚠️ Caveats & gotchas
- **An update kills the process**, and `onDestroy` is not delivered. State that only exists in memory at that moment is lost — same design rule as low-memory kills.
- Fresh install, update and backup-restore are three different states. Restore in particular can hand your app a database from an older schema on a device that never ran the old code.
- Dynamic feature code is absent until installed, and the confirmation flow can require user interaction (large downloads over mobile data).
- Package visibility (`<queries>`) filters what `PackageManager` will tell you; missing entries look like "the app is not installed".
- `INSTALL_FAILED_UPDATE_INCOMPATIBLE` almost always means a signing-identity mismatch — a different keystore or a debug build over a release install.
- Test device-specific APK sets with `bundletool`/`adb install-multiple` (and Play test tracks where appropriate); a universal APK alone is not representative of Play delivery.

### 7 · 🧠 Misconceptions
- *"Users install my APK."* Play installs a *set of split APKs* derived from your AAB for that specific device.
- *"An update is seamless."* It is a process kill plus a cold start, with new code and new resources.
- *"Feature modules are lazy imports."* They are downloads that can fail, be declined, or be removed later.
- *"Signing identity is checked only on the first install."* PackageManager verifies every install/update and requires the installed identity or an accepted rotation lineage. Verified-boot integrity is a separate mechanism.
- *"`targetSdk` is a compatibility hint."* It selects enforced behaviour, and Play sets a hard floor for what you may publish.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Splits cut download and install size substantially | "What the user actually installed" differs from what you build locally |
| Sessions make install atomic and multi-APK-coherent | More moving parts to reason about when an install fails |
| Signature and rotation rules make hijacking an installed app hard | Key management mistakes are unrecoverable |
| A consumed Baseline Profile can compile critical paths before early launches | Timing depends on installer/platform; compilation costs time and profiles need maintenance |
| Feature modules keep rarely used code off most devices | Every call site needs an availability path |

### 9 · 🎯 When to use / avoid
| Use | Instead of |
|---|---|
| AAB + config splits (the default) | Universal APKs for Play distribution |
| Feature modules for genuinely optional, large, rarely used flows | Splitting core screens and adding failure paths everywhere 🔺 |
| `PackageInstaller` sessions for a legitimate in-house installer | Encouraging sideloading flows in a consumer app |
| `getInstallSourceInfo()` when install provenance matters | Trusting a client-side "am I from Play?" check alone |
| Testing with `bundletool` device-specific APK sets | Testing only the universal build |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package <pkg>` — version, splits, signatures, permissions, install source, dexopt state.
- `adb shell pm path <pkg>` — every APK actually installed (base + splits).
- `adb shell pm list packages -f --user 0`, `adb shell pm install-existing`, `adb shell cmd package …` for installer-side experiments.
- `adb logcat -s PackageManager -s installd -s dex2oat` during an install or update.
- `adb shell pm set-developer-verification-result …` 🟡 (Android 16 QPR2+) to rehearse verification outcomes before enforcement begins.

### 11 · 📚 References
- <https://android-developers.googleblog.com/2025/09/android-16-qpr2-beta-2-is-here.html> — developer verification and the testing command.
- Developer guides *Android App Bundle*, *Play Feature Delivery*, *APK signature scheme v2/v3/v4*, and the `PackageInstaller` reference — cited by name.
- [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) · [20 · Firebase & Google Play Services](20-firebase-and-play-services.md)

---

## How to explore this yourself

🟢 **Do this:** verify every platform claim — including the ones in this chapter — on a device, before you build a decision on it.

### 1 · In one line
Four tools answer almost every internals question: **`adb shell service list` / `dumpsys`** for live state, **Perfetto** for timing across processes, **`logcat -b events`** for framework decisions, and **cs.android.com** for the code that produced all three.

### 2 · The problem it solves
Platform behaviour is version-, vendor- and configuration-dependent, and second-hand explanations (including blog posts and this chapter) go stale. Without a way to check, teams argue from memory and ship fixes for problems they never confirmed.

### 3 · Why it was designed this way
Android's diagnostic surface exists mostly for platform/device developers, so it is powerful but often unstable. `dumpsys` invokes each service's dump implementation, exposing that service's current view. Perfetto combines ftrace, atrace/TrackEvent and other data sources on a common clock, allowing app, RenderThread, `system_server`, GPU-related and SurfaceFlinger evidence to be correlated.

### 4 · 🏗️ How it works internally

| Question | Command |
|---|---|
| What services exist? | `adb shell service list` · `adb shell dumpsys -l` · `adb shell cmd -l` |
| Process state, importance, LRU | `adb shell dumpsys activity` (`processes`, `oom`, `activities`, `broadcasts`, `providers`) |
| Windows, focus, insets, rotation | `adb shell dumpsys window` |
| Package, permissions, splits, dexopt | `adb shell dumpsys package <pkg>` |
| Memory | `adb shell dumpsys meminfo <pkg>` · `dumpsys procstats` |
| Frames | `adb shell dumpsys gfxinfo <pkg> framestats` · `dumpsys SurfaceFlinger` |
| Input | `adb shell dumpsys input` · `adb shell getevent -lt` |
| Power | `adb shell dumpsys power` · `dumpsys batterystats` · `dumpsys deviceidle` · `dumpsys thermalservice` |
| Framework decisions over time | `adb logcat -b events` (`am_proc_start`, `am_kill`, `am_anr`, `am_low_memory`) |
| Cross-process timing | Perfetto (`ui.perfetto.dev` → record → open the trace) |
| Available trace categories | `adb shell atrace --list_categories` |

**A useful default Perfetto capture** — app + framework + kernel in one file:

```bash
adb shell perfetto -o /data/misc/perfetto-traces/trace.pftrace -t 15s \
  sched freq idle am wm gfx view binder_driver dalvik input res
adb pull /data/misc/perfetto-traces/trace.pftrace
```

**Reading AOSP.** On `cs.android.com` the four trees that answer most questions are: `frameworks/base` (the Java framework and `system_server`), `frameworks/native` (SurfaceFlinger, `libbinder`, `inputflinger`), `art/` (runtime, GC, `dex2oat`), and `system/core` (`init`, `libutils`, `lmkd`). Search by class name, then use the *blame* view — a commit message usually explains the constraint the code exists to satisfy far better than the code does.

### 5 · Example
```kotlin
// A suspend function can resume on another thread, so use an async trace section.
// A thread-local trace { } section must begin/end on the same thread.
class CartRepository(private val api: CartApi, private val dao: CartDao) {
    private val nextTraceCookie = AtomicInteger()

    suspend fun refresh(cartId: String): Cart {
        val cookie = nextTraceCookie.incrementAndGet()
        Trace.beginAsyncSection("CartRepository.refresh", cookie)
        return try {
            val remote = api.fetchCart(cartId)
            dao.upsert(remote.toEntity())
            remote.toDomain()
        } finally {
            Trace.endAsyncSection("CartRepository.refresh", cookie)
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`dumpsys` output is not an API.** Field names and formats change between releases; never parse it in shipping code.
- Synchronous `trace {}`/begin-end sections are thread-local. Use paired async sections with a collision-safe cookie for work that can suspend or cross threads.
- Some data needs `userdebug`/root: `/sys/kernel/debug/binder/`, several `procstats` details, and most kernel tracing beyond the standard categories.
- Long Perfetto captures produce enormous traces; use 10–20 s windows around a reproduced symptom instead.
- AOSP `main` is not what is on the device. Check the branch that matches the device's build, and remember Mainline modules ship independently.
- The act of measuring changes the measurement: a debug build, an attached profiler and `setMessageLogging` all move the numbers.

### 7 · 🧠 Misconceptions
- *"Internals are for platform engineers."* They are for anyone who has to explain a field bug that contradicts the SDK contract.
- *"If it is in AOSP, my device does it."* Vendor patches, kernel differences and configuration overrides are all real.
- *"The trace proves causation."* It proves ordering and duration. Causation still needs a hypothesis and a controlled change.
- *"A hidden API I found in source is usable."* Non-SDK interface restrictions block most of them at runtime, and the ones that work today are removed tomorrow.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Turns platform arguments into evidence in minutes | Output is unstable and mostly undocumented |
| Perfetto correlates app, framework, kernel and GPU on one clock | Traces are large and require practice to read |
| `dumpsys` is exactly what the service believes | Some of it requires privileged builds |
| Source + blame explains *why*, not just what | AOSP `main` may not match the device |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Reproduce the symptom, then capture a short trace around it | Recording 5 minutes and hoping to find it |
| Confirm a suspected mechanism with `dumpsys` before changing code | Applying a remembered fix from a blog post |
| Add `trace()` sections around your own suspicious paths | Guessing where the time went from log timestamps |
| Cite the AOSP file and branch when you write the bug up | "I read somewhere that Android does X" |
| Keep exploration in debug builds and internal tooling | Shipping reflection into `frameworks/base` 🔴 |

### 10 · 🔍 How to observe it
This section *is* block 10 for the whole chapter — every table above is the observation surface. The one habit worth adding: capture a **baseline** trace of a healthy device and a healthy app, so that when something regresses you are comparing against evidence instead of intuition.

### 11 · 📚 References
- <https://source.android.com/docs/core/graphics> and <https://source.android.com/docs/core/perf/lmkd> as examples of the AOSP pages that document each subsystem's own debugging surface.
- `perfetto.dev` documentation and the developer guide *System tracing overview* — cited by name.
- `cs.android.com` (Android Code Search) — cited by name.
- [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) for turning these captures into field telemetry.

---

## Precise definitions

| Term | Precise definition | Why the distinction matters |
|---|---|---|
| **Interpreted** | ART executes a method's dex bytecode without AOT/JIT code for that method. | The correctness baseline; uncompiled paths may start here, but a fresh install can already have installer-supplied profile compilation. |
| **JIT** | ART compiles selected hot methods to native code in the current process at runtime; runtime usage can also be recorded in the app profile. | JIT code dies with the process, while profile data can guide later AOT compilation. |
| **AOT** | `dex2oat` compiles selected methods to native code before that process executes them, producing OAT/ODEX plus VDEX and optionally an app image. | Startup-critical code can be native on first launch only when the install path has compiled an applicable profile; compilation remains per-method/per-split. |
| **RSS** | Resident Set Size: resident pages mapped by the process, each counted in full. | Useful for residency, but double-counts shared Zygote/boot-image pages and is poor attribution. |
| **PSS** | Proportional Set Size: private resident pages plus each shared resident page divided among sharers. | A proportional diagnostic/attribution metric reported by `dumpsys meminfo`; it is not LMKD's primary victim-selection key. |
| **USS** | Unique Set Size: private resident pages. | Approximates uniquely resident footprint; killing a process does not make it an exact reclaim guarantee. |
| **Process** | An OS address space with process credentials, `oom_score_adj`, an ART heap (for managed app code) and Binder state; ordinary app processes are forked from a Zygote. | The unit of scheduling/accounting/death; packages can use multiple processes and legacy packages can share a UID. |
| **Thread** | A schedulable execution context inside a process, sharing its address space; subject to niceness, scheduler policy and any assigned task profile/cpuset. | Priority and CPU placement are separate, device-specific controls; setting background niceness alone does not move a thread to little cores. |
| **Task** | A **framework** concept: an ordered stack of activities that the user perceives as one journey, managed by `ActivityTaskManagerService`. Nothing to do with an OS task. | Overloaded term: in Linux docs "task" means a thread. On Android, "task" means the back stack in Recents. |
| **Binder node / proxy** | The **node** is the object living in the server process; the **proxy** (`BinderProxy`) is the client-side handle to it, valid only in the process that received it. | Explains why you cannot pass a proxy through a non-Binder channel, and why `linkToDeath` is per-proxy. |
| **Transaction** | One Binder call routed by the driver; synchronous calls have a reply, oneway calls do not. Requests and replies use the destination process's transaction arena. | The ~1 MiB−2-pages mapping is shared by live allocations in each process, not granted independently to every call. |
| **CE / DE storage** | Credential-Encrypted data is decryptable only after the user unlocks; Device-Encrypted data is available from boot. | Determines what a `directBootAware` component may touch before first unlock. |
| **Kernel wakeup source vs partial wakelock** | The kernel suspends when no **wakeup source** is active; a `PARTIAL_WAKE_LOCK` is a userspace request that makes `PowerManagerService` hold one on your behalf, attributed to your UID. | "Wakelock" in a battery report means the attributed userspace lock, not the kernel primitive. |
| **`oom_score_adj`** | The current kernel adjustment range, −1000…1000, written by AMS to `/proc/<pid>/oom_score_adj`; higher means more eligible under pressure. | It is a policy landmark, not a deterministic kill order by itself. The obsolete `oom_adj` used a different −17…15 scale. |
| **zram** | A compressed block device normally kept in RAM and used as swap for anonymous pages. | Most faults cost decompression, but optional device-configured zram writeback means “never touches flash” is too absolute. |
| **Jank vs ANR vs process death** | Jank = a frame missed its present deadline. ANR = an input/broadcast/service timeout detected by the framework. Process death = SIGKILL from `lmkd`/an update, with no exception at all. | Three different tools, three different owners; conflating them sends teams to the wrong evidence. |
| **HAL vs driver** | The **driver** is kernel code owning the hardware; the **HAL** is a userspace, vendor-implemented interface (AIDL/HIDL 🔵) the framework talks to. | Explains why camera/audio/sensor behaviour can differ per OEM on the same Android version. |

---

## 🧩 Design patterns in play

```mermaid
classDiagram
    class AppClient
    class BinderProxy
    class BinderDriver
    class Stub
    class FrameworkService
    AppClient --> BinderProxy : holds remote handle
    BinderProxy --> BinderDriver : transact(Parcel)
    BinderDriver --> Stub : routes to node + Binder thread
    Stub --> FrameworkService : dispatches the real method
```

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| AIDL `Stub` / `Proxy` | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | The client calls a local object that stands in for a remote one, with an identical interface, and forwards the call. | Subject = the AIDL interface · Proxy = generated `Proxy` (owns a `BinderProxy`) · RealSubject = the service behind `Stub` · Transport = `/dev/binder`. Dependency direction: client → interface ← service. |
| Framework permission checks at the Binder boundary | [Protection Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) 🟡 approximate | Access is checked before a privileged operation, which resembles Protection Proxy, but the check commonly lives in Stub dispatch/service implementation rather than the client-side stand-in. | Guard = service dispatch/method permission + AppOps checks · Subject = privileged operation · Client = calling UID · Kernel MAC remains a separate layer. |
| `getSystemService()` + `SystemServiceRegistry` | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical over IPC | `ActivityManager`, `PowerManager`, `PackageManager` present a small, local-looking API over a Parcel/Binder protocol. | Facade = the manager class in your process · Subsystem = the framework service + driver · Client = app code. The facade *owns* the `BinderProxy`; the app never sees it. |
| `ServiceManager` name lookup | [Service Locator](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md) 🟡 approximate | A central registry resolves a name to a capability. It is **not** dependency injection: the caller pulls, and the dependency direction is app → locator. | Locator = `servicemanager` (Binder handle 0) · Key = service name · Service = the node · Client = the manager façade. |
| `Handler` + `Message` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | Work is packaged as an object, queued, and executed later by a receiver on another thread. | Command = `Message`/`Runnable` · Invoker = `MessageQueue`/`Looper` · Receiver = the target `Handler` · Client = whoever posted. |
| `ClientTransaction` lifecycle delivery | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | `system_server` sends lifecycle **items** the app executes in order, rather than calling methods directly. | Command = lifecycle item · Invoker = the client lifecycle manager in `system_server` · Receiver = `ActivityThread` · Queue = the main `Looper`. |
| `Message.obtain()` / `MotionEvent.obtain()` / `Parcel.obtain()` | [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ✅ canonical | Instances are recycled through a fixed-size free list to avoid allocation on the hottest paths. | Pool = the static free list (`Message` pool ≈ 50) · Reusable = the event/message/parcel · Client = framework and app code. This is why retaining a dispatched `MotionEvent` is a bug. |
| SurfaceFlinger composition choice | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) 🟡 approximate | Per frame, composition is done by hardware overlay or by GPU depending on layer properties — interchangeable algorithms behind one step. The strategy is chosen by policy, not injected. | Context = SurfaceFlinger · Strategies = HWC device composition / GPU client composition · Selector = the Hardware Composer's capability query. |
| `Choreographer` frame callbacks | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) 🟡 approximate | Callbacks subscribe to the vsync signal — but delivery is ordered by callback **type** and can be overtaken via sync barriers, which a plain Subject/Observer does not model. | Source = `DisplayEventReceiver` · Registry = `Choreographer`'s per-type callback queues · Observers = input/animation/traversal/commit callbacks. |
| `ViewRootImpl` input stages | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | Each stage may consume the event or forward it to the next (native pre-IME → IME → view stage → synthetic). | Handlers = the `InputStage` chain · Request = `InputEvent` · Terminator = `finishInputEvent` (the ACK the dispatcher is waiting for). |
| Zygote fork | [Prototype](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) 🟡 approximate | A fully initialised template is copied to make new instances — but the copy is OS `fork()` with copy-on-write, not a `clone()` method on an object. | Prototype = the Zygote process · Copy = the app process · Shared state = preloaded pages · Specialiser = the Zygote/AMS protocol. |
| `PackageInstaller.Session` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) 🟡 approximate | Parts are staged incrementally and the product is produced on `commit()`; it is really a transactional unit-of-work with builder ergonomics. | Builder = the session · Parts = written APKs · Director = the installing app/Play · Committer = PMS + `installd`/`artd`. |
| `BitmapFactory` | **not** the GoF Factory Method 🔴 | It is a **static factory façade**: no subclass overrides a creation method to vary the product. | Static creator = `BitmapFactory` · Product = `Bitmap` · Configuration = `BitmapFactory.Options`. |
| `Binder` | **not** the GoF Adapter, despite "wrapping" IPC 🔴 | Binder is the endpoint/transport and lifetime/identity model; it does not convert one incompatible domain interface into another. | The generated AIDL client object is a **Proxy**; `Binder`/`BinderProxy` supply the IPC substrate. |

---

## 🎤 Senior-level questions

- **Q1 · Why did Android invent Binder instead of using pipes, sockets or System V IPC?**
  **A.** Local sockets can expose peer credentials, but Binder integrates identity into every transaction and adds transferable object handles, kernel-tracked reference/death semantics, fd translation, standard thread dispatch and synchronous priority inheritance. Its payload path uses one copy into a driver-managed target mapping rather than the conventional socket double copy. The trade-off is a fixed AOSP transaction mapping of **1 MiB minus two pages per process**, shared by live request/reply allocations, so large or concurrent traffic can surface as `TransactionTooLargeException`.

- **Q2 · Why fork from a Zygote instead of starting a runtime per app?**
  **A.** Because loading the runtime, verifying/initializing framework classes, decoding resources and linking common libraries is expensive to repeat and would not share initialized memory. Forking gives both: clean pages remain physically shared copy-on-write until a process writes them. The cost is fork-safety discipline, and a write creates a private page for that process while the copy remains mapped.

- **Q3 · Why is ART a hybrid of interpreter, JIT and AOT rather than one of them?**
  **A.** Dalvik's interpreter/trace-JIT paid warm-up repeatedly; Android 5/6 ART emphasized install-time AOT, increasing install/OTA time and code storage. Android 7 introduced interpreter + JIT + profile-guided AOT so compilation follows observed hot paths. Baseline Profiles supply selections before organic usage exists, but the installer/platform must still compile them; exact first-launch timing depends on the delivery path.

- **Q4 · A user reports "the app restarted itself" but there is no crash in Crashlytics. What happened and how do you prove it?**
  **A.** Do not infer a cause from the missing Java crash. The process may have been low-memory killed, signaled, updated, force-stopped, terminated natively, or lost with a reboot. Query `ActivityManager.getHistoricalProcessExitReasons(...)` on the next launch and inspect reason/description/trace and recorded PSS/RSS where available. Regardless, restore UI state from saved state and user-authored data from durable storage.

- **Q5 · Production shows `TransactionTooLargeException` only during rotation and backgrounding. Diagnose it.**
  **A.** `onSaveInstanceState`'s `Bundle` is marshalled through Binder to `system_server` for restoration state. The AOSP transaction mapping is **1 MiB minus two pages per process and shared by live allocations**, so failure can be intermittent; lifecycle transitions are a common point where oversized state is finally marshalled. Look for failed-Binder-transaction logs, then save identifiers/positions and rehydrate durable data.

- **Q6 · Perfetto shows dropped frames but the main thread looks idle. Where do you look?**
  **A.** At the other three stages. RenderThread may be blocked in `dequeueBuffer` (back-pressure from SurfaceFlinger), the GPU may be the bottleneck (long fence wait, expensive shaders, big texture uploads), or HWC may have fallen back to **client composition** because the layer stack got too complex — which shows up as a long SurfaceFlinger slice, not as app work. Check the Frame Timeline track for whether the app or SurfaceFlinger missed its deadline, then the `freq`/thermal tracks before concluding anything about app code.

- **Q7 · An app's background timer stops firing but the app resumes instantly when opened. What is happening?**
  **A.** It may be the cached-app freezer. Android 11 introduced support, but enablement/exemptions are device-configurable; Android 14 documents freezing eligible cached apps after about 10 seconds. Frozen threads run no callbacks/coroutines/GC, while lifecycle/job work unfreezes the app. When all processes are frozen, TCP sockets are terminated. Durable work belongs in `WorkManager`/`JobScheduler`.

- **Q8 · Why can an app get `OutOfMemoryError` on a device with 3 GB free?**
  **A.** The managed heap has an app-class ceiling (`getMemoryClass()`), and a large allocation may require a contiguous region. Since Android 8.0/API 26, software Bitmap pixels are native allocations; hardware bitmaps use hardware/graphics buffers. Free system RAM therefore does not guarantee a particular managed/native allocation succeeds. `largeHeap` raises the managed ceiling and can enlarge GC/working-set cost; it is not a leak fix.

- **Q9 · Your app ANRs on input dispatch, and the ANR trace's main thread is sitting in `BinderProxy.transactNative`. Whose bug is it?**
  **A.** The blocked service may be the root bottleneck: correlate the server Binder thread, locks, concurrent ANRs and Watchdog/system-server evidence. But the app still owns avoidable blocking on its main thread; move or cache the operation where the API permits rather than assuming every framework call can safely be relocated.

- **Q10 · A microbenchmark says a function takes 4 ms; in the app it takes 1 ms. Why?**
  **A.** Scheduling state and thermals differ. Background niceness lowers scheduling priority but does not itself select a cpuset; system task profiles may separately restrict CPUs. Frequency/boost policy, actual core placement and heat can all change across runs. Record them in Perfetto, run the app foreground, stabilize the device, and report the benchmark's compilation/process conditions rather than assuming a “little-core” cause.

- **Q11 · Why does an app update kill the running process, and what breaks because of it?**
  **A.** The process has old code/resources and in-memory package state. Even if old mapped files remain readable, continuing would mix two installed versions, so PackageManager kills the package and the next component starts against the new set. In-memory state, services and pending work disappear without `onDestroy`; durable state and idempotent restart behavior are required.

- **Q12 · An exported bound service in your app is being used by another app you did not authorise. What went wrong and how do you fix it?**
  **A.** The service was exported without a caller check. Binder *offers* the caller's UID, but nothing enforces that you look at it. Fix by declaring a `signature`-level permission and calling `checkCallingPermission()` in every method, verifying the calling package set with `getPackagesForUid()`, and only then using `clearCallingIdentity()`/`restoreCallingIdentity()` around your own privileged work — in that order. Clearing the identity before authorising is how you build a confused deputy that lends your permissions to every app on the device.

- **Q13 · Why did Android move from file paths to `content://` URIs for shared data?**
  **A.** A path cannot itself express “this document, for this app, revocably.” A content URI identifies provider-owned content and can be paired with a scoped grant, works across profiles/cloud providers and can be revoked. Scoped storage routes shared media through MediaStore permissions/policy and arbitrary documents through SAF/grants; direct-path exceptions do not restore the old ambient `/sdcard` authority model.

- **Q14 · How would you determine which garbage collector is actually running on a user's device — and why is the question not silly?**
  **A.** Read `logcat -s art`: the GC lines name the collector and the cause. It is not silly because ART ships as a **Mainline module**, so the collector follows the ART module version rather than the platform release — Concurrent Copying has been the default since Android 8, generational since Android 10, and a **Generational Concurrent Mark-Compact** collector arrived in Android 16 QPR2. Any statement of the form "Android *N* uses collector *X*" is now only approximately true.

---

## ✅ Best practices checklist

- 🔴 Treat an uncached framework manager call as potential IPC until verified; do not issue synchronous remote queries from `onBindViewHolder`, `onDraw`, or a per-frame loop.
- 🔴 Keep `Bundle`/`onSaveInstanceState` payloads to identifiers, scroll positions and small primitives — never bitmaps, lists of `Parcelable`s, or nested state graphs.
- 🔴 For remote bound services where reconnection matters, handle `DeadObjectException` and use `linkToDeath`/service callbacks; local binders and one-shot calls need different handling.
- 🔴 Protect exported components with manifest/API-specific permissions; inside exported Binder methods, validate the incoming UID/permission **before** `clearCallingIdentity()`, and restore in `finally`.
- 🔴 Design for process death: `SavedStateHandle`/`rememberSaveable` for UI state, durable storage for anything the user authored, and no reliance on statics surviving.
- 🔴 Never retain a framework-dispatched `MotionEvent`, or read a `Message`/`Parcel` after it has been recycled; copy/obtain your own instance when ownership must outlive dispatch.
- 🔴 Release wakelocks in `finally`, always with a timeout, and prefer `WorkManager` constraints to holding one at all.
- 🔴 Use `FileProvider` + a URI grant to share files; passing a `file://` URI throws, and reconstructing a path from a `content://` URI is wrong even when it appears to work.
- 🔴 Do not use hidden APIs or reflection into `frameworks/base`; non-SDK restrictions will break it and the platform owes you nothing.
- 🟠 Ship a Baseline Profile for startup and your top scroll path, and regenerate it when those paths change materially.
- 🟠 State `CompilationMode` with every startup result and let Macrobenchmark establish it; manual `pm compile --reset` restores install-like state and may reapply supplied/cloud profiles.
- 🟠 Measure memory as PSS with the native, graphics and code lines — not as Java heap alone — and classify field restarts with `ApplicationExitInfo`.
- 🟠 Attribute jank per stage (`gfxinfo framestats`, Perfetto Frame Timeline) before changing any UI code; the main thread is only one of four suspects.
- 🟠 Keep individual main-thread messages to a few milliseconds; use coroutines for offloading rather than `Handler.post {}` as a reflex.
- 🟠 Consume `MotionEvent` history when drawing from gestures, and keep touch handlers trivially bounded.
- 🟠 Put only Direct-Boot essentials in DE storage; user content belongs in CE storage.
- 🟠 Remove third-party auto-init `ContentProvider`s you do not need and initialise explicitly with App Startup.
- 🟠 Test Doze, restricted standby buckets and low-memory pressure deliberately (`dumpsys deviceidle force-idle`, `am set-standby-bucket`, `am send-trim-memory`).
- 🟠 Test fresh install, update and backup-restore as three separate flows, including missing feature modules.
- 🟠 Sample thermal headroom around long compute/camera/video work and degrade deliberately instead of being throttled mid-frame.
- 🟠 Verify platform claims on a device (`dumpsys`, Perfetto, `logcat -b events`, cs.android.com) before building a decision on them — including the claims in this chapter.

---

**Previous:** [← 18 · Security & Privacy](18-security-and-privacy.md) · **Index:** [README](README.md) · **Next:** [20 · Firebase & Google Play Services →](20-firebase-and-play-services.md)
