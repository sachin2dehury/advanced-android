# 14 · Performance, Memory & Leaks

> Performance is not one number. Slow launch, stuttering, unresponsive input, memory loss, battery drain, and download size have different pipelines and evidence. Play Vitals covers several of them; local benchmarks and traces explain causes.

**In this chapter:** [The performance mental model](#the-performance-mental-model) · [App startup](#app-startup) · [Baseline Profiles & Startup Profiles](#baseline-profiles--startup-profiles) · [Jank & the frame pipeline](#jank--the-frame-pipeline) · [Tracing & profiling](#tracing--profiling) · [Benchmarking](#benchmarking) · [Memory model on Android](#memory-model-on-android) · [The low-memory killer](#the-low-memory-killer) · [ART garbage collection](#art-garbage-collection) · [Android 17 Memory Limiter](#android-17-memory-limiter) · [Memory leaks — the catalogue](#memory-leaks--the-catalogue) · [LeakCanary internals](#leakcanary-internals) · [Heap-dump analysis without LeakCanary](#heap-dump-analysis-without-leakcanary) · [Battery & network efficiency](#battery--network-efficiency) · [App size](#app-size) · [A performance workflow](#a-performance-workflow) · [Precise definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Best practices](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine an Android app as a **pop-up retail store inside a busy mall (the device)**. **Cold startup** is opening the store from a locked empty shell: the mall clones a pre-stocked template shop (`Zygote.fork()`), sets up back-office registers (`ContentProviders` and `Application.onCreate()`), unlocks the front doors (`Activity.onCreate()`), flips on the neon open sign (**TTID** — first visible frame), and finally finishes stocking the shelves with today's merchandise (**TTFD** — `reportFullyDrawn()`). **Frame rendering** is serving customers on an assembly line that advances every **8.3 ms to 16.6 ms**: if the cashier (`Main Thread`) or kitchen (`RenderThread` / GPU) stalls on one order, the whole line stutters (**Jank**). **Memory leaks** happen when old seasonal displays (destroyed `Activity` or `Fragment` views) are still chained to a permanent structural pillar (a `GC Root` like a static singleton or `Looper` queue), so the cleanup crew (**ART GC**) cannot haul them away—until the mall security guard (**`lmkd` / Android 17 Memory Limiter**) forcibly evicts the entire store to free space.

| Performance Dimension | Key Metric & Budget | Primary Diagnostic Tool | High-Leverage Fix |
|---|---|---|---|
| **App Startup** | Cold `< 1.5s` ideal (Vitals threshold `≥ 5s`); measure **TTID** & **TTFD** | Perfetto (`bindApplication` + `activityStart`), Macrobenchmark | Defer SDK init via `androidx.startup` / `IdleHandler`; ship Baseline + Startup Profiles |
| **UI Smoothness (Jank)** | `< 16.6 ms` (60 Hz), `< 11.1 ms` (90 Hz), `< 8.3 ms` (120 Hz); Frozen `> 700 ms` | Perfetto Frame Timeline, `JankStats` | Eliminate main-thread I/O & per-frame allocations; pre-warm shaders/views |
| **Memory Footprint & OOM** | Track **PSS** & **Private Dirty** (`dumpsys meminfo`); respect `oom_score_adj` | `dumpsys meminfo`, Android Studio Memory Profiler, `ApplicationExitInfo` | Size `LruCache` from `getMemoryClass()`, evict on `TRIM_MEMORY_UI_HIDDEN` / `BACKGROUND` |
| **Memory Leaks** | **0 retained** destroyed `Activity` / `Fragment` / `View` instances | **LeakCanary** (`WeakReference` + `ReferenceQueue` + **Shark**) | Cut strong-reference chains from GC roots (`viewLifecycleOwner`, clear `_binding`, cancel callbacks) |
| **Battery & App Size** | Partial wake locks `< 2h / 24h`; minimize AAB download size | Battery Historian / Vitals, `bundletool get-size total`, APK Analyzer | Batch network work in WorkManager; enable R8 full mode (`optimization { enable = true }`) |

---

```mermaid
sequenceDiagram
participant Z as Zygote
participant P as App process
participant CP as ContentProviders
participant App as Application
participant Act as Activity
participant F as Display
Z->>P: fork (heap + preloaded classes shared COW)
P->>App: instantiate Application
P->>CP: installContentProviders()
P->>App: Application.onCreate()
App->>Act: performLaunchActivity()
Act->>F: first frame → TTID
Act->>F: reportFullyDrawn() → TTFD
```

```mermaid
flowchart LR
FG["foreground<br/>oom_score_adj 0"] --> VIS["visible<br/>100"] --> PER["perceptible<br/>200"] --> SVC["service<br/>500"] --> HOME["home 600<br/>previous 700"] --> CACHED["cached<br/>900-999"] --> LMKD["lmkd targets the<br/>highest eligible band"]
```

---

## The performance mental model

🟢 **Do this:** pick the user-visible symptom first, then the metric, then the tool. Never the reverse.

### 1 · In one line
Users perceive a small set of outcomes — how long the app takes to appear, whether frames land on time, whether taps respond, what it costs in battery, how big the download is, and whether state survives process death — and field telemetry such as Play Vitals is the scoreboard for several of them at real-device scale.

### 2 · The problem it solves
Before field metrics existed, "is the app fast?" was answered by a developer with a flagship phone, a debug build, and a warm cache. That answer is wrong in three independent ways: debug builds disable several important ART optimisations, flagships hide CPU-bound work, and a warm process skips the entire cold-start path. Teams shipped regressions that only appeared as one-star reviews mentioning "laggy" — with no way to reproduce or quantify them. Vitals replaced argument with a denominator.

### 3 · Why it was designed this way
Google needed a quality signal that (a) could not be gamed by lab conditions, (b) worked across a fragmented device population, and (c) could be attached to Play ranking. That forced a two-tier threshold model: a **global bad-behaviour threshold per daily active user**, which catches app-wide defects, plus a **per-phone-model threshold**, which catches defects that only appear on one OEM's device — a hardware-specific failure mode that breaks every session on a niche phone model would never move a global aggregate rate.

### 4 · 🏗️ How it works internally
Vitals aggregates opt-in telemetry from Play-certified devices, buckets it by app version and phone model, and applies metric-specific denominators and evaluation windows.

| Vitals metric | Threshold | Denominator |
|---|---|---|
| User-perceived crash rate | **1.09 %** | daily active users |
| User-perceived ANR rate | **0.47 %** | daily active users |
| User-perceived crash rate, per device | **8 %** | daily active users **on that phone model** |
| User-perceived ANR rate, per device | **8 %** | daily active users **on that phone model** |
| Excessive partial wake locks | non-exempt locks held **≥ 2 h cumulatively in a 24 h period**, in **> 5 % of sessions over 28 days** | app sessions |
| Excessive cold start | TTID **≥ 5 s** | launches |
| Excessive warm start | TTID **≥ 2 s** | launches |
| Excessive hot start | TTID **≥ 1.5 s** | launches |
| Frozen frames | frame **> 700 ms** | rendered frames |

The five perceived qualities map onto five distinct engineering pipelines, and **each needs a different tool** — this is the single most important structural fact in the chapter:

| What the user feels | Metric | Primary tool |
|---|---|---|
| "It takes forever to open" | TTID / TTFD | Macrobenchmark + Perfetto |
| "Scrolling stutters" | frame duration, frozen frames | JankStats + Perfetto Frame Timeline |
| "It ignored my tap" | input latency, ANR | Perfetto, ANR traces (ch. 15) |
| "It eats my battery" | wake-lock hours, wakeups | Battery Historian, `dumpsys batterystats` |
| "I gave up downloading it" | download size | APK Analyzer, `bundletool get-size` |
| "It lost my place" | process death | `ApplicationExitInfo`, `dumpsys meminfo` |

### 5 · Example
```kotlin
// One session id ties the app's fully-drawn signal to later frame reports.
object PerfSession {
    val id: String = UUID.randomUUID().toString()
}

class PerfReporter(
    // Must enqueue and return immediately; never perform I/O in the frame callback.
    private val sink: (String, Map<String, Any>) -> Unit,
) {

    /** Let the platform compute TTFD from the launch request; emit only correlation data. */
    fun onContentUsable(activity: ComponentActivity) {
        activity.reportFullyDrawn()
        sink("fully_drawn", mapOf("session" to PerfSession.id))
    }

    /** Jank: per-frame in the field, tagged with what the user was doing. */
    fun trackWindow(activity: ComponentActivity): JankStats =
        JankStats.createAndTrack(activity.window) { frameData ->
            if (!frameData.isJank) return@createAndTrack
            // frameData is recycled between frames — copy anything you retain.
            sink(
                "jank",
                mapOf(
                    "session" to PerfSession.id,
                    "ms" to frameData.frameDurationUiNanos / 1_000_000,
                    "state" to frameData.states.associate { it.key to it.value },
                ),
            )
        }
}
```

### 6 · ⚠️ Caveats & gotchas
- Vitals lags by days and only covers opted-in users; it is a regression detector, not a debugger.
- A healthy global rate can still breach the **8 % per-model** threshold on one bad OEM device. Always open the per-device breakdown before declaring victory.
- Averages are useless here. A p50 of 900 ms with a p95 of 4 s is a broken app for one user in twenty.
- Every tool perturbs what it measures. Confirm a surprising result with a second, independent method before acting on it.

### 7 · 🧠 Misconceptions
- *"1.09 % is a share of launches."* No — crash and ANR rates are **per daily active user**, not per session or per launch. The 8 % figures are **per phone model**.
- *"One profiler answers everything."* Startup, frames, memory, power and size require different evidence; a CPU profile cannot tell you why the process was killed.
- *"Fast on my phone means fast."* Your device is the 99th percentile of the distribution you ship to.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Converts "feels slow" into a number with a denominator | Field data arrives days late; useless in a hotfix window |
| Per-model buckets surface OEM-specific defects invisible in aggregate | Only covers opted-in users; small apps see noisy buckets |
| Thresholds are tied to Play visibility, so the business cares | Encourages metric-gaming (see the splash anti-pattern) |
| No app instrumentation or binary-size cost | Aggregate performance metrics rarely contain a causal trace; crash/ANR reports are separate and can include stacks |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Deciding **which** performance problem to fund this quarter | Use Perfetto instead when you already know the screen |
| Detecting a regression after a staged rollout | Use Macrobenchmark in CI instead for pre-merge gating |
| Proving an OEM-specific defect | Use a local device farm instead for reproduction |
| Setting release-gate thresholds | Avoid gating on averages — gate on p95 and per-model |

### 10 · 🔍 How to observe it
- Play Console → **Android vitals**, with per-device and per-version breakdowns; use Play's reporting API or exports if you need warehouse queries.
- Firebase Performance Monitoring or your own sink for pre-release cohorts.
- Locally: `adb shell dumpsys gfxinfo <pkg>` for a frame histogram, `adb shell am start -W` for launch time.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/render>
- <https://developer.android.com/topic/performance/vitals/excessive-wakelock>
- <https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17>
- Play Console Help, "Monitor your app's technical quality with Android vitals" (cited by name).

---

## App startup

🟢 **Do this:** optimise cold start first, then measure warm and hot paths separately rather than assuming the same fix covers them.

### 1 · In one line
A cold start is everything from `ActivityManagerService` asking Zygote to fork, through `ContentProvider` installation and `Application.onCreate`, to the first frame (**TTID**) and finally to the app's own declaration that the screen is usable (**TTFD** via `reportFullyDrawn()`).

### 2 · The problem it solves
Early Android apps did all initialisation in `Application.onCreate` because there was nowhere else to put it, and third-party SDKs standardised on a `ContentProvider` trick to self-initialise without asking the host app to call anything. Both choices are on the launch critical path. A ten-SDK app could easily spend a second in code the app author never wrote and cannot see in a code review. The startup APIs exist to make that cost visible and movable.

### 3 · Why it was designed this way
The constraint is that the system must show *something* immediately, so it presents a starting window/system splash derived from the manifest theme while the process boots. That decouples "the app appears" from "the app works" — and once decoupled, the platform needs two metrics, not one. TTID is measured by the system; TTFD requires an app declaration because only the app knows when content is meaningful.

### 4 · 🏗️ How it works internally

The three launch states:

| State | What already exists | Typical work |
|---|---|---|
| **Cold** | nothing | fork, class load, provider init, `Application.onCreate`, Activity create, first draw |
| **Warm** | process (and often a saved `Bundle`) | Activity recreate + first draw |
| **Hot** | process **and** Activity instance | bring to front, redraw |

The cold-start timeline, in order:

1. **AMS decides a process is needed** and sends a request to the Zygote socket.
2. **Zygote forks.** The child inherits the preloaded framework classes and resources copy-on-write, which is why Android app processes start in tens of milliseconds rather than seconds.
3. **ART initialises**, the app's `ClassLoader` is created, DEX files are mapped (and, if a Baseline Profile applied, the hot code is already AOT-compiled — see the next topic).
4. **`ActivityThread.handleBindApplication`** runs: it instantiates the `Application` subclass, then **installs every manifest `ContentProvider`** and calls each provider's `onCreate`.
5. **`Application.onCreate()`** runs on the main thread — *after* the providers, which is the fact most teams get wrong.
6. **Activity launch:** `onCreate` → view inflation or first Compose composition → `onStart` → `onResume`.
7. **`ViewRootImpl` schedules a traversal**, `Choreographer` runs measure/layout/draw, the frame reaches SurfaceFlinger, and the starting window is swapped out. **That frame is TTID.**
8. **`reportFullyDrawn()`**, if the app calls it, writes a `system_server` log line and a trace marker. **That is TTFD.**

Android vitals flags cold starts ≥ 5 s, warm ≥ 2 s, hot ≥ 1.5 s, using TTID.

> 🌍 **Real-world analogy:** Cold start is like **cloning a pre-warmed food truck (`Zygote.fork()`)** that already has the stove lit and basic ingredients loaded into shared cabinets (copy-on-write framework classes and resources). Before you can serve the first customer, however, every franchisor inspector listed in your permit (`ContentProvider.onCreate()`) insists on inspecting the truck **before** the store manager (`Application.onCreate()`) is even allowed through the door.

**Step-by-Step Dry Run: Cold Start Pipeline (`Zygote fork` → `TTID` → `TTFD`)**

| Stage | Process / Thread | System / Framework Action | Perfetto Slice Name | Common Bottleneck & Trap |
|---|---|---|---|---|
| **1 · Launch Intent** | `system_server` (`ActivityTaskManagerService`) | Validates intent, creates `ActivityRecord`, displays system starting/splash window via WindowManager | `MetricsLogger:launchObserverNotifyIntentStarted` | Custom theme drawables that decode huge bitmaps inside the system window |
| **2 · Process Creation** | `Zygote` → new app PID | `fork()` clones `Zygote` address space (preloaded framework classes + resources shared copy-on-write); starts `ActivityThread.main()` + `Looper.prepareMainLooper()` | `Start proc: com.example.app` | Heavy native `.so` constructors triggered early or SELinux/zygote contention on low-end CPUs |
| **3 · Bind Application & Providers** | App Main Thread (`handleBindApplication`) | Loads APK DEX metadata, instantiates `Application`, then calls `installContentProviders()` → runs **every** manifest `ContentProvider.onCreate()` sequentially | `bindApplication` → `providerInstall` | Third-party SDKs (Firebase, Crashlytics, WorkManager, Ads) secretly running disk I/O inside auto-init `ContentProvider`s *before* `Application.onCreate()` |
| **4 · `Application.onCreate()`** | App Main Thread | Executes app-level initialization logic | `Application.onCreate` | Building the entire DI graph eagerly, synchronous `SharedPreferences` reads, or warming disk caches on main |
| **5 · Activity Lifecycle** | App Main Thread (`performLaunchActivity`) | Instantiates `Activity`, runs `onCreate()` → `setContentView()` / Compose initial composition → `onStart()` → `onResume()` | `activityStart` / `activityResume` | Deep nested View hierarchies, synchronous database queries, or uncompiled JIT execution (missing Baseline Profile) |
| **6 · First Frame (**TTID**)** | App Main Thread → `RenderThread` → `SurfaceFlinger` | `ViewRootImpl.performTraversals()` (measure/layout/draw) → `RenderThread.DrawFrame` → GPU swap; system removes starting window and logs `Displayed` | `Choreographer#doFrame` → `DrawFrame` | Calling `SplashScreen.setKeepOnScreenCondition { true }` for too long directly inflates TTID; skeleton UI completes TTID even if data is still empty |
| **7 · Usable Content (**TTFD**)** | Background Dispatcher → Main Thread | Async cache/network load finishes → list renders real items → app invokes `activity.reportFullyDrawn()` | `reportFullyDrawn() for ...` | Calling `reportFullyDrawn()` inside `onCreate()` before the async feed has actually composed and drawn |

#### 🔬 An illustrative cold-start fix, end to end

**Symptom:** Vitals p50 cold start 2.4 s; target < 1.5 s.

**Step 1 — baseline.** `-W` blocks until the launch completes and prints timings:

```bash
adb shell am start -S -W com.example.delivery/.LauncherActivity
```
```text
Status: ok
LaunchState: COLD
Activity: com.example.delivery/.LauncherActivity
TotalTime: 2381
WaitTime: 2406
```
`TotalTime` is process start → first frame of the launched activity — the number that matters. `WaitTime` adds the system's own bookkeeping. `ThisTime` appears when several activities launch in a chain and covers only the last one.

**Step 2 — Perfetto.** In the trace, find the app's `bindApplication` slice on the main thread and expand it. Three `ContentProvider.onCreate` slices dominate:

| Provider | Duration | What it was doing |
|---|---|---|
| `AnalyticsSdkProvider.onCreate` | 620 ms | opens a Room database, reads cached remote config |
| `LoggingProvider.onCreate` | 190 ms | synchronous `SharedPreferences` read |
| `ImageLoaderProvider.onCreate` | 95 ms | decodes a config bitmap from `assets/` |

`Application.onCreate` itself is 84 ms. **The providers cost 905 ms before the host application's `onCreate()` began.**

**Step 3 — move the work.** Replace the SDK providers with `androidx.startup` in *manual* mode, and schedule non-critical work from an `IdleHandler`. Queue-idle timing is best-effort, so the work must also be safe if it runs earlier or much later than expected.

**Step 4 — re-measure.** `TotalTime: 1187`, Macrobenchmark `timeToInitialDisplayMs` p50 1 195 ms / p90 1 420 ms. TTFD lands at 1 840 ms; the feed render is the next piece of work, but it no longer blocks the launch target.

### 5 · Example
```kotlin
// ❌ Broken: every SDK initialised eagerly, on the main thread, before the first frame.
class EagerDeliveryApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Analytics.initBlocking(this)      // opens a Room DB, reads cached config
        ImageLoader.warmDiskCache(this)   // walks the cache directory
        FeatureFlags.loadFromDisk(this)   // synchronous SharedPreferences read
    }
}

// ✅ Fixed: only what the first frame needs runs now.
class DeliveryApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Timber.plant(if (BuildConfig.DEBUG) Timber.DebugTree() else CrashReportingTree())

        Looper.myQueue().addIdleHandler {
            AppInitializer.getInstance(this)
                .initializeComponent(AnalyticsInitializer::class.java)
            false // one-shot: returning false removes the handler
        }
    }
}

// androidx.startup: declaring dependencies lets the library topologically sort
// initialisers, so you get ordering without a chain of ContentProviders.
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics =
        Analytics.create(context.applicationContext) // cheap; no I/O here

    override fun dependencies(): List<Class<out Initializer<*>>> =
        listOf(LoggingInitializer::class.java)
}
```

```xml
<!-- Opt an initializer out of automatic startup so it can be driven manually.
     The library's own InitializationProvider stays; its meta-data entry is removed. -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="com.example.delivery.AnalyticsInitializer"
        tools:node="remove" />
</provider>
```

```kotlin
// 🔴 The splash-as-loading-screen anti-pattern. This blocks the first app draw,
// increasing TTID while the user keeps looking at the system splash. Use the
// condition only for a short, bounded readiness handoff, never as a loading screen.
class LauncherActivity : ComponentActivity() {
    private val viewModel: LauncherViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        val splash = installSplashScreen() // must run before super.onCreate()
        super.onCreate(savedInstanceState)
        setContent { DeliveryRoot(viewModel) }
        splash.setKeepOnScreenCondition { !viewModel.isReady.value }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- `ContentProvider.onCreate` runs **before** `Application.onCreate`. Code review will not find that cost; a trace will.
- `androidx.startup` still uses one `ContentProvider` (`InitializationProvider`). It removes *N* providers, not all of them.
- `IdleHandler` fires when the queue is idle, which is *usually* just after the first frame but is not a guarantee. If nothing else is posted it can fire earlier than you expect; if the app is busy it can fire much later.
- `reportFullyDrawn()` is idempotent in effect but should be called once, from the point where content is actually rendered — not from `onResume`.
- Legacy `MultiDex.install()` on API < 21 🔵 could add substantial startup cost; it is irrelevant when `minSdk` is 21 or higher.
- Launching the activity from a `Bundle`-restored warm start hides provider cost, so always measure `StartupMode.COLD`.

### 7 · 🧠 Misconceptions
- *"`Application.onCreate` is the start of my app."* It is step 5 of 8. Providers and class loading precede it.
- *"The splash screen makes startup faster."* It makes startup *look* deliberate. `setKeepOnScreenCondition` does not remove work; while true, it prevents the app's first frame and increases TTID.
- *"Lazy DI fixes startup."* Lazy graphs help only if the objects are genuinely not needed for the first frame. A lazily-created object still costs its construction time the moment the first screen touches it.
- *"`am start -W` is enough."* It is one sample on one warm device. Use it to find a problem, Macrobenchmark to prove it.

### 8 · ✅❌ Pros & cons
| Approach | ✅ Benefit | ❌ Cost |
|---|---|---|
| `androidx.startup` | removes *N* providers, gives explicit dependency ordering | one more library; SDKs must expose a non-provider init path |
| `IdleHandler` deferral | zero cost on the critical path | timing is best-effort; work can land during the first scroll |
| Lazy DI (`Provider`/`Lazy`) | construction moves to first use | first use may be inside the first frame, moving the cost, not removing it |
| Background thread init | truly parallel on multi-core | needs thread-safe SDKs; adds contention on low-core devices |
| Splash `setKeepOnScreenCondition` | bridges a short readiness handoff without a visual flash | 🔴 inflates TTID if used as a loading gate |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `androidx.startup` when ≥ 2 libraries ship auto-init providers | With a single provider — the win is not worth the indirection |
| `IdleHandler` for analytics, crash-reporter flush, cache warming | For anything the first screen reads — do it eagerly and make it cheap |
| `reportFullyDrawn()` on the frame where real content appears | Never call it early to improve a dashboard |
| `CompilationMode.None()` benchmarks to see the un-AOT path | Use `Partial(Require)` instead to measure what users get |

### 10 · 🔍 How to observe it
- `adb shell am start -W <pkg>/<activity>` for a quick local number.
- Macrobenchmark `StartupTimingMetric()` for `timeToInitialDisplayMs` / `timeToFullDisplayMs` with variance.
- Perfetto: the **Android App Startups** derived-metric track brackets the whole launch; expand `bindApplication` for provider costs.
- Logcat: `ActivityTaskManager: Displayed com.example/.Main: +1s187ms`.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/launch-time>
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- <https://perfetto.dev/docs/>
- AndroidX `androidx.startup` release notes and the App Startup guide (cited by name).

---

## Baseline Profiles & Startup Profiles

🟢 **Do this:** ship a Baseline Profile for startup plus your two or three hottest journeys, and verify on-device that it actually applied.

### 1 · In one line
A Baseline Profile is a shipped list of classes and methods that guides ART's ahead-of-time compilation — during install when the install flow integrates it, or during later dexopt otherwise. A Startup Profile uses the same rule format at *build* time to decide **DEX layout**.

### 2 · The problem it solves
Without an installed profile, ART's Profile Guided Optimization must learn hot methods from runtime use, so early launches can pay interpretation and JIT warmup. Cloud Profiles aggregate field profiles but need enough data for that app version. Baseline Profiles let developers ship useful profile information from the outset.

### 3 · Why it was designed this way
Android 5 and 6 leaned heavily on ahead-of-time compilation, increasing install time and storage. Android 7 introduced JIT compilation with runtime profiling, and later background dexopt uses that profile to compile hot code. The runtime still lacks app-specific history on a first run; Baseline Profiles supply it. Google's guidance is about a **~30 % improvement in code execution speed on covered paths from first launch**.

### 4 · 🏗️ How it works internally

**Authoring → binary form.** You write (or, preferably, generate) human-readable source rules such as `baseline-prof.txt`:

```text
HSPLcom/example/delivery/feed/FeedViewModel;->loadPage(I)V
Lcom/example/delivery/feed/FeedItem;
```
`H` = hot, `S` = startup, `P` = post-startup; a bare `L…;` line means "include this class".

AGP does **not** ship that text file. R8/D8 compile the rules — rewriting them through the obfuscation map so they match the minified release code — into binary artefacts:

- **APK:** `assets/dexopt/baseline.prof` plus `assets/dexopt/baseline.profm` (the metadata that lets `ProfileInstaller` translate the profile for the device's DEX files).
- **AAB:** `BUNDLE-METADATA/com.android.tools.build.profiles/baseline.prof`; Play uses the bundle metadata when producing installable APK sets.

**Install → compilation.**

| API level | How the profile reaches ART |
|---|---|
| 24–27 | `ProfileInstaller`'s automatic initializer writes the embedded profile into the app's **current** profile on first run; a later background `dexopt` pass compiles it |
| 28+ | package-manager / Play install flows can consume the packaged profile during install-time `dexopt`; installs that do not integrate it rely on `ProfileInstaller` to enqueue later compilation |

**Startup Profiles are a different lever.** The same rule format, but consumed by R8 at build time to order classes within the DEX files so that startup-critical code lands in contiguous pages. Fewer page faults, less I/O, faster class loading — and it needs no runtime support at all. Baseline Profile = *what to AOT-compile*; Startup Profile = *where to put it*.

**Build-variant rules.** Profiles apply to **non-debuggable, release-like** variants. Debug builds disable the optimisations that make a profile meaningful. Since **AGP 8.4**, local installs of non-debuggable builds (Gradle CLI or Studio) also install the profile. Generate with the Baseline Profile plugin's non-minified release-like target; AGP/R8 then rewrites the packaged rules for the optimised release code.

### 5 · Example
```kotlin
// Generation: one journey per @Test, covering startup plus the hot paths.
@RunWith(AndroidJUnit4::class)
class DeliveryBaselineProfile {
    @get:Rule val rule = BaselineProfileRule()

    @Test
    fun startupAndFeedScroll() = rule.collect(packageName = "com.example.delivery") {
        pressHome()
        startActivityAndWait()

        device.wait(Until.hasObject(By.res(packageName, "feed_list")), 10_000)
        val list = requireNotNull(device.findObject(By.res(packageName, "feed_list")))
        list.setGestureMargin(device.displayWidth / 5) // keep flings off the edge gesture zone
        repeat(2) { list.fling(Direction.DOWN) }
        list.fling(Direction.UP)
    }
}

// Proof: A/B the same startup with and without the profile.
@RunWith(AndroidJUnit4::class)
class DeliveryStartupBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun startupNoAot() = measureStartup(CompilationMode.None())

    @Test
    fun startupWithProfile() =
        measureStartup(CompilationMode.Partial(BaselineProfileMode.Require))

    private fun measureStartup(mode: CompilationMode) = rule.measureRepeated(
        packageName = "com.example.delivery",
        metrics = listOf(StartupTimingMetric()),
        compilationMode = mode,
        startupMode = StartupMode.COLD,
        iterations = 10,
        setupBlock = { pressHome() },
    ) {
        startActivityAndWait()
    }
}
```

```kotlin
// Runtime verification, behind a QA/debug flag. This answers "did ART actually use
// it on *this* device?", which is a different question from "did we package it?".
fun logProfileStatus(context: Context) {
    val future = ProfileVerifier.getCompilationStatusAsync()
    future.addListener({
        val status = future.get()
        val result = when (status.profileInstallResultCode) {
            ProfileVerifier.CompilationStatus.RESULT_CODE_COMPILED_WITH_PROFILE ->
                "compiled with profile"
            ProfileVerifier.CompilationStatus.RESULT_CODE_PROFILE_ENQUEUED_FOR_COMPILATION ->
                "profile enqueued; not compiled yet"
            ProfileVerifier.CompilationStatus.RESULT_CODE_COMPILED_WITH_PROFILE_NON_MATCHING ->
                "compiled with a non-matching profile"
            ProfileVerifier.CompilationStatus.RESULT_CODE_ERROR_UNSUPPORTED_API_VERSION ->
                "verification unsupported on this API level"
            else -> "result=${status.profileInstallResultCode}"
        }
        Log.i("Perf", result)
    }, ContextCompat.getMainExecutor(context))
}
```

### 6 · ⚠️ Caveats & gotchas
- A profile generated against an unminified build and applied to a minified one depends on normal AGP/R8 rule rewriting. Use the Baseline Profile plugin rather than copying generated rules around an unsupported toolchain.
- `CompilationMode.Partial(BaselineProfileMode.Require)` **fails the benchmark** if the profile is missing — that is the point. `UseIfAvailable` will quietly measure nothing.
- Profiles go stale. A profile generated three releases ago references methods that no longer exist; the non-matching entries are simply dropped.
- On API 24–27 the profile applies only after a background `dexopt` pass, so the very first run still pays interpretation cost.
- `ProfileVerifier` does not distinguish a Baseline Profile from a Cloud Profile. It supports API 28+ except API 30, where the reference-profile directory has the same permission limitation and verification reports unsupported.
- Emulators can report profile status differently from physical devices. Verify on hardware.
- Over-broad profiles are counterproductive: compiling everything increases install time and storage while diluting DEX-layout locality.

### 7 · 🧠 Misconceptions
- *"Baseline Profiles give a 20–40 % startup win."* They do not carry a blanket startup number. The official figure is **~30 % faster code execution on the covered code paths**; how much of your startup that represents depends entirely on how much of it is your code versus I/O, network, or system work.
- *"We ship `baseline-prof.txt` in the APK."* No — it is compiled to `assets/dexopt/baseline.prof` / `.profm`. Unzipping an APK and not finding the text file proves nothing.
- *"It works in debug builds."* It does not, and AGP 8.4's local-install support explicitly targets **non-debuggable** builds.
- *"Startup Profiles and Baseline Profiles are the same thing."* Same rule syntax, opposite mechanisms: DEX layout at build time versus AOT compilation at install time.
- *"It replaces optimising the code."* It removes interpretation overhead. It cannot remove a synchronous disk read.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| ~30 % faster execution on covered paths; available from first launch when install-time compilation occurs | Adds a benchmark module and a CI job to regenerate profiles |
| No hot-path app logic; install-time integration is automatic on supported flows | `ProfileInstaller` initialization is still needed for older/non-integrated install flows |
| Works for library authors — libraries can ship their own profiles | Silent failure modes: stale rules and missing R8 rewriting produce no error |
| Startup Profile adds a further DEX-layout win at zero runtime cost | Requires release-like variants; unmeasurable in debug |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Any app where startup or first-scroll matters (almost all) | Trivial single-screen apps — the CI cost outweighs the win |
| Journeys that are hot on **first** launch | Rare admin screens — noise in the profile dilutes DEX layout |
| Libraries with heavy init: ship a consumer profile | Don't hand-write rules; generate with `BaselineProfileRule` |
| `Partial(Require)` in benchmarks to prove application | `CompilationMode.Full()` — not what users get, and it inflates results |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package dexopt | grep -A 2 com.example.delivery` — look for `[status=speed-profile]` and a `reason` such as `install-dm` or `bg-dexopt`.
- `ProfileVerifier.getCompilationStatusAsync()` in-app (example above).
- Unzip the APK and check `assets/dexopt/baseline.prof` exists and is non-trivial in size.
- Macrobenchmark A/B: `CompilationMode.None()` versus `Partial(BaselineProfileMode.Require)`.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/baselineprofiles/overview>
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- AndroidX `profileinstaller` and `benchmark` release notes; the "DEX layout optimizations and startup profiles" guide (cited by name).

