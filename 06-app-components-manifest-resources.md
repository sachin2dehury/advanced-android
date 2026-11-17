# 06 · App Components, Manifest & Resources

> An Android app has no `main()`. It is an **install-time declaration** of entry points, permissions, process boundaries and configuration-selected resources that `system_server` can activate long after your heap was reclaimed. Every oddity in this chapter — the manifest, `Intent`, `PendingIntent`, launch modes, `resources.arsc` — follows from that one inversion of control.

**In this chapter:**
[Definitions](#precise-definitions) · [Four components](#the-four-app-components) · [Process start](#process-start--activitythread) · [App Startup](#app-startup-androidxstartup) · [Activity lifecycle](#activity--its-lifecycle) · [Launch modes & tasks](#launch-modes--tasks) · [Intent resolution](#intent--intent-resolution) · [PendingIntent](#pendingintent) · [Package visibility](#package-visibility) · [Deep linking](#deep-linking--app-links) · [Fragment](#fragment) · [Service](#service) · [BroadcastReceiver](#broadcastreceiver) · [ContentProvider](#contentprovider) · [Processes](#processes) · [Manifest](#the-manifest-line-by-line) · [Resources](#resources) · [Localisation](#localisation--i18n) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine an Android app not as a desktop program that runs from top to bottom (`main()`), but as a **modular hospital with four specialized departments (`Activity`, `Service`, `BroadcastReceiver`, `ContentProvider`) registered with the city's central 911 dispatch (`system_server`)**.
> - Before a single doctor is hired (before your Linux process even exists), the city reads your building blueprint (`AndroidManifest.xml`) and your multilingual signage catalog (`resources.arsc`) at construction time (app install).
> - When a call comes in (an `Intent` from the launcher, a push notification, or another app's photo picker), 911 dispatch checks its blueprint index (`PackageManagerService`), unlocks only the specific hospital wing if the caller has a security badge (`exported` + permissions), wakes up the building (`Zygote` fork → `ActivityThread`), and routes the patient directly to Room 302 (`Activity.onCreate` or `onNewIntent`).
> - If the city runs low on electricity (RAM), it can shut down your building silently overnight while keeping a clipboard of which rooms the patient visited (`Task` + `Bundle` saved in `system_server`) so the hospital can reconstruct the exact room state the instant the patient looks back.

### Compass: How to read this chapter if you're new

| Core Mechanism | Plain-English Role | The #1 Question It Answers |
|---|---|---|
| **The 4 App Components & `AndroidManifest.xml`** | The install-time contract telling `system_server` which entry points exist and who may call them. | *"Why does an undeclared `Activity` or `Service` fail even though the class compiles?"* |
| **Process Start & `ContentProvider` Order** | `Zygote` fork → `ActivityThread.main()` → **`ContentProvider.onCreate()`** → `Application.onCreate()` → Component. | *"How can adding a third-party library slow down cold start before `Application.onCreate()` even runs?"* |
| **Tasks, Back Stack & Launch Modes** | System-owned stacks of `ActivityRecord`s mutated by `launchMode` and `FLAG_ACTIVITY_*`. | *"Why did tapping a notification ignore my new extras and skip `onCreate()`?"* |
| **`Intent` Resolution & `PendingIntent`** | Late-bound routing requests and delegated UID capability tokens. | *"Why does an implicit `Intent` fail without `CATEGORY_DEFAULT`, and why must `PendingIntent` be `FLAG_IMMUTABLE`?"* |
| **`resources.arsc` & Qualifier Precedence** | A compiled binary lookup table (`0x7fTTEEEE`) matched against `Configuration` in a fixed precedence order. | *"Why did a French tablet ignore `layout-sw720dp-land/` and render a phone layout instead?"* |

---

```mermaid
sequenceDiagram
    participant L as Launcher
    participant ATMS as ActivityTaskManagerService
    participant PMS as PackageManagerService
    participant Z as Zygote
    participant AT as AppProcess
    L->>ATMS: startActivity MAIN/LAUNCHER
    ATMS->>PMS: resolve component, check exported + permission
    ATMS->>Z: no process, so fork
    Z->>AT: RuntimeInit then ActivityThread.main
    AT->>AT: Looper.prepareMainLooper
    AT->>ATMS: attachApplication with ApplicationThread binder
    ATMS->>AT: bindApplication
    AT->>AT: LoadedApk, Instrumentation, Application.attachBaseContext
    AT->>AT: installContentProviders, every provider onCreate
    AT->>AT: Application.onCreate
    ATMS->>AT: ClientTransaction - LaunchActivityItem, ResumeActivityItem
    AT->>AT: Activity onCreate, onStart, onResume, first frame
```

---

## Precise definitions

The words in this chapter are routinely used interchangeably and are not interchangeable.

| Term | Rigorous definition | The trap |
|---|---|---|
| **App component** | **Plain English:** One of the four official entry-point classes the Android OS can wake up and launch on its own. Formally, one of exactly four classes — `Activity`, `Service`, `BroadcastReceiver`, `ContentProvider` — that `system_server` can construct inside your process and drive over Binder, addressed by a `ComponentName` parsed from the manifest at install time. | `Application`, `Fragment`, `ViewModel` and `Worker` are **not** components. Nothing outside your app can address them. |
| **Task** | **Plain English:** A stack of screens representing one user workflow (like "buying shoes") that shows up as a card in Recents, even if those screens come from multiple apps. Formally, a `system_server`-owned stack of `ActivityRecord`s representing one user-facing job, identified by a `taskId` and grouped by `taskAffinity`. It can contain activities from several packages. | A task is not a process and not an app. Your camera-picker flow may live in *your* task while running *their* code. |
| **Back stack** | **Plain English:** The history list of Activities inside a single Task that gets popped when the user swipes Back. Formally, the ordered activity list *inside one task* that the system Back gesture pops. | `FragmentManager` and Navigation each have their own independent "back stack". Three different stacks share the name. |
| **Process** | **Plain English:** A running Linux sandbox with its own memory heap and main UI thread, cloned from `Zygote`. Formally, a Linux process forked from Zygote: one `ActivityThread`, one main `Looper`, one `Application` instance, one heap, one `ClassLoader`. | One app can own several; one process can host activities belonging to several tasks. |
| **Exported** | **Plain English:** A manifest switch (`android:exported="true"`) that opens a component's door so other apps or the OS can call it. Formally, `android:exported="true"` — the component's Binder entry point is reachable from another UID. | Exported ≠ unprotected: `android:permission` still gates it. And `exported="false"` does not revoke a URI permission you explicitly granted. |
| **Enabled** | **Plain English:** A master switch that turns a component on or off in `PackageManager` as if it were added or removed from the manifest. Formally, `android:enabled` / `PackageManager.setComponentEnabledSetting()` — whether the component exists at all for intent resolution. | Enabled state set at runtime is **persistent** across reboots and app updates. Disabling a `LAUNCHER` alias removes your icon until you re-enable it. |
| **Intent filter** | **Plain English:** A checklist in the manifest declaring what kinds of implicit `Intent` requests (`ACTION_SEND`, `https://...`) a component knows how to handle. Formally, a declarative predicate over action + categories + data that `PackageManagerService` evaluates before your code runs. | It is documentation, not a security boundary. `exported` and permissions are the boundary. |
| **Resource qualifier** | **Plain English:** A suffix on a `res/` folder name (like `-night` or `-sw600dp`) telling Android when to pick that folder's files. Formally, a configuration predicate encoded in a resource directory name, evaluated in a **fixed platform precedence order**. | Qualifiers must appear in the directory name in table order; wrong order means the directory is silently ignored, not an error. |
| **Configuration** | **Plain English:** A snapshot of the device's current environment (language, dark mode, screen size, font scale, orientation) used to pick resources. Formally, the `Configuration` object (locale list, density, layout direction, night mode, size buckets, API level) that `ResourcesImpl` matches candidates against. | `Resources.getSystem()` carries the *device* configuration; per-app locale and night-mode overrides are absent from it. |
| **Cold / warm / hot start** | **Plain English:** *Cold* = starting from a dead process; *Warm* = process is alive in RAM but the Activity must be recreated; *Hot* = both process and Activity are alive and just brought to the front. Formally, Cold: no process — Zygote forks, `ActivityThread.main()` runs. Warm: process alive, activity must be created. Hot: process and activity alive, only resumed. | "Cold start" is about the *process*, not about whether the user has opened the app before. |

---

## The four app components

🟢 **Do this:** treat the manifest as an API contract with the OS, and every exported component as a public network endpoint.

### 1 · In one line
`Activity`, `Service`, `BroadcastReceiver` and `ContentProvider` are the only classes `system_server` can instantiate and drive inside your process without your app already running — which is exactly why they must be declared in the manifest at install time.

### 2 · The problem it solves
A desktop program owns its process: `main()` starts, allocates, and exits when it decides to. Android has to break every one of those assumptions:

- The launcher must draw your icon and label **before your process exists**.
- Play must decide whether a device can install you **before any byte of your code runs**.
- A photo picker must hand a `content://` URI to a *dead* app and have it come alive holding that URI.
- The kernel's low-memory killer must be free to destroy your process at any moment and the user must not notice.

If entry points were discovered by scanning the classpath at runtime, none of that is possible — the classpath is not readable until the process exists, and a process must not be forked before the system knows the request is legal. The manifest exists to move that knowledge to install time.

### 3 · Why it was designed this way

| Force | Design consequence |
|---|---|
| Memory pressure | Any process is killable at any time, so entry points must be re-enterable from a cold heap. |
| Frame deadline | Lifecycle callbacks run on the main `Looper`; component start-up cost is directly user-visible. |
| Security sandbox | Cross-UID reachability has to be decidable by `system_server` alone, without executing app code. |
| Fragmentation | Behaviour is gated on `targetSdk` so old declarations keep old semantics forever. |
| Battery | Components the OS starts (receivers, services) must be throttleable centrally, not per app. |

### 4 · 🏗️ How it works internally
At install, `PackageManagerService` parses the APK's **binary** `AndroidManifest.xml` into `ParsedActivity` / `ParsedService` / `ParsedProvider` / `ParsedActivity` (receiver) objects held in `system_server`, and indexes their intent filters into `ComponentResolver`'s `IntentResolver` tables keyed by action, scheme, authority and MIME type. That index — not your classes — is what a start request is matched against.

Only after `ActivityTaskManagerService` / `ActivityManagerService` has decided the request is legal does anything of yours load: `ActivityThread` resolves the class through `LoadedApk`'s `ClassLoader` and `Instrumentation` constructs it. Two consequences fall out immediately:

- A class that exists but is not declared is **unreachable**, with no error anywhere.
- A declared class that does not exist fails with `ClassNotFoundException` at *start* time, not install time — which is why manifest/ProGuard mismatches surface as user crashes.

| Component | Started by | Runs on | Typical cost | Ends when |
|---|---|---|---|---|
| `Activity` | `startActivity`, launcher, deep link, `PendingIntent` | Main thread, owns a window + `ActivityRecord` | Window + `ViewRootImpl` + theme inflation | `finish()`, Back, task removal, process death |
| `Service` | `startService`/`startForegroundService`, `bindService` | Main thread, no window | Cheapest component; the *policy* around it is expensive | `stopSelf`/`stopService`, last unbind, system reclaim |
| `BroadcastReceiver` | Broadcast dispatch (manifest or runtime) | Main thread, object discarded after `onReceive` | Can fork a whole process for one callback | `onReceive` returns (or `goAsync()` result finishes) |
| `ContentProvider` | Any `ContentResolver` call, **and unconditionally at process start** | Main thread for `onCreate`, binder pool for calls | Paid on *every* cold start whether used or not | Process death only |

### 5 · Example
```kotlin
// The declaration is the contract. This Activity is reachable by other apps
// (exported), so treat everything arriving in `intent` as untrusted input.
//
// <activity
//     android:name=".share.ReceiveShareActivity"
//     android:exported="true">
//     <intent-filter>
//         <action android:name="android.intent.action.SEND" />
//         <category android:name="android.intent.category.DEFAULT" />
//         <data android:mimeType="image/*" />
//     </intent-filter>
// </activity>
class ReceiveShareActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // ❌ Never: intent.getStringExtra("path").let { File(it).readBytes() }
        //    A caller from any UID controls that string.
        // ✅ Accept only a URI you can read through the grant the sender attached.
        val shared: Uri? = IntentCompat.getParcelableExtra(intent, Intent.EXTRA_STREAM, Uri::class.java)
        if (shared == null || shared.scheme != ContentResolver.SCHEME_CONTENT) {
            finish()
            return
        }
        viewModel.importSharedImage(shared)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- `android:exported` is **mandatory** for any component with an `<intent-filter>` when `targetSdk >= 31`; omitting it is a build failure, and blindly setting `true` to fix the build is the most common way to ship an unintended IPC surface.
- A component declared in a library manifest is merged into yours and is yours to defend. Review the merged manifest, not your source manifest.
- Manifest-declared components cannot be added, removed or renamed at runtime — only enabled/disabled. Feature flags that gate a component must use `setComponentEnabledSetting`, and that state persists across updates.
- R8 keeps manifest-referenced classes automatically, but not classes referenced only from `android:name` strings you build dynamically.
- `android:name=".Foo"` is relative to the **manifest `package`**, which since AGP 7 is decoupled from `applicationId` (`namespace` in `build.gradle.kts`). Renaming `namespace` silently changes which class every relative name resolves to.

### 7 · 🧠 Misconceptions
- *"My app starts at `Activity.onCreate()`."* — Six framework phases run first: fork, `ActivityThread.main()`, `bindApplication`, `attachBaseContext`, every `ContentProvider.onCreate()`, then `Application.onCreate()`.
- *"The manifest is boilerplate the IDE manages."* — It is the only description of your app that `system_server` and Play ever read. Most cross-app security incidents are manifest bugs.
- *"There are four components plus `Application`."* — `Application` is a per-process object with no `ComponentName`, no intent filter, and no way to be started from outside.
- *"An `<intent-filter>` restricts who can call me."* — It *advertises* what you accept. Any UID can send an explicit intent to an exported component that has no filter at all.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| The OS can start, kill and restart you with zero cooperation, which is what makes 2 GB devices usable | Lifecycle is externally driven; correctness depends on callbacks you do not call |
| Install-time parsing means routing/permission decisions cost no app CPU and no cold start | Component set is frozen at build; runtime flexibility is limited to enable/disable |
| Cross-app composition (share, pick, view) works between apps that never knew about each other | Every exported component is IPC attack surface, ~1 MB Binder buffer shared per process |
| Play can filter installs by `<uses-feature>`/`<uses-sdk>` before download | A library's manifest entry becomes your permission, your provider, your startup cost |

### 9 · 🎯 When to use / avoid

| Use a real component when… | Use instead… |
|---|---|
| The OS, another app, or a notification must reach you from a dead process | An in-process class, `Flow`, or a repository — no manifest entry needed |
| You publish structured data or files across the UID boundary | Direct function calls inside your module |
| You must react to a system event that only fires as a broadcast | `WorkManager` constraints (`NetworkType`, `requiresCharging`) which the OS batches for you |
| You need a user-visible ongoing task with a notification | `WorkManager` for deferrable work — it survives reboot and respects Doze |
| You need an entry point for a widget, tile or app shortcut | A destination inside your existing single Activity |

### 10 · 🔍 How to observe it
```bash
# Everything system_server knows about you, parsed from the manifest at install:
adb shell dumpsys package com.example.app

# The resolver table — what your filters actually matched into:
adb shell dumpsys package com.example.app | sed -n '/Activity Resolver Table/,/Receiver Resolver Table/p'

# Ask the resolver a question directly, bypassing your app's package visibility:
adb shell cmd package query-intent-activities -a android.intent.action.SEND -t image/png
```
In Android Studio, **Build → Analyze APK → AndroidManifest.xml** shows the merged, binary-decoded manifest that actually shipped — not the source file.

### 11 · 📚 References
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>
- <https://developer.android.com/about/versions/12/behavior-changes-12#exported>
- <https://developer.android.com/guide/topics/manifest/activity-element>

---

## Process start & `ActivityThread`

🟢 **Do this:** treat cold start as a fixed framework protocol you can only make *shorter*, never reorder.

### 1 · In one line
A cold start is Zygote fork → `ActivityThread.main()` → `Looper.prepareMainLooper()` → `bindApplication` → every `ContentProvider.onCreate()` → `Application.onCreate()` → `LaunchActivityItem`; your first line of code runs at step five, and every millisecond before first frame is on the critical path.

### 2 · The problem it solves
Starting a JVM per app launch is unaffordable: class loading, verification and JIT warm-up of the framework alone cost hundreds of milliseconds and tens of MB. Zygote solves it by loading and pre-initialising the framework **once at boot**, then `fork()`ing for every app — the child inherits a warm heap with framework classes already loaded and resources already mapped, and copy-on-write means most of those pages are never actually duplicated.

But a forked process is a blank slate with respect to *your* app: it has no `Application`, no `Context`, no `ClassLoader` for your dex. The `bindApplication` protocol exists to bootstrap that, and `ActivityThread` is the state machine that runs it.

### 3 · Why it was designed this way
The design trades **flexibility for start latency and memory**. Because the framework is pre-loaded before the fork, apps cannot choose their framework version — but they start in tens of milliseconds instead of seconds, and a hundred processes share one copy of framework code.

The second trade-off is that `system_server` drives your lifecycle over Binder rather than your process polling for work. That keeps policy (who may start what, when, and at what priority) in one privileged place, at the cost of your app never knowing *why* a callback arrived.

### 4 · 🏗️ How it works internally
1. **Fork.** `ZygoteInit` accepts a socket command from `system_server`, forks, and the child runs `RuntimeInit.applicationInit()` which reflects into `ActivityThread.main(String[])`.
2. **Main looper.** `main()` calls `Looper.prepareMainLooper()`, constructs `ActivityThread`, calls `attach(false, startSeq)`, then `Looper.loop()`. If `loop()` ever returns, the framework throws `RuntimeException("Main thread loop unexpectedly exited")` — the main thread is *defined* as the thread running that loop.
3. **Attach.** `attach()` calls `IActivityManager.attachApplication(mAppThread, startSeq)`. `mAppThread` is an `ApplicationThread`, an `IApplicationThread.Stub` — a **Binder stub, not a Java `Thread`**. This is the single most-misread class name in the framework.
4. **Bind.** `system_server` calls back into `ApplicationThread.bindApplication(...)`, which posts `H.BIND_APPLICATION` to the main looper. `handleBindApplication()` then, in order: sets the process name via `Process.setArgV0`, builds `LoadedApk` (your `ClassLoader`, your resources), creates `Instrumentation`, creates the app `ContextImpl`, and calls `Instrumentation.newApplication()`.
5. **`attachBaseContext`.** `Application.attach(context)` invokes `attachBaseContext(context)`. This is the earliest app code that can run and the only place `Context` exists before `onCreate` — it is where `SplitCompat.install()` goes (and where `MultiDex.install()` went, 🔵 obsolete since minSdk 21 + AGP native multidex).
6. **Providers.** `installContentProviders()` runs **before** `Application.onCreate()`. Each declared provider for this process is class-loaded, constructed, `attachInfo()`-ed and its `onCreate()` called on the main thread. Publishing must finish within roughly **10 s** or the process is killed.
7. **`Application.onCreate()`.** `Instrumentation.callApplicationOnCreate(app)`.
8. **Activity.** `system_server` sends a `ClientTransaction` carrying `LaunchActivityItem` (+ `ResumeActivityItem`), executed by `TransactionExecutor`. `performLaunchActivity()` calls `Instrumentation.newActivity()`, `Activity.attach()` (base context, window, token, `mMainThread`), then `callActivityOnCreate()`.
9. **First frame.** `onResume` → `WindowManagerGlobal.addView` → `ViewRootImpl` → first `Choreographer#doFrame` traversal. Only now does the user see anything; `ActivityTaskManager` logs `Displayed com.example/.MainActivity: +NNNms`.

**Multi-process:** steps 1–7 repeat *in full* for every process. `Application.onCreate()` runs once **per process**, not once per app — an `:remote` service start pays your entire DI graph, logging setup and SDK init again.

**`Instrumentation`** is the seam the whole test stack hangs on: `AndroidJUnitRunner` *is* an `Instrumentation`, and because it owns `newActivity`/`callActivityOnCreate`, `ActivityScenario` and Espresso can drive lifecycle deterministically. See [19 · Platform internals](19-platform-internals.md) for `system_server`, Binder threading and `ClientTransaction` details.

### 5 · Example
```kotlin
class ShopApplication : Application() {

    // Static since API 28 — reliable, no ActivityManager scan, safe before onCreate.
    private val isMainProcess: Boolean
        get() = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            getProcessName() == packageName
        } else {
            // Pre-28 fallback: the process name is the cmdline of this pid.
            File("/proc/self/cmdline").readText().trim('\u0000') == packageName
        }

    override fun attachBaseContext(base: Context) {
        super.attachBaseContext(base)
        // Runs before onCreate and before any provider. Dynamic-feature resources
        // must be installed here or later code will not see split assets.
        SplitCompat.install(this)
    }

    override fun onCreate() {
        // Trace before super so the section covers the whole callback in Perfetto.
        Trace.beginSection("ShopApplication.onCreate")
        super.onCreate()
        try {
            if (!isMainProcess) return          // :playback process needs none of this
            CrashReporter.install(this)         // must be first: it reports the rest
            ProcessLifecycleOwner.get().lifecycle.addObserver(SessionTracker)
            // Everything else is deferred until after the first frame is on screen.
        } finally {
            Trace.endSection()
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Work in `Application.onCreate()` is charged to **every** entry point: a widget refresh, a `BOOT_COMPLETED` receiver and a Firebase message all pay it, not just app launch.
- `attachBaseContext` runs before resources are fully configured; calling `getString()` there can return the wrong locale under per-app language settings.
- `Application.onTerminate()` is never called on a real device — it exists for the emulator's simulated process teardown only. There is no process-shutdown hook.
- Blocking I/O in `Application.onCreate()` is the single most common cause of "startup ANR" reports, because the 5 s input-dispatch timer can start before your first frame.
- `Instrumentation` is replaceable, so anything that assumes `newActivity` produces exactly your class breaks under Robolectric and instrumentation test runners.

### 7 · 🧠 Misconceptions
- *"`ApplicationThread` is a background thread."* — It is a Binder stub. Its methods run on a Binder thread pool thread and immediately post to the main looper.
- *"Zygote forks a copy of my app."* — Zygote contains only the framework. Your dex is loaded after the fork, in `bindApplication`.
- *"`Application.onCreate()` is the earliest hook."* — `attachBaseContext` and every `ContentProvider.onCreate()` run before it. Libraries exploit exactly that ordering.
- *"Cold start ends at `onCreate()`."* — Vitals and `am start -W` measure to first frame. Heavy `onCreate` work that defers layout still counts.

### 8 · ✅❌ Pros & cons

| Aspect | Zygote + `ActivityThread` model | Cost |
|---|---|---|
| Start latency | Framework pre-loaded and pre-verified before fork | App dex load, verification and provider init still on the critical path |
| Memory | Copy-on-write sharing of framework heap/classes across all app processes | Every extra process re-pays app-level init (DI graph, SDKs) with no sharing |
| Determinism | One fixed sequence, identical on every device | You cannot reorder it — provider init before `Application.onCreate` is not negotiable |
| Testability | `Instrumentation` is a clean substitution point | Anything caching `Application` statically breaks between tests |
| Framework version | Locked to the device image | No per-app framework upgrades; hence the AndroidX compat layer |

### 9 · 🎯 When to use / avoid

| Do this in `Application.onCreate()` | Put it somewhere else |
|---|---|
| Crash reporter installation (must precede everything it reports) | Analytics/session SDKs → after first frame, via `Lifecycle` observer or `Handler.post` |
| Cheap process-wide singletons with no I/O | Anything touching disk, network or `SharedPreferences` → lazy or coroutine after draw |
| `StrictMode` policy in debug builds | Feature-specific setup → the feature's entry point |
| A process-name guard around all of the above | Library init → an `androidx.startup` lazy `Initializer` |

### 10 · 🔍 How to observe it
```bash
# Authoritative cold-start number, including first frame:
adb shell am start -W -S -n com.example.app/.MainActivity   # TotalTime / WaitTime

# The framework's own measurement, on every launch:
adb logcat -s ActivityTaskManager:I | findstr Displayed
```
Perfetto with the "app startup" preset shows `bindApplication`, `activityStart` and `Choreographer#doFrame` slices; your `Trace.beginSection` names appear inline. Macrobenchmark's `StartupTimingMetric` is the regression gate for CI.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/launch-time>
- <https://developer.android.com/reference/android/app/Application>
- <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/app/ActivityThread.java>
- <https://developer.android.com/guide/components/processes-and-threads>

---

## App Startup (`androidx.startup`)

🟢 **Do this:** use it to make library initialisation *ordered and lazy*; do not expect the consolidation alone to be a win.

### 1 · In one line
`androidx.startup` replaces the "every SDK ships its own auto-init `ContentProvider`" pattern with a single `InitializationProvider` plus a topologically ordered graph of `Initializer<T>` objects that you can make lazy or delete.

### 2 · The problem it solves
Because `installContentProviders()` runs before `Application.onCreate()`, a provider is the only guaranteed hook a library can use to initialise itself without asking the app developer to write a line of code. So libraries used it — Firebase, WorkManager, Lifecycle, Emoji2, Room's multi-instance invalidation, ad SDKs, all of them. A real app in 2019 could ship eight to fifteen auto-init providers, and each one costs:

- a `<provider>` entry with a unique authority in the merged manifest,
- class loading + construction + `attachInfo()` + `onCreate()` **on the main thread, before your app code**,
- and no ordering guarantee, no laziness, and no supported way to opt out.

The pathological version is a library whose `onCreate()` opens a database or reads `SharedPreferences` — synchronous disk I/O executed before you could possibly have deferred it.

### 3 · Why it was designed this way
The constraint is that the *hook* must stay a `ContentProvider` — nothing earlier exists. So App Startup keeps exactly one provider and turns the rest into **metadata**. That converts N provider registrations into 1 provider + N `<meta-data>` entries, adds a dependency edge model the platform never had, and — crucially — makes "eager" an opt-in property of each initialiser rather than a property of the mechanism.

Honest framing: the per-provider saving is small (a few hundred microseconds to a couple of milliseconds each). **The real win is that `dependencies()` gives you a safe way to move work off the eager path**, which the raw provider model did not.

### 4 · 🏗️ How it works internally
`startup-runtime` declares one provider:

```xml
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge" />
```

`InitializationProvider.onCreate()` calls `AppInitializer.getInstance(context).discoverAndInitialize()`, which reads its **own** `<meta-data>` entries via `PackageManager.getProviderInfo(..., GET_META_DATA)`. Every entry whose value is the string `androidx.startup` names an `Initializer` class:

```xml
<meta-data android:name="com.example.log.LoggingInitializer"
           android:value="androidx.startup" />
```

For each discovered class `AppInitializer` runs a depth-first walk: it pushes the class onto a `mDiscovered` set, recurses into `dependencies()` first, then calls `create(context)` and caches the result in `mInitialized` keyed by class. Re-entering a class already on the stack throws `IllegalStateException("Cannot initialize … Cycle detected.")`. Lazy consumers call `AppInitializer.getInstance(context).initializeComponent(Foo::class.java)`, which runs the same walk on demand and returns the cached instance thereafter.

Two levels of opt-out, both merger directives:

| Goal | Directive |
|---|---|
| Disable one library's initialiser, keep App Startup | `<meta-data android:name="…Initializer" tools:node="remove" />` inside a `tools:node="merge"` provider element |
| Remove App Startup's provider entirely | `<provider android:name="androidx.startup.InitializationProvider" android:authorities="${applicationId}.androidx-startup" tools:node="remove" />` |

⚠️ Removing `WorkManagerInitializer` without supplying `Configuration.Provider` on your `Application` (or calling `WorkManager.initialize()`) makes the first `WorkManager.getInstance()` throw `IllegalStateException: WorkManager is not initialized properly`. That is the intended contract, not a bug.

### 5 · Example
```kotlin
// 1. Cheap, must be eager: everything else logs through it.
class LoggingInitializer : Initializer<Logger> {
    override fun create(context: Context): Logger =
        Logger.install(context.applicationContext, level = if (BuildConfig.DEBUG) VERBOSE else WARN)

    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}

// 2. Expensive: opens the catalogue DB. Declared but NOT listed in the manifest,
//    so it never runs eagerly — the first screen that needs it triggers it.
class CatalogInitializer : Initializer<CatalogRepository> {
    override fun create(context: Context): CatalogRepository {
        val logger = AppInitializer.getInstance(context).initializeComponent(LoggingInitializer::class.java)
        return CatalogRepository(CatalogDatabase.open(context), logger)
    }

    // Declaring the edge is what guarantees Logger exists inside create().
    override fun dependencies(): List<Class<out Initializer<*>>> =
        listOf(LoggingInitializer::class.java)
}

// 3. Lazy trigger, off the cold-start path, on a background dispatcher.
class CatalogViewModel(app: Application) : AndroidViewModel(app) {
    private val repo = viewModelScope.async(Dispatchers.IO) {
        AppInitializer.getInstance(getApplication()).initializeComponent(CatalogInitializer::class.java)
    }
}
```
```xml
<!-- src/main/AndroidManifest.xml — only LoggingInitializer is eager. -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data android:name="com.example.log.LoggingInitializer"
               android:value="androidx.startup" />
    <!-- Third-party SDK auto-init we do not want before consent: -->
    <meta-data android:name="com.acme.ads.AdsInitializer"
               tools:node="remove" />
</provider>
```

### 6 · ⚠️ Caveats & gotchas
- `create()` runs **on the main thread** during provider init. `androidx.startup` does not make anything asynchronous; it only lets you not run it yet.
- Cycles are detected at runtime, not compile time, and only on the path that is actually initialised — a cycle behind a lazy initialiser can ship undetected.
- The metadata name must be the **fully qualified class name** and is not refactor-safe: renaming the class in Kotlin does not rewrite the manifest string. Failure mode is `StartupException: Unable to instantiate …` at cold start.
- `tools:node="remove"` on a `<meta-data>` only works if your `<provider>` element uses `tools:node="merge"`; a bare provider element with `tools:node="replace"` drops every other library's entry too.
- App Startup does not remove providers you do not control — a library that ships its own provider still ships its own provider. Check the merged manifest, not the dependency list.

### 7 · 🧠 Misconceptions
- *"Adding App Startup speeds up cold start."* — Adding it changes nothing by itself. Moving work behind `initializeComponent()` is what speeds it up.
- *"Initialisers run in declaration order."* — They run in dependency order; anything not expressed in `dependencies()` has undefined relative order.
- *"`dependencies()` injects the dependency."* — It only orders creation. You still fetch the instance yourself via `initializeComponent`.
- *"It replaces dependency injection."* — It has no scopes, no qualifiers, no lifetimes beyond process. Hilt/Dagger own that; see [10 · Dependency injection](10-dependency-injection.md).

### 8 · ✅❌ Pros & cons

| Aspect | With `androidx.startup` | Without (per-library providers) |
|---|---|---|
| Manifest entries | 1 provider + N `<meta-data>` | N providers, N unique authorities |
| Cold-start cost | Provider overhead paid once; eager initialisers still on critical path | Provider overhead × N, all eager, all before `Application.onCreate` |
| Ordering | Explicit DAG, cycle-checked at runtime | Undefined; libraries work around it with retries and static flags |
| Laziness | `initializeComponent()` opt-in per initialiser | Impossible without forking the library |
| Binary size | ~10 KB library | Zero extra |
| Opt-out | `tools:node="remove"` on one `<meta-data>` | `tools:node="remove"` on the whole provider, often breaking the SDK |

### 9 · 🎯 When to use / avoid

| Use `androidx.startup` when… | Use instead… |
|---|---|
| You publish a library that needs zero-config init | Require an explicit `Foo.init(context)` call — clearer, and app authors control timing |
| Several initialisers have a real ordering constraint | Hilt/Dagger with `@Singleton` providers if the graph is app-internal |
| You want SDK init to be lazy without forking the SDK | `tools:node="remove"` plus a manual call at the point of first use |
| The work must complete before the first frame | Nothing — if it must be eager, it is cold-start cost either way; make it cheaper instead |

### 10 · 🔍 How to observe it
```bash
# Which providers actually shipped (the ground truth, after merging):
adb shell dumpsys package com.example.app | sed -n '/Content Provider Authorities/,/^$/p'
```
`Build → Analyze APK → AndroidManifest.xml` lists every merged `<meta-data>`. In Perfetto, provider work appears inside the `bindApplication` slice **before** any `Application.onCreate` slice you added — that gap is exactly the auto-init cost.

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/app-startup>
- <https://developer.android.com/reference/androidx/startup/Initializer>
- <https://developer.android.com/build/manage-manifests>

---

## Activity & its lifecycle

🟢 **Do this:** treat `onStop` as the last callback that will realistically run, and `onDestroy` as best-effort cleanup only.

### 1 · In one line
An `Activity` is a window plus an entry in a system-owned task stack; its lifecycle callbacks describe *visibility and focus*, not object liveness, and only some of them are guaranteed before the process disappears.

### 2 · The problem it solves
A phone shows one app at a time on a device that can run out of memory at any moment. The system needs to (a) tell an app it is no longer visible so it can stop burning battery, (b) reclaim its memory without asking, and (c) put the user back exactly where they were afterwards. A single "closed" callback cannot express that, because "not visible" and "destroyed" and "process gone" are three different events with three different guarantees.

The lifecycle is the protocol for that: `onPause`/`onStop` are *cooperative* notices you will receive, `onDestroy` is a *courtesy* you may not receive, and `onSaveInstanceState` is the only snapshot that survives the process.

### 3 · Why it was designed this way
Two forces shaped it. **Memory pressure** means the system must be able to kill a process with no warning at all — so nothing can be promised at destruction time; the state you need must already be written. **The frame deadline** means every callback runs on the main thread and blocks the next frame, so the protocol is deliberately coarse: a handful of callbacks rather than fine-grained visibility events.

The result is asymmetric and that asymmetry is the whole design: *entering* a state is announced reliably, *leaving existence* is not.

### 4 · 🏗️ How it works internally
`system_server` holds an `ActivityRecord` and sends `ClientTransaction`s carrying lifecycle items; `TransactionExecutor` in your process computes the path from the current state to the requested one and calls the intermediate callbacks itself. That is why you can never receive `onResume` without `onStart` — the executor synthesises the missing steps.

| Callback | Fires when | Guaranteed? | Right use |
|---|---|---|---|
| `onCreate(Bundle?)` | Instance created | Yes | Inflate/compose, wire ViewModel, restore from `SavedStateHandle` |
| `onStart()` | Becoming visible | Yes | Register visible-only observers |
| `onResume()` | Has input focus | Yes | Start camera/sensors/animations |
| `onTopResumedActivityChanged(Boolean)` | API 29+, gains/loses *the* top slot in multi-window | Yes on API 29+ | Exclusive resources (single camera) |
| `onPause()` | Losing focus (may still be visible) | Yes | Stop input-driven work only — runs *before* the next activity resumes, so keep it under a few ms |
| `onStop()` | No longer visible | Yes, while the process lives | Release visible-only resources; last realistic durable-save point |
| `onSaveInstanceState(Bundle)` | Before the instance becomes killable | Only if the system may restore it | Small transient UI state |
| `onDestroy()` | Finishing or config-change recreation | **No** — never runs if the process is killed | Cancel scopes, null out references |
| `onNewIntent(Intent)` | Re-delivery to an existing instance | Only for `singleTop`/`singleTask`/`SINGLE_TOP` | Handle notification/deep-link re-entry |

**Ordering fact that catches everyone:** per the `Activity` reference, `onSaveInstanceState()` "will occur **after** `onStop()` for applications targeting platforms starting with `Build.VERSION_CODES.P`"; for earlier targets it occurs before `onStop()` with no guarantee relative to `onPause()`. Everything after that point is "state already saved" territory — which is precisely when `FragmentTransaction.commit()` throws.

**Discriminating the three destructions.** In `onDestroy`, `isFinishing()` and `isChangingConfigurations()` partition the reasons:

| `isFinishing` | `isChangingConfigurations` | Meaning | ViewModel |
|---|---|---|---|
| `true` | `false` | Real finish: Back, `finish()`, task swipe | `onCleared()` runs |
| `false` | `true` | Rotation / night mode / window resize | Retained, `onCleared()` does **not** run |
| `false` | `false` | System is destroying the activity (or process) to reclaim resources | Gone with the process, `onCleared()` may not run |

`ComponentActivity` (androidx.activity) layers the parts you actually use on top: `LifecycleRegistry`, `SavedStateRegistry`, `ViewModelStore` (retained across configuration change via `NonConfigurationInstances`), `ActivityResultRegistry`, and `OnBackPressedDispatcher` bridged to the platform `OnBackInvokedCallback`. See [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md).

### 5 · Example
```kotlin
class CheckoutActivity : ComponentActivity() {

    private val viewModel: CheckoutViewModel by viewModels()

    // Must be registered before STARTED — field initialiser or onCreate, never onResume.
    private val scanPayment = registerForActivityResult(ScanCardContract()) { card ->
        card?.let(viewModel::onCardScanned)
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { CheckoutScreen(viewModel, onScan = { scanPayment.launch(Unit) }) }
    }

    override fun onStop() {
        super.onStop()
        // Last callback we can rely on. onDestroy may never run, so the draft
        // is persisted here — asynchronously, because onStop blocks the transition.
        viewModel.persistDraftOrder()
    }

    override fun onDestroy() {
        super.onDestroy()
        // ❌ Wrong: `if (isFinishing) clearCart()` alone — a low-memory kill
        //    never reaches this line at all, so it is not a correctness hook.
        // ✅ Right: it is only an optimisation signal.
        if (isFinishing && !isChangingConfigurations) {
            analytics.log(CheckoutAbandoned(viewModel.stage))
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- `onPause()` runs **before** the incoming activity's `onResume()` and delays it. Disk or network work there is a measurable navigation stutter.
- Since `targetSdk` 36, orientation and resize locks are ignored on displays with `smallestWidth ≥ 600dp`, so "we don't handle rotation, we locked portrait" is no longer a strategy on tablets and foldables.
- With `targetSdk` 36, predictive back is mandatory: `onBackPressed()` is no longer called. Migrate to `OnBackPressedDispatcher` / `BackHandler`; `enableOnBackInvokedCallback` was only the temporary manifest bridge.
- `onSaveInstanceState`'s `Bundle` is parcelled through Binder into `system_server`'s memory — it counts against the ~1 MB per-process Binder buffer and against system memory for every app on the device. A few tens of KB is the honest ceiling.
- Config-change recreation is not the same as process death. Testing rotation proves nothing about `adb shell am kill`.

### 7 · 🧠 Misconceptions
- *"`onDestroy` is where I release things."* — It is where you release things *when you get the chance*. The durable version of that logic belongs in `onStop` or a `ViewModel.onCleared`, and the real durable version belongs on disk.
- *"`onPause` means the user left."* — In multi-window and above dialogs the activity is paused but fully visible. `onStop` means invisible.
- *"`onStart`/`onStop` are cheap so I can do work there."* — They are on the navigation critical path; both are inside the frame budget of a screen transition.
- *"`onSaveInstanceState` runs before `onPause`."* — Only on targets below API 28. On modern targets it is after `onStop`.
- *"`onRestoreInstanceState` always runs if `onSaveInstanceState` ran."* — It runs only when the system actually recreates the activity from saved state; a genuine finish discards the bundle.

### 8 · ✅❌ Pros & cons

| Aspect | Callback lifecycle | Cost |
|---|---|---|
| Memory | System can reclaim any backgrounded process immediately | Every screen must be reconstructible from `Bundle` + disk |
| Battery | Explicit invisible signal lets apps stop sensors/animation | Missing the signal costs battery silently, with no crash |
| Latency | Coarse protocol, ~6 callbacks per transition | All main-thread; each one is inside the transition's frame budget |
| Correctness | Deterministic ordering, synthesised by `TransactionExecutor` | Asymmetric guarantees are the #1 source of "works on my device" bugs |
| Testability | `ActivityScenario.moveToState()` drives it exactly | Process death still needs `adb shell am kill` — no unit test covers it |

### 9 · 🎯 When to use / avoid

| Put it here | Not here |
|---|---|
| UI-visibility work → `onStart`/`onStop` | Business logic → `ViewModel`, which survives configuration change |
| Exclusive hardware → `onResume`/`onPause` | Long work in `onPause` → it blocks the next screen |
| Small transient UI state → `rememberSaveable` / `SavedStateHandle` | Large state in `onSaveInstanceState` → `TransactionTooLargeException` |
| Durable user data → `onStop`, written asynchronously | Durable user data in `onDestroy` → may never run |
| Reason-for-destruction analytics → `isFinishing`/`isChangingConfigurations` | Correctness decisions based on those flags → a kill skips them |

### 10 · 🔍 How to observe it
```bash
# Real process death: the only honest test of your restoration path.
adb shell am kill com.example.app      # then re-open from Recents

# Force the config-change path on demand:
adb shell cmd uimode night yes
adb shell settings put system user_rotation 1

# Which activities exist, in which task, in which state:
adb shell dumpsys activity activities | findstr /i "ActivityRecord state="
```
Developer options → **Don't keep activities** simulates the "destroyed but restorable" path continuously. `ActivityScenario.moveToState(Lifecycle.State.CREATED)` covers it in instrumentation tests.

### 11 · 📚 References
- <https://developer.android.com/guide/components/activities/activity-lifecycle>
- <https://developer.android.com/reference/android/app/Activity>
- <https://developer.android.com/guide/topics/resources/runtime-changes>

---

## Launch modes & tasks

🟠 **Depends:** `standard` + explicit `Intent` flags at the call site is right for almost every app; manifest launch modes are global and easy to get wrong.

### 1 · In one line
A task is a system-owned stack of activities that Back walks; launch modes and `FLAG_ACTIVITY_*` flags are the two ways to say "reuse an instance instead of pushing a new one", and they are evaluated by `ActivityStarter` in `system_server`, not by your code.

### 2 · The problem it solves
Without task rules, every notification tap, every deep link and every "share to" would push another copy of your home screen, and Back would walk a nonsense history. Worse, cross-app flows would interleave: picking a contact from your app would leave the contacts screen in *your* Back stack forever.

Tasks give the user a mental model — "one job, one Back sequence, one Recents card" — that survives crossing app boundaries mid-flow.

### 3 · Why it was designed this way
The user's notion of "the thing I'm doing" does not align with process or package boundaries, so the grouping had to live above both — hence a `system_server`-owned stack keyed by `taskAffinity` (defaulting to the package name) rather than by process.

The cost of that choice is that reuse policy is expressed in two places with overlapping semantics: a static manifest attribute (`launchMode`) that applies to *every* start of that activity, and dynamic intent flags that apply to *one* start. Where they disagree, flags win. Most launch-mode bugs are a manifest attribute silently applying to a code path nobody considered.

### 4 · 🏗️ How it works internally
`ActivityStarter` computes, in order: which task the activity belongs in (affinity + `NEW_TASK`), whether an existing record can be reused (launch mode + `SINGLE_TOP`), and what to remove (`CLEAR_TOP` / `CLEAR_TASK`). Reuse means an existing `ActivityRecord` receives a `NewIntentItem` → `onNewIntent()`; no reuse means a new `ActivityRecord` and a fresh `onCreate`.

| `launchMode` | Instances | Behaviour (per the tasks guide) |
|---|---|---|
| `standard` (default) | Unlimited, any task | New instance every start, in the caller's task |
| `singleTop` | Unlimited, but not stacked on itself | If already **at the top of the target task**, `onNewIntent()`; otherwise new instance |
| `singleTask` | One per affinity | Created at the root of a new task, or located on an existing task with the same affinity. If an instance exists, the intent is routed to it via `onNewIntent()` and **all activities above it are destroyed** |
| `singleInstancePerTask` (API 31+) | One per task, always root | Like `singleTask` but multiple task instances are allowed (multi-window / multi-display) |
| `singleInstance` | One, alone | As `singleTask`, plus nothing else is ever launched into that task |

| Flag | Effect |
|---|---|
| `FLAG_ACTIVITY_NEW_TASK` | Start in a task matching the affinity; if that task exists it is brought forward with its state and the activity gets `onNewIntent()` — the same effect as `singleTask`. Required when starting an Activity from a non-Activity `Context`. |
| `FLAG_ACTIVITY_SINGLE_TOP` | Same as `singleTop` for this one start |
| `FLAG_ACTIVITY_CLEAR_TOP` | If an instance exists in the target task, finish everything above it and deliver there |
| `FLAG_ACTIVITY_CLEAR_TASK` | With `NEW_TASK`: empty the target task first, making this activity the new root |
| `FLAG_ACTIVITY_NO_HISTORY` | The activity is finished as soon as the user navigates away; never in the back stack |

**`taskAffinity`** (default: your package name) decides which task `NEW_TASK`/`singleTask` land in. **`documentLaunchMode`** (`none` · `intoExisting` · `always` · `never`) turns activities into separate Recents "documents" — this is the correct mechanism for a multi-window editor, and `always` creates a fresh task per launch, which leaks Recents cards if you never `finishAndRemoveTask()`.

**Up vs Back are different concepts.** Back pops the *chronological* task stack and may leave your app. Up navigates the *hierarchical* parent declared by `android:parentActivityName`, and when the task was entered from a deep link there is no history to pop — you must synthesise it (`TaskStackBuilder`) or the user gets stranded.

> **Worked walkthrough — `singleTask` + `FLAG_ACTIVITY_CLEAR_TOP`**
>
> Task 42 holds `Home → Category → Product → Reviews`. `Home` is declared `android:launchMode="singleTask"`. A push notification fires a `PendingIntent` for `Home` carrying `FLAG_ACTIVITY_CLEAR_TOP` and an order-id extra.
>
> 1. `ActivityStarter` reads `Home`'s `taskAffinity` — unset, so it is `com.example.shop` — and finds task 42 already matches.
> 2. `launchMode="singleTask"` means "at most one `Home` here". An instance exists, so **no new `ActivityRecord` is created**.
> 3. `FLAG_ACTIVITY_CLEAR_TOP` finishes every record above the target. `Reviews`, `Product`, `Category` each get `onPause → onStop → onDestroy` via `DestroyActivityItem`. (`singleTask` would have destroyed them anyway; the flag makes the intent explicit and is what you would need for a `standard` activity.)
> 4. The surviving `Home` instance receives `NewIntentItem` → **`onNewIntent(intent)`**. Its `onCreate` does **not** run again, so any routing logic that lives only in `onCreate` is skipped — this is the bug.
> 5. `Home` then gets `onRestart → onStart → onResume`.
> 6. Final stack: `[Home]`, with the order id delivered to `onNewIntent`.
>
> **The fix that this walkthrough implies:** factor routing into a single `handleIntent(intent)` called from *both* `onCreate` and `onNewIntent`, and call `setIntent(intent)` in `onNewIntent` so later `getIntent()` reads are not stale.

> 🌍 **Real-world analogy:** Think of a Task back stack as a **tray of cafeteria plates** managed by `system_server`. `standard` always drops a brand-new plate on top, even if an identical plate is already right there. `singleTop` checks the *very top plate only*: if it's already `Details`, it wipes and reuses that top plate (`onNewIntent`); if `Details` is buried two plates down, it still stacks a new one on top. `singleTask` (or `CLEAR_TOP + SINGLE_TOP`) searches the whole stack for `Home`, **throws every plate sitting above `Home` into the dishwasher (`onDestroy`)**, and hands the new food ticket to that existing `Home` plate via `onNewIntent()`.

#### Step-by-Step Task Back-Stack State Trace Across Launch Modes & Flags

Starting from initial Task 42 stack **`[Home, Category, Product]`** (where `Product` is currently on top and visible):

| Incoming `startActivity` Request | Target's Policy (`launchMode` / Flags) | Stack Before | Records Destroyed (`onDestroy`) | Lifecycle Callbacks Fired on Target | Stack After |
|---|---|---|---|---|---|
| `startActivity(Product)` | `standard` (default) | `[Home, Category, Product#1]` | None | `Product#2`: `onCreate → onStart → onResume` (`Product#1` stops) | `[Home, Category, Product#1, Product#2]` |
| `startActivity(Product)` | `singleTop` (or `FLAG_ACTIVITY_SINGLE_TOP`) | `[Home, Category, Product#1]` | None (`Product#1` is at top!) | `Product#1`: `onPause` → **`onNewIntent(intent)`** → `onResume` | `[Home, Category, Product#1]` |
| `startActivity(Category)` | `singleTop` (target is *not* at top!) | `[Home, Category#1, Product]` | None (`Category#1` is buried) | `Category#2`: `onCreate → onStart → onResume` | `[Home, Category#1, Product, Category#2]` |
| `startActivity(Category)` | `standard` + `FLAG_ACTIVITY_CLEAR_TOP` (**without** `SINGLE_TOP`) | `[Home, Category#1, Product]` | `Product` **and** `Category#1`! | `Category#1` destroyed; fresh `Category#2` runs **`onCreate()`** | `[Home, Category#2]` |
| `startActivity(Category)` | `standard` + `CLEAR_TOP \| SINGLE_TOP` (or `singleTask`) | `[Home, Category#1, Product]` | `Product` only | `Category#1` survives: **`onNewIntent(intent)`** `→ onRestart → onStart → onResume` | `[Home, Category#1]` |

### 5 · Example
```kotlin
class HomeActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { HomeScreen(navController) }
        handleIntent(intent)                 // cold path
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)                    // ❗ without this, getIntent() stays stale forever
        handleIntent(intent)                 // warm path — onCreate did NOT run
    }

    private fun handleIntent(intent: Intent) {
        intent.getStringExtra(EXTRA_ORDER_ID)?.let { navController.navigate(OrderRoute(it)) }
    }
}

// Building the notification. Prefer flags at the call site over a manifest launchMode:
// with `standard` + these flags the behaviour is identical but scoped to this one start.
val pendingIntent = PendingIntent.getActivity(
    context,
    orderId.hashCode(),                      // distinct request code per order, see §PendingIntent
    Intent(context, HomeActivity::class.java)
        .putExtra(EXTRA_ORDER_ID, orderId)
        .addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP),
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
)
```

### 6 · ⚠️ Caveats & gotchas
- A manifest `launchMode` applies to **every** start, including ones written years later by someone else. Intent flags are local and reviewable.
- `singleTask`/`singleInstance` on anything other than a launcher root activity produces surprising cross-app behaviour: a chooser or a third-party app starting you can pull your whole task to the foreground.
- Starting an Activity from a `Service`, `BroadcastReceiver` or `Application` context without `FLAG_ACTIVITY_NEW_TASK` throws `AndroidRuntimeException: Calling startActivity() from outside of an Activity context…`.
- Background activity launch is heavily restricted from API 29 and tightened since; a `PendingIntent` fired from the background may be silently dropped rather than throwing.
- `documentLaunchMode="always"` with no `finishAndRemoveTask()` fills Recents with stale cards that outlive the process.
- Up navigation from a deep link has no history to pop; without a synthesised stack the user is dropped on the launcher.

### 7 · 🧠 Misconceptions
- *"`singleTask` means one instance in the app."* — It means one instance per task with that affinity. Two tasks with different affinities can each hold one.
- *"`singleTask` leaves the activities above it in place."* — The tasks guide is explicit: they are destroyed.
- *"`FLAG_ACTIVITY_NEW_TASK` always creates a new task."* — If a task with the matching affinity exists, it is brought forward and `onNewIntent()` is delivered instead.
- *"Back and Up are the same when the app is the only one in the task."* — Only if your hierarchy matches the history exactly, which deep links break by construction.
- *"Launch modes matter in single-Activity apps."* — Task/back-stack behaviour still matters for notifications, deep links and share targets; it just moves into `onNewIntent` + Navigation.

### 8 · ✅❌ Pros & cons

| Aspect | Manifest `launchMode` | Intent flags |
|---|---|---|
| Scope | Every start, forever, including third-party ones | Exactly this call site |
| Reviewability | Invisible at the call site | Visible in the diff that introduces it |
| Cross-app safety | Other apps' starts inherit your policy | Only your code is affected |
| Testability | Requires launching from every entry point | Assertable per call site |
| Legitimate use | Launcher root, single-window editors, `singleInstance` for a lock screen surface | Everything else |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `standard` + `CLEAR_TOP or SINGLE_TOP` from notifications | `singleTask` in the manifest, unless the activity really is the app's only root |
| `singleInstancePerTask` for a genuinely multi-window document editor | `singleInstance`, which also blocks your own child activities |
| `documentLaunchMode="intoExisting"` for one card per document | `documentLaunchMode="always"` without `finishAndRemoveTask()` |
| `TaskStackBuilder` to synthesise Up history for deep links | Assuming `onSupportNavigateUp()` has something to pop |
| Navigation (in-app back stack) for screens inside one Activity | Multiple activities and launch-mode gymnastics |

### 10 · 🔍 How to observe it
```bash
# Task and record layout — the ground truth for "why is Back doing that":
adb shell dumpsys activity activities | findstr /i "Task{ ActivityRecord{"

# Reproduce a notification tap without the server:
adb shell am start -n com.example.shop/.HomeActivity --es order_id A-1729 \
    -f 0x04000000     # FLAG_ACTIVITY_CLEAR_TOP
```
Developer options → **Show taps** plus the Recents screen shows the task/document split directly. `am start -W` reports `LaunchState: WARM` when an existing instance was reused.

### 11 · 📚 References
- <https://developer.android.com/guide/components/activities/tasks-and-back-stack>
- <https://developer.android.com/guide/topics/manifest/activity-element>
- <https://developer.android.com/guide/components/activities/activity-lifecycle>

---

## Intent & intent resolution

🟢 **Do this:** explicit intents inside your app, narrow implicit intents outward, and always handle "nothing matched".

### 1 · In one line
An `Intent` is a `Parcelable` request; an explicit one names a `ComponentName` directly, an implicit one is matched by `PackageManagerService` against every installed filter using a three-stage action/category/data test.

### 2 · The problem it solves
Late binding between apps that were never compiled together. Before intents, sharing a photo meant one app knowing another app's class names — impossible to evolve and impossible to secure. The intent model makes "I need something that can view a PDF" a runtime query against a system index, so a PDF viewer installed tomorrow serves an app shipped years ago.

The same mechanism doubles as the *only* way the OS can address your components at all, which is why lifecycle, notifications, alarms and deep links are all expressed as intents.

### 3 · Why it was designed this way
The matching had to be evaluable by `system_server` without running any app code (security) and without loading any app (latency). That forces a declarative, index-friendly predicate language — hence action strings, category sets and URI/MIME patterns rather than arbitrary code.

The awkward part, `CATEGORY_DEFAULT`, exists because activities need a way to say "I am startable by an anonymous implicit request" separately from "I appear in the launcher" (`CATEGORY_LAUNCHER`) or "a browser may hand me a URL" (`CATEGORY_BROWSABLE`). Without an explicit opt-in, every `MAIN` activity in the system would be an implicit target.

### 4 · 🏗️ How it works internally
`PackageManagerService.queryIntentActivities()` walks `ComponentResolver`'s inverted index and applies `IntentFilter.match()`:

**1 · Action test.** If the intent names an action, the filter must list it. A filter with no action matches nothing. An intent with *no* action passes any filter that has at least one.

**2 · Category test.** **Every** category in the intent must appear in the filter; the filter may list more. `Context.startActivity()` implicitly adds `CATEGORY_DEFAULT` to any intent without a component — which is why *an implicit activity filter without `<category android:name="android.intent.category.DEFAULT" />` can never be started implicitly*, no matter how well the action and data match. (Launcher and browser entries work because `LAUNCHER` filters are started explicitly by the launcher and `BROWSABLE` filters also declare `DEFAULT`.)

**3 · Data test.** Scheme → authority (host, port) → path → MIME type, in that order:

| Intent has | Filter must have |
|---|---|
| Neither URI nor type | No `<data>` elements at all |
| URI, no type | A matching scheme/authority/path and **no** `android:mimeType` |
| Type, no URI | A matching `android:mimeType` and no scheme (or `content:`/`file:`, which are assumed) |
| Both | Both, with `content:`/`file:` assumed when the filter declares only a MIME type |

**4 · Post-filters.** Package visibility (API 30+), component `enabled` state, user/work-profile availability, domain verification state, and the user's preferred-activity settings. Only survivors are returned.

Then the modern hardening layer: since Android 16 (API 36) an app can opt into stricter matching with `android:intentMatchingFlags="enforceIntentFilter"` on `<activity>` or `<application>`, which requires even **explicit** intents to match the target's filter and rejects action-less intents (`allowNullAction` relaxes the latter). This is the "Safer Intents" initiative — Android 15 hardened the sender, Android 16 lets the receiver opt in.

**Payload limits.** Extras are parcelled through Binder. A process shares roughly a **1 MB** Binder transaction buffer across all in-flight transactions, and `onSaveInstanceState` bundles, fragment arguments and activity results all compete for it. The crash — `TransactionTooLargeException` — surfaces at whichever transaction happens to overflow, usually `onStop`, not at the line that added the big extra. Treat tens of KB as the working ceiling and pass IDs or `content://` URIs instead.

**`Parcelable` vs `Serializable`.** `Serializable` derives a marshalling plan by reflecting over fields at runtime and writes type metadata into the stream. `Parcelable` writes fields explicitly into a `Parcel` with no metadata and no reflection — less garbage, no field-name strings, and a `CREATOR` that reads them back positionally. The cost was boilerplate, which `kotlin-parcelize` removes:

```kotlin
@Parcelize
data class OrderRef(val id: String, val lineCount: Int) : Parcelable
```
The plugin generates `writeToParcel`/`describeContents`/`CREATOR` at compile time. Note the flip side of positional marshalling: a `Parcel` is **not** a persistence format — field order is part of the wire format and changes between builds, so never write one to disk or a database.

> 🌍 **Real-world analogy:** `IntentFilter.match()` is a **four-gate customs checkpoint** inside `system_server`. Every implicit `Intent` must show its passport at Gate 1 (**Action**), Gate 2 (**Category**—where `startActivity()` secretly stamps `CATEGORY_DEFAULT` onto your passport before you arrive!), Gate 3 (**Data URI & MIME Type**), and Gate 4 (**Package Visibility & Exported status**). If a filter in your `AndroidManifest.xml` forgot to list `CATEGORY_DEFAULT`, Gate 2 rejects the passport immediately—even if the Action and URL match 100%.

#### Step-by-Step Dry Run: `IntentFilter.match()` & `PackageManagerService` Resolution

Suppose `ShareActivity` declares `<action android:name="android.intent.action.SEND"/>`, `<category android:name="android.intent.category.DEFAULT"/>`, and `<data android:mimeType="application/pdf"/>`:

| Caller's `Intent` Code | Gate 1: Action Test | Gate 2: Category Test (`DEFAULT` added by `startActivity`) | Gate 3: Data (URI + MIME) Test | Gate 4: Visibility (`<queries>`) & `exported` | Final Resolution Verdict |
|---|---|---|---|---|---|
| `Intent(ACTION_SEND).setType("application/pdf")` | ✅ Matches `ACTION_SEND` | ✅ Filter lists `CATEGORY_DEFAULT` | ✅ No URI, MIME matches `application/pdf` | ✅ Visible & `exported="true"` | **Matches `ShareActivity`** |
| `Intent(ACTION_SEND).setData(contentUri).setType("application/pdf")` | ✅ Matches `ACTION_SEND` | ✅ Matches `DEFAULT` | ✅ Matches MIME `application/pdf`, **but `setType()` wiped `contentUri`!** (If called in reverse order, `setData()` wipes MIME → ❌ fails Gate 3) | ✅ Visible & `exported="true"` | **Resolves, but `contentUri` is silently lost (`intent.data == null`)** — always use `setDataAndType()` |
| Same intent, but `ShareActivity` manifest omitted `<category DEFAULT/>` | ✅ Matches `ACTION_SEND` | ❌ **Fails Gate 2:** Intent has `DEFAULT`, filter does not | — | — | **`ActivityNotFoundException`** |
| Same valid intent, but caller targets API 30+ with no `<queries>` and doesn't use `createChooser` | ✅ Matches `ACTION_SEND` | ✅ Matches `DEFAULT` | ✅ Matches `application/pdf` | ❌ Filtered out for `resolveActivity()` unless visible or launched via system chooser | `resolveActivity()` returns `null` |

### 5 · Example
```kotlin
// ❌ Broken three ways: no visibility declaration, no null handling,
//    and setType() has silently erased the data URI set by setData().
fun shareBroken(context: Context, receipt: Uri) {
    val intent = Intent(Intent.ACTION_SEND)
        .setData(receipt)
        .setType("application/pdf")          // clears the URI set above
    context.startActivity(intent)            // ActivityNotFoundException on API 30+
}

// ✅ Correct: single call that sets both, explicit grant, chooser, and a fallback.
fun shareReceipt(context: Context, receipt: Uri) {
    val send = Intent(Intent.ACTION_SEND).apply {
        setDataAndType(receipt, "application/pdf")
        putExtra(Intent.EXTRA_STREAM, receipt)
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }
    // createChooser always resolves (the system chooser is the target), so it is
    // both better UX and immune to "no app installed" crashes.
    val chooser = Intent.createChooser(send, context.getString(R.string.share_receipt))
    try {
        context.startActivity(chooser)
    } catch (e: ActivityNotFoundException) {
        // Reachable on stripped/enterprise images with no chooser at all.
        Snackbar.make(rootView, R.string.no_share_target, Snackbar.LENGTH_LONG).show()
    }
}

// Reading extras on API 33+ without the deprecated untyped overload:
val ref = IntentCompat.getParcelableExtra(intent, EXTRA_ORDER, OrderRef::class.java)
```

### 6 · ⚠️ Caveats & gotchas
- `setData()` clears the type and `setType()` clears the data. Only `setDataAndType()` sets both — a silent, filter-level failure with no exception at the call site.
- `resolveActivity()` is subject to package visibility, so a null return means "not visible to you", not "not installed". Prefer `try { startActivity() } catch (ActivityNotFoundException)` over pre-checking.
- Extras from an exported component are attacker-controlled. Validate URIs (`scheme == content`), never dereference a caller-supplied file path, and never trust a caller-supplied package name.
- An intent carrying another intent (`putExtra(EXTRA_INTENT, inner)`) that your app then starts is **intent redirection** — the classic Android privilege-escalation bug. Never start an intent you received from outside without checking its component.
- `Intent` extras are lazily unparcelled: a `BadParcelableException` for a class the receiving process cannot load surfaces at the first `getExtra` call, not at delivery.

### 7 · 🧠 Misconceptions
- *"An intent filter makes my activity secure."* — Filters are matching rules. An exported component can always be reached by an explicit intent that matches no filter at all (unless you opt into `enforceIntentFilter` on API 36+).
- *"`CATEGORY_DEFAULT` is added automatically to my filter."* — It is added to the *intent*, not to your filter. You must declare it.
- *"`Serializable` is thousands of times slower than `Parcelable`."* — Modern ART narrowed the gap considerably; the durable arguments are allocation count, stream size, and the absence of reflection — not a folkloric multiplier.
- *"`TransactionTooLargeException` points at the offending code."* — It points at whichever transaction overflowed the shared buffer. The cause is usually elsewhere and earlier.
- *"Implicit intents are a nice default."* — They are a public contract with unknown apps. Inside your own app, explicit intents are faster (no resolver walk) and cannot be hijacked.

### 8 · ✅❌ Pros & cons

| Aspect | Explicit intent | Implicit intent |
|---|---|---|
| Resolution cost | Direct `ComponentName` lookup | Resolver walk over the filter index + visibility filtering |
| Failure mode | `ClassNotFoundException` / `ActivityNotFoundException`, deterministic | Silent zero matches, device-dependent |
| Security | Target is fixed at the call site | Any app can register a matching filter |
| Interop | None — same app (or a known package) only | The entire installed app ecosystem |
| Testability | Assert `ComponentName` in a unit test | Requires the resolver; `Intents.intended()` in Espresso |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| Explicit intent for anything inside your app or a known package | Implicit intent, which another app can claim |
| `Intent.createChooser` for user-facing share/send | Bare implicit `startActivity`, which can crash or silently pick a default |
| `content://` URI + `FLAG_GRANT_READ_URI_PERMISSION` | Passing bytes or file paths in extras |
| An ID + a repository read on the other side | A `Parcelable` object graph in extras |
| `ActivityResultContracts` (`PickVisualMedia`, `OpenDocument`, `GetContent`) | Hand-rolled implicit intents for standard pickers |

### 10 · 🔍 How to observe it
```bash
# Ask the resolver directly — bypasses YOUR app's package visibility, so a result
# here plus a null resolveActivity() in-app proves it is a <queries> problem.
adb shell cmd package query-intent-activities -a android.intent.action.SEND -t application/pdf

# Fire an implicit intent by hand:
adb shell am start -a android.intent.action.VIEW -d "https://shop.example.com/orders/42"

# Catch oversized parcels in debug builds before users do:
adb logcat | findstr /i TransactionTooLargeException
```
`StrictMode.VmPolicy.Builder().detectAll()` in debug builds surfaces file-URI exposure and unclosed resources at the moment of the offending call.

### 11 · 📚 References
- <https://developer.android.com/guide/components/intents-filters>
- <https://developer.android.com/kotlin/parcelize>
- <https://developer.android.com/reference/android/os/TransactionTooLargeException>
- <https://developer.android.com/about/versions/16/behavior-changes-16#safer-intents>

---

## `PendingIntent`

🔴 **Hard rule:** `FLAG_IMMUTABLE` unless a platform feature (inline reply, bubbles) genuinely requires fill-in.

### 1 · In one line
A `PendingIntent` is a token that lets another process perform an operation **as your app, with your UID and your permissions**, at a time when your process may not even be running.

### 2 · The problem it solves
A notification is drawn by SystemUI, an alarm is fired by `AlarmManagerService`, a widget is hosted by the launcher — all in *other* processes, often while your process is dead. Each needs to start something in your app. Handing them a raw `Intent` would be useless: they cannot start your non-exported components, and exporting them to make it work would open those components to every app on the device.

`PendingIntent` inverts it: your app creates the token while it *does* have the permission, and the token carries that authority forward.

### 3 · Why it was designed this way
The token is deliberately opaque and lives in `system_server`, not in the holder's memory, so the holder cannot inspect or forge it — it can only trigger it. That is a capability, and it makes the security model simple: *possession is permission.*

Which immediately creates the classic capability hazard. If the wrapped `Intent` has unset fields, `Intent.fillIn()` lets the holder supply them at send time — and now an untrusted process is partially authoring an operation that runs with your identity. That is a **confused deputy**. API 31 forced everyone to state their intent by making one of `FLAG_IMMUTABLE` / `FLAG_MUTABLE` mandatory: the default was too dangerous to leave implicit.

### 4 · 🏗️ How it works internally
`PendingIntent.getActivity/getBroadcast/getService(context, requestCode, intent, flags)` performs a Binder call into `ActivityManagerService`, which creates or looks up a `PendingIntentRecord` keyed by a tuple of **creator package + type + request code + the intent's action, data, type, class, categories and (for some types) the target component** — but **not** the extras. It returns a token wrapping an `IIntentSender` Binder proxy.

Two consequences that cause real bugs:

- **Two `PendingIntent`s with different extras but the same key are the *same* record.** Ten notifications built with `requestCode = 0` share one record; whichever extras were written last win for all ten. The fix is a distinct `requestCode` per logical target, plus `FLAG_UPDATE_CURRENT` to refresh the extras of an existing record.
- **The record outlives your process.** `FLAG_ONE_SHOT` self-cancels after one send; `FLAG_CANCEL_CURRENT` invalidates any existing token first; `FLAG_NO_CREATE` returns null instead of creating, which is the correct way to *test* whether an alarm is already scheduled.

| Flag | Meaning | When |
|---|---|---|
| `FLAG_IMMUTABLE` (API 23) | `fillIn()` cannot change anything | 🟢 default for everything |
| `FLAG_MUTABLE` (API 31) | Holder may fill unset fields | Only `RemoteInput` inline reply, bubbles, `CarAppExtender` |
| `FLAG_UPDATE_CURRENT` | Replace extras on the existing record | Notifications with changing payloads |
| `FLAG_CANCEL_CURRENT` | Cancel the old record, create a new one | Rotating a security-sensitive payload |
| `FLAG_ONE_SHOT` | Auto-cancel after one use | Single-use confirmation links |
| `FLAG_NO_CREATE` | Return null if none exists | Checking / cancelling a scheduled alarm |

Since `targetSdk` 31, omitting both mutability flags throws `IllegalArgumentException` at creation time.

**The attack, concretely.** Your app creates a mutable `PendingIntent` wrapping `Intent()` with no component, and hands it to a partner SDK for callbacks. The SDK (or anything that obtains the token) calls `send()` with a fill-in intent naming `com.yourapp/.internal.DebugExportActivity` and a `content://` URI for your private provider. `AMS` executes it **with your UID**, so the non-exported activity starts and the URI grant is honoured. Nothing in your code ran; nothing in your logs shows an external caller.

### 5 · Example
```kotlin
// ❌ Vulnerable: mutable, no component, no request code discipline.
val bad = PendingIntent.getActivity(
    context, 0, Intent(),                                  // completely fillable
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE,
)

// ✅ Safe: explicit component, immutable, distinct request code per order.
fun orderPendingIntent(context: Context, orderId: String): PendingIntent =
    PendingIntent.getActivity(
        context,
        orderId.hashCode(),                                // distinct record per order
        Intent(context, HomeActivity::class.java)
            .putExtra(EXTRA_ORDER_ID, orderId)
            .addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP),
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
    )

// 🟠 The one common legitimate mutable case: inline reply, where the system
//    must attach the user's typed text. Keep the component explicit so fill-in
//    can only add extras, never redirect the target.
fun replyPendingIntent(context: Context, threadId: Long): PendingIntent =
    PendingIntent.getBroadcast(
        context,
        threadId.toInt(),
        Intent(context, ReplyReceiver::class.java).putExtra(EXTRA_THREAD, threadId),
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE,
    )

// Checking whether an alarm is already scheduled — without creating one.
val alreadyScheduled = PendingIntent.getBroadcast(
    context, REQ_SYNC, Intent(context, SyncReceiver::class.java),
    PendingIntent.FLAG_NO_CREATE or PendingIntent.FLAG_IMMUTABLE,
) != null
```

### 6 · ⚠️ Caveats & gotchas
- Extras are **not** part of the record key. Reusing `requestCode = 0` across notifications makes them all open the last one added.
- Cancelling requires reconstructing an equal `PendingIntent` (same request code and same base intent fields) — if you cannot reproduce it, you cannot cancel the alarm.
- Since API 31 a notification may not use a "trampoline": tapping cannot go through your `BroadcastReceiver`/`Service` to then call `startActivity()`. Point the `PendingIntent` at the Activity directly.
- A `PendingIntent` fired while your app is in the background is subject to background-activity-launch restrictions and may be dropped without an exception.
- `PendingIntent`s survive app upgrade but are cancelled on uninstall and on `clear data`; widgets and alarms must be re-registered after `MY_PACKAGE_REPLACED` in some flows.

### 7 · 🧠 Misconceptions
- *"It is just a wrapped `Intent`."* — It is a reference to a record in `system_server` that carries your identity. Holding it is holding a slice of your app's authority.
- *"`FLAG_IMMUTABLE` means the extras cannot change."* — You can still update them with `FLAG_UPDATE_CURRENT`. Immutable means the *holder* cannot change anything via `fillIn()`.
- *"Two `PendingIntent`s with different extras are different."* — They are not. Extras are excluded from equality by design.
- *"Only exported components are at risk."* — The opposite: the value of the attack is reaching your **non-exported** components with your own UID.
- *"`FLAG_MUTABLE` is needed for `FLAG_UPDATE_CURRENT`."* — Unrelated flags. `UPDATE_CURRENT` is the creator updating; `MUTABLE` is the holder filling in.

### 8 · ✅❌ Pros & cons

| Aspect | Immutable | Mutable |
|---|---|---|
| Security | Holder can only trigger | Holder co-authors the intent — confused-deputy surface |
| Compatibility | API 23+ | API 31+ constant (use `PendingIntentCompat` below that) |
| Notification actions | Works for every ordinary action | Required for `RemoteInput` inline reply and bubbles |
| Debuggability | Payload is exactly what you wrote | Effective payload only exists at send time, in another process |
| Cost | Identical — one `PendingIntentRecord` in `system_server` either way | Identical |

### 9 · 🎯 When to use / avoid

| Use `PendingIntent` when… | Use instead… |
|---|---|
| A notification, alarm, widget, or `Slice` must start something in your app | A direct call — inside your process a `PendingIntent` is pure overhead |
| A trusted system API demands one (`AlarmManager`, `AppWidgetManager`, `MediaSession`) | `WorkManager`, which owns its own scheduling and survives reboot |
| You need a capability that outlives your process | A `Binder` you hand out, if both processes are alive and yours |
| `FLAG_MUTABLE` for `RemoteInput` inline reply | `FLAG_MUTABLE` "because the SDK docs said so" — ask what it fills in |

### 10 · 🔍 How to observe it
```bash
# Every PendingIntentRecord your app owns, with its key and flags:
adb shell dumpsys activity intents | findstr /i com.example.app

# Scheduled alarms and the PendingIntent behind each:
adb shell dumpsys alarm | findstr /i com.example.app
```
Android Lint flags missing mutability flags. For third-party code, `Build → Analyze APK → dex` and search for `PendingIntent.getActivity` call sites to audit the flags argument; Play Console's pre-launch security report also reports mutable-`PendingIntent` findings.

### 11 · 📚 References
- <https://developer.android.com/reference/android/app/PendingIntent>
- <https://developer.android.com/about/versions/12/behavior-changes-12#pending-intent-mutability>
- <https://developer.android.com/privacy-and-security/risks/pending-intent>

---

## Package visibility

🔴 **Hard rule:** declare a narrow `<queries>`; `QUERY_ALL_PACKAGES` is a Play policy-restricted permission, not a shortcut.

### 1 · In one line
Since API 30 an app sees a **filtered** view of installed packages: anything not in your `<queries>`, not automatically visible, and not covered by a granted permission simply does not exist to `PackageManager`.

### 2 · The problem it solves
`getInstalledPackages()` was an unrestricted, permissionless fingerprint of the user. The installed-app list is remarkably identifying — it reveals religion, health conditions, finance, employer, sexuality and political affiliation — and it was routinely harvested by ad SDKs for cross-app tracking and device fingerprinting.

The platform could not simply remove the API (thousands of apps have legitimate uses: file managers opening documents, launchers, browsers, anti-malware) so it moved from "read everything" to "declare what you interoperate with".

### 3 · Why it was designed this way
The declaration lives in the manifest rather than in a runtime permission prompt because the answer must be computable by `PackageManagerService` at install time with no UI and no per-call cost. It is a *filter*, not a *permission check*: invisible packages produce empty results and nulls, never `SecurityException`.

That is a deliberate trade — it keeps old code from crashing, at the cost of turning a security boundary into a class of **silent** bugs. The debugging tax is real and was the loudest complaint about Android 11.

### 4 · 🏗️ How it works internally
`PackageManagerService` maintains a per-app visibility set. A package is visible to you if **any** of these hold:

- It is your own package, or shares your UID.
- It is your installer, or you installed it (via the Session API).
- It matches an `<intent>`, `<package>` or `<provider>` element in your `<queries>`.
- It declares `android:forceQueryable="true"` (pre-installed apps only, in practice).
- It has interacted with you: started an activity for result, bound to your service, accessed your provider, or you hold a URI grant from it.
- You hold `QUERY_ALL_PACKAGES`.

```xml
<queries>
    <!-- 1. A named package we integrate with directly. -->
    <package android:name="com.example.partnerapp" />

    <!-- 2. Any app that can handle this kind of request. -->
    <intent>
        <action android:name="android.intent.action.SEND" />
        <data android:mimeType="application/pdf" />
    </intent>

    <!-- 3. A provider authority we read from. -->
    <provider android:authorities="com.example.partnerapp.documents" />
</queries>
```

**The silent failures this caused**, all of which return "nothing found" rather than an error:

| Call | Symptom without `<queries>` |
|---|---|
| `intent.resolveActivity(pm)` | `null` even though the handler is installed |
| `startActivity(implicitIntent)` | `ActivityNotFoundException` |
| `pm.getPackageInfo("com.other", 0)` | `NameNotFoundException` |
| `pm.getInstalledPackages(0)` | A short list of your own + system packages |
| `pm.getLaunchIntentForPackage("com.other")` | `null` |
| `bindService(explicitIntent, …)` | Returns `false`, `onServiceConnected` never fires |
| Custom Tabs provider discovery | No provider found → falls back to a plain browser intent |

`QUERY_ALL_PACKAGES` exists but Play restricts it to a narrow set of use cases where broad awareness is *core* functionality (device management, anti-malware, accessibility, file managers, some financial anti-fraud). Declaring it without an approved declaration blocks the release.

### 5 · Example
```kotlin
// ❌ Pre-API-30 idiom that silently degrades: null means "not visible", not
//    "not installed", so this reports "no PDF viewer" on a device that has three.
fun canOpenPdfBroken(context: Context, pdf: Uri): Boolean =
    Intent(Intent.ACTION_VIEW).setDataAndType(pdf, "application/pdf")
        .resolveActivity(context.packageManager) != null

// ✅ Declare the query in the manifest (see <queries> above), then use the
//    modern flags overload and still handle the empty case as a real outcome.
fun pdfViewers(context: Context, pdf: Uri): List<ResolveInfo> {
    val intent = Intent(Intent.ACTION_VIEW).setDataAndType(pdf, "application/pdf")
    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        context.packageManager.queryIntentActivities(
            intent,
            PackageManager.ResolveInfoFlags.of(0L),
        )
    } else {
        @Suppress("DEPRECATION")
        context.packageManager.queryIntentActivities(intent, 0)
    }
}

// ✅ For "open this thing" the robust pattern skips resolution entirely:
//    the chooser always resolves, and catch covers stripped device images.
fun openPdf(context: Context, pdf: Uri) {
    val view = Intent(Intent.ACTION_VIEW)
        .setDataAndType(pdf, "application/pdf")
        .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    runCatching { context.startActivity(Intent.createChooser(view, null)) }
        .onFailure { Log.w(TAG, "No PDF handler visible or installed", it) }
}
```

### 6 · ⚠️ Caveats & gotchas
- Filtering applies when **your** `targetSdk` is 30+, regardless of the device's API level for behaviour gating — test on an API 30+ device with a 30+ target, not just on old emulators.
- `<queries>` is additive across the manifest merger: a library can widen your visibility set without you noticing. Audit the merged manifest.
- Visibility is per-package, not per-component: seeing a package means seeing its exported components, nothing more.
- `forceQueryable` is effectively unavailable to Play-distributed apps; it is honoured for pre-installed/sideloaded packages.
- Instant apps, work profiles and multi-user add further filtering that `<queries>` does not lift.

### 7 · 🧠 Misconceptions
- *"It throws a `SecurityException` so I'll see it in Crashlytics."* — It never throws. It returns nulls and empty lists, which is why these bugs reach production.
- *"`<queries>` grants access."* — It grants *awareness*. Calling an exported component still needs that component to be exported, and reading a provider still needs a permission or a grant.
- *"`QUERY_ALL_PACKAGES` is just a normal permission."* — It is a Play **policy**-restricted permission; using it for convenience gets releases blocked.
- *"I'm safe because I use explicit intents."* — `bindService` to another package's explicit component also fails without visibility.
- *"Only Android 11 devices are affected."* — The filtering follows your `targetSdk`, and Play has required 30+ for years.

### 8 · ✅❌ Pros & cons

| Aspect | With narrow `<queries>` | With `QUERY_ALL_PACKAGES` |
|---|---|---|
| Play review | No declaration needed | Sensitive-permission declaration, review, possible rejection |
| Privacy | Reveals only the interoperations you declared | Full installed-app fingerprint |
| Runtime cost | A pre-computed visibility set; no per-call cost | Same |
| Maintenance | Must be updated when integrations change | Never changes |
| Failure mode | Empty result if a query is missing — debuggable via `<queries>` diff | None, which is exactly why it is restricted |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `<intent>` query for "some app that can do X" | `QUERY_ALL_PACKAGES` |
| `<package>` query for a named partner/companion app | Enumerating packages and string-matching names |
| `<provider>` query when you read a specific authority | Assuming a provider exists because the app is installed |
| `Intent.createChooser` + `try/catch` for user-facing opens | `resolveActivity() != null` as a feature flag |
| `QUERY_ALL_PACKAGES` for a file manager / anti-malware / MDM app | It for analytics, attribution or "which competitor is installed" |

### 10 · 🔍 How to observe it
```bash
# What the resolver knows, independent of your app's visibility set —
# results here + a null in-app is a definitive <queries> diagnosis.
adb shell cmd package query-intent-activities -a android.intent.action.VIEW -t application/pdf

# What your app can see:
adb shell dumpsys package com.example.app | findstr /i "queries"
```
Android Lint's `QueryPermissionsNeeded` check flags `queryIntentActivities`/`getInstalledPackages` calls that have no matching `<queries>`, and is the cheapest way to catch this before release.

### 11 · 📚 References
- <https://developer.android.com/training/package-visibility>
- <https://developer.android.com/guide/topics/manifest/queries-element>
- <https://developer.android.com/training/package-visibility/use-cases>

---

## Deep linking & App Links

🟢 **Do this:** ship verified HTTPS App Links for anything a user or a server can send; keep custom schemes for internal plumbing only.

### 1 · In one line
A deep link is an `<intent-filter>` for `ACTION_VIEW` + `BROWSABLE`; an **Android App Link** is the same filter with `android:autoVerify="true"` plus a Digital Asset Links file on your HTTPS domain, which is what lets the OS open your app with no chooser.

### 2 · The problem it solves
Unverified deep links have no ownership model. `myapp://reset-password?token=…` can be claimed by *any* installed app: the manifest is just a string, and the system has no way to know who really owns `myapp`. That turned custom schemes into a well-documented OAuth/token-theft vector — a malicious app registering the same scheme receives the authorization code, and the user sees only a chooser they will not read.

App Links fix ownership by anchoring it to something already ownership-proven: an HTTPS domain plus your app's signing certificate.

### 3 · Why it was designed this way
The verification had to work with **zero** server-side cooperation from Google and no new PKI, so it reuses TLS: if you can serve a file at `https://yourdomain/.well-known/assetlinks.json`, you control the domain, and if the fingerprint in it matches the installed APK's signing certificate, you control the app. Two facts the platform can already check.

The cost is a deployment coupling that surprises teams every single time: **the app's release signing certificate must be in a file on the web server**. With Play App Signing the signing key is Google's, not your keystore's, so the fingerprint you test with locally is not the one that ships.

### 4 · 🏗️ How it works internally
```xml
<activity android:name=".HomeActivity" android:exported="true">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="shop.example.com"
              android:pathPrefix="/orders" />
    </intent-filter>
</activity>
```
`CATEGORY_DEFAULT` makes it implicitly startable at all; `CATEGORY_BROWSABLE` tells the system a browser may hand it a URL. Both are required — omitting `BROWSABLE` produces a filter that works from `adb` and fails from Chrome.

At install (and, on **Android 15+**, periodically in the background), the `DomainVerificationService` fetches `https://<host>/.well-known/assetlinks.json` for every `autoVerify` host and looks for a statement:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": { "namespace": "android_app",
              "package_name": "com.example.shop",
              "sha256_cert_fingerprints": ["AA:BB:…:FF"] }
}]
```
If the fingerprint matches the installed APK's signer, the host moves to state **verified** and your app becomes the sole handler with no chooser. Otherwise it stays unverified and the link goes to the browser (the user can still associate it manually in **Settings → Open by default**).

Update latency differs by version: on **Android 15 (API 35) and higher** the system re-verifies periodically, and a changed `assetlinks.json` can take **up to seven days** to propagate. On **Android 14 and lower** there is no periodic re-verification — changes are picked up only at install/update. Neither is instant, which is why "we fixed the file, why is it still broken" is the second most common report.

Your app can query and prompt at runtime with `DomainVerificationManager.getDomainVerificationUserState()` (states `DOMAIN_STATE_VERIFIED`, `DOMAIN_STATE_SELECTED`, `DOMAIN_STATE_NONE`) and send the user to `Settings.ACTION_APP_OPEN_BY_DEFAULT_SETTINGS` with a `package:` URI.

**Deferred deep links** — "install the app, then land on the product page" — are **not** a platform feature. They are implemented with the Play Install Referrer API or an attribution SDK, which carries an opaque token through the Play install and reads it on first launch. Nothing in the framework preserves a URL across an install.

### 5 · Example
```kotlin
// Diagnosing "the chooser appears instead of my app", in order.
//
//   adb shell pm get-app-links --user cur com.example.shop
//
//   com.example.shop:
//     ID: 0d3a…
//     Signatures: [AA:BB:…:FF]
//     Domain verification state:
//       shop.example.com: verified          <- good
//       help.example.com: 1026              <- failed; numeric = not verified
//
// Root causes, in the order they actually occur:
//   1. sha256_cert_fingerprints holds the local/debug keystore, not the Play
//      App Signing certificate (Play Console -> Test and release -> App integrity).
//   2. assetlinks.json is behind a redirect, a 403, or not served as JSON.
//   3. The filter is missing android:autoVerify, CATEGORY_BROWSABLE, or the host
//      differs (www.shop.example.com is NOT shop.example.com).
//   4. The file was fixed recently — Android 15+ takes up to 7 days; Android 14
//      and below only re-check on install/update, so reinstall to retest.

class HomeActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { AppRoot(navController) }
        route(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent); setIntent(intent); route(intent)
    }

    private fun route(intent: Intent) {
        val uri = intent.takeIf { it.action == Intent.ACTION_VIEW }?.data ?: return
        // ❗ A deep link is untrusted input even when verified: verification proves
        //    domain ownership, never that THIS user may see THIS order.
        val orderId = uri.pathSegments.getOrNull(1)?.takeIf(::isWellFormedOrderId) ?: return
        navController.navigate(OrderRoute(orderId))   // server re-checks entitlement
    }
}
```
```bash
# Test the link exactly as a browser would hand it over:
adb shell am start -a android.intent.action.VIEW \
    -c android.intent.category.BROWSABLE \
    -d "https://shop.example.com/orders/A-1729"
```

### 6 · ⚠️ Caveats & gotchas
- The fingerprint must be the **Play App Signing** certificate. Everything works in debug and fails in production otherwise — the single most common App Links failure.
- `assetlinks.json` must be served over HTTPS with a valid certificate, return 200 without redirects, and be reachable without a user agent check or bot filter. CDNs and WAFs break this routinely.
- Every host is verified independently, and subdomains are not covered by the parent. `example.com` and `www.example.com` are two entries.
- `pathPrefix` matching is prefix-only, on the *encoded* path. Query parameters are never matched.
- A verified App Link still needs authorisation on the server. Verification says "this app owns this domain", never "this user may see this record".
- `adb shell am start` bypasses the browser's own link-handling logic, so it can succeed while a real tap in Chrome still shows a chooser. Confirm with `pm get-app-links`, not with `am start`.

### 7 · 🧠 Misconceptions
- *"`autoVerify` makes it verified."* — It only *requests* verification. Success depends entirely on the file and the fingerprint.
- *"Custom schemes are fine if they're unusual."* — Uniqueness is not ownership. Any app can declare the same string, and the platform will not stop it.
- *"Verified links are authenticated."* — They are attributed, not authenticated. Treat every path segment and parameter as hostile input.
- *"Updating `assetlinks.json` fixes it immediately."* — Up to seven days on Android 15+, and only on install/update below that.
- *"App Links and deep links are the same."* — Every App Link is a deep link; a deep link is only an App Link when the domain is verified.

### 8 · ✅❌ Pros & cons

| Aspect | Custom scheme `myapp://` | Verified HTTPS App Link |
|---|---|---|
| Ownership | None — any app may claim it | Proven by TLS + signing certificate |
| Chooser | Shown whenever more than one app claims it | None; opens your app directly |
| Fallback when the app is absent | Nothing happens, or a browser error | The URL loads your website |
| Setup cost | One manifest filter | Manifest filter + a file on the web server + release-signing coordination |
| Failure latency | Immediate | Up to 7 days to propagate a fix (API 35+) |
| Safe for OAuth redirects | ❌ No — token interception is documented | ✅ Yes, and it is the recommendation |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| Verified App Links for marketing, email, notifications, sharing | Custom schemes for anything a third party can trigger |
| Custom schemes for purely internal, non-sensitive plumbing | Custom schemes as OAuth redirect URIs — see [23 · Authentication & identity](23-authentication-and-identity.md) |
| Play Install Referrer for deferred deep links | Expecting the platform to preserve a URL across install |
| `DomainVerificationManager` + `ACTION_APP_OPEN_BY_DEFAULT_SETTINGS` to prompt | Silently accepting the unverified state |
| Navigation deep links for in-app routing | One Activity per link target |

