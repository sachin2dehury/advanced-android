# 14 · Performance, Memory & Leaks

> Performance is the user-visible result of launch, frame pacing, memory survival, battery cost, and download size.

**In this chapter:** [The performance mental model](#the-performance-mental-model) · [App startup](#app-startup) · [Baseline Profiles & Startup Profiles](#baseline-profiles-startup-profiles) · [Jank & rendering](#jank-rendering) · [Tracing & profiling](#tracing-profiling) · [Benchmarking](#benchmarking) · [Memory](#memory) · [Garbage collection on ART](#garbage-collection-on-art) · [Memory leaks](#memory-leaks) · [Battery & network efficiency](#battery-network-efficiency) · [App size](#app-size) · [A performance workflow](#a-performance-workflow)

---

```mermaid
sequenceDiagram
participant Z as Zygote
participant P as Process
participant CP as ContentProviders
participant App as Application
participant Act as Activity
participant F as First/Full display
Z->>P: fork
P->>CP: init providers
CP->>App: onCreate
App->>Act: launch
Act->>F: first frame TTID
Act->>F: reportFullyDrawn TTFD
```

```mermaid
flowchart TD
FG[Foreground lowest oom_adj]-->VIS[Visible]-->PER[Perceptible]-->SVC[Service]-->CACHED[Cached]-->EMPTY[Empty cached]-->LMKD[LMKD kills highest oom_adj first]
```

---

## The performance mental model

**In one line:** Performance is startup, jank, responsiveness, battery, memory survival, and size.

### The problem it solves
Teams often optimize what is easy to see in code instead of what users feel: startup, jank, responsiveness, battery, memory survival, and size. This topic turns a symptom into a measurable cause.

### Why it was designed this way
Android performance APIs are shaped by the frame deadline, memory pressure, process lifecycle, and fragmentation. The platform exposes field metrics, traces, profiles, and benchmarks because no single local run can represent real users.

### 🏗️ How it works internally
- Play Vitals core thresholds verified: user-perceived crash 1.09% overall and 8% per device
- user-perceived ANR 0.47% overall and 8% per device
- excessive partial wake locks 5% with over 2h non-exempt wakelock in 24h
- users perceive startup, smoothness, input latency, battery, and install size
- release builds and p95/p99 matter.

### Example
```kotlin
// Wrong: optimize by intuition and hide work behind a splash.
fun badStartup() { Thread.sleep(800); keepSplashVisible = true }

// Right: mark, measure, defer non-critical work, and benchmark the path.
inline fun <T> measured(name: String, block: () -> T): T = trace(name) { block() }
fun onFirstUsefulContent() { reportFullyDrawn() }
```

### ⚠️ Caveats & gotchas
- Debug builds, emulators, warm devices, and flagship phones routinely hide production regressions.
- Averages hide p95/p99 and low-end device pain.
- Tool overhead can perturb measurements; confirm with a second method.

### 🧠 Misconceptions
- “Fast on my phone means fast.” Real users include low-RAM, hot, throttled, fragmented devices.
- “One profiler answers everything.” Startup, frames, memory, power, and size need different evidence.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons | |---|---|
| Turns vague slowness into evidence | Requires release-device discipline |
| Links engineering to Play Vitals and business impact | Can be noisy without baselines |
| Guards regressions in CI | Benchmarks need maintenance |

### 🎯 When to use / avoid
| Use | Avoid / use instead | |---|---|
| Use for every user-visible performance claim | Avoid optimizing without a measured symptom |
| Use release/profileable builds and real devices | Avoid emulator numbers as product truth |
| Use benchmarks to prevent regressions | Avoid one-off stopwatch tests |

### 🔍 How to observe it
- Perfetto, Android Studio Profiler, Macrobenchmark, Microbenchmark, JankStats, LeakCanary, `dumpsys meminfo`, APK Analyzer, and Play Vitals.
- Add stable `androidx.tracing` sections around user-visible work.

📚 **References**
<https://developer.android.com/topic/performance> · <https://developer.android.com/topic/performance/vitals> · <https://developer.android.com/topic/performance/baselineprofiles> · <https://developer.android.com/topic/performance/jankstats> · <https://square.github.io/leakcanary/>

---

## App startup

**In one line:** Cold start is Zygote fork to first/full display; remove work from the critical path.

### 🏗️ How it works internally
- Cold, warm, hot definitions
- cold timeline Zygote fork -> process create -> Application class load -> ContentProvider init -> Application.onCreate -> Activity launch -> first frame -> TTID and TTFD via reportFullyDrawn
- measure with adb shell am start -W, Macrobenchmark StartupTimingMetric, Play Vitals
- fixes include androidx.startup, lazy DI, IdleHandler/background deferral, light Application.onCreate, SplashScreen API and keep-on-screen anti-pattern, class loading, dex layout, startup profiles, MultiDex historical.



### 🔬 Cold-start optimisation: end-to-end walk

**Symptom:** Play Vitals shows p50 cold start ~2.4 s; team target <1.5 s.

#### Step 1 — Baseline measurement

```bash
# -W blocks until the activity is fully launched and returns timing.
adb shell am start -W com.example.app/.MainActivity
```
Typical output (release build, Pixel 6a):
```
Status: ok
Activity: com.example.app/.MainActivity
ThisTime: 2381
TotalTime: 2381     ← cold start = 2 381 ms
WaitTime: 2406
```
`TotalTime` = time from process fork to first frame. `ThisTime` = time for the final activity. `WaitTime` includes the system shell overhead; ignore it.

Macrobenchmark for reproducible CI numbers:
```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        compilationMode = CompilationMode.None,   // no AOT; measures JIT path
        startupMode = StartupMode.COLD,            // kills process before each run
        iterations = 10
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```
Baseline: `timeToInitialDisplayMs` p50 = 2 390 ms, p90 = 2 910 ms.

#### Step 2 — Perfetto trace: identifying the culprit

Capture with `adb shell perfetto -c /data/misc/perfetto-configs/app-start.cfg -o /data/misc/perfetto-traces/trace` and open in ui.perfetto.dev.

Reading the trace:
1. Find the **Zygote fork** slice on the system-server track; this is t=0.
2. Jump to the app process; the `bindApplication` slice on the main thread starts immediately after the fork.
3. Look for **`ContentProvider.onCreate`** slices inside `bindApplication` — they run before any app code. In this trace three stand out:
   - `AnalyticsSdkProvider.onCreate` — **620 ms** (initialises Room DB + downloads remote config)
   - `LoggingProvider.onCreate` — **190 ms** (reads SharedPreferences synchronously on disk)
   - `ImageLoaderProvider.onCreate` — **95 ms** (decodes a config bitmap from assets)
4. `Application.onCreate` itself is only 84 ms; the **three providers account for 905 ms**, more than half the total start time.

#### Step 3 — Fix: App Startup library

Replace the three library `ContentProvider` initialisers with AndroidX Startup (lazy/manual mode):

```xml
<!-- AndroidManifest.xml: remove the three <provider> entries.
     Keep only InitializationProvider from androidx.startup.  -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <!-- No <meta-data> entries = nothing auto-initialises -->
</provider>
```

```kotlin
// AnalyticsInitializer.kt
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics =
        Analytics.deferredInit(context)   // lightweight stub; real init is async
    override fun dependencies() = emptyList<Class<out Initializer<*>>>()
}

// Application.onCreate — defer heavy SDK init to after first frame
override fun onCreate() {
    super.onCreate()
    Timber.plant(if (BuildConfig.DEBUG) Timber.DebugTree() else CrashReportingTree())

    // Post to the main IdleHandler so init runs after the first frame is committed.
    Looper.myQueue().addIdleHandler {
        AppInitializer.getInstance(this)
            .initializeComponent(AnalyticsInitializer::class.java)
        false   // remove the handler after one execution
    }
}
```

`ImageLoader` and `Logging` also move to `IdleHandler` init; `LoggingProvider` is replaced by a lightweight `Timber` plant that does not touch disk.

#### Step 4 — Re-measure

```bash
adb shell am start -W com.example.app/.MainActivity
# TotalTime: 1187
```
Macrobenchmark after fix:
```
timeToInitialDisplayMs  p50 = 1 195 ms   p90 = 1 420 ms
```
**Result:** −1 195 ms at p50 (−50%), now within the <1.5 s target. `reportFullyDrawn()` TTFD is p50 = 1 840 ms — the feed render is a second-pass optimisation but not blocking the launch target.

---

## Baseline Profiles & Startup Profiles

**In one line:** Baseline profiles precompile hot code; startup profiles improve launch dex layout.

### 🏗️ How it works internally
- AOT/JIT/dex2oat mechanics
- ProfileInstaller and baseline-prof.txt in APK/AAB
- install-time dexopt
- typical 20-40% startup and jank wins but measure
- generate with BaselineProfileRule and AGP baseline profile plugin
- startup profiles for dex layout
- verify with adb shell dumpsys package dexopt and ProfileVerifier
- release builds only and ignored in debug.

---

## Jank & rendering

**In one line:** Jank is missed frame deadlines across input, UI, RenderThread, GPU, and SurfaceFlinger.

### 🏗️ How it works internally
- Pipeline input -> animation -> measure/layout -> draw -> sync -> RenderThread -> GPU -> SurfaceFlinger -> display
- vsync
- frame deadlines 60/90/120 Hz are 16.6/11.1/8.3 ms
- FrameMetrics and JankStats
- Choreographer skipped-frame logs
- GPU overdraw
- hardware layers
- missed vsync vs long frames vs frozen frames over 700 ms
- Play Vitals rendering thresholds.

---

## Tracing & profiling

**In one line:** Perfetto and profilers show where time, memory, Binder, CPU, and GC went.

### 🏗️ How it works internally
- Perfetto trace recording and UI
- main thread state, Binder, CPU frequency, GC, Frame Timeline
- androidx.tracing trace blocks and Trace.beginSection
- systrace historical
- Android Studio CPU/Memory/Energy/Network
- sampling versus instrumented traces
- simpleperf
- method tracing overhead can mislead.

---

## Benchmarking

**In one line:** Microbenchmark isolates functions; Macrobenchmark measures journeys on devices.

### 🏗️ How it works internally
- Microbenchmark benchmark-junit4, warmup, JIT, locked clocks, BlackHole
- Macrobenchmark StartupTimingMetric, FrameTimingMetric, TraceSectionMetric, MemoryUsageMetric, CompilationMode None/Partial/Full, StartupMode COLD/WARM/HOT, iterations and variance
- real devices
- emulator numbers lie
- CI regression thresholds.

---

## Memory

**In one line:** Android memory is ART heap plus native, graphics, code, stacks, and shared pages.

### 🏗️ How it works internally
- ActivityManager.getMemoryClass and largeHeap caps
- onTrimMemory and onLowMemory levels
- dumpsys meminfo line-by-line PSS/RSS/USS and Private Dirty
- MemoryInfo
- LMKD and oom_adj order foreground < visible < perceptible < service < cached < empty
- why apps restart when users return.

---

## Garbage collection on ART

**In one line:** ART GC is optimized, but allocation storms still cause jank.

### 🏗️ How it works internally
- Generational concurrent copying GC
- TLAB allocation
- allocation-in-loop causing GC pauses
- Runtime.gc anti-pattern
- weak/soft/phantom references
- SoftReference caches bad on ART
- finalizers anti-pattern
- Cleaner
- large object allocation and fragmentation
- deeper internals in chapter 19.

---

## Memory leaks

**In one line:** A leak is a dead object reachable from a GC root.

### 🏗️ How it works internally
- Canonical leak catalogue: inner Handler, AsyncTask, listeners, static Context/View/Activity, singleton Activity context, unregistered receivers/listeners/ContentObservers, Fragment observing with this instead of viewLifecycleOwner, ViewBinding not nulled, Rx not disposed, coroutine scopes not cancelled or GlobalScope, wrong ComposeView ViewCompositionStrategy, animations/ValueAnimator, WebView, ThreadLocal, framework InputMethodManager
- LeakCanary ObjectWatcher, WeakReference, ReferenceQueue, delayed retry, GC, Debug.dumpHprofData, Shark, shortest strong path from GC root, ~~~ markers, leaking YES/NO/UNKNOWN, library fingerprints
- debugImplementation only
- custom watching
- instrumentation CI
- Studio heap dump, Leaks tab, dominator tree, retained vs shallow, hprof-conv, MAT.



### 🔬 LeakCanary trace: reading a heap-dump leak step by step

Scenario: LeakCanary fires a notification — "1 Retained Object Detected" — during a back-stack navigation test on API 33. Heap dump is triggered after `onDestroy` when a `WeakReference` to `DetailActivity` has not been cleared within the 5-second watch threshold.

**LeakCanary logcat output (condensed):**
```
====================================
HEAP ANALYSIS RESULT
====================================
1 APPLICATION SUSPECTS

┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄
  Class name: com.example.detail.DetailActivity
  Leaking: YES (Activity#mDestroyed is true)
  Retaining 2.4 MB in 1 object
  key = 6f2a8c1d

GC ROOT thread (id=1, name=main)
├─ android.os.Looper
│    Looper#mQueue
├─ android.os.MessageQueue
│    MessageQueue#mMessages
├─ android.os.Message
│    Message#callback          ← strong reference to a Runnable
├─ com.example.feed.FeedFragment$refreshData$1  (lambda)
│    FeedFragment$refreshData$1#this$0   ← lambda captured outer instance
├─ com.example.feed.FeedFragment
│    ~~~ FeedFragment#mActivity          ← SUSPECT
└─► com.example.detail.DetailActivity
    Leaking: YES (Activity#mDestroyed is true)
====================================
```

**Reading the trace line by line:**

| Symbol | Meaning |
|---|---|
| `└─ FieldName` | Strong reference edge keeping the next object alive |
| `~~~` | LeakCanary's fingerprint of the most likely root cause field |
| `Leaking: YES` | Object is past its intended lifetime (`mDestroyed == true`, view detached, etc.) |
| `Leaking: UNKNOWN` | LeakCanary cannot determine if the object should still be alive |
| `Leaking: NO` | Object is expected to still be alive (e.g., `Application`) |
| `Retaining X MB` | Total heap reachable only through this leaked object |

**Interpretation, node by node:**

1. **GC root: main thread → Looper → MessageQueue → Message** — a `Message` is still in the queue and has not been dispatched. It holds a Runnable via `Message#callback`.
2. **Lambda `FeedFragment$refreshData$1` captures `this$0 = FeedFragment`** — `refreshData()` used `handler.postDelayed({ ... }, 500)` with an anonymous lambda, which captured `this` (the FeedFragment) implicitly.
3. **`FeedFragment#mActivity` is the suspect** — the Fragment's `mActivity` field points to `DetailActivity`. This field is normally cleared in `Fragment.onDetach()`, but the Fragment was never detached because the back stack was popped while the Fragment was still in the pending-transaction queue.
4. **`DetailActivity` is leaking** — `mDestroyed == true` confirms Android destroyed it, but the object is still strongly reachable, preventing GC.
5. **2.4 MB retained** — the Activity's entire View tree (RecyclerView, Drawable cache, bitmaps loaded by Glide into ImageView targets) is kept alive by this one reference chain.

**Fix: use `viewLifecycleOwner`-scoped coroutines**

```kotlin
// Before (leaking): anonymous lambda captures `this` (FeedFragment);
// if postDelayed fires after Fragment is detached, Activity leaks.
private fun refreshData() {
    handler.postDelayed({
        adapter.submitList(fetchItems())
    }, 500)
}

// After (fixed): coroutine is cancelled automatically on onDestroyView;
// no reference is held past the Fragment view lifecycle.
private fun refreshData() {
    viewLifecycleOwner.lifecycleScope.launch {
        delay(500)
        adapter.submitList(fetchItems())
    }
}
```

Also clear bindings explicitly:
```kotlin
private var _binding: FragmentFeedBinding? = null
override fun onDestroyView() {
    super.onDestroyView()
    _binding = null   // drop all view references; prevents ViewBinding leak
}
```

---

## Battery & network efficiency

**In one line:** Battery performance is wakelocks, batching, radio state, and scheduling.

### 🏗️ How it works internally
- PARTIAL_WAKE_LOCK and abuse
- doze-aware scheduling
- batching network
- JobScheduler constraints
- Battery Historian and dumpsys batterystats
- RRC radio tail and why chatty small requests cost more than one batch
- Play Vitals excessive wakeup and stuck wakelock metrics.

---

## App size

**In one line:** Size affects install conversion and update friction.

### 🏗️ How it works internally
- APK vs AAB
- dex, native libs, resources, assets
- R8 shrinking
- resource shrinking
- WebP, AVIF, vectors
- ABI/density/language splits
- on-demand assets
- APK Analyzer workflow
- size versus install conversion
- build mechanics in chapter 16.

---

## A performance workflow

**In one line:** Measure, profile, hypothesize, fix, re-measure, guard with CI.

### 🏗️ How it works internally
- Symptom to tool table: slow startup -> Macrobenchmark/Perfetto -> providers/DI/disk
- scroll jank -> JankStats/Frame Timeline -> allocations/layout/image decode
- LMK -> Vitals/meminfo -> caches/bitmaps
- ANR -> trace/StrictMode -> main IO/Binder/locks
- battery -> batterystats -> wakelock/wakeups
- size -> APK Analyzer -> resources/native/dex.

---

## Precise definitions and end-to-end internals

| Term | Precise definition | Informal gloss | Senior caveat |
|---|---|---|---|
| **Cold start** | Launch when no app process exists, so the system must fork from Zygote and initialize the process | Full process launch | Includes provider initialization before `Application.onCreate` |
| **Warm start** | Process exists but the target Activity must be recreated or brought forward | Half launch | Still can be slow if Activity inflation/composition is heavy |
| **Hot start** | Existing Activity/task state can be resumed with minimal recreation | Resume | Can still jank if `onResume` blocks or recomposition is expensive |
| **TTID** | Time to initial display: first frame drawn for launch | First pixels | Can be a skeleton and not usable |
| **TTFD** | Time to full display: app-defined full readiness reported with `reportFullyDrawn()` | Actually useful | Do not call it early to game metrics |
| **AOT** | Ahead-of-time compilation before execution, commonly during install/dexopt using profiles | Precompiled hot code | Trades install/storage work for runtime speed |
| **JIT** | Runtime compilation after observing hot methods | Learns as user runs | First users/first launches pay interpretation/warmup cost |
| **Interpreted** | Executing bytecode without compiled native code for that method | Slow path | Debug/profile state changes behavior |
| **Jank** | A frame that misses its expected presentation deadline | Visible stutter | Different from ANR; a 30 ms frame can jank without a 5 s hang |
| **Frozen frame** | A very long frame, commonly tracked as >700 ms in Android vitals docs | Looks frozen | Not identical to ANR; input may still eventually return |
| **Memory leak** | Object reachable from a GC root after its intended lifetime | Dead thing still retained | Different from retention (intentional cache) and churn (short-lived allocations) |
| **Stable vs immutable** | Stable means changes are observable/predictable to Compose; immutable means public state cannot change after construction | Compose skip contract vs value property | Immutable implies stable-ish, but stable can be mutable with observable state |

### End-to-end call walks

#### Cold start to first frame

1. ActivityManager decides the process is needed and asks Zygote to fork a new app process.
2. The child process initializes ART state, loads the app package, creates `ActivityThread`, and binds the application.
3. Manifest `ContentProvider`s are installed before `Application.onCreate`, which is why library providers are startup-critical.
4. `Application.onCreate` runs on the main thread; disk reads, DI graph creation, SDK initialization, and class loading here block launch.
5. Activity launch creates the Activity, inflates Views or performs initial Compose composition, and schedules traversal through `ViewRootImpl`/`Choreographer`.
6. The first drawn frame marks TTID; the app should call `reportFullyDrawn()` only when meaningful content is ready for TTFD.

#### LeakCanary leak detection

1. A lifecycle callback says an Activity/Fragment/View should be gone, so `ObjectWatcher` stores a keyed `WeakReference` plus `ReferenceQueue`.
2. LeakCanary waits, checks whether the reference was enqueued, and may trigger a GC retry.
3. If still retained, it dumps HPROF with `Debug.dumpHprofData`.
4. Shark parses the heap graph, identifies GC roots, excludes known library leaks, and computes the shortest strong reference path.
5. The leak trace marks references with `~~~` and labels objects as `leaking: YES`, `NO`, or `UNKNOWN` so you can find the ownership bug.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `NotificationCompat.Builder`-style performance config objects | [Builder](../android-design-patterns/03-creational-patterns.md#builder) ✅ | Many optional knobs produce one immutable-ish product | Builder = config builder; Product = benchmark/profile/notification config; Director = test/app code |
| `BaselineProfileRule` journey | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | The rule owns measurement scaffolding while the test supplies scenario steps | Template = benchmark rule; primitive operations = `startActivityAndWait`, navigation actions; hook = test lambda |
| `JankStats.OnFrameListener` | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) ✅ | Listener receives frame data from the tracked Window pipeline | Subject = `JankStats`; Observer = `OnFrameListener`; event = `FrameData`; ownership = Activity holds JankStats |
| `PerformanceMetricsState` | [Context Object](../android-design-patterns/06-architectural-patterns.md) 🟡 | Carries current UI state so later frame reports can be interpreted | Context = metrics state holder; clients = UI components; consumer = JankStats listener |
| LeakCanary `ObjectWatcher` | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) + reachability probe 🟡 | It watches lifecycle-end objects via weak refs; not Observer in the event-callback sense after registration | Subject-ish = watched object; Observer = `ObjectWatcher`; signal = ReferenceQueue enqueue |
| Image/memory caches | [Cache / Flyweight](../android-design-patterns/04-structural-patterns.md#flyweight) 🟡 | Shared decoded resources reduce repeated allocation and decode cost | Flyweight = bitmap/resource; factory/cache = image loader; client = UI; key = URL/resource ID |
| `ActivityManager.getMemoryClass()` decision | **not** a Singleton despite `Application` access | The OS manages process/application lifetime; app code should not treat global state as safe storage | Owner = system process; client = app; dependency should point to `applicationContext`, not Activity |
| APK/AAB split delivery | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | Delivery chooses ABI/density/language/feature split policy per device | Context = Play delivery; Strategies = split dimensions; Product = device-specific install set |

```mermaid
flowchart LR
Activity --> JankStats
JankStats --> FrameData
UI[UI components] --> PerformanceMetricsState
FrameData --> Reporter[Analytics / log aggregation]
ObjectWatcher --> WeakReference
WeakReference --> ReferenceQueue
ReferenceQueue --> Shark[Heap graph analysis]
```

> 🧠 Naming trap: `BitmapFactory` is a static factory utility, not GoF Factory Method. A memory leak is not the same as high memory churn: churn allocates and dies quickly; a leak remains reachable from a root.

---
## 🎤 Senior-level questions

**Q:** Why does Android separate TTID and TTFD?  
**A:** TTID measures the first frame, while TTFD is the app's assertion that useful content is ready via `reportFullyDrawn()`. The split exists because a fast skeleton and a usable screen are different user experiences. Internally, startup travels through Zygote fork, provider initialization, `Application.onCreate`, Activity creation, and first traversal. The caveat is that calling `reportFullyDrawn()` early only corrupts your metric; it does not make the app faster.

**Q:** Why do Baseline Profiles help release builds but not debug builds?  
**A:** Baseline Profiles feed ART/dexopt with hot methods/classes so code can be compiled or laid out before runtime. Debug builds often disable or alter optimization, use different classpaths, and are not representative of install-time profile consumption. `ProfileInstaller` packages the profile and supported devices apply it during installation or later optimization. The trade-off is maintaining representative journeys and verifying installation with `ProfileVerifier` or `dumpsys package dexopt`.

**Q:** Production bug: startup regressed by 600 ms after adding an SDK. How do you prove the cause?  
**A:** Capture a Macrobenchmark startup run and a Perfetto app-start trace before and after. Look for new manifest `ContentProvider` initialization, class loading, disk I/O, or SDK work in `Application.onCreate`. Many SDKs initialize through providers before your application code, so code review may miss the cost. Fix with AndroidX Startup, lazy initialization, provider removal if supported, or moving non-critical work after first frame/idle.

**Q:** Production bug: users report freezes, but crash rate is flat. What do you inspect?  
**A:** Distinguish jank, frozen frames, and ANRs. Use Play Vitals rendering metrics, JankStats field data, and Perfetto Frame Timeline to see long frames; use ANR traces only if the system detected timeout thresholds. A frozen frame over ~700 ms can feel like a hang without producing an ANR dialog. Common causes are main-thread I/O, bitmap decode, layout explosions, GC, shader compilation, or CPU starvation.

**Q:** Why is `Runtime.gc()` almost always wrong as a memory fix?  
**A:** ART already schedules GC based on allocation pressure, heap state, and collector heuristics. Forcing GC can add pauses on the critical path and does not make leaked objects unreachable. If memory is high because of a cache, trim the cache; if it is a leak, remove the strong reference path. The caveat is that test tools may force GC to prove reachability, but app logic should not depend on it.

**Q:** How do you read `dumpsys meminfo` like a senior engineer?  
**A:** Start with PSS for proportional total footprint, then inspect Private Dirty because it is memory only your process can free. Split Java heap, native heap, graphics, code, stack, and other categories instead of blaming one bucket. Compare before/after navigation loops and after `onTrimMemory`. The caveat is that graphics/native allocations may dominate while Java heap looks healthy.

**Q:** Why does LeakCanary compute the shortest strong path from a GC root?  
**A:** A leak exists only if the object remains strongly reachable from a GC root after its lifetime. The shortest path is usually the most actionable ownership chain, such as Thread → MessageQueue → Runnable → Activity. LeakCanary uses `WeakReference`, `ReferenceQueue`, HPROF dump, and Shark heap analysis to find that path. The caveat is that known framework/library leaks may be mitigated or excluded rather than fixed in app code.

**Q:** When do Microbenchmark results mislead you?  
**A:** They mislead when the user problem is system-level: startup, scrolling, Binder, IO, GPU, or thermal behavior. Microbenchmark is excellent for isolated pure-ish functions with warmup and `BlackHole`, but it cannot model Activity launch or frame deadlines. Use Macrobenchmark for journeys and Perfetto for causality. Also beware CPU scaling and emulator artifacts.

**Q:** Why is memory churn different from a memory leak?  
**A:** Churn is rapid allocation and collection of short-lived objects; it creates GC pressure and jank but may not grow retained heap. A leak is unintended reachability from a GC root after an object should be dead; it grows retained memory over navigation or time. The tools differ: allocation tracking and Perfetto GC slices for churn, LeakCanary/heap dumps for leaks. A screen can suffer from both.

---
## ✅ Best practices checklist

- Measure release builds on real devices.
- Track TTID and TTFD honestly.
- Keep Application.onCreate minimal.
- Consolidate startup ContentProviders.
- Generate and verify Baseline Profiles.
- Use Perfetto before guessing.
- Use Macrobenchmark and Microbenchmark appropriately.
- Watch p95/p99 and bad device models.
- Avoid allocation in frame loops.
- Respond to onTrimMemory.
- Do not use Runtime.gc as a fix.
- Install LeakCanary only in debug.
- Observe Fragment views with viewLifecycleOwner and clear bindings.
- Cancel animations/listeners/scopes.
- Batch network and avoid wakelock abuse.
- Use APK Analyzer for size work.
- Guard fixes with CI thresholds.

**Next:** [15 · Crashes, ANRs & Observability →](15-crash-anr-and-observability.md)