---

## Jank & the frame pipeline

🟢 **Do this:** budget every frame against the display's refresh period, not against 16.6 ms.

### 1 · In one line
Jank is a frame that misses its presentation deadline anywhere along input → animation → measure/layout/draw → sync → RenderThread → GPU → SurfaceFlinger, and the budget is the vsync period: **16.6 ms at 60 Hz, 11.1 ms at 90 Hz, 8.3 ms at 120 Hz**.

### 2 · The problem it solves
The frame pipeline is a hardware-paced assembly line, and "the UI is slow" is not actionable because the stall can be in any of seven stages, on any of three threads (main, RenderThread, GPU), or in another process entirely (SurfaceFlinger). Frame instrumentation exists to attribute a missed deadline to a stage.

### 3 · Why it was designed this way
Displays refresh on a fixed clock. If the app misses the deadline the compositor has nothing new to show, so it re-shows the previous buffer — the user sees a stutter. `Choreographer` was introduced (Android 4.1, "Project Butter") to align app work to the vsync signal rather than letting it free-run, and triple buffering was added so one late frame does not cascade. The whole design trades a frame of latency for pacing stability.

### 4 · 🏗️ How it works internally

One frame, stage by stage:

| # | Stage | Thread | Typical failure |
|---|---|---|---|
| 1 | Input dispatch | main | a touch handler doing I/O |
| 2 | Animation / `Choreographer` callbacks | main | `ValueAnimator` allocating per tick |
| 3 | Measure & layout (or Compose measure/place) | main | deep hierarchies, `RelativeLayout` double-measure |
| 4 | Draw — recording a display list | main | `onDraw` allocating; `Canvas.clipPath` |
| 5 | Sync & upload | main → RenderThread | large bitmap texture uploads |
| 6 | Render — execute display list | RenderThread | shader compilation on first draw |
| 7 | GPU execution | GPU | overdraw, expensive blends |
| 8 | Composition | SurfaceFlinger | too many layers, buffer stuffing |

`Choreographer` receives a vsync callback and runs, in order, the `CALLBACK_INPUT`, `CALLBACK_ANIMATION`, `CALLBACK_INSETS_ANIMATION`, `CALLBACK_TRAVERSAL` and `CALLBACK_COMMIT` queues. `ViewRootImpl.doTraversal()` is the traversal callback; it performs measure, layout and draw, then hands the recorded display list to the RenderThread.

**Three distinct failures, often conflated:**

| Failure | Definition | Where you see it |
|---|---|---|
| **Missed vsync** | the frame was not ready when the compositor sampled; previous buffer repeats | Frame Timeline: actual frame extends past expected |
| **Long frame** | frame duration exceeds the relevant deadline/budget | `FrameMetrics.TOTAL_DURATION`; JankStats reports according to its heuristic |
| **Frozen frame** | a frame taking **> 700 ms** | Play Vitals frozen-frame rate |
| *(for contrast)* **ANR** | input dispatch not handled within 5 s | ANR trace — see chapter 15 |

A frozen frame is not automatically an ANR: 700 ms is below the usual 5 s input-dispatch timeout, although a sufficiently long main-thread stall can eventually become one.

**Instrumentation layers:**
- `FrameMetrics` (API 24+) — raw per-frame nanosecond breakdown from the platform: `UNKNOWN_DELAY_DURATION`, `INPUT_HANDLING_DURATION`, `ANIMATION_DURATION`, `LAYOUT_MEASURE_DURATION`, `DRAW_DURATION`, `SYNC_DURATION`, `COMMAND_ISSUE_DURATION`, `SWAP_BUFFERS_DURATION`, `TOTAL_DURATION`.
- `JankStats` (`androidx.metrics:metrics-performance`) — wraps `FrameMetrics` on API 24+ and `OnPreDrawListener` below it, adds a jank heuristic **and** a `PerformanceMetricsState` key/value bag so a report says *what the user was doing*.
- **Frame Timeline** in Perfetto (API 31+) — expected versus actual timelines per frame, with jank classification (`AppDeadlineMissed`, `SurfaceFlingerCpuDeadlineMissed`, `BufferStuffing`) that tells you whether the app or the system missed.
- `Choreographer` logs `Skipped 47 frames! The application may be doing too much work on its main thread.` — a symptom, never a diagnosis.

### 5 · Example
```kotlin
class FeedActivity : ComponentActivity() {
    private lateinit var jankStats: JankStats

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_feed)

        jankStats = JankStats.createAndTrack(window) { frameData ->
            if (!frameData.isJank) return@createAndTrack
            val ms = frameData.frameDurationUiNanos / 1_000_000.0
            // Copy out of frameData: the instance is reused for the next frame.
            jankSink.record(ms, frameData.states.associate { it.key to it.value })
        }

        // Tag frames so a field report reads "jank on feed, while refreshing",
        // instead of "jank somewhere".
        PerformanceMetricsState.getHolderForHierarchy(window.decorView)
            .state?.putState("screen", "feed")
    }

    override fun onResume() {
        super.onResume()
        jankStats.isTrackingEnabled = true
    }

    override fun onPause() {
        jankStats.isTrackingEnabled = false
        super.onPause()
    }
}
```