### 10 · 🔍 How to observe it
```bash
# Ground truth for verification state, per host:
adb shell pm get-app-links --user cur com.example.shop

# What the server is actually serving (check redirects and content type):
curl -sSIL https://shop.example.com/.well-known/assetlinks.json

# The fingerprint of the APK on the device, to compare against the JSON:
adb shell dumpsys package com.example.shop | findstr /i "signatures"
```
Android Studio's **App Links Assistant** generates the filter and the JSON and runs the comparison. Google's Digital Asset Links API can validate the statement list from the server side.

### 11 · 📚 References
- <https://developer.android.com/training/app-links>
- <https://developer.android.com/training/app-links/verify-applinks>
- <https://developer.android.com/guide/navigation/design/deep-link>
- <https://developer.android.com/reference/android/content/pm/verify/domain/DomainVerificationManager>

---

## Fragment

🟠 **Depends:** essential in View-based and hybrid apps; for a new Compose app it is usually one `ComponentActivity` and no fragments at all.

### 1 · In one line
A `Fragment` is a reusable, back-stack-aware host for a piece of UI with **two** lifecycles — the fragment instance's and its view's — and almost every fragment bug is a confusion between those two.

### 2 · The problem it solves
Honeycomb (API 11) brought tablets, and the Activity-per-screen model broke: a list and a detail pane are one screen on a tablet and two on a phone, but an Activity cannot be embedded in another Activity. Fragments made a screen chunk composable and independently lifecycle-aware.

