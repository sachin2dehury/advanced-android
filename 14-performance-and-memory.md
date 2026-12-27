# 14 · Performance, Memory & Leaks

> "It feels slow" is where every performance problem starts, and it is not something you can fix. This chapter takes one slow screen, turns the complaint into a number, finds the line of code behind the number, fixes it, and proves the fix. Everything after that is a wider set of numbers and better ways to find the line.

You need the main thread and the frame from chapters 00 and 13, a little Compose from chapter 04, and coroutines from chapter 03. The sections on older screens use Fragments and `RecyclerView` from chapters 07 and 08.

1. **Start here:** [one slow screen](#-beginner-mental-model--60-second-intuition), measured, explained and fixed, and then its memory leak.
2. **Speed:** [What to measure](#the-performance-mental-model) · [Reading a trace](#tracing--profiling) · [Jank](#jank--the-frame-pipeline) · [Start-up](#app-startup) · [Benchmarking](#benchmarking) · [Baseline Profiles](#baseline-profiles--startup-profiles)
3. **Memory:** [Where it goes](#memory-model-on-android) · [Garbage collection](#art-garbage-collection) · [The leak catalogue](#memory-leaks--the-catalogue) · [LeakCanary](#leakcanary-internals) · [Heap dumps](#heap-dump-analysis-without-leakcanary) · [The low-memory killer](#the-low-memory-killer) · [Memory Limiter](#android-17-memory-limiter)
4. **Other costs:** [Battery & network](#battery--network-efficiency) · [App size](#app-size)
5. **Putting it together:** [A workflow](#a-performance-workflow) · [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do the opening, then subsections 1 to 3 of *What to measure*, *Reading a trace*, *Jank*, *Start-up*, *Where it goes* and *The leak catalogue*, then the workflow and the exercises. Come back for the rest when you have a real trace or heap dump in front of you.

Checked in December 2026 against Android 17 (API 37), Benchmark 1.5.0, `metrics-performance` 1.0.0, Tracing 2.0.5 and LeakCanary 2.14, the latest stable version. Measurements in the worked examples are illustrative; yours will differ. Commands containing `| grep` run as written on macOS and Linux; on Windows, put everything after `adb shell` in double quotes so that `grep` runs on the phone.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The complaint: "the list jumps"

A food-delivery app shows a list of dishes. Each row has a photo and a name.

```kotlin
@Composable
fun DishRow(dish: Dish) {
    val photo = remember(dish.id) {
        BitmapFactory.decodeFile(dish.photoPath).asImageBitmap()
    }
    Row(Modifier.padding(12.dp)) {
        Image(photo, contentDescription = null, modifier = Modifier.size(72.dp))
        Text(dish.name)
    }
}
```

On the developer's new phone it looks fine. A tester with a three-year-old mid-range phone says that the list jumps while scrolling. Both are telling the truth.

### Step 1: turn "it jumps" into a number

The display shows a new picture, a **frame**, at a fixed rate. At 60 per second, a new one is due every 1000 ÷ 60 ≈ 16.7 ms. If yours is not ready, the old one stays up and the movement stutters. A late frame is called **jank**.

Android counts late frames for you. Build the release version (a debug build is slower in uneven ways), put it on the *tester's* kind of phone, scroll for half a minute, and ask:

```bash
adb shell dumpsys gfxinfo com.example.delivery
```

```text
Total frames rendered: 412
Janky frames: 96 (23.30%)
50th percentile: 9ms
90th percentile: 61ms
95th percentile: 89ms
99th percentile: 125ms
```

A **percentile** says how many frames were at least this quick. Half of them took 9 ms or less, which is good. But one in ten took 61 ms or more, long enough for the display to show the same picture three or four times. The average would have hidden that, and the user feels the slowest frames, not the average one.

Now there is a goal: bring the 90th percentile under 16.7 ms.

### Step 2: see where the time goes

Guessing is tempting here ("it must be the shadow"). Record what the phone was doing instead. A **trace** is such a recording: for every thread, what it was doing at each moment. In Android Studio choose *Profiler ▸ Capture System Activities*, scroll for a few seconds and stop.

Two preparations make the recording readable. Add the library `androidx.compose.runtime:runtime-tracing`, and composables appear by name (Android 11 and later). And give your own work a name by wrapping it: `trace("decodeFile") { BitmapFactory.decodeFile(…) }`, from `androidx.tracing`.

A trace looks like a sheet of music. Time runs from left to right. Each thread has its own row. A coloured bar, called a **slice**, is one piece of work: its left edge is when it began, its length is how long it took, and slices below it are the smaller pieces it was made of. Around one of the jumps you would see this:

```text
time (ms)      0         16.7       33.3       50.0       66.7
display        |  due    |  missed  |  missed  |  missed  |
main thread    [ Choreographer#doFrame ........ 58 ms ]
                 [ compose: DishRow ........ 55 ms ]
                   [ decodeFile ........ 52 ms ]
RenderThread                                          [3]
```

Read it from the top. The frame's work on the main thread is one bar 58 ms long. Below it is the reason: nearly all of it is one row being composed, and nearly all of *that* is decoding a photo. The graphics thread then needs 3 ms, which makes 61 in total, the number from step 1. Between jumps, the bars are short, because rows already on the screen do not decode anything.

You did not have to know Compose's internals to read this. You looked for the frame that was too long, and followed the longest bar down.

### Step 3: explain it

Why does a photo of 72 dp take 52 ms? Because the *file* is not 72 dp. It came from a phone's camera and is 4000 × 3000 pixels. **Decoding** turns the compressed file into a plain grid with four bytes for each pixel, and that grid takes

4000 × 3000 × 4 = 48,000,000 bytes, about 48 MB,

for a picture shown at 216 × 216 pixels on this phone. It is done on the main thread, while the display is waiting.

So there are two mistakes, and they need two repairs: the work is far too big, and it is done by the wrong thread.

### Step 4: fix it

`BitmapFactory` can skip pixels while it decodes. `inSampleSize = 8` keeps every eighth pixel in each direction, which gives 500 × 375. That is still more than 216, and needs 500 × 375 × 4 = 750,000 bytes, 64 times less.

```kotlin
fun decodeSmall(path: String, targetPx: Int): Bitmap? {
    val size = BitmapFactory.Options().apply { inJustDecodeBounds = true }
    BitmapFactory.decodeFile(path, size)          // reads only the width and height

    var sample = 1
    while (size.outWidth / (sample * 2) >= targetPx &&
        size.outHeight / (sample * 2) >= targetPx
    ) sample *= 2                                 // 1, 2, 4, 8

    return BitmapFactory.decodeFile(path, BitmapFactory.Options().apply { inSampleSize = sample })
}

@Composable
fun DishRow(dish: Dish) {
    val px = with(LocalDensity.current) { 72.dp.roundToPx() }
    val photo by produceState<ImageBitmap?>(null, dish.photoPath, px) {
        value = null                              // forget the photo of the previous dish
        value = withContext(Dispatchers.IO) { decodeSmall(dish.photoPath, px)?.asImageBitmap() }
    }
    Row(Modifier.padding(12.dp)) {
        Box(Modifier.size(72.dp)) {               // the space is reserved, so nothing jumps later
            photo?.let { Image(it, contentDescription = null) }
        }
        Text(dish.name)
    }
}
```

`produceState` starts a coroutine for the row and stops it when the row leaves the screen. The photo now appears a moment after the text, and the list never waits for it. In a real app you would let an image library such as Coil do both things, plus a cache ([chapter 12](12-networking-serialization-images.md)). Writing it once shows you what the library is for.

### Step 5: prove it, and keep it

Same phone, same build type, same scroll:

```text
Total frames rendered: 420
Janky frames: 9 (2.14%)
50th percentile: 7ms
90th percentile: 12ms
99th percentile: 22ms
```

The goal is reached. Without this step, "I moved it to another thread" is only a belief.

One more thing is missing. In six months somebody will add a new row type and the list will jump again. A **benchmark** in the automatic build can scroll this list on a real phone for every change and fail if the number gets worse. That is what [Benchmarking](#benchmarking) is about.

### The second complaint: "after a while it closes itself"

The same tester turns the phone back and forth while reading. After some minutes the app is sluggish, and once it disappears. The scrolling is smooth now, so this must be something else.

Ask how many screens are in memory. The app has one open:

```bash
adb shell dumpsys meminfo com.example.delivery
```

```text
 Objects
               Views:      312         ViewRootImpl:        1
         AppContexts:        8           Activities:        6
```

Six Activities. The user turned the phone five times. Each turn creates a new Activity (chapter 07), and the five old ones should be gone.

Who removes old objects? The **garbage collector**, part of the runtime. It does not ask whether an object is still useful, because it cannot know. It starts from a few places that are certainly in use, called **GC roots**: running threads, and the static fields of loaded classes. From there it follows every reference. Whatever it can reach stays, and everything else is removed.

So something still refers to the old Activities. Here it is:

```kotlin
object CartEvents {
    val listeners = mutableListOf<(Int) -> Unit>()
}

class FeedActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        CartEvents.listeners += { count -> showBadge(count) }
    }
}
```

`showBadge` is a method of the Activity, so the lambda holds the Activity. The list holds the lambda. The list belongs to an `object`, which lives as long as the process. That is the path:

```text
CartEvents (static, always alive)
  └─ listeners
      └─ the lambda
          └─ FeedActivity, closed ten minutes ago, with its 50 views
```

An object that can still be reached although its life is over is a **memory leak**. The collector is right to keep it, and your code is wrong to point at it. The repair is to let go when the screen goes:

```kotlin
class FeedActivity : ComponentActivity() {
    private val onCartChanged: (Int) -> Unit = { count -> showBadge(count) }

    override fun onStart() { super.onStart(); CartEvents.listeners += onCartChanged }
    override fun onStop() { CartEvents.listeners -= onCartChanged; super.onStop() }
}
```

(The lambda is kept in a property because `-=` must be given the same object that was added.) Turn the phone five times again, and `Activities:` says 1. It may take a moment, because the collector runs when it wants to.

You did not have to find that path by reading code. A tool named **LeakCanary** watches for closed screens that stay in memory and prints the path for you.

### The whole method

Both stories had the same shape:

```mermaid
flowchart LR
  A["Complaint"] --> B["Measure<br/>one number"]
  B --> C["Look<br/>trace or heap"]
  C --> D["Explain<br/>in one sentence"]
  D --> E["Fix<br/>one thing"]
  E --> F["Measure again"]
  F -->|"not enough"| C
  F -->|"good"| G["Guard<br/>a test in the build"]
```

What changes from problem to problem is the number and the tool:

| Complaint | Number | A common goal | First tool |
|---|---|---|---|
| "It takes for ever to open" | Time to the first frame (**TTID**) and to a usable screen (**TTFD**) | Under 1.5 s for a cold start is a sensible target. Google Play calls 5 s excessive | A start-up benchmark, then a trace |
| "It stutters" | Frame time at the 90th and 99th percentile | 16.7 ms at 60 Hz, 11.1 at 90, 8.3 at 120. A frame over 700 ms counts as *frozen* | `gfxinfo`, then a trace |
| "It closes itself", "it gets slower" | Memory of the process, and screens still alive | No closed Activity in memory | `dumpsys meminfo`, LeakCanary |
| "It eats my battery" | Hours for which the app kept the phone awake | Under 2 hours in 24 (Play's limit) | Play Console, Battery Historian |
| "I gave up downloading it" | Download size | As small as is practical; watch the change per release | APK Analyzer, `bundletool` |

The next section is about choosing the number, and about what Google Play measures on your users' phones whether you look or not.

---

## The performance mental model

🟢 **Do this:** pick the user-visible symptom first, then the metric, then the tool. Never the reverse.

### 1 · In one line
Start from what the user complains about, pick the one number that measures it, and only then choose a tool. Google Play measures several of these numbers on your users' phones and can show your app to fewer people if they are bad.

### 2 · The problem it solves
"Is the app fast?" used to be answered by a developer with a new phone, a debug build and an app that was already in memory. All three make the answer wrong. Debug builds switch off optimisations, a new phone hides slow code, and an app that is already loaded skips the slowest part of opening. The team ships, and the first sign of trouble is a review that says "laggy".

Real numbers come from real phones. **Android vitals**, a part of the Google Play Console, collects them from users who agreed to share diagnostics. You need no code for it. A figure there has three parts, and you should ask for all of them before you react to it:

- **What is counted?** For example, a frozen frame or a crash.
- **Out of what?** This is the **denominator**. "1 % crash rate" means something different per launch, per session and per user. For crashes and ANRs, Play counts **daily active users**: one person on one device on one day, however often the app was opened.
- **Over which phones?** An average over all models can hide a disaster on one of them.

An example with numbers. Yesterday 200,000 people used the app, and 1,400 of them saw it crash while using it. That is 1,400 ÷ 200,000 = 0.7 %, under Play's limit of 1.09 %. But 900 of those crashes were on one model with 10,000 users: 9 %, over the limit of 8 % for a single model. The overall figure looks healthy, and on that phone Play may still hide the app or warn people about it.

### 3 · Why it was designed this way
Google wanted a signal that could not be improved by testing on a good phone, that worked across thousands of different devices, and that was fair enough to affect an app's place in the store. That led to two limits for crashes and ANRs: one over all users, which catches faults that hit everybody, and one **per phone model**, which catches faults that appear on one manufacturer's device and would vanish in the average.

### 4 · 🏗️ How it works internally
Phones whose users agreed to it send diagnostics to Google Play, which groups them by app version and phone model. Each metric has its own denominator and period.

The metrics that affect your visibility in the store are called **core vitals**. These are the limits as of December 2026:

| Core vital | Bad from | Counted over |
|---|---|---|
| User-perceived crash rate | **1.09 %** overall, **8 %** on one phone model | daily active users, 28 days |
| User-perceived ANR rate | **0.47 %** overall, **8 %** on one phone model | daily active users, 28 days |
| Excessive partial wake locks | more than **5 %** of sessions in which the locks that count add up to **2 hours or more in 24 hours** | app sessions, 28 days |
| Memory usage | see below | the 90th percentile of each day, 7 days |
| Bitmap memory usage | **200 MB** with a foreground service or in the background, **400 MB** when cached | the same |

The two memory metrics are new, and Play may act on them from **15 February 2027**. *Memory usage* means **anonymous RSS + swap**: memory your app filled itself (objects, native allocations), whether it is in RAM now or compressed in swap. It leaves out code and other content that can be read again from a file. It is judged on Android 13 and later, and the bitmap metric on Android 16 and later. The limit depends on the phone's RAM and on what the app is doing. For ordinary apps (games have higher limits, and phones with less RAM than 4 GB or more than 16 GB have none):

| Phone's RAM | In use on screen | Foreground service or background work |
|---|---|---|
| 4 GB | 2.00 GB | 1.00 GB |
| 6 GB | 2.25 GB | 1.25 GB |
| 8 GB | 2.25 GB | 1.50 GB |
| 12 GB | 3.25 GB | 1.75 GB |
| 16 GB | 4.25 GB | 2.00 GB |

One GB here is 1,024 MB. The RAM classes go by the memory the system can use, so a "4 GB" phone is one with 3,200 to 4,800 MB of it.

These limits are generous. An app that comes near them has a leak or keeps far too many images. The Play page also gives a useful test: if the 99th percentile is 3.5 times the median or more, suspect a leak, because leaks grow with the length of a session while large images raise everybody's figure alike.

From the same date Play also looks at **DEX code optimisation**: an app with 10 MB or more of code should reach 25 % on *each* of three scores, shrinking, optimisation and obfuscation, by using R8 or a similar tool. For games it starts at 50 MB of code ([App size](#app-size)).

The other vitals help you diagnose, and do not affect the store directly:

| Metric | Reported as bad |
|---|---|
| Cold start (the app was not in memory) | first frame after **5 s** or more |
| Warm start (process alive, screen rebuilt) | **2 s** or more |
| Hot start (screen still in memory) | **1.5 s** or more |
| Slow frames / frozen frames | over **16 ms** / over **700 ms** |

Each complaint is produced by a different part of the system and **needs a different tool**. If you remember one thing from this section, let it be this table:

| What the user feels | Metric | Primary tool |
|---|---|---|
| "It takes forever to open" | TTID / TTFD | Macrobenchmark + Perfetto |
| "Scrolling stutters" | frame duration, frozen frames | JankStats + Perfetto Frame Timeline |
| "It ignored my tap" | input latency, ANR | Perfetto, ANR traces (ch. 15) |
| "It eats my battery" | wake-lock hours, wakeups | Battery Historian, `dumpsys batterystats` |
| "I gave up downloading it" | download size | APK Analyzer, `bundletool get-size` |
| "It lost my place" | process death | `ApplicationExitInfo`, `dumpsys meminfo` |

### 5 · Example
Your own measurements answer what Play cannot: *which screen* and *doing what*. This class reports two moments. `reportFullyDrawn()` tells Android that the screen now shows real content. `JankStats`, an AndroidX library, calls you after every frame and says whether it was late. The `sink` is whatever sends events to your analytics.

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
- A healthy global rate can still breach the **8 % per-model** threshold on one manufacturer's device. Always open the per-device breakdown before declaring victory.
- Averages are useless here. A p50 of 900 ms with a p95 of 4 s is a broken app for one user in twenty.
- Every tool perturbs what it measures. Confirm a surprising result with a second, independent method before acting on it.

### 7 · 🧠 Misconceptions
- *"1.09 % is a share of launches."* No — crash and ANR rates are **per daily active user**, not per session or per launch. The 8 % figures are **per phone model**.
- *"One profiler answers everything."* Startup, frames, memory, power and size require different evidence; a CPU profile cannot tell you why the process was killed.
- *"Fast on my phone means fast."* A developer's phone is usually among the fastest your users have.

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
- Core vitals and all limits: <https://developer.android.com/google/play/vitals>
- Memory usage: <https://developer.android.com/google/play/vitals/memory-usage> · bitmaps: <https://developer.android.com/google/play/vitals/bitmap-memory-usage>
- The memory and DEX requirements from February 2027: <https://support.google.com/googleplay/android-developer/answer/18852573>
- <https://developer.android.com/topic/performance/vitals/render>
- <https://developer.android.com/topic/performance/vitals/excessive-wakelock>
- <https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17>
- Play Console Help, "Monitor your app's technical quality with Android vitals" (cited by name).

---

## Tracing & profiling

🟢 **Do this:** capture a Perfetto system trace first. It is the only tool that shows your app, the system, and the hardware on one timeline.

### 1 · In one line
A trace records what every thread on the phone was doing, moment by moment. **Perfetto** is Android's tool for recording and viewing one. With it you read off where the time went instead of guessing.

### 2 · The problem it solves
In the opening, one long bar told the whole story. Often the main thread's bar is long and there is *nothing inside it*. The thread was not working. It was waiting: for the disk, for another thread's lock, for another app, or for a free processor core.

A tool that looks only at your code cannot show that. It says "the method took 80 ms" and lets you optimise the wrong thing. A tool that measures every single method has a second problem: the measuring itself takes time, so a tiny method called ten thousand times looks like the culprit.

A system trace avoids both. It records the kernel's decisions about which thread ran on which core, the frames, calls to other processes, garbage collection, and any slices you name yourself, all on one time line. Its cost is low because it notes the start and end of selected pieces of work, not of every method.

**What a thread was doing** is shown as a thin coloured strip above its slices. In Perfetto it is called the *thread state*, and it is the first thing to look at when a slice is long:

| State | It means | Where to look next |
|---|---|---|
| Running | It was on a core, executing | The slices below: your code is slow |
| Runnable | It wanted a core and got none | Which threads were on the cores? Too many of your own? |
| Sleeping | It was waiting for something | Who woke it at the end? Click the end of the strip |
| Uninterruptible sleep | The kernel was busy for it, often reading storage | A file or database read on this thread |

For your own code to appear by name, you mark it. `trace("Feed.decode") { … }` adds a slice with that name. The example marks the stages of loading a page, so that a slow load says *which* stage was slow.

### 3 · Example
`traceSuspend` is a small helper, defined in subsection 5, for code that can suspend. The ordinary `trace { }` cannot be used there, because a slice must begin and end on the same thread, and a coroutine may continue on another.

```kotlin
// Mark the stages you will later measure in a benchmark.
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

### 4 · Why it was designed this way
A tool that changes the timing it measures is useless for finding a frame that is 3 ms late. So recording an event is only a small write into shared memory, and a separate background process collects the results. The events come from the operating system itself: the kernel's own event log (**ftrace**), Android's named slices (**atrace**), and heap profilers. That is why a trace covers the whole phone and not only your app. The buffer is a **ring**: when it is full, new events overwrite the oldest ones.

### 5 · 🏗️ How it works internally

**Recording.** Android Studio's *Capture System Activities* is enough at first. From a terminal you choose the sources yourself. The Perfetto tracing service manages buffers, `traced_probes` collects kernel ftrace events, and app trace APIs feed named events through Android's tracing bridge. A trace config selects data sources, buffer sizes, and duration:

```bash
# -a: record the named sections of this app. -b: size of the ring buffer.
adb shell perfetto -o /data/misc/perfetto-traces/feed.pftrace -t 20s -b 64mb \
  -a com.example.delivery \
  sched freq idle am wm gfx view binder_driver hal dalvik input res memory
adb pull /data/misc/perfetto-traces/feed.pftrace
```

If your own slices are missing from the result, the `-a` line is the first thing to check. If the beginning is missing, the buffer was too small.

**Key tracks to read, in the order you should read them:**

| Track | Answers |
|---|---|
| **Android App Startups** (derived) | where the launch begins and ends |
| Main thread **thread state** | was it working or waiting? (See the table in subsection 2. Uninterruptible sleep suggests a storage read but does not prove it) |
| **Frame Timeline** (expected vs actual) | which frames missed and whether the app or SurfaceFlinger caused it |
| **Binder transactions** | synchronous IPC stalls; hover to see the server-side slice |
| **CPU frequency / idle** | was the phone hot and slowed down (**throttled**), or was your thread on one of the small, slow cores? |
| **`dalvik`/ART slices** | GC pauses, class loading, JIT compilation |
| Your **custom slices** | the app-level meaning of everything above |

**Custom instrumentation.** A section costs almost nothing while no trace is being recorded, so you can leave them in the release build. Synchronous sections must not span a coroutine suspension, because begin/end must execute on the same thread:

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
- **From users' phones:** `ProfilingManager` lets the system hand your app a trace or heap dump recorded on a real device. API 35 introduced it, API 36 added *triggers* such as an ANR or a fully drawn start-up, and API 37 added cold start, `OutOfMemoryError` and anomalies such as reaching the memory limit. Captures are limited in number, so treat them as samples: <https://developer.android.com/topic/performance/tracing/profiling-manager/trigger-based-capture>

### 11 · 📚 References
- <https://perfetto.dev/docs/>
- <https://developer.android.com/topic/performance/vitals/launch-time>
- AndroidX `androidx.tracing` release notes and the Android Studio profiler documentation (cited by name).

---

## Jank & the frame pipeline

🟢 **Do this:** budget every frame against the display's refresh period, not against a fixed 16.7 ms.

### 1 · In one line
A frame passes through several stages on two of your app's threads, the graphics chip and a system process. Jank means that it was not ready when the display needed it, and the useful question is which stage was late.

### 2 · The problem it solves
In the opening, the main thread was late, and the trace said why. Now suppose a trace in which the main thread finishes in 4 ms and the list still stutters. You could optimise your composables for a week and nothing would improve, because the delay is somewhere else.

A frame is made like something on an assembly line:

1. The **main thread** handles the touch, moves animations, measures and places everything, and *records* what to draw. It does not paint. It writes a list of commands: "this text here, that image there".
2. The **RenderThread**, a second thread in your app, takes that list and turns it into instructions for the graphics chip.
3. The **GPU**, the graphics chip, fills in the pixels.
4. **SurfaceFlinger**, a system process, puts your window together with the status bar and other windows, and shows the result at the next tick.

The time for all of it is one tick of the display: 16.7 ms at 60 Hz, 11.1 at 90, 8.3 at 120. A photo that is too large can be slow in stage 2, where it is copied to the graphics chip. Layers painted on top of each other are slow in stage 3. Neither appears on the main thread at all.

The example shows a custom view that creates needless garbage in every frame, and how to have your users' phones tell you *on which screen* frames were late.

### 3 · Example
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

### 4 · Why it was designed this way
The display's clock does not wait. If nothing new is ready, SurfaceFlinger shows the old picture again. Android 4.1 ("Project Butter") made two changes that still shape everything here. `Choreographer` starts each frame's work on the display's tick, the **vsync**, instead of at any odd moment. And a third buffer was added: while one picture is on the display and one is waiting, a third can already be in the making, so a single late frame does not make the next one late as well. The price is a little more delay between your finger and the picture.

### 5 · 🏗️ How it works internally

One frame, stage by stage:

| # | Stage | Thread | Typical failure |
|---|---|---|---|
| 1 | Input dispatch | main | a touch handler doing I/O |
| 2 | Animation / `Choreographer` callbacks | main | `ValueAnimator` allocating per tick |
| 3 | Measure & layout (in Compose also composition) | main | deep hierarchies, `RelativeLayout` measuring twice, work done while composing |
| 4 | Draw — recording a display list | main | `onDraw` allocating; `Canvas.clipPath` |
| 5 | Sync & upload | main → RenderThread | large bitmap texture uploads |
| 6 | Render — execute display list | RenderThread | shader compilation on first draw |
| 7 | GPU execution | GPU | **overdraw** (painting the same pixel several times), expensive blends |
| 8 | Composition | SurfaceFlinger | too many layers; **buffer stuffing** (finished frames queue up, so each is shown late) |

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

### 6 · ⚠️ Caveats & gotchas
- **Never hard-code 16.7 ms.** On a 120 Hz panel your budget is 8.3 ms, and modern devices switch refresh rate dynamically mid-session.
- `frameData` handed to a `JankStats` listener is reused. Retaining it corrupts later frames.
- JankStats' default heuristic is more tolerant than "one missed vsync" (by default, roughly twice the refresh-period duration). Use Frame Timeline when exact deadline misses matter.
- The listener runs on the main thread on some API levels. Copy only the fields you need and enqueue them to a non-blocking sink; do no I/O or expensive formatting there.
- The *first* frame of a screen is often janky because of shader/pipeline compilation, not your code. Compare steady-state frames.
- `Choreographer`'s "skipped frames" count is computed after the fact and over-reports during process startup and configuration changes.
- Overdraw is a GPU problem: it will not show up as main-thread time. Use the debug GPU overdraw overlay.

### 7 · 🧠 Misconceptions
- *"Jank means the main thread is blocked."* It can equally be the RenderThread (texture upload, shader compile), the GPU (overdraw), or SurfaceFlinger (buffer stuffing).
- *"A frozen frame is an ANR."* No. A frozen frame crosses the rendering threshold; an ANR is raised only when a specific responsiveness deadline is missed.
- *"60 fps is always the target."* Frame deadlines follow the display mode and the rate requested for the content. Read the actual expected timeline rather than hard-coding 16.7 ms.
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

## App startup

🟢 **Do this:** optimise cold start first, then measure warm and hot paths separately rather than assuming the same fix covers them.

### 1 · In one line
Opening an app that is not in memory means creating its process, running start-up code (yours and your libraries'), and drawing a first screen. The time to the first drawn frame is **TTID**, time to initial display. The time until the screen shows real content is **TTFD**, time to full display.

### 2 · The problem it solves
You tap an icon and wait. Two seconds later the app appears. Where did they go? The first instinct is to open `Application.onCreate()`, the first method you wrote. In many apps it accounts for a few hundredths of a second, and the rest has already passed.

One reason is libraries that start themselves. A library that needs setting up would like you not to have to call it. It found a trick: a `ContentProvider`, one of Android's four components, is created automatically at every start, *before* `Application.onCreate()`. So a library puts a provider in its own manifest, the manifests are merged into yours, and its code runs without a line in your project. With ten such libraries, nobody has decided on the slow start, and no code review will find it. A trace will.

Two different numbers are needed because "open" means two things. The system can see when your first frame is drawn, so it measures TTID by itself. It cannot tell an empty skeleton from a real list, so you must say when the content is there. In Compose, use `ReportDrawnWhen { state !is Loading }`. (Do not wait for `items.isNotEmpty()`: a list that is rightly empty would never count as drawn.) In an Activity with views, call `reportFullyDrawn()`.

How much has to be done depends on what is still in memory:

| State | What already exists | What has to happen |
|---|---|---|
| **Cold** | nothing | create the process, load classes, start libraries, `Application`, Activity, first frame |
| **Warm** | the process, often with saved state | create the Activity, first frame |
| **Hot** | the process **and** the Activity | bring it to the front, redraw |

Work on the cold start first. It contains everything the other two do.

### 3 · Example
#### 🔬 An illustrative cold-start fix, end to end

**Symptom:** half of all cold starts take 2.4 s or more. The team wants less than 1.5 s.

**Step 1 — measure.** `-S` stops the app first, so the start is cold. `-W` waits until the launch is finished and prints the times:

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
`TotalTime` runs from the launch request to the first frame of the Activity, in milliseconds. It is the number to watch. `WaitTime` adds the system's own bookkeeping. On Android 9 and lower you also see `ThisTime`, which covers only the last Activity when several launch in a chain.

**Step 2 — look.** Record a trace of the start. On the app's main thread, the first long bar is called `bindApplication`. Under it are the pieces it is made of, and three of them are long. None is your code:

| Provider | Duration | What it was doing |
|---|---|---|
| `AnalyticsSdkProvider.onCreate` | 620 ms | opens a Room database, reads cached remote config |
| `LoggingProvider.onCreate` | 190 ms | synchronous `SharedPreferences` read |
| `ImageLoaderProvider.onCreate` | 95 ms | decodes a config bitmap from `assets/` |

`Application.onCreate` itself is 84 ms. **The three providers cost 620 + 190 + 95 = 905 ms before the app's own `onCreate()` began.**

**Step 3 — explain and fix.** Nothing on the first screen needs analytics, so it can start later. Remove the providers from the merged manifest, describe each library's set-up as an `Initializer` for the AndroidX library `androidx.startup`, and start the non-urgent ones from an `IdleHandler`, a callback that runs when the main thread has nothing to do (chapter 13). Queue-idle timing is best-effort, so the work must also be safe if it runs earlier or much later than expected.

**Step 4 — measure again.** `TotalTime: 1478`, close to the 2381 − 905 = 1476 that the explanation predicted. That agreement matters: a much larger or smaller change would mean the explanation was wrong. A benchmark with ten starts gives a median of 1465 ms. The dishes appear at 2130 ms (TTFD), and loading them is the next piece of work.

The code for step 3 follows. The first class shows that the same waste is just as slow when you write it yourself instead of getting it from providers.

```kotlin
// ❌ Broken: every SDK initialised eagerly, on the main thread, before the first frame.
class EagerDeliveryApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Analytics.initBlocking(this)          // opens a Room DB, reads cached config
        Logging.loadSettings(this)            // synchronous SharedPreferences read
        ImageLoader.decodeConfigBitmap(this)  // decodes a picture from assets/
    }
}

// ✅ Fixed: only what the first frame needs runs now.
class DeliveryApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Timber.plant(if (BuildConfig.DEBUG) Timber.DebugTree() else CrashReportingTree())

        Looper.myQueue().addIdleHandler {
            val startup = AppInitializer.getInstance(this)
            startup.initializeComponent(AnalyticsInitializer::class.java) // starts Logging first
            startup.initializeComponent(ImageLoaderInitializer::class.java)
            false // one-shot: returning false removes the handler
        }
    }
}

// androidx.startup: each initializer names the ones it needs first, and the library
// works out the order. All of them share a single ContentProvider.
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics =
        Analytics.create(context.applicationContext) // cheap; no I/O here

    override fun dependencies(): List<Class<out Initializer<*>>> =
        listOf(LoggingInitializer::class.java)
}
// LoggingInitializer and ImageLoaderInitializer look the same, with no dependencies.
```

```xml
<!-- Remove each provider that an SDK added through its own manifest: this one, and in the
     same way LoggingProvider and ImageLoaderProvider. The names and authorities are in
     app/build/outputs/logs/manifest-merger-*-report.txt. Check the SDK's documentation
     for how to initialise it by hand. -->
<provider
    android:name="com.sdk.analytics.AnalyticsSdkProvider"
    android:authorities="${applicationId}.analytics-init"
    tools:node="remove" />

<!-- If a library already ships an Initializer, stop it from running automatically so that
     you can start it yourself. The InitializationProvider stays. -->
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

### 4 · Why it was designed this way
A tap that shows nothing feels broken, so the system must show *something* at once. It cannot run your code yet, because there is no process, so it draws a starting window (the splash screen) from the theme in your manifest. The app therefore *appears* before it *works*, and one number cannot describe both. That is why there are TTID, which the system measures, and TTFD, which only the app can declare.

### 5 · 🏗️ How it works internally

The cold start in order. For each step you also get the name of its slice in a trace, and what usually makes it slow. **Zygote** is a process that Android prepares when the phone starts, with the common framework classes already loaded. New app processes are copied from it.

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

1. **The system receives the launch** (in `system_server`, `ActivityTaskManagerService`; slice `MetricsLogger:launchObserverNotifyIntentStarted`). It finds no process for the app and asks Zygote for one. Meanwhile it shows a **starting window**, built from your manifest theme. *Slow when* that theme contains a huge bitmap.
2. **Zygote forks** (`Start proc: com.example.app`). The copy shares Zygote's memory until one side changes a page, which is called **copy-on-write** (COW). That is why an Android process starts in tens of milliseconds and not seconds. *Slow on* weak processors under load.
3. **ART starts.** The app's class loader is created and its DEX files, the compiled code, are mapped into memory. If a Baseline Profile was applied, the important code is already machine code (next topic but one).
4. **`bindApplication`** (method `handleBindApplication`). Android creates your `Application` object and then **installs every `ContentProvider` in the merged manifest**, calling each one's `onCreate` in turn. *Slow when* a library reads files or opens a database there.
5. **`Application.onCreate()`** runs on the main thread, *after* the providers. Most teams have this order wrong. *Slow when* you build all your objects at once, read `SharedPreferences`, or fill caches.
6. **The Activity starts** (`activityStart`, `activityResume`): `onCreate`, then the first Compose composition or view inflation, `onStart`, `onResume`. *Slow when* it queries the database directly, has a very deep layout, or runs code that was never compiled in advance.
7. **The first frame** (`Choreographer#doFrame`, then `DrawFrame` on the RenderThread). It reaches the display and the starting window is removed. **This is TTID**, and the system logs a line starting with `Displayed`. An empty skeleton counts. *Slow when* `SplashScreen.setKeepOnScreenCondition` holds the frame back.
8. **Real content is drawn**, and the app says so. **This is TTFD**, with a log line and a mark in the trace. *Wrong when* `reportFullyDrawn()` is called in `onCreate`, before the data has arrived.

A graphics detail that shows up here is **shader compilation**: the first time an effect is drawn, the graphics driver may have to build a small program for it. That can make the first frames slower than all later ones.

### 6 · ⚠️ Caveats & gotchas
- `ContentProvider.onCreate` runs **before** `Application.onCreate`. Code review will not find that cost; a trace will.
- `androidx.startup` still uses one `ContentProvider` (`InitializationProvider`). It removes *N* providers, not all of them.
- `IdleHandler` fires when the queue is idle, which is *usually* just after the first frame but is not a guarantee. If nothing else is posted it can fire earlier than you expect; if the app is busy it can fire much later.
- Only the first `reportFullyDrawn()` of a launch counts, and it should be called from the point where content is actually rendered — not from `onResume`.
- Legacy `MultiDex.install()` on API < 21 🔵 could add substantial startup cost; it is irrelevant when `minSdk` is 21 or higher.
- Launching the activity from a `Bundle`-restored warm start hides provider cost, so always measure `StartupMode.COLD`.

### 7 · 🧠 Misconceptions
- *"`Application.onCreate` is the start of my app."* It is step 5 of 8. Class loading and the libraries' providers come before it.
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
- Logcat: `ActivityTaskManager: Displayed com.example.delivery/.LauncherActivity: +1s478ms`.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/launch-time>
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- <https://perfetto.dev/docs/>
- AndroidX `androidx.startup` release notes and the App Startup guide (cited by name).

---

## Benchmarking

🟢 **Do this:** Microbenchmark for functions, Macrobenchmark for journeys, and gate both in CI or they will rot.

### 1 · In one line
A benchmark is a test that measures time instead of checking a result. A **Microbenchmark** measures one function. A **Macrobenchmark** opens your real app on a real phone, uses it as a person would, and measures what the user feels.

### 2 · The problem it solves
You could measure a function by hand:

```kotlin
val start = System.nanoTime()
parse(json)
println(System.nanoTime() - start)
```

Run it ten times and you get ten very different answers. The first runs are slow because the runtime has not yet compiled the function. Later ones vary because the phone changes the speed of its cores to save power, and gets slower as it warms up. If nothing uses the result of `parse`, the compiler may even remove the call and you measure nothing.

So measuring fairly needs care: warm up first, repeat many times, watch the temperature, and report the spread as well as the middle. The Benchmark library does that.

It comes in two forms because the two questions conflict. For one function you want everything else held still. For "how long does the app take to open?" you want everything else to be *there*: creating the process, reading files, drawing. No single set-up can do both.

The purpose of either is comparison. "Parsing takes 4 ms" tells you little about users. "Parsing took 4 ms last week and takes 9 ms with this change" stops a mistake before it is released.

### 3 · Example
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
// Macrobenchmark: scroll the list from the opening, as a user would. For the test to find
// it, the app needs Modifier.testTag("feed_list") on the LazyColumn and, once near the
// root, Modifier.semantics { testTagsAsResourceId = true }. For a View, use
// By.res(packageName, "feed_list") with its android:id instead.
@OptIn(ExperimentalMetricApi::class)   // for TraceSectionMetric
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
        device.wait(Until.hasObject(By.res("feed_list")), 10_000)
        val list = requireNotNull(device.findObject(By.res("feed_list")))
        list.setGestureMargin(device.displayWidth / 5)
        repeat(3) { list.fling(Direction.DOWN) }
        device.waitForIdle()
    }
}
```

### 4 · Why it was designed this way
The two libraries make opposite trade-offs deliberately. Microbenchmark runs *in* the app process, repeats the block thousands of times, discards warmup iterations, and controls or reports device conditions — it is a controlled laboratory. Macrobenchmark runs from a **separate `com.android.test` module**, resets and launches the target as requested by the test, and never links against app code — it is a field simulator. You cannot get both properties in one harness, so AndroidX shipped both.

### 5 · 🏗️ How it works internally

**Microbenchmark (`androidx.benchmark:benchmark-junit4`).** `BenchmarkRule.measureRepeated` runs the block in phases: a warmup phase that continues until timing stabilises (letting the JIT compile the code), then measured phases. It reports distributions and surfaces invalidating conditions such as a debuggable build, emulator, or low battery; do not suppress those diagnostics in CI.

- `runWithTimingDisabled { }` excludes setup from the measurement.
- **Dead-code elimination** is the classic trap: if nothing uses the result, R8 or the runtime's compiler may delete the work entirely. Store the result in a field.
- `./gradlew lockClocks` (rooted devices) pins CPU frequency; on unrooted devices, **sustained performance mode** plus a cooled device is the best available approximation.

**Macrobenchmark (`androidx.benchmark:benchmark-macro-junit4`).** `MacrobenchmarkRule.measureRepeated` starts a Perfetto trace, runs `setupBlock` (untimed), runs `measureBlock` (timed), stops the trace, and extracts metrics from it:

| Metric | Reports |
|---|---|
| `StartupTimingMetric()` | `timeToInitialDisplayMs`, `timeToFullDisplayMs`, as minimum, median and maximum |
| `FrameTimingMetric()` | `frameDurationCpuMs`, and `frameOverrunMs` (by how much a frame missed its deadline; negative is good, API 31+), at p50/p90/p95/p99 |
| `TraceSectionMetric("Feed.load")` | duration of your own named slices |
| `MemoryUsageMetric(...)` | process memory at sample points |
| `PowerMetric(...)` | power-rail energy on supported hardware |

`CompilationMode` controls how the app is compiled before each run — `None()` (no AOT), `Partial(baselineProfileMode, warmupIterations)`, `Full()`, `DEFAULT`. `StartupMode` controls process state — `COLD` (process killed), `WARM` (process alive, activity recreated), `HOT` (activity alive). The target app must be non-debuggable and `<profileable android:shell="true"/>`; the module wizard adds the tag.

**Why emulator and debug numbers lie:** debug builds disable ART optimisations and add instrumentation; emulators run on a host CPU with a completely different cache hierarchy, no thermal model, and a virtualised GPU. Both can be *faster* than a real mid-range phone, which is worse than being slower — it hides regressions.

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
| CI gate on p90 for frames and on the median for start-up, with a tolerance band | Avoid gating frames on p50 alone — regressions hide in the slowest ones |

### 10 · 🔍 How to observe it
- Studio console output plus the JSON in `build/outputs/connected_android_test_additional_output/`.
- Each Macrobenchmark iteration produces a `.perfetto-trace` — open the slowest one directly.
- Gradle test runs copy artefacts to the host automatically; for direct `am instrument` runs, set the documented `additionalTestOutputDir` argument and pull that directory.
- Plot the median (and p90 for frames) per commit; alert on a sustained shift, not on a single spike.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- <https://developer.android.com/topic/performance/baselineprofiles/overview>
- AndroidX `benchmark` release notes and the "Benchmark in Continuous Integration" guide (cited by name).

---

## Baseline Profiles & Startup Profiles

🟢 **Do this:** ship a Baseline Profile for startup plus your two or three hottest journeys, and verify on-device that it actually applied.

### 1 · In one line
A Baseline Profile is a list, shipped with your app, of the code that matters most at the beginning. Android turns that code into fast machine code in advance, so that the first launch is not the slowest one.

### 2 · The problem it solves
Your app is installed as DEX, instructions for Android's runtime, **ART**, and not for the processor. ART has three ways to run them:

- **Interpret:** read each instruction and carry it out. This needs no preparation and is slow.
- **JIT**, just in time: notice that a method runs often, and compile it to machine code while the app is running. It is fast afterwards, but you pay while the user waits.
- **AOT**, ahead of time: compile before the app runs. It is fast from the start, but compiling *everything* takes long and fills the storage.

The good compromise is to compile in advance only what is used. ART learns this by watching the app and compiles the popular methods later, while the phone is charging. But on the first day it has watched nothing. The first launch after an installation or update, the one that decides whether a new user stays, is the slowest.

You know the answer in advance: the code for opening the app and scrolling the first list. A Baseline Profile hands over that knowledge. You do not write the list yourself. A test uses the app, and the tool records which methods ran. Google Play also collects such lists from real users (**Cloud Profiles**), but only once enough people have used that version.

A profile cannot speed up waiting. If the start spends 900 ms reading files, those 900 ms remain.

### 3 · Example
```kotlin
// Generation: one journey per @Test, covering startup plus the hot paths.
@RunWith(AndroidJUnit4::class)
class DeliveryBaselineProfile {
    @get:Rule val rule = BaselineProfileRule()

    @Test
    fun startupAndFeedScroll() = rule.collect(packageName = "com.example.delivery") {
        pressHome()
        startActivityAndWait()

        device.wait(Until.hasObject(By.res("feed_list")), 10_000)
        val list = requireNotNull(device.findObject(By.res("feed_list")))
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

### 4 · Why it was designed this way
Android 5 and 6 compiled the whole app at installation, which was slow and used a lot of storage. Android 7 moved to the mixture above: JIT while running, and a background job called **dexopt** that compiles the popular ("hot") methods later. What it lacks is history on the first run, and Baseline Profiles supply it. Google's figure is about **30 % faster execution of the covered code from the first launch**.

### 5 · 🏗️ How it works internally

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

## Memory model on Android

🟢 **Do this:** budget in-memory caches as a measured fraction of `ActivityManager.getMemoryClass()`, not a fixed byte count.

### 1 · In one line
The memory your app uses is much more than its Kotlin objects. It includes picture data, memory used by native code, the code itself and a stack for each thread, and each part is measured and freed in a different way.

### 2 · The problem it solves
An app shows a photo gallery and is killed for using too much memory. You take a heap dump, a list of every Kotlin object, and it adds up to 30 MB. That cannot be the problem. It is not: the pixels of the photos are not in that list, and they take 200 MB.

So before you ask *which object* is too big, ask *which kind of memory* it is. One command shows you. The memory of a phone is handed out in **pages**, blocks of 4 or 16 KB, and Android counts the pages that belong to your process, sorted by what they are for. Reading that table is the example below.

Two pairs of words make it readable.

**Shared or private.** All apps are copied from the same parent process and share its pages, for example the code of the Android framework. If 30 apps share a 3 MB block, how much of it is yours? There are three ways to count:

| Name | How shared pages are counted | In the example |
|---|---|---|
| **RSS**, resident set size | in full, for every app | 3 MB |
| **PSS**, proportional set size | divided by the number of users | 0.1 MB |
| **USS**, unique set size | not at all | 0 |

PSS is the fair price of your process. USS is what the phone gets back if the process ends.

**Clean or dirty.** A **clean** page is an exact copy of something in a file, such as your code. If memory is short, the system can drop it and read it again. A **dirty** page has been written to, and its contents exist nowhere else. It can only be compressed and set aside (**swap**, which on Android is mostly **zRAM**, a compressed area of the same memory). So *private dirty* pages are the ones that really cost, and they are the ones you can do something about.

### 3 · Example
Open the gallery, scroll a little, and run:

```bash
adb shell dumpsys meminfo com.example.delivery
```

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

(Some rows are left out, so the lines shown do not add up to the total.) All numbers are in KB. Read down the first column and stop at the largest: `Graphics`, 214,880 KB, about 210 MB of a total of 334 MB. That is textures, window buffers and pictures decoded as `Config.HARDWARE`, which is what Coil and Glide usually do. (The pixels of an ordinary software bitmap are counted under `Native Heap` since Android 8, so look there too when you hunt for pictures.) `Dalvik Heap`, the Kotlin objects, is 31 MB. The name is older than ART and has stayed.

Now you know not to spend the day on data classes. The next question is why so many pictures are in memory, and at what size.

The columns, for reference:

- **Pss Total**: the fair-share figure explained above.
- **Private Dirty**: pages you changed and share with nobody. They cannot be dropped, only compressed or swapped. This is the most useful column for deciding what to repair.
- **Private Clean**: unshared pages that can be read again from a file. Private Dirty plus Private Clean is close to **USS**, which `meminfo` does not name.
- **SwapPss**: your share of what has already been compressed or swapped.
- **Rss**: everything resident, with shared pages counted in full. It is always at least as large as PSS, and it charges you for framework pages you did not cause.
- **Heap Size / Alloc / Free**: how much the heap has asked for, uses, and has spare.

Google Play's memory vital counts something slightly different, **anonymous RSS + swap**: only pages that do not come from a file. It leaves out your mapped code, and also pictures kept in graphics memory, which have a vital of their own.

The usual repair is a limit. A cache of thumbnails should have a budget and give memory back when the app is hidden:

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

### 4 · Why it was designed this way
Code and resources are not copied into memory when an app starts. The file is **mapped** (`mmap`): its contents get addresses, and a page is read only when something touches it. That makes starting quick and lets the system drop such pages at any time.

Because memory is of different kinds, it is also freed by different owners. The garbage collector frees Kotlin objects that nobody can reach. Native and graphics memory must be released by whoever holds it, often through a small Kotlin object that owns it. Mapped files are the kernel's business. A tool that looks at only one of these cannot explain the total.

### 5 · 🏗️ How it works internally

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

### 6 · ⚠️ Caveats & gotchas
- Bitmap memory has moved between the native and Java heaps across releases. Do not build accounting that assumes either.
- A bitmap's decoded pixel storage is roughly `rowBytes × height` (often `width × height × bytesPerPixel`, but row padding/configuration can differ), independent of the compressed file size. A 4000×3000 `ARGB_8888` image is roughly 48 MB.
- Thread stacks commonly reserve roughly 1 MB of address space each, with implementation-dependent sizing. An unbounded thread pool is a memory bug as well as a scheduling one.
- `Runtime.getRuntime().maxMemory()` reflects the ART ceiling but not native or graphics memory — it cannot predict a Memory Limiter or LMK kill.
- Memory taken by mapped code is largely shared and clean; blaming it wastes a sprint.

### 7 · 🧠 Misconceptions
- *"PSS is my app's memory."* PSS is a fair share. What the phone gets back when your process ends is USS. Private Dirty is a part of USS, not the same thing.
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

## ART garbage collection

🟢 **Do this:** reduce avoidable allocation on hot paths and keep the live set bounded; app code should not try to select or tune ART's collector.

### 1 · In one line
The garbage collector removes objects that your program can no longer reach. Creating an object is cheap. Creating very many short-lived ones is not, because they fill the memory quickly and the collector has to run more often.

### 2 · The problem it solves
In C you must release every piece of memory yourself, and a mistake either leaks it or destroys data still in use. Android's runtime does it for you. You met the rule in the opening: start from the GC roots, follow every reference, keep what can be reached, remove the rest.

The price is time. Early collectors stopped the whole app while they worked, often for tens of milliseconds, which is several frames. Today's do almost everything *while your app runs*, with stops so short that you seldom see them. The word for that is **concurrent**. They also move the surviving objects together (**compacting**), so that free memory does not end up in useless crumbs.

So is it worth thinking about at all? In two situations.

The first is code that runs for every frame or every row. A list row that creates a date formatter each time it is shown creates and throws away a large object many times a second. This is called **churn**. Each object is cheap to make, but the free space runs out sooner, so the collector runs in the middle of your scrolling and takes processor time.

The second is keeping too much. The collector must look at every object that is *alive*, so a large cache makes each collection more work.

The example shows churn and its repair, and why the runtime's own "soft" references are a poor cache.

### 3 · Example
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

### 4 · Why it was designed this way
Moving objects while the program is using them is dangerous: your code may hold the old address. ART solves it with a **barrier**, a tiny check that runs when your code reads a reference and corrects it if the object has moved. (It has nothing to do with the message queue's barrier.) That check is what allows the collector to work alongside your app.

The second idea is that **most objects die young**. A string built for one row is useless a millisecond later, while your repository lives for ever. A **generational** collector therefore looks mostly at recently created objects, where it finds much garbage for little work, and examines the old ones rarely.

### 5 · 🏗️ How it works internally

**Allocation.** Each thread gets its own small block of free memory, a **TLAB** (thread-local allocation buffer). Creating a small object means moving a pointer forward in that block (a **pointer bump**), with no lock. When the block is used up, or the object is large, a slower path is taken. Creation is therefore often cheap, but sustained churn still consumes CPU and increases collection frequency.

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

## Memory leaks — the catalogue

🟢 **Do this:** learn the reference *shapes* below; almost every Android leak is one of them wearing different class names.

### 1 · In one line
A leak is an object that can still be reached although nobody needs it any more. On Android the expensive ones are closed screens, because each keeps its whole tree of views and often its pictures.

### 2 · The problem it solves
The opening had one leak: a list in an `object` that kept every old Activity. It would be tiring to find each leak by reasoning, and you do not need to, because there are only a few shapes. All of them have the same sentence behind them:

> Something that lives long holds something that should live briefly.

The long-lived holder is one of these: a static field or singleton, the main thread's queue of waiting jobs, a running thread or coroutine, or a system service that will call you back. The short-lived victim is an Activity, a Fragment's view, or a `Context` that belongs to them.

So when you review code, ask of each line that stores or registers something: *who holds this, and does the holder live longer than what I am giving it?* The word "holds" includes lambdas. A lambda that calls a method of your Fragment holds the Fragment, although no variable says so.

Android's design makes the question come up all the time. Screens are created and destroyed at every rotation while the process goes on. A Fragment even has *two* lives: the Fragment itself stays on the back stack while its view is destroyed and later created again. The example has three leaks in fifteen lines, and all of them come from code that looks normal.

### 3 · Example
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

### 4 · Why it was designed this way
The patterns that leak came from sensible decisions. Inner classes hold a hidden reference to the outer object so that a callback can use its fields. That is convenient, and it leaks when the callback waits ten seconds in a queue. `Handler`/`Looper` keeps messages in a process-wide queue so work survives component churn — which means a pending `Message` outlives the Activity that posted it. Fragments have two lifecycles (fragment and view) because a Fragment can outlive its own view on the back stack — a distinction that did not exist until it had to.

### 5 · 🏗️ How it works internally

Every leak has the same anatomy: **GC root → chain of strong references → dead object**. The roots are static fields, the stacks of running threads, references held by native code (JNI global references), and objects held by the running system. Do not learn the list by heart. Read the "held by" column, and notice how often it is a queue, a static field or a thread.

| # | Leak | Held by | Why it stays | Fix |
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
LeakCanary is a library for debug builds that notices when a closed screen stays in memory, and shows you the chain of references that keeps it there.

### 2 · The problem it solves
To find the leak in the opening by hand, you would have to suspect it, record a heap dump, open it in an expert tool, find the old Activity among hundreds of thousands of objects and trace who holds it. Hardly anyone did that regularly, so leaks were found by users.

LeakCanary turns it round. It knows when an Activity is destroyed, so it knows when that object *should* disappear. If the object is still there a few seconds later, the library investigates by itself and shows a notification with the answer. You add one line to the build file, and nothing to your code.

How can it watch an object without keeping it alive? With a **`WeakReference`**, a reference that the garbage collector ignores. When the collector removes the object, the weak reference becomes empty and is put into a list that LeakCanary can read, a **`ReferenceQueue`**. If the reference turns up in the list, all is well. If it does not, something else is holding the object.

### 3 · Example
#### 🔬 Reading a leak trace

This is what LeakCanary prints for the first leak of the previous section (shortened; generated names vary). Read it from the top, the object that is certainly alive, to the bottom, the one that should be gone. Each step says which *field* leads to the next object.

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
│    ↓ FeedFragment#binding                  ← binding was not cleared
├─ com.example.feed.FragmentFeedBinding instance
│    ↓ FragmentFeedBinding#rootView
├─ androidx.recyclerview.widget.RecyclerView instance
│    ↓ View#mContext
╰─→ com.example.feed.FeedActivity instance
      Leaking: YES (Activity#mDestroyed is true)
      Retaining 2.4 MB in 3,842 objects
====================================
```

Step by step:

1. **GC root: main-thread runtime state.** The main thread's message queue is alive as long as the app is. (A real trace shows the exact root.)
2. **A `Message` is still queued** with a `callback`. Something called `postDelayed` and the delay has not expired.
3. **The lambda captured `this$0`** — the `FeedFragment`. Kotlin lambdas capture the enclosing instance just like anonymous inner classes.
4. **The Fragment still holds `binding`.** The binding reaches the old root view, whose `mContext` is the destroyed Activity.
5. **`FeedActivity` is `Leaking: YES`** — `mDestroyed` is true, yet it is strongly reachable.
6. **2.4 MB retained:** what would be freed if this Activity could go.

Which link do you cut? Not the last ones: a view always knows its Activity, and that is normal. Look for the first link that should not exist any more. Here it is the waiting message.

Both ownership mistakes matter: cancel the queued callback with the view lifecycle and clear the binding in `onDestroyView()`.

Setting it up, watching objects of your own, and making a leak fail the automatic build:

```kotlin
// build.gradle.kts — debug only. Shipping LeakCanary would include heap-dump,
// analysis, and diagnostic UI code that does not belong in production.
dependencies {
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.14")
    androidTestImplementation("com.squareup.leakcanary:leakcanary-android-instrumentation:2.14")
}
```

```kotlin
// Watch objects LeakCanary does not know about: presenters, custom scopes,
// detached views, or anything with a manual lifecycle. expectWeaklyReachable()
// replaces the older name watch(), which is deprecated.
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

### 4 · Why it was designed this way
Each step costs more than the one before, so each is taken only if the cheaper one found something. Watching weak references costs almost nothing and runs all the time. Waiting a few seconds and asking for a collection removes false alarms. Writing the whole heap to a file (a **heap dump**, in the HPROF format) freezes the app for a moment, so LeakCanary waits until enough objects have been kept. **Shark** is Square's purpose-built HPROF parsing and heap-analysis library.

### 5 · 🏗️ How it works internally

- **Stage 1 — detecting retained objects.** `AppWatcher` installs lifecycle callbacks and hands objects to `ObjectWatcher` when they should become collectable: destroyed `Activity` instances, destroyed `Fragment` instances, destroyed fragment `View` instances, cleared `ViewModel` instances, destroyed `Service` instances, and the root views of toasts and tooltips after they are removed from their window. (Dismissed dialogs are watched only if you switch that on.) `ObjectWatcher` stores a **`KeyedWeakReference`** (a `WeakReference` with a UUID key and a description) registered against a shared `ReferenceQueue`.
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

**One screen, both outcomes.** `FeedActivity` is destroyed. LeakCanary creates a `KeyedWeakReference` to it with a unique key, notes the key in its map of watched objects, and plans a check in 5 seconds.

*If all is well,* the collector removes the Activity. ART empties the weak reference and puts it into the `ReferenceQueue`. LeakCanary finds the key there and strikes it off its map. Nothing is reported.

*If there is a leak,* the check after 5 seconds finds the key still in the map and nothing in the queue. The object is now called *retained*. `HeapDumpTrigger` asks for a collection, waits 100 ms and looks again. If it is still there, and the number of retained objects has reached the limit (5 while the app is visible, 1 when it is not), it writes the heap dump. Shark opens the file, finds the watched objects, and searches outward from the GC roots, level by level (a **breadth-first search**), so that the first path it finds is the shortest. Then inspectors that know Android classes mark each object on the path as alive or not, and the suspicious part lies between the last one known to be alive and the first one known to be dead.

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
- *"No LeakCanary notification means no leaks."* It watches six kinds of object by default (stage 1 above). Custom-lifecycle Java/Kotlin owners need explicit watching, while native-resource leaks need native/FD tooling.
- *"Surviving the GC check proves a leak."* It proves **retention** at that moment. Lifecycle evidence and the heap path determine whether that retention is actually erroneous.
- *"The retained size is the leak's cost."* Retained size is what is freed if this one object goes; overlapping leaks share retained subgraphs.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Zero-configuration detection of the most common leak types | Debug-only, so it never sees production-only paths |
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
- Android Studio's Profiler has LeakCanary built in since the Quail 2 release, so you can run the same analysis from the IDE.

### 11 · 📚 References
- <https://square.github.io/leakcanary/fundamentals-how-leakcanary-works/>
- The LeakCanary "Fixing a memory leak" and Shark documentation (cited by name).

---

## Heap-dump analysis without LeakCanary

🟢 **Do this:** capture the dump *after* reproducing the growth, and always compare two dumps rather than reading one.

### 1 · In one line
A heap dump is a file with every Kotlin object in the app at one moment and all references between them. Android Studio opens it and tells you which objects keep the most memory alive.

### 2 · The problem it solves
LeakCanary answers one question: which closed screens are still here? Other questions remain. Which cache is holding 200 MB? Why does memory grow only after two hours? Is this growth a leak, or is it a cache that is filling as intended? For those you look at the whole heap yourself.

The list you see has two size columns, and confusing them is the usual beginner's mistake.

Imagine a `PhotoCache` object. It has two fields, so by itself it takes about 16 bytes. That is its **shallow size**. But through it hang a map, 400 entries and 400 byte arrays of 500 KB each. If the cache were removed, all of that would go too: about 200 MB. That is its **retained size**.

Sort by shallow size and you find `byte[]` at the top, always, in every app. That tells you nothing, because it does not say whose arrays they are. Sort by retained size and you find `PhotoCache`.

How does the tool know that the arrays would go? It checks whether *every* path from a GC root to them leads through the cache. If so, the cache is said to **dominate** them. If a screen also holds one of the arrays, that array would survive, and it is not counted.

One dump shows a state. Two dumps show a change, and change is what you are after. The basic experiment has four steps: open and close the suspicious screen once, so that everything loaded once is loaded; take a dump; open and close it ten more times; take another. A class with exactly ten more instances is held once per visit. That is a leak. A class whose count did not change is not.

### 3 · Example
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

### 4 · Why it was designed this way
References between objects form a tangle: one object can be held by twenty others. The **dominator tree** turns the tangle into something you can sort. Each object is placed under the one object through which all paths to it lead. The question "who refers to this?", with twenty answers, becomes "who is responsible for this?", with one. The retained size of an object is the size of everything below it in that tree.

### 5 · 🏗️ How it works internally

**Recording one.** In Android Studio: *Profiler ▸ Analyze Memory Usage (Heap Dump)*. From a terminal:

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
| **Deep / reachable** | everything reachable, including shared objects | almost never useful, because it counts the same objects for several owners |

A `FeedAdapter` with a shallow size of 48 bytes and a retained size of 180 MB is a high-priority ownership suspect, not proof that the adapter itself is erroneous.

**Reading a dump, in order:**
1. **Class filter → "Show activity/fragment leaks"** — Studio flags suspicious destroyed Activities and Fragments. Check these first.
2. **Sort by retained size, "arrange by class".** The top entries are your suspects.
3. **Instance count over time.** Two dumps taken before and after a navigation loop: any class whose count grows by exactly the number of loops is retained per iteration.
4. **Open the instance → References.** Use incoming references and the instance's root depth to walk toward the owner; a dedicated heap analyzer can compute the full leak path.
5. **Check large arrays and native-size columns.** Arrays often back caches and payloads, while Studio reports native size for framework types such as `Bitmap`; walk incoming references to find the owner.

**Leak versus cache retention.** Controlled comparisons help: a leak often correlates with component churn, while a cache correlates with distinct data and should plateau at its bound. The incoming reference path and intended lifetime, not growth shape alone, establish the diagnosis.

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
- The Perfetto web UI has a **Heap Dump Explorer** that opens `.hprof` files and Java heap profiles: <https://perfetto.dev/docs/visualization/heap-dump-explorer>
- Perfetto's `heapprofd` for native allocations and `android.java_hprof` data source for on-device Java heap capture.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/memory-overview>
- <https://perfetto.dev/docs/>
- Android Studio "Inspect your app's memory usage with Memory Profiler" (cited by name).

---

## The low-memory killer

🟢 **Do this:** treat process death as a normal lifecycle event you must survive, not an error you can prevent.

### 1 · In one line
When memory runs short, Android ends processes, starting with the ones the user would miss least. Your hidden app will be one of them sooner or later, so it must be able to start again where it was.

### 2 · The problem it solves
A user reads an article in your app, answers a call and comes back. The app starts from its first screen. She writes a review: "crashes all the time". Your crash reports show nothing, because nothing crashed.

Android keeps apps in memory after the user leaves them, because bringing one back is much quicker than starting it. A phone has only so much memory, so when the camera opens and needs a gigabyte, something has to go. Linux has a last resort for this, but it acts when memory is completely gone and does not know which app is on the screen. Android needs to act earlier and choose better.

So the system gives each process a number that says how expendable it is, called **`oom_score_adj`**. The app on the screen has 0. An app playing music has about 200. An app the user left a while ago has 900 or more. When memory gets tight, a system process called **`lmkd`** (low-memory killer daemon; a *daemon* is a program that runs in the background) starts from the high numbers.

```mermaid
flowchart LR
FG["foreground<br/>oom_score_adj 0"] --> VIS["visible<br/>100"] --> PER["perceptible<br/>200"] --> SVC["service<br/>500"] --> HOME["home 600<br/>previous 700"] --> CACHED["cached<br/>900-999"] --> LMKD["lmkd targets the<br/>highest eligible band"]
```

You cannot prevent this, and you are not told when it happens: the process receives `SIGKILL`, a signal that no program can catch. You can do two things. Use less memory when hidden, which makes the kill rarer. And save the user's place, which makes it invisible. The example does the second, and also asks Android afterwards how the last process ended.

### 3 · Example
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

### 4 · Why it was designed this way
The first version was a driver inside the Linux kernel. It acted when free memory fell below fixed limits. That suited no phone exactly, so every manufacturer changed it, and because it was attached to the kernel's own clean-up code (the slab shrinker), it slowed down memory reclaim (`vmscan`). It was removed from the main Linux kernel in version 4.12.

The deeper reason for moving it out is that *which app matters* is something only Android knows. `ActivityManagerService` knows what is on the screen, and the kernel does not. So `lmkd` is an ordinary process that follows Android's list.

It also needed a better alarm. "Little free memory" is normal on a phone and not a problem in itself. Since Android 10, `lmkd` uses **PSI** (pressure stall information), with which the kernel reports how much time programs actually *lost* waiting for memory. The older `vmpressure` signal raised too many false alarms.

### 5 · 🏗️ How it works internally

**The score.** `ActivityManagerService` recomputes an adjustment score for every process whenever component state changes, and writes it to `/proc/<pid>/oom_score_adj`. Higher score = more expendable. The AOSP landmarks (from `ProcessList`):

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

## Android 17 Memory Limiter

🟢 **Do this:** instrument `ApplicationExitInfo` for limiter kills **before** Android 17 adoption grows, and match on both reporting shapes.

### 1 · In one line
From Android 17, each app has a ceiling on its total memory, which depends on how much RAM the phone has and on whether the app is on the screen. An app that approaches it is slowed down, and one that keeps growing is ended.

### 2 · The problem it solves
The low-memory killer has a weakness. Suppose an app with a foreground service has a leak and grows to 3 GB. Its score protects it, so `lmkd` ends *other* apps to make room, one after another. The user's music player and messages disappear, and the app that caused it stays.

The **Memory Limiter** looks at each app on its own. Every app gets a budget, and only the app that exceeds it suffers. The standard limits are generous, so they catch runaway leaks and not ordinary apps:

| Phone's RAM | Limit while visible | Limit while not visible |
|---|---|---|
| 4 GB | 2 GB | 1 GB |
| 6 GB | 4 GB | 2 GB |
| 8 GB | 5 GB | 3 GB |
| 12 GB | 8 GB | 4 GB |
| 16 GB | 10 GB | 5 GB |

Note the right-hand column. An app with a foreground service is *not visible* for this purpose, even though the user can hear or see its effect.

What makes it hard to deal with is how it looks from outside. The app becomes slow first and may then vanish, often with no useful stack trace. Your crash reporter may show nothing. The example asks Android after the next start whether the limiter was the reason.

### 3 · Example
```kotlin
// Report limiter kills from the field. Both reporting shapes are matched, because
// which one you see depends on the device's platform build.
private fun ApplicationExitInfo.isMemoryLimiterKill(): Boolean {
    val desc = description.orEmpty()
    return (reason == ApplicationExitInfo.REASON_OTHER &&
        desc.contains("MemoryLimiter:AnonSwap")) ||
        reason == 17 // ApplicationExitInfo.REASON_MEMORY_LIMITER, needs compileSdk 37.2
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

> 🟡 *The constant `REASON_MEMORY_LIMITER` is not in the SDK for API 37.0 or 37.1. With `compileSdk` 37.2 (`release(37) { minorApiLevel = 2 }`) you can use its name instead of the number 17.*

```bash
# Reproduce the kill locally instead of waiting for field reports.
adb shell am memory-limiter status                 # current limits + event count
adb shell am memory-limiter manual 12874 256       # limit one process, in MB
adb shell am memory-limiter ignore 10087           # exempt a uid while A/B testing
adb shell am memory-limiter ignore none            # resume normal enforcement
```

### 4 · Why it was designed this way
ART already limits the Kotlin heap, but the memory that grows out of hand is often native: pictures, a WebView, a video decoder. Only the kernel sees all of it, so the limit is set there, with **cgroups** (version 2), the Linux feature that gives a group of processes its own share of a resource.

There are two steps on purpose. Below the limit, at 90 % of it, the kernel starts taking memory back from the app and holds up its new requests, which gives a large but healthy app the chance to shrink. Only an app that goes on growing reaches the hard limit.

### 5 · 🏗️ How it works internally
The limiter works with `ActivityManagerService`, which knows whether the app is visible, and writes three values for the app's cgroup:

- **`memory.high`**, by default 90 % of the limit. Above it, the kernel drops pages that can be read again from files, compresses anonymous memory into swap, and **throttles** the app: new allocations are made to wait. The app runs on, slower.
- **`memory.max`**, the limit itself. If memory cannot be kept below it, the kernel ends a process of the app.
- **`memory.swap.max`**, the most swap that each process may use. When it is used up, compressing no longer helps.

`memory.high` and `memory.max` count all processes of the app together. The swap limit is per process.

**Who is limited.** All ordinary apps (Linux user ids from 10000). System processes are not. There is no way to ask for an exemption, and preinstalled apps are not exempt either.

**Which limit applies:**

| Limit | Process states |
|---|---|
| None | `PERSISTENT`, `PERSISTENT_UI` |
| **Visible** | `TOP`, `BOUND_TOP`, `IMPORTANT_FOREGROUND`, `TOP_SLEEPING` |
| **Not visible** | everything else, including `FOREGROUND_SERVICE`, `BOUND_FOREGROUND_SERVICE`, `SERVICE`, `RECEIVER`, `BACKUP`, `HOME`, `LAST_ACTIVITY`, `HEAVY_WEIGHT` and all `CACHED_…` states. Cached apps are also frozen and compressed |

**Where the numbers come from.** The table in subsection 2 is Android's standard configuration (`/system/etc/memory-limiter-config.xml`). It uses the memory the system can see, which is less than the RAM on the box. By default there is no limit on phones with less than 3,200 MB or with 18,432 MB or more of it. Builds of Android 17 differ, so do not assume that every phone uses exactly these values.

**Your own, lower budget.** From Android 17 QPR2 (API 37.2) an app can set itself a budget in the manifest, `<memory-budget android:maxMb="256" />` inside `<application>`, with separate values for `foreground`, `perceptible` and `background`. Going over it is not fatal: the system takes back memory that you have not used recently. `MemoryBudgetManager` lets code read its use, lower the budget and be told when it is exceeded. Before 37.2 an app has no way to ask for its limit, so on most Android 17 phones you can only stay well below it and look afterwards.

**How the end is reported.** It depends on the release, so check for both:

| Release | `getReason()` | `getDescription()` |
|---|---|---|
| Android 17 and QPR1 (API 37.0, 37.1) | `REASON_OTHER` | contains `MemoryLimiter:AnonSwap` |
| Android 17 QPR2 and later (API 37.2) | `REASON_MEMORY_LIMITER` (17) | do not rely on it |

**Catching it in the act.** `ProfilingManager` with the trigger `TRIGGER_TYPE_ANOMALY` can record a heap dump when the limit is reached, before the app is ended. That turns a disappearance without a trace into a file you can read.

### 6 · ⚠️ Caveats & gotchas
- The limit covers process memory beyond just the ART heap, including native allocations and memory used by graphics/WebView. `Runtime.maxMemory()` is therefore not a query for the limiter budget.
- Crossing `memory.high` does not kill you immediately; it *slows you down* through eviction and swap. A mysterious device-specific slowdown may be limiter throttling, not your code.
- `largeHeap="true"` 🔺 raises the ART heap ceiling but not the limiter budget. If the app uses that extra headroom, it can encounter limiter reclaim or termination before reaching the enlarged ART maximum.
- Limits follow the phone's RAM, so the same leak ends the app on a 6 GB phone and goes unnoticed on a 12 GB one.
- Foreground services get the *not-visible* tier. Memory-heavy upload or transcode services therefore need bounded working sets despite their higher `lmkd` importance.
- `am memory-limiter` commands are development controls, not persistent app configuration. A manual PID limit ends with that process; clear ignored UIDs after testing and do not rely on overrides surviving reboot.

### 7 · 🧠 Misconceptions
- *"This is just the low-memory killer with a new name."* No. `lmkd` selects victims by importance under system pressure; the limiter applies reclaim and allocation pressure to a process that exceeds its own configured cgroup budget.
- *"I can query my limit and adapt."* Not before API 37.2, and `MemoryBudgetManager` there is about budgets you set yourself, below the limit. Design to stay far away from it.
- *"It only affects background apps."* Visible processes get a bigger budget, not an exemption.
- *"We can request an exemption for our app."* There is no allowlist. `am memory-limiter ignore` is a local development tool only.
- *"It will always show up as a normal Crashlytics exception."* It may terminate without a useful Java exception. Record `ApplicationExitInfo`; it is the platform attribution signal.

### 8 · ✅❌ Pros & cons
| ✅ Pros (for the ecosystem) | ❌ Cons (for you) |
|---|---|
| One bad app is constrained before it can monopolise memory | A new failure mode that may lack a useful Java stack trace |
| Fewer other apps are killed, so more of them are still there when the user returns | Behaviour differs with the phone's RAM and Android 17 release |
| The soft limit gives an app time to shrink before it is ended | The app is slow for no visible reason before it is ended |
| Forces genuine memory discipline (R8, image sizing, leak fixes) | Foreground-service-heavy apps must re-architect their working set |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `ApplicationExitInfo` matching on both shapes | Do not rely on aggregate dashboards as the only attribution source |
| `am memory-limiter manual` in QA to reproduce the ceiling | Avoid inferring the limit from a single device — it depends on RAM and release |
| `TRIGGER_TYPE_ANOMALY` profiling to capture a heap at the limit | Avoid periodic heap dumps in production — they freeze the app |
| Smaller images, R8 optimisation, bounded caches | 🔺 Avoid `largeHeap` as a mitigation — it does not raise the limiter budget |

### 10 · 🔍 How to observe it
- `adb shell am memory-limiter status` — `visibleMem`, `notVisibleMem`, swap limits, and the `events` counter (times a process exceeded its limit).
- `ApplicationExitInfo.getDescription()` for `MemoryLimiter:AnonSwap`.
- `adb shell dumpsys meminfo <pkg>` to find which category is driving the total.
- `ProfilingManager` trigger-based capture with `TRIGGER_TYPE_ANOMALY` for an automatic heap dump at the limit.

### 11 · 📚 References
- <https://source.android.com/docs/core/perf/memory-limiter>
- App memory limits in Android 17: <https://developer.android.com/about/versions/17/behavior-changes-all#app-memory-limits>
- App memory budgets (API 37.2): <https://developer.android.com/topic/performance/memory/app-memory-budgets>
- <https://developer.android.com/blog/posts/prioritizing-memory-efficiency-essential-steps-for-android-17>
- Android 17 "Behavior changes: all apps — app memory limits" and the `ProfilingManager` trigger-based capture guide (cited by name).

---

## Battery & network efficiency

🟢 **Do this:** let WorkManager own wakefulness and let the system choose when your work runs.

### 1 · In one line
Apart from the screen, what empties a battery is a phone that is not allowed to sleep. For background work the two best savings are to wake it less often and to use the network in one go.

### 2 · The problem it solves
A tester complains that the phone is empty by evening. The app only sends its position to a server every two minutes, 200 bytes each time. How can so little cost so much?

A phone's mobile radio is like a delivery van that keeps its engine running for a while after every parcel. When there is something to send, the radio goes to full power, sends for a fraction of a second, and then stays half awake for some seconds in case more follows. (How long depends on the network.) Suppose the whole cycle takes 10 seconds. One transfer every two minutes makes 720 a day, and 720 × 10 s = 2 hours of radio time for 144 KB of data. Sent as one batch every hour, it is 24 × 10 s = 4 minutes.

The processor behaves in a similar way. With the screen off it would like to sleep. An app can forbid that with a **wake lock**, a request that says "keep the processor running". If the app forgets to give it back, for example because an exception skipped that line, the phone stays awake until the process ends.

Thirty apps that do this independently are why Android took over the timing of background work (chapter 13). The rule for you is simple: let WorkManager decide when, and send everything you have when it does.

### 3 · Example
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

### 4 · Why it was designed this way
The mobile network decides how long the radio stays ready after a transfer, because a quick answer to the next packet matters to it. An app cannot shorten that. It can only avoid starting the cycle. That is why the APIs are built around *batching*: they collect the work of many apps and run it in one waking period. The amount of data still counts, but for small messages the number of transfers counts more.

### 5 · 🏗️ How it works internally

**Wake locks.** `PowerManager.newWakeLock(PARTIAL_WAKE_LOCK, "app:tag")` keeps the processor running with the screen off ("partial" because the screen may go dark). It is reference-counted by default, so an unbalanced untimed `acquire()` remains held until release or process death. Common failures are missing a timeout, skipping `release()` on an exception path, and acquiring around work whose scheduler already manages wakefulness.

**Android vitals threshold — with its denominator:** wake-lock use is *excessive* when **all non-exempt partial wake locks together are held for ≥ 2 hours in a 24-hour period**, and it affects your Play visibility when that occurs in **more than 5 % of app sessions across a 28-day window**. Vitals counts a lock only while the app is in the background or running a foreground service, and it exempts locks created by audio, location, and user-initiated `JobScheduler` APIs.

**Doze and App Standby.** With the screen off and the device stationary, Doze batches deferred work into periodic maintenance windows and restricts network access and wake locks between them. An app that is running a foreground service keeps both, but its jobs and ordinary alarms wait like everybody's. App Standby buckets (active → working set → frequent → rare → restricted) throttle jobs and alarms based on engagement. Narrow battery-optimization exemptions exist, but ordinary apps must design for these restrictions rather than request an exemption as a scheduling strategy.

**Batching in practice:**

| Lever | Effect |
|---|---|
| `WorkManager` constraints (`UNMETERED`, `BATTERY_NOT_LOW`, `DEVICE_IDLE`) | the system picks a moment that is already cheap |
| Coalescing N requests into one | amortises connection, wakeup, and radio-state overhead |
| `setBackoffCriteria(EXPONENTIAL, …)` | avoids retry storms on a flaky network |
| HTTP/2 multiplexing over one connection | many logical requests, one radio session |
| Push (FCM, ≤ 4 KB) instead of polling | zero wake-ups until there is something to say |
| Compression / smaller payloads | shorter transfer, shorter radio session |

### 6 · ⚠️ Caveats & gotchas
- Wake locks are reference-counted unless you call `setReferenceCounted(false)`. Two `acquire()` calls need two `release()` calls.
- `acquire()` with no timeout is a permanent lock if any code path skips `release()`. Always prefer the timeout overload.
- You are charged for wake locks acquired *on your behalf* by SDKs. Vitals attributes them to your package; `dumpsys batterystats` names them.
- A foreground service does **not** keep the CPU awake by itself. Only an actual partial wake lock does; vitals counts that lock's duration while the app is backgrounded or running a foreground service.
- Periodic work has a **15-minute minimum interval**, and Doze can defer it well beyond that. Do not build UX that assumes punctuality.
- When a server fails, all clients fail together, and with the same backoff they all return together. Add **jitter**, a random part in each delay.

### 7 · 🧠 Misconceptions
- *"Small requests are always cheap."* Payload still matters, but scattered requests can spend disproportionate energy on wakeups, connection setup, and radio state.
- *"A wake lock guarantees my work completes."* It keeps the CPU on. In Doze it is ignored, unless your app is running a foreground service. It does not exempt you from being killed by `lmkd`, or from App Standby throttling.
- *"Vitals measures a single long wake lock."* It sums **all** non-exempt partial wake locks over a 24-hour period, and the visibility impact needs > 5 % of sessions over 28 days.
- *"Doze only affects background apps."* It affects the device. A foreground service keeps its network and wake locks in Doze; the app's jobs and ordinary alarms still wait.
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

🟢 **Do this:** ship an AAB, enable R8 app optimisation, and measure **download** size rather than raw APK bytes.

### 1 · In one line
Users download only the parts of your app that their phone needs. You make that smaller by removing unused code and resources with **R8**, by shrinking images, and by letting Google Play leave out what the phone cannot use.

### 2 · The problem it solves
Your APK is 60 MB. An **APK** is the file Android installs, and it is a zip archive. Look inside and you may find: native code for four processor types, of which any phone uses one; every icon in five resolutions, of which a phone shows one; texts in forty languages; and a library of 8,000 methods from which you call three.

The first three are solved by *how you publish*. You upload an **Android App Bundle** (AAB), which contains everything, and Play builds a small APK for each phone with only its processor type, resolution and languages.

The last one is solved by *how you build*. R8 starts from the places Android can enter your app, follows every call, and drops what is never reached. That is the same idea as the garbage collector's. It also shortens names, because `a.b.c` takes less space than a full class name. Its weakness is code that is found by name while the app runs (**reflection**): R8 sees no call and removes it, unless you add a **keep rule**. [Chapter 16](16-gradle-build-r8-delivery.md) covers those.

Size matters most to people with a slow connection, little storage or paid data. They give up on a large download, or uninstall the largest app when the phone is full. Less code also starts faster and uses less memory. From 15 February 2027, Play may also hold it against an app with 10 MB or more of code if its score for shrinking, optimisation or obfuscation is below 25 %.

### 3 · Example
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

### 4 · Why it was designed this way
The final split set depends on the target device configuration. The AAB is therefore an **upload/publishing** format rather than an installable package: it carries configurations plus metadata, and Play generates and signs the APK set it serves. `bundletool` can generate equivalent local test sets when given device parameters.

### 5 · 🏗️ How it works internally

**What is inside an APK:**

| Entry | Contents | Main lever |
|---|---|---|
| `classes*.dex` | compiled bytecode | R8 shrinking + obfuscation; fewer/leaner dependencies |
| `lib/<abi>/*.so` | native libraries per ABI | ABI splits (Play does this from an AAB) |
| `res/` | compiled XML and packaged drawables/raw resources | WebP/AVIF, vector drawables, density splits |
| `resources.arsc` | compiled resource table | resource shrinking, fewer configurations |
| `assets/` | raw assets, ML models, fonts | on-demand asset delivery, compression |
| `META-INF/` | signatures | — |

**R8** removes unreachable code/resources, rewrites code, and shortens names. Beyond download size, removing code can reduce runtime code footprint. From **AGP 9.3** on, `optimization { enable = true }` enables code and resource optimisation together; keep rules live under `src/<variant>/keepRules/` in files ending in `.keep`. The legacy `isMinifyEnabled`/`isShrinkResources` DSL is still supported for migration, but it is not the configuration used here.

**Formats:** WebP and AVIF can reduce image size for suitable assets and quality settings; measure rather than assuming one format always wins. Vector drawables replace density ladders for simple scalable art. A complex vector can cost more to render than a bitmap, so this is a size/CPU trade.

**Splits.** From an AAB, Play generates a base APK plus configuration APKs for ABI, density, and language. Current Play compressed-download limits are **500 MB for the base module**, **500 MB per feature module**, and **4 GB cumulative for all modules plus install-time asset packs**. Individual asset packs and on-demand/fast-follow content have separate limits. At more than **200 MB**, mobile-data installs show a non-blocking large-app warning; 200 MB is not the AAB hard limit.

**Measuring the right number.** APK file size is not download size (assets compress differently) and neither is install size. Use `bundletool get-size total` on a generated APK set for a close estimate; Play Console is authoritative for Play's calculation.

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
- *"Size doesn't matter, everyone has fast internet."* Many users pay for data by the megabyte or have little free storage. Play Console shows how many of yours have less than 2 GB free, and how often they uninstall.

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
Measure, look, explain, fix, measure again, guard. You did this twice in the opening. This section is the same loop with the details that make it reliable on a team.

### 2 · The problem it solves
Performance work goes wrong in two ways.

In the first, people repair what is easy to see. Somebody rewrites a sorting function to be three times faster. It took 2 ms. The start still takes 2.4 seconds, because of three libraries nobody looked at.

In the second, people repair the right thing, and half a year later the app is slow again. Another library has been added, and no test noticed.

Each step of the loop prevents one of these mistakes. Measuring first shows which 2 ms do not matter. Writing the explanation down *before* changing code ("removing this provider will save at least 400 ms") lets the second measurement prove you wrong. And the test at the end keeps the repair.

The table under *How it works internally* maps symptoms to tools and usual causes. It is the index to this chapter.

### 3 · Example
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
    // committed baseline: fail if the median timeToInitialDisplayMs grows by > 10 %.
}
```

### 4 · Why it was designed this way
Each step exists to kill a specific class of error. *Measure* kills "I think it's slow". *Profile* kills "it must be the database". *Hypothesise* forces a falsifiable statement before code changes. *Re-measure* kills confirmation bias. *Guard* kills recurrence. Skipping any one of them reintroduces exactly the error it was there to prevent.

### 5 · 🏗️ How it works internally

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
- A dashboard with one row per metric: start-up median, `frameOverrunMs` p99, download size, crash/ANR rate, wake-lock hours — plotted per release.
- Macrobenchmark JSON committed as a baseline and diffed per PR.
- Play Vitals as the post-rollout ground truth.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- <https://perfetto.dev/docs/>
- <https://developer.android.com/topic/performance/vitals/render>

---

## Exercises

**1. Budget.** A phone runs at 90 Hz. A frame spends 7 ms on the main thread and 5 ms on the RenderThread. Is it late? What if the two threads could work on different frames at the same time?

**2. Read the trace.** While scrolling, one frame looks like this. What would you do next, and what would be a waste of time?

```text
main thread    [ Choreographer#doFrame ............ 46 ms ]
                 [ compose: OrderRow ........... 43 ms ]
thread state     Running 2 ms, then Sleeping 41 ms
woken by         DefaultDispatcher-worker-2, which was running "Orders.save"
```

**3. Which number is wrong?** A colleague reports: "Start-up improved from 1,900 ms to 1,100 ms! I measured with `am start -W` on my Pixel, debug build, once before and once after." Name four problems.

**4. Picture arithmetic.** A screen shows a grid of 30 photos at 360 × 360 pixels. The files are 3024 × 4032. How much memory do they take at full size, and after decoding with the largest power-of-two `inSampleSize` that keeps both sides at least 360? At four bytes per pixel, which of the two respects Play's limit of 200 MB for pictures in the background?

**5. Leak or not?** For each, say whether it leaks, what holds what, and the repair: (a) a `ViewModel` that keeps a `TextView` in a field; (b) `lifecycleScope.launch { delay(60_000); toast() }` in an Activity that is closed after ten seconds; (c) a singleton created with `Analytics(activity)`; (d) an `LruCache` of 100 icons that is always full.

**6. Find the responsible one.** In a heap dump, `byte[]` has a shallow size of 180 MB and comes first. `ChatRepository` has a shallow size of 32 bytes and a retained size of 171 MB. Opening the same chat ten times adds nothing, but each *new* chat adds about 4 MB. What is happening? What would you change?

**7. The review.** "This app always starts from the beginning when I come back to it. Useless." There are no crashes in your reports. What do you check first, what do you expect to find, and what are the two repairs?

**8. Do it.** Take any app of yours. Write down one complaint, one number, and one sentence of explanation before you change anything. Then change one thing and measure again. If the number did not move, keep the note. A wrong explanation is a result too.

<details>
<summary>Answers</summary>

**1.** At 90 Hz a frame has 1000 ÷ 90 = 11.1 ms. Done one after the other, 7 + 5 = 12 ms is late. In practice the two threads overlap: while the RenderThread finishes one frame, the main thread can begin the next. So the app can keep up at 90 pictures a second, since each thread needs less than 11.1 ms, but each picture reaches the display a little later. That is why the system shows the *expected* time in the frame timeline, and why adding up two threads' times is not enough to call a frame late.

**2.** The main thread was not slow. It slept for 41 ms and was woken by a background thread that was saving orders, so it was probably waiting for a lock or for the database connection that the worker held. Being woken by a thread does not prove it. Look at what `OrderRow` calls that could need the same thing, or take a stack sample during the stall, and take that call out of the composition. Shorten the worker's transaction as well. Optimising the layout of `OrderRow` would be a waste of time: it used 2 ms.

**3.** A debug build behaves differently from the one users get. The Pixel is probably much faster than the users' phones. One run on each side says nothing about the spread, so the difference may be chance. And without `-S` (or a look at `LaunchState`), one of the starts may have been warm. A better report gives the median of ten or more cold starts of a release build on a mid-range phone, before and after.

**4.** Full size: 3024 × 4032 × 4 = 48,771,072 bytes each, and 30 of them take 1,463 million bytes (1,395 MB as Play counts, with 1 MB = 1,048,576 bytes). 3024 ÷ 8 = 378 and 4032 ÷ 8 = 504, both at least 360. Dividing by 16 gives 189, which is too small. So `inSampleSize` is 8: 378 × 504 × 4 = 762,048 bytes each, about 22 MB for thirty. That is well under 200 MB, and the full-size version is seven times over it. (Play judges the 90th percentile of real use over seven days, so this is an estimate and not a verdict.) In any case, pictures of a hidden screen should be released.

**5.** (a) Yes. The ViewModel outlives the view and the Activity at every rotation. Keep the *text*, not the `TextView`. (b) No. `lifecycleScope` is cancelled when the Activity is destroyed, so the waiting coroutine lets go. With `GlobalScope` it would leak for the remaining fifty seconds. (c) Yes, if the class stores what it is given: a static object then holds the Activity for ever. Pass `applicationContext`. (d) No. The cache is alive, has a limit and has reached it. It may still be larger than it needs to be.

**6.** The arrays very probably belong to `ChatRepository`: if it goes, 171 MB go with it. Open one of the arrays and follow its references upward to make sure. It keeps the content of every chat ever opened, probably in a map without a limit. That is a cache with no bound and not a leak of screens: it grows with *different data*, not with repeated visits. Give it a limit (`LruCache`), or keep the messages in the database and only the open chat in memory.

**7.** Read `ApplicationExitInfo` for the last exits. Expect `REASON_LOW_MEMORY`: the process was ended while it was hidden, which is no crash. First, restore the place: `rememberSaveable` and `SavedStateHandle` for the current item and scroll position, the database for anything typed. Second, use less memory when hidden, so that it happens less often. Test the first with `adb shell am kill`.

**8.** There is no model answer. If you could not fill in the sentence of explanation, you have found the step that most people skip.

</details>

---

## Precise definitions

A reference list, to come back to.


| Term | Precise definition | Informal gloss | Senior caveat |
|---|---|---|---|
| **Memory leak** | an object still strongly reachable from a GC root after its intended lifetime ended | dead thing still held | defined by *reachability*, not by memory growth |
| **Retention** | memory deliberately held by a live owner, e.g. a cache | on purpose | an unbounded cache is a bug that is not a leak |
| **Memory churn** | high-rate allocation of short-lived objects | garbage treadmill | raises GC frequency without raising retained heap |
| **Jank** | a frame that misses its presentation deadline | visible stutter | budget is the vsync period: 16.7 / 11.1 / 8.3 ms |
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
  **A:** Check `ApplicationExitInfo.getDescription()` for `MemoryLimiter:AnonSwap`. Android 17 uses cgroup v2 limits that depend on the phone's RAM (`memory.high`, `memory.max`, `memory.swap.max`): excess usage triggers throttling and reclaim, and continued allocation can fail or terminate the process. Match both documented forms: `REASON_OTHER` plus that description on API 37.0 and 37.1, and `REASON_MEMORY_LIMITER` from 37.2. Reproduce with `am memory-limiter manual <pid> <limit in MB>` and inspect ART, native, WebView, and graphics memory.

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
- 🔴 Budget frames against the **panel's** refresh period (16.7 / 11.1 / 8.3 ms), never a hard-coded 16 ms.
- 🔴 Remove avoidable churn from `onDraw`, `onBindViewHolder`, and per-frame callbacks; hoist reusable `Paint`, `Rect`, formatter, and matrix state where ownership and thread safety permit.
- 🟠 Instrument user-visible boundaries with constant `androidx.tracing` labels so `TraceSectionMetric` can aggregate them in CI.
- 🟠 Use sampled profiling or system traces; treat instrumented method-trace *timings* as unusable, and read only its call counts.
- 🔴 Give every in-memory cache a measured, device-relative budget; `ActivityManager.getMemoryClass()` is a useful sizing input.
- 🔴 Handle modern `onTrimMemory` signals: `UI_HIDDEN` and `BACKGROUND`. The five legacy pressure levels stopped being dispatched from API 34.
- 🔺 Do not set `largeHeap="true"` without a measured working-set justification; it does not increase Android 17's Memory Limiter budget.
- 🔴 Instrument `ApplicationExitInfo` for both `REASON_LOW_MEMORY` and the Memory Limiter (`REASON_OTHER` + `MemoryLimiter:AnonSwap` on API 37.0 and 37.1, `REASON_MEMORY_LIMITER` from 37.2).
- 🟠 Watch the memory vitals and the DEX optimisation score in Play Console. From 15 February 2027 they can affect your visibility.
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

You can now turn "it feels slow" into a number, follow the longest bar in a trace down to a line of code, and prove that a change helped. You can tell which kind of memory grew, name the object that holds a closed screen, and say whether growth is a leak or a cache without a limit.

**Next on the [README's route](README.md): [chapter 15](15-crash-anr-and-observability.md)**, about the times the app does not just slow down but stops, and about learning of it from phones you will never hold.

**Previous:** [← 13 · Concurrency, Background Work & Platform Limits](13-concurrency-and-background-work.md) · **Index:** [README](README.md) · **Next:** [15 · Crashes, ANRs & Observability →](15-crash-anr-and-observability.md)