```kotlin
// ❌ Allocating inside onDraw: a Rect and a Paint per frame, at 120 Hz that is
// 240 allocations/second of pure GC pressure on the frame path.
class AllocatingBadgeView(context: Context) : View(context) {
    override fun onDraw(canvas: Canvas) {
        val bounds = Rect(0, 0, width, height)
        val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.RED }
        canvas.drawRect(bounds, paint)
    }
}

// ✅ Hoisted: allocate once, mutate in place. No explicit allocation in onDraw().
class BadgeView(context: Context) : View(context) {
    private val bounds = Rect()
    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.RED }

    override fun onDraw(canvas: Canvas) {
        bounds.set(0, 0, width, height)
        canvas.drawRect(bounds, paint)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Never hard-code 16.6 ms.** On a 120 Hz panel your budget is 8.3 ms, and modern devices switch refresh rate dynamically mid-session.
- `frameData` handed to a `JankStats` listener is reused. Retaining it corrupts later frames.
- JankStats' default heuristic is more tolerant than "one missed vsync" (by default, roughly twice the refresh-period duration). Use Frame Timeline when exact deadline misses matter.
- The listener runs on the main thread on some API levels. Copy only the fields you need and enqueue them to a non-blocking sink; do no I/O or expensive formatting there.
- The *first* frame of a screen is often janky because of shader/pipeline compilation, not your code. Compare steady-state frames.
- `Choreographer`'s "skipped frames" count is computed after the fact and over-reports during process startup and configuration changes.
- Overdraw is a GPU problem: it will not show up as main-thread time. Use the debug GPU overdraw overlay.

### 7 · 🧠 Misconceptions
- *"Jank means the main thread is blocked."* It can equally be the RenderThread (texture upload, shader compile), the GPU (overdraw), or SurfaceFlinger (buffer stuffing).
- *"A frozen frame is an ANR."* No. A frozen frame crosses the rendering threshold; an ANR is raised only when a specific responsiveness deadline is missed.
- *"60 fps is always the target."* Frame deadlines follow the display mode and the rate requested for the content. Read the actual expected timeline rather than hard-coding 16.6 ms.
- *"Compose is janky because recomposition is slow."* Usually the cost is unstable parameters forcing recomposition of subtrees, or work done during composition that belongs in a side effect — see chapters 04 and 05.

### 8 · ✅❌ Pros & cons
| Tool | ✅ Gives you | ❌ Costs |
|---|---|---|
| `FrameMetrics` | exact per-stage nanoseconds, no dependency | API 24+, raw, no UI-state context |
| `JankStats` | jank heuristic + state tags, works in the field | extra library; listener runs per frame |
| Perfetto Frame Timeline | app-versus-system attribution, ground truth | API 31+, requires capturing and reading a trace |
| `gfxinfo` histogram | instant, zero setup | aggregate only; no causality |
| Play Vitals frozen frames | real users, real devices | days of latency, no stack |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `JankStats` for continuous field measurement | Use Perfetto instead once you can reproduce locally |
| Frame Timeline to decide "us or the system?" | Use `FrameMetrics` instead when you need pre-API-31 coverage |
| `gfxinfo` for a 10-second sanity check | Don't use it to compare builds — it has no variance model |
| Macrobenchmark `FrameTimingMetric` in CI | Avoid manual scroll tests as a regression gate |

### 10 · 🔍 How to observe it
- `adb shell dumpsys gfxinfo <pkg> framestats` for the last 120 frames with per-stage columns.
- Perfetto with the `gfx`, `view` and `sched` categories; open the **Expected/Actual Timeline** tracks.
- Developer options → **Profile GPU rendering** (on-screen bars) and **Debug GPU overdraw**.
- Macrobenchmark `FrameTimingMetric()` → `frameDurationCpuMs` p50/p90/p99 and `frameOverrunMs`.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/render>
- <https://developer.android.com/topic/performance/jankstats>
- <https://perfetto.dev/docs/>

---

## Tracing & profiling

🟢 **Do this:** capture a Perfetto system trace first. It is the only tool that shows your app, the system, and the hardware on one timeline.

### 1 · In one line
Perfetto records a system-wide, timestamped trace of scheduling, frames, Binder, GC, CPU frequency and your own named slices, so that "where did the time go?" becomes a question you read off a timeline instead of guessing at.

### 2 · The problem it solves
A profiler that only sees your process cannot explain a stall caused by CPU contention with another app, a Binder call blocking on `system_server`, a thermal frequency drop, or the GPU. Method-level profilers are worse: they add per-call overhead that changes the very timing they report, so a heavily-called cheap method looks expensive.

### 3 · Why it was designed this way
Perfetto is built around a ring-buffer tracing daemon with per-data-source producers, so the cost of recording is a few writes into shared memory rather than a callback per method. Data sources are OS-level probes (ftrace scheduling, `atrace` categories, heap profilers), which is why the trace is system-wide by construction and why overhead stays low enough to capture the jank you are hunting.

### 4 · 🏗️ How it works internally

**Recording.** The Perfetto tracing service manages buffers, `traced_probes` collects kernel ftrace events, and app trace APIs feed named events through Android's tracing bridge. A trace config selects data sources, buffer sizes, and duration:

```bash
adb shell perfetto -o /data/misc/perfetto-traces/feed.pftrace -t 20s \
  sched freq idle am wm gfx view binder_driver hal dalvik input res memory
adb pull /data/misc/perfetto-traces/feed.pftrace
```

**Key tracks to read, in the order you should read them:**

| Track | Answers |
|---|---|
| **Android App Startups** (derived) | where the launch begins and ends |
| Main thread **thread state** | Running / Runnable / Sleeping / **Uninterruptible sleep** — the last often means a kernel I/O wait, not proof of disk I/O |
| **Frame Timeline** (expected vs actual) | which frames missed and whether the app or SurfaceFlinger caused it |
| **Binder transactions** | synchronous IPC stalls; hover to see the server-side slice |
| **CPU frequency / idle** | thermal throttling and little-core scheduling |
| **`dalvik`/ART slices** | GC pauses, class loading, JIT compilation |
| Your **custom slices** | the app-level meaning of everything above |

**Custom instrumentation.** `androidx.tracing` is callable down to its API 14 minimum and safely no-ops before platform tracing support (API 18). Synchronous sections must not span a coroutine suspension, because begin/end must execute on the same thread:

```kotlin
// Safe for non-suspending work.
fun decode(bytes: ByteArray): Feed = trace("Feed.decode") {
    parser.decode(bytes)
}

private val nextTraceCookie = AtomicInteger()

// Async sections can cross suspension and thread hops. Cookies must be unique
// among overlapping sections with the same name.
suspend fun <T> traceSuspend(name: String, block: suspend () -> T): T {
    val cookie = nextTraceCookie.incrementAndGet()
    androidx.tracing.Trace.beginAsyncSection(name, cookie)
    return try {
        block()
    } finally {
        androidx.tracing.Trace.endAsyncSection(name, cookie)
    }
}
```
Slice labels are capped at 127 characters and *must* be constant enough to aggregate — `TraceSectionMetric` matches by name, so `"Feed.load(page=$page)"` produces one metric per page and is useless in CI.

**Android Studio profilers**, and what each is actually for:

| Profiler | Use it for | Reality check |
|---|---|---|
| CPU — **system trace** | same data as Perfetto, in-IDE | preferred default |
| CPU — **sampled** (Java/Kotlin, native) | which methods dominate | statistical; misses short methods |
| CPU — **instrumented** | exact call counts | 🔴 overhead per call inflates small methods; do not read absolute times |
| **Memory** | allocation tracking, heap dumps | see the heap-dump topic below |
| **Power Profiler** | on-device power-rail measurements | it is the *Power* Profiler; the old "Energy Profiler" estimate was removed |
| **Network Inspector** | request/response timeline for supported network stacks | OkHttp `EventListener` gives more granular client timings |

`systrace` 🔵 is the historical predecessor — a Python script wrapping `atrace`. It was removed from platform-tools; every reference to it should be read as "use Perfetto".

### 5 · Example
```kotlin
// Instrument the boundaries you will later assert on in Macrobenchmark.
// Constant labels — TraceSectionMetric("Feed.load") must match exactly.
class FeedRepository(
    private val api: FeedApi,
    private val cache: FeedCache,
) {
    suspend fun load(page: Int): List<FeedItem> = traceSuspend("Feed.load") {
        traceSuspend("Feed.readCache") { cache.read(page) }
            ?: traceSuspend("Feed.network") { api.feed(page) }
                .also { items ->
                    traceSuspend("Feed.writeCache") { cache.write(page, items) }
                }
    }
}