The second problem, which outlived tablets, is that Activities are expensive: each one is an `ActivityRecord`, a window, a theme inflation and a task-stack entry, all mediated by `system_server`. Swapping fragments inside one Activity turned screen navigation from an IPC round trip into an in-process transaction — which is why single-Activity architecture became the recommendation.

### 3 · Why it was designed this way
Fragments had to survive configuration change, which meant the `FragmentManager` had to own instantiation (hence the no-arg constructor requirement and `FragmentFactory`) and had to be able to re-create fragments from a saved state without your code.

That in turn forced the two-lifecycle design: on the back stack the fragment **instance** is kept (so its state and `ViewModel` survive) while its **view** is destroyed to free memory. Two lifetimes, one object — a genuinely necessary complexity, and also the source of the single most common Android memory leak.

### 4 · 🏗️ How it works internally
`FragmentManager` holds a `FragmentStore` of active fragments and a list of `BackStackRecord`s. A `FragmentTransaction` is a recorded list of ops (`add`/`replace`/`remove`/`show`/`hide`/`setMaxLifecycle`) that is *not* executed when you build it:

| Call | Execution | Back stack | Throws after state saved? |
|---|---|---|---|
| `commit()` | Posted to the main looper, runs on the next pass | Allowed | ✅ `IllegalStateException` |
| `commitNow()` | Synchronous, immediately | ❌ Not allowed (throws if `addToBackStack` was used) | ✅ `IllegalStateException` |
| `commitAllowingStateLoss()` | Posted | Allowed | ❌ Silently drops the transaction from saved state |
| `executePendingTransactions()` | Forces all pending commits to run now | — | — |

`IllegalStateException: Can not perform this action after onSaveInstanceState` means the `FragmentManager` has already parcelled its state; a transaction after that point cannot be represented in the saved state, so restoring would silently lose it. The exception is the framework refusing to lose user data quietly. `commitAllowingStateLoss()` accepts the loss — legitimate only when the transaction is genuinely disposable (dismissing a transient progress dialog), never for navigation.

**The two lifecycles:**

| | Fragment lifecycle | `viewLifecycleOwner` |
|---|---|---|
| Created at | `onAttach`/`onCreate` | `onCreateView` returning non-null |
| Destroyed at | `onDestroy`/`onDetach` | `onDestroyView` |
| On the back stack | **Stays alive**, state intact | **Destroyed and recreated** on return |
| Instances per fragment | 1 | N (one per view creation) |

Observing with `this` binds the observer to the *fragment* lifetime. Push the fragment onto the back stack and come back: `onCreateView` runs again, a **second** observer is registered against the same still-alive lifecycle, and the first one is still holding the old, destroyed view hierarchy. The symptom is a leak plus duplicated emissions plus `NullPointerException` on a stale binding. `viewLifecycleOwner` exists precisely to scope observers to the view.

**`FragmentContainerView`** replaced `<fragment>` tags and plain `FrameLayout` hosts. It routes `WindowInsets` to *all* children rather than only the first, fixes the z-ordering of exiting fragments during transitions, and ensures the `FragmentManager` — not the layout inflater — creates the fragment, so `FragmentFactory` and state restoration behave.

