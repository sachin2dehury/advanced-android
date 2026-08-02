# 19 · Android Platform Internals

> Every other chapter in this guide describes an API. This one describes **the machine that API is a façade over**: the kernel, `init`, Zygote, Binder, ART, the memory manager, the frame pipeline, the input stack, storage encryption, power policy, and the package manager. Read it once and the "why" in every other chapter stops being folklore — a `Bundle` size limit, a 5-second ANR, a cold start, a mid-scroll GC pause and a killed background process all turn out to be the same handful of mechanisms seen from different angles.

**In this chapter:** [The Android stack](#the-android-stack) · [Boot & process creation](#boot--process-creation) · [system_server](#system_server--the-framework-services) · [Binder](#binder) · [ART: dex & compilation](#art-dex--compilation) · [ART memory & GC](#art-memory--garbage-collection) · [OS-side memory](#os-side-memory-management) · [Rendering](#the-rendering-pipeline) · [Input](#input-dispatch) · [Looper at OS level](#handler-looper--messagequeue-at-the-os-level) · [Storage](#storage--filesystem) · [Power](#power-management) · [Security](#security-enforcement) · [Packages & install](#package-management--install) · [Explore it yourself](#how-to-explore-this-yourself) · [Precise definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Best practices](#-best-practices-checklist)

| Honesty tag | Meaning in this chapter |
|---|---|
| ✅ Canonical | Documented in AOSP or developer.android.com. |
| 🟡 Approximate | Device-, kernel-, OEM- or ART-module-dependent. Verify on your fleet. |
| 🔵 Historical | Dalvik, `sdcardfs`, the paranoid-network patch, legacy MultiDex. |
| 🔴 Anti-pattern | Multi-megabyte `Bundle`s, hidden APIs, raw shared paths, per-frame IPC. |

Four platform constraints explain almost every design decision below. Keep them in view:

| Constraint | Mechanism it forced |
|---|---|
| RAM is small and there is no disk swap | Zygote copy-on-write sharing, PSS accounting, `lmkd`, zram, the cached-app freezer |
| Frames have a hard deadline | `Choreographer` + vsync offsets, RenderThread, triple buffering, Binder priority inheritance |
| Every app is mutually untrusted | per-app UID, SELinux domains, per-call Binder identity, FBE, verified boot |
| The device must survive a day on battery | suspend/resume, kernel wakeup sources, Doze, standby buckets, big.LITTLE cpusets, thermal throttling |

---

## The Android stack

🟢 **Do this:** when a symptom does not make sense at the SDK layer, name the layer it actually lives in before you start guessing.

### 1 · In one line
Android is a Linux kernel with a mobile-specific contract bolted on — **Binder** for IPC, **ashmem/memfd** for shared memory, **`lmkd`** for memory policy, **wakelocks** for suspend policy, per-UID network gating, and **`logd`** — with ART, `system_server` and per-UID app processes stacked on top.

### 2 · The problem it solves
Desktop Linux assumes a trusted multi-user machine with swap, a session bus, and a user who can be asked to close programs. A phone has none of that: mutually hostile apps share one user account, RAM cannot be swapped to a spinning disk, the CPU must be suspended aggressively, and there is nobody to click "quit". Plain POSIX gives no per-call caller identity, no cross-process object lifetime, no memory-pressure policy that knows which app is on screen, and no way to stop a background process from draining the battery. Every Android-specific kernel addition exists because a stock-Linux answer to one of those questions was unusable on a phone.

### 3 · Why it was designed this way
The trade-off is **policy placement**. Android pushes mechanism into the kernel (Binder driver, cgroups, SELinux, wakeup sources) but keeps *policy* in userspace where it can know about apps: `lmkd` decides who dies, `system_server` decides what "foreground" means, `netd` decides which UID may open a socket. That split is what allows the policy half to be updated — through Project Treble (vendor/system separation) and Mainline/APEX modules — without shipping a new kernel. It is also why **ART itself is an updatable module** (`com.android.art`) since Android 12: runtime behaviour can change on a device whose platform version never moved.

### 4 · 🏗️ How it works internally

| Layer | What lives there | Android-specific detail |
|---|---|---|
| Kernel | scheduler, cgroups/cpusets, page cache, SELinux, drivers | `/dev/binder` driver (upstreamed into mainline Linux), memfd (replaced `/dev/ashmem`, deprecated in Android 11), wakeup sources, PSI, eBPF per-UID network gating |
| HAL / vendor | camera, audio, sensors, graphics, radio | HIDL 🔵 (Treble, Android 8) largely superseded by **AIDL for HALs**; runs in separate vendor processes reached over `/dev/vndbinder` |
| Native daemons | `init`, `ueventd`, `servicemanager`, `vold`, `netd`, `installd`, `artd`, `logd`, `lmkd`, `statsd`, `surfaceflinger` | privileged, each with its own SELinux domain; they own the resources `system_server` brokers |
| Runtime | ART: interpreter, JIT, `dex2oat`, GC, JNI | shipped as an APEX module, updatable via Play system updates |
| Framework | `system_server` hosting ~80 services | the policy decision point for activities, windows, packages, power, input |
| Apps | one process per UID, forked from Zygote | `ActivityThread` + main `Looper` + a Binder thread pool; SDK managers are mostly proxies |

Two additions deserve naming because they show up in app-visible symptoms:

- **`logd`** — logging became a userspace daemon in Android 5.0 (previously a kernel `/dev/log` driver). Its ring buffers are finite and per-buffer; a chatty app evicts everyone's history, which is why "the logs stop just before the crash" happens.
- **Per-UID network gating** — the original "paranoid networking" kernel patch 🔵 refused `socket()` unless the process belonged to the `inet` GID. Modern devices express the same rule as eBPF programs installed by `netd`, which is how data saver, Doze network restrictions and per-app firewalling are enforced without app cooperation.

```mermaid
flowchart TB
K["Linux kernel<br/>sched · cgroups · SELinux · binder driver · memfd · PSI · wakeup sources"]
H["HAL / vendor processes (AIDL HALs)"]
N["Native daemons<br/>init · servicemanager · netd · installd · artd · logd · lmkd · surfaceflinger"]
A["ART (APEX, updatable)"]
F["system_server — framework services"]
P["App process (UID 10xxx)"]
K --> H --> N --> A --> F
F --> P
P -. "Binder transactions" .-> F
F -. "Binder / HAL IPC" .-> H
N -. "vsync + buffers" .-> P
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
    // hasSystemFeature() is answered by PackageManagerService over Binder, not by a local table.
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
| Kernel-enforced isolation costs ~nothing at runtime — no per-call security interpreter | Every cross-layer call is a context switch you cannot see in Java code |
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
- `adb shell service list` — every registered Binder service; the framework's public surface, one line each.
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
`init` starts **Zygote**, which preloads the framework's classes, resources and native libraries once, and every app process is then `fork()`ed from it — sharing those pages **copy-on-write** — which is the only reason starting an app is cheap enough to be viable.

### 2 · The problem it solves
Starting a JVM per app the desktop way means: map the runtime, load and verify several thousand framework classes, decode the framework's drawables, link `libandroid_runtime.so`, build the resource tables — before a single line of your code runs. On 2008 hardware that was seconds; on today's hardware it would still be hundreds of milliseconds **per app**, repeated for every process, with no sharing of the resulting memory. Users tap an icon and expect a frame.

### 3 · Why it was designed this way
`fork()` without `exec()` is the trick: the child inherits the parent's address space, and Linux marks the shared pages copy-on-write. Everything the Zygote initialised — the ART boot image, preloaded framework classes, preloaded resources, linked native libraries — is *already there* in the child and stays physically shared until someone writes to it. The cost of this design is a hard rule: **the Zygote must fork while effectively single-threaded**, because a forked child inherits locks held by threads that do not exist in the child. ART therefore stops its daemon threads in `ZygoteHooks.preFork()` and restarts them in the child, and the same discipline is why native libraries loaded pre-fork must be fork-safe.

### 4 · 🏗️ How it works internally

| Stage | What happens |
|---|---|
| Bootloader → kernel | Verified boot (AVB) validates the boot chain; kernel mounts partitions and starts `/system/bin/init` as PID 1 |
| `init` | Parses `init.rc` and `/system/etc/init/*.rc`: creates the property service, starts `ueventd`, `servicemanager`, `vold`, `netd`, `logd`, `surfaceflinger`, and the Zygote (`app_process`) via a `service` stanza with a trigger |
| Zygote startup | `ZygoteInit.main` maps the ART **boot image** (`boot.art`/`boot.oat` 🟡 paths move with the ART module), preloads classes listed in `preloaded-classes`, preloads framework resources and shared libraries, then forks **`system_server`** and listens on `/dev/socket/zygote` |
| Process request | `ActivityManagerService` decides a package needs a process and writes a start request to the Zygote socket |
| Fork or specialise | Without the USAP pool: Zygote `fork()`s and the child specialises. With the pool enabled, `system_server` connects to an already-forked **unspecialised app process (USAP)** and asks it to configure itself |
| Specialisation | Set UID/GID and supplementary GIDs, apply the SELinux context (`untrusted_app`), install the seccomp filter, join cgroups/cpusets, set the process name, close inherited descriptors |
| App bootstrap | `ActivityThread.main()` → `Looper.prepareMainLooper()` → `attach()` → AMS calls back `bindApplication` → **`installContentProviders()`** → `Application.onCreate()` → first component |

**Copy-on-write is the whole budget.** A freshly forked app process shares tens of megabytes of framework heap and mapped code with the Zygote; those pages count fully in RSS but are divided across sharers in PSS. Every write to a preloaded object — a mutated static, a modified framework `Drawable` constant state, a class initialiser that patches shared structures — **dirties a page and un-shares it** for the lifetime of the process, permanently.

**USAP** ✅ — the Zygote can keep a pool of pre-forked processes that have already done the app-independent part of startup, so a launch skips the fork and part of the specialisation. It is configuration-gated (`dalvik.vm.usap_pool_enabled`), so never *assume* it on a given device.

**WebView Zygote** ✅ — a specialised Zygote holding WebView's libraries and resources, so several apps embedding WebView share those pages instead of each paying for them.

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

**What a process start actually costs** 🟡 (order of magnitude, mid-range device): the `fork` itself is sub-millisecond; specialisation is a few milliseconds; the expensive part is *yours* — class loading from your dex, `ContentProvider` initialisation (every library that ships an auto-init provider runs here, before `Application.onCreate`), resource table setup, dependency-graph construction, and the first inflation or composition.

### 5 · Example
```kotlin
// Application.onCreate runs once PER PROCESS, not once per app. A `:work` process,
// a WebView service process or a crash-handler process all execute it. Initialising
// analytics/DI/logging blindly in every process is a classic hidden startup cost —
// and it dirties pages that were shared with the Zygote.
class CheckoutApp : Application() {

    override fun onCreate() {
        super.onCreate()

        // getProcessName() is API 28+; below that, read it from /proc/self/cmdline.
        val processName = if (Build.VERSION.SDK_INT >= 28) getProcessName() else packageName
        val isMainProcess = processName == packageName

        // Crash reporting belongs in every process — a crash in :work is still your crash.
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
- Mutable statics touched during startup dirty COW pages: the memory cost is real even when the object is small, because the granularity is a page.
- Zygote preloads the **framework's** classes, never yours. Baseline Profiles (see [ART: dex & compilation](#art-dex--compilation)) are the lever for your own code.
- A process that is force-stopped or killed loses everything in memory; the next launch is a full cold start, including provider init.
- Do not fork or spawn threads from JNI during library load in a way that assumes the Zygote's thread layout — the child does not inherit the parent's threads.

### 7 · 🧠 Misconceptions
- *"Each app gets a fresh VM."* It gets a **fork of a warm one**. The runtime, boot image and framework classes are already initialised and shared.
- *"Startup begins at `Application.onCreate`."* It begins at the fork; by the time your code runs, providers have already executed.
- *"USAP means process creation is free everywhere."* It is a device-configuration option, and it removes the fork cost, not your class loading.
- *"A multi-process app doubles nothing but memory."* It also doubles startup work, splits statics, and turns intra-app calls into Binder transactions.

### 8 · ✅❌ Pros & cons
| ✅ Pros of Zygote + COW | ❌ Costs |
|---|---|
| Framework classes and resources are loaded once for the whole device | Preload list is fixed at build time; your classes never benefit |
| App start is a fork, not a runtime bootstrap — milliseconds, not seconds | Fork-safety constrains the runtime (single-threaded fork, daemon restart) |
| Shared clean pages keep per-app PSS far below RSS | Any write un-shares a whole page permanently |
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
- `adb shell ps -A | grep zygote` — the 64-bit Zygote (and the WebView Zygote) on the device.
- Perfetto with the `am` and `sched` categories: the fork, the specialisation, provider init and the first frame appear as adjacent slices.

### 11 · 📚 References
- <https://source.android.com/docs/core/runtime/zygote>
- Android developer guide, *App startup time* and the *App Startup* library — cited by name.
- [14 · Performance & Memory](14-performance-and-memory.md#app-startup) for the startup optimisation workflow.

---

## system_server & the framework services

🟢 **Do this:** assume a manager call is a Binder round trip into a shared, contended process until you have proved otherwise.

### 1 · In one line
`system_server` is a single privileged process hosting the framework's ~80 services — AMS, ATMS, WMS, PMS, PowerMS, IMS, NMS — and because **almost every SDK call is a Binder call into it**, a busy `system_server` is capable of ANRing every app on the device at once.

### 2 · The problem it solves
Policy that must be consistent across all apps — which activity is on top, who owns focus, which package holds which permission, whether the screen may sleep — cannot live in the app that asks the question, because that app is untrusted and may be killed at any moment. Before a central arbiter existed, "who is in the foreground?" would have no truthful answer. Centralising the decision makes it authoritative, auditable and enforceable at a boundary where the caller's UID is known.

### 3 · Why it was designed this way
The trade-off is **consistency versus contention**. One process means one lock ordering, one source of truth, one place to enforce permissions — and one place for everything to queue up. AOSP hedges the risk rather than removing it: services keep fine-grained locks (`ActivityManagerService` and the window-manager global lock are the famous coarse ones), calls are dispatched on a Binder thread pool, and a **`Watchdog`** monitors key threads and locks — if one is stuck for ~60 s 🟡 it kills `system_server`, which the user experiences as a soft reboot. The alternative — one process per service — would multiply IPC hops for operations that touch several services at once, which is most of them.

### 4 · 🏗️ How it works internally

`SystemServer.main()` starts services in three phases — bootstrap (AMS, PowerManagerService, PackageManagerService, `installd` bindings), core, and "other" (WMS, InputManagerService, NotificationManagerService, and the long tail) — publishing each into `servicemanager` so apps can look them up by name.

| Service | Owns | You feel it as |
|---|---|---|
| `ActivityManagerService` | process records, `oom_score_adj`, services, broadcasts, providers, ANR detection | cold starts, background limits, "process died", ANR dialogs |
| `ActivityTaskManagerService` | activities, tasks, back stack, recents, launch transactions | `startActivity` latency and task/launch-mode behaviour |
| `WindowManagerService` | windows, surfaces, focus, insets, rotation, transitions | edge-to-edge insets, IME behaviour, "window not focused" input loss |
| `PackageManagerService` | parsed packages, signatures, permissions, components, package visibility | install/update behaviour, `<queries>` filtering, resolve failures |
| `PowerManagerService` | wakefulness, wakelocks, screen state, Doze coordination, thermal | wakelock accounting, screen-off behaviour, throttled work |
| `InputManagerService` | `InputReader`/`InputDispatcher`, input channels, focus-based targeting | touch delivery and the 5-second input-dispatch ANR |
| `NotificationManagerService` | posting, ranking, channels, DND, listeners | channel policy, rate limiting, notification drops |

**The key insight.** `context.getSystemService(...)` returns a manager object created by `SystemServiceRegistry` in *your* process. That manager is mostly a thin wrapper holding a `BinderProxy` to the real service. So this:

```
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
            // ONE transaction returns the whole list. Note it is also the transaction most
            // likely to hit the Binder buffer ceiling — see the Binder section.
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
- `getSystemService` returns cached per-`Context` managers; calling it repeatedly is cheap. The *methods* are what cost.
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
- `adb shell dumpsys activity anr` and `/data/anr/traces.txt` (via `adb bugreport`) for the blocked-thread evidence.
- `adb logcat -s Watchdog` — proof that `system_server` itself was stuck.
- Perfetto `binder_driver` category: your app's transaction and the `system_server` thread that served it appear on the same timeline.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/anr>
- AOSP `frameworks/base/services/java/com/android/server/SystemServer.java` on cs.android.com — cited by name (the path is stable; the line numbers are not).
- [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) for reading ANR traces properly.

---

## Binder

🟢 **Do this:** treat Binder as a **control channel** — identifiers, commands, file descriptors — and never as a data channel.

### 1 · In one line
Binder is object-oriented, kernel-mediated IPC that gives every call a **verified caller identity**, keeps cross-process object references alive by refcounting, serves calls on a **managed thread pool with priority inheritance**, and moves the payload with a **single copy** into a per-process buffer of roughly **1 MB** — which is why a large `Bundle` fails, and why it usually fails in `onSaveInstanceState`.

### 2 · The problem it solves
POSIX IPC answers none of the questions Android needs answered. A pipe or socket gives you a byte stream with no notion of *who* is calling — you would have to invent an authentication protocol per service, in userspace, with no way to stop a caller lying about its UID. It gives no object lifetime: if a client holds a "handle" to something in another process and that process dies, the client finds out by timing out. It gives no threading model: every server would hand-roll a thread pool. And it copies twice — sender → kernel buffer → receiver — which on a per-frame path is real cost. System V IPC adds global namespaces and leaked resources, which is worse on a device where processes are killed constantly.

### 3 · Why it was designed this way
Binder (inherited from BeOS/OpenBinder) puts the four expensive guarantees in the **kernel driver**, where they cannot be forged and cost one syscall:

| Guarantee | How the driver provides it | What it buys the framework |
|---|---|---|
| Caller identity | The driver stamps each transaction with the sender's real UID/PID | `Binder.getCallingUid()` is trustworthy — the entire permission model rests on it |
| Object lifetime | Per-node reference counts across processes; death notifications | `linkToDeath` instead of heartbeats; no leaked handles when a process is killed |
| Threading | Server processes register a thread pool the driver dispatches into | Services do not implement concurrency; the driver picks a free thread |
| Latency | The payload is copied **once**, from the sender directly into the receiver's `mmap`ed buffer, which the receiver maps read-only | One copy, no user-space marshalling thread, and **priority inheritance** so a low-priority server thread does not stall a UI-priority caller |

The price of the single-copy design is that the destination buffer is **fixed and shared**: one process, one region, all in-flight transactions. That single decision is the origin of `TransactionTooLargeException`.

### 4 · 🏗️ How it works internally

**The pieces.** `IBinder` is the interface; a **`Binder`** object is a local node (the server side); a **`BinderProxy`** is a handle to a node in another process (the client side). `servicemanager` is the well-known node (handle 0) that maps names → nodes, which is what `ServiceManager.getService("activity")` walks. AIDL generates two classes from your interface: a `Stub` (extends `Binder`, implements `onTransact`) and a `Proxy` (implements the interface, writes a `Parcel`, calls `transact`). `Parcel` is the wire format — it marshals primitives, `Parcelable`s, **binder objects** and **file descriptors** (which the driver translates into valid fds in the receiving process; this is how `ParcelFileDescriptor`, `SurfaceControl`, and shared-memory handoffs work).

**The numbers that bite** 🟡 (AOSP defaults; vendors can differ):

| Limit | Value | Consequence |
|---|---|---|
| Transaction buffer per process | ~**1 MB** (`1 MB − 2 pages` in `ProcessState`) | shared by *all* concurrent transactions; a moderate payload can fail when the process is busy |
| Async (`oneway`) space | half of the above | a flood of `oneway` calls fails while sync calls still work |
| Binder threads per process | 15 by default, plus the thread that joins the pool | exhaustion ⇒ callers queue; a service that blocks its Binder threads stalls its clients |
| `CursorWindow` | 2 MB | a `ContentProvider` row set larger than this fails — separately from the Binder buffer, because cursor data travels in **ashmem/memfd shared memory**, not in the transaction |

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
      └─ ioctl(binderFd, BINDER_WRITE_READ, ...)              // one syscall

KERNEL  /dev/binder
 2  Look up the target node from the handle in the proxy.
 3  Stamp the transaction with the caller's real UID/PID (unforgeable).
 4  copy_from_user() the Parcel ONCE, directly into the TARGET process's
    mmap'ed transaction buffer  ← the ~1 MB region, shared by every in-flight
    transaction in that process. Too big, or too much already in flight,
    and the transaction is rejected here → TransactionTooLargeException.
 5  Pick a free thread from the target's Binder thread pool
    (none free ⇒ queue). Raise it to the caller's priority (inheritance).

SERVER PROCESS  (Binder thread)
 6  Stub.onTransact(code, data, reply, flags)
      └─ data.enforceInterface(DESCRIPTOR)         // rejects a forged/mismatched caller
      └─ val id = data.readString()
      └─ SECURITY CHECK HERE: Binder.getCallingUid() / checkCallingPermission()
      └─ val summary = getOrderSummary(id)         // your implementation, on a Binder thread
      └─ reply.writeNoException(); reply.writeTypedObject(summary, 0)

KERNEL
 7  Copy the reply buffer back into the caller's transaction buffer; free the
    request buffer; drop the priority boost; wake the caller's thread.

APP PROCESS
 8  transact() returns; Proxy reads the reply Parcel; the value is returned.
    On failure: DeadObjectException (server gone), TransactionTooLargeException
    (buffer), or a re-thrown remote exception.
```

**Where the 1 MB applies, precisely:** at step 4, against the sum of *live* buffers in the **receiving** process. That is why the exception is intermittent and why it appears in code that did not create the data.

**Why `onSaveInstanceState` is the usual crime scene.** When an Activity is stopped, rotated or backgrounded, `ActivityThread` marshals your `Bundle` and sends it to `system_server`, which retains it so it can restore your Activity after a process death. `system_server` is *also* receiving transactions from every other app. Your bitmap or 4,000-element `Parcelable` list is copied into that shared buffer — and rejected. The stack trace points at `ActivityThread`, not at the `putParcelableArrayList` call that happened seconds earlier, and `logcat` shows `!!! FAILED BINDER TRANSACTION !!!` from the `JavaBinder` tag.

**Oneway.** `flags = FLAG_ONEWAY` makes the call fire-and-forget: the caller returns as soon as the driver accepts the transaction, and the reply path is skipped. It is *not* delivery insurance — the target may be frozen, dead, or out of async buffer space — and one-way transactions to the same node are queued and delivered one at a time 🟡, so a slow handler serialises the queue behind it.

**Death.** `binder.linkToDeath(recipient, 0)` registers for the driver's death notification; the callback arrives on a Binder thread. After death, every call throws `DeadObjectException` (a `RemoteException` subclass) until you rebind. This is the correct way to notice that a bound service's process was killed — polling `isBinderAlive()` races.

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
    K->>K: stamp UID/PID · single copy into target's ~1 MB buffer
    K->>T: dispatch + priority inheritance
    T->>S: onTransact → enforceInterface → getCallingUid check
    S-->>K: reply Parcel
    K-->>P: copy back, free buffer, wake caller
    P-->>M: OrderSummary (or DeadObject / TooLarge)
```

### 5 · Example
```kotlin
// A bound-service client that survives the server process dying — the normal case,
// because the server is subject to exactly the same lmkd policy your app is.
class OrderServiceClient(private val context: Context) {

    private var service: IOrderService? = null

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
// ❌ Broken: the saved state is marshalled through the shared ~1 MB buffer.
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
- **Your service methods run on Binder threads.** They are not the main thread and are concurrent with each other: your service implementation must be thread-safe, and it must not block, or you exhaust the pool for everyone calling you.
- **Do not call back into a client while holding a lock.** Synchronous callbacks across Binder are the classic Android deadlock (server holds lock → calls client → client calls back into server).
- `TransactionTooLargeException` is not a size assertion on *your* payload; it is a failure of the receiving process's *aggregate* buffer at that instant. A payload that works in testing fails on a loaded device.
- **Cursor data is not in the transaction.** A `Cursor` moves rows through a 2 MB `CursorWindow` in shared memory; oversized rows (a BLOB column) fail there with a different error.
- One-way calls to a **frozen** cached process queue silently; synchronous calls into one can be lethal to the recipient (the framework may kill an unresponsive frozen target rather than block you).

### 7 · 🧠 Misconceptions
- *"Binder is just serialisation."* Serialisation is the smallest part. Identity, refcounting, death notification, fd translation and thread dispatch are the reasons it exists.
- *"`oneway` avoids the buffer."* It uses a *smaller* one — half the region — and can fail on its own.
- *"The limit is 1 MB per transaction."* It is ~1 MB per **process**, shared. Your 300 KB `Bundle` fails when the process is busy and succeeds when it is not.
- *"`DeadObjectException` is a bug."* It is normal life on Android; the bug is not handling it.
- *"A UID can be spoofed over Binder."* It cannot — the driver stamps it. The mistake is *not asking*: an exported service that never calls `getCallingUid()`/`checkCallingPermission()` is open to every app on the device.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Unforgeable per-call identity ⇒ the whole permission model is cheap | Every service must actually perform the check |
| Single copy + priority inheritance keeps IPC off the jank critical path | Still a syscall + context switch: ~tens of µs, not free 🟡 |
| Refcounting and `linkToDeath` remove heartbeat protocols | Clients must implement rebinding paths |
| Kernel-managed thread pool: no server-side concurrency code | Bounded (≈15) — a blocking handler stalls all callers |
| File descriptors and shared memory pass through cleanly | Encourages the belief that large data can pass too — it cannot |

### 9 · 🎯 When to use / avoid
| Use Binder/AIDL when… | Use something else when… |
|---|---|
| Two processes must exchange **commands and small state** | Bulk data: pass a `ParcelFileDescriptor`, `content://` URI, or shared memory instead |
| You need caller identity for authorisation | The peers are in the same process: a plain interface call is millions of times cheaper |
| A long-lived cross-process object with lifetime semantics is required | Fire-and-forget notification of your own app: `LocalBroadcastManager` is 🔴 deprecated — use a `Flow`/`SharedFlow` |
| Exposing an API to other apps deliberately | You just want background work: `WorkManager` (see [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)) |

### 10 · 🔍 How to observe it
- `adb shell dumpsys binder_calls_stats` 🟡 — per-UID/per-method call counts and latencies (detailed tracking may need `adb shell cmd binder_calls_stats --enable-detailed-tracking`; availability differs on user builds).
- `adb logcat | grep -E "FAILED BINDER TRANSACTION|TransactionTooLarge"` — the marker that precedes the exception.
- Perfetto with the `binder_driver` category — client thread, driver, and the exact server thread that ran `onTransact`, on one timeline.
- `adb shell service list` to see who exists; `/sys/kernel/debug/binder/` (root/`userdebug` only) for per-process buffer and thread statistics.
- `adb shell dumpsys activity service <pkg>` for your bound-service connections and their clients.

### 11 · 📚 References
- <https://source.android.com/docs/core/architecture/ipc/binder-overview>
- The `TransactionTooLargeException`, `IBinder`, `Parcel` and `CursorWindow` API references (developer.android.com) — cited by name.
- AOSP *AIDL* documentation and `frameworks/native/libs/binder/ProcessState.cpp` — cited by name.

---

## ART: dex & compilation

🟢 **Do this:** ship a Baseline Profile, and state the `CompilationMode` next to every startup number you quote.

### 1 · In one line
ART executes **dex**, whose 16-bit method-reference index caps one dex file at **65,536 method references**, and compiles it with a **hybrid of interpretation, JIT and profile-guided AOT** — a design that exists because pure JIT was slow to warm up and pure AOT made every install and OTA painful.

### 2 · The problem it solves
Two failure modes, historically real. **Dalvik** (through Android 4.4) interpreted everything and later added a trace JIT: every launch re-warmed, and steady-state performance trailed native code badly. **ART 5.0** swung to full AOT at install: `dex2oat` compiled the entire app up front, so apps ran fast — and installs took minutes, OTAs showed the infamous "Optimising apps 1 of 312" screen for a quarter of an hour, and compiled code consumed hundreds of megabytes of storage for code that was never executed. Neither extreme is acceptable on a device with limited flash, limited battery and users who install dozens of apps.

### 3 · Why it was designed this way
The compromise, introduced in Android 7.0 and refined since, is to **compile only what is proven hot**. Cold code stays as dex and is interpreted. The JIT compiles hot methods in-process *and* records them in a profile. A background job — on idle and charging — runs `dex2oat` against that profile so the next launch starts with the right methods already native. The trade-off is honest: performance now depends on *how long the device has known your app*, which is exactly the gap **Baseline Profiles** fill by shipping a profile with the APK so the first run is already compiled. That ART is a Mainline module makes the compromise adjustable: compilation policy can change on a device without a platform release.

### 4 · 🏗️ How it works internally

**Dex.** A dex file is a set of indexed pools — strings, types, prototypes, fields, methods — followed by class definitions and bytecode. Instructions reference the pools by index, and the `invoke-*` family encodes the method index in **16 bits**. Hence the limit that has shaped Android build tooling for a decade: **65,536 method *references* per dex file** (references, not definitions — every framework and library method you *call* consumes one). MultiDex 🔵 is the answer: the build emits `classes.dex`, `classes2.dex`, … Since API 21 the runtime loads multiple dex files natively, so the legacy `androidx.multidex` library is only relevant to minSdk levels far below any supported today; `multiDexEnabled` merely permits the split. R8 attacks the same problem from the other end by removing unused methods entirely.

**Artefacts.** `dex2oat` produces up to three files per APK/split:

| File | Contains | Effect |
|---|---|---|
| `.vdex` | verified dex | verification is not repeated at every launch |
| `.odex` (OAT) | native code for the selected methods | those methods skip the interpreter and the JIT |
| `.art` | a heap image of pre-resolved classes and strings | fewer resolutions and allocations during startup |

**Compilation filters** (`adb shell cmd package compile -m <filter> -f <pkg>`): `verify` (no native code), `speed-profile` (compile profiled methods — the normal state), `speed` (compile everything), `everything` (also compile what would normally be skipped). `dumpsys package <pkg>` reports the current filter and its reason per split.

**The lifecycle of one method** — `CheckoutViewModel.loadCart()`:

```text
INSTALL
  dex2oat runs with the installer's filter. With no profile this is typically
  'verify': .vdex is written, no native code exists yet.

FIRST COLD START (no profile, no .odex)
  ART interprets loadCart() bytecode. Correct, and markedly slower than compiled code.

RUNNING (method becomes hot)
  The JIT compiles loadCart() into the in-process code cache; subsequent calls in
  THIS process run native code. The profile daemon records the method as hot in
  /data/misc/profiles/cur/0/<pkg>/primary.prof   (the JIT profile).

BACKGROUND DEXOPT (device idle + charging)
  dex2oat re-runs with -m speed-profile, reading primary.prof, and compiles the
  profiled methods only → new .odex/.vdex/.art.

NEXT COLD START
  The .odex is mmap'ed; loadCart() is native from the first invocation.
  The interpreted and JIT-warm-up phases are skipped for every profiled method.
```

**How a shipped Baseline Profile short-circuits this.** A Baseline Profile is a list of startup-critical classes and methods, generated with Macrobenchmark's `BaselineProfileRule` and packaged into the APK/AAB (`assets/dexopt/baseline.prof`). At install time the installer feeds it to `dex2oat`, so the *first* launch on a user's device already runs compiled code for the startup path — collapsing "days of background dexopt" into "immediately". Play additionally aggregates anonymised **Cloud Profiles** from the field, but those only help after your app has been in the wild for a while and only on devices/versions Play has data for.

### 5 · Example
```kotlin
// Compilation state is a benchmark input, not a detail. Measuring both modes is how
// you prove a Baseline Profile is worth its size.
@RunWith(AndroidJUnit4::class)
class CheckoutStartupBenchmark {

    @get:Rule val benchmarkRule = MacrobenchmarkRule()

    // Worst case for a user who just installed and has no profile at all.
    @Test fun startupNoCompilation() = measureStartup(CompilationMode.None())

    // What a user with a shipped Baseline Profile actually gets.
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
- **Debug builds lie about everything here.** They are not R8-processed, the JIT behaves differently, and `debuggable=true` disables optimisations. Never quote a startup number from a debug build.
- `cmd package compile` **changes device state**. A device you have manually compiled with `-m speed` is no longer representative of a user's device; reset with `cmd package compile --reset <pkg>`.
- Background dexopt requires idle **and** charging. A test device that is always plugged into a busy CI rig may never reach the compiled state; a user's phone may take a day.
- MultiDex is a *reference* limit, not a size limit: adding a small library that calls a lot of framework API can push you over. Fixing it with `multiDexEnabled` hides a code-size problem R8 should be solving.
- Reflection and dynamic class loading defeat profile-guided compilation for the code they reach, and defeat R8's ability to remove it.

### 7 · 🧠 Misconceptions
- *"ART is AOT."* / *"ART is JIT."* It is interpreter + JIT + profile-guided AOT, simultaneously, in proportions that change over the app's life on that device.
- *"Baseline Profiles compile the app."* They *seed the profile* that dexopt compiles from, targeting startup and other critical paths — not the whole app.
- *"The 64K limit is 64K methods in my code."* It is 64K method **references** per dex file, including every framework and library method you call.
- *"MultiDex slows startup."* On modern runtimes the dex split itself is not the cost; the legacy support-library path on ancient devices was. Excess code is the real cost.
- *"An app is either compiled or not."* Compilation is per-method and per-split, and it changes over time.

### 8 · ✅❌ Pros & cons
| ✅ Pros of the hybrid design | ❌ Costs |
|---|---|
| Install is fast: no full-app compile up front | The first runs are slower until profiles exist |
| Storage is spent only on code that actually runs | Performance is device- and history-dependent — hard to benchmark honestly |
| JIT can specialise on real usage; profiles persist that knowledge | Requires a benchmarking discipline (`CompilationMode`) most teams skip |
| Baseline Profiles put day-one users on the fast path for a few hundred KB | Profiles must be regenerated as the code changes, or they decay |
| ART ships as a Mainline module, so improvements reach old platforms | Behaviour differs by ART module version, not just platform version |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Generate and ship a Baseline Profile for startup + top scroll paths | Assuming background dexopt will save the first-run experience |
| Benchmark with `CompilationMode.None()` **and** `Partial()` | Quoting one number with no compilation context |
| Reduce method references with R8 | Enabling MultiDex and moving on 🔺 |
| `cmd package compile --reset` before a measurement run | Measuring on a device you manually compiled |
| Keep startup paths reflection-free so they profile and shrink well | Reflective DI/serialisation on the launch path |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package <pkg> | grep -A3 "Dexopt state"` — current compilation filter and reason per split.
- `adb shell cmd package compile -m speed-profile -f <pkg>` — force compilation from the current profile; `--reset` to restore.
- `adb shell pm dump-profiles <pkg>` 🟡 then pull from `/data/misc/profman/` — what the runtime thinks is hot.
- `adb logcat -s dex2oat` during install or background dexopt.
- Perfetto `dalvik` category: JIT compilation and class-loading slices during startup.

### 11 · 📚 References
- AOSP *Android Runtime (ART)* and *Configure ART* documentation — cited by name.
- Android developer guides for *Baseline Profiles*, *Macrobenchmark* and *MultiDex* — cited by name.
- [14 · Performance & Memory](14-performance-and-memory.md#baseline-profiles--startup-profiles) · [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## ART memory & garbage collection

🟢 **Do this:** cut allocation *rate* on hot paths. It is the only GC lever an app author actually has.

### 1 · In one line
ART allocates by bumping a pointer in a thread-local buffer, collects with a **moving, mostly concurrent** collector whose exact algorithm depends on the **ART Mainline module version** — Concurrent Copying by default since Android 8, generational since Android 10, and a **Generational Concurrent Mark-Compact (CMC)** collector in Android 16 QPR2 — and enforces a **per-app heap ceiling** that has nothing to do with how much RAM the device has free.

### 2 · The problem it solves
Dalvik's collector stopped the world to mark and sweep, and never compacted. Pauses of tens of milliseconds — several frames — landed in the middle of scrolls, and long-lived processes fragmented their heap until a large contiguous allocation failed while plenty of bytes were free. Both symptoms are unacceptable when the product is a 60–120 Hz UI, and neither can be fixed by asking developers to allocate less.

### 3 · Why it was designed this way
Two goals pull against each other. **Compaction** eliminates fragmentation but requires moving objects, which classically requires stopping every thread. **Concurrency** eliminates pauses but makes moving unsafe, because a mutator thread may read a reference while it is being relocated. ART's answer is *read barriers* (Concurrent Copying) and, more recently, kernel `userfaultfd` support so relocation can be resolved lazily on page fault instead of under a global stop. The **generational** refinement adds the empirical observation that most objects die young: focusing collection on the young generation reclaims most of the garbage for a fraction of the work — which is precisely how Google describes the Android 16 QPR2 CMC collector (less GC CPU, less jank, better battery).

> 🟡 *Do not claim a single universal collector.* ART is updatable through Mainline, so the collector on a given device follows the **ART module** version, not only the platform release. Read what is actually running (see block 10) before attributing a pause to a named algorithm.

### 4 · 🏗️ How it works internally

**Heap spaces** — the heap is several regions with different rules:

| Space | Contents | Collected? |
|---|---|---|
| Image space | the boot image (`boot.art`): pre-resolved framework classes/strings | no — clean, file-backed, shared by every process |
| Zygote space | objects allocated before the fork | effectively immortal; shared copy-on-write with every app |
| Main allocation space | your objects (region-based for the copying/compacting collectors) | yes — this is where GC happens |
| Large object space | large allocations, notably big primitive arrays | yes, but not compacted the same way |
| Non-moving space | objects that must not move (class objects, some JNI-pinned data) | yes, never relocated |
| JIT code cache | JIT-compiled methods and profiling data | evicted under pressure, not a Java heap |

**Allocation is a pointer bump.** Each thread owns a **TLAB** (thread-local allocation buffer); allocating is "advance the pointer" with no lock and no free list. When the TLAB is exhausted the thread grabs another; when the heap's target footprint is exceeded, a GC is triggered.

**Objects move — so JNI cannot hold pointers.** A `jobject` handed to native code is an **indirect reference** into a table the runtime updates when it relocates the object; that is why you must call `NewGlobalRef` to keep something across JNI calls, why local references are only valid inside the current native frame, and why leaking them eventually aborts the process with a reference-table overflow. `GetPrimitiveArrayCritical` exists to get a raw pointer for a short window and either pins the array or hands back a copy — hold it too long and you delay every collection.

**Triggers and pauses.** A collection starts when allocation crosses the current target footprint, when the process moves to the background (a good moment to compact), or on an explicit request (`System.gc()` is advisory, never a fix). Most of the marking and copying is concurrent with the app; the stop-the-world portions are short (root scanning and the thread flip) 🟡 but they are on the frame path, so a burst of allocation during a scroll is visible even with a good collector.

**Why `OutOfMemoryError` happens on a device with free RAM.** Three independent reasons:

1. **A per-app ceiling.** `dalvik.vm.heapgrowthlimit` bounds the normal heap (`ActivityManager.getMemoryClass()`, in MB); `android:largeHeap="true"` raises it to `dalvik.vm.heapsize` (`getLargeMemoryClass()`). System RAM is irrelevant to this ceiling.
2. **Contiguity.** A single large array needs a contiguous run in the large-object space.
3. **The wrong heap.** Native and graphics memory (Bitmap pixel data has lived on the native heap since Android 8.0) do not consume Java heap — so a process can be enormous in `dumpsys meminfo` and still have Java heap left, or die of an `OutOfMemoryError` while its PSS looks moderate.

### 5 · Example
```kotlin
// The GC-visible difference between two implementations of the same drawing code.
// Neither "tunes" the collector — one simply produces ~3 objects per frame instead of ~5,000.

// ❌ Allocating inside onDraw: at 120 Hz this is ~600k short-lived objects per minute.
class SparklineViewBad(context: Context) : View(context) {
    override fun onDraw(canvas: Canvas) {
        val paint = Paint(Paint.ANTI_ALIAS_FLAG)      // new object every frame
        val path = Path()                             // and another
        values.forEachIndexed { i, v -> path.lineTo(x(i), y(v)) }
        canvas.drawPath(path, paint)
    }
}

// ✅ Allocate once; mutate in place. Object churn on the frame path drops to zero.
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
- **A frozen process cannot GC.** Cached apps are frozen (see [OS-side memory management](#os-side-memory-management)); their threads do not run, so no collection happens until they are unfrozen — which is why the system may request a GC just before freezing.
- `largeHeap` 🔺 raises the ceiling, lengthens collections, and makes your process a fatter `lmkd` target. It is a stopgap for a genuinely large working set (a photo editor), not a fix for a leak.
- Java heap is not the process. `Runtime.maxMemory()` tells you nothing about native, graphics or code memory, and cannot predict a low-memory kill.
- Weak/soft references are not a cache design. Soft references are cleared unpredictably; an LRU bounded by bytes (`LruCache`) is the honest tool.
- Native memory allocated through JNI or NDK libraries is invisible to the Java heap profiler — chase it with `heapprofd` or native allocation tracking.

### 7 · 🧠 Misconceptions
- *"`System.gc()` frees memory."* It requests a collection. It cannot reclaim anything reachable, and calling it on the frame path adds a pause you asked for.
- *"Free device RAM means my app cannot OOM."* The ceiling is per-app; see block 4.
- *"A moving collector means addresses change under JNI."* Only through indirect references, which is exactly why the JNI contract is what it is. Raw pointers into the heap are never valid across a GC point.
- *"Every Android version uses the same collector."* ART is Mainline; the collector follows the module.
- *"GC pauses are the cost."* On a concurrent collector the dominant cost is usually **CPU stolen from the app**, plus the barrier overhead — measured in frames dropped, not in a single visible stall.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Bump-pointer TLAB allocation is nearly free per object | Encourages churn that shows up as GC CPU later |
| Compaction eliminates fragmentation-driven OOM | Requires read barriers, which cost on every reference read 🟡 |
| Mostly concurrent: no multi-frame stop-the-world pauses | GC threads still contend for CPU with your render path |
| Generational focus reclaims most garbage cheaply | More heap metadata and more complex failure analysis |
| Shipping as a Mainline module means old devices get new collectors | "Which GC do I have?" is now a real question |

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
- `adb shell dumpsys meminfo <pkg>` — Java heap vs native vs graphics vs code, and the totals `lmkd` reasons about.
- Android Studio **Memory Profiler** for allocation tracking and heap dumps; Perfetto `java_hprof`/`heapprofd` for field-grade captures.
- `adb shell getprop dalvik.vm.heapgrowthlimit` and `dalvik.vm.heapsize` — this device's ceilings.
- `adb shell setprop dalvik.vm.checkjni true` (then restart the app) to catch JNI reference errors early.

### 11 · 📚 References
- <https://android-developers.googleblog.com/2025/09/android-16-qpr2-beta-2-is-here.html> — the Generational CMC announcement.
- AOSP *Debugging ART garbage collection* and the developer guide *Manage your app's memory* / *JNI tips* — cited by name.
- [14 · Performance & Memory](14-performance-and-memory.md#art-garbage-collection) for leak-hunting and heap analysis.

---

## OS-side memory management

🟢 **Do this:** measure your process in **PSS with the native and graphics lines included**, and design every screen to survive being killed.

### 1 · In one line
Android has **no disk swap** — it compresses cold anonymous pages into **zram**, accounts shared pages proportionally as **PSS**, ranks processes by **`oom_score_adj`**, freezes cached ones, and lets **`lmkd`** kill from the least important downwards when kernel pressure-stall information says the system is actually stalling.

### 2 · The problem it solves
Keeping many apps warm is what makes switching between them instant, but a phone cannot page to a spinning disk: flash has limited write endurance and swap-in latency would be user-visible. Something must therefore decide, continuously, which resident processes are worth their pages. Linux's own OOM killer only fires at total exhaustion and chooses by heuristics that know nothing about which app the user is currently looking at.

### 3 · Why it was designed this way
The design separates **mechanism** (kernel: cgroups, PSI, zram, the cgroup freezer) from **policy** (userspace: `ActivityManagerService` assigns importance, `lmkd` acts on it). The in-kernel low-memory-killer driver was removed upstream at kernel 4.12 precisely because *"which app matters"* is Android knowledge, not kernel knowledge. From Android 10, `lmkd` prefers **PSI monitors** — which measure how long tasks were actually delayed by memory shortage — over `vmpressure` signals, which produced enough false positives to require expensive filtering. Freezing came later (Android 11) as the cheaper alternative to killing: keep the app in RAM, take it off the CPU.

### 4 · 🏗️ How it works internally

**Accounting.** Three numbers, constantly confused:

| Metric | Definition | Use it for |
|---|---|---|
| **RSS** | every resident page the process maps, counted in full | "how much is mapped" — overstates a Zygote-forked process badly |
| **PSS** | private pages + each shared page divided by the number of sharers | attributing memory to an app; what `lmkd` and Play Vitals reason about |
| **USS** | private pages only | what you would actually get back by killing this process |

Because every app process shares the Zygote's preloaded pages and the ART boot image, RSS double-counts tens of megabytes across every app on the device; PSS exists to make the accounting add up to the device's real usage.

**zram, not swap.** Anonymous pages that are cold get compressed into a RAM-backed block device 🟡 (~2–3× compression in practice). The page stays in RAM but takes less of it; faulting it back costs decompression, not I/O. File-backed pages (code, mapped resources) need no swap at all — they are simply dropped and re-read from flash, which is why a large `.odex` or many mapped assets are cheaper under pressure than an equivalent heap.

**Importance bands.** AMS recomputes `oom_score_adj` for every process whenever component state changes, and writes it to `/proc/<pid>/oom_score_adj`. Higher = more expendable:

| `oom_score_adj` | State | Meaning |
|---:|---|---|
| −1000 / −900 | native / system | never killed by `lmkd`; `system_server` |
| −800 … −700 | persistent | persistent apps and their services |
| **0** | **foreground** | what the user is interacting with |
| **100** | **visible** | visible but not focused |
| **200** | **perceptible** | user is aware: foreground service, audio playback |
| **500** | **service** | a running background `Service` |
| **600** / **700** | **home** / **previous** | the launcher; the app the user was in just before |
| **900–999** | **cached** | no active components — the pool `lmkd` eats first |

**Kill.** `lmkd` subscribes to PSI thresholds; when one trips it walks its list from the highest score downwards, killing until the stall signal clears. There is **no reliable callback before SIGKILL** — `onTrimMemory` may arrive earlier, or never.

**Freeze.** ✅ Since Android 11 (API 30), the cached-apps freezer migrates cached processes into a frozen cgroup: they stay in RAM but get no CPU. Android 14 made the behaviour robust and specific:

- processes are frozen **10 seconds** after entering the cached state;
- a lifecycle event (an intent, a job start, the user resuming an activity) unfreezes immediately;
- context-registered broadcasts are **queued** until unfreeze, while manifest-declared broadcasts unfreeze the app to deliver;
- the system may request a GC just before freezing, then compact — writing dirty pages back and pushing anonymous pages into zram;
- when **all** of an app's processes are frozen, the system **terminates its TCP sockets**, so the server side stops sending keepalives that would wake the modem.

A frozen process cannot run timers, cannot GC, and cannot answer a synchronous Binder call — which is why cross-process designs that poll a cached peer break in the field.

> Android 17 additionally applies a **Memory Limiter** to background tiers — see [14 · Performance & Memory](14-performance-and-memory.md#android-17-memory-limiter) for the app-facing consequences and exit reasons.

```mermaid
flowchart LR
FG["foreground · 0"] --> VIS["visible · 100"] --> PER["perceptible · 200"] --> SVC["service · 500"] --> PREV["home 600 / previous 700"] --> CACHED["cached · 900–999"]
CACHED --> FRZ["frozen cgroup<br/>(≈10 s after cached, Android 14+)"]
FRZ --> ZR["dirty pages → zram"]
CACHED --> LMK["lmkd (PSI) kills highest score first"]
```

### 5 · Example
```kotlin
// The process-level view of memory, the way lmkd sees it. Java heap alone answers nothing.
fun memorySnapshot(): String {
    val info = Debug.MemoryInfo()
    Debug.getMemoryInfo(info)

    // These summary keys are the same buckets `dumpsys meminfo` prints, in kB.
    fun stat(key: String): Int = info.getMemoryStat(key)?.toIntOrNull() ?: 0

    return buildString {
        append("totalPss=${info.totalPss}kB ")          // what the system attributes to us
        append("privateDirty=${info.totalPrivateDirty}kB ")   // ≈ USS: what a kill would return
        append("java=${stat("summary.java-heap")}kB ")
        append("native=${stat("summary.native-heap")}kB ")    // Bitmaps live here since Android 8
        append("graphics=${stat("summary.graphics")}kB ")     // GL/EGL buffers, textures
        append("code=${stat("summary.code")}kB ")             // mapped dex/odex/so — file-backed
        append("swap=${stat("summary.total-swap")}kB")        // pages pushed into zram
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **No notification precedes a kill.** Design for `SavedStateHandle` + durable storage; treat in-memory singletons as caches, never as state.
- Graphics memory counts against you in PSS but not against the Java heap, so a Bitmap-heavy app can be an `lmkd` target with a small, healthy Java heap.
- `onTrimMemory` levels are advisory and delivery changed with the freezer: an app that is about to be frozen may receive `TRIM_MEMORY_UI_HIDDEN` and nothing else.
- OEM "memory managers" layer proprietary killing on top of AOSP. Field behaviour on some vendors is far more aggressive than the emulator.
- A cached process that survives is not necessarily fast to resume: it may have been compacted and swapped into zram, so the first interaction pays decompression.

### 7 · 🧠 Misconceptions
- *"My app crashed in the background."* No exception, no trace: it was SIGKILLed. Read `ActivityManager.getHistoricalProcessExitReasons(...)`, not your crash reporter.
- *"`lmkd` kills the biggest process."* It kills by **score** first; size influences how much one kill relieves, and breaks ties.
- *"Freezing is a kill."* It is the opposite — the system chose to keep you in RAM. But your threads are stopped.
- *"RSS is my memory."* RSS counts the whole Zygote-shared boot image. Use PSS to attribute, USS to estimate what a kill returns.
- *"A foreground service makes me safe."* It moves you to ~200. It is a strong hint, not immortality.

### 8 · ✅❌ Pros & cons
| ✅ Pros of the design | ❌ Costs |
|---|---|
| The foreground app essentially never dies of memory pressure | Everything else can vanish silently |
| Warm app switching on 2–4 GB devices | Developers must implement state restoration correctly, always |
| PSI-driven kills react to real stalls, not free-page guesses | Requires kernel PSI support; older devices fall back to `vmpressure` |
| Freezing preserves warm processes while stopping background CPU drain | Background timers, sockets and IPC to cached peers stop working |
| zram trades CPU for RAM without wearing out flash | Compression/decompression is CPU the app also wants |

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
- `adb shell dumpsys activity exit-info <pkg>` 🟡 / `getHistoricalProcessExitReasons` in-app.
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
A frame is produced by `Choreographer` waking the main thread on **VSYNC-app** to run input → animation → traversal, recording **`RenderNode`** display lists that the **RenderThread** turns into GPU work through HWUI, queuing the finished buffer into a **`BufferQueue`** that **SurfaceFlinger** latches on **VSYNC-sf** and composites via hardware overlay or GPU — and jank is any stage of that chain missing its slot.

### 2 · The problem it solves
Before Android 4.1, drawing happened on the main thread on demand, with no synchronisation to the display's scan-out. Work started whenever it started, buffers were swapped whenever they were ready, and the result was tearing plus irregular frame pacing — the "Android is janky" reputation. The pipeline exists to make frame production **periodic, pipelined and deadline-driven**: everyone wakes on a signal derived from the display's refresh, and every stage has a slot.

### 3 · Why it was designed this way
Three constraints. **(a)** The display consumes frames at a fixed cadence, so production must be paced to it — hence vsync as the clock. **(b)** Composition is done by dedicated hardware (the Hardware Composer) that is far cheaper than the GPU for simple layer stacks, so the app hands over *buffers plus layer metadata*, not pixels drawn into a shared framebuffer — hence `SurfaceControl`/`BufferQueue` and SurfaceFlinger as a separate process. **(c)** Building display lists on the main thread but *executing* them on a dedicated **RenderThread** decouples GPU stalls from the UI thread, so a slow shader delays a frame instead of blocking input handling. The cost is that the "frame" now spans two threads and two processes, and the deadline is only met if *every* participant is woken early enough — which is exactly what the **VSYNC-app / VSYNC-sf offsets** exist to arrange.

### 4 · 🏗️ How it works internally

| Stage | Owner | What happens |
|---|---|---|
| VSYNC-app | `DisplayEventReceiver` | the app's `Choreographer` is woken, offset ahead of the composition deadline |
| `doFrame` | main thread | callbacks run in fixed order: **input → animation → insets animation → traversal → commit** |
| Traversal | `ViewRootImpl.performTraversals` | `measure()` → `layout()` → `draw()`; `draw()` records into `RenderNode` display lists (Compose records the same way after recomposition, which is dispatched on the Choreographer via `AndroidUiDispatcher`) |
| Sync | main + RenderThread | `syncAndDrawFrame` hands the display-list tree over; the main thread returns to its `Looper` |
| HWUI | RenderThread | Skia translates display lists into GL/Vulkan commands; a buffer is dequeued from the `BufferQueue` |
| GPU | driver | executes the commands asynchronously, signalling a fence when done |
| Queue | RenderThread | the buffer is queued with its fence to the app's `Surface` |
| VSYNC-sf | SurfaceFlinger | latches the newest ready buffer of every layer |
| Composition | SurfaceFlinger + HWC | HWC decides per layer: **device composition** (a hardware overlay plane — free) or **client composition** (SurfaceFlinger renders it on the GPU — extra cost) |
| Present | display | the composed frame is scanned out |

**Buffers.** Triple buffering (since Android 4.1) means the app can start frame N+1 while N is still being composited, absorbing one slow frame without a visible stutter — at the price of up to one extra frame of input latency. The `BufferQueue` is a strict producer/consumer ring with fences, so nothing is ever composited before the GPU finished writing it.

**Budgets.** 60 Hz → 16.67 ms; 90 Hz → 11.11 ms; 120 Hz → 8.33 ms — and that is the *whole* budget for main thread, RenderThread, GPU and composition. Higher refresh rates do not give you more time; they cut the margin. Variable refresh rate complicates it further: the system may switch the panel's rate based on content (an app can express intent with `Surface.setFrameRate(...)`), so a "missed 8.3 ms frame" may be measured against a deadline the app did not choose.

#### One frame, traced — and where jank comes from

At 60 Hz, with the app woken a few milliseconds before SurfaceFlinger:

```text
T = 0.0 ms   VSYNC-app  → Choreographer.doFrame(frameTimeNanos)
             ├─ CALLBACK_INPUT      : deliver batched MotionEvents
             ├─ CALLBACK_ANIMATION  : advance animators, run Compose frame clock awaiters
             └─ CALLBACK_TRAVERSAL  : ViewRootImpl.performTraversals()
                    measure → layout → draw   (draw records display lists; it does not paint)
                                    ↑ JANK #1: inflation, deep layout passes, image decoding,
                                      disk or Binder work on the main thread
T ≈ 3 ms     syncAndDrawFrame() — display lists handed to RenderThread; main thread free
T ≈ 3–10 ms  RenderThread: Skia → GL/Vulkan commands; dequeueBuffer()
                                    ↑ JANK #2: too many draw calls/layers, expensive shaders,
                                      large texture uploads, dequeue blocked (no free buffer)
T ≈ 10–13 ms GPU executes; signals the release fence
                                    ↑ JANK #3: GPU-bound frame, or the GPU is throttled/thermal
T ≈ 13 ms    queueBuffer() with fence → the app's BufferQueue
T ≈ 14 ms    VSYNC-sf → SurfaceFlinger latches the newest buffer of each layer
             HWC: overlay-capable layers go to hardware planes;
             the rest fall back to GPU (client) composition
                                    ↑ JANK #4: too many layers, unsupported formats/blending,
                                      so SurfaceFlinger must composite on the GPU
T ≈ 16.67 ms Present. ✅  If the buffer was not queued before VSYNC-sf latched,
             the previous frame is re-presented → a dropped frame the user sees.
```

| What you see in Perfetto / `gfxinfo` | The stage that missed | Typical fix |
|---|---|---|
| Long `Choreographer#doFrame` / `performTraversals` slice | main thread | flatten layouts, defer work, move I/O and IPC off the UI thread |
| Main thread short, long `DrawFrame` on RenderThread | HWUI/GPU | fewer layers and overdraw, cheaper shaders, smaller textures |
| RenderThread blocked in `dequeueBuffer` | back-pressure | the consumer (SurfaceFlinger) is behind — often GPU composition |
| Long SurfaceFlinger composition slice | HWC fell back to client composition | reduce layer count, avoid unnecessary `SurfaceView`/blur/rounded-corner layers |
| Frame Timeline shows the deadline missed with all app slices short | scheduler/thermal | check CPU frequency, cpuset placement and thermal tracks |

### 5 · Example
```kotlin
// FrameMetrics gives the per-stage breakdown of a real frame on a real device (API 24+),
// which is what turns "it feels janky" into "the RenderThread is the problem".
class FrameStageReporter(private val budgetMs: Float) : Window.OnFrameMetricsAvailableListener {

    override fun onFrameMetricsAvailable(
        window: Window,
        metrics: FrameMetrics,
        dropCountSinceLastInvocation: Int,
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
                "dropped=$dropCountSinceLastInvocation",
        )
    }
}

// Registration: a background Handler, so the reporting does not itself cost frames.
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
- **A "long frame" is not automatically the main thread's fault** — four independent stages can miss the deadline, and only one of them is visible in a main-thread stack trace.
- Extra `Surface`s cost composition, not just drawing: a `SurfaceView`, a `TextureView`, a blur, a shadow-heavy layer or a hardware layer can push HWC into GPU composition for the whole screen.
- `View.setLayerType(LAYER_TYPE_HARDWARE, …)` allocates an offscreen buffer per view; correct during an animation, a leak of GPU memory when left on.
- At 120 Hz your budget is 8.33 ms *including* SurfaceFlinger. Code that was fine at 60 Hz can be janky on a flagship — high refresh makes devices *less* forgiving.
- Frame timing measured with the profiler attached, or on a debug build, is not the frame timing users get.

### 7 · 🧠 Misconceptions
- *"Rendering happens on the UI thread."* The UI thread **records**; the RenderThread **draws**. That split is why some jank is invisible in a main-thread profile.
- *"Triple buffering removes jank."* It absorbs one late frame and adds latency. A consistently slow producer still drops frames.
- *"SurfaceFlinger composites with the GPU."* It prefers hardware overlays; GPU composition is the fallback, and one of the more common hidden costs.
- *"`invalidate()` redraws the screen."* It schedules a traversal on the next vsync — the frame boundary, not the call site, is where the work happens.
- *"Compose bypasses this."* Compose replaces the View traversal, not the pipeline: recomposition, layout and drawing all still happen inside `doFrame`, and the RenderThread/SurfaceFlinger half is identical.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| vsync pacing removes tearing and irregular delivery | Everything is deadline-bound: no stage may overrun, ever |
| RenderThread isolates GPU stalls from input handling | Two threads and two processes to reason about per frame |
| Hardware overlays make simple screens nearly free to compose | Layer-heavy UIs silently fall back to GPU composition |
| Triple buffering absorbs one bad frame | Up to one extra frame of input latency |
| `FrameMetrics` / Frame Timeline give per-stage attribution | Requires actually collecting it — none of it is on by default |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Attribute jank per stage (`gfxinfo framestats`, Perfetto Frame Timeline) before changing code | Randomly flattening layouts and hoping |
| Keep `onDraw`/composition allocation-free and layout shallow | Doing image decoding, disk or Binder work inside traversal 🔴 |
| Use hardware layers only for the duration of an animation | Leaving `LAYER_TYPE_HARDWARE` on permanently |
| Test on a 120 Hz device and a low-end 60 Hz device | Assuming a flagship result generalises |
| Prefer a single composited surface where possible | Stacking `SurfaceView`s/`TextureView`s for convenience |

### 10 · 🔍 How to observe it
- `adb shell dumpsys gfxinfo <pkg> framestats` — per-frame stage timings straight from HWUI.
- Perfetto with `gfx`, `view`, `sched` and `freq`: main thread, RenderThread, SurfaceFlinger and the **Frame Timeline** track (expected vs actual deadline per frame) on one timeline.
- `adb shell dumpsys SurfaceFlinger` — layer list and composition strategy; `--timestats` 🟡 for frame-duration histograms where enabled.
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
Touches and keys are read from `/dev/input/*` by **`InputReader`**, targeted at a window by **`InputDispatcher`** (both inside `system_server`'s input stack), delivered to the app over a dedicated socket **input channel**, batched to vsync, and must be acknowledged — and failing to acknowledge within **5 seconds** is precisely what an input-dispatch ANR is.

### 2 · The problem it solves
Input must be delivered to *the right window* — which depends on window geometry, z-order, focus, overlays, the IME and accessibility — and no app can be trusted to work that out for itself, or to be honest about it. It must also be delivered with low latency and back-pressure, so that a slow app cannot cause the system to buffer input indefinitely or block other apps' input.

### 3 · Why it was designed this way
Centralising in `system_server` puts targeting next to the authoritative window state (WMS), so an app cannot steal touches from another app by lying about its bounds. The per-window **socket pair** gives the kernel's own flow control and lets the dispatcher notice that an app has stopped consuming. The **acknowledgement** requirement is what turns "the app is slow" into a measurable, attributable event: the dispatcher knows exactly when it handed an event over and whether the app finished it — hence the 5-second timeout, which exists because unresponsive-but-alive is worse for a user than a crash.

### 4 · 🏗️ How it works internally

```text
/dev/input/event*  ──►  EventHub  ──►  InputReader thread
                                          │  maps raw evdev codes through key layout/
                                          │  character maps; builds MotionEvent/KeyEvent
                                          ▼
                                    InputDispatcher thread
                                          │  touch → the window under the pointer
                                          │  keys  → the focused window   (window state from WMS)
                                          ▼
                     InputChannel (socketpair, registered with the app's Looper epoll set)
                                          ▼
APP PROCESS   InputEventReceiver ──► ViewRootImpl input stage chain ──► View/Compose dispatch
                                          │
                                          └─ finishInputEvent(handled)  ── ACK back to the dispatcher
                                             ▲ no ACK within 5 s while another event waits ⇒ ANR
```

**Batching and vsync.** Move events arrive from the driver far faster than the display refreshes. The receiver **batches** them and consumes the batch when the frame starts, so a frame sees one `MotionEvent` carrying the intermediate samples in its **history** (`getHistorySize()`, `getHistoricalX/Y(...)`). Delivery is also lightly **resampled** 🟡 toward the frame time to smooth pointer motion. If you draw a stroke from only the latest coordinate you discard most of the samples and get visible corners at speed.

**Object pooling.** `MotionEvent`/`KeyEvent` come from a pool (`obtain()`/`recycle()`). The instance handed to your listener is recycled after dispatch: storing it and reading it later returns another gesture's data. Copy what you need, or `MotionEvent.obtain(event)` to take your own.

**The ANR, precisely.** The timer is owned by `InputDispatcher`, not by your click handler. It starts when an event is dispatched and stops when the app acknowledges. If your main thread is blocked — in a Binder reply, a disk read, a lock, a long `Handler` message queued *before* the input event — the ANR is attributed to the input event that happened to be waiting. That is why the top of an ANR trace is so often innocent code: it is where the thread *is*, not what made it late.

### 5 · Example
```kotlin
// ✅ Consume the whole history: at 120 Hz a fast swipe delivers several samples per frame.
// Drawing only the final point loses them and the stroke visibly corners.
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
        MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> { performClick(); true }
        else -> super.onTouchEvent(event)
    }

    override fun performClick(): Boolean = super.performClick()
}
```

### 6 · ⚠️ Caveats & gotchas
- **Returning `false` from `ACTION_DOWN` forfeits the gesture** — you will never see the `MOVE`/`UP`. The single most common "my touch handler doesn't fire" cause.
- Never retain a `MotionEvent` past the handler; it is recycled. Use `MotionEvent.obtain(event)` if you must keep it.
- Touch targets below 48 dp fail accessibility and feel broken; use `TouchDelegate` (Views) or padding/`minimumInteractiveComponentSize` (Compose) rather than shrinking hit tests.
- System gesture insets (back/home edges) claim screen edges. A horizontal swipe near an edge belongs to the system unless you explicitly request exclusion.
- An ANR trace's main-thread stack shows *where the thread is now*. The cause may be an earlier message, a lock holder, or a blocked Binder call into a busy `system_server`.

### 7 · 🧠 Misconceptions
- *"Every touch sample becomes a callback."* Moves are batched to the frame; the samples live in the event's history.
- *"The 5 seconds is for my `onClick`."* It is for **acknowledging the event**, measured by the dispatcher.
- *"Input is delivered by the OS directly to my View."* It arrives on a socket, is read by the `Looper`, passes through `ViewRootImpl`'s input stages (including the IME stage), and only then reaches your view tree.
- *"If the app is frozen/ANRing, the events are lost."* They queue — which is why a recovered app sometimes replays a burst of taps.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Targeting lives with authoritative window state — apps cannot steal input | Focus/overlay bugs must be debugged in `dumpsys input`/`window`, not in your app |
| Per-window channels give flow control and precise attribution | Any main-thread stall becomes an ANR with your package's name on it |
| Batching keeps input cost proportional to frames, not to sensor rate | Naïve handlers that ignore history render coarse strokes |
| The 5 s timeout converts "frozen app" into an actionable, reportable event | The reported cause is often a symptom, not the culprit |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Do work in the handler only if it is trivially bounded; otherwise post to a coroutine | Network, disk or IPC inside `onTouchEvent`/`onClick` 🔴 |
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
A `Looper` is not a spin loop: `MessageQueue.next()` blocks in `nativePollOnce`, which is an **`epoll_wait`** over an eventfd plus registered file descriptors (vsync, input channel), so posting a message is an `eventfd` write and a wake — and **sync barriers** are how frame work jumps the queue.

### 2 · The problem it solves
A UI thread must service several fundamentally different sources — timed messages from Java, vsync signals from the display, input from a socket — with low latency and *zero* CPU while idle. Polling in a loop would burn battery; one blocking read per source would need a thread per source and reintroduce all the locking the single-threaded UI model exists to avoid.

### 3 · Why it was designed this way
The single-threaded UI model buys the framework enormous simplification: no locks around view state, no reentrancy on the view tree, a natural ordering for lifecycle callbacks. To make it viable, the wait must be **multiplexed** (one thread, many sources) and **priority-aware** (a frame must not queue behind a hundred ordinary messages). `epoll` provides the first; **sync barriers** provide the second — a barrier blocks ordinary messages while letting *asynchronous* ones through, so `Choreographer`'s traversal runs at the head of the queue no matter how much work was posted before it.

### 4 · 🏗️ How it works internally

| Piece | Mechanism |
|---|---|
| `Looper.loop()` | `for (;;) { msg = queue.next(); msg.target.dispatchMessage(msg) }` |
| `MessageQueue.next()` | computes the timeout to the next due message, then calls `nativePollOnce(ptr, timeoutMs)` |
| `nativePollOnce` | native `Looper::pollOnce` → **`epoll_wait`** on an eventfd (the wake fd) plus every registered fd |
| Registered fds on the main thread | the **input channel** socket and the **`DisplayEventReceiver`** vsync fd — which is why input and frames are delivered without a Java message being posted |
| `enqueueMessage` | inserts by `when` (timestamp order); if the queue was blocked, calls `nativeWake` → `write()` to the eventfd |
| Binder transactions | arrive on **Binder threads**, not here; `ApplicationThread` posts them onto the main `Handler` so lifecycle callbacks run on the UI thread |
| `postSyncBarrier()` | inserts a message with a **null target**; `next()` then skips synchronous messages and returns the first **asynchronous** one until the barrier is removed |
| `Choreographer` | posts its frame callback asynchronously behind a barrier, so traversal jumps ahead of already-queued work |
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
                        // 300 ms ≈ 18 dropped frames at 60 Hz, and 6 % of the input ANR budget.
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
- Delayed messages hold a reference to their `Handler`, which usually references a `View`/`Activity`. A 30-second `postDelayed` is a 30-second leak of that whole tree.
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
| `removeCallbacksAndMessages(null)` in `onDestroy` for any delayed work | Long `postDelayed` chains holding view references |
| Keep individual main-thread messages under a few milliseconds | Batching "one big init" onto the main thread at startup |
| `WorkManager` for anything that must survive the process | `postDelayed` for background scheduling 🔴 |

### 10 · 🔍 How to observe it
- Perfetto/`atrace` `view` + `sched`: each main-thread message appears as a slice; long ones are visually obvious.
- `adb shell dumpsys activity <pkg>` includes pending message counts for the app's `Handler`s 🟡.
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
Android encrypts per file with **file-based encryption**, splitting each app's data into **credential-encrypted (CE)** storage that only exists after the user unlocks and **device-encrypted (DE)** storage available during **Direct Boot**; app-private data lives under `/data/user/<id>/<pkg>` isolated by UID and SELinux, and shared storage has been progressively replaced by mediated `content://` URIs.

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
| Isolation | one UID per app + SELinux `untrusted_app` domain; from Android 11 each app also gets a mount namespace that hides other apps' data directories |
| Shared storage | `sdcardfs` 🔵 (a kernel shim) was replaced by **FUSE + MediaProvider** in Android 11, so shared-storage access passes through a userspace mediator that can enforce per-app policy |
| Scoped storage | enforced from API 30: an app sees its own media and its own app-specific directories; other files require `MediaStore` queries, SAF, or a granted URI |
| Grants | `FileProvider` + `FLAG_GRANT_READ_URI_PERMISSION` for outgoing shares; `ContentResolver.takePersistableUriPermission(...)` to keep an incoming SAF grant across reboots |

**Why paths are being retired.** A `content://` URI carries an authority, a document identity and — critically — a *grant* that the system checks on every `openFileDescriptor`. It works across user profiles, across cloud document providers that have no path at all, and it can be revoked. A raw path carries none of that, and on a FUSE-mediated volume it is also slower than the file descriptor you would have obtained anyway.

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

    private val openDocument = activity.registerForActivityResult(
        ActivityResultContracts.OpenDocument(),
    ) { uri: Uri? ->
        if (uri == null) return@registerForActivityResult
        // Without this, the grant dies with the Activity and the URI fails after a restart.
        activity.contentResolver.takePersistableUriPermission(
            uri,
            Intent.FLAG_GRANT_READ_URI_PERMISSION,
        )
        importedUri = uri
    }

    fun pickCsv() = openDocument.launch(arrayOf("text/csv", "text/comma-separated-values"))

    // Read through the resolver — never through a reconstructed file path.
    fun readImported(context: Context): String? = importedUri?.let { uri ->
        context.contentResolver.openInputStream(uri)?.bufferedReader()?.use { it.readText() }
    }

    private var importedUri: Uri? = null
}
```

### 6 · ⚠️ Caveats & gotchas
- **CE storage does not exist before unlock.** A `directBootAware` receiver that touches the default `Context`'s files fails at boot — and the failure only reproduces on a device that has been rebooted and not unlocked.
- A SAF URI without `takePersistableUriPermission` becomes a `SecurityException` after the process dies; taking it is the difference between "works in testing" and "works next week".
- Never persist a `file://` path derived from a URI. The document may live in a cloud provider, another profile, or be renamed.
- `MANAGE_EXTERNAL_STORAGE` (All files access) is policy-restricted on Play and rejected for most app categories — design for scoped storage rather than requesting it.
- Cache directories are reclaimed by the system under storage pressure without warning; never keep anything you cannot recreate in `cacheDir`.
- Encryption at rest protects a powered-off or locked device. It does nothing about a rooted device or an attacker with your unlocked screen — see [18 · Security & Privacy](18-security-and-privacy.md).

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
| FUSE + MediaProvider allow policy changes without a kernel change | Mediated I/O is slower than raw paths for large sequential work 🟡 |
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
- `adb shell dumpsys activity providers` and `dumpsys content` for provider/grant state 🟡.
- `adb shell sm list-volumes` for volume state; `adb shell cmd media_projection`-style service dumps for MediaProvider are vendor-dependent.
- Reboot without unlocking, then `adb logcat`, to test Direct Boot paths for real.

### 11 · 📚 References
- <https://source.android.com/docs/security/features/encryption/file-based>
- Developer guides *Support Direct Boot*, *Data and file storage overview*, *Storage access with SAF* — cited by name.
- [11 · Data & Persistence](11-data-and-persistence.md) · [18 · Security & Privacy](18-security-and-privacy.md)

---

## Power management

🟢 **Do this:** record the thermal state and CPU placement next to every performance number, or the number means nothing.

### 1 · In one line
The device's default state is **suspended**; wakelocks are what prevent that, **Doze** and **app standby buckets** batch what apps are allowed to do while idle, **big.LITTLE placement via cpusets** decides which cores your threads actually get, and **thermal throttling** silently changes the answer to "how fast is this device?".

### 2 · The problem it solves
A phone spends most of its life with the screen off and must still deliver messages, alarms and sync — while losing perhaps 1 % of its battery per hour. Left alone, dozens of apps each with a timer would keep the CPU and modem awake permanently. Meanwhile, a benchmark that ignores core placement and heat produces numbers that cannot be reproduced and that mis-rank optimisations.

### 3 · Why it was designed this way
Android inverts the desktop default: instead of "run unless idle", the kernel **suspends aggressively** and something must explicitly hold it awake. Wakelocks make that explicit and, crucially, **attributable** — every wakelock has an owner, so battery blame is computable. Doze and standby buckets then add a second layer: even code that is allowed to run gets **batched** into maintenance windows, so ten apps' wakeups become one. Core placement is a scheduling policy — background work is confined to little cores via cpusets so it cannot steal the power budget from the foreground — and thermal throttling is a hardware reality the platform exposes (`getThermalHeadroom`) rather than hides, so apps can degrade gracefully instead of being throttled mid-frame.

### 4 · 🏗️ How it works internally

| Layer | Mechanism |
|---|---|
| Kernel | autosleep: with no active **wakeup source**, the kernel suspends. Wakeup sources are held by drivers and, on behalf of userspace, by `PowerManagerService` |
| Framework wakelock | `PowerManager.WakeLock` (`PARTIAL_WAKE_LOCK` keeps the CPU alive with the screen off); PMS holds a kernel wakeup source while any userspace lock is held, and attributes time to the holding UID |
| Doze | after the screen is off, unplugged and stationary, the device enters progressively deeper idle: jobs, alarms, network and wakelocks are deferred, released in periodic **maintenance windows** whose spacing grows |
| App standby buckets | `ACTIVE` → `WORKING_SET` → `FREQUENT` → `RARE` → `RESTRICTED`, assigned from usage; the bucket caps job/alarm frequency (`UsageStatsManager.getAppStandbyBucket()`) |
| CPU frequency | governors (`schedutil` with EAS on modern devices) raise frequency in response to scheduler load — a short burst may complete before the governor ever ramps up |
| Core placement | cgroups/cpusets: the `background` cpuset is typically restricted to little cores. `Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)` moves a thread there, and it also applies to whole cached processes |
| Thermal | `PowerManager.getThermalHeadroom(forecastSeconds)` returns a normalised forecast (1.0 = at the throttling limit); `addThermalStatusListener` reports `THERMAL_STATUS_*` from `NONE` to `SHUTDOWN` |

**Why a benchmark pinned to a little core lies.** A worker thread set to background priority, or any thread in a cached process, is placed in a cpuset that may exclude the big cores entirely. The same code measured on the main thread of a foreground app can be **several times faster** — not because the code changed, but because the scheduler allowed different silicon to run it. The same trap applies in reverse to thermals: the first iterations of a benchmark run on a cool device at boost clocks, and the last ones run throttled. Neither number is "the" number.

### 5 · Example
```kotlin
// A wakelock that cannot leak, plus thermal-aware degradation. Both patterns are about
// giving the platform what it needs to attribute and to protect the device.
class OfflineExportWorker(
    appContext: Context,
    params: WorkerParameters,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        val power = applicationContext.getSystemService(PowerManager::class.java)

        // WorkManager already holds a wakelock for the duration of doWork(); an explicit
        // one is only for work that escapes that scope. Always timeout, always release.
        val lock = power.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK, "export:encode")
        lock.acquire(EXPORT_TIMEOUT_MS)
        try {
            for (chunk in chunks()) {
                if (isStopped) return Result.retry()

                // getThermalHeadroom: 0.0 = cold, 1.0 = at the throttling threshold.
                // Poll no more than about once per second; it can return NaN otherwise. 🟡
                val headroom = if (Build.VERSION.SDK_INT >= 30) {
                    power.getThermalHeadroom(FORECAST_SECONDS)
                } else Float.NaN

                if (!headroom.isNaN() && headroom > 0.85f) {
                    // Back off before the device throttles us mid-encode: finishing slower
                    // beats being throttled into missing the deadline entirely.
                    return Result.retry()
                }
                encode(chunk)
            }
            return Result.success()
        } finally {
            if (lock.isHeld) lock.release()   // the finally is the whole point
        }
    }

    private companion object {
        const val EXPORT_TIMEOUT_MS = 10 * 60 * 1000L
        const val FORECAST_SECONDS = 10
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- A wakelock keeps the **CPU** awake. It does not stop `lmkd` from killing you, does not exempt you from Doze deferral, and does not keep the network up.
- `getThermalHeadroom` is a *forecast*, and polling it aggressively is both wasteful and self-defeating (it may return `NaN`). Sample it at the boundaries of work units.
- A device on a charger never enters Doze, so background behaviour tested on a plugged-in desk device is not the behaviour users get. Force it with `dumpsys deviceidle`.
- Standby buckets are invisible until they bite: an app the user opens rarely lands in `RARE`/`RESTRICTED` and its jobs are throttled far below what testing showed.
- Benchmark threads must run at foreground priority in a foreground process, or the cpuset makes the measurement meaningless. Macrobenchmark's device setup exists for exactly this reason.

### 7 · 🧠 Misconceptions
- *"Doze only blocks network."* It defers alarms, jobs, syncs and wakelocks too; network is just the most noticed.
- *"A foreground service is exempt from everything."* It changes importance and Doze treatment, not physics or thermal limits, and it carries its own permission/type policy.
- *"Battery drain is measured per app."* Attribution is per **UID**, aggregated over wakelocks, CPU time, wakeups, radio and sensors — shared UIDs and system-triggered work blur the picture.
- *"The CPU runs at its advertised clock."* It runs where the governor, the cpuset and the thermal budget put it — often not on a big core, often not at boost.
- *"Releasing a wakelock in `onDestroy` is enough."* `onDestroy` is not guaranteed. Acquire with a timeout and release in `finally`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Suspend-by-default plus batching gives multi-day standby | Background code must be written to be deferrable |
| Wakelocks make battery blame attributable per UID | A leaked wakelock is one of the most damaging bugs you can ship |
| Standby buckets adapt limits to real usage | Behaviour varies per user and is hard to reproduce |
| Thermal APIs let apps degrade deliberately | Requires designing a degraded mode at all |
| cpusets protect foreground responsiveness | Background benchmarks are misleading unless placement is controlled |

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

🟢 **Do this:** check the caller at every process boundary you expose — the kernel tells you who it is, but only if you ask.

### 1 · In one line
Enforcement is layered: a **Linux UID** per app and **SELinux domain** in the kernel, a **seccomp** syscall filter on every app process, **verified boot/dm-verity** under the whole system, hardware-backed keys in **KeyMint** (TEE) or **StrongBox**, and — for everything the framework brokers — a check inside `system_server` that combines the Binder caller's UID with the package's granted permissions and its **AppOps** state.

### 2 · The problem it solves
Every app on the device is potentially hostile, may be updated by someone else's release process, and runs code you never reviewed. There is no administrator to consult, no per-app VM, and no acceptable per-call security interpreter budget. Enforcement must therefore be cheap, mandatory and impossible for the calling app to influence.

### 3 · Why it was designed this way
The layering is deliberate defence in depth, and each layer answers a different question. **DAC (UID)**: can this process touch this file? **MAC (SELinux)**: is this *domain* permitted to touch this *type*, even if it is root? **seccomp**: is this syscall in the app's allowed set at all? **Verified boot**: is the code enforcing all of the above the code Google/the OEM signed? **Binder identity + permissions + AppOps**: is this specific caller allowed this specific operation *right now*, given what the user has toggled and whether the app is in the foreground? A single mechanism could not cover that range — file permissions cannot express "only while in the foreground", and a framework check cannot stop a compromised native process.

### 4 · 🏗️ How it works internally

| Layer | Detail |
|---|---|
| UID / GID | each package gets an appId from 10000 upwards; the effective UID is `userId × 100000 + appId`, which is how work profiles and secondary users are isolated by the same mechanism. Some permissions still map to supplementary GIDs (e.g. `INTERNET` → the `inet` group) |
| SELinux | every process runs in a domain (`untrusted_app`, `priv_app`, `platform_app`, `isolated_app` for `android:isolatedProcess`); every file and service has a type; the policy is mandatory and applies to root |
| seccomp | the Zygote installs a syscall filter during specialisation, so app processes cannot reach syscalls the platform never intends them to use |
| Verified boot | AVB validates the boot chain; **dm-verity** verifies system/vendor blocks against a signed hash tree *as they are read*, with rollback protection |
| Keystore / KeyMint | keys are generated and used **inside the TEE**; the app receives a handle, never the key material. `setIsStrongBoxBacked(true)` requests a discrete secure element. Key attestation lets a server verify the key's provenance and the device's state |
| Framework check | described below |

**How a permission is actually checked** — `ACCESS_FINE_LOCATION` is representative:

```text
App: fusedLocationClient.requestLocationUpdates(...)
  └─ client-side Context.checkSelfPermission() may pre-check (a local cache read — advisory only)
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
- Root or an unlocked bootloader invalidates most local guarantees. Server-side authorisation and Play Integrity are the answer to a compromised client — never a client-side check.
- `getPackagesForUid` can return several packages (shared UID 🔵 or the same UID reused); check membership, do not take `[0]`.
- An exported component with no permission and no caller check is reachable by every app on the device — including `<intent-filter>`-carrying activities and receivers you forgot were exported by default.

### 7 · 🧠 Misconceptions
- *"Permissions are the sandbox."* The sandbox exists first; permissions are narrow, revocable exceptions granted on top of it.
- *"The caller's UID can be spoofed."* It cannot — the driver stamps it. What fails is code that never reads it.
- *"SELinux only matters to OEMs."* It is why your app cannot read another app's data even when file modes look permissive, and why some `/proc` and `/sys` reads that worked years ago now fail.
- *"StrongBox is just a flag."* It requires hardware; requesting it on a device without a secure element fails, so you need a fallback path.
- *"Encrypting locally protects the user from me being compromised."* It protects data at rest against a different threat model. Be precise about which one you are addressing — see [18 · Security & Privacy](18-security-and-privacy.md).

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Kernel enforcement is essentially free at runtime | Denials surface as opaque `SecurityException`s or EACCES far from the cause |
| Layers fail independently: one bypass is rarely sufficient | Diagnosis spans UID, SELinux, seccomp, AppOps and package visibility |
| Per-call Binder identity makes framework authorisation exact | Every exported surface must implement its own check |
| Hardware-backed keys resist extraction even on a rooted device | Availability and attestation quality vary by device |
| Verified boot anchors the whole chain | Users who unlock the bootloader step outside the model |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Check `getCallingUid()`/`checkCallingPermission()` in every exported component | Assuming an exported service is "internal" because only you call it 🔴 |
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
An app ships as an **AAB** from which Play generates **split APKs**, install runs as a staged **`PackageInstaller` session** that `PackageManagerService` parses and signature-verifies before `dex2oat` prepares the code — and **updating an installed app kills its running processes**, because the code underneath them has been replaced.

### 2 · The problem it solves
A single universal APK carries every density, every ABI and every language for every device, so users download tens of megabytes they can never use, and developers cannot ship optional features without paying for them on every install. Installation also has to be *transactional*: a device that loses power mid-install must not end up with a half-written app, and a package whose signature does not match the installed one must never silently replace it.

### 3 · Why it was designed this way
Splits move the packaging decision from build time to **delivery time**: Play generates per-device APK sets from one upload, so the density/ABI/language selection happens where the device is known. Sessions make installation transactional — bytes are staged, validated, and committed atomically — which is also what makes multi-APK (base + splits) installs coherent, since a split is meaningless without its base. The **process kill on update** is not an implementation shortcut: the old process has the previous APK's dex and resources mapped, and letting it continue after the file is replaced yields precisely the class-not-found and missing-resource crashes that used to be common.

### 4 · 🏗️ How it works internally

| Step | What happens |
|---|---|
| Build | AGP produces an **AAB**; Play (or `bundletool`) derives **base + config splits** (density, ABI, language), **feature modules** and **asset packs** |
| Session | `PackageInstaller.createSession(...)` → `openWrite()` streams each APK → `commit()`. Bytes are staged in an install-session directory, never in place 🟡 |
| Parse | PMS parses the manifests of base and splits, reconciles them, and rejects mismatched or inconsistent sets |
| Verify | APK Signature Scheme v2/v3/v4 verification; an update must match the installed signing identity (or a v3 rotation proof); Play Protect and, from Android 16 QPR2, **developer verification** may also gate the install |
| Policy | `minSdk`/`targetSdk` gates apply — Play requires **API 36+** for new apps and updates from 31 Aug 2026 |
| Prepare code | `dexopt` runs through `installd`/`artd` using the shipped Baseline Profile if present |
| Commit | appId assigned (or preserved), permissions reconciled, data directories created, `ACTION_PACKAGE_ADDED` / `ACTION_PACKAGE_REPLACED` broadcast |
| Update | every process of the package is killed; components restart cold on next use |

**Splits at runtime.** A feature module's code is **not present** until it is installed, so `Class.forName`/direct references into it fail on a device that never downloaded it. `SplitInstallManager` requests it, and `installedModules` is the honest way to ask what is actually there. Config splits are transparent — but they are also why "it works on my device" can hide a missing-language or missing-ABI bug.

**What an update does to a running app.** The process is killed, so anything in memory is gone; a `Service` doing work is stopped; a foreground notification disappears; pending `Handler` work never runs. Combined with `lmkd` and the freezer, this is the third independent reason your process can vanish without an exception.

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

        splitInstallManager.registerListener { state ->
            when (state.status()) {
                SplitInstallSessionStatus.DOWNLOADING ->
                    onProgress((100 * state.bytesDownloaded() / state.totalBytesToDownload()).toInt())
                SplitInstallSessionStatus.INSTALLED -> onReady()
                SplitInstallSessionStatus.FAILED -> onFailed()
                else -> Unit
            }
        }

        splitInstallManager.startInstall(request)
            .addOnFailureListener { onFailed() }        // no network, no storage, user declined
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
- `adb install-multiple`/`bundletool build-apks --connected-device` is the only faithful way to test a split configuration; a universal APK is not what users receive.

### 7 · 🧠 Misconceptions
- *"Users install my APK."* Play installs a *set of split APKs* derived from your AAB for that specific device.
- *"An update is seamless."* It is a process kill plus a cold start, with new code and new resources.
- *"Feature modules are lazy imports."* They are downloads that can fail, be declined, or be removed later.
- *"Signature verification happens once at install."* dm-verity verifies system blocks continuously, and `PackageManager` re-checks signing identity on every update.
- *"`targetSdk` is a compatibility hint."* It selects enforced behaviour, and Play sets a hard floor for what you may publish.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Splits cut download and install size substantially | "What the user actually installed" differs from what you build locally |
| Sessions make install atomic and multi-APK-coherent | More moving parts to reason about when an install fails |
| Signature and rotation rules make hijacking an installed app hard | Key management mistakes are unrecoverable |
| Install-time dexopt with a Baseline Profile makes the first launch fast | Install takes longer; profiles must be maintained |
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
Android's diagnostic surface exists mostly for the platform's own developers, which is why it is powerful, unstable and undocumented in places. `dumpsys` is a Binder call into each service's `dump()` method — the same services apps talk to — so its output is exactly the service's own view of the world. Perfetto records from the kernel's ftrace ring buffer plus in-process `atrace` markers, which is why it can put your main thread, the RenderThread, `system_server` and SurfaceFlinger on one timeline with a shared clock.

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
// Your own trace sections land on the same Perfetto timeline as framework slices,
// which is what makes "my work" and "the frame it delayed" visible together.
// androidx.tracing:tracing-ktx — trace() is a no-op when tracing is not active.
class CartRepository(private val api: CartApi, private val dao: CartDao) {

    suspend fun refresh(cartId: String): Cart = trace("CartRepository.refresh") {
        val remote = trace("CartRepository.fetch") { api.fetchCart(cartId) }
        trace("CartRepository.persist") { dao.upsert(remote.toEntity()) }
        remote.toDomain()
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`dumpsys` output is not an API.** Field names and formats change between releases; never parse it in shipping code.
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
| **Interpreted** | ART executes a method's dex bytecode directly, with no native code generated for it. | The correctness baseline and the slowest mode; a fresh install with no profile runs startup code this way. |
| **JIT** | ART compiles a method to native code **in-process, at runtime**, after it is observed to be hot, and records it in the app's profile. | Speeds up the current process only; its lasting value is the profile it leaves behind. |
| **AOT** | `dex2oat` compiles selected methods to native code **before execution**, writing `.odex`/`.vdex`/`.art`, driven by a compilation filter and (usually) a profile. | Startup-critical code can be native on first launch — but only if a profile selected it. "The app is AOT-compiled" is never true of the whole app in normal operation. |
| **RSS** | Resident Set Size: every physical page currently mapped by the process, each counted **in full**. | Double-counts Zygote-shared pages across every app; useless for attributing memory to one app. |
| **PSS** | Proportional Set Size: private pages + Σ(shared page ÷ number of sharers). | The system's attribution metric — what `dumpsys meminfo`, `lmkd` reasoning and Play Vitals are based on. |
| **USS** | Unique Set Size: private pages only. | The honest estimate of what killing this process would return to the system. |
| **Process** | An OS-level address space with its own UID, `oom_score_adj`, ART heap and Binder thread pool; created by forking the Zygote. | The unit of isolation, of memory accounting and of **death**. |
| **Thread** | A schedulable execution context inside a process, sharing its heap; subject to cgroup/cpuset placement and priority. | The unit of concurrency and of CPU scheduling — a "background" thread may be confined to little cores. |
| **Task** | A **framework** concept: an ordered stack of activities that the user perceives as one journey, managed by `ActivityTaskManagerService`. Nothing to do with an OS task. | Overloaded term: in Linux docs "task" means a thread. On Android, "task" means the back stack in Recents. |
| **Binder node / proxy** | The **node** is the object living in the server process; the **proxy** (`BinderProxy`) is the client-side handle to it, valid only in the process that received it. | Explains why you cannot pass a proxy through a non-Binder channel, and why `linkToDeath` is per-proxy. |
| **Transaction** | One request+reply pair through the Binder driver, copied into the receiving process's shared buffer. | The unit the ~1 MB limit applies to — collectively, not individually. |
| **CE / DE storage** | Credential-Encrypted data is decryptable only after the user unlocks; Device-Encrypted data is available from boot. | Determines what a `directBootAware` component may touch before first unlock. |
| **Kernel wakeup source vs partial wakelock** | The kernel suspends when no **wakeup source** is active; a `PARTIAL_WAKE_LOCK` is a userspace request that makes `PowerManagerService` hold one on your behalf, attributed to your UID. | "Wakelock" in a battery report means the attributed userspace lock, not the kernel primitive. |
| **`oom_score_adj`** | The current kernel interface, −1000…1000, written by AMS to `/proc/<pid>/oom_score_adj`; higher = killed sooner. | The obsolete `oom_adj` (−17…15) still appears in old posts and tooling; the scales are different. |
| **zram** | A compressed block device in RAM used as swap for anonymous pages. | Android has "swap" in the `dumpsys` sense without any disk paging — pages get smaller, not evicted. |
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
| Framework permission checks at the Binder boundary | [Protection Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | The stand-in performs access control before delegating to the real operation. | Guard = the service method's `checkPermission`/`noteOp` prologue · Subject = the privileged operation · Client = the calling UID · Policy = PermissionManagerService + AppOps + SELinux. |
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
| `Binder` | **not** the GoF Adapter, despite "wrapping" IPC 🔴 | It does not adapt one interface to another incompatible one; it *is* the transport, with identity and lifetime semantics an Adapter has no notion of. | See the Proxy row — Proxy is the correct classification. |

---

## 🎤 Senior-level questions

**Q1 · Why did Android invent Binder instead of using pipes, sockets or System V IPC?**
**A.** Because the framework's entire security model needs an unforgeable per-call caller identity, and POSIX IPC has none — you would have to build authentication in userspace, where a caller can lie. Binder also gives cross-process reference counting and death notification (so handles cannot dangle when a process is killed, which happens constantly on Android), a kernel-managed server thread pool with **priority inheritance** so a UI-priority caller is not stuck behind a low-priority server thread, and a **single copy** into the receiver's mapped buffer instead of the two copies a socket costs. The price is a fixed, shared ~1 MB buffer per process — which is the direct cause of `TransactionTooLargeException`.

**Q2 · Why fork from a Zygote instead of starting a runtime per app?**
**A.** Because loading the runtime, verifying and initialising thousands of framework classes, decoding framework resources and linking native libraries costs far too much to repeat per app — and, critically, the *result* would not be shared. Forking gives both: the child starts with all of it already done, and Linux keeps the pages **physically shared copy-on-write** until someone writes. The cost is the fork-safety discipline: the Zygote must fork while effectively single-threaded (ART stops its daemon threads around the fork), and every write to a preloaded object permanently un-shares a page.

**Q3 · Why is ART a hybrid of interpreter, JIT and AOT rather than one of them?**
**A.** Both pure designs were tried and both failed in production. Dalvik's interpreter+trace-JIT re-warmed on every launch and never reached good steady-state performance. ART 5.0's full AOT at install produced fast code but made installs and OTAs punishingly slow ("optimising app 1 of 312") and wasted storage on code that never ran. Compiling only what profiles prove hot gets most of the benefit for a fraction of the cost — and Baseline Profiles patch the remaining hole, which is that a fresh install has no profile yet.

**Q4 · A user reports "the app restarted itself" but there is no crash in Crashlytics. What happened and how do you prove it?**
**A.** Almost certainly SIGKILL: `lmkd` reclaimed a cached process, an app update replaced the code, or the user force-stopped it. None of those produce an exception, so no crash reporter can see them. Prove it with `ActivityManager.getHistoricalProcessExitReasons(...)` on the next launch — `REASON_LOW_MEMORY`, `REASON_SIGNALED`, `REASON_USER_REQUESTED` — and correlate with the process's PSS at exit. The fix is never "prevent the kill"; it is to restore state from `SavedStateHandle` plus durable storage.

**Q5 · Production shows `TransactionTooLargeException` only during rotation and backgrounding. Diagnose it.**
**A.** `onSaveInstanceState`'s `Bundle` is marshalled through Binder to `system_server`, which holds it for restoration. The ~1 MB buffer is **per process and shared across all in-flight transactions**, so a Bundle that fits on an idle device fails on a busy one — which is why it is intermittent and why it only appears on lifecycle transitions. Look for `!!! FAILED BINDER TRANSACTION !!!` in logcat just before it. Fix by saving identifiers and scroll positions only, and rehydrating from Room/DataStore.

**Q6 · Perfetto shows dropped frames but the main thread looks idle. Where do you look?**
**A.** At the other three stages. RenderThread may be blocked in `dequeueBuffer` (back-pressure from SurfaceFlinger), the GPU may be the bottleneck (long fence wait, expensive shaders, big texture uploads), or HWC may have fallen back to **client composition** because the layer stack got too complex — which shows up as a long SurfaceFlinger slice, not as app work. Check the Frame Timeline track for whether the app or SurfaceFlinger missed its deadline, then the `freq`/thermal tracks before concluding anything about app code.

**Q7 · An app's background timer stops firing but the app resumes instantly when opened. What is happening?**
**A.** The cached-app freezer. Since Android 11 cached processes are moved to a frozen cgroup — in Android 14 about 10 seconds after entering the cached state — so their threads get no CPU at all: no `Handler` callbacks, no coroutine resumptions, no GC. The process stays resident, which is why resuming is fast. The system also terminates the app's TCP sockets when all of its processes are frozen, so long-lived connections die. Durable background work belongs in `WorkManager`/`JobScheduler`, which unfreeze the app to run.

**Q8 · Why can an app get `OutOfMemoryError` on a device with 3 GB free?**
**A.** The Java heap has a per-app ceiling (`dalvik.vm.heapgrowthlimit`, surfaced as `ActivityManager.getMemoryClass()`), entirely unrelated to free system RAM. On top of that, a single large array needs a contiguous run, and Bitmap pixel data has lived on the **native** heap since Android 8 — so a process can be huge in `dumpsys meminfo` while its Java heap is fine, or die of OOM with a modest PSS. `largeHeap` raises the ceiling, lengthens collections and makes you a fatter `lmkd` target; it is a stopgap, not a fix.

**Q9 · Your app ANRs on input dispatch, and the ANR trace's main thread is sitting in `BinderProxy.transactNative`. Whose bug is it?**
**A.** Possibly not yours. The main thread is blocked waiting for a reply from a framework service — if `system_server` is contended (a package scan, a broadcast storm, a WMS transition backlog), every app blocked on a synchronous transaction is a candidate for the same ANR. Confirm by checking whether other apps ANRed in the same window and whether `Watchdog` logged anything. Your remaining responsibility is real, though: that call should not have been on the main thread in the first place.

**Q10 · A microbenchmark says a function takes 4 ms; in the app it takes 1 ms. Why?**
**A.** Core placement and clocks. A background-priority thread — or any thread in a background cpuset — is typically confined to little cores, while the same code on a foreground app's main thread can run on a big core at a much higher frequency. Add governor ramp-up (short bursts may finish before the frequency rises) and thermal throttling (late iterations run slower than early ones), and any measurement that does not control priority, cpuset, charging state and temperature is noise. This is precisely what Macrobenchmark's device setup exists to control.

**Q11 · Why does an app update kill the running process, and what breaks because of it?**
**A.** The running process has the *old* APK's dex and resources mapped; leaving it alive after the file is replaced yields class-not-found and missing-resource failures. So `PackageManagerService` kills every process of the package on update. What breaks is anything that assumed continuity: in-memory state, a running `Service` with a foreground notification, pending `Handler` work, and any open file descriptor to the old APK. It is the third independent reason (with `lmkd` kills and the freezer) that your process may vanish without an exception.

**Q12 · An exported bound service in your app is being used by another app you did not authorise. What went wrong and how do you fix it?**
**A.** The service was exported without a caller check. Binder *offers* the caller's UID, but nothing enforces that you look at it. Fix by declaring a `signature`-level permission and calling `checkCallingPermission()` in every method, verifying the calling package set with `getPackagesForUid()`, and only then using `clearCallingIdentity()`/`restoreCallingIdentity()` around your own privileged work — in that order. Clearing the identity before authorising is how you build a confused deputy that lends your permissions to every app on the device.

**Q13 · Why did Android move from file paths to `content://` URIs for shared data?**
**A.** A path implies ambient authority over everything reachable from it and cannot express "this file, for this app, revocably". A URI carries an authority, a document identity and a **grant** the system checks on every open, works across user profiles and cloud document providers that have no path at all, and can be revoked. Scoped storage plus FUSE/MediaProvider then made that the only route to other apps' media, which also closed the "one permission reads everyone's photos" hole that the old `/sdcard` model left open.

**Q14 · How would you determine which garbage collector is actually running on a user's device — and why is the question not silly?**
**A.** Read `logcat -s art`: the GC lines name the collector and the cause. It is not silly because ART ships as a **Mainline module**, so the collector follows the ART module version rather than the platform release — Concurrent Copying has been the default since Android 8, generational since Android 10, and a **Generational Concurrent Mark-Compact** collector arrived in Android 16 QPR2. Any statement of the form "Android *N* uses collector *X*" is now only approximately true.

---

## ✅ Best practices checklist

- 🔴 Treat every framework manager call as potential IPC into `system_server`; never put one in `onBindViewHolder`, `onDraw`, or a per-frame loop.
- 🔴 Keep `Bundle`/`onSaveInstanceState` payloads to identifiers, scroll positions and small primitives — never bitmaps, lists of `Parcelable`s, or nested state graphs.
- 🔴 Handle `DeadObjectException` and `linkToDeath` on every bound-service client; a remote process dying is normal, not exceptional.
- 🔴 Check the caller in every exported component (`checkCallingPermission`, `getCallingUid`, `getPackagesForUid`) **before** any `clearCallingIdentity()`, and always restore it in a `finally`.
- 🔴 Design for process death: `SavedStateHandle`/`rememberSaveable` for UI state, durable storage for anything the user authored, and no reliance on statics surviving.
- 🔴 Never retain a dispatched `MotionEvent`, `Message` or `Parcel` — they are pooled and recycled after dispatch.
- 🔴 Release wakelocks in `finally`, always with a timeout, and prefer `WorkManager` constraints to holding one at all.
- 🔴 Use `FileProvider` + a URI grant to share files; passing a `file://` URI throws, and reconstructing a path from a `content://` URI is wrong even when it appears to work.
- 🔴 Do not use hidden APIs or reflection into `frameworks/base`; non-SDK restrictions will break it and the platform owes you nothing.
- 🟠 Ship a Baseline Profile for startup and your top scroll path, and regenerate it when those paths change materially.
- 🟠 State the `CompilationMode` alongside every startup measurement, and reset device compilation state (`cmd package compile --reset`) before a benchmark run.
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

**Next:** [20 · Firebase & Google Play Services →](20-firebase-and-play-services.md)