fun prefetchImages(scope: CoroutineScope, urls: List<String>) {
    scope.launch {
        traceSuspend("Feed.prefetch") {
            imageLoader.prefetch(urls)
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Traces are large. A 20 s system trace with `sched` can be hundreds of MB; size the buffer or the start of your trace is overwritten.
- `Trace.beginSection` must be matched by `endSection` **on the same thread**; use `trace { }` only for non-suspending work. Use async sections with a unique cookie and `try`/`finally` across suspension.
- On API 31+, app trace sections are enabled by default when tracing is active unless the manifest explicitly opts out of profileability. On older releases, debuggable/profileable state (or an intentional `forceEnableAppTracing()` call) controls availability.
- Instrumented method tracing can make a 2 ms method report as 20 ms. Never compare instrumented numbers across builds.
- Use physical hardware for performance conclusions; emulator scheduling and frequency tracks describe a virtual environment, not a phone's CPU or thermal behaviour.

### 7 · 🧠 Misconceptions
- *"The method with the highest self-time is the bottleneck."* Only in CPU-bound code. If the main thread is in uninterruptible sleep, the "hot" method is whatever happened to be on the stack during a disk read.
- *"Android Studio has an Energy Profiler."* It has a **Power Profiler**, which reads hardware power rails on supported devices. The older estimate-based Energy Profiler is gone.
- *"Adding trace sections is free."* Each `beginSection` is a write to a kernel file; thousands per frame will show up. Instrument boundaries, not every function.
- *"Systrace and Perfetto are alternatives."* Systrace 🔵 is retired; Perfetto ingests the same `atrace` categories.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-wide causality: app, system, kernel, GPU on one timeline | Steep learning curve; the UI rewards practice |
| Low overhead — safe to leave categories on during real interaction | Trace files are big and awkward to attach to bug reports |
| SQL query engine over the trace enables automated analysis | Some app-level data needs a profileable/debuggable target; hardware conclusions need a physical device |
| Custom slices give app-level semantics to kernel-level data | Poorly chosen labels make traces unaggregatable |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Any "why is this slow?" question with a reproduction | Use Vitals instead when you cannot reproduce it |
| Startup, jank, Binder stalls, thermal, cross-process issues | Use Microbenchmark instead for a pure algorithmic hot spot |
| Sampled CPU profiling to rank methods | 🔺 Instrumented tracing — only for call *counts*, never timings |
| Power Profiler on supported hardware for battery work | Use Battery Historian instead for multi-hour field sessions |

### 10 · 🔍 How to observe it
- `adb shell perfetto …` (above) or the on-device **System Tracing** developer tile; open at `ui.perfetto.dev`.
- Android Studio → Profiler → **Capture System Activities**.
- `androidx.compose.runtime:runtime-tracing` for composable names in Studio system traces. Terminal or Macrobenchmark full composition tracing additionally uses `androidx.tracing:tracing-perfetto` plus its binary artifact and the full-tracing instrumentation flag.
- `simpleperf` for native/C++ hot spots.

### 11 · 📚 References
- <https://perfetto.dev/docs/>
- <https://developer.android.com/topic/performance/vitals/launch-time>
- AndroidX `androidx.tracing` release notes and the Android Studio profiler documentation (cited by name).

---

## Benchmarking

🟢 **Do this:** Microbenchmark for functions, Macrobenchmark for journeys, and gate both in CI or they will rot.

### 1 · In one line
Microbenchmark measures a function in isolation with warmup and controlled device state; Macrobenchmark measures a real user journey on a real device by driving the app through UI Automator and reading metrics out of a Perfetto trace.

### 2 · The problem it solves
Two failure modes made "we measured it" meaningless. Hand-rolled `System.nanoTime()` loops on the JVM measure the JIT's warmup curve, not the code — and on a phone they also measure CPU frequency scaling and thermal state. Meanwhile, function-level numbers say nothing about startup or scrolling, where the cost is class loading, I/O, IPC and frame pacing rather than arithmetic.

### 3 · Why it was designed this way
The two libraries make opposite trade-offs deliberately. Microbenchmark runs *in* the app process, repeats the block thousands of times, discards warmup iterations, and controls or reports device conditions — it is a controlled laboratory. Macrobenchmark runs from a **separate `com.android.test` module**, resets and launches the target as requested by the test, and never links against app code — it is a field simulator. You cannot get both properties in one harness, so AndroidX shipped both.

### 4 · 🏗️ How it works internally

**Microbenchmark (`androidx.benchmark:benchmark-junit4`).** `BenchmarkRule.measureRepeated` runs the block in phases: a warmup phase that continues until timing stabilises (letting the JIT compile the code), then measured phases. It reports distributions and surfaces invalidating conditions such as a debuggable build, emulator, or low battery; do not suppress those diagnostics in CI.

- `runWithTimingDisabled { }` excludes setup from the measurement.
- Dead-code elimination is the classic trap: if nothing consumes the result, R8 and the JIT can delete the work entirely. Assign to a field or return the value.
- `./gradlew lockClocks` (rooted devices) pins CPU frequency; on unrooted devices, **sustained performance mode** plus a cooled device is the best available approximation.

**Macrobenchmark (`androidx.benchmark:benchmark-macro-junit4`).** `MacrobenchmarkRule.measureRepeated` starts a Perfetto trace, runs `setupBlock` (untimed), runs `measureBlock` (timed), stops the trace, and extracts metrics from it:

| Metric | Reports |
|---|---|
| `StartupTimingMetric()` | `timeToInitialDisplayMs`, `timeToFullDisplayMs` |
| `FrameTimingMetric()` | `frameDurationCpuMs` and `frameOverrunMs` at p50/p90/p95/p99 |
| `TraceSectionMetric("Feed.load")` | duration of your own named slices |
| `MemoryUsageMetric(...)` | process memory at sample points |
| `PowerMetric(...)` | power-rail energy on supported hardware |

`CompilationMode` controls how the app is compiled before each run — `None()` (no AOT), `Partial(baselineProfileMode, warmupIterations)`, `Full()`, `DEFAULT`. `StartupMode` controls process state — `COLD` (process killed), `WARM` (process alive, activity recreated), `HOT` (activity alive). The target app must be non-debuggable and `<profileable android:shell="true"/>`; the module wizard adds the tag.

**Why emulator and debug numbers lie:** debug builds disable ART optimisations and add instrumentation; emulators run on a host CPU with a completely different cache hierarchy, no thermal model, and a virtualised GPU. Both can be *faster* than a real mid-range phone, which is worse than being slower — it hides regressions.

### 5 · Example
```kotlin
// Microbenchmark: isolate a pure-ish function.
@RunWith(AndroidJUnit4::class)
class FeedParsingBenchmark {
    @get:Rule val benchmarkRule = BenchmarkRule()

    private val payload: String =
        InstrumentationRegistry.getInstrumentation().context.assets
            .open("feed_500_items.json").bufferedReader().use { it.readText() }

    // Stored, not discarded: prevents the optimiser from deleting the parse.
    @Volatile private var sink: Feed? = null

    @Test
    fun parse500Items() {
        benchmarkRule.measureRepeated {
            sink = Json.decodeFromString<Feed>(payload)
        }
    }
}
```

```kotlin
// Macrobenchmark: measure the journey users actually perform.
@RunWith(AndroidJUnit4::class)
class FeedScrollBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun scrollFeedWithProfile() = rule.measureRepeated(
        packageName = "com.example.delivery",
        metrics = listOf(FrameTimingMetric(), TraceSectionMetric("Feed.load")),
        compilationMode = CompilationMode.Partial(BaselineProfileMode.Require),
        iterations = 10,
        setupBlock = {
            pressHome()
            startActivityAndWait()
        },
    ) {
        val list = requireNotNull(device.findObject(By.res(packageName, "feed_list")))
        list.setGestureMargin(device.displayWidth / 5)
        repeat(3) { list.fling(Direction.DOWN) }
        device.waitForIdle()
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Suppressing benchmark errors (`androidx.benchmark.suppressErrors`) makes the test pass and the number meaningless. If you must suppress for local iteration, never let those runs reach CI.
- `iterations` interacts with variance: 5 iterations on a thermally-throttling device produces a wider spread than the regression you are hunting.
- Macrobenchmark cannot call into your app's code. Everything is driven through UI Automator selectors, so it breaks when a resource id or content description changes.
- Microbenchmark results are per-device. A number from a Pixel is not comparable to one from a mid-range device — CI must pin the device model.
- `MemoryUsageMetric` samples; it does not detect leaks. Use instrumentation leak assertions for that.
- Benchmarks that no one reads become CI latency for nothing. Gate on them or delete them.

### 7 · 🧠 Misconceptions
- *"Benchmarks tell me if my app is fast."* They tell you if it got *slower*. Absolute numbers on a benchmark device are not user experience.
- *"Microbenchmark can measure startup."* It runs inside the already-started process. Use `StartupTimingMetric`.
- *"More iterations always means better data."* More iterations also mean more heat, and a throttled device drifts monotonically slower.
- *"Debug builds are fine for relative comparisons."* Debug ART disables optimisations non-uniformly; a change that helps release code can look neutral or harmful in debug.

### 8 · ✅❌ Pros & cons
| | ✅ Pros | ❌ Cons |
|---|---|---|
| Microbenchmark | precise, low-variance, fast to run | measures a laboratory, not the app; DCE traps |
| Macrobenchmark | measures what users experience, produces traces | slow (minutes), needs a device farm, brittle selectors |
| CI gating | catches regressions pre-merge | needs stable hardware and a variance-aware threshold |
| Baseline files in VCS | regressions become a diff | must be regenerated when hardware changes |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Microbenchmark for parsing, sorting, crypto, diffing | Use Macrobenchmark instead for anything touching UI, IPC or disk |
| Macrobenchmark for startup, scroll, navigation | Use Perfetto instead when you need causality, not a number |
| `StartupMode.COLD` for launch work | Use `WARM`/`HOT` instead for navigation-within-app journeys |
| CI gate on p90 with a tolerance band | Avoid gating on p50 alone — regressions hide in the tail |

### 10 · 🔍 How to observe it
- Studio console output plus the JSON in `build/outputs/connected_android_test_additional_output/`.
- Each Macrobenchmark iteration produces a `.perfetto-trace` — open the slowest one directly.
- Gradle test runs copy artefacts to the host automatically; for direct `am instrument` runs, set the documented `additionalTestOutputDir` argument and pull that directory.
- Plot p50/p90 per commit; alert on a sustained shift, not on a single spike.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- <https://developer.android.com/topic/performance/baselineprofiles/overview>
- AndroidX `benchmark` release notes and the "Benchmark in Continuous Integration" guide (cited by name).

---

## Memory model on Android

🟢 **Do this:** budget in-memory caches as a measured fraction of `ActivityManager.getMemoryClass()`, not a fixed byte count.

### 1 · In one line
An Android process's memory is not one number: it is the ART heap, native heap, graphics buffers, mapped code, thread stacks and shared pages — use **PSS** for fair-share process cost, **USS** for pages freed on death, and **Private Dirty** to find especially actionable private allocations.

### 2 · The problem it solves
Developers reason about "the heap" because that is where their objects live, but the ART heap is frequently the *smallest* contributor to a process that gets killed. A photo app can hold 30 MB of Java objects and 400 MB of graphics buffers. Without a per-category breakdown, memory work is guesswork, and `OutOfMemoryError` is only one of several ways to die.

### 3 · Why it was designed this way
ART and native libraries rely heavily on mmap and demand paging. Clean file-backed pages can be discarded and faulted in again; private dirty anonymous pages can be compressed or swapped, but not simply discarded without preserving their contents. Memory accounting must therefore distinguish shared from private and clean from dirty, while reclamation depends on the owner: GC for unreachable managed objects, explicit lifetime management for native/graphics resources, and kernel paging for mapped files.

### 4 · 🏗️ How it works internally

**The categories, and who owns each:**

| Category | Contents | Freed by |
|---|---|---|
| **Java / ART heap** | managed objects, bounded by the runtime heap limit (`memoryClass` is a sizing hint) | GC, after references drop |
| **Native heap** | `malloc` from NDK, framework natives, some bitmaps | `free`, or the owning Java object's cleanup |
| **Graphics** | GL textures, `SurfaceFlinger` buffers, Vulkan allocations | releasing surfaces/textures |
| **Code** | mapped `.dex`/`.oat`/`.so` — mostly clean, mostly shared | pageable; the kernel evicts under pressure |
| **Stack** | one per thread, ~1 MB reserved each | ending threads |
| **Other/system** | ashmem, Binder buffers, `.art` image | system-managed |

**The ART heap budget.** `ActivityManager.getMemoryClass()` returns an **approximate per-app heap class** in MB, intended for sizing budgets. `Runtime.maxMemory()` is the runtime's byte-level maximum heap value for this process. `getLargeMemoryClass()` reports the corresponding approximate class when the manifest declares `android:largeHeap="true"`.

> 🔺 `largeHeap` is rarely correct. It raises the ART ceiling, not physical RAM or the Android 17 limiter budget. If the app consumes that headroom, its live set, collection work, and system memory pressure grow. Reserve it for measured, genuinely large working sets, not for postponing a leak fix.

**`onTrimMemory` levels on modern Android.** The current app-facing signals are:

| Constant | Value | Meaning |
|---|---:|---|
| `TRIM_MEMORY_UI_HIDDEN` | 20 | the app UI became hidden — release UI-only allocations |
| `TRIM_MEMORY_BACKGROUND` | 40 | the process entered the background/LRU and is eligible for killing |

Since API 34, apps are **not sent** `RUNNING_MODERATE`, `RUNNING_LOW`, `RUNNING_CRITICAL`, `MODERATE`, or `COMPLETE`; those constants were deprecated in API 35. `onLowMemory()` is never called from API 34 and was deprecated in API 35. Handle the two current levels with `>=` comparisons so future higher levels remain compatible.

**Reading `dumpsys meminfo`.** The header rows that matter:

```text
** MEMINFO in pid 12874 [com.example.delivery] **
                   Pss  Private  Private  SwapPss     Rss    Heap    Heap    Heap
                 Total    Dirty    Clean            Total    Size   Alloc    Free
  Native Heap    52104    52012        0     1288   58932   65536   49872   15664
  Dalvik Heap    31880    31724        0      420   34112   49152   28904   20248
  Dalvik Other    9120     8996        0        0   10884
       Stack      1436     1436        0        0    1436
     Graphics   214880   214880        0        0  214880
        .so mmap  18204     2140    12880       64   41220
      TOTAL     341612   313260    13004     1772  372208
```

- **PSS** (Proportional Set Size) — private pages plus a *share* of each shared page. The system's fairest single number for "what this process costs".
- **RSS** — every resident page, shared ones counted in full. Always ≥ PSS; over-attributes framework pages.
- **USS** — all private resident pages (clean and dirty). `dumpsys meminfo` does not label it directly; Private Dirty + Private Clean is the useful resident approximation.
- **Private Dirty** — modified private pages. They are highly actionable, but can still be compressed/swapped to zRAM; they are not identical to USS. In the dump above, `Graphics` at 214 MB dwarfs both heaps, pointing to bitmaps, textures, surfaces, or other graphics buffers rather than necessarily a Java-heap problem.
- **SwapPss** — the process's proportional share of swapped pages, commonly backed by compressed zRAM.

### 5 · Example
```kotlin
class ThumbnailCache(context: Context) {

    private val activityManager = context.getSystemService(ActivityManager::class.java)

    // memoryClass is an approximate heap-class value in MB. A fraction provides a
    // device-relative starting budget; field measurements still decide the fraction.
    private val budgetKb = (activityManager.memoryClass * 1024) / 8

    private val cache = object : LruCache<String, Bitmap>(budgetKb) {
        override fun sizeOf(key: String, value: Bitmap): Int =
            maxOf(1, value.allocationByteCount / 1024)
    }

    fun put(key: String, bitmap: Bitmap) { cache.put(key, bitmap) }
    fun get(key: String): Bitmap? = cache.get(key)

    // Forward the Application/Activity callback to this cache owner.
    fun onTrimMemory(level: Int) {
        when {
            level >= ComponentCallbacks2.TRIM_MEMORY_BACKGROUND -> cache.evictAll()
            level >= ComponentCallbacks2.TRIM_MEMORY_UI_HIDDEN -> cache.trimToSize(budgetKb / 2)
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Bitmap memory has moved between the native and Java heaps across releases. Do not build accounting that assumes either.
- A bitmap's decoded pixel storage is roughly `rowBytes × height` (often `width × height × bytesPerPixel`, but row padding/configuration can differ), independent of the compressed file size. A 4000×3000 `ARGB_8888` image is roughly 48 MB.
- Thread stacks commonly reserve roughly 1 MB of address space each, with implementation-dependent sizing. An unbounded thread pool is a memory bug as well as a scheduling one.
- `Runtime.getRuntime().maxMemory()` reflects the ART ceiling but not native or graphics memory — it cannot predict a Memory Limiter or LMK kill.
- Memory taken by mapped code is largely shared and clean; blaming it wastes a sprint.

### 7 · 🧠 Misconceptions
- *"PSS is my app's memory."* PSS is a fair-share accounting number. For resident pages freed by process death, use USS; Private Dirty is a useful subset, not a synonym.
- *"`largeHeap` fixes OOM."* It raises one ceiling without adding physical memory or limiter budget; consuming the headroom can increase GC and system pressure.
- *"The Java heap is where all memory goes."* In graphics-heavy apps it can be a minority of the process footprint.
- *"`onTrimMemory` still reports foreground pressure."* Not on current Android: the legacy `RUNNING_*` callbacks stopped being delivered from API 34.

### 8 · ✅❌ Pros & cons
| Technique | ✅ Benefit | ❌ Cost |
|---|---|---|
| `LruCache` sized from `memoryClass` | scales across the device population | needs an honest `sizeOf` |
| `onTrimMemory(UI_HIDDEN)` eviction | reclaims UI-only memory while hidden | re-decode cost when the user returns |
| Downsampled decode (`inSampleSize`, Coil/Glide sizing) | order-of-magnitude bitmap reduction | slight quality loss; needs target dimensions |
| `largeHeap` 🔺 | more managed-heap headroom | larger live sets can increase GC and system pressure; easily hides bugs |
| Native allocation for large buffers | bypasses the ART heap cap | still creates system pressure; manual lifetime and native tooling are required |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `memoryClass`-relative budgets for in-memory caches | Avoid fixed MB constants without device-population evidence |
| `dumpsys meminfo` to find *which category* grew | Use a heap dump instead once you know it is the Java heap |
| `largeHeap` for photo/video editors with measured need | Use downsampling and streaming instead in every other case |
| `onTrimMemory` to drop re-creatable caches | Never drop unsaved user data there |

### 10 · 🔍 How to observe it
- `adb shell dumpsys meminfo <pkg>` — the category table above; run it before and after a navigation loop.
- `adb shell dumpsys meminfo <pkg>` across that package's processes; `dumpsys procstats` for time-weighted history.
- Android Studio Profiler → memory track for a live category breakdown.
- Perfetto process-stats data (`linux.process_stats`) for polled process memory alongside frames.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/memory-overview>
- <https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17>
- The "Manage your app's memory" guide and `ActivityManager` reference (cited by name).

---

## The low-memory killer

🟢 **Do this:** treat process death as a normal lifecycle event you must survive, not an error you can prevent.

### 1 · In one line
`lmkd` is a userspace daemon that reacts to kernel memory-pressure signals and chooses victims from the most expendable eligible `oom_score_adj` bands; process restarts therefore require exit-reason evidence, not an assumption that the app crashed.

### 2 · The problem it solves
Android must keep dozens of processes warm so switching apps feels instant, on devices that may have 2 GB of RAM. Something has to decide who dies. Linux's own OOM killer fires only at total exhaustion and picks by heuristic; Android needs to kill *early* and *by app importance* so user-visible processes are protected as long as possible.

### 3 · Why it was designed this way
The original in-kernel LMK driver hooked the slab shrinker and used hard-coded free-memory thresholds. It could not scale with pressure, tuned badly on low-RAM devices, slowed `vmscan`, and every OEM patched it. It was removed from the upstream kernel at 4.12. The userspace `lmkd` replaced it because policy — *which app matters* — is Android-specific knowledge that belongs next to `ActivityManagerService`, not in the kernel. From Android 10, `lmkd` prefers **PSI monitors**, which measure how long tasks are actually stalled on memory, over `vmpressure` events, which produced enough false positives to require filtering.

### 4 · 🏗️ How it works internally

**`oom_score_adj` is the currency.** `ActivityManagerService` recomputes an adjustment score for every process whenever component state changes, and writes it to `/proc/<pid>/oom_score_adj`. Higher score = more expendable. The AOSP landmarks (from `ProcessList`):

| Score | State | Meaning |
|---:|---|---|
| −1000 | native | maximally protected from `lmkd` selection |
| −900 | system | `system_server` |
| −800 / −700 | persistent | persistent apps and their services |
| **0** | **foreground** | the app the user is interacting with |
| **100** | **visible** | visible but not focused (e.g. behind a dialog) |
| **200** | **perceptible** | user is aware of it — foreground service, playing audio |
| 250 | perceptible low | lower-importance perceptible work |
| 300 / 400 | backup / heavy-weight | |
| **500** | **service** | a running background `Service` |
| **600** | **home** | the launcher — kept alive deliberately |
| **700** | **previous** | the app the user was in immediately before |
| 800 | service B | services demoted for being old |
| **900–999** | **cached** | no active components; **empty processes rank within this range**, at the expendable end |

**The kill loop.** `lmkd` subscribes to PSI thresholds (`some`/`full` memory stall over a window). When pressure and the configured reclaim conditions warrant a kill, it selects an eligible process from the highest expendability band. Selection within that band is configuration-dependent: with `ro.lmk.kill_heaviest_task=true`, `lmkd` searches for the heaviest eligible task; otherwise it can take the faster path and choose an eligible task without that search. Thresholds and policy are device-configurable, so do not infer one universal victim algorithm from AOSP defaults.

**Why "my app restarted".** The user leaves your app → your process drops to 700 (previous), then 900+ (cached) once nothing holds it. Memory pressure arrives from whatever they opened next. `lmkd` kills from the most expendable eligible bands first — potentially including yours. When the user comes back, they get a *cold start* and, unless you saved it, no state. A larger process raises system pressure and may be preferred when heaviest-task selection is enabled, but importance remains the primary protection boundary.

**What you actually control:** your process's *size* (reduces the benefit of killing you and delays pressure), and whether state survives death (`SavedStateHandle`, `rememberSaveable`, persisted store).

### 5 · Example
```kotlin
// Field diagnosis: was the last exit a low-memory kill, an ANR, a crash, or the user?
fun describeLastExit(context: Context): String {
    val am = context.getSystemService(ActivityManager::class.java)
    val exit = am.getHistoricalProcessExitReasons(context.packageName, /* pid = */ 0, /* maxNum = */ 5)
        .firstOrNull() ?: return "no recorded exit"

    val reason = when (exit.reason) {
        ApplicationExitInfo.REASON_LOW_MEMORY -> "LMK kill"
        ApplicationExitInfo.REASON_ANR -> "ANR"
        ApplicationExitInfo.REASON_CRASH -> "Java crash"
        ApplicationExitInfo.REASON_CRASH_NATIVE -> "native crash"
        ApplicationExitInfo.REASON_USER_REQUESTED -> "user-requested termination"
        ApplicationExitInfo.REASON_SIGNALED -> "terminated by signal ${exit.status}"
        else -> "other(${exit.reason})"
    }
    // importance is the process importance at kill time — the app-facing view of adj.
    return "$reason importance=${exit.importance} pss=${exit.pss}kB rss=${exit.rss}kB " +
        "desc=${exit.description}"
}
```

```kotlin
// Surviving the kill is the real fix. State that must outlive the process goes to
// SavedStateHandle (small, synchronous) or a real store (large, async).
class FeedViewModel(
    private val savedState: SavedStateHandle,
    private val drafts: DraftStore,
) : ViewModel() {

    // Restored automatically after process death. Saved state shares Binder's finite
    // transaction buffer with other state, so keep it to ids and scroll positions.
    var scrollIndex: Int
        get() = savedState["scrollIndex"] ?: 0
        set(value) { savedState["scrollIndex"] = value }

    // Anything user-authored belongs in durable storage, not in the Bundle.
    fun onDraftChanged(text: String) {
        viewModelScope.launch { drafts.save(text) }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- A foreground service does **not** make you immortal — it moves you to ~200, which is still killable under enough pressure and, on Android 17, still subject to the Memory Limiter.
- Use `REASON_LOW_MEMORY` when the device supports explicit LMK reporting. On devices that do not, an LMK death can fall back to `REASON_SIGNALED` with `status == OsConstants.SIGKILL`; SIGKILL alone is not proof because other system or shell actions can send it.
- OEM "memory managers" add aggressive proprietary killing on top of `lmkd`. Behaviour on some devices will not match AOSP.
- Killing is per **process**, not per Activity. A `:remote` process for heavy work isolates its memory *and* its death.
- Cached processes can be frozen; Android 17's Memory Limiter freezes and maximally reclaims its cached tier. A surviving cached process can therefore resume slowly.

### 7 · 🧠 Misconceptions
- *"It's `oom_adj`."* `oom_adj` is the obsolete kernel interface (−17…15). The current one is **`oom_score_adj`** (−1000…1000), and the AOSP landmarks above are in that scale.
- *"An LMK exit is a Java crash."* It has no Java exception stack; use `ApplicationExitInfo` rather than relying on crash reporting alone.
- *"`lmkd` always kills the biggest process."* It protects by `oom_score_adj` eligibility first. Within an eligible band, selecting the heaviest task is controlled by `ro.lmk.kill_heaviest_task`; it is not a universal tie-break rule.
- *"Handling `onTrimMemory` prevents the kill."* It reduces your footprint, which reduces the chance and the payoff — but a cached process is a target regardless.

### 8 · ✅❌ Pros & cons
| ✅ Pros (of the design) | ❌ Cons |
|---|---|
| User-visible processes receive the strongest protection | Background work can vanish with no notification |
| Warm app switching on modest hardware | Developers must design for process death, not assume it away |
| Policy lives with AMS, so importance is app-aware | OEM customisation makes behaviour device-specific |
| PSI-driven detection reacts to real stalls, not free-page guesses | Requires kernel PSI support; older devices fall back to `vmpressure` |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `ApplicationExitInfo` to classify field restarts | Don't infer kills from crash reports — there is no crash |
| `SavedStateHandle` / `rememberSaveable` for UI state | Avoid static/singleton state as a survival mechanism |
| WorkManager for work that must outlive the process | Avoid raw threads or `GlobalScope` for durable work |
| A separate process for a genuinely huge, isolatable workload | 🔺 Avoid multi-process for ordinary apps: doubled startup, IPC, and no shared statics |

### 10 · 🔍 How to observe it
- `adb shell dumpsys activity oom` — the live LRU list with each process's adj and state.
- `adb shell cat /proc/<pid>/oom_score_adj` for one process.
- `adb logcat -b all -s lmkd` — kill lines naming the process and the score it was killed at.
- `ApplicationExitInfo` in-app (example above); `adb shell dumpsys procstats` for time-weighted history.

### 11 · 📚 References
- <https://source.android.com/docs/core/perf/lmkd>
- <https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17>
- The `ApplicationExitInfo` and `ActivityManager.RunningAppProcessInfo` references (cited by name).

---

## ART garbage collection

🟢 **Do this:** reduce avoidable allocation on hot paths and keep the live set bounded; app code should not try to select or tune ART's collector.

### 1 · In one line
Modern ART uses concurrent, compacting collectors and normally allocates small objects with a pointer bump in a thread-local buffer. App code controls allocation rate and live-set size — not the collector — and no collector can reclaim an object that remains reachable.

### 2 · The problem it solves
Early Dalvik used stop-the-world mark-sweep, while Android 2.3 added mostly concurrent collection; Dalvik still did not compact the application heap. ART's successive collectors reduced pause time and fragmentation further, but concurrent collection still has brief stop-the-world phases and allocation churn can still cause jank.

### 3 · Why it was designed this way
Two constraints pull in opposite directions. Compaction removes fragmentation but moving objects must remain safe while application threads read references. ART collectors use concurrent phases and barriers to keep most work off stop-the-world pauses, while implementation details evolve through Mainline updates. Generational collection adds the observation that most objects die young, so young-generation work can reclaim substantial garbage without scanning the entire heap.

### 4 · 🏗️ How it works internally

**Allocation.** Threads can allocate small objects from a **TLAB** (Thread-Local Allocation Buffer). The fast path is a pointer bump with no shared lock; exhausting the TLAB or allocating a large object takes a slower path. Creation is therefore often cheap, but sustained churn still consumes CPU and increases collection frequency.

**Collector timeline.** ART is delivered as a **Mainline module** (`com.android.art`, with Google-signed builds commonly packaged as `com.google.android.art`), updatable independently of the platform, so the collector on a device depends on its ART module:

| Release | Collector |
|---|---|
| Android 8 | **Concurrent Copying (CC)** becomes the default — region-based, compacting, read-barrier driven |
| Android 10 | CC gains a **generational** mode — young-generation collections do far less work |
| Android 16 QPR2 | **Generational Concurrent Mark-Compact (CMC)** — collection effort focused on newly allocated objects; Google reports lower GC CPU, less jank and better battery |

**Do not claim one universal collector.** Because ART updates through Mainline, two devices on the same platform version can run different collectors. Write code that is insensitive to it.

**What triggers a collection:** allocation pressure against the runtime's heap target, runtime heuristics, an explicit `System.gc()` request, and some debugger/profiler operations. `System.gc()` is only a request; the runtime decides how and when to act on it.

**Reference types, honestly:**

| Type | Cleared when | Correct use |
|---|---|---|
| Strong | never (by definition) | everything, by default |
| `WeakReference` | when the collector determines that the referent is weakly reachable | leak detection and genuine non-owning back-references |
| `SoftReference` | at the collector's discretion in response to memory demand | 🔴 caching — see below |
| `PhantomReference` + `ReferenceQueue` | after the referent becomes phantom reachable (`get()` always returns null) | post-mortem cleanup notification; explicit `close()` remains primary |
| `finalize()` | 🔴 never rely on it | nothing. Deprecated; unbounded delay; resurrects objects; runs on a single finalizer thread that can be starved |

**Why `SoftReference` is the wrong cache.** The collector has no application value, access-recency, or recomputation-cost model. Clearing policy and timing are therefore unsuitable as an application cache budget. A bounded `LruCache` puts eviction policy where that knowledge exists: in your code.

### 5 · Example
```kotlin
// 🔴 Wrong: a soft-reference map has no application-defined budget or eviction order.
private val softCache = HashMap<String, SoftReference<Bitmap>>()

// 🟢 Right: a bounded LruCache. You own the budget and eviction order.
private val lruCache = object : LruCache<String, Bitmap>(budgetKb) {
    override fun sizeOf(key: String, value: Bitmap): Int =
        maxOf(1, value.allocationByteCount / 1024)
}
```

```kotlin
// ❌ Recreates expensive formatting machinery on every bind.
fun bindWithFormatterAllocation(item: FeedItem, holder: FeedViewHolder) {
    val formatter = SimpleDateFormat("HH:mm", Locale.getDefault())
    holder.time.text = formatter.format(Date(item.epochMillis))
}

// ✅ Reuses formatter state on the main thread. Formatting still returns a String,
// so this reduces allocation; it does not make the bind allocation-free.
// Accessed only by the @MainThread bind() below; SimpleDateFormat is not thread-safe.
private val formatter = SimpleDateFormat("HH:mm", Locale.getDefault())
private val scratchDate = Date()

@MainThread
fun bind(item: FeedItem, holder: FeedViewHolder) {
    scratchDate.time = item.epochMillis
    holder.time.text = formatter.format(scratchDate)
}
```

```kotlin
// 🔴 Cannot fix a leak. A leaked object is reachable, so collection cannot reclaim it.
fun tryToFixLeak() {
    System.gc()
}
```

### 6 · ⚠️ Caveats & gotchas
- Concurrent does not mean pause-free. There are still short stop-the-world phases; a heavy allocation storm makes them frequent enough to see.
- Allocation is cheap; *collection* scales with live-set size and survivor count. Long-lived caches make every collection more expensive.
- Large allocations (big bitmaps, big arrays) bypass the TLAB path and can force a collection immediately.
- `WeakHashMap` weakly references **keys**, not values. A value that strongly references its key is never collected — a classic silent leak.
- `finalize()` 🔴 delays reclamation unpredictably and can resurrect objects. Use `try`/`finally`, `use { }`, or an explicit `close()`.
- If GC slices overlap missed frames, correlate them with allocation traces before blaming the collector; draw/bind churn is one common cause.

### 7 · 🧠 Misconceptions
- *"Every Android 17 device uses the same collector."* ART is Mainline-updatable. The safe statement is that modern ART collector generations are concurrent, compacting, and generational; the exact collector depends on the installed ART module.
- *"`System.gc()` frees memory."* It *requests* a collection, and it cannot free anything reachable. If you needed it, you have a reference problem.
- *"`SoftReference` is a memory-friendly cache."* It is a cache with no value model and no policy. `LruCache`.
- *"Nulling a local variable helps."* The JIT already knows the last use. Nulling *fields* on long-lived objects is what matters.
- *"GC pauses cause my jank."* Sometimes — but check first. Allocation churn causes GC; GC does not cause allocation.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| TLAB bump allocation makes the small-object fast path cheap | Cheap allocation encourages churn that is expensive to collect |
| Compaction greatly reduces fragmentation | Moving objects requires barriers and some pause coordination |
| Generational collection cuts routine GC work dramatically | Long-lived caches promote objects and raise the cost of every cycle |
| Mainline delivery ships collector improvements without an OS update | You cannot assume which collector a given device runs |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `LruCache` with a `sizeOf` budget | Avoid `SoftReference`/`WeakReference` maps as caches |
| `WeakReference` for lifecycle-scoped back-references and leak detection | Avoid it as a general "make the leak go away" tool — fix ownership |
| Reuse owned mutable `Rect`/`Paint`/matrix state on frame paths | 🔺 Avoid general object pools — bookkeeping can cost more than TLAB allocation |
| `use { }` / explicit `close()` for native resources | 🔴 Never `finalize()` |
| Allocation tracking to find churn | Never `System.gc()` in production code |

### 10 · 🔍 How to observe it
- Logcat GC lines: `I/art: Background concurrent copying GC freed 32MB AllocSpace bytes … 12.4ms total` — pause time and frequency together tell the story.
- Android Studio Profiler → **Record Java/Kotlin allocations** during the janky interaction; sort by allocation count, not size.
- Perfetto `dalvik` category → GC slices aligned against the Frame Timeline.
- Macrobenchmark `MemoryUsageMetric` to detect a growing steady state across iterations.

### 11 · 📚 References
- <https://android-developers.googleblog.com/2025/09/android-16-qpr2-beta-2-is-here.html>
- <https://developer.android.com/topic/performance/memory-overview>
- The AOSP ART documentation on `source.android.com` (cited by name).

---

## Android 17 Memory Limiter

🟢 **Do this:** instrument `ApplicationExitInfo` for limiter kills **before** Android 17 adoption grows, and match on both reporting shapes.

### 1 · In one line
Android 17 can enforce per-process, RAM-tiered limits with Linux **cgroup v2** (`memory.high` and `memory.swap.max`). Crossing them causes throttling and reclaim; continued allocation can fail and the process may terminate, often without a useful Java stack trace.

### 2 · The problem it solves
One bloated app can degrade the entire device. A process holding a foreground service receives substantially more `lmkd` protection than cached apps; as it hoards RAM, reclaim and kills can fall disproportionately on less important processes. The user sees other apps cold-starting, losing state, plus the CPU and battery cost of constant reclaim. The limiter constrains the process causing that pressure rather than relying only on system-wide victim selection.

### 3 · Why it was designed this way
Per-process enforcement has to happen below the runtime, because the problem is total process memory — native buffers, graphics, WebView — not the ART heap, which already has a ceiling. cgroup v2's `memory.high` is a *soft* limit: crossing it triggers throttling and reclaim rather than an immediate kill, giving a bloated-but-recoverable app a chance to shrink. Limits are tiered by whether the process is showing UI, because a visible process legitimately needs a larger working set than a background one.

### 4 · 🏗️ How it works internally

**Mechanism.** A system service integrates with `ActivityManagerService` to track process state changes and writes cgroup v2 attributes per process:
- `memory.high` — soft limit. Beyond it the kernel evicts file-backed pages and swaps out anonymous memory; the process runs slower.
- `memory.swap.max` — swap ceiling. If the process keeps allocating anonymous memory and cannot reclaim enough, allocations can fail and the process may crash or otherwise terminate.

**Scope.** App processes (UID ≥ 10000) are covered by default; system processes are generally exempt. There is no app-facing exemption API, and preinstalled app processes are not inherently exempt.

**Tiering by process state:**

| Limit tier | Example states |
|---|---|
| Unrestricted | `PERSISTENT`, `PERSISTENT_UI` |
| **Visible** (generous) | `TOP`, `BOUND_TOP`, `IMPORTANT_FOREGROUND`, `TOP_SLEEPING` |
| **Not visible** (restrictive) | `FOREGROUND_SERVICE`, `BOUND_FOREGROUND_SERVICE`, `SERVICE`, `RECEIVER`, `BACKUP`, `HOME`, `LAST_ACTIVITY`, `HEAVY_WEIGHT` |
| **Cached** | `CACHED_ACTIVITY`, `CACHED_RECENT`, `CACHED_EMPTY` — frozen, then maximally reclaimed |

Note that `FOREGROUND_SERVICE` maps to the **not visible** tier: a media or upload service gets the restrictive budget, not the generous one.

- **Configuration.** Limits come from a vendor file, `/vendor/etc/memory-limiter-config.xml`, which declares limit sets selected by the device's total RAM (values in MiB: `memVisible`, `memNotVisible`, `swapVisible`, `swapNotVisible`). If the file is missing or invalid, the limiter is disabled. AOSP guidance to OEMs is roughly ½–⅔ of physical RAM for visible processes and ¼–⅓ for not-visible ones.
- **There is no runtime query API.** As of Android 17 (SDK 37), an app cannot ask what its limit is. You cannot adapt at runtime; you can only stay well under, and detect after the fact.
- **Detecting the exit — two documented shapes, handle both.** Android's release guidance shows `REASON_OTHER` with a description containing **`MemoryLimiter:AnonSwap`**. The API reference also exposes **`REASON_MEMORY_LIMITER`** (value 17). Match both when compiling against API 37.
- **Catching it live.** `ProfilingManager` trigger-based capture with `TRIGGER_TYPE_ANOMALY` can automatically capture a heap dump when the memory limit is reached, which turns an untraceable kill into a heap you can analyse.

### 5 · Example
```kotlin
// Report limiter kills from the field. Both reporting shapes are matched, because
// which one you see depends on the device's platform build.
private fun ApplicationExitInfo.isMemoryLimiterKill(): Boolean {
    val desc = description.orEmpty()
    return (reason == ApplicationExitInfo.REASON_OTHER &&
        desc.contains("MemoryLimiter:AnonSwap")) ||
        (Build.VERSION.SDK_INT >= 37 &&
            reason == ApplicationExitInfo.REASON_MEMORY_LIMITER)
}

fun reportPreviousExit(context: Context, report: (String) -> Unit) {
    val am = context.getSystemService(ActivityManager::class.java)
    am.getHistoricalProcessExitReasons(context.packageName, 0, 10)
        .filter { it.isMemoryLimiterKill() }
        .forEach { exit ->
            // Exit memory and description are useful field evidence; anomaly-triggered
            // profiling can provide a heap dump on supported Android 17 devices.
            report(
                "memory-limiter kill: rss=${exit.rss}kB pss=${exit.pss}kB " +
                    "importance=${exit.importance} desc=${exit.description}",
            )
        }
}
```

> 🟡 *`ApplicationExitInfo.REASON_MEMORY_LIMITER` requires `compileSdk` 37. If you compile against an older SDK, resolve the constant reflectively by name and compare the raw `int` instead.*

```bash
# Reproduce the kill locally instead of waiting for field reports.
adb shell am memory-limiter status                 # current limits + event count
adb shell am memory-limiter manual 12874 256MB     # squeeze one pid
adb shell am memory-limiter ignore 10087           # exempt a uid while A/B testing
adb shell am memory-limiter ignore none            # resume normal enforcement
```

### 6 · ⚠️ Caveats & gotchas
- The limit covers process memory beyond just the ART heap, including native allocations and memory used by graphics/WebView. `Runtime.maxMemory()` is therefore not a query for the limiter budget.
- Crossing `memory.high` does not kill you immediately; it *slows you down* through eviction and swap. A mysterious device-specific slowdown may be limiter throttling, not your code.
- `largeHeap="true"` 🔺 raises the ART heap ceiling but not the limiter budget. If the app uses that extra headroom, it can encounter limiter reclaim or termination before reaching the enlarged ART maximum.
- Limits are per-device and vendor-configured, so the same app can be killed on one 8 GB phone and survive on another.
- Foreground services get the *not-visible* tier. Memory-heavy upload or transcode services therefore need bounded working sets despite their higher `lmkd` importance.
- `am memory-limiter` commands are development controls, not persistent app configuration. A manual PID limit ends with that process; clear ignored UIDs after testing and do not rely on overrides surviving reboot.

### 7 · 🧠 Misconceptions
- *"This is just the low-memory killer with a new name."* No. `lmkd` selects victims by importance under system pressure; the limiter applies reclaim and allocation pressure to a process that exceeds its own configured cgroup budget.
- *"I can query my limit and adapt."* There is no runtime API in Android 17. Design for the budget; do not negotiate with it.
- *"It only affects background apps."* Visible processes get a bigger budget, not an exemption.
- *"We can request an exemption for our app."* There is no allowlist. `am memory-limiter ignore` is a local development tool only.
- *"It will always show up as a normal Crashlytics exception."* It may terminate without a useful Java exception. Record `ApplicationExitInfo`; it is the platform attribution signal.

### 8 · ✅❌ Pros & cons
| ✅ Pros (for the ecosystem) | ❌ Cons (for you) |
|---|---|
| One bad app is constrained before it can monopolise memory | A new failure mode that may lack a useful Java stack trace |
| Fewer cascading LMK kills means better multitasking and warm resumes | Vendor-configured limits fragment behaviour across devices |
| Soft limit gives a throttling window before death | Throttling manifests as unexplained slowness before it manifests as a kill |
| Forces genuine memory discipline (R8, image sizing, leak fixes) | Foreground-service-heavy apps must re-architect their working set |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `ApplicationExitInfo` matching on both shapes | Do not rely on aggregate dashboards as the only attribution source |
| `am memory-limiter manual` in QA to reproduce the ceiling | Avoid inferring the limit from a single device — it is vendor-specific |
| `TRIGGER_TYPE_ANOMALY` profiling to capture a heap at the limit | Avoid periodic heap dumps in production — they freeze the app |
| Downsampled decoding, R8 optimisation, bounded caches | 🔺 Avoid `largeHeap` as a mitigation — it does not raise the limiter budget |

### 10 · 🔍 How to observe it
- `adb shell am memory-limiter status` — `visibleMem`, `notVisibleMem`, swap limits, and the `events` counter (times a process exceeded its limit).
- `ApplicationExitInfo.getDescription()` for `MemoryLimiter:AnonSwap`.
- `adb shell dumpsys meminfo <pkg>` to find which category is driving the total.
- `ProfilingManager` trigger-based capture with `TRIGGER_TYPE_ANOMALY` for an automatic heap dump at the limit.

### 11 · 📚 References
- <https://source.android.com/docs/core/perf/memory-limiter>
- <https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17>
- Android 17 "Behavior changes: all apps — app memory limits" and the `ProfilingManager` trigger-based capture guide (cited by name).

---

## Memory leaks — the catalogue

🟢 **Do this:** learn the reference *shapes* below; almost every Android leak is one of them wearing different class names.

### 1 · In one line
A memory leak on Android is an object that is still strongly reachable from a GC root after its intended lifetime ended — and because Activities, Fragments and Views own enormous graphs, one stale reference typically retains megabytes.

### 2 · The problem it solves
Android's component model creates and destroys UI objects constantly — every rotation, every navigation, every configuration change — while the process lives on. Any long-lived object that captured a short-lived one keeps it, and its whole view tree, alive. Java's own memory model gives no warning: the code is correct, the types check, and the app simply grows until it is killed.

### 3 · Why it was designed this way
The leak-prone patterns are consequences of decisions that were right at the time. Inner classes hold an implicit outer reference so that callbacks can access enclosing state — convenient in 2009, deadly with a 10-second `postDelayed`. `Handler`/`Looper` keeps messages in a process-wide queue so work survives component churn — which means a pending `Message` outlives the Activity that posted it. Fragments have two lifecycles (fragment and view) because a Fragment can outlive its own view on the back stack — a distinction that did not exist until it had to.

### 4 · 🏗️ How it works internally

Every leak has the same anatomy: **GC root → chain of strong references → dead object**. GC roots are static fields, live thread stacks, JNI global references, and objects held by the running system. The catalogue below is organised by which root does the holding.

| # | Leak | Root / holder | Why it retains | Fix |
|---:|---|---|---|---|
| 1 | Non-static inner `Handler` | main thread `MessageQueue` | a pending `Message` holds its `Handler`, which holds the outer Activity | static/top-level handler + `WeakReference`, or `lifecycleScope` |
| 2 | `AsyncTask` 🔴 | worker thread stack | the task outlives the Activity that started it | deprecated — use coroutines |
| 3 | Anonymous listener registered on a singleton | static field | the lambda captures `this` (the Activity/Fragment) | unregister in the mirrored callback, or scope by lifecycle |
| 4 | `static Context` / `static View` | static field | never released for the process lifetime | store `applicationContext`, never a View |
| 5 | Singleton holding an Activity `Context` | static field | classic "pass the context to the manager" | inject `@ApplicationContext` |
| 6 | Unregistered `BroadcastReceiver` / `ContentObserver` / `SensorEventListener` | system service (via Binder) | the framework holds your callback | mirror every `register` with an `unregister` |
| 7 | Fragment observing with `this` instead of `viewLifecycleOwner` | `LiveData` observer or collector coroutine | the observation outlives the *view* and touches the destroyed view tree | `viewLifecycleOwner` for anything touching views |
| 8 | `ViewBinding` field not nulled | Fragment instance | the Fragment survives on the back stack and keeps the whole binding's view tree | null the backing field in `onDestroyView()` |
| 9 | `ComposeView` with a strategy mismatched to its owner | composition + view tree | the default is `DisposeOnDetachedFromWindowOrReleasedFromPool`; Fragment views should follow the view-tree lifecycle | `DisposeOnViewTreeLifecycleDestroyed` |
| 10 | RxJava subscription never disposed | the source (often a singleton) | the observer chain holds downstream references | `CompositeDisposable` cleared in `onDestroy`/`onDestroyView` |
| 11 | `GlobalScope` / a scope you never cancel | coroutine job, continuation, or dispatcher queue | suspended work captures the calling object beyond its lifecycle | `viewModelScope`, `lifecycleScope`, or an owned `CoroutineScope` |
| 12 | `ValueAnimator`/`ObjectAnimator` never cancelled | `Choreographer` callback list | the animator holds its target View | `cancel()` in `onDestroy`/`onDetachedFromWindow` |
| 13 | `WebView` retained after its owner is destroyed | app fields plus WebView/native internals | a long-lived owner keeps the WebView and its required Activity context | remove it from its parent, stop work, call `destroy()`, and drop references; isolate especially heavy WebView flows if measured |
| 14 | `ThreadLocal` on a pooled thread | the live `Thread` object's `ThreadLocalMap` | the pool thread never dies, so the value never clears | `remove()` in `finally` |
| 15 | Framework leaks (`InputMethodManager`, `TextLine`, `AccessibilityManager`) | system-held references | not your bug | mitigate where practical; LeakCanary classifies many known patterns as library leaks |
| 16 | `WeakHashMap` with self-referencing values | the map | values that strongly reference their key make the key permanently reachable | store an id, not the key object |

### 5 · Example
```kotlin
// ❌ Leak #1 + #7 + #8 together — the most common Fragment in the ecosystem.
class BrokenFeedFragment : Fragment(R.layout.fragment_feed) {
    private val handler = Handler(Looper.getMainLooper())
    private val viewModel: FeedViewModel by viewModels()
    private lateinit var binding: FragmentFeedBinding

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        binding = FragmentFeedBinding.bind(view)   // never released

        // The lambda captures `this` (the Fragment) and sits in the main MessageQueue
        // for 30 s. Navigate away inside that window and the whole view tree is retained.
        handler.postDelayed({ binding.list.smoothScrollToPosition(0) }, 30_000)

        // `this` is the *fragment* lifecycle owner: it outlives the view on the back
        // stack, so the observer keeps a destroyed view tree alive.
        viewModel.items.observe(this) { binding.list.adapter = FeedAdapter(it) }
    }
}

// ✅ Fixed — three independent bugs, three independent fixes.
class FixedFeedFragment : Fragment(R.layout.fragment_feed) {
    private val viewModel: FeedViewModel by viewModels()
    private var _binding: FragmentFeedBinding? = null
    private val binding get() = checkNotNull(_binding) { "accessed outside view lifecycle" }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        _binding = FragmentFeedBinding.bind(view)

        // Cancelled automatically at onDestroyView — nothing is left in the queue.
        viewLifecycleOwner.lifecycleScope.launch {
            delay(30_000)
            binding.list.smoothScrollToPosition(0)
        }

        // viewLifecycleOwner: the observer dies with the view, not with the Fragment.
        viewModel.items.observe(viewLifecycleOwner) { binding.list.adapter = FeedAdapter(it) }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null   // drop every view reference the Fragment still holds
    }
}
```

```kotlin
// The default is DisposeOnDetachedFromWindowOrReleasedFromPool. For a ComposeView
// owned by a Fragment view, bind disposal explicitly to that view-tree lifecycle.
fun Fragment.createDefaultStrategyView(): ComposeView =
    ComposeView(requireContext()).apply {
        setContent { FeedScreen() }
    }

// ✅ Dispose when the view-tree lifecycle is destroyed — matches Fragment semantics.
fun Fragment.createLifecycleOwnedComposeView(): ComposeView =
    ComposeView(requireContext()).apply {
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
        setContent { FeedScreen() }
    }
```

```kotlin
// ❌ Leak #14: a pool thread can keep this value for as long as that thread lives.
private val requestContext = ThreadLocal<RequestContext>()

fun handleWithoutCleanup(request: Request) {
    requestContext.set(RequestContext(request))
    process(request)          // the value stays after return; an exception does too
}

// ✅ Always clear in finally.
fun handleSafely(request: Request) {
    requestContext.set(RequestContext(request))
    try {
        process(request)
    } finally {
        requestContext.remove()
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- A leak is not the same as high memory. An app can leak an Activity per rotation and never OOM — until a user rotates forty times.
- `WeakReference` around a leaked object silences the detector without fixing ownership. Ask *who should own this*, not *how do I weaken it*.
- Kotlin lambdas can capture the enclosing instance just like anonymous inner classes when they reference it; syntax does not change ownership.
- `ViewModel` outlives configuration changes by design. Holding a `View` or Activity `Context` there can retain a destroyed UI owner and is structurally wrong.
- Some framework leaks cannot be fixed from app code, only mitigated. Do not spend a week on `InputMethodManager`.
- Leak fixes must be verified with a heap dump. "I removed the reference" is a hypothesis.

### 7 · 🧠 Misconceptions
- *"Leak = memory grows."* Leak = an object is **reachable after its lifetime**. Growth is the eventual symptom, not the definition.
- *"The GC is broken."* The GC is behaving perfectly. It cannot collect what your code still points to.
- *"Static is fine if it's small."* The static field's size is irrelevant; what it *transitively retains* is the leak.
- *"Coroutines can't leak."* Long-lived jobs and scopes can retain captured UI owners just as queued callbacks can.
- *"`viewLifecycleOwner` is a style preference."* It is a correctness requirement for anything that touches views from a Fragment.

### 8 · ✅❌ Pros & cons
| Mitigation | ✅ Benefit | ❌ Cost |
|---|---|---|
| Lifecycle-scoped coroutines | lifecycle cancellation is automatic | blocking/non-cooperative work still needs correct cancellation design |
| Nulling bindings in `onDestroyView` | removes the single most common Fragment leak | boilerplate; easy to forget in new code |
| `@ApplicationContext` injection | structurally impossible to leak an Activity | some APIs genuinely need an Activity/themed context |
| `WeakReference` | breaks the chain immediately | hides the ownership bug; nullable access everywhere |
| Delegate/extension helpers (auto-clearing binding) | one place to get it right | another abstraction for new team members to learn |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `viewLifecycleOwner` for every view-touching observer in a Fragment | Never use `this` there |
| `viewModelScope` / `lifecycleScope` for all UI-driven async work | Never `GlobalScope` |
| `applicationContext` in singletons, repositories, DI modules | Never an Activity `Context` in anything long-lived |
| `WeakReference` for a genuine back-reference (child → parent observer) | Avoid it as a leak patch |
| Auto-clearing binding delegate in a large codebase | Manual nulling is fine in a small one |

### 10 · 🔍 How to observe it
- LeakCanary in debug builds — see the next topic.
- Rotate a screen repeatedly, then use `adb shell dumpsys meminfo <pkg>` and confirm the `Activities:` count returns to its expected baseline.
- `adb shell am dumpheap <pkg> <path>` + Android Studio's **Show activity/fragment leaks** filter.
- `LeakAssertions.assertNoLeaks()` in instrumentation tests for CI enforcement.

### 11 · 📚 References
- <https://square.github.io/leakcanary/fundamentals-how-leakcanary-works/>
- <https://developer.android.com/topic/performance/memory-overview>
- The Fragment `viewLifecycleOwner` guidance and `ViewCompositionStrategy` reference (cited by name).

---

## LeakCanary internals

🟢 **Do this:** `debugImplementation` only — and add instrumentation leak assertions so leaks fail CI instead of a developer's notification shade.

### 1 · In one line
LeakCanary watches objects with a `WeakReference` and `ReferenceQueue`; after a wait and GC re-check, enough retained objects trigger `Debug.dumpHprofData`, and **Shark** computes a prioritised shortest strong-reference path from a GC root.

### 2 · The problem it solves
Before LeakCanary, finding a leak meant capturing an HPROF, converting it, loading it into MAT, and manually hunting a dominator chain — an expert task nobody did routinely. Leaks were therefore found in production, as `OutOfMemoryError` reports with no context. LeakCanary's insight was to make detection *automatic and continuous* in every developer's debug build.

### 3 · Why it was designed this way
The four-stage pipeline exists because each stage is more expensive than the previous one. Weak-reference watching is cheap, so it can run continuously. A wait, GC request, and re-check filter transient retention. Heap dumping freezes the app briefly, so LeakCanary waits for a retained-object threshold. **Shark** is Square's purpose-built HPROF parsing and heap-analysis library.

### 4 · 🏗️ How it works internally

> 🌍 **Real-world analogy:** LeakCanary works like a **hotel coat-check tag with an automatic alarm**. When a guest checks out (`Activity.onDestroy()`), the front desk attaches a fragile paper stub (`KeyedWeakReference`) to their luggage and drops a claim ticket into the return chute (`ReferenceQueue`) *only after* the luggage is actually removed from the building by housekeeping (garbage collection). If 5 seconds pass, housekeeping does a sweep, and the return chute still does not have the ticket, the hotel locks the doors for a moment (`Debug.dumpHprofData`) and uses floor blueprints (**Shark** BFS shortest-path search) to trace the exact rope tying that suitcase to the hotel lobby pillar (`GC Root`).

- **Stage 1 — detecting retained objects.** `AppWatcher` installs lifecycle callbacks and hands objects to `ObjectWatcher` when they should become collectable: destroyed `Activity` instances, destroyed `Fragment` instances, destroyed fragment `View` instances, and cleared `ViewModel` instances. `ObjectWatcher` stores a **`KeyedWeakReference`** (a `WeakReference` with a UUID key and a description) registered against a shared `ReferenceQueue`.
- **Retention check & GC confirmation.** After the default **5-second** watch delay, `ObjectWatcher` checks the queue and marks a referent that has not cleared as **retained**. Before applying the dump threshold, `HeapDumpTrigger` requests a GC and reads the retained count again, dropping objects that cleared on that retry. Retention is evidence that an object may be leaking, not proof by itself.
- **Stage 2 — dumping the heap.** LeakCanary waits for the retained count to cross a threshold — **5 objects while the app is visible, 1 while it is not** — then calls `Debug.dumpHprofData(path)`. This freezes the app briefly; that is why the threshold exists. Backgrounding the app drops the threshold to 1 and triggers a dump within seconds.
- **Stage 3 — analysing.** **Shark** parses the `.hprof`, locates watched referents, and computes a prioritised shortest strong-reference path from a GC root to each retained object. Known library and framework leaks are matched against reference patterns and reported separately from application leaks.
- **Stage 4 — categorising.** Each trace gets a **signature** so that four retained objects caused by one bug are reported as one leak. Every node is labelled:

| Label | Meaning |
|---|---|
| `Leaking: YES` | an inspector has lifecycle evidence (`Activity#mDestroyed == true`, destroyed fragment view, …) |
| `Leaking: NO` | expected to be alive (e.g. `Application`) |
| `Leaking: UNKNOWN` | LeakCanary cannot decide |
| `~~~` under a reference | a reference LeakCanary marks as suspect; the set of suspect references contributes to the leak signature |
| `Retaining X MB` | heap reachable **only** through this object |

**Step-by-Step Dry Run: LeakCanary `WeakReference` + `ReferenceQueue` → Shark Shortest-Path Trace**

| Step | Component | `watchedObjects: Map<String, KeyedWeakReference>` | `ReferenceQueue` State | Action & Verdict |
|---|---|---|---|---|
| **1 · `FeedActivity.onDestroy()` finishes** | `ActivityWatcher` → `ObjectWatcher` |Inserts `uuid-1 -> KeyedWeakReference(referent=FeedActivity@4a2, key="uuid-1", queue=refQueue)` | Empty `[]` | Schedules a check on background executor in **5 000 ms**. |
| **2 · Healthy case: GC collects `FeedActivity@4a2`** | ART Garbage Collector | `referent` cleared to `null` by ART; `uuid-1` still in map briefly | `[ KeyedWeakReference(key="uuid-1") ]` | `removeWeaklyReachableObjects()` polls `refQueue`, removes `"uuid-1"` from `watchedObjects`. **No leak.** |
| **3 · Leaky case: `t + 5 000 ms` check runs** | `ObjectWatcher` | `uuid-1` still present (`referent != null` because `MessageQueue` holds a lambda referencing it) | Empty `[]` (ART could not enqueue `KeyedWeakReference`) | Marks `uuid-1` as **retained** (`retainedObjectCount = 1`). |
| **4 · GC confirmation & threshold check** | `HeapDumpTrigger` | `retainedObjectCount` reaches **5** (visible) or **1** (backgrounded) | Still empty `[]` after explicit `GcTrigger.runGc()` + 100 ms wait | Invokes `Debug.dumpHprofData(heapDumpFile)` to snapshot the heap without OOM-crashing the app. |
| **5 · HPROF Graph Search** | **Shark** (`HeapAnalyzer`) | Locates all `KeyedWeakReference` instances in `.hprof` whose `referent != null` | N/A (offline file parse) | Runs prioritised Breadth-First Search (BFS) from `GcRoot`s (`StaticField`, `ThreadObject`, `JavaFrame`) to `FeedActivity@4a2`. |
| **6 · Inspector Annotation & Signature** | `AndroidObjectInspectors` | Inspects each node along the shortest path: `Application` (`Leaking: NO`), `FeedFragment` (`Leaking: YES`), `FeedActivity` (`Leaking: YES`) | N/A | Underlines suspect transitions (`~~~`) between the last `Leaking: NO/UNKNOWN` node and the first `Leaking: YES` node; hashes suspect edges into the leak signature. |

#### 🔬 Reading a leak trace

Condensed illustrative trace (compiler-generated names vary):

```text
====================================
HEAP ANALYSIS RESULT
====================================
1 APPLICATION LEAKS

┬───
│ GC Root: main-thread runtime state
│
├─ android.os.MessageQueue instance
│    MessageQueue#mMessages
├─ android.os.Message instance
│    Message#callback                        ← a pending Runnable, not yet dispatched
├─ com.example.feed.FeedFragment$onViewCreated$1 instance
│    ↓ FeedFragment$onViewCreated$1#this$0   ← the lambda captured its Fragment
├─ com.example.feed.FeedFragment instance
│    ↓ FeedFragment#_binding                 ← binding was not cleared
├─ com.example.feed.FragmentFeedBinding instance
│    ↓ FragmentFeedBinding#rootView
├─ androidx.recyclerview.widget.RecyclerView instance
│    ↓ View#mContext
╰─→ com.example.feed.FeedActivity instance
      Leaking: YES (Activity#mDestroyed is true)
      Retaining 2.4 MB in 3,842 objects
====================================
```

Node by node:

1. **GC root: main-thread runtime state.** The condensed trace starts at the live main queue; a real trace includes the concrete root path chosen by Shark.
2. **A `Message` is still queued** with a `callback`. Something called `postDelayed` and the delay has not expired.
3. **The lambda captured `this$0`** — the `FeedFragment`. Kotlin lambdas capture the enclosing instance just like anonymous inner classes.
4. **The Fragment still holds `_binding`.** The binding reaches the old root view, whose `mContext` is the destroyed Activity.
5. **`FeedActivity` is `Leaking: YES`** — `mDestroyed` is true, yet it is strongly reachable.
6. **2.4 MB retained:** the Activity's view tree and objects exclusively dominated by this chain.

Both ownership mistakes matter: cancel the queued callback with the view lifecycle and clear the binding in `onDestroyView()`.

### 5 · Example
```kotlin
// build.gradle.kts — debug only. Shipping LeakCanary would include heap-dump,
// analysis, and diagnostic UI code that does not belong in production.
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:<version>")
    androidTestImplementation("com.squareup.leakcanary:leakcanary-android-instrumentation:<version>")
}
```

```kotlin
// Watch objects LeakCanary does not know about: presenters, custom scopes,
// detached views, or anything with a manual lifecycle. In LeakCanary 2.14+,
// expectWeaklyReachable() replaces the deprecated watch() name.
class CheckoutPresenter(private val view: CheckoutView) {
    fun detach() {
        AppWatcher.objectWatcher.expectWeaklyReachable(
            this,
            "CheckoutPresenter was detached",
        )
    }
}
```

```kotlin
// CI enforcement: a leak fails the build instead of pinging one developer.
@RunWith(AndroidJUnit4::class)
class CheckoutFlowTest {
    // Runs after each passing test; fails it if anything was retained.
    @get:Rule val leakRule = DetectLeaksAfterTestSuccess()

    @Test
    fun completesCheckoutWithoutLeaking() {
        launchActivity<CheckoutActivity>().use {
            onView(withId(R.id.pay)).perform(click())
        }
        // The ActivityScenario is closed, so the Activity is now expected to be gone.
        LeakAssertions.assertNoLeaks(tag = "after payment confirmation")
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Heap dumping freezes the app for a visible moment on a large heap. That is expected, and it is the reason for the retained-object threshold.
- `Leaking: UNKNOWN` on every node usually means the object has no lifecycle LeakCanary understands — call `expectWeaklyReachable()` at the lifecycle boundary and, when necessary, add a custom `ObjectInspector`.
- Library leaks are reported separately and are usually not yours to fix, but they still consume memory. Read them; do not chase them.
- LeakCanary detects **Java-heap** leaks only. Native, graphics and file-descriptor leaks are invisible to it.
- A leak reproduced only under Espresso may be an Espresso artefact. Confirm manually.
- `expectWeaklyReachable()` is the stable 2.14 replacement for deprecated `watch()`. LeakCanary 3.x prereleases reshape extension APIs, so follow the migration guide for the version you adopt.
- 🔴 Never `implementation` — only `debugImplementation`. Shipping it is a privacy and performance liability.

### 7 · 🧠 Misconceptions
- *"`ObjectWatcher` is the GoF Observer pattern."* It is not. Nothing notifies it of a state change; it holds a weak reference and polls a `ReferenceQueue` for reachability. That is a reachability probe, not an event subscription.
- *"The `~~~` line is where I fix the bug."* It is where LeakCanary's heuristic sees the boundary between alive and dead. The *cause* is usually further up the chain.
- *"No LeakCanary notification means no leaks."* It watches four object types by default. Custom-lifecycle Java/Kotlin owners need explicit watching, while native-resource leaks need native/FD tooling.
- *"Surviving the GC check proves a leak."* It proves **retention** at that moment. Lifecycle evidence and the heap path determine whether that retention is actually erroneous.
- *"The retained size is the leak's cost."* Retained size is what is freed if this one object goes; overlapping leaks share retained subgraphs.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Zero-configuration detection of the four most common leak types | Debug-only, so it never sees production-only paths |
| Prioritised shortest-path leak trace makes ownership actionable | Heap dump pauses the app noticeably |
| Signature grouping collapses many retentions into one bug | Java heap only — no native, graphics or FD leaks |
| Instrumentation module makes leaks a CI failure | Adds test flakiness if the app has known library leaks |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Always, in every debug build | 🔴 Never in release |
| `expectWeaklyReachable` for custom-lifecycle objects | Use Studio's heap dump instead for one-off investigations |
| `DetectLeaksAfterTestSuccess` on core navigation flows | Avoid it on every test — dump cost dominates the suite |
| Reading library-leak reports for context | Don't file bugs against the framework without a reproduction |

### 10 · 🔍 How to observe it
- Logcat tag `LeakCanary` — the full analysis result is printed, not just shown in the notification.
- The LeakCanary launcher icon: history of leaks grouped by signature.
- `AppWatcher.objectWatcher.retainedObjectCount` to assert in tests.
- Shark's CLI can analyse an `.hprof` off-device in CI.

### 11 · 📚 References
- <https://square.github.io/leakcanary/fundamentals-how-leakcanary-works/>
- The LeakCanary "Fixing a memory leak" and Shark documentation (cited by name).

---

## Heap-dump analysis without LeakCanary

🟢 **Do this:** capture the dump *after* reproducing the growth, and always compare two dumps rather than reading one.

### 1 · In one line
For a debuggable build, `adb shell am dumpheap` plus Android Studio's Memory Profiler exposes shallow size, retained size, instance counts, and incoming references. Use it for one-off retention questions and object types that LeakCanary does not watch automatically.

### 2 · The problem it solves
LeakCanary normally runs only in debug builds and automatically watches four lifecycle categories. Questions such as "which cache is holding 200 MB?", "why does memory grow only after two hours?", and "is this a leak or bounded retention?" require inspecting the whole managed heap rather than waiting for a lifecycle watcher.

### 3 · Why it was designed this way
An HPROF file is a full object graph, so the useful questions are graph questions, and the classic answer is the **dominator tree**: object A dominates B if every path from a GC root to B goes through A. That single transformation converts "who references this?" (a tangle) into "who is responsible for this memory?" (a tree you can sort). Retained size is then simply the size of a node's subtree in that tree.

### 4 · 🏗️ How it works internally

**Capturing:**

```bash
# On a production user build, the target app must be debuggable.
# userdebug/eng devices can provide additional privileged debugging access.
adb shell am dumpheap com.example.delivery /data/local/tmp/feed.hprof
adb pull /data/local/tmp/feed.hprof

# Android Studio opens this directly. MAT needs the standard Java format:
hprof-conv feed.hprof feed-mat.hprof
```

Android Studio's Profiler can also capture and open a heap dump directly. Convert an exported Android-format HPROF only when an external Java analyzer requires the Java SE format.

**The three sizes, which are constantly confused:**

| Size | Definition | Use it to answer |
|---|---|---|
| **Shallow** | the object's own fields only | "is this class itself fat?" |
| **Retained** | everything freed if this object were collected — its dominator subtree | "what is this object *costing* me?" |
| **Deep / reachable** | everything reachable, including shared objects | almost never useful — double counts |

A `FeedAdapter` with a shallow size of 48 bytes and a retained size of 180 MB is a high-priority ownership suspect, not proof that the adapter itself is erroneous.

**Reading a dump, in order:**
1. **Class filter → "Show activity/fragment leaks"** — Studio flags suspicious destroyed Activities and Fragments. Check these first.
2. **Sort by retained size, "arrange by class".** The top entries are your suspects.
3. **Instance count over time.** Two dumps taken before and after a navigation loop: any class whose count grows by exactly the number of loops is retained per iteration.
4. **Open the instance → References.** Use incoming references and the instance's root depth to walk toward the owner; a dedicated heap analyzer can compute the full leak path.
5. **Check large arrays and native-size columns.** Arrays often back caches and payloads, while Studio reports native size for framework types such as `Bitmap`; walk incoming references to find the owner.

**Leak versus cache retention.** Controlled comparisons help: a leak often correlates with component churn, while a cache correlates with distinct data and should plateau at its bound. The incoming reference path and intended lifetime, not growth shape alone, establish the diagnosis.

### 5 · Example
```kotlin
// Programmatic capture for hard-to-reproduce, long-running scenarios: dump on a
// threshold rather than hoping a developer is watching at the right moment.
class HeapDumpTripwire(context: Context) {

    private val appContext = context.applicationContext
    private val thresholdBytes = Runtime.getRuntime().maxMemory() * 3 / 4
    private var dumped = false

    @MainThread
    fun checkAndDump(tag: String) {
        val runtime = Runtime.getRuntime()
        val used = runtime.totalMemory() - runtime.freeMemory()
        if (used < thresholdBytes || dumped) return
        dumped = true

        // Freezes the app for hundreds of ms and writes tens of MB —
        // QA and internal builds only, never a production rollout.
        val file = File(appContext.cacheDir, "heap-${System.currentTimeMillis()}.hprof")
        Debug.dumpHprofData(file.absolutePath)
        Log.w("Perf", "heap dump for $tag: ${file.absolutePath} (${file.length()} bytes)")
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- The dump reflects the heap *at that instant*; unreachable-but-uncollected objects appear. Force a GC in the profiler first, or you will chase garbage that was about to be freed.
- HPROF files are large (tens to hundreds of MB) and slow to parse. Studio can run out of heap on a big dump — raise the IDE's `Xmx` before blaming the file.
- On a production user build, `am dumpheap` requires the target app to be debuggable; `profileable` alone is insufficient. userdebug/eng builds are the privileged exception.
- Bitmap pixels use native memory on current Android. Studio can attribute native size to some Java wrapper types such as `Bitmap`, but a Java HPROF is not a complete native/graphics accounting source; cross-check `dumpsys meminfo`.
- Retained sizes do not add up: two objects can jointly dominate a subgraph that neither dominates alone.
- Comparing dumps across app versions is meaningless once class shapes change.
- Heap dumps can contain credentials, messages, and other user data. Keep captures on controlled test devices and handle them as sensitive artifacts.

### 7 · 🧠 Misconceptions
- *"Shallow size tells me what to fix."* Shallow size finds fat *classes*; retained size finds expensive *ownership*. You almost always want the latter.
- *"The biggest object is the problem."* The biggest object is usually a legitimate `byte[]`. The problem is whoever is still pointing at it.
- *"Growth proves a leak."* Growth patterns guide the experiment; only reachability beyond the intended lifetime establishes a leak.
- *"I need MAT."* Studio's leak filter, retained-size columns, and reference views cover many Android investigations; MAT or Shark helps when you need richer graph queries or automated paths.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Works in debuggable internal builds configured like release where LeakCanary is absent | Manual, slow, and needs a reproduction |
| Finds retention (unbounded caches) that leak detectors ignore | Cannot see native or graphics memory |
| Dominator analysis exposes exclusive retention ownership | Big dumps are painful to move and to parse |
| Two-dump diffing exposes repeatable retention growth | Requires disciplined, identical before/after steps |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Internal debuggable build or long-session managed-heap growth | Use LeakCanary instead for routine lifecycle leaks |
| Distinguishing a leak from an unbounded cache | Use `dumpsys meminfo` first to confirm it is the Java heap at all |
| Attributing a large `byte[]`/bitmap to an owner | Use Perfetto native heap profiling instead for NDK allocations |
| Two-dump diffs across a navigation loop | Avoid single-dump conclusions |

### 10 · 🔍 How to observe it
- Android Studio Profiler → **Analyze Memory Usage (Heap Dump)** → filter **Show activity/fragment leaks**, or arrange by class and sort by retained size.
- `adb shell am dumpheap <pkg> <path>` + `hprof-conv` for MAT.
- `adb shell dumpsys meminfo <pkg>` before and after, to confirm which category moved.
- Perfetto's `heapprofd` for native allocations and `android.java_hprof` data source for on-device Java heap capture.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/memory-overview>
- <https://perfetto.dev/docs/>
- Android Studio "Inspect your app's memory usage with Memory Profiler" (cited by name).

---

## Battery & network efficiency

🟢 **Do this:** let WorkManager own wakefulness and let the system choose when your work runs.

### 1 · In one line
Battery cost depends on screen, CPU, radios, sensors, and device state. For background work, the highest-leverage controls are avoiding unnecessary wakefulness, batching network traffic, and letting the system schedule deferrable work.

### 2 · The problem it solves
Apps polled. Every app had a background service on a timer, each one waking the device, spinning up the radio, and holding a `PARTIAL_WAKE_LOCK` "just to be safe". Nothing coordinated them, so a phone with thirty apps never slept. Doze, App Standby buckets, `JobScheduler` and finally WorkManager exist to make the *system* the scheduler, coalescing everybody's work into shared wake windows.

### 3 · Why it was designed this way
The radio's power curve is the key insight. A cellular modem does not turn on and off per packet: it transitions through radio-resource states and can remain active after a transfer. Consequently, many small requests spread over time can cost more than one batched transfer of similar total size. Payload size still matters; batching reduces connection setup, wakeups, and time spent in higher-power states.

### 4 · 🏗️ How it works internally

**Wake locks.** `PowerManager.newWakeLock(PARTIAL_WAKE_LOCK, "app:tag")` keeps the CPU running with the screen off. It is reference-counted by default, so an unbalanced untimed `acquire()` remains held until release or process death. Common failures are missing a timeout, skipping `release()` on an exception path, and acquiring around work whose scheduler already manages wakefulness.

**Android vitals threshold — with its denominator:** wake-lock use is *excessive* when **all non-exempt partial wake locks together are held for ≥ 2 hours in a 24-hour period**, and it affects your Play visibility when that occurs in **more than 5 % of app sessions across a 28-day window**. Vitals counts a lock only while the app is in the background or running a foreground service, and it exempts locks created by audio, location, and user-initiated `JobScheduler` APIs.

**Doze and App Standby.** With the screen off and the device stationary, Doze batches deferred work into periodic maintenance windows and restricts network access and wake locks between them. App Standby buckets (active → working set → frequent → rare → restricted) throttle jobs and alarms based on engagement. Narrow battery-optimization exemptions exist, but ordinary apps must design for these restrictions rather than request an exemption as a scheduling strategy.

**Batching in practice:**

| Lever | Effect |
|---|---|
| `WorkManager` constraints (`UNMETERED`, `BATTERY_NOT_LOW`, `DEVICE_IDLE`) | the system picks a moment that is already cheap |
| Coalescing N requests into one | amortises connection, wakeup, and radio-state overhead |
| `setBackoffCriteria(EXPONENTIAL, …)` | avoids retry storms on a flaky network |
| HTTP/2 multiplexing over one connection | many logical requests, one radio session |
| Push (FCM, ≤ 4 KB) instead of polling | zero wake-ups until there is something to say |
| Compression / smaller payloads | shorter transfer, shorter radio session |

### 5 · Example
```kotlin
// 🔴 Broken: reference-counted lock, no timeout, and an exception path that skips
// release(). One exception and the CPU stays awake until the process dies.
fun syncBad(pm: PowerManager) {
    val lock = pm.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK, "delivery:sync")
    lock.acquire()
    uploadPendingOrders()
    lock.release()
}

// 🟡 If you must hold one directly: bounded timeout + try/finally.
fun syncManual(pm: PowerManager) {
    val lock = pm.newWakeLock(PowerManager.PARTIAL_WAKE_LOCK, "delivery:sync")
    lock.acquire(30_000L)              // the OS releases it even if you don't
    try {
        uploadPendingOrders()
    } finally {
        if (lock.isHeld) lock.release()
    }
}

// 🟢 Best: WorkManager owns wakefulness for the duration of doWork() and releases
// it on success, failure, throw or cancellation — and the constraints let the
// system run this during a window that is already awake.
class OrderSyncWorker(
    context: Context,
    params: WorkerParameters,
) : CoroutineWorker(context, params) {
    private val api = DeliveryGraph.api
    private val orderDao = DeliveryGraph.orderDao

    override suspend fun doWork(): Result = try {
        // One batched call instead of one request per pending order amortises
        // connection and radio-state overhead.
        api.uploadBatch(orderDao.pending())
        Result.success()
    } catch (e: IOException) {
        Result.retry()
    }
}

val sync = PeriodicWorkRequestBuilder<OrderSyncWorker>(6, TimeUnit.HOURS)
    .setConstraints(
        Constraints.Builder()
            .setRequiredNetworkType(NetworkType.UNMETERED)
            .setRequiresBatteryNotLow(true)
            .build(),
    )
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
    .build()
```

### 6 · ⚠️ Caveats & gotchas
- Wake locks are reference-counted unless you call `setReferenceCounted(false)`. Two `acquire()` calls need two `release()` calls.
- `acquire()` with no timeout is a permanent lock if any code path skips `release()`. Always prefer the timeout overload.
- You are charged for wake locks acquired *on your behalf* by SDKs. Vitals attributes them to your package; `dumpsys batterystats` names them.
- A foreground service does **not** keep the CPU awake by itself. Only an actual partial wake lock does; vitals counts that lock's duration while the app is backgrounded or running a foreground service.
- Periodic work has a **15-minute minimum interval**, and Doze can defer it well beyond that. Do not build UX that assumes punctuality.
- An exponential backoff with a short floor plus many clients produces a synchronised retry storm. Add jitter.

### 7 · 🧠 Misconceptions
- *"Small requests are always cheap."* Payload still matters, but scattered requests can spend disproportionate energy on wakeups, connection setup, and radio state.
- *"A wake lock guarantees my work completes."* It keeps the CPU on. It does not exempt you from Doze network restrictions, from being killed by `lmkd`, or from App Standby throttling.
- *"Vitals measures a single long wake lock."* It sums **all** non-exempt partial wake locks over a 24-hour period, and the visibility impact needs > 5 % of sessions over 28 days.
- *"Doze only affects background apps."* It affects the device. A foreground service changes your throttling class, not the device's power state.
- *"Battery drain is only CPU time."* Screen, radios, sensors, wakeups, and thermal effects can dominate. Measure the relevant subsystem instead of inferring it from CPU time.

### 8 · ✅❌ Pros & cons
| Approach | ✅ Benefit | ❌ Cost |
|---|---|---|
| WorkManager constraints | system-chosen cheap windows; wakefulness handled | no timing guarantees |
| Batched/coalesced requests | amortised connection and radio-state cost | latency; needs a buffering layer |
| FCM push instead of polling | zero wake-ups when idle | 4 KB payload cap; needs a server and Play services |
| Direct `PARTIAL_WAKE_LOCK` | precise control | 🔴 high leak and timeout risk |
| Foreground service | user-visible, higher process importance | notification and type restrictions; restrictive Memory Limiter tier; no implicit wake lock |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| WorkManager for deferrable, guaranteed work | Avoid `AlarmManager` exact alarms unless the user set a time |
| FCM for server-initiated updates | Avoid polling loops entirely |
| Batching + HTTP/2 over one connection | Avoid per-item requests in a loop |
| A wake lock with a timeout for a short critical section | 🔴 Never an untimed lock across network I/O |
| `setExpedited`/expedited work for genuinely urgent tasks | Avoid marking everything expedited — quota is finite |

### 10 · 🔍 How to observe it
- `adb shell dumpsys batterystats --reset`, exercise the app, then `adb bugreport bugreport.zip` and load it into **Battery Historian** for a wake-lock and radio timeline.
- `adb shell dumpsys power | grep -i wake` for currently held locks.
- Play Console → Android vitals → **excessive partial wake locks**, with the per-lock-name breakdown.
- Android Studio **Power Profiler** on supported hardware for power-rail measurements.
- `adb shell dumpsys deviceidle force-idle` to test Doze behaviour locally.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/excessive-wakelock>
- The "Choose the right API to keep the device awake", Doze/App Standby, and WorkManager guides (cited by name).

---

## App size

🟢 **Do this:** ship an AAB, enable AGP 9.3 app optimisation, and measure **download** size rather than raw APK bytes.

### 1 · In one line
Download size is a conversion metric: every megabyte costs installs, especially on metered networks and entry-level devices, and the levers are R8, resource shrinking, modern image formats, and letting Play generate per-device splits from an App Bundle.

### 2 · The problem it solves
A universal APK ships every included ABI, density, and language to every device. Before App Bundles, teams had to publish and version split APK sets themselves. The bundle format moves serving-time split selection to Play, which knows the requesting device configuration.

### 3 · Why it was designed this way
The final split set depends on the target device configuration. The AAB is therefore an **upload/publishing** format rather than an installable package: it carries configurations plus metadata, and Play generates and signs the APK set it serves. `bundletool` can generate equivalent local test sets when given device parameters.

### 4 · 🏗️ How it works internally

**What is inside an APK:**

| Entry | Contents | Main lever |
|---|---|---|
| `classes*.dex` | compiled bytecode | R8 shrinking + obfuscation; fewer/leaner dependencies |
| `lib/<abi>/*.so` | native libraries per ABI | ABI splits (Play does this from an AAB) |
| `res/` | compiled XML and packaged drawables/raw resources | WebP/AVIF, vector drawables, density splits |
| `resources.arsc` | compiled resource table | resource shrinking, fewer configurations |
| `assets/` | raw assets, ML models, fonts | on-demand asset delivery, compression |
| `META-INF/` | signatures | — |

**R8** removes unreachable code/resources, rewrites code, and shortens names. Beyond download size, removing code can reduce runtime code footprint. On the chapter baseline, **AGP 9.3**, `optimization { enable = true }` enables code and resource optimisation together; keep rules live under `src/<variant>/keepRules/` in files ending in `.keep`. The legacy `isMinifyEnabled`/`isShrinkResources` DSL is still supported for migration, but it is not the configuration used here.

**Formats:** WebP and AVIF can reduce image size for suitable assets and quality settings; measure rather than assuming one format always wins. Vector drawables replace density ladders for simple scalable art. A complex vector can cost more to render than a bitmap, so this is a size/CPU trade.

**Splits.** From an AAB, Play generates a base APK plus configuration APKs for ABI, density, and language. Current Play compressed-download limits are **500 MB for the base module**, **500 MB per feature module**, and **4 GB cumulative for all modules plus install-time asset packs**. Individual asset packs and on-demand/fast-follow content have separate limits. At more than **200 MB**, mobile-data installs show a non-blocking large-app warning; 200 MB is not the AAB hard limit.

**Measuring the right number.** APK file size is not download size (assets compress differently) and neither is install size. Use `bundletool get-size total` on a generated APK set for a close estimate; Play Console is authoritative for Play's calculation.

### 5 · Example
```kotlin
// build.gradle.kts
android {
    buildTypes {
        release {
            optimization {
                enable = true // AGP 9.3+: code and resource optimisation
            }
        }
    }

    // Tell Play which dimensions to split on; the defaults are already true,
    // stating them makes the intent explicit in review.
    bundle {
        language { enableSplit = true }
        density { enableSplit = true }
        abi { enableSplit = true }
    }
}

// Put app keep rules in, for example:
// src/main/keepRules/reflection.keep
```

```bash
# What is actually big — not what you think is big.
apkanalyzer apk file-size      app-release.apk
apkanalyzer apk download-size  app-release.apk
apkanalyzer dex packages --defined-only app-release.apk | sort -k5,5nr | head -20
unzip -l app-release.apk | sort -k1,1nr | head -20

# Estimate one connected device's delivered set from the bundle.
bundletool get-device-spec --output=device.json
bundletool build-apks --bundle=app-release.aab --output=app.apks
bundletool get-size total --apks=app.apks \
  --device-spec=device.json \
  --dimensions=SDK,ABI,SCREEN_DENSITY,LANGUAGE
```

### 6 · ⚠️ Caveats & gotchas
- With AGP 9.3's `optimization` DSL, keep rules must use the `src/<variant>/keepRules/*.keep` source set; do not assume a legacy `proguardFiles(...)` entry is being consumed by that DSL.
- Broad keep rules (`-keep class com.example.** { *; }`) can disable most of R8's benefit for whole packages. Scope them to the reflective entry points only.
- Reflectively reached code, JNI entry points, and serializers without generated rules need appropriate explicit keep rules, or release-only lookup failures can result. See chapter 16.
- Resource shrinking is conservative with `Resources.getIdentifier()`; dynamic resource lookup defeats it.
- A complex `VectorDrawable` can increase parse/tessellation/render cost; profile it and rasterise when the measured CPU/GPU trade is worse.
- Adding a heavy dependency for one utility function is the most common size regression; check the transitive DEX cost before adding it.
- The “64K” single-DEX ceiling is **65,536 method references**, not 64,000 methods. Multidex partitions references; it does not make dependency size free.

### 7 · 🧠 Misconceptions
- *"APK size is what users download."* Users download a Play-generated split set. Measure with `bundletool get-size total`.
- *"Obfuscation is only for security."* Shorter names reduce DEX string data; measure the size effect as part of R8's broader optimisation.
- *"Vectors are always better."* Better for simple icons, worse for complex art — both in size and in draw cost.
- *"R8 is just ProGuard."* R8 is Android's optimiser/shrinker and DEX compiler, and AGP rewrites packaged profile rules to match its transformed code.
- *"Size doesn't matter, everyone has fast internet."* Install conversion drops measurably with size on metered and low-bandwidth networks — the markets with the most growth.

### 8 · ✅❌ Pros & cons
| Lever | ✅ Benefit | ❌ Cost |
|---|---|---|
| AAB + splits | large per-device saving with no code change | must upload to Play to see the real number |
| R8 optimisation | often a major DEX/resource reduction; can cut runtime footprint | keep-rule maintenance; release-only failures if wrong |
| Resource shrinking | removes unreferenced resources automatically | breaks on `getIdentifier()` lookups |
| WebP / AVIF | can reduce suitable image assets | support/decoder and conversion-pipeline considerations |
| Feature / asset delivery | base download shrinks dramatically | significant architectural work; runtime install failures to handle |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| AAB for every Play release | Universal APK only for sideload/enterprise distribution |
| R8 optimisation with narrow keep rules | Avoid `-dontoptimize`/`-dontshrink` — they disable the whole point |
| WebP for photographic and complex art | Use vectors instead for flat icons |
| On-demand feature modules for rarely used flows | Avoid modularising for size before measuring the win |
| APK Analyzer diff between two builds in CI | Avoid tracking raw APK bytes as the KPI — track download size |

### 10 · 🔍 How to observe it
- Android Studio → **Build → Analyze APK**, and the "compare with previous APK" diff.
- `apkanalyzer` and `bundletool get-size total` (above), wired into CI as a size gate.
- Play Console → App bundle explorer → per-device download and install sizes.
- `--dimensions=ABI,SCREEN_DENSITY,LANGUAGE` to prove the splits are actually splitting.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/reduce-apk-size>
- <https://support.google.com/googleplay/android-developer/answer/9859372>
- <https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17>
- The Android App Bundle, `bundletool` and R8 keep-rules documentation (cited by name); build mechanics are covered in chapter 16.

---

## A performance workflow

🟢 **Do this:** never change code before you have a measurement, and never keep a fix that has no guard.

### 1 · In one line
Measure → profile → hypothesise → fix → re-measure → guard in CI: a loop that starts from a user-visible symptom and ends with a regression test, so a fix cannot silently rot.

### 2 · The problem it solves
Performance work fails in two predictable ways. Teams optimise what is easy to see — a clever algorithm on a cold path — while the real cost sits in a provider they never read. And teams that *do* fix the right thing have no gate, so six months later the same regression is back with a new cause. The loop exists to make both failure modes structurally impossible.

### 3 · Why it was designed this way
Each step exists to kill a specific class of error. *Measure* kills "I think it's slow". *Profile* kills "it must be the database". *Hypothesise* forces a falsifiable statement before code changes. *Re-measure* kills confirmation bias. *Guard* kills recurrence. Skipping any one of them reintroduces exactly the error it was there to prevent.

### 4 · 🏗️ How it works internally

**Symptom → tool → likely cause.** This table is the chapter's index:

| Symptom | Metric to confirm | Tool | Usual cause |
|---|---|---|---|
| Slow cold start | TTID / TTFD | Macrobenchmark + Perfetto | library `ContentProvider`s, eager DI, disk I/O in `Application.onCreate` |
| First launch after install is slow, later launches fine | TTID by install age | Macrobenchmark `CompilationMode.None()` vs `Partial(Require)` | missing or non-applied Baseline Profile |
| Scroll stutter | `frameOverrunMs` p90/p99 | JankStats → Perfetto Frame Timeline | allocation in bind/draw, image decode on main, deep layouts |
| One long freeze, no ANR | frozen-frame rate | Perfetto | main-thread I/O, huge bitmap decode, synchronous Binder call |
| Tap does nothing, then dialog | ANR rate | ANR trace + StrictMode | main-thread I/O, lock contention, Binder — see chapter 15 |
| "The app restarted itself" | `REASON_LOW_MEMORY` | `ApplicationExitInfo`, `dumpsys meminfo` | large working set → cached process killed |
| Unexplained Android 17 memory exit | limiter exit reason/description | `ApplicationExitInfo`, `am memory-limiter status` | process exceeded its cgroup memory budget |
| Memory grows with navigation | retained Activities | LeakCanary / heap dump | leak — see the catalogue |
| Memory grows with data volume | retained size by class | controlled heap-dump comparisons | possible unbounded cache or data-correlated leak |
| Battery complaints | wake-lock hours | Battery Historian, `dumpsys batterystats` | untimed wake locks, polling, chatty requests |
| Low install conversion | download size | `bundletool get-size`, APK Analyzer | universal APK, no R8, uncompressed assets |
| GC spikes in a trace | allocation count | Studio allocation tracker | churn in `onDraw`/`onBindViewHolder` |

**The loop, concretely:**
1. **Measure** — reproduce on a release-like build, on a real mid-range device, and write down the number *and* its spread.
2. **Profile** — Perfetto first. Find the stage, not the function.
3. **Hypothesise** — write it down as a falsifiable claim: "Removing `AnalyticsSdkProvider` will cut TTID p50 by ≥ 400 ms."
4. **Fix** — one change at a time, or you cannot attribute the delta.
5. **Re-measure** — same device, same build type, same iteration count. Compare distributions, not single runs.
6. **Guard** — a Macrobenchmark in CI with a threshold, a size gate, or a `LeakAssertions` call. Undefended fixes regress.

### 5 · Example
```kotlin
// A CI gate encodes the fix as an executable claim. If someone re-adds a blocking
// provider, this test fails on their PR instead of in the next Vitals report.
@RunWith(AndroidJUnit4::class)
class StartupRegressionGate {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun coldStartStaysUnderBudget() = rule.measureRepeated(
        packageName = "com.example.delivery",
        metrics = listOf(StartupTimingMetric()),
        compilationMode = CompilationMode.Partial(BaselineProfileMode.Require),
        startupMode = StartupMode.COLD,
        iterations = 15,
        setupBlock = {
            pressHome()
        },
    ) {
        startActivityAndWait()
    }
    // The threshold itself lives in the CI job, comparing the emitted JSON against a
    // committed baseline: fail if timeToInitialDisplayMs p90 regresses by > 10 %.
}
```

### 6 · ⚠️ Caveats & gotchas
- A device that has been benchmarking for ten minutes is thermally throttled and monotonically slower. Interleave A and B runs rather than running all of A then all of B.
- Changing two things at once destroys attribution, and "it got faster overall" hides one change that made things worse.
- CI thresholds set too tight produce flaky failures that teams learn to ignore — which is worse than no gate.
- A fix that improves p50 and worsens p99 is usually a regression: the tail is where users churn.
- Local wins do not always transfer. Confirm in Vitals after the rollout.

### 7 · 🧠 Misconceptions
- *"Profile first."* Measure first. Profiling without a target metric produces a tour of the app, not a diagnosis.
- *"Optimise the hottest function."* The hottest function in a startup trace is often a symptom of blocking I/O elsewhere on the stack.
- *"One benchmark run is a measurement."* One run is a sample. Without a spread you cannot tell a fix from noise.
- *"CI benchmarks are too slow to be worth it."* Run the full suite nightly and a two-metric gate per PR.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Every change is attributable to a measured delta | Slower than "just fix it"; needs discipline |
| CI guards convert one-off fixes into permanent properties | Benchmark infrastructure needs a device farm and maintenance |
| Symptom-first triage stops the team optimising cold paths | Requires agreement on which symptom matters this quarter |
| Written hypotheses make review meaningful | Feels bureaucratic until the first prevented regression |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Any change justified by a performance claim | Pure correctness cleanup with no performance claim needs no benchmark ceremony |
| Before committing to a costly architectural change | Avoid re-architecting on a hunch — measure the current cost first |
| Nightly full benchmark suite + per-PR gate on 1–2 metrics | Avoid gating every PR on a 40-minute suite |
| Vitals confirmation after each staged rollout | Avoid declaring victory from a local device |

### 10 · 🔍 How to observe it
- A dashboard with one row per metric: startup p50/p90, `frameOverrunMs` p99, download size, crash/ANR rate, wake-lock hours — plotted per release.
- Macrobenchmark JSON committed as a baseline and diffed per PR.
- Play Vitals as the post-rollout ground truth.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- <https://perfetto.dev/docs/>
- <https://developer.android.com/topic/performance/vitals/render>

---

## Precise definitions

| Term | Precise definition | Informal gloss | Senior caveat |
|---|---|---|---|
| **Memory leak** | an object still strongly reachable from a GC root after its intended lifetime ended | dead thing still held | defined by *reachability*, not by memory growth |
| **Retention** | memory deliberately held by a live owner, e.g. a cache | on purpose | an unbounded cache is a bug that is not a leak |
| **Memory churn** | high-rate allocation of short-lived objects | garbage treadmill | raises GC frequency without raising retained heap |
| **Jank** | a frame that misses its presentation deadline | visible stutter | budget is the vsync period: 16.6 / 11.1 / 8.3 ms |
| **Frozen frame** | a frame taking **> 700 ms** | screen looks stuck | not synonymous with ANR; a longer stall can also cross an ANR deadline |
| **ANR** | the system's timeout on unhandled input dispatch (normally 5 s) or on a component-specific deadline | app declared unresponsive | a frame can be severely frozen without crossing an ANR deadline |
| **AOT** | compiling bytecode to native code before that code executes, often guided by a profile | precompiled | compilation can occur during install or later dexopt, depending on platform/version |
| **JIT** | compiling at runtime after the runtime observes a method is hot | learns as you run | unprofiled paths can still pay interpretation and warmup |
| **Interpreted** | executing bytecode with no compiled native code for that method | slowest path | debug/profiling state forces more interpretation |
| **Cold / warm / hot start** | no process / process but no activity instance / process and activity both alive | full / half / resume | Vitals thresholds are 5 s / 2 s / 1.5 s on TTID |
| **TTID** | time to initial display — the first frame drawn | first pixels | may be an empty skeleton |
| **TTFD** | time to full display — app-declared via `reportFullyDrawn()` | actually usable | calling it early only corrupts the metric |
| **PSS** | private pages + a proportional share of shared pages | fair-share total | best for comparing processes to each other |
| **RSS** | all resident pages, shared counted in full | resident total | over-attributes framework pages |
| **USS** | resident pages private to this process, both clean and dirty | resident bytes freed on death | not directly identical to a `dumpsys meminfo` Private Dirty column |
| **Private Dirty** | modified private pages attributable only to this process | actionable private memory | can be compressed/swapped; it is a subset of private memory, not USS |
| **Shallow size** | an object's own fields | how fat this object is | almost never the answer |
| **Retained size** | everything freed if this object were collected (its dominator subtree) | what it costs | overlapping owners do not sum |
| **Dominator** | A dominates B if every GC-root path to B passes through A | the responsible owner | turns a reference tangle into a tree you can sort |
| **`oom_score_adj`** | the per-process kill-priority value AMS writes to `/proc/<pid>/oom_score_adj` (−1000…1000) | how expendable you are | not the obsolete `oom_adj` (−17…15) |
| **Baseline Profile** | shipped rules guiding ART compilation of selected classes and methods | precompile the hot path | ~30 % on **covered code paths**; install-time versus later dexopt depends on platform support |
| **Startup Profile** | the same rule format used at build time to order code within DEX | better code locality | build-time only; no runtime component |

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `JankStats.OnFrameListener` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) ✅ | one subject pushes an event to a registered listener on every frame | Subject = `JankStats` (owns the `Window` hook) · Observer = `OnFrameListener` · Event = `FrameData` · the Activity owns the `JankStats` instance and toggles `isTrackingEnabled` |
| `PerformanceMetricsState` | [Context Object](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md) 🟡 | carries ambient UI state so a later frame report can be interpreted | Context = the state holder attached to the view hierarchy · Producers = UI components calling `putState` · Consumer = the `JankStats` listener; dependency points *into* the holder, never back out |
| `MacrobenchmarkRule` / `BaselineProfileRule` | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | the rule fixes the measurement lifecycle (compile → kill → setup → trace → measure → report); the test supplies only the steps | Template = the rule's `measureRepeated`/`collect` · Primitive operations = `setupBlock` and `measureBlock` lambdas · the rule owns the target app; the test owns the journey |
| `CompilationMode` (`None`/`Partial`/`Full`) and `StartupMode` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | interchangeable, stateless policies selected at call time and executed by the harness | Context = `MacrobenchmarkRule` · Strategies = the `CompilationMode` subclasses · Client = the test, which injects the strategy as a parameter |
| `Metric` list (`StartupTimingMetric`, `FrameTimingMetric`, `TraceSectionMetric`) | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | each metric is one interchangeable algorithm for turning the same trace into numbers | Context = the benchmark runner · Strategies = `Metric` implementations · Input = one Perfetto trace shared by all of them |
| `LruCache` (`sizeOf`, `create`, `entryRemoved`) | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | the base class owns the eviction algorithm and the access-ordered map; subclasses supply only the primitives | Template = `LruCache.put`/`get`/`trimToSize` · Primitives = the overridden `sizeOf`, `create`, `entryRemoved` · the cache owns the values; callers own the keys. It is a *bounded cache*, **not** GoF Flyweight — nothing is shared between clients |
| `ComponentCallbacks2.onTrimMemory` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) ✅ | the system broadcasts a pressure level to every registered component | Subject = `ActivityManagerService` via the app's `Context` · Observers = `Application`, Activities, Services, and anything passed to `registerComponentCallbacks` |
| `MessageQueue.IdleHandler` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) 🟡 | a registered callback fired on a queue state transition, but the return value *controls* the subject (returning `false` deregisters) | Subject = `MessageQueue` · Observer = `IdleHandler` · the observer's return value mutates the subscription, which canonical Observer does not do |
| `WorkManager` `BackoffPolicy` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | `LINEAR` and `EXPONENTIAL` are interchangeable retry-delay algorithms chosen per request | Context = the WorkManager scheduler · Strategies = the policy enum · Client = the `WorkRequest.Builder` |
| AAB split delivery (ABI / density / language) | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) 🟡 | Play selects a delivery policy per device from interchangeable split dimensions | Context = Play's serving layer · Strategies = split dimensions · Product = the device-specific APK set |
| LeakCanary `ObjectWatcher` | **not** the GoF Observer, despite the name | nothing notifies it. It holds a `KeyedWeakReference` and *polls* a `ReferenceQueue` to infer reachability — a probe, not a subscription | Watched object = the referent (holds no back-reference) · `KeyedWeakReference` + `ReferenceQueue` = the mechanism · `ObjectWatcher` = the poller; the direction of knowledge is watcher → object only |
| `androidx.startup` `Initializer` graph | **not** a GoF pattern | `dependencies()` declares edges and the library topologically sorts them; this is dependency-ordered initialisation, not Chain of Responsibility (no request is passed along and nobody "handles" it) | Nodes = `Initializer` implementations · Edges = `dependencies()` · Driver = `AppInitializer`, which memoises each result |

```mermaid
flowchart LR
Activity -- owns --> JankStats
JankStats -- FrameData --> Listener[OnFrameListener]
UI[UI components] -- putState --> PMS[PerformanceMetricsState]
PMS -- tags --> Listener
Listener --> Sink[Field analytics]
Watched[Destroyed Activity/Fragment] -.weakly held by.-> KWR[KeyedWeakReference]
KWR -- enqueued on collection --> RQ[ReferenceQueue]
OW[ObjectWatcher] -- polls --> RQ
OW -- retained? --> Shark[Shark heap analysis]
```

> 🧠 Naming traps in this area: `BitmapFactory` is a **static factory utility**, not GoF Factory Method. `Application` is a framework-managed instance, **not** a Singleton-pattern instance — you never control its construction. And a memory leak is not high memory churn: churn allocates and dies quickly, a leak stays reachable from a root.

---

## 🎤 Senior-level questions

- **Q: Why does Android need both TTID and TTFD, rather than one launch metric?**
  **A:** Because the system and the app know different things. The system can observe the first app frame and measure TTID, but it cannot know whether that frame contains a skeleton or usable content. TTFD must therefore be app-declared through the Activity's `reportFullyDrawn()`. `setKeepOnScreenCondition` blocks the first app draw while it remains true, so it **increases TTID**; use it only for a deliberately brief splash transition, not to disguise arbitrary loading.

- **Q: Why was the low-memory killer moved out of the kernel into userspace?**
  **A:** The in-kernel LMK driver hooked the slab shrinker and used hard-coded free-memory thresholds, so it could not scale with pressure, tuned badly on low-RAM devices, slowed `vmscan`, and was patched differently by every OEM; it was removed upstream at kernel 4.12. More fundamentally, the *policy* — which app matters — is Android knowledge that lives in `ActivityManagerService`, not kernel knowledge. Userspace `lmkd` reads pressure signals (PSI since Android 10, replacing noisy `vmpressure` events) and applies AMS's `oom_score_adj` ordering.

- **Q: A teammate says Baseline Profiles give a 20–40 % startup improvement. What is wrong with that claim?**
  **A:** Two things. First, the official figure is roughly **30 % faster code execution on the code paths the profile covers** — not a blanket startup number. Second, how much of your startup that represents depends entirely on the ratio of your bytecode execution to everything else. If 900 ms of a 2.4 s launch is three `ContentProvider`s doing disk and network I/O, no amount of AOT compilation touches it. Baseline Profiles remove interpretation and JIT warmup; they cannot remove a blocking read.

- **Q: Production: users report the app "restarts itself" when they switch back to it, but crash-free sessions are 99.9 %. Diagnose it.**
  **A:** Query `ApplicationExitInfo`. `REASON_LOW_MEMORY` is explicit attribution; only on devices without that reporting should `REASON_SIGNALED` plus `status == SIGKILL` be treated as a possible fallback, because SIGKILL has other causes. When the user leaves, the process can drop through *previous* (700) to *cached* (900–999), where pressure makes it eligible for `lmkd`. Shrink the working set and make restart invisible with saved and durable state.

- **Q: Production, Android 17: a subset of users see the app vanish with no crash, no ANR, and no LMK reason. What now?**
  **A:** Check `ApplicationExitInfo.getDescription()` for `MemoryLimiter:AnonSwap`. Android 17 uses RAM-tiered cgroup v2 controls (`memory.high`, `memory.swap.max`): excess usage triggers throttling and reclaim, and continued allocation can fail or terminate the process. Match both documented exit shapes — `REASON_OTHER` plus that description and `REASON_MEMORY_LIMITER`. Reproduce with `am memory-limiter manual <pid> <limit>` and inspect ART, native, WebView, and graphics memory.

- **Q: Why is `SoftReference` the wrong primitive for a bitmap cache, when it looks purpose-built for one?**
  **A:** Because the collector has no application value model. A soft reference carries no access-recency, recreation-cost, or importance information, and its clearing policy is not an application cache budget. A bounded `LruCache` makes the policy explicit: choose a measured budget, define `sizeOf`, and get deterministic LRU eviction.

- **Q: Why can `System.gc()` never fix a leak?**
  **A:** A leak, by definition, is an object that is still *strongly reachable* from a GC root. No collector, however aggressive, may collect a reachable object — doing so would break the language. `System.gc()` is additionally only a *request*: ART may schedule, defer or ignore it. Calling it on a hot path can trigger collection work and a pause near the frame you were trying to save. The only fix is to break the reference chain, which is why the actionable output of a leak tool is a *path*, not a size.

- **Q: Where can jank come from that is not the main thread?**
  **A:** The RenderThread (large texture uploads, first-draw shader compilation), the GPU (overdraw, expensive blends, oversized surfaces), and SurfaceFlinger (too many layers, buffer stuffing). Perfetto's Frame Timeline distinguishes them: it classifies each missed frame as `AppDeadlineMissed`, `SurfaceFlingerCpuDeadlineMissed` or `BufferStuffing`. If you only profile the main thread you will conclude "nothing is wrong" while the user watches a stutter.

- **Q: When do Microbenchmark numbers actively mislead you?**
  **A:** Whenever the user-visible cost is system-level: startup, frame pacing, Binder, disk, GPU, or thermal behaviour. Microbenchmark runs in-process and repeatedly exercises a small code path; clock locking is an optional controlled-device technique, not a universal property. It can also measure nothing useful if optimisation removes an unconsumed result. Use it for CPU-local algorithms; use Macrobenchmark for journeys and Perfetto for causality.

- **Q: How do you tell a leak from an unbounded cache, given both show as growing memory?**
  **A:** Take comparable heap dumps around controlled lifecycle and data-volume experiments. A **leak** often grows with component churn; a **cache** usually grows with distinct data and should plateau at its bound. Those patterns identify suspects, but the reference path and intended lifetime decide whether an object is leaked. The fixes differ: break erroneous ownership versus add or reduce a retention policy.

- **Q: Why does one 500 KB request cost less battery than fifty 10 KB requests?**
  **A:** Cellular radios transition through resource states and can remain active after a transfer. Scattered requests can repeatedly extend or re-enter higher-power states, while a batch amortises connection and wakeup overhead. Payload size still matters, and exact state timing is network-dependent; the robust rule is to avoid chatty background traffic and let system schedulers coalesce deferrable work.

- **Q: Play flagged the app for excessive wake locks. What exactly did it measure?**
  **A:** Not one long lock. Vitals sums **all non-exempt partial wake locks** attributed to your package and flags a session when the total reaches **2 hours within a 24-hour period**; it affects Play visibility when that happens in **more than 5 % of sessions across a 28-day window**. Only locks held while in the background or running a foreground service count, and locks created by audio, location and user-initiated `JobScheduler` APIs are exempt. Two practical consequences: SDK-acquired locks are attributed to you, and the fix is usually to hand wakefulness to WorkManager rather than to shorten a lock.

- **Q: Why does `largeHeap="true"` make things worse on Android 17?**
  **A:** It raises the *ART heap* ceiling, not physical RAM or the Android 17 cgroup budget. If the app consumes that headroom, its live set and GC cost grow and it can reach limiter reclaim or termination before the enlarged ART maximum. `largeHeap` is therefore not a limiter mitigation; use it only for a measured, legitimate working set.

---

## ✅ Best practices checklist

- 🔴 Measure on **release-like, non-debuggable** builds on **physical mid-range** devices. Emulator and debug numbers are not evidence.
- 🔴 Track p90/p99 alongside p50, and always open the **per-phone-model** Vitals breakdown — the 8 % thresholds are per model, the 1.09 % / 0.47 % thresholds are per daily active user.
- 🔴 Keep `Application.onCreate` free of disk, network and DI-graph construction; check for library `ContentProvider`s in a trace, not in code review.
- 🟠 Consolidate library auto-init providers behind `androidx.startup`, and defer non-critical initialisation to an `IdleHandler` or a background dispatcher.
- 🔴 Call `reportFullyDrawn()` on the frame where real content appears — never earlier to improve a dashboard.
- 🔴 Keep `setKeepOnScreenCondition` brief and deliberate. While true it blocks the first app draw and increases TTID; never use it to wait on open-ended loading.
- 🔴 Ship a Baseline Profile, and **verify** it applied with `ProfileVerifier` or `dumpsys package dexopt`. Packaging it is not the same as ART using it.
- 🟠 Add a Startup Profile once the Baseline Profile is in place; the DEX-layout win is free at runtime.
- 🔴 Benchmark Baseline Profiles with `CompilationMode.Partial(BaselineProfileMode.Require)`, so a missing profile fails the test instead of being silently measured away.
- 🔴 Budget frames against the **panel's** refresh period (16.6 / 11.1 / 8.3 ms), never a hard-coded 16 ms.
- 🔴 Remove avoidable churn from `onDraw`, `onBindViewHolder`, and per-frame callbacks; hoist reusable `Paint`, `Rect`, formatter, and matrix state where ownership and thread safety permit.
- 🟠 Instrument user-visible boundaries with constant `androidx.tracing` labels so `TraceSectionMetric` can aggregate them in CI.
- 🟠 Use sampled profiling or system traces; treat instrumented method-trace *timings* as unusable, and read only its call counts.
- 🔴 Give every in-memory cache a measured, device-relative budget; `ActivityManager.getMemoryClass()` is a useful sizing input.
- 🔴 Handle modern `onTrimMemory` signals: `UI_HIDDEN` and `BACKGROUND`. The five legacy pressure levels stopped being dispatched from API 34.
- 🔺 Do not set `largeHeap="true"` without a measured working-set justification; it does not increase Android 17's Memory Limiter budget.
- 🔴 Instrument `ApplicationExitInfo` for both `REASON_LOW_MEMORY` and the Memory Limiter (`REASON_OTHER` + `MemoryLimiter:AnonSwap`, **and** `REASON_MEMORY_LIMITER`).
- 🔴 Save UI state to `SavedStateHandle`/`rememberSaveable` and user data to durable storage. Assume the process will be killed.
- 🔴 Never call `System.gc()` in production code, and never use `SoftReference` as a cache — use a bounded `LruCache`.
- 🔴 Never rely on `finalize()`. Use `use { }`, explicit `close()`, or a `PhantomReference`-based cleaner.
- 🔴 In Fragments, observe with `viewLifecycleOwner`, null the ViewBinding field in `onDestroyView()`, and set `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed` on any `ComposeView`.
- 🔴 Mirror every `register`/`subscribe`/`addListener` with its removal, and never `GlobalScope`.
- 🔴 `debugImplementation` LeakCanary only, and add `LeakAssertions`/`DetectLeaksAfterTestSuccess` to core navigation tests so leaks fail CI.
- 🟠 Diff two heap dumps around a navigation loop before deciding whether growth is a leak or an unbounded cache.
- 🔴 Prefer WorkManager over direct wake locks; if you must hold one, use the timeout overload inside `try`/`finally`.
- 🟠 Batch network requests and use push instead of polling; both payload volume and radio/wakeup state affect cost.
- 🟠 On AGP 9.3, ship an AAB with `optimization { enable = true }`, narrow `*.keep` rules, and track **download** size via `bundletool get-size total`.
- 🟠 Guard every performance fix with a CI gate — a Macrobenchmark threshold, a size gate, or a leak assertion — or it will regress.

---

**Previous:** [← 13 · Concurrency, Background Work & Platform Limits](13-concurrency-and-background-work.md) · **Index:** [README](README.md) · **Next:** [15 · Crashes, ANRs & Observability →](15-crash-anr-and-observability.md)