**`setFragmentResult` / `setFragmentResultListener`** replaced target-fragment and interface-callback patterns. Results are stored in the `FragmentManager` under a `requestKey` and delivered when the receiving fragment reaches `STARTED`, so a result produced while the receiver was stopped is not lost — the thing interface callbacks always got wrong.

**`DialogFragment`** exists because a bare `AlertDialog` is not lifecycle-aware: it leaks its `Activity` and vanishes on rotation. `DialogFragment` gives the dialog a `FragmentManager`-owned lifetime.

### 5 · Example
```kotlin
class OrderListFragment : Fragment(R.layout.fragment_order_list) {

    private val viewModel: OrderListViewModel by viewModels()

    // Nullable backing field + non-null accessor is the standard binding pattern.
    private var _binding: FragmentOrderListBinding? = null
    private val binding get() = _binding!!

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        _binding = FragmentOrderListBinding.bind(view)

        // ❌ viewLifecycleOwner replaced by `this` here would register a NEW observer
        //    on every return from the back stack, each holding a dead view tree.
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.orders.collect { binding.list.submitList(it) }
            }
        }

        // Result delivered when THIS fragment is STARTED, even if the filter
        // sheet finished while we were stopped.
        setFragmentResultListener(FILTER_KEY) { _, bundle ->
            viewModel.applyFilter(bundle.getString(ARG_FILTER))
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null            // ❗ omit this and the whole view tree leaks
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- `viewLifecycleOwner` throws `IllegalStateException` when there is no view — do not touch it in `onCreate`, `onAttach` or after `onDestroyView`.
- Fragments must have a no-arg constructor; the `FragmentManager` re-creates them after process death. Constructor arguments are lost. Use `arguments: Bundle` or a `FragmentFactory`.
- Fragment `arguments` are parcelled into the same saved-state Binder transaction as everything else — they count toward the ~1 MB budget.
- `childFragmentManager` and `parentFragmentManager` are different stacks. Committing to the wrong one produces fragments that survive the wrong lifetime.
- `setRetainInstance(true)` is 🔴 deprecated; `ViewModel` replaces it and does not resurrect a fragment with a stale view.
- Fragment transitions and shared-element transitions do not compose with Compose animations; mixing both in one screen is a known source of flicker.

### 7 · 🧠 Misconceptions
- *"A fragment is destroyed when I navigate away."* — On the back stack the instance survives; only the view is destroyed. That asymmetry *is* the leak.
- *"`commit()` executes immediately."* — It is posted. Code after `commit()` runs before the transaction. Use `commitNow()` or `executePendingTransactions()` if you need it applied.
- *"`commitAllowingStateLoss()` fixes the crash."* — It hides it, and the state that would have been lost is now lost silently.
- *"Fragments are obsolete because of Compose."* — They remain the interop boundary for existing View screens, `PreferenceFragmentCompat`, and third-party SDKs with Fragment APIs.
- *"`onDestroyView` means the fragment is gone."* — It means only the view is gone. `onDestroy` is the instance.

### 8 · ✅❌ Pros & cons

| Aspect | Fragment | Activity per screen | Compose destination |
|---|---|---|---|
| Screen switch cost | In-process transaction | Binder round trip + window + theme inflation | Recomposition only |
| Config-change survival | Manager re-creates from saved state | Full activity recreation | Handled by `ViewModel` + `rememberSaveable` |
| Lifecycles to reason about | **2** per fragment | 1 | 1 (the host activity) |
| Back stack | `FragmentManager`, independent of the task stack | The task stack itself | Navigation's own stack |
| Result passing | `setFragmentResult` (lifecycle-aware) | `ActivityResultContracts` | Plain function parameters |
| New Compose code | Not needed | Not needed | 🟢 the default |

### 9 · 🎯 When to use / avoid

| Use a Fragment when… | Use instead… |
|---|---|
| You are hosting existing View/XML screens | `@Composable` destinations for anything new |
| A library's API is a Fragment (maps, some payment SDKs) | — no choice |
| You need `PreferenceFragmentCompat` | A Compose settings screen if you are not tied to the preference XML |
| You need a lifecycle-safe dialog in a View app | `Dialog`/`AlertDialog` composables in Compose |
| Migrating incrementally | A single `ComponentActivity` + Navigation 3 for a new app |

### 10 · 🔍 How to observe it
```bash
# Live fragment tree and back-stack records:
adb shell dumpsys activity com.example.app | findstr /i "Fragment"
```
`FragmentManager.enableDebugLogging(true)` (or `adb shell setprop log.tag.FragmentManager VERBOSE`) traces every transaction. LeakCanary reports the classic chain as `Fragment → Binding → View`. Android Studio's **Layout Inspector** shows the live view tree so you can confirm a destroyed fragment's views are gone.

### 11 · 📚 References
- <https://developer.android.com/guide/fragments>
- <https://developer.android.com/guide/fragments/lifecycle>
- <https://developer.android.com/guide/fragments/fragmentmanager>
- <https://developer.android.com/guide/fragments/communicate>

---

## Service

🔴 **Hard rule:** if the work is deferrable, it is `WorkManager`, not a `Service`. A foreground service is a promise to the user, not a scheduling trick.

### 1 · In one line
A `Service` is a component with no UI that either runs *started* work or exposes an `IBinder`; since API 26 the platform has progressively removed every way to use one as "background execution", leaving foreground services (user-visible, typed, permissioned) and binding.

### 2 · The problem it solves
Some work must outlive the visible screen: playing audio, a navigation session, an active call, an upload the user is watching. Before services existed on Android, that meant keeping an Activity alive off-screen — which the memory killer would destroy and which gave the user no way to see or stop it.

The *original* service model then became the platform's biggest battery problem: any app could start a background service at any time and hold the process alive indefinitely. Everything since API 26 is the walk-back.

### 3 · Why it was designed this way
The design tension is that a service is a lifetime extension request, and lifetime extension is exactly what the memory killer and Doze exist to prevent. The platform's answer was to make the *user* the arbiter: work that keeps the process alive must be visible in the notification shade, and from API 34 it must additionally declare **which kind** of work it is (`foregroundServiceType`) and hold a matching permission — so the promise is machine-checkable, not just a claim.

Binding was left comparatively untouched because a bound service's lifetime is derived from a *live* client that already has its own priority; it extends nothing on its own.

### 4 · 🏗️ How it works internally
**Started services.** `startService()` → `onCreate()` (first time) → `onStartCommand(intent, flags, startId)` on the **main thread**. The return value tells `ActivityManagerService` what to do if the process is killed:

| Return | After a kill |
|---|---|
| `START_NOT_STICKY` | Not restarted. 🟢 Correct for almost everything — the work is re-triggered by whatever triggered it originally. |
| `START_STICKY` | Restarted with a **null** intent. Your `onStartCommand` must handle `intent == null`. |
| `START_REDELIVER_INTENT` | Restarted with the last intent redelivered. For work that must not be lost. |

`stopSelf(startId)` stops only if no newer start command arrived — bare `stopSelf()` races with a concurrent start and kills work you just accepted.

**Foreground services.** `startForegroundService()` gives you a **5-second** window to call `startForeground(id, notification, type)`. Miss it and API 31+ throws `ForegroundServiceDidNotStartInTimeException`. Since **API 34** `android:foregroundServiceType` is mandatory and each type requires its permission:

| Type | Permission |
|---|---|
| `mediaPlayback` | `FOREGROUND_SERVICE_MEDIA_PLAYBACK` |
| `location` | `FOREGROUND_SERVICE_LOCATION` |
| `dataSync` | `FOREGROUND_SERVICE_DATA_SYNC` |
| `camera` / `microphone` | `FOREGROUND_SERVICE_CAMERA` / `…_MICROPHONE` |
| `connectedDevice` | `FOREGROUND_SERVICE_CONNECTED_DEVICE` |

Since **API 35**, `dataSync` and the new `mediaProcessing` type are capped at **6 hours per 24-hour period**; the system then calls `Service.onTimeout(startId, fgsType)` and you have a few seconds to `stopSelf()` before a `RemoteServiceException`. Android 15 also restricts which FGS types a `BOOT_COMPLETED` receiver may launch.

**Background-start restrictions.** API 26 blocks `startService()` from a background app (`IllegalStateException: Not allowed to start service Intent … app is in background`). API 31 blocks `startForegroundService()` from the background too (`ForegroundServiceStartNotAllowedException`), with a documented exception list (visible app, high-priority FCM, exact alarm, `BOOT_COMPLETED`, Bluetooth/companion-device events, and a few more).

**Bound services.** `bindService(intent, connection, BIND_AUTO_CREATE)` returns a boolean and is asynchronous: `ServiceConnection.onServiceConnected(name, binder)` arrives later on the main thread. The service lives while ≥1 client is bound. Cross-process binding needs a marshallable interface — **Messenger** (a single `Handler`, serialised, simple) or **AIDL** (generated stub, concurrent on the Binder pool, needed for real throughput or callbacks).

**`IntentService`** 🔴 (deprecated API 30) queued intents onto a single `HandlerThread` and stopped itself when the queue drained. `JobIntentService` 🔵 was the interim shim. Both are dead ends because they cannot be started from the background at all on modern releases. `WorkManager` replaces them and adds constraints, retry with backoff, reboot persistence and observability — see [13 · Concurrency & background work](13-concurrency-and-background-work.md).

### 5 · Example
```kotlin
// Legitimate FGS: the user pressed "Export", sees a progress notification,
// and can cancel. Not "I want my sync to run".
class ExportService : LifecycleService() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        super.onStartCommand(intent, flags, startId)

        // ❗ FIRST statement. Any I/O before this risks the 5-second timeout.
        ServiceCompat.startForeground(
            this, NOTIFICATION_ID, buildProgressNotification(0),
            ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC,
        )

        val exportId = intent?.getStringExtra(EXTRA_EXPORT_ID) ?: run {
            stopSelf(startId); return START_NOT_STICKY
        }

        lifecycleScope.launch {
            runCatching { exporter.run(exportId) { p -> updateNotification(p) } }
                .onFailure { Log.e(TAG, "Export $exportId failed", it) }
            // stopSelf(startId), not stopSelf(): a newer start must not be cancelled.
            stopSelf(startId)
        }
        return START_NOT_STICKY
    }

    // API 35+: dataSync is capped at 6h/24h. Handle it or the system kills us.
    override fun onTimeout(startId: Int, fgsType: Int) {
        exporter.checkpoint()
        stopSelf(startId)
    }
}
```
```xml
<service
    android:name=".export.ExportService"
    android:exported="false"
    android:foregroundServiceType="dataSync" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
```

### 6 · ⚠️ Caveats & gotchas
- Every service callback is on the **main thread**. A `Service` is not a thread; it is a lifetime.
- The 5-second `startForeground()` window includes `onCreate()`. Dependency-injection graph construction in `onCreate` has caused real timeout crashes.
- `bindService()` returning `true` only means the request was accepted. Failure arrives later as `onNullBinding`/`onServiceDisconnected`, or never.
- Forgetting `unbindService` leaks both the connection and the service; `ServiceConnection` holds a `Context`.
- `START_STICKY` restarts with a **null** intent. Code that dereferences `intent` crashes only after a low-memory kill — invisible in testing, common in production.
- A service that starts from `BOOT_COMPLETED` on Android 15+ may not use several FGS types at all.
- Service ANR timeouts are 20 s foreground / 200 s background — long enough that a blocked service looks like a hang rather than a crash.

### 7 · 🧠 Misconceptions
- *"A `Service` runs in the background."* — It runs on the main thread of your process. "Background" refers to the absence of UI, not to threading.
- *"A foreground service makes my work reliable."* — It makes it *visible*. It is also typed, permissioned, time-capped (API 35+) and unstartable from the background (API 31+).
- *"`START_STICKY` guarantees my work resumes."* — It requests a restart with a null intent, subject to background-start restrictions. It is not a durability mechanism.
- *"`IntentService` is fine for small jobs."* — Deprecated in API 30 and unstartable from the background since API 26.
- *"Binding keeps the service alive forever."* — Only while a client is bound; the last `unbindService` (with `BIND_AUTO_CREATE` and no `startService`) destroys it.

### 8 · ✅❌ Pros & cons

| Aspect | Foreground service | Bound service | `WorkManager` |
|---|---|---|---|
| User visibility | Mandatory notification | None | None |
| Background start | Blocked API 31+ except on a documented list | Allowed while a client is alive | Always — it is the point |
| Survives reboot | ❌ Needs `BOOT_COMPLETED` (restricted on API 35+) | ❌ | ✅ Persisted in its own database |
| Retry / backoff | You write it | N/A | Built-in `BackoffPolicy` |
| Time limit | 6 h/24 h for `dataSync`/`mediaProcessing` on API 35+ | Client-scoped | ~10 min per `Worker`, then re-enqueue |
| Payload | Intent extras (Binder-limited) | Binder interface | `Data`, 10 KB cap |
| Right for | Music, navigation, active call, user-watched export | IPC to your own or a partner process | Everything deferrable |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `mediaPlayback` FGS for audio the user started | A plain service for background sync → `WorkManager` |
| `location` FGS for an active navigation session | An FGS to "make work reliable" → constraints on `WorkManager` |
| Bound service + AIDL for real cross-process IPC | A bound service inside one process → a plain object |
| `Messenger` when the protocol is a few one-way messages | AIDL, whose generated concurrency you then have to reason about |
| `WorkManager` with `setExpedited` for urgent deferrable work | `startForegroundService` from the background — it throws |

### 10 · 🔍 How to observe it
```bash
# Every service in your app: started/bound state, client count, restart policy:
adb shell dumpsys activity services com.example.app

# Foreground-service state and type enforcement:
adb shell dumpsys activity processes | findstr /i "com.example.app fg"

# The timeout crash, by name:
adb logcat | findstr /i "ForegroundServiceDidNotStartInTime ForegroundServiceStartNotAllowed"
```
Perfetto's `binder` and `sched` tracks show whether `onStartCommand` blocked the main thread. Play Console Vitals reports excessive wakeups and background wake locks attributable to services.

### 11 · 📚 References
- <https://developer.android.com/develop/background-work/services>
- <https://developer.android.com/develop/background-work/services/fgs>
- <https://developer.android.com/about/versions/14/changes/fgs-types-required>
- <https://developer.android.com/about/versions/15/behavior-changes-15#datasync-timeout>
- <https://developer.android.com/guide/components/aidl>

---

## BroadcastReceiver

🟠 **Depends:** a receiver is a doorbell, not a worker. Do under 10 ms of routing and hand off.

### 1 · In one line
A `BroadcastReceiver` is a one-shot callback the system instantiates, calls `onReceive()` on, and discards — with a hard ANR deadline, an exported/not-exported declaration requirement since API 34, and, for manifest receivers, an implicit-broadcast ban since API 26.

### 2 · The problem it solves
System events — connectivity change, battery low, boot, timezone change, package replaced — need to reach apps that are not running, and apps need a way to publish events without every listener knowing the sender.

The original design was maximally permissive: any app could declare a manifest receiver for any implicit broadcast, and the system would start its process to deliver it. On a device with 60 apps installed, plugging in a charger woke dozens of processes. `CONNECTIVITY_ACTION` on a flaky train connection was a device-wide battery catastrophe.

### 3 · Why it was designed this way
API 26 could not simply delete manifest receivers — millions of apps depended on them — so it split the mechanism by *cost*: **context-registered** receivers cost nothing when your app is not running (there is nothing to deliver to), while **manifest** receivers cost a process fork per app per event. So manifest receivers were restricted to explicit broadcasts and a short allowlist of genuinely rare, genuinely important events.

API 34 then closed the other hole: a context-registered receiver was implicitly exported, so any app could forge your internal events. Forcing `RECEIVER_EXPORTED`/`RECEIVER_NOT_EXPORTED` makes that a decision instead of a default.

### 4 · 🏗️ How it works internally
`AMS.broadcastIntent()` resolves the intent against the manifest receiver index **and** the live runtime-registered receiver list, builds a `BroadcastRecord`, and enqueues it. For each target the system may fork a process, instantiate the receiver class, call `onReceive(context, intent)` on the **main thread**, and then drop the instance — a receiver object never survives its callback.

| | Manifest (`<receiver>`) | Context-registered |
|---|---|---|
| Can start a dead process | ✅ (allowlisted broadcasts only) | ❌ |
| Implicit broadcasts | 🔴 Banned since API 26 except the documented exceptions | ✅ Allowed |
| Lifetime | Per delivery | Until `unregisterReceiver` |
| API 34 requirement | `android:exported` | `RECEIVER_EXPORTED` / `RECEIVER_NOT_EXPORTED` |
| Right for | `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, explicit app-to-app | Everything scoped to a live screen |

**The API 26 exception list** (documented; not exhaustive here) keeps `ACTION_BOOT_COMPLETED`, `ACTION_LOCKED_BOOT_COMPLETED`, `ACTION_MY_PACKAGE_REPLACED`, `ACTION_LOCALE_CHANGED`, SMS/MMS delivery, USB accessory attach, and a few connectivity/telephony actions available to manifest receivers. Explicit broadcasts (targeting your component by name) and broadcasts guarded by a signature permission were never restricted.

**Ordered vs normal.** `sendBroadcast()` delivers to all receivers in unspecified order, concurrently. `sendOrderedBroadcast()` delivers one at a time in descending `android:priority`, and each receiver can `setResultData()`/`setResultCode()` for the next or `abortBroadcast()` to stop the chain. Ordered is far slower and serialises the deadline across every receiver — use it only when result propagation is the point.

**The deadline.** `onReceive` must return within roughly **10 seconds** for a foreground broadcast and **60 seconds** for a background one (widened to about 10–20 s / 60–120 s on Android 14+ with the new broadcast queue). Overrunning is an ANR of type "BroadcastReceiver timeout". `goAsync()` returns a `PendingResult` that keeps the process at raised priority until you call `finish()` — it buys a *little* more time and, critically, keeps the process alive while a coroutine finishes; it does **not** remove the deadline, and leaking the `PendingResult` keeps your process pinned.

**Deprecated in-app buses.** Sticky broadcasts 🔴 (deprecated API 21) had no delivery guarantees and no security. `LocalBroadcastManager` 🔴 was deprecated by AndroidX because it is an app-wide event bus with no lifecycle awareness, no ordering, and no type safety — `SharedFlow`/`StateFlow` gives all three plus cancellation. See [03 · Coroutines & Flow](03-coroutines-and-flow.md).

### 5 · Example
```kotlin
// ❌ Two bugs: implicit exported registration (SecurityException on API 34+),
//    and blocking I/O inside onReceive (ANR, and the object is dead afterwards).
class BadReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        database.rebuildIndex()          // 8 seconds; ANR + no lifecycle
    }
}

// ✅ Manifest receiver: route only, hand off durable work to WorkManager.
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != Intent.ACTION_BOOT_COMPLETED) return   // ❗ always check
        WorkManager.getInstance(context).enqueueUniqueWork(
            "resync-after-boot",
            ExistingWorkPolicy.KEEP,
            OneTimeWorkRequestBuilder<ResyncWorker>()
                .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
                .build(),
        )
    }
}

// ✅ goAsync when the work is short but genuinely asynchronous.
class ConfigReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val pending = goAsync()
        CoroutineScope(Dispatchers.IO).launch {
            try { configStore.refresh() } finally { pending.finish() }  // ❗ always finish
        }
    }
}

// ✅ Context-registered, API 34-safe, unregistered with the view lifecycle.
DisposableEffect(context) {
    val receiver = object : BroadcastReceiver() {
        override fun onReceive(c: Context, i: Intent) = viewModel.onPowerChanged(i)
    }
    ContextCompat.registerReceiver(
        context, receiver, IntentFilter(Intent.ACTION_POWER_CONNECTED),
        ContextCompat.RECEIVER_NOT_EXPORTED,     // mandatory on targetSdk 34+
    )
    onDispose { context.unregisterReceiver(receiver) }
}
```
```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<receiver android:name=".boot.BootReceiver" android:exported="false">
    <intent-filter><action android:name="android.intent.action.BOOT_COMPLETED" /></intent-filter>
</receiver>
```

### 6 · ⚠️ Caveats & gotchas
- Always check `intent.action`. One receiver class registered for several filters, or a forged explicit broadcast, will otherwise run the wrong branch.
- The `Context` handed to a manifest receiver is a `ReceiverRestrictedContext`: `registerReceiver` and `bindService` from it throw.
- `BOOT_COMPLETED` is delivered to every registered app at once, on a device that is also finishing boot. Anything expensive there is contended and slow, and on Android 15+ a `BOOT_COMPLETED` receiver may not launch several foreground-service types.
- A receiver instance is discarded after `onReceive`. Callbacks captured inside it fire into a dead object; coroutines launched without `goAsync()` are killed when the process is deprioritised.
- Registering in `onCreate` and unregistering in `onDestroy` leaks across configuration changes and misses events while stopped. Pair `onStart`/`onStop`, or use `DisposableEffect`/`repeatOnLifecycle`.
- Exported receivers with no permission are directly callable by any app — treat `intent` as attacker-controlled.

### 7 · 🧠 Misconceptions
- *"Manifest receivers no longer work."* — They work for explicit broadcasts and the documented exception list. Only *implicit* ones were banned.
- *"`goAsync()` gives me unlimited time."* — It raises priority and defers completion; the ANR deadline and the low-memory killer still apply.
- *"`onReceive` runs on a background thread."* — It runs on the main thread of your process.
- *"`LocalBroadcastManager` is a lightweight in-app bus."* — It is deprecated; `SharedFlow` is lifecycle-aware, typed and cancellable.
- *"Ordered broadcasts are just prioritised."* — They are **serialised**: each receiver's latency is added to every later receiver's deadline.

### 8 · ✅❌ Pros & cons

| Aspect | Manifest receiver | Context-registered | `SharedFlow` (in-app) |
|---|---|---|---|
| Works when the app is dead | ✅ (allowlisted broadcasts) | ❌ | ❌ |
| Cost per event | Possible process fork per app | Near zero | An object allocation |
| Deadline | ~10 s fg / ~60 s bg, then ANR | Same | None |
| Security | `exported` + optional permission | `RECEIVER_NOT_EXPORTED` | In-process; no IPC surface |
| Type safety | `Intent` extras, untyped | `Intent` extras, untyped | Fully typed |
| Lifecycle awareness | None | Manual register/unregister | `repeatOnLifecycle` |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| Manifest receiver for `BOOT_COMPLETED` / `MY_PACKAGE_REPLACED` | Manifest receivers for connectivity → `WorkManager` constraints or `NetworkCallback` |
| Context-registered receiver for a live screen observing a system event | `LocalBroadcastManager` 🔴 → `SharedFlow` |
| Explicit broadcast between two of your own apps (signature permission) | Implicit broadcast for in-app events — any app can hear it |
| `goAsync()` for sub-second async work | `goAsync()` for anything slow → `WorkManager` |
| `ContextCompat.registerReceiver` with an explicit export flag | `registerReceiver` without a flag on targetSdk 34+ → `SecurityException` |

### 10 · 🔍 How to observe it
```bash
# Registered receivers, pending broadcasts, and the historical broadcast log:
adb shell dumpsys activity broadcasts | findstr /i com.example.app

# Send a test broadcast to your own component (explicit, so the ban does not apply):
adb shell am broadcast -a android.intent.action.BOOT_COMPLETED -n com.example.app/.boot.BootReceiver

# Broadcast ANRs name the receiver:
adb logcat | findstr /i "BroadcastReceiver timeout ANR in"
```

### 11 · 📚 References
- <https://developer.android.com/develop/background-work/background-tasks/broadcasts>
- <https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions>
- <https://developer.android.com/about/versions/14/behavior-changes-14#runtime-receivers-exported>
- <https://developer.android.com/reference/android/content/BroadcastReceiver>

---

## ContentProvider

🟠 **Depends:** essential at the UID boundary (`FileProvider`, SAF, search, sync); pure overhead inside one app.

### 1 · In one line
A `ContentProvider` is the platform's structured data boundary across Binder — a URI-addressed, permission-and-grant-controlled interface over rows and files — and, because it is initialised before `Application.onCreate()`, it is also the hook libraries hijacked for auto-initialisation.

### 2 · The problem it solves
Before scoped storage, cross-app data sharing meant world-readable files on external storage: no permissions, no schema, no revocation. Providers gave three things files could not:

1. **A permission model per URI**, including temporary grants that a receiving app holds only for the life of one task.
2. **A stable address** (`content://com.android.contacts/contacts/42`) that survives the backing store being rewritten — the contacts database schema has changed many times without breaking callers.
3. **Streaming over Binder** via `CursorWindow` shared memory, so a 100k-row query does not have to fit in a single ~1 MB transaction.

### 3 · Why it was designed this way
The interface is deliberately CRUD-shaped (`query`/`insert`/`update`/`delete`/`openFile`) rather than arbitrary RPC because it had to be *generic*: `ContentResolver`, sync adapters, `CursorAdapter`, `SearchManager` and the Storage Access Framework are all written against that fixed shape. Arbitrary RPC would have required every consumer to know every provider.

The startup ordering — providers before `Application.onCreate()` — exists because another app may call your provider without ever starting your UI; the process must be able to answer a `ContentResolver` call the moment it is bound. That guarantee is what libraries then exploited.

### 4 · 🏗️ How it works internally
`ContentResolver.query(uri, …)` asks `ActivityManagerService` for the provider owning the authority (starting the process if necessary), receives an `IContentProvider` Binder proxy, and calls through `ContentProvider.Transport` in the target process, which enforces permissions before dispatching to your method. Provider methods run on the **Binder thread pool**, so they must be thread-safe — unlike every other component callback.

A `Cursor` is not copied through the transaction. The provider fills a `CursorWindow` — an ashmem shared-memory region, **2 MB** by default — and the client reads directly from it; scrolling past the window triggers a re-fill. A single row larger than the window throws `CursorWindowAllocationException`, which is why you never `SELECT` a blob column.

**Permissions and grants:**

| Mechanism | Scope |
|---|---|
| `android:readPermission` / `writePermission` | Blanket, install-time |
| `android:grantUriPermissions` + `<grant-uri-permission>` | Enables per-URI temporary grants |
| `FLAG_GRANT_READ_URI_PERMISSION` on the intent | Grant lives until the receiving task finishes |
| `takePersistableUriPermission()` | Survives reboot; used by SAF for "remember this folder" |

**`FileProvider`** is the sanctioned answer to `FileUriExposedException`, thrown since API 24 whenever a `file://` URI crosses to another app. It maps configured directories to `content://` URIs so the receiver gets a revocable handle instead of a raw path:

```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data android:name="android.support.FILE_PROVIDER_PATHS"
               android:resource="@xml/file_paths" />
</provider>
```
Note `exported="false"` **and** `grantUriPermissions="true"`: nobody may query it directly; access exists only through a grant you attached to an intent.

**`DocumentsProvider`** is the SAF variant — it exposes a document tree to the system file picker so users pick from your app's storage as if it were a drive.

**Startup cost.** `ActivityThread.installContentProviders()` runs before `Application.onCreate()`. Each provider is class-loaded, constructed, given a context and has `onCreate()` called on the main thread, and publishing must complete in roughly **10 seconds** or the process is killed. Ten SDK auto-init providers is ten class loads and ten `onCreate()`s that no profiler attributes to your code — see [App Startup](#app-startup-androidxstartup).

### 5 · Example
```kotlin
// ❌ FileUriExposedException on API 24+, and it hands out a permanent raw path.
fun shareBroken(context: Context, report: File) {
    context.startActivity(Intent(Intent.ACTION_SEND).apply {
        type = "application/pdf"
        putExtra(Intent.EXTRA_STREAM, Uri.fromFile(report))
    })
}

// ✅ FileProvider + a grant scoped to the receiving task.
fun shareReport(context: Context, report: File) {
    val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", report)
    val send = Intent(Intent.ACTION_SEND).apply {
        setDataAndType(uri, "application/pdf")
        putExtra(Intent.EXTRA_STREAM, uri)
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }
    context.startActivity(Intent.createChooser(send, null))
}

// A provider you publish. Note: query() runs on a Binder thread — thread safety
// is yours, and the caller is another UID, so every argument is untrusted.
class ExportProvider : ContentProvider() {

    private val matcher = UriMatcher(UriMatcher.NO_MATCH).apply {
        addURI(AUTHORITY, "reports", CODE_REPORTS)
        addURI(AUTHORITY, "reports/#", CODE_REPORT_ID)
    }

    // Returning true must be cheap: this runs before Application.onCreate().
    override fun onCreate(): Boolean = true

    override fun query(
        uri: Uri, projection: Array<String>?, selection: String?,
        selectionArgs: Array<String>?, sortOrder: String?,
    ): Cursor = when (matcher.match(uri)) {
        // ❗ Never interpolate `selection` into SQL — it is caller-controlled.
        //    Fixed queries + bound arguments only.
        CODE_REPORTS -> db.reportDao().cursorAll()
        CODE_REPORT_ID -> db.reportDao().cursorById(ContentUris.parseId(uri))
        else -> throw IllegalArgumentException("Unknown URI: $uri")
    }

    override fun getType(uri: Uri): String = when (matcher.match(uri)) {
        CODE_REPORTS -> "vnd.android.cursor.dir/vnd.com.example.report"
        CODE_REPORT_ID -> "vnd.android.cursor.item/vnd.com.example.report"
        else -> throw IllegalArgumentException("Unknown URI: $uri")
    }

    override fun insert(uri: Uri, values: ContentValues?): Uri? = null
    override fun update(u: Uri, v: ContentValues?, s: String?, a: Array<String>?) = 0
    override fun delete(uri: Uri, s: String?, a: Array<String>?) = 0
}
```

### 6 · ⚠️ Caveats & gotchas
- Provider methods run on Binder pool threads. Unsynchronised mutable state in a provider is a genuine race, not a theoretical one.
- A provider whose `onCreate()` opens a database or reads preferences puts synchronous disk I/O on every cold start of every entry point, before you can defer anything.
- `selection`/`selectionArgs` from another app are untrusted. String-concatenating them into SQL is remote SQL injection across the UID boundary.
- `exported` defaults to **true** below `targetSdk` 17 and false at 17+; being explicit is mandatory at 31+. An accidentally exported provider is a full data leak.
- URI grants persist for the life of the receiving *task*, which can be far longer than the user expects. Use `revokeUriPermission` for sensitive one-shot shares.
- A cursor row larger than the 2 MB `CursorWindow` throws. Stream blobs with `openFile`/`ParcelFileDescriptor`, never a BLOB column.

### 7 · 🧠 Misconceptions
- *"A provider is how you access a database."* — Room is how you access a database. A provider is how you expose data across a **process boundary**.
- *"Providers only start when queried."* — Every provider declared for your process is created at process start, whether or not it is ever used.
- *"`exported="false"` means nobody can read my `FileProvider`."* — Correct, and that is the point: access is exclusively via grants you attach to intents.
- *"`FileProvider` encrypts or copies the file."* — It only translates a path to a revocable `content://` handle.
- *"`CursorLoader` is the way to observe a provider."* — 🔵 Historical. Use `ContentResolver.registerContentObserver` with a Flow, or Room's own observation.

### 8 · ✅❌ Pros & cons

| Aspect | `ContentProvider` | Direct Room/file access in-process |
|---|---|---|
| Cross-UID sharing | ✅ The only sanctioned structured mechanism | ❌ Impossible |
| Per-call cost | Binder round trip + parcel + `CursorWindow` fill | A function call |
| Cold-start cost | `onCreate()` on the main thread before `Application.onCreate()` | None |
| Type safety | Untyped `Cursor` + `ContentValues`, strings everywhere | Compile-checked Room entities |
| Security | URI grants, per-provider permissions, path-level control | Process sandbox only |
| Threading | Binder pool — you own the synchronisation | Room enforces main-thread rules |

### 9 · 🎯 When to use / avoid

| Use a provider when… | Use instead… |
|---|---|
| Sharing files with other apps → `FileProvider` | `file://` URIs, which throw since API 24 |
| Exposing app storage to the system picker → `DocumentsProvider` | Custom file-browser intents |
| A platform feature requires one (search suggestions, sync adapters, widgets) | — no alternative |
| Publishing data to a companion app you also ship | A signature-permission-guarded `Service` with AIDL if the API is not CRUD-shaped |
| Library auto-initialisation | `androidx.startup`, or an explicit `init()` call |
| In-app data access | Room / DataStore — see [11 · Data & persistence](11-data-and-persistence.md) |

### 10 · 🔍 How to observe it
```bash
# Every provider your process publishes — including the ones libraries added:
adb shell dumpsys package com.example.app | findstr /i "Provider"

# Query your own provider from the shell:
adb shell content query --uri content://com.example.app.export/reports

# Prove the startup cost: providers appear inside bindApplication, before
# any Application.onCreate slice, in a Perfetto startup trace.
adb shell am start -W -S -n com.example.app/.HomeActivity
```
`StrictMode.VmPolicy.detectFileUriExposure()` turns silent `file://` leakage into a crash in debug builds.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/providers/content-provider-basics>
- <https://developer.android.com/reference/androidx/core/content/FileProvider>
- <https://developer.android.com/guide/topics/providers/document-provider>
- <https://developer.android.com/guide/topics/manifest/provider-element>

---

## Processes

🔺 **Rarely correct:** multi-process is justified by isolation, never by a wish for "more background".

### 1 · In one line
`android:process` puts a component in a different Linux process with its own `Application`, heap, class loading and DI graph — buying crash and memory isolation at the price of paying every per-process cost twice and turning every shared object into IPC.

### 2 · The problem it solves
Three real cases: a native decoder or WebView that can segfault and must not take the app down; a memory-hungry feature (map rendering, video export) whose peak should be reclaimable independently; and untrusted content that must run with **no** permissions at all.

The last one is what `android:isolatedProcess="true"` exists for — a service running under a dedicated isolated UID with no permissions, no filesystem access and no ability to talk to anything except through the Binder you gave it. That is how the Chrome/WebView renderer sandbox is built.

### 3 · Why it was designed this way
Android's security and memory model is already per-process — UID, sandbox, heap limit and `oom_score_adj` are all process properties — so extending the manifest with a process name gave apps access to the *existing* isolation primitives with no new machinery.

The trade the platform declined to make was sharing: two processes of the same app share **nothing** in the Java heap. There is no shared-memory object model, so all coordination is Binder, `ContentProvider`, or a file. That is a deliberate simplification — a shared mutable heap across processes would need distributed GC — and it is exactly what makes multi-process expensive in practice.

### 4 · 🏗️ How it works internally
`android:process=":playback"` on a component creates a **private** process named `com.example.app:playback` (the leading colon means private to your UID and not accessible to other apps). A name without a colon is a global process name and requires a shared user ID — 🔴 deprecated and effectively unusable for new apps.

The full `bindApplication` sequence from [Process start](#process-start--activitythread) repeats for each process:

| Cost | Consequence |
|---|---|
| `Application.onCreate()` | Runs **again**, in full — SDKs, logging, DI graph |
| `ContentProvider.onCreate()` | Every provider declared for that process is created again |
| Class loading | Dex files are mmapped and shared, but `Class` objects, statics and JIT profiles are per-process |
| Singletons | Two instances. `object Foo` in Kotlin is per-process, and each sees its own state |
| Heap | Two separate heaps, each with its own per-app limit; no object sharing |
| Shared state | Only via Binder, `ContentProvider`, `MessageQueue`-backed IPC, or files — never a field |
| Crash reporting / StrictMode / LeakCanary | Must be initialised per process, or the `:remote` process reports nothing |

**Priority.** `ActivityManagerService` assigns each process an `oom_score_adj` from its most important component: foreground activity ≪ visible ≪ foreground service ≪ perceptible ≪ backgrounded service ≪ cached ≪ empty. The kernel's `lmkd` kills the highest score first. A `:remote` process running only a bound service sits far down that list, so it dies **before** your main process — which is precisely the isolation you wanted, and precisely the surprise when you assumed it would live as long.

`ActivityManager.RunningAppProcessInfo.importance` reports the current bucket, but it is a diagnostic snapshot, not a lifecycle contract.

### 5 · Example
```kotlin
// Guarding init is not optional in a multi-process app — without it, every
// :playback start pays the full main-process initialisation.
class ShopApplication : Application() {

    override fun onCreate() {
        super.onCreate()
        // Static since API 28; no ActivityManager scan, works before anything else.
        val process = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) getProcessName()
                      else File("/proc/self/cmdline").readText().trim('\u0000')

        // Crash reporting belongs in EVERY process, tagged so you can tell them apart.
        CrashReporter.install(this, processTag = process.substringAfter(':', "main"))

        when (process) {
            packageName -> initMainProcess()                  // DI graph, analytics, UI deps
            "$packageName:playback" -> initPlaybackProcess()   // ExoPlayer + notification only
            else -> Unit
        }
    }
}
```
```xml
<!-- Media playback survives a UI-process crash and keeps its own heap budget. -->
<service
    android:name=".playback.PlaybackService"
    android:exported="false"
    android:process=":playback"
    android:foregroundServiceType="mediaPlayback" />

<!-- Untrusted content rendering: no permissions, no filesystem, no network. -->
<service
    android:name=".preview.UntrustedRenderService"
    android:exported="false"
    android:isolatedProcess="true"
    android:process=":render" />
```

### 6 · ⚠️ Caveats & gotchas
- Kotlin `object` singletons, Hilt `@Singleton` bindings and in-memory caches are **per process**. Two processes silently diverge, and the bug looks like data corruption.
- Room's default invalidation is per-process; multi-process access needs `enableMultiInstanceInvalidation()` and a shared-file locking story.
- `SharedPreferences.MODE_MULTI_PROCESS` is 🔴 broken by design — each process caches the file independently and there is no linearizability. DataStore is explicitly single-process.
- A separate process does **not** exempt you from background execution limits, Doze, or app standby buckets. They are per-app policies.
- Debugging: Android Studio attaches to one process at a time; `adb logcat` mixes them. Tag your logs with the process name or you will chase ghosts.
- Each process re-pays cold-start cost, so a `:remote` service start can be surprisingly slow the first time — often hundreds of milliseconds of pure initialisation.

### 7 · 🧠 Misconceptions
- *"A separate process makes work more reliable in the background."* — It makes it *more* killable: a process with no visible component ranks lower and dies first.
- *"Two processes share memory because it's one app."* — They share nothing on the Java heap. Only mmapped dex/resources pages are shared, and only because they are read-only.
- *"Multi-process doubles my heap."* — It gives you two heap *limits*, but also two copies of every framework and app object you initialise twice. Net gain only if the split is real.
- *"`isolatedProcess` is just another process."* — It runs under an isolated UID with essentially no permissions and no filesystem access. Most code will not run there at all.
- *"I can share a singleton via a static field."* — Statics are per-`ClassLoader`, and there is one `ClassLoader` per process.

### 8 · ✅❌ Pros & cons

| Aspect | Single process | Multi-process |
|---|---|---|
| Crash blast radius | Whole app | Contained to one process |
| Memory | One heap, one limit | Two heaps; duplicate framework + app init in each |
| Startup | One `Application.onCreate()` | One per process, on every entry into that process |
| Shared state | Field access, free | Binder/provider/file, with parcelling on every call |
| DI | One graph | One graph **per process**, each with its own scopes |
| Debuggability | One logcat stream, one debugger | Interleaved logs, one debugger attach at a time |
| Security | App sandbox | Plus isolated UID via `isolatedProcess` |

### 9 · 🎯 When to use / avoid

| Use `android:process` when… | Use instead… |
|---|---|
| Hosting native code or a decoder that can segfault | For "background work" → `WorkManager` |
| Rendering untrusted content → `isolatedProcess` | For memory pressure → fix the leak; see [14 · Performance & memory](14-performance-and-memory.md) |
| A genuinely long-lived media/navigation session that must survive UI crashes | For a large feature module → dynamic feature delivery, same process |
| Exposing a service to *other* apps that must not be able to crash your UI | For "faster startup" → it is strictly slower |

### 10 · 🔍 How to observe it
```bash
# Which of your processes exist right now, with pids:
adb shell ps -A | findstr com.example.app

# Priority (oom_score_adj) and importance per process — who dies first:
adb shell dumpsys activity processes | findstr /i "com.example.app adj="

# Per-process memory, including what is actually shared:
adb shell dumpsys meminfo com.example.app
```
In Android Studio, **Logcat** has a process selector, and the Profiler attaches per process — profile `:playback` separately or you will see nothing.

### 11 · 📚 References
- <https://developer.android.com/guide/components/processes-and-threads>
- <https://developer.android.com/guide/topics/manifest/service-element>
- <https://developer.android.com/reference/android/app/ActivityManager>

---

## The manifest, line by line

🔴 **Hard rule:** review the **merged** manifest for every release variant, not the file you wrote.

### 1 · In one line
`AndroidManifest.xml` is the only description of your app that `PackageManagerService` and Google Play ever read — and the file that ships is not the one in your source tree, but the output of a merger that consumed every library you depend on.

### 2 · The problem it solves
Install-time decisions (can this device run it? which permissions? which components exist? which behaviour set applies?) must be answerable without executing app code. The manifest is that answer sheet.

The merger exists because libraries also need components: a library that ships a `FileProvider`, a receiver or a permission cannot ask every consumer to hand-copy XML. Without merging, adding a dependency would be a manual manifest chore; with merging, it is invisible — which is the new problem.

### 3 · Why it was designed this way
Two design choices dominate. First, **behaviour is gated on `targetSdk`, not on the device's API level**, so a five-year-old APK keeps its five-year-old semantics forever and cannot be broken by an OS update. That is why `targetSdk` bumps are real work: they opt you into every behaviour change at once.

Second, the merger **fails loudly on attribute conflicts** rather than picking a winner. It cannot know whether a library's `allowBackup="true"` is a considered decision or a copy-paste, so it stops and makes a human choose. `tools:replace` is that human's signature on the decision.

### 4 · 🏗️ How it works internally

**`<uses-sdk>` — three numbers, three completely different jobs:**

| Setting | Where it lives | What it actually does |
|---|---|---|
| `minSdkVersion` | Gradle → manifest | Install gate on Play; enables/disables desugaring and lint API checks; the *floor* for every API you call unqualified |
| `targetSdkVersion` | Gradle → manifest | **Behaviour gate.** Declares "I was tested against API N", so the platform applies N's semantics. Play requires **API 36+** for new apps and updates since 31 Aug 2026 |
| `compileSdk` | Gradle **only** — never in the manifest | The `android.jar` you compile against. Can (and normally should) be newer than `targetSdk`; affects nothing at runtime |

**`<uses-permission>`** installs an install-time permission or declares a runtime one. `android:maxSdkVersion` retires a permission that a newer API replaced — the canonical case being `WRITE_EXTERNAL_STORAGE` with `android:maxSdkVersion="28"`, after which scoped storage and `MediaStore` took over. Leaving it unbounded requests a sensitive permission on modern devices for nothing.

**`<uses-feature android:required>`** drives **Play filtering**: `required="true"` removes your app from the store for devices lacking the hardware. The trap is *implicit* features — declaring `CAMERA` permission implies `android.hardware.camera` is required unless you say otherwise, which silently delists most tablets:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

**`<application>` attributes worth an explicit decision:**

| Attribute | Default | Why it matters |
|---|---|---|
| `allowBackup` | **`true`** | Opts your app data into cloud backup. Auth tokens, databases and preferences leave the device unless excluded. Set `false`, or scope precisely with `android:dataExtractionRules` (API 31+) / `android:fullBackupContent`. |
| `usesCleartextTraffic` | `false` at targetSdk 28+ | Setting `true` re-enables plaintext HTTP app-wide. Use `networkSecurityConfig` for a single legacy host instead. |
| `networkSecurityConfig` | none | Per-domain trust anchors, certificate pinning, and debug-only overrides. See [18 · Security & privacy](18-security-and-privacy.md). |
| `largeHeap` | `false` | 🔺 Requests a bigger heap **limit**. It lengthens GC pauses and hides leaks; justified only for genuinely large working sets (photo/video editing). |
| `enableOnBackInvokedCallback` | `false` below targetSdk 33 | Historical predictive-back opt-in below target 36; at target 36 it only remained as a temporary compatibility bridge when set `false`, and that opt-out is unavailable at target 37. Migrate to `OnBackPressedDispatcher` / `BackHandler`. |
| `supportsRtl` | `false` | Without it, `start`/`end` attributes silently behave as `left`/`right`. |
| `localeConfig` | none | Required for the system per-app language picker (API 33+). |
| `intentMatchingFlags` | none | API 36+ Safer Intents opt-in; also settable per `<activity>`. |

**`android:exported`** is mandatory for every component with an `<intent-filter>` at `targetSdk` 31+ — a build error otherwise. The fix is a decision, not a value: `false` unless another app genuinely must reach it.

**Manifest merger.** Documents are merged lowest-priority first, highest last, so the highest priority wins:

1. Build-variant manifests (`src/<buildType>/`, `src/<flavor>/`) — highest
2. The app module's `src/main/AndroidManifest.xml`
3. Library manifests, in dependency order (earlier dependencies outrank later ones)
4. Included AAR/JAR transitive manifests — lowest

| Directive | Effect |
|---|---|
| `tools:node="merge"` | Default — combine attributes and children |
| `tools:node="replace"` | Your element wholly replaces the lower-priority one, **discarding its children** |
| `tools:node="remove"` | Delete the element from the merged output |
| `tools:node="removeAll"` | Delete every matching element of that type |
| `tools:replace="a,b"` | Your values for these attributes win |
| `tools:remove="a"` | Strip this attribute from the merged element |
| `tools:overrideLibrary="pkg"` | Accept a library whose `minSdkVersion` is higher than yours |

> **Worked conflict.** Your app sets `android:allowBackup="false"`; `com.acme:sdk:1.0` declares `true`. The build fails:
> ```
> Manifest merger failed : Attribute application@allowBackup value=(false) from AndroidManifest.xml:12:9-36
>   is also present at [com.acme:sdk:1.0] AndroidManifest.xml:8:9-35 value=(true).
>   Suggestion: add 'tools:replace="android:allowBackup"' to <application> element
>   at AndroidManifest.xml:9:5-41:19 to override.
> ```
> The merger refuses because both are explicit and it cannot rank intent. The fix records the decision:
> ```xml
> <manifest xmlns:android="http://schemas.android.com/apk/res/android"
>           xmlns:tools="http://schemas.android.com/tools">
>     <application
>         android:allowBackup="false"
>         tools:replace="android:allowBackup">
> ```
> ⚠️ The wrong fixes are (a) changing your value to match the library — which silently opts your users' tokens into cloud backup — and (b) `tools:node="replace"` on `<application>`, which discards every child element the library contributed, including its provider.

**Placeholders** are substituted by AGP at merge time: `manifestPlaceholders["deepLinkHost"] = "shop.example.com"` in `build.gradle.kts`, `${deepLinkHost}` in the manifest. `${applicationId}` is always available and is why library provider authorities are written `${applicationId}.fileprovider` — two apps built from the same library must not collide on an authority, which is a hard install failure (`INSTALL_FAILED_CONFLICTING_PROVIDER`).

### 5 · Example
```kotlin
// build.gradle.kts — the numbers that end up in <uses-sdk>, plus placeholders.
android {
    namespace = "com.example.shop"       // where relative android:name values resolve
    compileSdk = 37                      // build against the newest API surface
    defaultConfig {
        applicationId = "com.example.shop"
        minSdk = 26                      // install gate
        targetSdk = 36                   // behaviour gate; Play floor since 31 Aug 2026
        manifestPlaceholders["deepLinkHost"] = "shop.example.com"
    }
    buildTypes {
        debug {
            applicationIdSuffix = ".debug"   // so both builds can be installed at once
            manifestPlaceholders["deepLinkHost"] = "staging.example.com"
        }
    }
}
```
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
                     android:maxSdkVersion="28" />
    <uses-permission android:name="android.permission.CAMERA" />
    <!-- Without this, Play delists every device with no camera. -->
    <uses-feature android:name="android.hardware.camera" android:required="false" />

    <application
        android:name=".ShopApplication"
        android:allowBackup="false"
        tools:replace="android:allowBackup"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:networkSecurityConfig="@xml/network_security_config"
        android:localeConfig="@xml/locales_config"
        android:supportsRtl="true"
        android:theme="@style/Theme.Shop">

        <activity android:name=".HomeActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter android:autoVerify="true">
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="https" android:host="${deepLinkHost}" />
            </intent-filter>
        </activity>

        <!-- An SDK's auto-init provider we do not want on the cold-start path. -->
        <provider
            android:name="com.acme.ads.AdsInitProvider"
            android:authorities="${applicationId}.acme-init"
            tools:node="remove" />
    </application>
</manifest>
```

### 6 · ⚠️ Caveats & gotchas
- `allowBackup` defaults to **`true`**. Every app that never thought about it is backing user data to the cloud.
- `tools:node="replace"` on `<application>` silently drops library-contributed children. Prefer the narrowest directive that works.
- Placeholders are not type-checked. A typo yields a literal `${typo}` in the merged manifest and a runtime resolution failure, not a build error.
- Two apps on one device cannot share a provider authority. Hard-coding one in a library breaks any user who installs both your app and your debug build.
- `android:name=".Foo"` resolves against `namespace`, which is decoupled from `applicationId`. Changing `applicationId` per flavour is safe; changing `namespace` is not.
- A library can add a permission you never requested. Users see it on the Play listing and in Settings; only the merged manifest reveals it.
- `targetSdk` 36 turns on edge-to-edge and predictive back, and makes orientation/resize locks advisory on `sw≥600dp` displays. Bumping it is a UI project, not a one-line change.

### 7 · 🧠 Misconceptions
- *"`compileSdk` changes runtime behaviour."* — It only changes which APIs compile. `targetSdk` is the behaviour gate.
- *"Raising `targetSdk` is a version-number change."* — It opts you into every behaviour change between your old and new target simultaneously.
- *"The manifest I wrote is the manifest that ships."* — The merged one ships. Libraries add components, permissions and metadata to it.
- *"`<uses-permission>` and `<uses-feature>` are the same list."* — Permissions gate access; features gate **Play distribution**. Getting `required` wrong removes you from the store for whole device classes.
- *"`largeHeap` gives my app more memory."* — It raises a limit. Real memory comes from the same constrained device, and GC pauses grow with heap size.

### 8 · ✅❌ Pros & cons

| Aspect | Declarative manifest | Cost |
|---|---|---|
| Install-time decisions | Play filtering and permission grants with zero app CPU | Wrong `required` flags silently delist device classes |
| Compatibility | `targetSdk` freezes semantics per app, forever | Every bump is a batch of behaviour changes to test |
| Library ergonomics | Dependencies bring their own components automatically | Your attack surface, permissions and startup cost grow invisibly |
| Conflict handling | Merger fails loudly rather than guessing | `tools:` directives are a second language with sharp edges |
| Build cost | Merging is milliseconds | The merger report is a build artefact nobody reads until an incident |

### 9 · 🎯 When to use / avoid

| Do | Don't |
|---|---|
| `tools:replace="android:allowBackup"` — narrow and explicit | `tools:node="replace"` on `<application>` |
| `tools:node="remove"` on a specific `<meta-data>` to disable one initialiser | `tools:node="removeAll"` on `<provider>`, which strips `FileProvider` too |
| `${applicationId}.authority` for any provider in shared code | A literal authority string in a library |
| `maxSdkVersion` on permissions superseded by newer APIs | Requesting a legacy storage permission unbounded |
| Read `manifest-merger-<variant>-report.txt` when anything is surprising | Guess which manifest won |

### 10 · 🔍 How to observe it
```bash
# What actually shipped, decoded from the binary manifest in the APK/AAB:
# (Android Studio: Build -> Analyze APK -> AndroidManifest.xml)

# The merger's decision log, per variant — every element, and who won:
type app\build\outputs\logs\manifest-merger-release-report.txt

# The final merged XML before packaging:
type app\build\intermediates\merged_manifests\release\AndroidManifest.xml
```
Android Studio's manifest editor has a **Merged Manifest** tab that colour-codes each element by its originating manifest — the fastest way to answer "where did this permission come from".

### 11 · 📚 References
- <https://developer.android.com/guide/topics/manifest/manifest-intro>
- <https://developer.android.com/build/manage-manifests>
- <https://developer.android.com/guide/topics/manifest/uses-sdk-element>
- <https://developer.android.com/guide/topics/manifest/uses-feature-element>
- <https://developer.android.com/google/play/requirements/target-sdk>

---

## Resources

🟢 **Do this:** treat `res/` as a compiled, configuration-indexed database — because that is exactly what `resources.arsc` is.

### 1 · In one line
Resources are rows in a compiled binary table (`resources.arsc`) addressed by build-local 32-bit IDs and selected at read time by a **fixed-precedence** match against the current `Configuration` — which is why IDs are unstable, why a missing default crashes, and why the wrong drawable appears on one device only.

### 2 · The problem it solves
One APK must serve a 4-inch 240 dpi phone in Arabic at night and a 13-inch 640 dpi tablet in Japanese in daylight. Doing that in code means `if` ladders at every call site, evaluated on the main thread, impossible to translate and impossible for tooling to strip.

Externalising it gives four things code cannot: translators work on XML without touching source, Play can split an AAB by density and language so users download only what they need, R8 can delete unreachable entries, and the platform can re-resolve everything when the configuration changes.

### 3 · Why it was designed this way
Lookup happens constantly during inflation and drawing, so the design optimised hard for **read speed and zero parsing at runtime**. Hence: XML is compiled to a binary table at build time; every string lives in one shared pool so repeated strings cost one entry; and resources are addressed by a packed integer rather than a name, so a lookup is an array index rather than a hash of a string.

The price is paid in exactly the places that surprise people. Integer IDs are assigned at link time, so they **change between builds**. And qualifier precedence must be a fixed table rather than "most specific wins", because "most specific" is not well-defined when a device matches `sw600dp` and `night` and `fr` simultaneously.

### 4 · 🏗️ How it works internally
**The table.** AAPT2 compiles each `res/` file to a flat intermediate, then *links* them into `resources.arsc`: one chunk per package containing, per resource type, a type-spec (which configurations exist for each entry) and one type chunk per configuration holding the actual values — plus a global string pool. A resource ID is packed as `0xPPTTEEEE`:

| Field | Width | Meaning |
|---|---|---|
| `PP` | 8 bits | Package: `0x01` = the framework (`android.R`), `0x7f` = your app, other values for shared/overlay packages |
| `TT` | 8 bits | Type index: 1-based index of `string`/`drawable`/`layout`/… **in this build** |
| `EEEE` | 16 bits | Entry index within that type **in this build** |

Both indices are assigned at link time. Add one string and every later entry's ID shifts. **Resource IDs are therefore build-local and must never be persisted** to disk, a database, a server or an analytics event.

**The selection algorithm** (the documented one, in order):

1. Eliminate every candidate whose qualifiers *contradict* the device configuration. (`values-fr` is eliminated on a Japanese device; unqualified `values` never is.)
2. Take the next qualifier from the fixed precedence table.
3. If no surviving candidate uses that qualifier, go to step 2.
4. Otherwise eliminate every candidate that does **not** use it, and go to step 2.

Precedence, highest first: **MCC/MNC → language+script+region → layout direction → smallestWidth → available width → available height → screen size → screen aspect → round → wide colour gamut → HDR → orientation → UI mode → night mode → density → touchscreen → keyboard availability → primary text input → navigation availability → primary non-touch navigation → platform version.**

Density is the exception: it is never eliminated, because a bitmap from any bucket can be scaled. The system picks the closest bucket, preferring to downscale.

> **Worked resolution.** Device: `fr-rCA`, `sw720dp`, landscape, night mode on, `xxhdpi`. Candidates for `@layout/dashboard`: `layout/`, `layout-fr/`, `layout-sw600dp/`, `layout-sw720dp-land/`, `layout-night/`.
>
> 1. Nothing contradicts the config, so all five survive. (`layout-de/` would have been eliminated here.)
> 2. MCC/MNC: no candidate uses it → skip.
> 3. Language: `layout-fr/` uses it → eliminate `layout/`, `layout-sw600dp/`, `layout-sw720dp-land/`, `layout-night/`. **Only `layout-fr/` remains.**
> 4. Done — `layout-fr/dashboard.xml` wins.
>
> This is the result that shocks people: the carefully built `layout-sw720dp-land/` is discarded because **language outranks screen size**, and the French layout is a phone layout. The fix is not reordering folders — precedence is not configurable — it is `layout-fr-sw720dp-land/`, or (far better) not having language-specific layouts at all: put translations in `values-fr/strings.xml` and keep one layout.

Key resource-system rules that govern sizing, assets, themes, and build shrinking:

- **Density and `dp`.** `mdpi` = 160 dpi is the baseline, so `px = dp × (dpi / 160)`: `ldpi` 0.75×, `mdpi` 1×, `hdpi` 1.5×, `xhdpi` 2×, `xxhdpi` 3×, `xxxhdpi` 4×. A 48 dp touch target is 144 px on `xxhdpi`.
- **`sp` vs `dp`.** `sp` is `dp` multiplied by the user's font scale. Since **API 34** that multiplication is **non-linear**: with scaling up to 200%, already-large text scales less than small text, so headings do not overflow while body text still becomes readable. Consequences: `TypedValue.applyDimension(COMPLEX_UNIT_SP, …)` and Compose's `.sp` are correct; hand-rolled `spValue * configuration.fontScale * density` is now **wrong** and produces oversized headings. Use `sp` for text and `dp` for everything else — a `dp`-sized button around `sp`-sized text is the classic clipping bug at 200%.
- **Vector vs bitmap.** `VectorDrawable` stores paths and renders them at draw time (caching into a bitmap internally), so one asset serves every density and shrinks the APK. The cost is path rendering: complex paths, many gradients or large sizes are measurably slow, and Google's guidance is to keep vectors small and simple. Photographs and complex art stay raster — WebP over PNG, one asset per needed bucket.
- **Styles, themes and `?attr/`.** A *style* is a bag of attribute→value pairs applied to one view. A *theme* is a style attached to a `Context`, and `?attr/colorPrimary` is resolved **at read time** by walking the current theme's bag and its parent chain. That late resolution is what makes day/night and dynamic colour work without duplicating layouts — and what makes `?attr/` fail with `IllegalStateException`/`UnsupportedOperationException` when a view is inflated from an `Application` context that has no Material theme. `android:theme` on a view wraps it in a `ContextThemeWrapper` for its subtree.
- **Configuration changes** destroy and recreate the Activity by default so that resource re-resolution happens uniformly. `android:configChanges` suppresses that and hands you `onConfigurationChanged` — but resources have *still* changed, so anything you cached (a resolved colour, a dimension, an inflated drawable) is now stale.
- **Shrinking.** `isShrinkResources = true` (requires `isMinifyEnabled = true`) removes entries R8 proves unreachable. `Resources.getIdentifier()` defeats it completely — the reference is a runtime string, so the shrinker must keep everything. Where dynamic lookup is unavoidable, protect it with `res/raw/keep.xml` (`tools:keep`, `tools:discard`, `tools:shrinkMode="strict"`).

### 5 · Example
```kotlin
// ❌ Three bugs in three lines.
class BadIcons(private val context: Context) {
    fun iconFor(name: String): Int =
        // 1. getIdentifier is a runtime string lookup: slow, and it disables
        //    resource shrinking for the entire app.
        context.resources.getIdentifier(name, "drawable", context.packageName)

    fun remember(id: Int) =
        // 2. R ints are build-local. After the next release this row points
        //    at a random drawable — or at nothing.
        prefs.edit().putInt("last_icon", id).apply()

    fun titleSizePx(sp: Float) =
        // 3. Wrong since API 34: font scaling is non-linear, so this over-scales.
        sp * context.resources.configuration.fontScale * context.resources.displayMetrics.density
}

// ✅ Fixed: exhaustive mapping, semantic persistence, platform conversion.
enum class Category(@DrawableRes val icon: Int, @StringRes val label: Int) {
    GROCERY(R.drawable.ic_grocery, R.string.category_grocery),
    PHARMACY(R.drawable.ic_pharmacy, R.string.category_pharmacy);
}

class Icons(private val context: Context) {
    // R8 sees every reference, so shrinking still works.
    fun iconFor(category: Category): Int = category.icon

    // Persist the semantic key, never the int.
    fun remember(category: Category) =
        prefs.edit().putString("last_category", category.name).apply()

    // Platform conversion honours non-linear scaling on API 34+.
    fun titleSizePx(sp: Float): Float = TypedValue.applyDimension(
        TypedValue.COMPLEX_UNIT_SP, sp, context.resources.displayMetrics,
    )
}

// Theme attributes must be resolved against a themed Context (Activity/View),
// never the Application context.
@ColorInt
fun View.themeColor(@AttrRes attr: Int): Int = TypedValue().let { out ->
    context.theme.resolveAttribute(attr, out, true)
    ContextCompat.getColor(context, out.resourceId)
}
```

### 6 · ⚠️ Caveats & gotchas
- Every qualified resource needs an **unqualified default**, or you get `Resources.NotFoundException` on the first device whose configuration you did not anticipate.
- Qualifiers in a directory name must appear in precedence order (`values-fr-sw600dp-night`, not `values-night-fr`). A wrongly ordered directory is silently ignored — no error, no warning.
- `R` fields are non-final in library modules, so they cannot be used in Java `switch` or annotation arguments. With `nonTransitiveRClass` (default since AGP 8) a module's `R` contains only its **own** resources.
- Caching a resolved colour, dimension or drawable across a configuration change gives you yesterday's theme. Re-read from `Resources` after `onConfigurationChanged`.
- `Resources.getSystem()` carries the *device* configuration: no per-app locale, no app theme, no app density overrides.
- Large `VectorDrawable`s are re-rendered on size change; a full-screen illustration as a vector is measurably slower than a WebP.
- Resource shrinking is not verification. `shrinkMode="strict"` plus a `keep.xml` is required whenever any lookup is dynamic.

### 7 · 🧠 Misconceptions
- *"The most specific folder wins."* — Precedence is a fixed table. Language outranks screen size, which outranks orientation, which outranks density.
- *"`R.id` values are stable."* — They encode a type index and an entry index assigned at link time. Adding one resource shifts them.
- *"`sp` is `dp` times `fontScale`."* — True only below API 34. Since 34 the curve is non-linear by design.
- *"Vectors are always better."* — Better for simple, scalable icons. Worse for complex art and large surfaces, where path rendering costs real frame time.
- *"`android:configChanges` avoids the resource problem."* — It avoids *recreation*. Resources still change, so your cached values are stale and you must handle it yourself.
- *"Resource shrinking removes unused strings."* — Only entries R8 can prove unreachable. One `getIdentifier()` call anywhere disables the proof.

### 8 · ✅❌ Pros & cons

| Aspect | Compiled resource table | Cost |
|---|---|---|
| Lookup | Integer index into a mapped table; no parsing at runtime | IDs are build-local and unusable as durable keys |
| APK size | Shared string pool; AAB splits by density and language | The full table is present in every split; `resources.arsc` can reach several MB |
| Selection | One declarative mechanism for locale, size, density, night mode, RTL | Fixed precedence produces "wrong folder won" bugs that reproduce on one device |
| Tooling | R8 shrinking, translation export, lint | Any dynamic lookup disables shrinking app-wide |
| Theming | `?attr/` resolves late, so day/night and dynamic colour need no duplication | Resolution requires a themed `Context`; the wrong one crashes at inflation |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `values-night`, `?attr/` for theming | Duplicate layouts per theme |
| `values-sw600dp` for genuine layout differences | `values-<lang>` layouts, which are outranked and unmaintainable |
| `dp` for sizes, `sp` for text | `px` anywhere in app code |
| Vector drawables for icons and simple shapes | Vectors for photographs or full-screen art → WebP |
| A `@DrawableRes` mapping or enum | `Resources.getIdentifier()` |
| Compose `WindowSizeClass` / `BoxWithConstraints` for adaptive UI | Layout qualifiers in a Compose-only app — see [05 · Compose UI performance & adaptive](05-compose-ui-performance-and-adaptive.md) |

### 10 · 🔍 How to observe it
```bash
# What resolves right now on this device, for this app:
adb shell dumpsys package com.example.app | findstr /i "resource"

# Force configurations and watch which resource wins:
adb shell cmd uimode night yes
adb shell wm density 480
adb shell settings put system font_scale 2.0
```
**Build → Analyze APK → resources.arsc** shows every entry, its configurations and its size — the fastest way to find the 400 KB of unshrunk drawables. `aapt2 dump resources` prints the same table from the command line. Layout Inspector resolves `?attr/` values live against the running theme.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/resources/providing-resources>
- <https://developer.android.com/training/multiscreen/screendensities>
- <https://developer.android.com/about/versions/14/features#non-linear-font-scaling>
- <https://developer.android.com/develop/ui/views/theming/themes>
- <https://developer.android.com/build/shrink-code>

---

## Localisation & i18n

🟢 **Do this:** `<plurals>`, positional format args, `start`/`end`, and pseudolocales in CI. All four are cheap and all four are usually missing.

### 1 · In one line
Localisation is a resource-selection problem plus a **formatting** problem: getting the right `values-<locale>` is the easy half; plural categories, argument order, bidirectional text and locale-aware number/date formatting are where apps actually break.

### 2 · The problem it solves
English-shaped assumptions are wired into most codebases: two plural forms, left-to-right, `1,234.56`, `MM/DD/YYYY`, and word order that survives concatenation. Every one is wrong somewhere.

Russian has four plural categories keyed on the last digits (`1 файл`, `2 файла`, `5 файлов`, `21 файл`); Arabic has six and is right-to-left; Japanese has one and no spaces between words. `"Deleted " + count + " items"` cannot be translated into any of them, because the translator receives three disconnected fragments in an order that may need to change.

### 3 · Why it was designed this way
Android delegates the linguistics to **CLDR/ICU** rather than inventing rules, because plural categories, date patterns and number formats are data that changes with real-world usage and must be shared across platforms. That is why the plural keys are `zero`/`one`/`two`/`few`/`many`/`other` — CLDR's category names, not counts.

Per-app language (API 33+) was added because the OS-wide locale was the only lever for two decades, and multilingual users genuinely want their banking app in one language and their news app in another. Making it a **platform** setting rather than an in-app one means the setting survives reinstall, is discoverable in system Settings, and is one implementation instead of a thousand.

### 4 · 🏗️ How it works internally
**Directories.** `values-fr`, `values-fr-rCA`, and BCP-47 form `values-b+sr+Latn`, `values-b+zh+Hant+TW` (API 24+, needed for scripts). Since API 24 the user has an ordered `LocaleList`, and resolution walks it in order with CLDR parent fallback (`fr-CA` → `fr` → default) before giving up on the unqualified `values/`.

**Per-app language (API 33+).**

```xml
<!-- res/xml/locales_config.xml -->
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="en" />
    <locale android:name="fr" />
    <locale android:name="ar" />
</locale-config>
<!-- <application android:localeConfig="@xml/locales_config" ...> -->
```
AGP can generate this from your `values-*` directories with `androidResources { generateLocaleConfig = true }`. The platform API is `LocaleManager.setApplicationLocales(LocaleList)`; `AppCompatDelegate.setApplicationLocales(LocaleListCompat)` is the back-compatible entry point that delegates to `LocaleManager` on 33+ and persists the choice itself below that.

**`<plurals>` — why `if (n == 1)` is a bug.**
```xml
<plurals name="unread_messages">
    <item quantity="one">%1$d unread message</item>
    <item quantity="other">%1$d unread messages</item>
</plurals>
```
`resources.getQuantityString(R.plurals.unread_messages, count, count)` — `count` appears **twice**: once to select the CLDR category, once as the format argument. Which categories exist is a property of the *language*, so `values-ru/` supplies `one`/`few`/`many`/`other` and `values-ja/` supplies only `other`. English code branching on `n == 1` hard-codes a two-category world into a six-category problem, and no translator can repair it.

- **Positional arguments.** `"%1$s ordered %2$d items"` lets a translator write `"%2$d articles commandés par %1$s"`. Bare `%s`/`%d` are positional-by-occurrence and cannot be reordered, so translating them either produces nonsense or throws `IllegalFormatConversionException` at runtime. Use `%%` for a literal percent, and never concatenate translated fragments.
- **RTL.** `android:supportsRtl="true"` on `<application>` is the master switch; without it `start`/`end` silently behave as `left`/`right`. Then: `paddingStart`/`paddingEnd`, `layout_marginStart`/`End`, `textAlignment="viewStart"`, `drawableStart`, and `android:autoMirrored="true"` on directional drawables (a back arrow must flip; a checkmark must not). In Compose, `Modifier.padding(start =, end =)` is layout-direction aware while `Modifier.absolutePadding` is not, and `LocalLayoutDirection` exposes the current direction.
- **Pseudolocales.** `en-XA` renders `[Ĥéļļö Ŵöŕļð one two]` — accented, bracketed and roughly 30% longer, which exposes truncation and hard-coded strings in one pass. `ar-XB` renders a fake bidi locale that exposes every hard-coded `left`/`right`. Enable with `buildTypes { debug { isPseudoLocalesEnabled = true } }`, then pick the pseudolocale in Developer options.

**ICU formatting.** `android.icu.*` has been available since API 24 and is what the platform itself uses. Never hand-format:

| Need | Use |
|---|---|
| Currency | `NumberFormat.getCurrencyInstance(locale)` |
| Numbers, percent, compact | `NumberFormat` / `CompactDecimalFormat` |
| Dates and times | `java.time` + `DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM).withLocale(locale)` |
| Relative time ("3 days ago") | `android.icu.text.RelativeDateTimeFormatter` |
| Lists ("A, B and C") | `android.icu.text.ListFormatter` |
| Complex plural/select messages | `android.icu.text.MessageFormat` |

**`Locale.getDefault()` on background threads.** `Locale.getDefault()` returns a **process-wide** default. Under per-app languages, AppCompat updates it as part of activity creation on the main thread — so a background thread, a `Worker`, or a `ContentProvider.onCreate()` running *before* any activity can legitimately observe the system locale rather than the app's. The reliable sources are `LocaleManager.getApplicationLocales()` / `AppCompatDelegate.getApplicationLocales()`, or `context.resources.configuration.locales[0]` from a UI context. Note also that `Locale.getDefault(Locale.Category.FORMAT)` and `Category.DISPLAY` can differ.

### 5 · Example
```kotlin
// ❌ Every line is a different localisation bug.
fun summaryBroken(res: Resources, name: String, count: Int, total: Double): String {
    val items = if (count == 1) "item" else "items"        // 1. binary plural
    val money = "$" + String.format("%.2f", total)         // 2. hard-coded currency + separators
    return "$name ordered $count $items for $money"        // 3. untranslatable concatenation
}

// ✅ Plural via CLDR, positional args, ICU currency, locale from the app config.
// strings.xml:
//   <plurals name="order_summary">
//     <item quantity="one">%1$s ordered %2$d item for %3$s</item>
//     <item quantity="other">%1$s ordered %2$d items for %3$s</item>
//   </plurals>
fun summary(context: Context, name: String, count: Int, total: BigDecimal): String {
    // ❗ Not Locale.getDefault(): under per-app languages this may be the SYSTEM
    //    locale on a background thread. Read it from the (UI) context's config.
    val locale = ConfigurationCompat.getLocales(context.resources.configuration)[0]
        ?: Locale.getDefault()

    val money = NumberFormat.getCurrencyInstance(locale).apply {
        currency = Currency.getInstance("EUR")
    }.format(total)

    return context.resources.getQuantityString(
        R.plurals.order_summary,
        count,              // selects the CLDR category
        name, count, money, // the %1$s, %2$d, %3$s arguments
    )
}

// Per-app language switch — back-compatible, and it persists across restarts.
fun setAppLanguage(tag: String) {
    AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags(tag))
}
```

### 6 · ⚠️ Caveats & gotchas
- `getQuantityString` needs the quantity **and** the format argument. Passing it once compiles and prints a stray count or throws at runtime.
- CLDR `one` is not "exactly 1": in French `0` is `one`; in Russian `21` is `one`. Never reason about the keys as numbers.
- `values-in` (Indonesian), `values-iw` (Hebrew) and `values-ji` (Yiddish) are the legacy ISO codes Android still requires; `id`, `he`, `yi` directories are silently ignored.
- Without `android:supportsRtl="true"`, all your `start`/`end` attributes behave as `left`/`right` and RTL testing shows nothing wrong.
- `String.format()` without an explicit `Locale` uses the default locale — which produces Arabic-Indic digits in `ar` and commas as decimal separators in `de`. That breaks any string later parsed as a number or sent to a server.
- `translatable="false"` on protocol constants, brand names and format patterns saves translators from "translating" your API keys.
- Text expansion is real: German averages 20–35% longer than English, and `en-XA` deliberately overshoots to catch it.

### 7 · 🧠 Misconceptions
- *"Two plural forms is enough with a fallback."* — `other` alone is grammatically wrong in most languages; the fallback produces text a native speaker reads as broken.
- *"RTL is just mirroring the layout."* — Numbers, Latin-script brand names and phone numbers stay LTR inside RTL text; that is bidi, and it needs `BidiFormatter`, not mirroring.
- *"Per-app language is an in-app preference."* — Since API 33 it is a **platform** setting exposed in system Settings, keyed by `locales_config.xml`.
- *"`Locale.getDefault()` is the app's locale."* — It is the process default, which can lag or diverge from the app locale on background threads.
- *"Translators just need the strings."* — They need the plural categories, the argument positions and the context. `<plurals>` and `%1$s` are what make that possible.
- *"Pseudolocales are a novelty."* — `en-XA` and `ar-XB` find truncation and hard-coded strings in minutes, before any translation exists.

### 8 · ✅❌ Pros & cons

| Aspect | Resource-based i18n + ICU | Hand-rolled formatting |
|---|---|---|
| Correctness | CLDR rules for 100+ locales, updated with the platform | Correct for English, wrong nearly everywhere else |
| Translator workflow | XML export/import, positional args, plural categories | Fragments with no context and no reorder capability |
| APK size | AAB language splits ship only the user's locales | Everything ships to everyone |
| Runtime cost | One resource lookup + one ICU format | String concatenation and allocations per call |
| Failure mode | A missing translation falls back to default | Garbled text, wrong separators, or a format exception |
| Testing | Pseudolocales expose problems without translations | Requires real translations before anything is testable |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `<plurals>` + `getQuantityString` | `if (n == 1)` |
| `%1$s` positional args | Bare `%s` or string concatenation |
| `NumberFormat` / `DateTimeFormatter` with an explicit locale | `String.format("%.2f")` and manual currency symbols |
| `start`/`end` + `supportsRtl` + `autoMirrored` | `left`/`right` |
| `AppCompatDelegate.setApplicationLocales` | A custom in-app locale store plus `Configuration` surgery |
| `en-XA` / `ar-XB` in the debug build | Waiting for translations to start testing |
| `BidiFormatter.getInstance().unicodeWrap(name)` around user content in RTL | Assuming mirroring is sufficient |

### 10 · 🔍 How to observe it
```bash
# Switch the whole device:
adb shell am start -a android.settings.LOCALE_SETTINGS

# Per-app locale state (API 33+):
adb shell cmd locale get-app-locales com.example.app
adb shell cmd locale set-app-locales com.example.app --locales fr-FR

# Which locales actually shipped in the APK:
# Build -> Analyze APK -> resources.arsc, group by configuration.
```
Enable `isPseudoLocalesEnabled` in the debug build type and select **Accented English (en-XA)** / **Bidi English (ar-XB)** in Developer options. Android Lint's `MissingTranslation`, `StringFormatMatches`, `RtlHardcoded` and `Untranslatable` checks catch most of this at build time — turn them into errors.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/resources/localization>
- <https://developer.android.com/guide/topics/resources/app-languages>
- <https://developer.android.com/about/versions/13/features/app-languages>
- <https://developer.android.com/guide/topics/resources/string-resource>
- <https://developer.android.com/guide/topics/resources/pseudolocales>

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
    Caller[Launcher / other app / OS event] --> I[Intent]
    I --> R[ComponentResolver in system_server]
    R --> C[Activity / Service / Receiver / Provider]
    C --> L[Framework lifecycle callbacks]
    Cfg[Configuration] --> Res[ResourcesImpl]
    Res --> Entry[Selected resource entry]
```

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `Intent` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) 🟡 | A request is reified as a first-class parcelable object, decoupling the caller from the handler. Not canonical: the object has no `execute()`, and the receiver is chosen by a broker rather than bound at construction. | Command = `Intent` · Invoker = `Context.startActivity`/`sendBroadcast` · Broker = `ActivityTaskManagerService` + `ComponentResolver` · Receiver = the resolved component. The invoker depends on the broker, never on the receiver. |
| `PendingIntent` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) + object-capability 🟡 | A deferred, re-triggerable operation carrying the *creator's* authority to a different process. The capability half is not GoF at all. | Token = `PendingIntent` · Real state = `PendingIntentRecord` owned by `system_server` · Invoker = SystemUI / `AlarmManagerService` / launcher · Receiver = target component. The invoker holds only the token; authority stays with the record. |
| `Activity` lifecycle | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) ✅ | The framework owns the invariant algorithm (`performLaunchActivity` → `attach` → `callActivityOnCreate` → resume) and calls overridable hooks in a fixed order. | Algorithm owner = `ActivityThread` + `Instrumentation` · Hooks = `onCreate`/`onStart`/`onResume`/… · Concrete class = your `Activity`. Dependency points from framework to your subclass, never back. |
| `ContextWrapper` / `ContextThemeWrapper` | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) ✅ | Same interface, wraps a delegate, forwards everything and overrides selected behaviour (theme, resources). | Component = `Context` · ConcreteComponent = `ContextImpl` · Decorator = `ContextWrapper` · ConcreteDecorators = `ContextThemeWrapper`, `Activity`, `Service`, `Application`. Every `Activity` **is** a decorated `ContextImpl`. |
| `ContentResolver` → `ContentProvider` | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) ✅ | A local object with the remote object's interface stands in for a subject in another process — the textbook remote proxy. | Proxy = `ContentResolver` + the `IContentProvider` Binder proxy · RealSubject = your `ContentProvider` · Boundary/permission check = `ContentProvider.Transport`. Callers depend only on the proxy. |
| `Bundle` saved state | [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) ✅ | An opaque externalised snapshot, produced and consumed only by the originator, held by a caretaker that never inspects it. | Originator = `Activity`/`View`/`SavedStateProvider` · Memento = `Bundle` · Caretaker = `ActivityRecord` in `system_server`. `rememberSaveable` is the Compose-level originator. |
| `Instrumentation` | [Factory Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#factory-method) 🟡 | `newActivity`/`newApplication` are overridable creation methods that let a subclass decide what gets instantiated. Approximate: the creator is concrete and the product type is fixed. | Creator = `Instrumentation` · Products = `Activity`, `Application` · Client = `ActivityThread` · Substitute creator = `AndroidJUnitRunner`. This is the seam the whole test stack hangs on. |
| Resource qualifier resolution | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) 🟡 | A family of interchangeable variants selected at runtime by external state. Approximate: the "strategies" are data rows, not objects with a common interface. | Context = `ResourcesImpl` · Strategy family = qualified resource entries in `resources.arsc` · Selector = `Configuration`. |
| `IntentFilter` matching | Specification 🟡 (not GoF) | A composable declarative predicate, evaluated by a separate engine over candidate objects. | Specification = `IntentFilter` (action ∧ categories ∧ data) · Candidate = `Intent` · Evaluator = `ComponentResolver`. |
| `androidx.startup` `Initializer` | **Not** a GoF pattern | It is a topologically ordered dependency graph, not Builder, Factory or Chain of Responsibility. | Node = `Initializer<T>` · Edges = `dependencies()` · Resolver = `AppInitializer` · Eager trigger = `InitializationProvider`. |
| `UriMatcher` | **Not** a GoF pattern | A path-segment trie used as a dispatch table. Calling it Strategy stretches the term past usefulness. | Trie = `UriMatcher` · Key = URI path segments · Value = your integer code. |
| Manifest merger | **Not** Chain of Responsibility | Chain of Responsibility stops at the first handler that accepts. The merger visits **every** document and resolves by declared priority, failing loudly on conflicts. | Documents = variant > main > libraries · Resolver = the merger's priority model · Overrides = `tools:` directives. |
| `Application` | **Not** the Singleton pattern | One instance exists *per process* because the framework creates exactly one — the class has a public constructor and no `getInstance()`. It enforces nothing. | Creator = `Instrumentation.newApplication` · Holder = `LoadedApk`. In a multi-process app there are several instances. |

Full pattern write-ups live in the sibling guide: [Creational](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) · [Structural](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) · [Behavioral](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

---

## 🎤 Senior-level questions

1. **Why does Android require manifest declarations instead of discovering components at runtime?**
   Because every interesting decision happens *before* your code can run. The launcher draws your icon before your process exists; Play filters devices before download; `ActivityTaskManagerService` must decide whether a cross-UID start is legal without executing anything you wrote. `PackageManagerService` parses the manifest at install into `system_server` state and indexes the intent filters, so resolution is an index lookup against data the app cannot alter post-install. Runtime scanning would require forking the process first (which is the thing being authorised) and would let a compromised app change its own contract. The cost is manifest complexity and merger surprises — which is why reviewing the merged manifest is a release gate, not a nicety.

2. **Why are `ContentProvider`s initialised before `Application.onCreate()`?**
   Because a provider is a cross-process entry point: another app can call `ContentResolver.query()` on your authority without ever starting your UI, and your process must be able to answer as soon as it is bound. `ActivityThread.handleBindApplication()` therefore calls `installContentProviders()` before `callApplicationOnCreate()`. Libraries then exploited that ordering as the only guaranteed zero-config init hook, which is how a dependency-list change becomes an unattributable cold-start regression. `androidx.startup` consolidates it into one provider plus an ordered `Initializer` graph — but eager initialisers still run on that same pre-`Application` path.

3. **Why is `PendingIntent` mutability a mandatory choice since API 31 rather than a sensible default?**
   A `PendingIntent` is a capability: whoever holds it can trigger an operation with *your* UID. If the wrapped intent has unset fields, the holder supplies them at send time via `Intent.fillIn()` — so an untrusted process co-authors an operation that runs as you, reaching your non-exported components and honouring your URI grants. That is a confused deputy. The platform could not silently flip the default to immutable without breaking inline-reply notifications, and leaving it implicit had produced a long tail of real vulnerabilities. Forcing an explicit `FLAG_IMMUTABLE`/`FLAG_MUTABLE` converts a silent default into a reviewable decision at every call site.

4. **Production: cold start regressed 180 ms after a dependency bump. No Activity or Application code changed. Diagnose it.**
   Start from the merged manifest, not the source: `Build → Analyze APK → AndroidManifest.xml`, and diff `<provider>` and `<meta-data>` entries against the previous release. A new auto-init `ContentProvider`, or a new eager `androidx.startup` initialiser, runs inside `bindApplication` **before** `Application.onCreate()` — so a Perfetto startup trace shows the extra time inside `bindApplication` with no slice in your own code. Confirm with `adb shell am start -W -S` and Macrobenchmark `StartupTimingMetric`. The fix is `tools:node="remove"` on the offending `<meta-data>` (or the provider) plus explicit lazy initialisation via `AppInitializer.initializeComponent()` at first use — after checking whether the SDK requires eager init, as `WorkManagerInitializer` does.

5. **Production: `TransactionTooLargeException` in `onStop()`, but the only recent change added an extra to a navigation intent. Explain.**
   Binder gives each process roughly a **1 MB** transaction buffer shared by *all* in-flight transactions. When the activity stops, `onSaveInstanceState` parcels view state, fragment state, fragment arguments and intent extras into one transaction to `system_server`. The new extra pushed the aggregate over the limit, so the failure surfaces at the save, far from the line that added the payload — and only on devices where some other transaction happened to be in flight, which is why it looks random. Fix: pass an ID or a `content://` URI and reload from Room; audit `onSaveInstanceState`, fragment `arguments` and `ActivityResult` bundles; enable `StrictMode.VmPolicy.detectAll()` in debug to surface it earlier. Tens of KB is the honest working ceiling.

6. **Production: an implicit intent that opened a partner app for two years now throws `ActivityNotFoundException`, and the partner app is definitely installed. What happened?**
   `targetSdk` reached 30, which enables package-visibility filtering. Your app now sees a filtered package list, so `resolveActivity()` returns null and `startActivity()` throws — with no `SecurityException` anywhere, because filtering returns emptiness rather than errors. Prove it by running `adb shell cmd package query-intent-activities` for the same action: the shell is unfiltered, so results there plus nothing in-app is a definitive diagnosis. Fix with a narrow `<queries>` element (`<package>` for a named partner, `<intent>` for a capability), not `QUERY_ALL_PACKAGES`, which is a Play policy-restricted permission. Lint's `QueryPermissionsNeeded` catches this before release.

7. **Production: the app opens correctly from `adb shell am start -d <url>` but taps in Gmail still show the app chooser. Where is the bug?**
   `am start` bypasses browser link handling, so it proves the intent filter matches and proves nothing about verification. Run `adb shell pm get-app-links --user cur com.example.app`: a numeric state such as `1026` instead of `verified` means Digital Asset Links verification failed. In order of likelihood: the `sha256_cert_fingerprints` in `/.well-known/assetlinks.json` is your local keystore rather than the **Play App Signing** certificate; the file is behind a redirect, a 403 or a WAF; the filter lacks `android:autoVerify` or `CATEGORY_BROWSABLE`; or the host differs (`www.` is a separate entry). Note the propagation delay — on Android 15+ the system re-verifies periodically and a fix can take up to seven days; on Android 14 and below re-verification only happens on install or update, so reinstall to retest.

8. **A `Fragment` leaks its entire view hierarchy after the user navigates away and comes back. Diagnose it precisely.**
   A fragment on the back stack keeps its **instance** while its **view** is destroyed. If observers were registered against `this` (the fragment `LifecycleOwner`) instead of `viewLifecycleOwner`, they are still active, still holding the destroyed view tree, and `onCreateView` on return registers a *second* set — so the leak grows per navigation and emissions duplicate. The second half is the binding: without `_binding = null` in `onDestroyView`, the fragment holds the old view root directly. LeakCanary reports the chain as `Fragment → Binding → View`. Fix: `viewLifecycleOwner.lifecycleScope` + `repeatOnLifecycle(STARTED)` for collection, `viewLifecycleOwner` for `LiveData`, and null the binding in `onDestroyView`.

9. **Why is `android:process` almost never the right answer to "this work keeps getting killed"?**
   A separate process is *more* killable, not less. `ActivityManagerService` assigns `oom_score_adj` from the most important component in each process, and a `:remote` process hosting only a background service ranks below your foreground UI process — so `lmkd` kills it first. It also does not exempt you from any per-app policy: background execution limits, Doze and standby buckets apply to the app, not the process. Meanwhile you pay a second full `Application.onCreate()`, a second copy of every provider, a second DI graph, and IPC for anything previously shared by a field. The legitimate reasons are isolation-shaped: crash containment for native code, a reclaimable memory peak, or `isolatedProcess` for untrusted content. For reliability, use `WorkManager`.

10. **A `layout-sw720dp-land/` file is ignored on a French tablet in landscape. Why, and what is the fix?**
    Resource selection applies a **fixed precedence table**, not "most specific wins". Language ranks above smallest-width and orientation, so as soon as any surviving candidate carries a language qualifier — `layout-fr/` — every candidate without one is eliminated, including the tablet layout. Diagnose by listing all candidate directories for that resource and walking the precedence list top-down. The mechanical fix is `layout-fr-sw720dp-land/`, but the design fix is to stop having language-qualified layouts: put translated text in `values-fr/strings.xml` and keep one layout per size class. Directory order matters too — qualifiers must appear in precedence order or the directory is silently ignored with no warning.

11. **Why does the platform expose `<plurals>` with CLDR category names instead of letting apps branch on the count?**
    Because plural category is a property of the *language*, not of the number, and there is no branch an app author can write that is correct in a language they do not speak. Russian selects `one`/`few`/`many` from the last one and two digits; Arabic uses all six categories including `zero` and `two`; Japanese has only `other`; French treats `0` as `one`. Android delegates to CLDR/ICU so the rules are shared data updated with the platform rather than app logic. Practically: `getQuantityString(id, count, count)` passes `count` twice — once to pick the category, once as the format argument — and each `values-<lang>/` file supplies exactly the categories its language needs.

12. **Why does `targetSdk` gate behaviour instead of the device's API level?**
    So an APK's semantics are frozen at the version it was tested against, forever. If behaviour followed the device, every OS update would break unmaintained apps, and users would blame the OS. Gating on `targetSdk` means an app compiled in 2018 keeps 2018 semantics on Android 17, while a new app opts into current behaviour in one deliberate step. The cost is a compatibility matrix inside the framework and a `targetSdk` bump that opts you into *every* behaviour change at once — at 36 that includes mandatory edge-to-edge, mandatory predictive back (`onBackPressed()` is no longer called), and orientation/resize locks being ignored on `sw≥600dp` displays. It is a UI project, not a version bump. Play now requires API 36+ for new apps and updates.

13. **A context-registered `BroadcastReceiver` started throwing `SecurityException` on `registerReceiver` after a `targetSdk` bump to 34. What changed, and what is the correct fix?**
    Before API 34, a context-registered receiver was implicitly exported, so any app could send it a forged broadcast. At `targetSdk` 34 the platform requires an explicit `RECEIVER_EXPORTED` or `RECEIVER_NOT_EXPORTED` flag for receivers listening to non-system broadcasts, and throws otherwise. The correct fix is `ContextCompat.registerReceiver(context, receiver, filter, ContextCompat.RECEIVER_NOT_EXPORTED)` — `NOT_EXPORTED` unless another app genuinely must deliver to you, in which case the broadcast should also be guarded by a signature permission. Adding `RECEIVER_EXPORTED` to make the exception disappear reinstates exactly the vulnerability the change was introduced to close.

---

## ✅ Best practices checklist

- 🔴 Declare `android:exported` explicitly on every component; default to `false` and add a permission when it must be `true`.
- 🔴 Create every `PendingIntent` with `FLAG_IMMUTABLE`, an explicit component, and a request code unique per logical target.
- 🔴 Never start an `Intent` you received from another app without validating its component; never dereference a caller-supplied file path.
- 🔴 Pass IDs and `content://` URIs through intents and bundles — never bitmaps, lists, or serialised documents.
- 🔴 Share files with `FileProvider` (`exported="false"` + `grantUriPermissions="true"`) and `FLAG_GRANT_READ_URI_PERMISSION`, never `file://`.
- 🔴 Call `startForeground(id, notification, type)` as the first statement of `onStartCommand`, with a declared `foregroundServiceType` and its matching `FOREGROUND_SERVICE_*` permission.
- 🔴 Register runtime receivers with `ContextCompat.registerReceiver` and an explicit `RECEIVER_NOT_EXPORTED`/`RECEIVER_EXPORTED` flag.
- 🔴 Observe with `viewLifecycleOwner` in fragments and clear the binding in `onDestroyView`.
- 🔴 Set `android:allowBackup="false"` or scope it precisely with `dataExtractionRules`; the default is `true`.
- 🔴 Provide an unqualified default for every resource, and write qualifiers in platform precedence order.
- 🔴 Never persist an `R` integer; persist a semantic key and map it in code.
- 🔴 Use `<plurals>` + `getQuantityString`, positional format args (`%1$s`), and an explicit `Locale` in every formatter.
- 🔴 Use `start`/`end` with `android:supportsRtl="true"` and `android:autoMirrored` on directional drawables.
- 🔴 Review the merged manifest and `manifest-merger-<variant>-report.txt` for every release variant.
- 🟠 Keep `Application.onCreate()` to a `getProcessName()` guard plus crash reporting in *every* process; defer everything else past the first frame.
- 🟠 Prefer intent flags at the call site (`CLEAR_TOP or SINGLE_TOP`) over a manifest `launchMode`, which applies to every start forever.
- 🟠 Factor deep-link routing into a `handleIntent()` called from both `onCreate` and `onNewIntent`, and call `setIntent()` in `onNewIntent`.
- 🟠 Ship verified HTTPS App Links with the **Play App Signing** fingerprint; keep custom schemes off anything a third party can trigger.
- 🟠 Declare a narrow `<queries>` block; treat `QUERY_ALL_PACKAGES` as requiring a Play policy justification.
- 🟠 Return `START_NOT_STICKY` unless redelivery is genuinely required, and stop with `stopSelf(startId)`.
- 🟠 Keep `onReceive` under ~10 ms; hand off to `WorkManager`, or `goAsync()` and always `finish()` the `PendingResult`.
- 🟠 Add `android:process` only for crash containment, a reclaimable memory peak, or `isolatedProcess` — never for background reliability.
- 🟠 Mark optional hardware `<uses-feature android:required="false">` so Play does not delist device classes.
- 🟠 Enable `isPseudoLocalesEnabled` in debug and test `en-XA` / `ar-XB` before translations exist.
- 🟠 Turn Lint's `QueryPermissionsNeeded`, `MissingTranslation`, `StringFormatMatches` and `RtlHardcoded` into build errors.

---

**Previous:** [← 05 · Compose UI, Performance & Adaptive Design](05-compose-ui-performance-and-adaptive.md) · **Index:** [README](README.md) · **Next:** [07 · Lifecycle, ViewModel, Navigation & Process Death →](07-lifecycle-viewmodel-navigation.md)
