# 13 · Concurrency, Background Work & Platform Limits

> Android concurrency is not "use a background thread". It is a negotiation with four independent authorities: the frame deadline enforced by `Choreographer`, the process lifecycle enforced by `ActivityManagerService`, the battery policy enforced by Doze and standby buckets, and the schedulers (`JobScheduler`, `AlarmManager`) that decide *when* your code is allowed to exist at all.

**In this chapter:**
[Precise definitions](#precise-definitions) · [Threads](#threads-on-android) · [Looper](#looper) · [MessageQueue](#messagequeue-internals) · [Message & the pool](#message-and-the-object-pool) · [Handler](#handler) · [Choreographer](#choreographer-and-frame-scheduling) · [Executors](#executor--executorservice) · [Java Memory Model](#java-memory-model-on-android) · [WorkManager](#workmanager) · [JobScheduler](#jobscheduler) · [AlarmManager](#alarmmanager) · [Services & foreground services](#services--foreground-services) · [Power management & background limits](#power-management--background-limits) · [Notifications](#notifications) · [FCM](#fcm-as-a-background-trigger) · [Design patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of an Android app process as a **restaurant kitchen with one head chef (the Main Thread)** who must plate a dish every **8.3 ms to 16.6 ms** whenever the dining-room bell (`Choreographer` VSYNC) rings. Orders arrive on a single conveyor belt (`MessageQueue`) sorted by target timestamp (`when`), and the chef pulls them one by one (`Looper.loop()`). If you ask the head chef to drive across town to buy groceries (network I/O or disk queries on the main thread), the conveyor belt freezes, no plates go out (jank), and after 5 seconds the health inspector (`ActivityManagerService`) shuts the restaurant down (**ANR**). Prep cooks (`Dispatchers.IO`, `ThreadPoolExecutor`) handle slow prep in the back room, while night-shift delivery trucks (`WorkManager`, `JobScheduler`) haul heavy freight on the city's schedule—pausing whenever city-wide curfews (**Doze mode** and **App Standby Buckets**) close the roads.

| Layer | What problem it solves | Primary tool | Survives process death? |
|---|---|---|---|
| **UI Event Loop** | Mutate views and draw frames without locks on a single thread | `Looper`, `MessageQueue`, `Handler`, `Choreographer` | ❌ No (lives in RAM) |
| **In-Process Workers** | Move blocking I/O and CPU math off the main thread while the app is alive | Coroutines (`Dispatchers.IO`/`Default`), `ThreadPoolExecutor` | ❌ No (dies with process) |
| **Visible Long-Running Work** | Keep the process elevated while performing a task the user is actively watching | `ForegroundService` (with mandatory `foregroundServiceType`) | 🟡 Only via explicit handoff |
| **Deferrable Durable Work** | Guarantee eventual execution across process death, Doze, and device reboot | `WorkManager` (`WorkSpec` in Room → `JobScheduler`) | ✅ Yes (persisted in SQLite) |
| **Exact Wall-Clock Triggers** | Fire at a specific calendar instant regardless of app state (alarms, reminders) | `AlarmManager` + `PendingIntent` | 🟡 Until reboot (must reschedule on `BOOT_COMPLETED`) |

---

```mermaid
flowchart LR
  subgraph InProcess["In-process: the message loop"]
    H[Handler.post] --> MQ["MessageQueue<br/>singly-linked list<br/>ordered by when"]
    MQ --> Poll["next() blocks in<br/>nativePollOnce → epoll_wait"]
    Poll --> Loop["Looper.loop()<br/>msg.target.dispatchMessage"]
    Loop --> App["Runnable.run() / handleMessage"]
  end
  subgraph Deferred["Cross-process: deferrable work"]
    WM["WorkManager<br/>(Room: WorkSpec rows)"] --> JS[JobScheduler]
    JS --> WW["WorkerWrapper → doWork()"]
  end
  subgraph Timed["Cross-process: wall-clock work"]
    AM[AlarmManager] --> PI[PendingIntent]
  end
```

```mermaid
sequenceDiagram
  participant SF as SurfaceFlinger
  participant C as Choreographer
  participant MQ as MessageQueue
  participant VRI as ViewRootImpl
  participant RT as RenderThread
  VRI->>MQ: postSyncBarrier() — sync messages now blocked
  SF-->>C: vsync signal (DisplayEventReceiver)
  C->>MQ: async Message (bypasses the barrier)
  C->>C: CALLBACK_INPUT
  C->>C: CALLBACK_ANIMATION
  C->>C: CALLBACK_INSETS_ANIMATION
  C->>VRI: CALLBACK_TRAVERSAL
  VRI->>MQ: removeSyncBarrier(token)
  VRI->>VRI: measure/layout/draw
  VRI->>RT: syncAndDrawFrame()
  C->>C: CALLBACK_COMMIT
```

---

## Precise definitions

| Term | Precise definition | Senior-level trap |
|---|---|---|
| **Thread** | A `java.lang.Thread` on ART is 1:1 with a kernel task created by `pthread_create`. It has its own stack, its own `nice` value, and its own scheduler entity. | There are no green threads on ART. Every `Thread` you create is a kernel-visible resource. |
| **Looper** | A per-thread object holding one `MessageQueue`, stored in a static `ThreadLocal`, that runs a dispatch loop until a quit-capable queue terminates. | A thread has 0 or 1 Loopers for its lifetime. You cannot move a Looper between threads or prepare a second one after quitting. |
| **Message loop / event loop** | A single-threaded consumer that pulls units of work from a queue and executes them to completion, one at a time. | "Single-threaded" is a *safety* property, not a *performance* property; a 200 ms callback stalls everything behind it. |
| **Main thread vs UI thread** | On Android they are the same thread for the ordinary app process: the thread that runs `ActivityThread.main()` and owns `Looper.getMainLooper()`. | A `SurfaceView`/`Presentation` on a secondary display still dispatches through this same Looper; "UI thread" is not per-window. |
| **Blocking** | Occupying a kernel thread until an operation completes — parking, `sleep`, or synchronous I/O. | Blocking the main Looper is measured against the 5 s input-dispatch ANR budget, not against "feels slow". |
| **Suspending** | Saving a coroutine continuation and returning the carrier thread to its dispatcher until resumption. | Suspension does not survive process death; only a persisted `WorkSpec` row does. |
| **Deferrable work** | Work whose correctness does not depend on *when* it runs, only that it eventually runs. | This is the single question that decides WorkManager vs `AlarmManager`. Get it wrong and you either burn battery or miss a user-visible deadline. |
| **Exact alarm** | A request for delivery at a specified wall-clock or elapsed-time instant without ordinary batching, as close to that instant as the running system permits. | `setAlarmClock()` is Doze-exempt, but on API 31+ it still requires `SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`, or an applicable system exemption. |
| **Idempotence** | Running the operation twice produces the same externally visible result as running it once. | Every WorkManager `Worker` must be idempotent, because `Result.retry()`, process death, and OS rescheduling can all replay it. |
| **Quota** | A rolling-window budget of execution time or wakeups granted by the system per app, per standby bucket. | The charged unit depends on the mechanism: jobs consume runtime, while alarm limits count wakeups. One long job or too many alarms can exhaust its budget. |
| **Happens-before** | A partial order such that if A *happens-before* B, all writes visible to A are visible to B. | Absence of a happens-before edge means a legal-but-surprising reordering, and ARM devices actually perform those reorderings that your x86 unit tests never will. |
| **Safe publication** | Making an object visible to other threads only after its construction is complete and its state is reachable through a happens-before edge. | Starting a thread or registering a listener inside a constructor publishes a partially-built `this`. |

---

## Threads on Android

### 1 · In one line
A `Thread` is a kernel-scheduled Linux task with a reserved stack, a `nice` value, and a cgroup — expensive enough that Android gives you `Looper`, executors, and coroutines specifically so you create fewer of them.

### 2 · The problem it solves
Android 1.0 shipped exactly one usable concurrency primitive: `java.lang.Thread`. The UI toolkit is not thread-safe by design, so every piece of work that touched the network, disk, SQLite, or a bitmap decode had to be moved off the main thread by hand, and every result had to be moved back by hand. Apps that did the naive thing — `new Thread { view.setText(...) }.start()` — got `CalledFromWrongThreadException` at best and silent view-tree corruption at worst. Apps that did the *cautious* thing — spawn a thread per request — discovered that 60 concurrent threads on a 2011 device meant scheduler thrash and OOM. Threads solve "get off the main thread"; they solve nothing else.

### 3 · Why it was designed this way
ART has no green threads. `Thread.start()` bottoms out in `pthread_create`, so a Java thread *is* a kernel task and the kernel scheduler — not the runtime — decides who runs. That single decision propagates everywhere:

- Priority must be expressible to the kernel, so Android exposes named scheduler priorities through `Process.setThreadPriority()`, mapping them onto Linux nice values and Android scheduling groups. `Thread.setPriority()` uses a coarser Java 1–10 abstraction and obscures those Android-specific semantics.
- Because threads are expensive and the frame deadline is hard, the framework confines UI mutation to one thread instead of locking the View hierarchy. That is the design that makes `Looper`/`Handler` mandatory rather than optional.

### 4 · 🏗️ How it works internally
`Thread.start()` → `Thread.nativeCreate()` → `Thread::CreateNativeThread` in ART → `pthread_create` with an explicitly sized stack.

- **Stack size.** The commonly quoted figure is ~1 MB per thread. Treat it as *reserved virtual address space*, not resident memory: pages are committed lazily as the stack actually grows, so a mostly-idle thread costs far less RSS than 1 MB. The real default is runtime- and ABI-dependent (64-bit ARM differs from 32-bit). 🟡 Do not quote a single number in a design review; measure instead.
- **Priority.** `Process.setThreadPriority(tid, priority)` calls `setpriority(PRIO_PROCESS, tid, nice)`. `THREAD_PRIORITY_BACKGROUND` is **+10 nice**, and Android additionally places such threads in a **background scheduling group/cgroup with reduced weight**. Under contention they receive a smaller CPU share than foreground work; this is relative weighting, **not** a guaranteed percentage, and on an idle device a background thread can use 100% of a core.
- **Inheritance.** A new thread inherits the priority of the thread that created it. A worker spawned from the main thread starts at *foreground* priority and will happily compete with rendering until you demote it.
- **Naming.** Linux `comm` names are limited to 15 bytes plus the null terminator (`prctl(PR_SET_NAME)`), which is why long names look truncated in Perfetto and `/proc/<pid>/task/<tid>/comm`.

### 5 · Example
```kotlin
// ❌ BROKEN: unowned thread, foreground priority (inherited from main),
// touches a View off the main thread, and outlives the Activity.
fun loadBroken(activity: DetailActivity, url: String) {
    Thread {
        val bitmap = decode(url)                 // competes with the render thread
        activity.imageView.setImageBitmap(bitmap) // CalledFromWrongThreadException
    }.start()
}

// 🟠 THREAD-AFFINITY FIX ONLY: named, demoted, and posted back through main.
// It still has no lifecycle owner, so prefer the coroutine form below.
fun loadThreadAffineOnly(activity: DetailActivity, url: String) {
    val main = Handler(Looper.getMainLooper())
    Thread({
        Process.setThreadPriority(Process.THREAD_PRIORITY_BACKGROUND) // nice +10 + bg cgroup
        val bitmap = decode(url)
        main.post { activity.imageView.setImageBitmap(bitmap) }
    }, "img-decode").start()   // ≤15 chars so Perfetto shows it intact
}

// 🟢 PREFERRED: the scope owns cancellation; the dispatcher owns the thread.
class DetailViewModel(private val io: CoroutineDispatcher = Dispatchers.IO) : ViewModel() {
    private val _image = MutableStateFlow<Bitmap?>(null)
    val image: StateFlow<Bitmap?> = _image.asStateFlow()

    fun load(url: String) = viewModelScope.launch {
        _image.value = withContext(io) { decode(url) } // cancelled with the ViewModel
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- `Thread.setPriority(1..10)` maps through ART's Java-priority table; it is **not** equivalent to choosing Android's named `Process.THREAD_PRIORITY_*` values and scheduling-group behavior. Prefer the `Process` API when Android scheduler intent matters.
- Demoting to `THREAD_PRIORITY_BACKGROUND` is not free insurance: a background thread holding a lock that the main thread wants causes **priority inversion**, and the main thread waits at background speed.
- `Thread.stop()`/`suspend()` do not exist as usable APIs; `interrupt()` only unblocks interruptible operations and is ignored by a tight CPU loop.
- An uncaught exception on a plain `Thread` reaches `Thread.getDefaultUncaughtExceptionHandler()` and crashes the process — there is no `AsyncTask`-style swallowing, which is a feature.
- Daemon threads are killed abruptly at process exit with no chance to flush; never write files from one.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Each thread costs 1 MB of RAM." | A commonly observed default is roughly that much *reserved address space*, but both the reservation and resident pages are runtime/ABI/workload dependent. Measure the process you ship. |
| "`THREAD_PRIORITY_BACKGROUND` limits the thread to ~5–10% CPU." | It sets nice +10 and a low-weight background cgroup. That is a *share under contention*; an otherwise idle device grants it a full core. |
| "More threads = faster." | Past the core count you buy context switches, cache thrash, and competition with the render thread. Throughput usually falls. |
| "A background thread can't cause an ANR." | It can: hold a lock, a `ContentProvider`, or a Binder reply that the main thread needs, and the ANR is attributed to main. |

### 8 · ✅❌ Pros & cons
| Aspect | Raw `Thread` | Cost / consequence |
|---|---|---|
| Creation | Kernel task creation plus stack reservation | Fine once, disastrous per list item |
| Memory | A reserved stack plus runtime bookkeeping; RSS depends on pages touched | Thread-per-request explodes virtual address use on 32-bit ABIs |
| Cancellation | ✅ `interrupt()` only for interruptible blocking | ❌ No structured cancellation, no parent/child |
| Result delivery | ❌ Manual `Handler.post` or `Future` | Easy to leak the destination object |
| Observability | ✅ Named threads appear in Perfetto/ANR traces | ❌ No built-in tracing of *why* it was started |
| Priority control | ✅ Precise via `Process.setThreadPriority` | ❌ Easy to forget; inherits foreground priority |

### 9 · 🎯 When to use / avoid
| Use a raw `Thread` when | Avoid — use instead |
|---|---|
| You need a long-lived dedicated loop with its own `Looper` | …a one-shot task → `Dispatchers.IO` / a bounded `ThreadPoolExecutor` |
| You are inside a library that must not depend on kotlinx-coroutines | …UI-scoped work → `viewModelScope` / `lifecycleScope` |
| You need exact control of stack size or priority for a native bridge | …thread-per-item in a list → a shared pool with backpressure |
| You are writing a `HandlerThread`-style component | …durable work → `WorkManager` (`Thread` dies with the process) |

### 10 · 🔍 How to observe it
- `adb shell ps -T -p <pid>` lists every thread with its name and nice value; `adb shell cat /proc/<pid>/task/<tid>/stat` shows the raw priority.
- Perfetto's per-thread tracks show *runnable* (waiting for CPU) versus *running* time — that gap is what priority actually changes.
- `StrictMode.ThreadPolicy` with `detectDiskReads()`/`detectNetwork()` catches main-thread I/O before it becomes an ANR.
- Play Vitals attributes ANRs to the main thread's stack even when the real culprit is a background lock holder.

### 11 · 📚 References
- Processes and threads overview: <https://developer.android.com/guide/components/processes-and-threads>
- Threading performance guidance: <https://developer.android.com/topic/performance/threads>
- `android.os.Process` (priority constants): <https://developer.android.com/reference/android/os/Process>
- `StrictMode`: <https://developer.android.com/reference/android/os/StrictMode>
- ANR diagnosis: <https://developer.android.com/topic/performance/vitals/anr>

---

## `Looper`

### 1 · In one line
A `Looper` is the per-thread engine that owns one `MessageQueue` and runs `for(;;) { dispatch(queue.next()) }` — turning a bare thread into a serialized executor with a stable identity.

### 2 · The problem it solves
Without a Looper, "run this on the UI thread" has no meaning: there is no rendezvous point where another thread can hand work to a running thread. Before the loop existed as a first-class object, cross-thread UI updates required either locking the View hierarchy (which the toolkit refuses to do, for frame-rate reasons) or polling. The Looper gives every thread that wants one a **named, addressable, ordered inbox** and gives the framework a place to serialize input, vsync, lifecycle callbacks, and framework-posted IPC results.

### 3 · Why it was designed this way
Thread confinement was chosen over locking because the UI thread has a hard 16.6/11.1/8.3 ms deadline. Fine-grained locks inside `View` would add uncontended-lock overhead to every property write and would still permit priority inversion against the render thread. Confinement serializes mutation; within a frame, `Choreographer` then imposes its input → animation → traversal order. The cost — one blocking callback stalls everything — is accepted deliberately and made visible through ANRs.

Storage in a `static ThreadLocal` (rather than a map keyed by thread) means lookup is a TLS read with no lock, which matters because `Handler` construction and `Looper.myLooper()` are on hot paths.

### 4 · 🏗️ How it works internally
```text
Looper
 ├─ static ThreadLocal<Looper> sThreadLocal   // one Looper per thread, ever
 ├─ static Looper sMainLooper                 // set once by ActivityThread
 ├─ final MessageQueue mQueue
 └─ final Thread mThread
```
- **`Looper.prepare()`** creates `new Looper(quitAllowed = true)` and stores it in `sThreadLocal`. Calling it twice on the same thread throws `RuntimeException("Only one Looper may be created per thread")` — the guard is a null-check on the existing `ThreadLocal` value.
- **`Looper.prepareMainLooper()`** is called exactly once by `ActivityThread.main()` with `quitAllowed = false`, then publishes the instance to `sMainLooper`. That flag is the whole reason the main Looper cannot be shut down: `MessageQueue.quit()` throws `IllegalStateException("Main thread not allowed to quit.")`.
- **`Looper.loop()`** asserts a Looper exists on the current thread, then spins. Modern AOSP factors one iteration into `loopOnce()`, which fetches `queue.next()`, returns `false` when that returns `null`, and otherwise calls `msg.target.dispatchMessage(msg)` and recycles the message. `loop()` therefore **only returns when the queue is quitting** — a `null` from `next()` is the loop's termination signal, and only a quit-capable queue can produce it.
- **`quit()` vs `quitSafely()`**: `quit()` discards *all* pending messages including already-due ones; `quitSafely()` dispatches messages whose `when` has already elapsed, then stops. Both mark the queue as quitting so `next()` returns `null`.
- **`myLooper()`** is a `ThreadLocal.get()`; **`getMainLooper()`** is a static field read and is safe from any thread. `Looper.getMainLooper().thread === Looper.myLooper()?.thread` is the honest way to ask "am I on main".
- `Looper.setMessageLogging(Printer)` wraps every dispatch with `>>>>> Dispatching to …` / `<<<<< Finished to …` lines — the hook every "block canary" library builds on.

### 5 · Example
```kotlin
// ❌ BROKEN: a Handler needs a Looper, and a plain Thread has none.
// Throws: RuntimeException "Can't create handler inside thread Thread[worker,5,main]
//         that has not called Looper.prepare()"
Thread {
    val h = Handler()          // 🔴 also the deprecated no-arg constructor
    h.post { println("never") }
}.start()

// ✅ FIXED: give the thread a Looper, and give the loop an exit.
class GeoTracker : Thread("geo-tracker") {
    @Volatile private var looper: Looper? = null
    @Volatile private var shutdownRequested = false

    override fun run() {
        Looper.prepare()                       // quitAllowed = true
        looper = Looper.myLooper()
        val handler = Handler(looper!!) { msg -> onFix(msg.obj as Location); true }
        registerLocationCallbacks(handler)
        if (shutdownRequested) looper!!.quitSafely()
        Looper.loop()                          // returns only after quitSafely()
        unregisterLocationCallbacks()          // reached; runs on this thread
    }

    fun shutdown() {
        // Also handles shutdown racing ahead of Looper.prepare().
        shutdownRequested = true
        looper?.quitSafely()
    }
}

// 🟢 In practice, use HandlerThread — it does exactly the above,
// and getLooper() blocks until the loop is actually prepared (no race).
val thread = HandlerThread("geo-tracker", Process.THREAD_PRIORITY_BACKGROUND).apply { start() }
val handler = Handler(thread.looper)
// ... later:
thread.quitSafely()
```

### 6 · ⚠️ Caveats & gotchas
- `HandlerThread.getLooper()` returns `null` if the thread has not started; the real implementation `wait()`s until `run()` has prepared the Looper, so calling it *before* `start()` returns `null` and calling it *after* blocks briefly. Always `start()` first.
- Forgetting `quit()`/`quitSafely()` on a `HandlerThread` leaks a live kernel thread for the life of the process — it will never be garbage collected because a running thread is a GC root.
- `quit()` on a queue with a pending `postDelayed` cleanup callback silently drops that cleanup. Prefer `quitSafely()` unless you are tearing down for real.
- Any exception escaping `dispatchMessage` unwinds out of `Looper.loop()` and terminates that thread; Android's default uncaught-exception handler then kills the app process. If custom infrastructure intercepts the exception without terminating the process, the Looper thread is still gone and later posts fail.
- In a local JVM test, Android Looper APIs are stubbed (or return defaults only under special test configuration). Use Robolectric or an instrumentation test.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The main Looper can be paused or quit." | `prepareMainLooper()` passes `quitAllowed = false`; `quit()` throws `IllegalStateException`. Only the process ending stops it. |
| "`Looper.loop()` burns CPU spinning." | It sleeps inside `epoll_wait` in `nativePollOnce`; an idle app's main thread consumes essentially no CPU. |
| "Each `Handler` has its own loop." | Many Handlers share one Looper. The Handler is just the `target` field on each `Message`. |
| "A thread can be given a second Looper for a different queue." | One Looper per thread for the thread's whole life; `prepare()` twice throws. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Ordering | Total order per thread; reasoning is trivial | Head-of-line blocking is total too |
| Cost | One thread, one queue, one eventfd; idle cost ≈ 0 | Every Looper thread is a permanent GC root |
| Cross-thread handoff | The producer never waits for the consumer; it holds only the queue's short monitor | No return value; results need a second hop |
| Debuggability | `setMessageLogging`, `dumpsys`, Perfetto slices | Stack traces show only the *dispatch*, not the *post* site |

### 9 · 🎯 When to use / avoid
| Use | Avoid — use instead |
|---|---|
| A long-lived component that must serialize callbacks on its own thread (camera, sensors, media) | Ad-hoc background work → `Dispatchers.IO` |
| Interop with framework APIs that require a `Looper` (`LocationManager`, `SensorManager`, `MediaCodec` callbacks) | A private Looper to "avoid coroutines" → `newSingleThreadContext` is rarely better, but `limitedParallelism(1)` usually is |
| Deterministic single-threaded test harnesses via Robolectric's shadow Looper | CPU-bound parallel work → `Dispatchers.Default` |

### 10 · 🔍 How to observe it
- `adb shell dumpsys activity <pkg>` and ANR traces show the main thread parked in `nativePollOnce` when it is genuinely idle — that is the "healthy" stack.
- `Looper.getMainLooper().setMessageLogging { Log.d("loop", it) }` prints every dispatch with the target Handler and callback class.
- Perfetto's `Looper` / `android_looper` slices attribute each dispatch to a message.

### 11 · 📚 References
- `Looper`: <https://developer.android.com/reference/android/os/Looper>
- `Looper.quitSafely()`: <https://developer.android.com/reference/android/os/Looper#quitSafely()>
- `HandlerThread`: <https://developer.android.com/reference/android/os/HandlerThread>
- AOSP source: <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/Looper.java>

---
## `MessageQueue` internals

### 1 · In one line
`MessageQueue` is a **singly-linked list ordered by `when` (uptime millis)** whose consumer sleeps in `epoll_wait` — not a ring buffer, not a `BlockingQueue`, and not FIFO.

### 2 · The problem it solves
A UI thread needs four things a plain FIFO cannot give it at once: (a) run this now, (b) run this in 250 ms, (c) run this before anything else, and (d) run the next frame *ahead of* stale work that was queued earlier. It must do all of that while consuming **zero CPU when idle**, because the alternative — polling — costs battery on a device that is idle 99% of the time. `MessageQueue` is the data structure that satisfies delay, priority-by-time, barrier-based preemption, and an interruptible sleep in one object.

### 3 · Why it was designed this way
Three constraints drove it:

1. **Delays are first-class**, so entries must be ordered by absolute wake time (`when`), not arrival. Sorting makes the earliest *eligible* message's timestamp the next poll deadline; with a sync barrier at the head, eligibility may instead come from a later async message.
2. **Sleep must be interruptible from other threads and from the kernel**, so the native side registers an `eventfd` with `epoll`. `nativeWake` writes 8 bytes to that fd; the same epoll set also carries app-registered fds (input channels, vsync), which is why input and vsync arrive through the *same* mechanism as `postDelayed`.
3. **The main queue is short.** Typically a handful of entries, so an O(n) sorted insert is cheaper than maintaining a heap and far cheaper than allocating tree nodes. The design trades asymptotics for allocation-freedom.

### 4 · 🏗️ How it works internally

**Structure.** `Message mMessages` is the head. Each `Message` has a `next` pointer. There is no tail pointer and no array.

**`enqueueMessage(msg, when)`** — under `synchronized (this)`:
1. Throws `IllegalStateException("… This message is already in use.")` if `msg.isInUse()`, and throws if `msg.target == null` from public API (a null target is reserved for barriers).
2. If the queue is empty, or `when == 0`, or `when < head.when` → the message becomes the new head, and `needWake = mBlocked`.
3. Otherwise it walks the list to find the first node with a later `when` and links in front of it.
4. **`needWake` is conditional, and this is the subtle part.** For a mid-list insert it starts as `mBlocked && head.target == null && msg.isAsynchronous()` — i.e. *only* when the consumer is asleep **and** a sync barrier sits at the head **and** the new message is asynchronous. During the walk, if any earlier asynchronous message is found, `needWake` is cleared again, because the sleeper is already scheduled to wake for that earlier one.
5. `nativeWake(mPtr)` is called only if `needWake` survived.

> The consequence: enqueuing a *synchronous* message behind an active sync barrier does **not** wake the poller at all. It will simply be found on the next natural wake-up. A late post during frame scheduling can therefore be barrier-induced; lateness can also come from an already-running callback, so a delay alone does not prove the cause.

**`next()`** — the consumer:
1. Calls `nativePollOnce(mPtr, nextPollTimeoutMillis)` which enters `epoll_wait()` on the wake `eventfd` plus any registered fds. `-1` means sleep indefinitely; `0` means poll and return.
2. On wake, under the lock, it inspects the head. **If `head.target == null` it is a sync barrier**: the loop walks forward to the first message with `isAsynchronous() == true` and dispatches only that. All synchronous messages are skipped while the barrier is present.
3. If the chosen message's `when > now`, it computes `nextPollTimeoutMillis = min(when - now, Integer.MAX_VALUE)` and loops back to sleep.
4. If nothing is ready, it runs registered **`IdleHandler`s** exactly once per idle transition; an `IdleHandler` returning `false` is unregistered, `true` keeps it. Because idle handlers ran, the queue then polls again with timeout `0` before sleeping.
5. If the queue is quitting, it returns `null` and `Looper.loop()` exits.

**Sync barriers.** `postSyncBarrier()` inserts a target-less `Message` at the appropriate position and returns an int token; `removeSyncBarrier(token)` removes it. Both are `@hide` framework API — `ViewRootImpl` posts a barrier in `scheduleTraversals()` and removes it in `doTraversal()`. App code cannot call them (nor should it), but every app *observes* them.

**Async messages.** `Message.setAsynchronous(true)`, or a Handler created with `Handler.createAsync(looper)`, marks a message as barrier-immune. `Choreographer` uses exactly this so frame callbacks jump the queue.

### 5 · Example
```kotlin
// Trace of handler.postDelayed(r, 100) on the main thread.
val handler = Handler(Looper.getMainLooper())
handler.postDelayed({ updateBadge() }, 100)

// 1. postDelayed → sendMessageDelayed → sendMessageAtTime(msg, uptimeMillis() + 100)
//    The Runnable is wrapped: msg.callback = r, msg.target = handler, msg.when = t+100.
// 2. enqueueMessage walks the list and links msg by `when`.
//    needWake is FALSE here if a frame sync barrier is active and msg is synchronous.
// 3. The main thread sleeps in nativePollOnce → epoll_wait(timeout = eligibleWhen - now).
// 4. On wake, next() returns msg; Looper.loop() calls msg.target.dispatchMessage(msg);
//    because msg.callback != null the Runnable path runs and handleMessage is skipped.
// 5. msg.recycleUnchecked() clears the fields and returns it to Message.sPool.
```

```text
Main-thread timeline during a janky frame
 t=0 ms    ViewRootImpl.scheduleTraversals() → postSyncBarrier()   [sync msgs blocked]
 t=1 ms    handler.post(r) enqueued as a SYNCHRONOUS message behind the barrier
 t=8 ms    vsync → Choreographer posts an ASYNC message → bypasses the barrier ✅
 t=8 ms    doTraversal() removes the barrier, then begins measure/layout/draw
 t=8–58 ms traversal occupies main for 50 ms (jank)
 t=58 ms   r finally dispatches; it was barrier-blocked first, then head-of-line blocked
```

> 🌍 **Real-world analogy:** A sync barrier (`msg.target == null`) is like an **airport VIP security stanchion** dropped across the regular boarding line when the flight crew (`Choreographer`) arrives. Regular passengers (synchronous `Handler.post` messages) keep lining up behind the stanchion in timestamp order, but the gate agent (`MessageQueue.next()`) ignores them and scans down the line to wave through only badged crew members (`FLAG_ASYNCHRONOUS` frame messages) until the flight deck is ready and removes the stanchion (`removeSyncBarrier`).

**Step-by-Step Dry Run: `Looper` + `MessageQueue` + VSYNC Sync Barrier**

| Step / Time (`uptimeMillis`) | Actor & Call | `MessageQueue` Linked-List State (`head -> ...`) | `mBlocked` / `epoll` State | What Executes & Why |
|---|---|---|---|---|
| **1 · `t = 100 ms`** | Main thread idle | `[ msgA(sync, when=250, target=H1) ]` | `mBlocked = true`, sleeping in `nativePollOnce(timeout = 150 ms)` | Nothing due for 150 ms; kernel thread sleeps with zero CPU usage. |
| **2 · `t = 102 ms`** | `View.invalidate()` → `ViewRootImpl.scheduleTraversals()` | `[ BARRIER(token=42, when=102, target=null) -> msgA(sync, when=250) ]` | Still `mBlocked = true` (barrier insert alone does not wake `epoll`) | `postSyncBarrier()` inserts a target-less message ahead of due work; `FrameDisplayEventReceiver` requests next VSYNC. |
| **3 · `t = 104 ms`** | Background thread calls `handler.post(runnableB)` | `[ BARRIER(token=42) -> msgB(sync, when=104, target=H1) -> msgA(sync, when=250) ]` | Still `mBlocked = true` (`needWake = false` because `head.target == null` and `msgB` is synchronous) | `msgB` is linked behind the barrier. Because the barrier blocks synchronous messages, `nativeWake()` is skipped! |
| **4 · `t = 108 ms`** | VSYNC arrives → `Choreographer` posts async frame message | `[ BARRIER(token=42) -> msgB(sync, 104) -> msgFrame(ASYNC, when=108, target=FrameHandler) -> msgA(sync, 250) ]` | `needWake = true` → `nativeWake()` writes to `eventfd`; `epoll_wait` wakes | `next()` sees `head.target == null` (barrier), skips synchronous `msgB`, finds `msgFrame` (`isAsynchronous == true`), and unlinks `msgFrame`. |
| **5 · `t = 108 ms`** | `Looper.loopOnce()` dispatches `msgFrame` | `[ BARRIER(token=42) -> msgB(sync, 104) -> msgA(sync, 250) ]` | `mBlocked = false` (running on CPU) | `Choreographer.doFrame()` runs `CALLBACK_INPUT` → `CALLBACK_ANIMATION` → `CALLBACK_TRAVERSAL`. Inside `doTraversal()`, `removeSyncBarrier(42)` unlinks the barrier. |
| **6 · `t = 114 ms`** | Frame finishes; `Looper` calls `queue.next()` | `[ msgB(sync, when=104) -> msgA(sync, when=250) ]` | `mBlocked = false` (`msgB.when <= 114`) | With the barrier gone, `msgB` at the head is immediately eligible and dispatches (`runnableB.run()`), then recycles into `Message.sPool`. |
```kotlin
// Observing idle transitions without @hide APIs:
// an IdleHandler tells you that nothing is due at this instant.
Looper.myQueue().addIdleHandler {
    Log.d("mq", "main queue idle at ${SystemClock.uptimeMillis()}")
    true   // keep observing; return false to unregister
}
```

### 6 · ⚠️ Caveats & gotchas
- **`when` is `SystemClock.uptimeMillis()`**, which does **not** advance during deep sleep. A `postDelayed(r, 60_000)` on a device that suspends for 10 minutes still fires 60 s of *awake* time later. Anything that must track wall clock needs `AlarmManager`.
- Insertion is O(n). Thousands of pending delayed messages (a common bug with per-item timers) makes every `post` quadratic *and* makes the `synchronized (this)` section long enough to be seen from other threads.
- `postAtFrontOfQueue()` sets `when = 0`, which jumps ahead of everything *including* other front-of-queue messages already there. Repeated use starves the rest of the queue and is explicitly discouraged.
- `IdleHandler` "idle" means **nothing is due right now**, not "nothing is pending". With a message scheduled 5 s out, the queue is idle immediately, and your idle handler runs while the app is visibly busy.
- Removing a message that is currently being dispatched does nothing — `next()` already unlinked it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "It is a FIFO queue." | It is time-ordered. A `postDelayed(r, 0)` posted later can run before a `postDelayed(r2, 50)` posted earlier. |
| "It is a ring buffer / `BlockingQueue`." | It is a hand-rolled singly-linked list with a native side; there is no capacity and no `put`/`take`. |
| "Every enqueue wakes the looper." | Only when `needWake` is true — new earliest head while blocked, or the earliest eligible async message behind a barrier. |
| "Async messages are higher priority." | They are *barrier-immune*. Without an active sync barrier an async message has no advantage at all. |
| "The queue drops messages under load." | A live queue has no capacity-based dropping or backpressure; it can grow until jank/OOM. A queue that is quitting rejects new sends instead. |

### 8 · ✅❌ Pros & cons
| Property | ✅ Benefit | ❌ Cost |
|---|---|---|
| Sorted linked list | No separate node allocation per insert; the earliest eligible timestamp determines the sleep deadline | O(n) insert; pathological with large queues |
| `epoll` + `eventfd` sleep | No busy-spin while idle; input/vsync/messages share one wait | Requires JNI + a native peer (`mPtr`); not testable in pure JVM |
| Sync barrier | Frame work preempts stale app work without priorities | `@hide`; invisible in stack traces; causes "late timer" mysteries |
| Unbounded | No capacity rejection while the queue is live | No backpressure — a spamming producer is only visible as jank/OOM |

### 9 · 🎯 When to use / avoid
| Use | Avoid — use instead |
|---|---|
| Reading `Looper.myQueue().isIdle` / `addIdleHandler` for deferred non-critical init | Deferring startup work with `postDelayed(…, 500)` → use `IdleHandler` or `Lifecycle` callbacks, which have real semantics |
| `Handler.createAsync()` in a library that must render during traversals | Marking your own messages async "for speed" → it only bypasses barriers and weakens ordering |
| A single coalescing message (`removeMessages(WHAT); sendEmptyMessageDelayed(WHAT, 16)`) for rapid updates | One `postDelayed` per list item → O(n²) inserts |

### 10 · 🔍 How to observe it
- Perfetto with the `view` and `sched` categories shows the barrier window as the gap where only async frame messages dispatch.
- `Looper.getMainLooper().setMessageLogging { … }` prints `>>>>> Dispatching to Handler(...) {callback} what=…`, giving you the target class of every queued item.
- ANR traces show `nativePollOnce` at the top of a *healthy* idle main thread; anything else at the top is your culprit.

### 11 · 📚 References
- `MessageQueue`: <https://developer.android.com/reference/android/os/MessageQueue>
- `MessageQueue.IdleHandler`: <https://developer.android.com/reference/android/os/MessageQueue.IdleHandler>
- AOSP source (barrier + `needWake` logic): <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/MessageQueue.java>

---

## `Message` and the object pool

### 1 · In one line
`Message` is a mutable, recyclable envelope whose static free-list (`sPool`, capped at **50**) exists to stop the highest-frequency allocation in the framework from feeding the GC.

### 2 · The problem it solves
Framework scheduling and every `Handler.post {}` use `Message` envelopes, making them one of the framework's hottest short-lived allocations. On Dalvik — with a stop-the-world, non-generational collector — that allocation rate produced visible pauses. Pooling `Message` turned the common path into a pointer swap, and the API (`Message.obtain()` instead of `new Message()`) was made the documented default so third-party code inherits the benefit.

### 3 · Why it was designed this way
The pool is a **static, intrusive, singly-linked free list** rather than a `Queue<Message>` for three reasons: the `next` field already exists for queue linkage so pooling costs zero extra memory; a static list means no per-thread or per-Handler pool bookkeeping; and the cap (50) bounds the worst case — an app that recycles a burst of 10,000 messages does not permanently retain 10,000 envelopes. Beyond 50, `recycleUnchecked()` simply drops the message on the floor and lets the GC take it. That is the honest trade-off: the pool smooths the *common* rate, it does not promise zero garbage.

### 4 · 🏗️ How it works internally
```text
Message
 ├─ what, arg1, arg2 : Int      // primitive payload — free, no allocation
 ├─ obj              : Any?     // ⚠️ strong reference; the classic leak vector
 ├─ data             : Bundle?  // getData()/Kotlin `data` creates lazily; peekData() does not
 ├─ target           : Handler? // null ⇒ this Message is a sync barrier
 ├─ callback         : Runnable?// non-null ⇒ Runnable path in dispatchMessage
 ├─ when             : Long     // uptimeMillis deadline
 ├─ next             : Message? // doubles as queue link AND free-list link
 └─ flags            : Int      // FLAG_IN_USE | FLAG_ASYNCHRONOUS

companion:
 ├─ sPool     : Message?  (head of free list)
 ├─ sPoolSize : Int
 └─ MAX_POOL_SIZE = 50
```
- **`obtain()`** takes `sPoolSync`, pops the head, clears `flags`, decrements `sPoolSize`, returns it. Empty pool → `new Message()`.
- **`obtain(handler, what, obj)`** and friends are convenience overloads that set fields after popping.
- **`recycleUnchecked()`** sets `flags = FLAG_IN_USE`, nulls `obj`, `data`, `target`, `callback`, zeroes `what`/`arg1`/`arg2`/`when`, then pushes onto `sPool` **only if `sPoolSize < 50`**. Nulling `obj` and `data` is what actually releases whatever the message was carrying.
- **`recycle()`** is the public form: if the message is still in use it throws `IllegalStateException("This message cannot be recycled because it is still in use.")`.
- **The other, more common crash** comes from `MessageQueue.enqueueMessage`, which throws `IllegalStateException("<msg> This message is already in use.")` when you send the same `Message` instance twice.
- **Who recycles?** `Looper.loop()` calls `msg.recycleUnchecked()` after `dispatchMessage` returns. You almost never recycle manually; you do it only for a `Message` you obtained and then decided not to send.

### 5 · Example
```kotlin
private const val WHAT_PROGRESS = 1

// ❌ BROKEN: reusing one Message instance for repeated sends.
class UploadReporter(private val handler: Handler) {
    private val msg = Message.obtain(handler, WHAT_PROGRESS)  // obtained once
    fun report(percent: Int) {
        msg.arg1 = percent
        handler.sendMessage(msg)   // 2nd call ⇒ IllegalStateException
        // "… This message is already in use." — the first send set FLAG_IN_USE.
        // It remains in-use while queued/dispatching and while sitting in the pool.
    }
}

// ✅ FIXED: obtain per send; the bounded pool usually reuses the envelope.
class UploadReporterFixed(private val handler: Handler) {
    fun report(percent: Int) {
        // arg1/arg2/what avoid payload boxing; obtain() may still allocate if the pool is empty.
        handler.obtainMessage(WHAT_PROGRESS, percent, 0).sendToTarget()
    }
}

// ⚠️ The obj field is a STRONG reference held by the queue until dispatch.
// A 30-second delayed message carrying a Bitmap retains that Bitmap for 30 seconds.
fun postThumbnailBroken(handler: Handler, bitmap: Bitmap) {
    handler.sendMessageDelayed(handler.obtainMessage(2, bitmap), 30_000) // 🔴 retains ~MBs
}

fun postThumbnailFixed(handler: Handler, cacheKey: String) {
    handler.sendMessageDelayed(handler.obtainMessage(2, cacheKey), 30_000) // 🟢 retains a String
}
```

### 6 · ⚠️ Caveats & gotchas
- `Message.obj` and `Message.data` are strong references retained for the *entire* delay. Delayed messages carrying bitmaps, `Cursor`s, or Activity-scoped objects are a real leak class, distinct from the Handler leak.
- `msg.data` maps to `getData()` and allocates a `Bundle` lazily; `peekData()` observes without allocating. Prefer `what`/`arg1`/`arg2` for primitives.
- A `Message` sent via `Messenger` to another process is parcelled: `obj` must be a framework `Parcelable` (not an app class) and `replyTo` carries the reply `Messenger`. In-process rules do not apply.
- `handler.obtainMessage(...)` is preferable to `Message.obtain(handler, ...)` only for readability — both hit the same pool.
- Never keep a reference to a `Message` after sending it. Post-dispatch it has been recycled and its fields belong to someone else; reading them is a use-after-free in Java clothing.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The pool prevents GC." | It **reduces GC pressure**. Beyond 50 recycled messages the surplus is simply garbage, and every `Bundle`, boxed `Int`, or lambda you attach is still allocated normally. |
| "The pool is per-thread." | `sPool` is `static`, guarded by `sPoolSync`. All threads share the same 50 slots. |
| "`new Message()` is a bug." | It is legal and correct — just not free. The framework's own code uses `obtain()` because it is on the hottest path. |
| "Recycling is my job." | `Looper.loop()` recycles after dispatch. Manual `recycle()` on a sent message throws. |
| "`arg1`/`arg2` are a style choice." | They carry primitive payloads without boxing. A numeric value placed in `obj` requires an `Integer`; only implementation-cached small values may avoid a fresh allocation. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Allocation | Pointer swap instead of constructing a new envelope on the hot path | Bounded at 50 — bursts still allocate |
| Memory | The free-list retains at most 50 envelopes process-wide | Queued `obj`/`data` retention lasts the full delay |
| Correctness | `FLAG_IN_USE` turns reuse bugs into loud, immediate crashes | The crash message is easy to misread as a threading bug |
| Contention | One tiny static lock | Genuinely shared across all threads; a poor place for a long critical section (there isn't one) |

### 9 · 🎯 When to use / avoid
| Use | Avoid — use instead |
|---|---|
| `handler.obtainMessage(what, arg1, arg2)` for high-frequency primitive signals | `new Message()` in a per-frame path → `obtain()` |
| `Message.what` + `removeMessages(what)` to coalesce rapid updates | Passing large objects in `obj` on a delayed message → pass a key/ID |
| `Messenger` for a simple cross-process command channel | Reusing one `Message` instance → obtain per send |
| Plain `handler.post { }` when readability wins and the rate is low | Micro-optimising `obtain()` in a once-per-screen path |

### 10 · 🔍 How to observe it
- Android Studio Memory Profiler → record a Java/Kotlin allocation trace while scrolling; a healthy app shows very few `android.os.Message` allocations relative to dispatch count.
- LeakCanary reports the retention path `MessageQueue → Message → obj` distinctly from `Message → target → Handler`, which tells you which of the two leak classes you have.
- There is no public full-queue dump API; a heap dump can reveal retained `Message` instances and their `target`/`obj` chains when diagnosing a leak.

### 11 · 📚 References
- `Message`: <https://developer.android.com/reference/android/os/Message>
- `Message.obtain()`: <https://developer.android.com/reference/android/os/Message#obtain()>
- AOSP source (`MAX_POOL_SIZE`, `recycleUnchecked`): <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/Message.java>

---
## `Handler`

### 1 · In one line
A `Handler` is bound to exactly one `Looper` at construction and is simultaneously the *producer* API (`post`/`send`) and the *receiver* (`dispatchMessage`) — which is why a `Message` sitting in the queue keeps its Handler, and therefore its enclosing object, alive.

### 2 · The problem it solves
Given a `Looper` and a `MessageQueue`, you still need an answer to: *whose* code runs when this message comes out? Handler is that answer. It stamps `msg.target = this` on the way in and is called back on the way out, so one queue can multiplex work for dozens of unrelated components with no shared switch statement and no central registry. `Activity.runOnUiThread` delegates to the main thread (or runs inline when already there); `View.post` uses the attach-time Handler or stores work in the View's run queue until attachment.

### 3 · Why it was designed this way
The binding is decided **at construction, not at post time**, because deferring it would make delivery non-deterministic: a component constructed on a worker thread would post to a different loop than the same component constructed on main. That determinism is exactly what the old no-argument `Handler()` constructor destroyed — it captured `Looper.myLooper()` implicitly, so the same class silently behaved differently depending on where it was instantiated, and threw a `RuntimeException` on threads without a Looper. It was deprecated in API 30 in favour of `Handler(Looper)` / `Handler(Looper, Callback)` / `Handler.createAsync(Looper)`, and the framework's own guidance is to prefer an `Executor` where you only need "run this later".

The dispatch precedence (`msg.callback` → `Handler.Callback` → `handleMessage`) exists so that a `Handler.Callback` can be attached to an *existing* Handler subclass without subclassing it again — a returned `true` consumes the message and suppresses `handleMessage`.

### 4 · 🏗️ How it works internally
```java
// Handler construction — the binding is permanent.
public Handler(@NonNull Looper looper, @Nullable Callback callback, boolean async) {
    mLooper = looper;
    mQueue  = looper.mQueue;   // captured once
    mCallback = callback;
    mAsynchronous = async;     // createAsync(looper) passes true
}

// Dispatch precedence, unchanged for the life of the platform.
public void dispatchMessage(@NonNull Message msg) {
    if (msg.callback != null) {
        msg.callback.run();                 // the post{} / postDelayed{} path
    } else {
        if (mCallback != null && mCallback.handleMessage(msg)) return; // consumed
        handleMessage(msg);                 // the subclass path
    }
}
```
- **Every send funnels into `sendMessageAtTime(msg, uptimeMillis)`** which sets `msg.target = this` (plus `msg.setAsynchronous(true)` if the Handler was created async) and calls `queue.enqueueMessage`. `post(r)` = `sendMessageDelayed(getPostMessage(r), 0)`; `postDelayed(r, d)` = `sendMessageAtTime(…, uptimeMillis() + d)`; `postAtFrontOfQueue(r)` = `sendMessageAtFrontOfQueue` which sets `when = 0`.
- **All time arithmetic uses `SystemClock.uptimeMillis()`**, which stops during deep sleep. This is a *feature* for UI timing and a *bug* for anything user-facing that must track wall-clock time.
- **Removal.** `removeCallbacks(r)`, `removeMessages(what)`, and `removeCallbacksAndMessages(token)` all walk the linked list under the queue lock, unlink matches, and `recycleUnchecked()` them. **`removeCallbacksAndMessages(null)` removes everything posted by this Handler** — the correct teardown call. Removal is by *identity* for Runnables: a fresh lambda instance will not match a previously posted one.
- **The `token`.** Every `Message` carries an `obj` that `postDelayed(r, token, delay)` uses as a grouping tag, so a component can cancel just its own subset without knowing the individual Runnables.
- **`HandlerThread`** = `Thread` + `Looper.prepare()` + `Looper.loop()` + a `getLooper()` that `wait()`s until the loop is ready, plus `quit()`/`quitSafely()`. Construct it with a `Process.THREAD_PRIORITY_*` value; the default is foreground priority.
- **`MessageQueue.IdleHandler`** is registered per-queue, not per-Handler: `Looper.myQueue().addIdleHandler { … }`. Returning `false` unregisters it after one run.
- **Coroutine relationship.** `Dispatchers.Main` on Android is a `HandlerContext` wrapping `Handler(Looper.getMainLooper(), async = true)` — so main-dispatched continuations are *async messages* and are not blocked by a sync barrier. `Dispatchers.Main.immediate` skips the `post` entirely when already on the main thread, executing inline; that is why `immediate` avoids a frame of latency but breaks the "always re-entrant later" assumption some code holds.

### 5 · Example

**❌ Broken — the classic Handler leak (non-static inner class + delayed message)**
```kotlin
class ScreenActivity : AppCompatActivity() {
    // Anonymous object ⇒ non-static inner class ⇒ implicit reference to ScreenActivity.
    private val handler = object : Handler(Looper.getMainLooper()) {
        override fun handleMessage(msg: Message) {
            updateTitle("done")     // needs the outer Activity, hence the capture
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler.sendEmptyMessageDelayed(0, 30_000)   // 🔴 30 seconds of retention
    }
    // No teardown. Rotate the device and the destroyed Activity — its whole View
    // tree, its Bitmaps, its ViewModel-observing listeners — stays reachable.
}
```
**Exact retention chain:**
```text
GC Root: system class
 └─ android.os.Looper.sMainLooper
     └─ Looper.mQueue                     (MessageQueue)
         └─ MessageQueue.mMessages        (head of the linked list)
             └─ Message.target            ← the anonymous Handler
                 └─ ScreenActivity$handler$1.this$0
                     └─ ScreenActivity    ✗ LEAKING (with its entire View tree)
```
The leak is not "Handlers are dangerous"; it is that a **pending `Message` is a live reference held by a process-lifetime object**. The same chain appears via `Message.callback` when you post a capturing lambda.

**✅ Fix 1 — lifecycle cancellation (preferred: also frees the queue slot)**
```kotlin
class ScreenActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    private val updateTitleRunnable = Runnable { updateTitle("done") }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler.postDelayed(updateTitleRunnable, 30_000)
    }

    override fun onDestroy() {
        // Unlinks matching messages and recycles them: the chain is cut at
        // MessageQueue → Message, so nothing downstream is retained at all.
        handler.removeCallbacksAndMessages(null)
        super.onDestroy()
    }
}
```

**✅ Fix 2 — static class + `WeakReference` (🔵 legacy; use only when you cannot own teardown)**
```kotlin
class ScreenActivity : AppCompatActivity() {
    // `private class` (not `inner`) ⇒ no implicit outer reference.
    private class UpdateHandler(activity: ScreenActivity) : Handler(Looper.getMainLooper()) {
        private val ref = WeakReference(activity)
        override fun handleMessage(msg: Message) {
            ref.get()?.updateTitle("done")   // no-op if the Activity was collected
        }
    }

    private val handler = UpdateHandler(this)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler.sendEmptyMessageDelayed(0, 30_000)
    }
}
```
This releases the *Activity* but the `Message` still occupies the queue for 30 s, and the Handler itself is still retained. It is strictly weaker than Fix 1.

**🟢 Fix 3 — let the lifecycle own it**
```kotlin
class ScreenActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        lifecycleScope.launch {
            // Cancelled automatically at onDestroy; delay() is also cancellable,
            // unlike a queued Message which must be explicitly removed.
            delay(30_000)
            updateTitle("done")
        }
    }
}
```

**`HandlerThread` + `IdleHandler`, done correctly**
```kotlin
class SensorPipeline : DefaultLifecycleObserver {
    private var thread: HandlerThread? = null
    private var handler: Handler? = null

    override fun onStart(owner: LifecycleOwner) {
        val worker = HandlerThread(
            "sensor-pipe",
            Process.THREAD_PRIORITY_BACKGROUND,
        ).apply { start() }
        val callbackHandler = Handler(worker.looper)
        thread = worker
        handler = callbackHandler
        sensorManager.registerListener(listener, sensor, SENSOR_DELAY_GAME, callbackHandler)
    }

    override fun onStop(owner: LifecycleOwner) {
        sensorManager.unregisterListener(listener)
        handler?.removeCallbacksAndMessages(null)
        thread?.quitSafely()
        handler = null
        thread = null                     // a stopped Thread cannot be started again
    }
}

// Deferred, non-critical init that must not touch the first frames:
Looper.myQueue().addIdleHandler {
    warmUpImageCache()
    false          // run once, then unregister
}
```

### 6 · ⚠️ Caveats & gotchas
- **`removeCallbacks` matches by reference.** `handler.postDelayed({ tick() }, 100)` followed by `handler.removeCallbacks { tick() }` removes nothing — the two lambdas are different instances. Hoist the `Runnable` into a field.
- **`postDelayed` does not survive deep sleep, process death, or reboot.** It is a UI timer, never a scheduler.
- **A Handler bound to a quit Looper silently fails.** `post` returns `false` and logs `Handler … sending message to a Handler on a dead thread`. Check the return value in library code.
- **`Handler()` (no args) is deprecated since API 30** and, worse, throws on a thread without a Looper. Always pass the Looper explicitly.
- **`View.post` before attach is not the same as `Handler.post`**: it queues into `View.mRunQueue` and executes at attach time, so it can run *much* later, or never if the View is never attached.
- **`postAtFrontOfQueue` is a starvation tool.** Framework code uses it sparingly for exceptional ordering; application code should not use it as a general priority mechanism.
- Rebinding is impossible: a Handler's `mLooper` is `final` in effect. To move work to a different loop you need a different Handler.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The Handler leaks the Activity." | The **pending `Message`** leaks it. Remove the message (or never post one) and the Handler is harmless. |
| "`WeakReference` fixes the leak." | It breaks *one* edge. The Message still sits in the queue and the Handler is still retained. Cancellation is the real fix. |
| "`Handler(Looper.getMainLooper())` is deprecated." | Only the **no-argument** constructor is deprecated. The `Looper`-taking constructors are the recommended API. |
| "`postDelayed(r, 1000)` runs one second later." | It runs at least one second of *uptime* later, after the queue drains and after any active sync barrier — and never during deep sleep. |
| "`handleMessage` always runs." | Not if `msg.callback != null`, and not if a `Handler.Callback` returned `true`. |
| "One Handler per thread." | Any number per Looper. The Handler is the routing label, not the loop. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Latency | Same-thread `post` costs a lock + list walk and is normally cheap for a short queue | Head-of-line blocked by whatever is dispatching now |
| Memory | Pooled `Message`s; the Handler itself is one small object | Every pending message retains its target and payload for the full delay |
| API surface | Tiny; works with every framework callback that takes a `Handler` | No result, no error channel, no cancellation scope |
| Ordering | Deterministic and total per Looper | Async messages + barriers break the intuitive ordering invisibly |
| Testability | Robolectric shadow Loopers give deterministic time control | On a real device, timing tests are flaky by construction |

### 9 · 🎯 When to use / avoid
| Use `Handler` when | Avoid — use instead |
|---|---|
| A framework API demands one (`SensorManager`, `MediaCodec.Callback`, `ContentObserver`, `Messenger`) | General async work → coroutines with `viewModelScope` / `lifecycleScope` |
| You need to coalesce bursts with `removeMessages(what)` + `sendEmptyMessageDelayed` | Timers that must survive backgrounding → `AlarmManager` (exact) or `WorkManager` (deferrable) |
| You are writing a library that must not depend on kotlinx-coroutines | "Run after layout" → `View.doOnLayout` / `OneShotPreDrawListener` |
| Deferring non-critical init to true idle via `IdleHandler` | Racing the first frame with `postDelayed(…, 200)` → 🔺 rarely correct |

### 10 · 🔍 How to observe it
- **LeakCanary** names the exact chain; the discriminator is whether the last hop is `Message.target` (Handler subclass) or `Message.callback` (capturing lambda).
- `Looper.getMainLooper().setMessageLogging { Log.d("dispatch", it) }` prints the target Handler class and callback for every message — the fastest way to find who is spamming the main queue.
- `Looper.setMessageLogging` or a targeted queue dump in debug code is needed to identify pending Handler work; ordinary app-facing APIs do not expose the full queue.
- Perfetto `android_looper` slices show dispatch duration per message, so a 120 ms `handleMessage` is visible as a single wide slice on the main track.

### 11 · 📚 References
- `Handler` (incl. the deprecation rationale for the no-arg constructor): <https://developer.android.com/reference/android/os/Handler>
- `HandlerThread`: <https://developer.android.com/reference/android/os/HandlerThread>
- `MessageQueue.IdleHandler`: <https://developer.android.com/reference/android/os/MessageQueue.IdleHandler>
- AOSP source: <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/Handler.java>
- Coroutines on Android (dispatcher/Handler relationship): <https://developer.android.com/kotlin/coroutines>

---

## Choreographer and frame scheduling

### 1 · In one line
`Choreographer` is the per-Looper object that receives vsync from SurfaceFlinger and fans it out to input, animation, insets-animation, traversal, and commit callbacks **in that fixed order**, using async messages behind a sync barrier so frame work outranks stale app work.

### 2 · The problem it solves
Before it (pre-Jelly Bean / Project Butter), animations ran off `postDelayed` timers with no relationship to the display refresh. Two consequences: work was done for frames that were never shown, and input was sampled at an arbitrary point relative to layout, so the same gesture produced different results on different devices. Worse, animation, layout, and input could interleave in any order, so an animation could read a layout that was about to change in the same frame. `Choreographer` gives the whole frame a **single clock and a single, documented order**.

### 3 · Why it was designed this way
Two design choices carry the value:

1. **One frame clock.** Public `FrameCallback`s for a frame advance from the same vsync-derived `frameTimeNanos`, so animation progress does not depend on how long an earlier callback took. Using `System.nanoTime()` inside each animation callback reintroduces intra-frame drift. The internal commit phase may correct the recorded frame time after a large overrun, which is why it exists as a separate final phase.
2. **Priority without a priority queue.** Rather than adding priorities to `MessageQueue` (which would complicate every enqueue), the framework reuses two cheap primitives: a *sync barrier* to stop ordinary messages, and an *async* flag on frame messages so they pass. Frame work therefore preempts a backlog of app messages without any scheduling policy at all.

### 4 · 🏗️ How it works internally
- `Choreographer.getInstance()` returns a per-thread instance from a `ThreadLocal`, created from `Looper.myLooper()`. There is one for the main thread and one per `HandlerThread` that asks.
- It owns a `FrameDisplayEventReceiver` (a `DisplayEventReceiver`) registered on the Looper's native fd set. **Vsync arrives through the same `epoll` set as messages** — that is why the frame signal and your `postDelayed` share one wake-up path.
- Callbacks are held in an array of `CallbackQueue`, one per type, dispatched in ascending type order:

| Order | Callback type | Who registers | What it does |
|---|---|---|---|
| 0 | `CALLBACK_INPUT` | `ViewRootImpl` input pipeline | Consume batched touch/key input |
| 1 | `CALLBACK_ANIMATION` | `ValueAnimator`, Compose `withFrameNanos` | Advance animation values |
| 2 | `CALLBACK_INSETS_ANIMATION` | Insets animation machinery | Advance IME/system-bar animations |
| 3 | `CALLBACK_TRAVERSAL` | `ViewRootImpl.scheduleTraversals()` | measure → layout → draw |
| 4 | `CALLBACK_COMMIT` | `Choreographer` itself | Frame-time correction after traversal |

  > 🟡 The fixed ordering is a framework dispatch contract. The `CALLBACK_*` constants themselves are `@hide`, so app code must not reference their names or numeric values.

- **`scheduleTraversals()`** does three things in sequence: `mHandler.getLooper().getQueue().postSyncBarrier()` (saving the token), `mChoreographer.postCallback(CALLBACK_TRAVERSAL, mTraversalRunnable, null)`, and sets a flag. `doTraversal()` removes the barrier **before** running measure/layout/draw.
- `postFrameCallback(FrameCallback)` is the public entry point; the callback receives `frameTimeNanos` and fires once. `postFrameCallbackDelayed` records a future due time, but the callback still runs on an eligible frame rather than on an arbitrary timer tick.
- **`CALLBACK_COMMIT`** exists to fix up frame time when a frame overran: if the traversal missed its deadline, the commit phase adjusts the recorded frame time so the *next* animation step does not compound the error.
- Budgets: 60 Hz ≈ **16.6 ms**, 90 Hz ≈ **11.1 ms**, 120 Hz ≈ **8.3 ms** for *everything* — input, animation, layout, draw, and RenderThread sync.
- **Relation to coroutines.** `Dispatchers.Main` posts async messages, so a `launch(Dispatchers.Main)` resumption is barrier-immune but is **not** frame-aligned. To align with frames use `withFrameNanos { }` (Compose) or `Choreographer.postFrameCallback`. `Dispatchers.Main.immediate` runs inline when already on main and can avoid another queue hop; whether that changes the current frame still depends on the UI framework's current phase.

### 5 · Example
```kotlin
// Measure real frame intervals — the honest way to see refresh rate and jank.
class FrameMonitor : Choreographer.FrameCallback {
    private var lastFrameNanos = 0L
    private val choreographer = Choreographer.getInstance()
    private var running = false

    fun start() {
        if (running) return
        running = true
        lastFrameNanos = 0L
        choreographer.postFrameCallback(this)
    }

    fun stop() {
        running = false
        choreographer.removeFrameCallback(this)
    }

    override fun doFrame(frameTimeNanos: Long) {
        if (!running) return
        if (lastFrameNanos != 0L) {
            val deltaMs = (frameTimeNanos - lastFrameNanos) / 1_000_000.0
            // A fixed threshold only finds obvious stalls; use JankStats for production.
            if (deltaMs > 24.0) Log.w("frame", "dropped frames: %.1f ms".format(deltaMs))
        }
        lastFrameNanos = frameTimeNanos
        choreographer.postFrameCallback(this)   // FrameCallbacks are one-shot
    }
}

class TranslationAnimator(
    private val view: View,
    private val durationNanos: Long,
    private val distance: Float,
) : Choreographer.FrameCallback {
    private var startNanos: Long? = null

    override fun doFrame(frameTimeNanos: Long) {
        // ✅ Use the frame timestamp, not System.nanoTime(), for frame-consistent state.
        val start = startNanos ?: frameTimeNanos.also { startNanos = it }
        val t = ((frameTimeNanos - start).toFloat() / durationNanos)
            .coerceIn(0f, 1f)
        view.translationX = t * distance
        if (t < 1f) Choreographer.getInstance().postFrameCallback(this)
    }
}

// Compose equivalent: withFrameNanos suspends until the next Choreographer frame
// and hands you the same frameTimeNanos the rest of the frame sees.
suspend fun animateBadge(alpha: Animatable<Float, *>) {
    val start = withFrameNanos { it }
    while (true) {
        val now = withFrameNanos { it }
        val t = ((now - start) / 300_000_000f).coerceIn(0f, 1f)
        alpha.snapTo(t)
        if (t >= 1f) break
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- A `FrameCallback` is **one-shot**. Forgetting to re-post stops your animation; re-posting from inside `doFrame` and then also from elsewhere doubles your callback rate.
- Work done in `doFrame` runs *inside* the frame budget. A 6 ms callback on a 120 Hz display has already consumed 72% of the budget before layout starts.
- The refresh rate is not constant: adaptive-refresh displays switch between 60/90/120 Hz, and `frameTimeNanos` deltas change accordingly. Never hard-code 16.6 ms.
- `Choreographer.getInstance()` on a thread without a Looper throws. On a `HandlerThread` it creates a separate instance whose callbacks run on that worker; it can receive vsync, but it does not drive the main `ViewRootImpl`.
- Long `CALLBACK_INPUT` handlers push the whole frame late; the resulting jank is attributed to traversal in naive profiling because that is where the time visibly runs out.
- Posting from a background thread does not make frame work parallel — everything here is main-thread serialized.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Choreographer renders the frame." | It only *schedules callbacks*. Rasterization happens on the RenderThread after `ViewRootImpl` hands over a display list. |
| "`postFrameCallback` gives higher priority than `post`." | It gives *frame alignment*. The async/barrier mechanism is what provides preemption, and `Dispatchers.Main` already uses it. |
| "Async messages make the app faster." | They reorder, they do not accelerate. If the main thread is saturated, everything is late regardless. |
| "Skipped frames means my `doFrame` is slow." | The `Skipped N frames!` log means *the main thread* was busy — often in a Binder call, GC, or a `BroadcastReceiver`, not in your callback. |
| "60 fps is the target." | The target is *the display's current refresh rate*, which changes at runtime. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Timing accuracy | One authoritative timestamp per frame eliminates intra-frame drift | Callbacks still run in the frame budget you are trying to protect |
| Preemption | Barrier + async gives frame work priority with no priority queue | Mechanism is `@hide` and invisible in traces without Perfetto |
| Battery | No vsync callbacks are delivered when nothing is scheduled | A self-reposting `FrameCallback` keeps the display pipeline hot forever |
| Compose integration | `withFrameNanos`/`MonotonicFrameClock` expose it as a suspend function | Frame clock in tests is a `TestMonotonicFrameClock`; real timing differs |

### 9 · 🎯 When to use / avoid
| Use | Avoid — use instead |
|---|---|
| Custom `View` animation driven by real frame time | Property animation on a View → `ValueAnimator`/`ViewPropertyAnimator` (already Choreographer-driven) |
| Measuring frame cadence / building a jank monitor | Production jank metrics → `JankStats` / Play Vitals frame metrics |
| Compose: `withFrameNanos` for frame-synchronised state | Long computation per frame → move it off main and cache the result |
| Deciding between `Dispatchers.Main` and `Main.immediate` for latency-critical state | 🔺 Calling `postSyncBarrier` yourself — it is `@hide` and reflection here is a reliable way to freeze the UI |

### 10 · 🔍 How to observe it
- Perfetto with the `gfx`, `view`, and `sched` categories shows `Choreographer#doFrame` as the root slice per frame, with `traversal`, `measure`, `layout`, `draw` nested inside.
- `adb shell dumpsys gfxinfo <pkg> framestats` gives per-frame timing including vsync, input, animation, traversal, and GPU submission.
- Logcat `Choreographer: Skipped 47 frames! The application may be doing too much work on its main thread.` — treat as a pointer to the main thread, not to Choreographer.
- `JankStats` (AndroidX) reports jank with the frame's state attached, which is far more actionable than the log line.

### 11 · 📚 References
- `Choreographer`: <https://developer.android.com/reference/android/view/Choreographer>
- AOSP source (callback types and ordering): <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/view/Choreographer.java>
- Frozen frames / frame timing vitals: <https://developer.android.com/topic/performance/vitals/frozen>

---
## Executor / ExecutorService

### 1 · In one line
`ThreadPoolExecutor` is a **queue policy plus a thread policy**, and on Android the queue is almost always the parameter that decides your app's behaviour — `maximumPoolSize` is frequently unreachable.

### 2 · The problem it solves
Thread-per-task does not survive contact with a mobile device: creation cost, stack reservation, and scheduler contention with the render thread all scale linearly with request count. `Executor` decouples *submitting* work from *how many threads run it*, so a burst of 200 image decodes becomes a bounded amount of concurrency and a visible backlog instead of 200 kernel tasks. It also gives libraries a way to accept a caller-supplied execution policy — which is why so many AndroidX APIs take an `Executor` rather than a `Handler` or `Looper`.

### 3 · Why it was designed this way
`ThreadPoolExecutor.execute()` implements a specific, non-obvious algorithm that prefers reusing core workers and queueing before creating additional threads:

```text
if (workerCount < corePoolSize)          → start a new core thread
else if (workQueue.offer(task))          → queued; done
else if (workerCount < maximumPoolSize)  → start a new non-core thread
else                                     → RejectedExecutionHandler.rejectedExecution()
```
The queue is consulted **before** growing past the core size. That ordering is deliberate: growing threads is expensive, queueing is cheap, and a bounded queue is the only place backpressure can be expressed. The consequence engineers keep rediscovering is that **an unbounded queue makes step 2 always succeed, so steps 3 and 4 are dead code and `maximumPoolSize` never has any effect**.

### 4 · 🏗️ How it works internally
| Parameter | Meaning | The trap |
|---|---|---|
| `corePoolSize` | Threads kept alive even when idle | With `allowCoreThreadTimeOut(true)` they can die too |
| `maximumPoolSize` | Ceiling on total threads | **Unreachable with an unbounded queue** |
| `keepAliveTime` | Idle timeout for non-core threads | Ignored for core threads unless the flag above is set |
| `workQueue` | Where tasks wait | `SynchronousQueue` (no capacity) / `LinkedBlockingQueue` (unbounded by default) / `ArrayBlockingQueue` (bounded) |
| `threadFactory` | Names and configures threads | The central place to wrap each worker with Android priority setup |
| `RejectedExecutionHandler` | Overload policy | Default `AbortPolicy` throws `RejectedExecutionException` |

**The four rejection policies:** `AbortPolicy` (throw — the default), `CallerRunsPolicy` (execute on the submitting thread, which throttles the producer and is genuine backpressure — but 🔴 never on the main thread), `DiscardPolicy` (silently drop), `DiscardOldestPolicy` (evict the queue head, then retry).

**What the `Executors` factories actually build:**

| Factory | core / max | Queue | Real behaviour |
|---|---|---|---|
| `newFixedThreadPool(n)` | n / n | unbounded `LinkedBlockingQueue` | Never rejects; backlog is invisible and unbounded → OOM instead of an error |
| `newCachedThreadPool()` | 0 / `Integer.MAX_VALUE` | `SynchronousQueue` (zero capacity) | Every task that finds no idle thread **creates a new one**. 🔴 On Android a burst = thread explosion, OOM, scheduler thrash |
| `newSingleThreadExecutor()` | 1 / 1 | unbounded | Serialized; a wrapper prevents reconfiguration. Same unbounded-backlog problem |
| `newScheduledThreadPool(n)` | n / `MAX_VALUE` | `DelayedWorkQueue` | Process-local only; every schedule dies with the process |

**Coroutine relationship.** `Dispatchers.Default` is **not** a `ThreadPoolExecutor` — it is kotlinx-coroutines' own `CoroutineScheduler`, a work-stealing scheduler with separate CPU and blocking (IO) task classes. `Dispatchers.IO` shares that scheduler and defaults to `max(64, availableProcessors)` parallel blocking tasks, configurable by `kotlinx.coroutines.io.parallelism`. Its `limitedParallelism(n)` views share scheduler resources but are elastic and can cause additional scheduler threads under peak blocking load; they do not create a dedicated pool.

**`AsyncTask` (🔴 deprecated API 30).** Historically it ran tasks on a pool, then serially after Honeycomb unless you called `executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR)`. Its failure modes — easy context leaks, callbacks detached from configuration lifetimes, and inconsistent serial/parallel behaviour across releases — are exactly the problems `Executor` + lifecycle scopes solve. There is no migration shim; rewrite to coroutines or a plain `Executor` plus a `Handler` for the result hop.

### 5 · Example
```kotlin
// ❌ BROKEN: looks bounded, is not. maximumPoolSize = 32 is unreachable
// because LinkedBlockingQueue() has unbounded capacity, so offer() never fails.
val broken = ThreadPoolExecutor(
    /* corePoolSize    = */ 4,
    /* maximumPoolSize = */ 32,          // 🔴 dead parameter
    /* keepAliveTime   = */ 30, TimeUnit.SECONDS,
    /* workQueue       = */ LinkedBlockingQueue(),
)

// ✅ FIXED: bounded queue makes maximumPoolSize live and rejection meaningful.
val decodeThreadIds = AtomicInteger()
val decodePool = ThreadPoolExecutor(
    2,
    (Runtime.getRuntime().availableProcessors() - 1).coerceAtLeast(2),
    30, TimeUnit.SECONDS,
    ArrayBlockingQueue(64),                       // backpressure lives here
    ThreadFactory { worker ->
        Thread({
            Process.setThreadPriority(Process.THREAD_PRIORITY_BACKGROUND)
            worker.run()
        }, "img-dec-${decodeThreadIds.incrementAndGet()}") // Linux-visible prefix ≤15 chars
    },
    ThreadPoolExecutor.CallerRunsPolicy(),        // 🟠 throttles the producer...
).apply { allowCoreThreadTimeOut(true) }          // ...never submit from main with this

fun submitDecode(url: String) = decodePool.execute { decode(url) }

// 🟢 Coroutine equivalent — no dedicated pool; shared scheduler, structured cancellation.
class ImageLoader(scope: CoroutineScope) {
    private val decodeDispatcher = Dispatchers.IO.limitedParallelism(4)
    private val jobs = scope
    fun load(url: String) = jobs.launch(decodeDispatcher) { decode(url) }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`CallerRunsPolicy` on the main thread is an ANR generator.** It is correct backpressure only when the submitter is itself a background thread.
- `ExecutorService.shutdown()` returns immediately but lets queued tasks drain; `awaitTermination()` is what waits. `shutdownNow()` attempts to interrupt running tasks and returns the queue that never started. Neither lifecycle is managed for you.
- `Future.get()` on the main thread converts an async design into a blocking one and is a top source of ANRs in code that "already uses an executor".
- An exception thrown from a task submitted with `submit()` is **captured in the `Future`** and silently lost if nobody calls `get()`. `execute()` propagates to the thread's uncaught handler instead. This asymmetry hides bugs for months.
- `ScheduledExecutorService` schedules are process-local: they do not survive process death and are not Doze-aware. They are not a substitute for `AlarmManager` or `WorkManager`.
- `ForkJoinPool`/`parallelStream` assume non-blocking, CPU-bound tasks. Blocking I/O inside them starves the common pool that other library code may share.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`maximumPoolSize` caps concurrency." | Only with a **bounded** queue. With `LinkedBlockingQueue()` the pool never exceeds `corePoolSize`. |
| "`newFixedThreadPool` is the safe default." | Safe on threads, unsafe on memory: its unbounded queue turns overload into OOM instead of a visible rejection. |
| "`newCachedThreadPool` reuses threads efficiently." | Its `SynchronousQueue` has zero capacity, so any task arriving while all threads are busy spawns another. Bursts explode. |
| "`Dispatchers.IO` is an executor with 64 threads." | It is a *view* onto the shared `CoroutineScheduler`; its default parallelism is `max(64, availableProcessors)`, and `limitedParallelism` views are elastic rather than dedicated pools. |
| "`Executor` gives me cancellation." | `Future.cancel(true)` only interrupts; tasks that ignore interruption run to completion. |

### 8 · ✅❌ Pros & cons
| Aspect | Bounded `ThreadPoolExecutor` | `Dispatchers.IO.limitedParallelism(n)` |
|---|---|---|
| Thread ownership | n dedicated pool threads | No dedicated pool; shares an elastic scheduler |
| Backpressure | ✅ Explicit via queue capacity + rejection handler | ❌ Dispatch does not reject overload; queued coroutine tasks still need an application-level bound |
| Cancellation | ❌ Interrupt-based only | ✅ Structured, propagates through the scope |
| Java interop | ✅ Accepted by every AndroidX API taking an `Executor` | 🟠 Needs `.asExecutor()` |
| Memory per pending item | A queued `Runnable`; size depends on captures | A queued/suspended continuation; size likewise depends on captured state |
| Failure visibility | 🟠 `submit()` swallows into `Future` | ✅ Exceptions propagate to the `CoroutineExceptionHandler`/parent |

### 9 · 🎯 When to use / avoid
| Use | Avoid — use instead |
|---|---|
| Interop: an AndroidX/Java API that takes an `Executor` (`CameraX`, `Biometric`, `ListenableFuture`) | `newCachedThreadPool()` 🔴 → a bounded `ThreadPoolExecutor` |
| A dedicated pool whose priority and thread names you must control for profiling | `newFixedThreadPool()` for untrusted input volume → bound the queue |
| `ExecutorService` in pure-Java library modules | `ScheduledExecutorService` for app-visible timers → `AlarmManager`/`WorkManager` |
| `CallerRunsPolicy` as backpressure from a background producer | Any of these for durable work → `WorkManager` (executors die with the process) |

### 10 · 🔍 How to observe it
- `adb shell ps -T -p <pid>` — count threads by name prefix; a growing count under load is the cached-pool signature.
- Perfetto: pool threads appear as named tracks; long *runnable* (not running) stretches mean you have more threads than cores.
- Android Studio Profiler → **Threads** view during a burst shows queue starvation as a flat pool with a growing latency gap.
- Instrument the queue directly: `(executor as ThreadPoolExecutor).queue.size` and `.activeCount` logged periodically is the cheapest backlog metric there is.

### 11 · 📚 References
- `ThreadPoolExecutor` (the `execute` algorithm is documented in the class javadoc): <https://developer.android.com/reference/java/util/concurrent/ThreadPoolExecutor>
- `Executors` factory methods: <https://developer.android.com/reference/java/util/concurrent/Executors>
- `RejectedExecutionHandler`: <https://developer.android.com/reference/java/util/concurrent/RejectedExecutionHandler>
- `AsyncTask` (deprecation rationale): <https://developer.android.com/reference/android/os/AsyncTask>
- Threading performance: <https://developer.android.com/topic/performance/threads>

---

## Java Memory Model on Android

### 1 · In one line
The JMM defines which writes one thread is *guaranteed* to see from another; on Android this matters more than on your laptop because ARM's weakly-ordered memory model actually performs the reorderings x86 quietly hides.

### 2 · The problem it solves
Without a memory model, "thread A wrote `x = 5`, then thread B read `x`" has no defined answer — the compiler may hoist the read out of a loop, the JIT may reorder independent stores, and the CPU may make stores visible to other cores out of program order. Every one of those is legal. The JMM replaces "it seemed to work" with a small set of **happens-before edges** you can reason about, and the Android-specific sting is that a race which is 100% invisible on an x86 emulator can be reproducible on a big.LITTLE ARM device — which is why these bugs arrive as one-star reviews rather than as failing tests.

### 3 · Why it was designed this way
The model is deliberately *weak*: it permits aggressive optimisation by default and requires you to opt into ordering. Guaranteeing sequential consistency everywhere would require barriers on ordinary field access, constraining both compiler and CPU optimisation. So the JMM gives you a short list of edges (`synchronized` release/acquire, `volatile` write/read, `Thread.start()`/`join()`, `final`-field freeze at the end of a constructor) and says: outside those, assume nothing. Kotlin adds no memory model of its own on the JVM — `@Volatile`, `synchronized`, and `java.util.concurrent` are the same machinery.

### 4 · 🏗️ How it works internally
**The edges that exist:**

| Edge | Guarantee |
|---|---|
| Program order | Within one thread, everything appears in order (to that thread) |
| Monitor | An `unlock` on a monitor happens-before every subsequent `lock` on the same monitor |
| `volatile` | A write happens-before every subsequent read of the same field |
| Thread start | Everything before `t.start()` happens-before anything in `t` |
| Thread join | Everything in `t` happens-before `t.join()` returning |
| `final` freeze | Correctly-constructed `final` fields are visible without synchronisation — **if `this` did not escape the constructor** |

**Visibility vs atomicity — the distinction that breaks code:**
- `volatile` gives **visibility and ordering**, not atomicity. `volatile counter++` is read-modify-write: three operations, no lock, so concurrent increments can be lost.
- `AtomicInteger.incrementAndGet()` is a CAS loop: atomic **and** carries the same ordering as a volatile access.
- `synchronized` gives both, plus mutual exclusion over a *region* — which is the only one of the three that can make multiple fields consistent with each other.

**Safe publication and the `this`-escape rule.** Publication needs a real edge: for example a `volatile`/atomic write, a release from a synchronized region, class initialization, or construction before `Thread.start()`. A `final` field receives special initialization-safety once its containing object is observed, but merely storing a reference in an ordinary object's final field is not a general publication mechanism. Publishing `this` **from inside a constructor** — registering a listener, starting a thread, adding to a static registry — can hand another thread a half-initialised object before the constructor's final-field freeze.

**Double-checked locking** is correct **only** if the field is `volatile`; without it another thread can observe a non-null reference to an object whose constructor writes have not been published. Kotlin's `by lazy` defaults to `LazyThreadSafetyMode.SYNCHRONIZED` and is the idiomatic replacement.

**`StrictMode`** is not part of the JMM but is the enforcement tool in the same category: `ThreadPolicy` catches main-thread disk/network, `VmPolicy` catches leaked closables, `Cursor`s, and (with `detectUnsafeIntentLaunch`, `detectLeakedRegistrationObjects`) several lifecycle races.

### 5 · Example
```kotlin
// ❌ BROKEN 1: no happens-before edge. `running` may be cached in a register
// by the JIT and the loop is permitted never to observe the write.
class Poller : Thread() {
    private var running = true              // 🔴 plain field
    override fun run() { while (running) { poll() } }
    fun stopPolling() { running = false }   // may never be seen
}

// ✅ FIXED: @Volatile creates the write→read edge.
class PollerFixed : Thread() {
    @Volatile private var running = true
    override fun run() { while (running) { poll() } }
    fun stopPolling() { running = false }
}

// ❌ BROKEN 2: visibility is fine, atomicity is not. Two threads lose increments.
@Volatile var brokenEventCount = 0
fun onEvent() { brokenEventCount++ }        // 🔴 read-modify-write, not atomic

// ✅ FIXED: CAS.
val atomicEventCount = AtomicInteger(0)
fun onEventFixed() { atomicEventCount.incrementAndGet() }

// ❌ BROKEN 3: `this` escapes the constructor. The executor can run logNow()
// before the later property initializer assigns `formatter`.
class LocationLogger(private val executor: Executor) {
    init {
        executor.execute { logNow() }  // 🔴 lambda captures half-built `this`
    }
    private val formatter = SimpleDateFormat("HH:mm", Locale.US)
    private fun logNow() { log(formatter.format(Date())) }
}

// ✅ FIXED: construct fully, then publish via an explicit start().
class LocationLoggerFixed(private val executor: Executor) {
    private val formatter = SimpleDateFormat("HH:mm", Locale.US)
    fun start() = executor.execute { log(formatter.format(Date())) }
}

// ❌ BROKEN 4: double-checked locking without volatile.
object BrokenConfigHolder {
    private var instance: Config? = null

    fun config(ctx: Context): Config {
        if (instance == null) {                          // 🔴 may see a partial object
            synchronized(this) {
                if (instance == null) instance = Config(ctx)
            }
        }
        return instance!!
    }
}

// ✅ FIXED: let the language do it. `by lazy` is SYNCHRONIZED by default.
class ConfigHolder(private val ctx: Context) {
    val config: Config by lazy { Config(ctx) }
}
```

### 6 · ⚠️ Caveats & gotchas
- Bugs of this class are **device-dependent**: x86_64 often hides hardware reorderings that ARM exposes, although compiler/JIT optimisations can reveal races on either. Include physical ARM hardware in reproduction.
- `@Volatile` on an array or a `MutableList` reference protects the **reference**, never the contents. `@Volatile var items = mutableListOf<Int>()` still leaves mutations of that list racing.
- `synchronized` on a Kotlin object still locks the same monitor as Java's; but `synchronized(this)` in a public class exposes your lock to callers. Prefer a private `Any()` lock object.
- Compose `MutableState` follows the snapshot system's isolation rules; it is not a substitute for an arbitrary thread-safe mutable collection. Confine UI-facing writes or use explicit snapshot/Flow boundaries rather than racing unsynchronized application state.
- `StrictMode` penalties are debug tools: `penaltyDeath()` in release builds converts a latency bug into a crash for users. Gate it on `BuildConfig.DEBUG`.
- Non-`final` fields read without synchronisation can be seen as their default value (`0`/`null`) even after the constructor has "obviously" finished, when `this` escaped.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`volatile` makes operations atomic." | It makes them *visible and ordered*. `++`, `+=`, and check-then-act remain races. |
| "`synchronized` is slow, so avoid it." | An uncontended lock on ART is a thin-lock CAS — cheap. Contention is expensive; the lock itself usually is not. |
| "If a field is only ever written once, no synchronisation is needed." | Without an edge, another thread may never observe the write, or may observe the object before its fields. |
| "Kotlin's `val` means thread-safe." | `val` is *assign-once*, not *safely published*. A `val` read through an escaped `this` can be `null`. |
| "My unit tests pass, so it is race-free." | JVM/x86 tests often hide weak-ordering failures. Passing them does not establish a happens-before edge or prove the code race-free. |
| "`AtomicInteger` is just a faster `synchronized`." | It is atomic *per operation*. Two atomics do not compose into one atomic transaction. |

### 8 · ✅❌ Pros & cons
| Mechanism | ✅ | ❌ | Cost |
|---|---|---|---|
| `@Volatile` | Visibility + ordering, no lock, no allocation | No atomicity, no multi-field consistency | Acquire/release ordering on accesses |
| `synchronized` | Mutual exclusion + visibility over a region | Blocks; risks priority inversion against main | Thin-lock CAS uncontended; futex + park when contended |
| `AtomicX` / CAS | Atomic RMW without blocking | Only single-variable; livelock under extreme contention | CAS retry loop |
| Immutability + safe publication | No synchronisation needed at all | Allocation per update | GC pressure |
| Confinement (Looper / single dispatcher) | Zero shared state; simplest to reason about | Head-of-line blocking | One thread's throughput |

### 9 · 🎯 When to use / avoid
| Use | Avoid — use instead |
|---|---|
| `@Volatile` for a one-way flag (`running`, `initialized`) | `@Volatile` for counters → `AtomicInteger` |
| `AtomicReference`/`AtomicInteger` for single-variable state | Hand-rolled DCL → `by lazy` |
| `synchronized(privateLock)` when several fields must stay consistent | `synchronized(this)` in public API → a private lock object |
| `StateFlow`/`MutableStateFlow` for observable state across threads | Shared `ArrayList` across threads → `CopyOnWriteArrayList` or confinement |
| Thread confinement (a Looper or `limitedParallelism(1)`) as the default design | Locks around anything that does I/O while the main thread may want the lock |

### 10 · 🔍 How to observe it
- `StrictMode.setThreadPolicy(ThreadPolicy.Builder().detectAll().penaltyLog().build())` in `Application.onCreate` for debug builds; add `penaltyDeath()` only in tests.
- Android Studio/lint can enforce annotated thread affinity (`@MainThread`, `@WorkerThread`), but it does not prove JMM correctness or find every unsafe publication.
- Reproduce on ARM under load: run the suspect path while `adb shell am start … ` cycles the app, on a big.LITTLE device with cores parked (`adb shell cmd power set-fixed-performance-mode-enabled false`).
- Use `kotlinx-coroutines-test` to make coroutine scheduling order deterministic. True shared-memory races still need stress/repetition on relevant hardware; sleeps in instrumentation tests prove neither safety nor failure.

### 11 · 📚 References
- Java Language Specification, Chapter 17 — Threads and Locks (the normative memory model): <https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html>
- `AtomicInteger`: <https://developer.android.com/reference/java/util/concurrent/atomic/AtomicInteger>
- `ReentrantLock`: <https://developer.android.com/reference/java/util/concurrent/locks/ReentrantLock>
- `StrictMode`: <https://developer.android.com/reference/android/os/StrictMode>

---
## WorkManager

### 1 · In one line
WorkManager is a **Room database of pending work** plus a scheduler bridge: you enqueue a persisted `WorkSpec` row, and the library re-derives OS jobs from that table after retries, app upgrades, process death, and reboot.

### 2 · The problem it solves
Deferrable background work used to require choosing, per API level, between `JobScheduler` (API 21+), `GcmNetworkManager` (Play Services, now retired), `AlarmManager` + a `WakefulBroadcastReceiver` (pre-21), and a plain `Service` (killed by the API 26 background execution limits). Their persistence and constraint models differed (`JobScheduler.setPersisted(true)` could survive reboot, while alarms needed explicit rebuilding), and none offered a portable dependency graph for "upload, then compress, then notify". Apps routinely lost uploads on process death because the only record of the intent lived in RAM. WorkManager makes the *intent* durable first and the *execution* a consequence.

### 3 · Why it was designed this way
The central decision is **persist first, schedule second**. Every enqueue writes to SQLite inside a transaction before any OS scheduler is told anything. That inversion is what buys the guarantees:

- Process death loses nothing, because the row survives.
- Reboot loses nothing, because a `BOOT_COMPLETED` receiver inside the library rebuilds jobs from the table.
- Retry and backoff are computed from persisted `runAttemptCount` and `backoffPolicy` columns rather than in-memory state.
- Constraints are stored, so the library can re-evaluate them when the device state changes rather than needing the OS to remember them.

The price is a SQLite write on the enqueue path and an eventual-consistency model — which is precisely why WorkManager is documented for **deferrable** work and is the wrong tool for anything with a deadline.

### 4 · 🏗️ How it works internally
```text
WorkManager.getInstance(context)  →  WorkManagerImpl
   ├─ WorkDatabase (Room)
   │    ├─ WorkSpec        id, worker class, state, input Data, constraints,
   │    │                  backoff policy/delay, run_attempt_count, period, flex
   │    ├─ Dependency      prerequisite_id → work_spec_id   (chaining)
   │    ├─ WorkName        unique-name → work_spec_id
   │    ├─ WorkTag         tag → work_spec_id
   │    └─ WorkProgress    transient setProgress() payloads
   ├─ Schedulers
   │    ├─ GreedyScheduler   in-process; opportunistically runs currently eligible work
   │    └─ SystemJobScheduler → JobInfo → platform JobScheduler
   ├─ Processor            owns running WorkerWrappers, start/stop/interrupt
   ├─ WorkerFactory        constructs ListenableWorker instances (DI hook)
   └─ Trackers             Battery/Network/Storage constraint listeners
```
**Enqueue path.** `enqueueUniqueWork(name, policy, request)` → validate → Room transaction writes `WorkSpec` + `WorkName` + `WorkTag` rows and applies the `ExistingWorkPolicy` → `Schedulers.schedule()` picks eligible specs → `SystemJobScheduler` translates constraints into a `JobInfo` and calls `JobScheduler.schedule()`. When the OS starts the job, `SystemJobService` → `Processor.startWork(specId)` → `WorkerWrapper` → `WorkerFactory.createWorker()` → `doWork()`. The `Result` is written back to the `WorkSpec` row, dependents are unblocked, and retries are rescheduled with the computed backoff.

> 🌍 **Real-world analogy:** `WorkManager` works like a **certified courier ledger**. Before handing your package to the city transit authority (`JobScheduler`), the clerk writes the tracking number, address, and delivery rules into an indestructible ledger (`WorkDatabase` in SQLite). If the courier van breaks down mid-route (process kill), the city declares a weather curfew (**Doze mode**), or the whole city power grid restarts (device reboot), the clerk simply opens the ledger on startup and dispatches a fresh van for every row still marked `ENQUEUED`.

**Step-by-Step Dry Run: `WorkManager` Enqueue → Doze Deferral → Retry → Completion**

| Step / Event | `WorkSpec` Row in Room (`state`, `run_attempt_count`) | `JobScheduler` / Platform State | In-Process `Processor` / `Worker` | Why This Transition Is Safe |
|---|---|---|---|---|
| **1 · App calls `enqueueUniqueWork("sync", KEEP, req)`** | `state = ENQUEUED`, `attempts = 0`, `constraints = CONNECTED` | `SystemJobScheduler` registers `JobInfo(jobId=101, requiresNetwork=true)` with `system_server` | Idle (if currently offline) | SQLite commit happens *before* `JobScheduler.schedule()`, so a crash right here never loses the intent. |
| **2 · User locks phone; device enters Deep Doze** | `state = ENQUEUED`, `attempts = 0` | `JobScheduler` holds job `101`; network is suspended and standby bucket quota is frozen | App process is cached/frozen or killed by `lmkd` | Neither RAM nor an alive process is needed; both Room and `system_server` retain the job metadata. |
| **3 · Doze maintenance window opens (or user plugs in)** | `state = RUNNING`, `attempts = 1` (incremented in DB before `doWork()`) | `system_server` binds `SystemJobService` and invokes `onStartJob(101)` | `Processor` spawns `WorkerWrapper` → `HiltWorkerFactory` → `SyncWorker.doWork()` | Attempt count is persisted prior to work execution so crash loops are bounded. |
| **4 · Server returns HTTP 503 (`Result.retry()`)** | `state = ENQUEUED`, `attempts = 1`, `last_enqueue_time = now` | Job `101` finishes; rescheduled with exponential backoff (`30s × 2^0 = 30s` minimum delay) | `CoroutineWorker` finishes cleanly and releases wakelock | Backoff is calculated from persisted `run_attempt_count = 1`, surviving process death between retries. |
| **5 · Next eligible window → HTTP 200 (`Result.success()`)** | `state = SUCCEEDED`, `output = Data` (dependent `Dependency` rows unblocked) | Platform job slot released | `Processor` notifies `WorkInfo` `Flow`/`LiveData` collectors | Idempotent server key (`batchId`) prevents duplicate writes even if step 4 had partially succeeded. |

**Key numbers (all enforced by the library, not by convention):**

| Constant | Value | Behaviour when exceeded |
|---|---|---|
| `PeriodicWorkRequest` minimum interval | **15 minutes** | Silently clamped up to 15 min |
| Periodic minimum flex | 5 minutes | Clamped |
| `Data.MAX_DATA_BYTES` | **10,240 serialized bytes** | Throws `IllegalStateException` when the `Data` is serialized |
| `WorkRequest.DEFAULT_BACKOFF_DELAY_MILLIS` | **30 s** | Default initial backoff |
| `WorkRequest.MIN_BACKOFF_MILLIS` | **10 s** | Smaller values clamped up |
| `WorkRequest.MAX_BACKOFF_MILLIS` | 5 hours | Larger values clamped down |
| Default `BackoffPolicy` | **`EXPONENTIAL`** | `delay × 2^(runAttemptCount − 1)`, clamped to the range above |

- **Constraints** (`Constraints.Builder`): `setRequiredNetworkType` (`CONNECTED`, `UNMETERED`, `NOT_ROAMING`, `METERED`, `TEMPORARILY_UNMETERED`), `setRequiresCharging`, `setRequiresDeviceIdle` (API 23+), `setRequiresCharging`, `setRequiresBatteryNotLow`, `setRequiresStorageNotLow`, plus content-URI triggers.
- **Policies.** `ExistingWorkPolicy`: `REPLACE` (cancel existing, enqueue new), `KEEP` (no-op if existing work is running/enqueued), `APPEND` (chain after, and *fail/cancel* if the prerequisite failed), `APPEND_OR_REPLACE` (chain after, but start fresh if the prerequisite failed or was cancelled). `ExistingPeriodicWorkPolicy`: `KEEP`, `UPDATE` (updates the spec while preserving enqueue time), and `CANCEL_AND_REENQUEUE` (the clearer replacement for deprecated `REPLACE`; resets the schedule).
- **Chaining.** `beginWith(a).then(b).then(c).enqueue()` writes `Dependency` rows; `WorkContinuation.combine(listOf(cont1, cont2))` joins branches. Output `Data` of a parent becomes input of the child (merged by an `InputMerger`, `OverwritingInputMerger` by default).
- **Expedited work.** `setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)` maps to `JobInfo.setExpedited(true)` on API 31+; on older releases WorkManager falls back to a foreground service, which is why an expedited `CoroutineWorker` must implement `getForegroundInfo()`.
- **Hilt wiring** — all parts are required (see the example below): `@HiltWorker` + `@AssistedInject` on the Worker, `HiltWorkerFactory` injected into a `Configuration.Provider` on your `Application`, and **removal of `androidx.work.WorkManagerInitializer` from `androidx.startup.InitializationProvider`** in the manifest so App Startup does not initialise WorkManager with the default factory first. Omissions fail at runtime, either during WorkManager lookup or Worker construction.
- **Testing.** `WorkManagerTestInitHelper.initializeTestWorkManager(context, config)` installs WorkManager with the `Configuration` you supply; use a `SynchronousExecutor` there when the test needs inline execution. `getTestDriver(context)` returns a `TestDriver` whose `setAllConstraintsMet(id)`, `setInitialDelayMet(id)`, and `setPeriodDelayMet(id)` drive scheduler state deterministically instead of sleeping.
### 5 · Example
```kotlin
// --- 1. A user-visible, long-running Worker: Hilt-injected and idempotent. ---
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val repository: JournalRepository,   // from the Hilt graph
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        val batchId = inputData.getString(KEY_BATCH_ID) ?: return Result.failure()

        // runAttemptCount is persisted, so this survives process death.
        if (runAttemptCount >= 5) return Result.failure(
            workDataOf(KEY_ERROR to "giving up after $runAttemptCount attempts")
        )

        // Long-running WorkManager work uses SystemForegroundService.
        setForeground(getForegroundInfo())
        return try {
            // Idempotent by construction: the server dedupes on batchId.
            repository.pushPending(batchId)
            Result.success()
        } catch (io: IOException) {
            Result.retry()                        // EXPONENTIAL: 30 s, 60 s, 120 s, ...
        }
    }

    // Also required when this Worker is used as expedited work on Android 11 and below.
    override suspend fun getForegroundInfo(): ForegroundInfo = createForegroundInfo()

    private fun createForegroundInfo(): ForegroundInfo {
        Notifications.ensureChannels(applicationContext)
        val notification = NotificationCompat.Builder(applicationContext, CHANNEL_SYNC)
            .setSmallIcon(R.drawable.ic_sync)
            .setContentTitle(applicationContext.getString(R.string.syncing))
            .setOngoing(true)
            .build()
        return ForegroundInfo(
            NOTIFICATION_ID,
            notification,
            ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC,   // mandatory on API 34+
        )
    }

    companion object {
        const val KEY_BATCH_ID = "batch_id"
        const val KEY_ERROR = "error"
        private const val NOTIFICATION_ID = 42
        private const val CHANNEL_SYNC = "sync"
    }
}

// --- 2. Enqueue: unique, constrained, explicitly backed off. ---
fun scheduleSync(context: Context, batchId: String) {
    val request = OneTimeWorkRequestBuilder<SyncWorker>()
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .setRequiresBatteryNotLow(true)
                .build()
        )
        // Do NOT do this: 10,240-byte ceiling, and it throws at serialization.
        // .setInputData(workDataOf("payload" to hugeJsonString))
        // Pass a key instead; the payload lives on disk or in Room.
        .setInputData(workDataOf(SyncWorker.KEY_BATCH_ID to batchId))
        .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
        .addTag(TAG_SYNC)
        .build()

    WorkManager.getInstance(context).enqueueUniqueWork(
        "journal-sync",
        ExistingWorkPolicy.APPEND_OR_REPLACE,   // queue behind an in-flight sync
        request,
    )
}

// --- 3. Hilt wiring. The custom factory and on-demand initialization are both required. ---
@HiltAndroidApp
class JournalApp : Application(), Configuration.Provider {
    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .setMinimumLoggingLevel(if (BuildConfig.DEBUG) Log.DEBUG else Log.INFO)
            .build()
}
```
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application android:name=".JournalApp">
        <!-- 4a. Long-running workers use WorkManager's foreground service. -->
        <service
            android:name="androidx.work.impl.foreground.SystemForegroundService"
            android:foregroundServiceType="dataSync"
            tools:node="merge" />

        <!-- 4b. Prevent App Startup from using the default WorkerFactory first. -->
        <provider
            android:name="androidx.startup.InitializationProvider"
            android:authorities="${applicationId}.androidx-startup"
            android:exported="false"
            tools:node="merge">
            <meta-data
                android:name="androidx.work.WorkManagerInitializer"
                android:value="androidx.startup"
                tools:node="remove" />
        </provider>
    </application>
</manifest>
```
```kotlin
// --- 5. Test: drive constraints instead of sleeping. ---
class ConstraintProbeWorker(
    appContext: Context,
    params: WorkerParameters,
) : Worker(appContext, params) {
    override fun doWork() = Result.success()
}

@RunWith(AndroidJUnit4::class)
class ConstraintSchedulingTest {
    private lateinit var context: Context

    @Before fun setUp() {
        context = ApplicationProvider.getApplicationContext()
        val config = Configuration.Builder()
            .setMinimumLoggingLevel(Log.DEBUG)
            .setExecutor(SynchronousExecutor())
            .build()
        WorkManagerTestInitHelper.initializeTestWorkManager(context, config)
    }

    @Test fun succeedsOnceConstraintsAreMet() {
        // Use a reflection-constructible probe here. A @HiltWorker test must instead
        // install HiltWorkerFactory (and test bindings) in this Configuration.
        val request = OneTimeWorkRequestBuilder<ConstraintProbeWorker>()
            .setConstraints(Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED).build())
            .build()

        val wm = WorkManager.getInstance(context)
        wm.enqueue(request).result.get()

        // Deterministically satisfy the constraint - no Thread.sleep anywhere.
        WorkManagerTestInitHelper.getTestDriver(context)!!
            .setAllConstraintsMet(request.id)

        val info = wm.getWorkInfoById(request.id).get()
        assertThat(info!!.state).isEqualTo(WorkInfo.State.SUCCEEDED)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`Data` is 10,240 serialized bytes, not 10,240 characters.** The check happens when the `Data` is serialized, throwing `IllegalStateException`. Keys, types, and array headers all count.
- **`enqueueUniquePeriodicWork` with `KEEP` is a common cause of "my changed schedule was ignored"** — the existing spec wins forever. Use `UPDATE` when the request's parameters changed.
- **Periodic work has no guaranteed alignment.** The 15-minute interval is a *floor*; Doze, buckets, and batching mean the real spacing drifts and can be hours in the `rare` bucket.
- **`setExpedited` is a request, not a grant.** Quota is per app and per bucket; `RUN_AS_NON_EXPEDITED_WORK_REQUEST` is the graceful degradation, while `DROP_WORK_REQUEST` cancels the request when quota is unavailable.
- **Cancellation is cooperative.** `onStopped()` / coroutine cancellation must actually stop your work; a `CoroutineWorker` that ignores cancellation keeps running until the OS kills the process.
- **OEM battery managers.** Several vendors kill background processes or clear jobs on swipe-away regardless of AndroidX guarantees. WorkManager persists and reschedules, but it cannot override vendor policy; design for eventual, not prompt, delivery.
- **`getWorkInfoByIdFlow` observation from a UI scope stops when the UI stops.** Do not treat the observer as the mechanism that completes the work.
- Work enqueued from a `BroadcastReceiver` must not block: enqueue and return. The enqueue itself does a SQLite write, so use `goAsync()` if you need to await the result.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "WorkManager runs work in the background immediately." | It runs when constraints, quota, and Doze permit. `GreedyScheduler` opportunistically runs eligible work while the process is alive; the system scheduler provides durable wake-up and rescheduling. |
| "It replaces `AlarmManager`." | Only for *deferrable* work. Anything user-facing and time-critical needs an exact alarm — WorkManager offers no timing guarantee. |
| "Periodic work runs exactly every 15 minutes." | 15 minutes is the minimum interval, not a promise. Expect drift and batching. |
| "It guarantees execution." | It guarantees the *request survives*: process death, app upgrade, and reboot. Execution still requires the device to allow it. |
| "A `CoroutineWorker` gets a free foreground service." | `setForeground()` requires a notification, the `SystemForegroundService` manifest type on API 34+, and the relevant permissions. It is subject to the same FGS restrictions and type quotas. |
| "The database is an implementation detail I can ignore." | It is on your enqueue path (a SQLite transaction) and it is what `dumpsys jobscheduler` ultimately reflects. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Durability | Survives process death, app upgrade, reboot | Costs a SQLite transaction per enqueue |
| Constraints | Declarative network/charging/idle/storage/battery | Constraint evaluation is the OS's, so timing is not yours |
| Retries | Persisted `runAttemptCount` + exponential/linear backoff | Requires genuinely idempotent workers |
| Chaining | Real dependency graph with merged `Data` | Debugging a failed mid-chain node is awkward |
| Testing | `WorkManagerTestInitHelper` + `TestDriver` give determinism | Verbose setup; the sync executor hides real concurrency bugs |
| Binary size | One AndroidX artifact | Pulls in Room/SQLite even if you use nothing else from it |
| Timing | — | ❌ No timing guarantee at all; the wrong tool for deadlines |

### 9 · 🎯 When to use / avoid
| Use WorkManager when | Avoid — use instead |
|---|---|
| Work must survive process death or reboot (upload queue, log flush, sync) | Work only matters while the screen is open → `viewModelScope` |
| Work has constraints (unmetered network, charging) | Work must happen at a wall-clock time → `AlarmManager` (`setExactAndAllowWhileIdle`/`setAlarmClock`) |
| Work is a chain with dependencies and retries | Immediate user-visible long task with progress UI → a foreground service |
| Periodic background maintenance ≥ 15 minutes apart | Sub-15-minute periodic work → 🔺 rethink the requirement; there is no supported way |
| You want one API across API levels and OEMs | Sub-second latency → nothing here; use an in-process executor |

### 10 · 🔍 How to observe it
- **Background Task Inspector** in Android Studio shows every `WorkSpec`, its state, constraints, chain graph, and the last failure.
- `adb shell dumpsys jobscheduler` shows the derived `JobInfo`s, their constraints, and whether each job is ready or pending.
- `WorkManager.getWorkInfosByTagFlow(TAG_SYNC)` for in-app diagnostics; `WorkInfo.stopReason` tells you why the OS stopped a worker.
- After finding WorkManager's derived platform job id in `dumpsys jobscheduler`, force that job in a manual test with `adb shell cmd jobscheduler run -f <package> <jobId>`.

### 11 · 📚 References
- WorkManager overview: <https://developer.android.com/topic/libraries/architecture/workmanager>
- Persistent work guide: <https://developer.android.com/develop/background-work/background-tasks/persistent>
- Defining work (expedited, quota policies): <https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work>
- Chaining work: <https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/chain-work>
- Custom configuration and initialisation: <https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration>
- `CoroutineWorker` and threading: <https://developer.android.com/develop/background-work/background-tasks/persistent/threading/coroutineworker>
- Testing: <https://developer.android.com/topic/libraries/architecture/workmanager/how-to/testing>
- `Data.MAX_DATA_BYTES`: <https://developer.android.com/reference/androidx/work/Data#MAX_DATA_BYTES()>
- `BackoffPolicy`: <https://developer.android.com/reference/androidx/work/BackoffPolicy>
- `@HiltWorker`: <https://developer.android.com/reference/androidx/hilt/work/HiltWorker> · Hilt + Jetpack: <https://developer.android.com/training/dependency-injection/hilt-jetpack>
- OEM background-kill behaviour (community reference): <https://dontkillmyapp.com/>

---
## JobScheduler

### 1 · In one line
`JobScheduler` is the platform's system-wide batching scheduler — the thing WorkManager actually delegates to — and it is the layer where per-app job caps, standby-bucket quotas, and API 34+ callback ANRs are enforced.

### 2 · The problem it solves
Before API 21, every app implemented its own background policy: a repeating alarm, a `WakefulBroadcastReceiver`, a `Service` that polled connectivity. Ten such apps woke the device ten separate times for the same "when there is Wi-Fi" condition. `JobScheduler` moved the *condition* into the system so it can (a) batch wakeups across all apps, (b) hold the wakelock itself so apps stop leaking them, and (c) refuse to run work at all when the device is dozing or the app is in a low standby bucket. It is the mechanism that made the API 26 background execution limits possible: with jobs available, the platform could finally take implicit broadcasts and background service starts away.

### 3 · Why it was designed this way
Two structural choices explain most of its behaviour:

1. **Constraints are declarative and system-owned.** You describe *when work may run*, never *when it will*. That is what makes cross-app batching possible — the system wakes once and runs everyone's "needs unmetered network" jobs together.
2. **Callbacks are asynchronous by contract.** `onStartJob()` returns a `boolean` meaning "am I still working?", and the system holds a wakelock until you call `jobFinished()`. This lets the system track your work without owning your threading — but it also means the callbacks themselves must be trivially fast, which is why Android 14 turned slow callbacks into explicit ANRs instead of silent stalls.

### 4 · 🏗️ How it works internally
- **`JobInfo.Builder(jobId, ComponentName)`** describes the work. Constraints include `setRequiredNetworkType`/`setRequiredNetwork`, `setRequiresCharging`, `setRequiresDeviceIdle`, `setRequiresBatteryNotLow`, `setRequiresStorageNotLow`, `setPeriodic(interval[, flex])`, `setMinimumLatency`, `setOverrideDeadline`, `setPersisted(true)` (needs `RECEIVE_BOOT_COMPLETED`), `setBackoffCriteria`, `setTriggerContentUri`, `setExpedited(true)`, and `setUserInitiated(true)`.
- **`jobId` is app-scoped, and scheduling with an existing id replaces the previous job.** That is the deduplication mechanism; there are no unique names.
- **`JobService.onStartJob(params)` and `onStopJob(params)` run on the main thread.** `onStartJob` returning `true` means "work continues on a thread I own; keep the wakelock until I call `jobFinished(params, wantsReschedule)`". Returning `false` means "already done". Forgetting `jobFinished()` holds a system wakelock until the job times out — a classic battery bug.
- **`onStopJob(params)`** is the system taking the job away (constraint lost, quota exhausted, doze). Returning `true` asks for a reschedule under the backoff policy. On API 31+, `params.getStopReason()` reports *why* (`STOP_REASON_TIMEOUT`, `STOP_REASON_CONSTRAINT_CONNECTIVITY`, `STOP_REASON_QUOTA`, `STOP_REASON_DEVICE_STATE`, …) — the single most useful diagnostic in this API.
- **Job cap: 100 scheduled jobs per app before API 31, raised to 150 from API 31+** (expedited jobs count toward the limit). Exceeding the distinct-job cap can throw `IllegalStateException`; do not model each queue item as its own platform job.
- **Quota**: runtime is charged against the app standby bucket's rolling window (see [Power management](#power-management--background-limits)). Android 16 additionally applies quota to jobs started while the app was *top* or while running a foreground service, which previously ran unmetered.
- **Android 14 (API 34)** introduced explicit ANRs when `onStartJob()` or `onStopJob()` do not return promptly, and added **user-initiated data-transfer jobs**: `setUserInitiated(true)` with the `RUN_USER_INITIATED_JOBS` permission and a required network. Such a job must call `JobService.setNotification(...)` **within 10 seconds** of `onStartJob()`, or the system triggers an ANR and stops the job.
- **Expedited jobs** (`setExpedited(true)`) run promptly with a relaxed doze posture, but draw on a separate, smaller quota and cannot be periodic or carry a deadline.

### 5 · Example
```kotlin
// ❌ BROKEN: does the work on the main thread inside onStartJob, and never
// calls jobFinished. On API 34+ the slow callback is an explicit ANR;
// on older releases it silently holds a system wakelock until timeout.
class BadTransferService : JobService() {
    override fun onStartJob(params: JobParameters): Boolean {
        uploadEverything()     // blocking, on the main thread
        return true            // claims work continues, but nothing will finish it
    }
    override fun onStopJob(params: JobParameters) = false
}

// ✅ FIXED: return immediately, work off-thread, finish completed work,
// and let onStopJob own cancellation/rescheduling.
class TransferService : JobService() {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    // JobService callbacks and completion bookkeeping are main-thread confined.
    private val running = mutableMapOf<Int, Job>()

    override fun onStartJob(params: JobParameters): Boolean {
        lateinit var job: Job
        job = scope.launch(start = CoroutineStart.LAZY) {
            val wantsReschedule = try {
                uploadEverything()
                false
            } catch (io: IOException) {
                true
            } catch (cancelled: CancellationException) {
                throw cancelled // onStopJob owns rescheduling after cancellation
            } catch (failure: Exception) {
                Log.e("job", "permanent failure for jobId=${params.jobId}", failure)
                false
            }

            // Serialize against onStopJob(), which also runs on main. If a
            // replacement now owns this id, this older run must not finish it.
            withContext(NonCancellable + Dispatchers.Main.immediate) {
                if (running[params.jobId] === job) {
                    running.remove(params.jobId)
                    jobFinished(params, wantsReschedule)
                }
            }
        }
        running.put(params.jobId, job)?.cancel()
        job.start()
        return true    // "still working" - the only correct return here
    }

    override fun onStopJob(params: JobParameters): Boolean {
        running.remove(params.jobId)?.cancel()
        val reason = if (Build.VERSION.SDK_INT >= 31) params.stopReason else -1
        Log.w("job", "stopped jobId=${params.jobId} reason=$reason")
        return true    // request a reschedule under the backoff policy
    }

    override fun onDestroy() { scope.cancel(); super.onDestroy() }
}

// Scheduling - the app-scoped jobId acts as the dedup key.
fun scheduleTransfer(context: Context) {
    val info = JobInfo.Builder(JOB_ID_TRANSFER, ComponentName(context, TransferService::class.java))
        .setRequiredNetworkType(JobInfo.NETWORK_TYPE_UNMETERED)
        .setRequiresCharging(true)
        .setPersisted(true)                       // needs RECEIVE_BOOT_COMPLETED
        .setBackoffCriteria(30_000L, JobInfo.BACKOFF_POLICY_EXPONENTIAL)
        .build()

    val scheduler = context.getSystemService(JobScheduler::class.java)
    try {
        if (scheduler.schedule(info) != JobScheduler.RESULT_SUCCESS) {
            Log.e("job", "schedule rejected")
        }
    } catch (failure: IllegalStateException) {
        Log.e("job", "schedule failed (the distinct-job cap is one cause)", failure)
    }
}
```
```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

<service
    android:name=".TransferService"
    android:permission="android.permission.BIND_JOB_SERVICE"
    android:exported="false" />
```

### 6 · ⚠️ Caveats & gotchas
- **The `BIND_JOB_SERVICE` permission on the `<service>` is mandatory.** Without it the system refuses to bind and your job never runs, with only a logcat line to tell you.
- `setPersisted(true)` requires `RECEIVE_BOOT_COMPLETED` and survives reboot. A force-stop cancels scheduled execution until the user launches the app again; persistence is not permission to escape force-stop.
- `setOverrideDeadline(0)` makes the job immediately overdue, so its declared constraints no longer need to be satisfied; Doze, quota, and other system policy can still defer it. It is a common accidental battery drain.
- `jobId` collisions between your app and a bundled SDK silently cancel each other. Reserve id ranges if you ship a library.
- The 10-second `setNotification()` deadline for user-initiated jobs is measured from job start, not from your first coroutine resumption.
- `onStopJob` is not guaranteed if the process is killed outright; if you must know work was interrupted, persist that fact yourself.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`JobService` callbacks are on a background thread." | Both `onStartJob` and `onStopJob` run on the **main thread**. Offloading is entirely your job. |
| "Returning `true` from `onStartJob` means success." | It means "work is still running". Success/failure is expressed through `jobFinished(params, wantsReschedule)`. |
| "Periodic jobs run on the interval I set." | The interval is a window, batched with other apps and clamped by bucket quota. |
| "Expedited jobs bypass Doze." | They get a relaxed posture and a separate quota, not an exemption. Exhausted quota means they wait. |
| "There is no limit on scheduled jobs." | 100 before API 31, **150 from API 31+**, expedited included. |
| "Using it directly gives maximum control." | 🔺 You lose WorkManager's app-owned attempt/result state, chaining, testing helpers, and cross-version behaviour — and WorkManager delegates here anyway. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Battery | System batches wakeups across apps and holds the wakelock for you | Your work is at the mercy of bucket quota |
| Dependencies | Platform API: no library, no Room, no extra bytes | No chaining, no unique names, no `Data` merging, no test driver |
| Diagnostics | `getStopReason()` (API 31+) plus rich `dumpsys jobscheduler` output | Failures before `onStartJob` are logcat-only |
| Persistence | `setPersisted(true)` survives reboot | Retry/attempt state is the system's, not yours |
| Behaviour parity | — | ❌ Constraint semantics shifted across API 23/26/28/31/34/36; you own the compatibility |

### 9 · 🎯 When to use / avoid
| Use `JobScheduler` directly when | Avoid — use instead |
|---|---|
| 🔺 You need a `JobInfo` knob WorkManager has not surfaced yet | Ordinary deferrable work → **WorkManager** |
| You are implementing a scheduler library and must own the `JobInfo` mapping | Work needing retries and chaining → WorkManager |
| You must read `getStopReason()` for platform-specific telemetry | Work needing a persisted attempt graph, chaining, or portable test tooling → WorkManager |
| Read-only debugging of what WorkManager actually scheduled | Anything time-critical → `AlarmManager` |

### 10 · 🔍 How to observe it
- `adb shell dumpsys jobscheduler` — the authoritative view: registered jobs, satisfied/unsatisfied constraints, quota state, and each app's standby bucket.
- `adb shell cmd jobscheduler run -f <package> <jobId>` forces a job to run ignoring constraints.
- `adb shell am set-standby-bucket <package> rare`, then re-check `dumpsys` to see quota-driven deferral.
- Logcat tag `JobScheduler` reports rejections; API 34+ ANRs name the offending callback.

### 11 · 📚 References
- `JobScheduler`: <https://developer.android.com/reference/android/app/job/JobScheduler>
- `JobInfo.Builder`: <https://developer.android.com/reference/android/app/job/JobInfo.Builder>
- `setUserInitiated()`: <https://developer.android.com/reference/android/app/job/JobInfo.Builder#setUserInitiated(boolean)>
- `JobService`: <https://developer.android.com/reference/android/app/job/JobService>
- Android 14 behaviour changes: <https://developer.android.com/about/versions/14/behavior-changes-14>
- Android 16 behaviour changes: <https://developer.android.com/about/versions/16/behavior-changes-16>
- Power management resource limits: <https://developer.android.com/topic/performance/power/power-details>

---
## AlarmManager

### 1 · In one line
`AlarmManager` is the only API that can wake a sleeping device at a specific instant — which is exactly why exactness is permission-gated, rate-limited, and reserved for **user-facing time**.

### 2 · The problem it solves
Some work is defined by a moment, not by a condition: an alarm clock at 06:30, a medication reminder, a calendar notification, a countdown hitting zero. No amount of "eventually" is acceptable, and none of the deferrable schedulers will wake a dozing device for you. `AlarmManager` predates all of them and is the system mechanism for wakeup alarms, backed by kernel timers and able to deliver a `PendingIntent` even when the app process is not currently running.

### 3 · Why it was designed this way
The API's shape is a decade of the platform progressively narrowing an over-used capability:

- **API 19 (KitKat):** `set()` and `setRepeating()` became **inexact** for apps targeting 19+, because exact repeating alarms across thousands of apps were a measurable battery cost. Exactness moved to the explicitly named `setExact()`.
- **API 23 (Doze):** the while-idle variants (`setAndAllowWhileIdle`, `setExactAndAllowWhileIdle`) were added *with* per-app rate limiting. The interval is system-state dependent and may stretch to roughly 15 minutes in low-power idle, so these APIs cannot implement a frequent timer.
- **API 31:** `SCHEDULE_EXACT_ALARM` became a **special-access permission** the user can revoke, because exact alarms had become the standard workaround for background limits.
- **API 33:** `USE_EXACT_ALARM` was added as a **normal** (auto-granted, non-revocable) permission for apps whose *core function* is an alarm clock, timer, or calendar; Google Play policy restricts it to those categories.

The result: exactness is available, but you must declare — in the manifest and to Play — that you are one of the few apps that legitimately need it.

### 4 · 🏗️ How it works internally
**Clock bases — choosing wrong is an entire bug class:**

| Type | Base | Wakes device | Immune to clock/TZ change |
|---|---|---|---|
| `RTC` | Wall clock (`System.currentTimeMillis()`) | No | ❌ A clock correction changes the remaining delay |
| `RTC_WAKEUP` | Wall clock | Yes | ❌ Same; a timezone change matters when the intent is a fixed local time |
| `ELAPSED_REALTIME` | Time since boot, **including deep sleep** | No | ✅ Monotonic |
| `ELAPSED_REALTIME_WAKEUP` | Time since boot, including sleep | Yes | ✅ |

Use `RTC_WAKEUP` for "07:00 tomorrow" and `ELAPSED_REALTIME_WAKEUP` for "90 minutes from now". Note that `SystemClock.uptimeMillis()` — what `Handler` uses — is a **third** clock that *excludes* deep sleep and is not available to `AlarmManager` at all.

**The scheduling methods:**

| Method | Exact | Permission | Notes |
|---|---|---|---|
| `set()` | ❌ inexact for targetSdk 19+ | none | System batches it freely |
| `setWindow(type, trigger, window, pi)` | ❌ within a window | none | The system may lengthen the window; very short windows are not honoured |
| `setRepeating()` | ❌ inexact for targetSdk 19+ | none | 🔵 Prefer a `PeriodicWorkRequest` |
| `setExact()` | ✅ | `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | Still deferred by Doze |
| `setExactAndAllowWhileIdle()` | ✅ | same | Fires during Doze, subject to the while-idle rate limit |
| `setAndAllowWhileIdle()` | ❌ | none | Inexact but Doze-permitted, same rate limit |
| `setAlarmClock(AlarmClockInfo, pi)` | ✅ | `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | **The user-visible alarm.** Shows in system UI and is exempt from Doze deferral |
| `setExact(type, trigger, tag, OnAlarmListener, handler)` | ✅ | none | **Listener alarm** — an in-process callback, no `PendingIntent` |

**Permissions, precisely:**
- **`SCHEDULE_EXACT_ALARM`** (API 31+) is *special access*: no runtime dialog, the user toggles it in Settings, and it can be revoked at any time. On fresh Android 14+ installs for apps targeting API 33+ it is **denied by default**. Call `alarmManager.canScheduleExactAlarms()` before **every** exact schedule, send users to `Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM` if you genuinely need it, and listen for `AlarmManager.ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` to reschedule when it is granted. Scheduling without it throws `SecurityException`.
- **`USE_EXACT_ALARM`** (API 33+) is a *normal* permission: granted at install and not user-revocable, but Play restricts it to qualifying alarm/timer/calendar apps. Other apps that can justify exact alarms must declare `SCHEDULE_EXACT_ALARM` on API 31+ and handle its special-access flow. Choose one model; do not present `USE_EXACT_ALARM` as a generic API-33 replacement.

**Durability.** Alarms live in the system's alarm service, keyed by `PendingIntent` equality (`Intent.filterEquals`: action, data, type, package/component, categories — **extras are not compared**). They are **cleared on reboot**, so anything that must survive one needs a `RECEIVE_BOOT_COMPLETED` receiver that rebuilds them from storage. **Listener alarms (`OnAlarmListener`) die with the process** — they need no permission precisely because they offer no durability.

### 5 · Example
```kotlin
// ❌ BROKEN: three separate bugs.
fun scheduleReminderBroken(context: Context, atMillis: Long) {
    val am = context.getSystemService(AlarmManager::class.java)
    val pi = PendingIntent.getBroadcast(
        context, 0, Intent(context, ReminderReceiver::class.java),
        PendingIntent.FLAG_UPDATE_CURRENT,   // no mutability flag: throws on targetSdk 31+
    )
    am.setExact(AlarmManager.RTC_WAKEUP, atMillis, pi)
    // no canScheduleExactAlarms() check  => SecurityException on API 31+ when access is absent
    // requestCode 0 for every reminder   => each schedule replaces the last
    // no BOOT_COMPLETED rescheduling     => silently lost on reboot
}

// ✅ FIXED
class ReminderScheduler(private val context: Context) {
    private val alarmManager = context.getSystemService(AlarmManager::class.java)

    fun schedule(reminderId: Long, triggerAtWallClockMillis: Long) {
        val intent = Intent(context, ReminderReceiver::class.java)
            .setAction(ACTION_FIRE)
            // Extras are NOT part of PendingIntent equality: put identity in the
            // data URI and the requestCode, or reminders overwrite each other.
            .setData("reminder://$reminderId".toUri())

        val pending = PendingIntent.getBroadcast(
            context,
            reminderId.toInt(),
            intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
        )

        val canBeExact = Build.VERSION.SDK_INT < 31 || alarmManager.canScheduleExactAlarms()
        if (canBeExact) {
            // Fires during Doze, subject to the while-idle rate limit.
            alarmManager.setExactAndAllowWhileIdle(
                AlarmManager.RTC_WAKEUP, triggerAtWallClockMillis, pending,
            )
        } else {
            // Graceful degradation: a window, not a crash and not a silent no-op.
            alarmManager.setWindow(
                AlarmManager.RTC_WAKEUP, triggerAtWallClockMillis,
                TimeUnit.MINUTES.toMillis(10), pending,
            )
        }
    }

    fun requestExactAlarmPermission() {
        if (Build.VERSION.SDK_INT >= 31 && !alarmManager.canScheduleExactAlarms()) {
            context.startActivity(
                Intent(Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM)
                    .setData("package:${context.packageName}".toUri())
                    .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            )
        }
    }

    companion object { const val ACTION_FIRE = "com.example.reminder.FIRE" }
}

// Alarms are cleared on reboot: rebuild them from durable storage.
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != Intent.ACTION_BOOT_COMPLETED) return
        val pending = goAsync()          // ~10 s budget; do not exceed it
        CoroutineScope(Dispatchers.IO).launch {
            try {
                val scheduler = ReminderScheduler(context)
                reminderDao(context).allFuture().forEach { scheduler.schedule(it.id, it.atMillis) }
            } finally { pending.finish() }
        }
    }
}

// A genuine user-facing alarm clock. It is Doze-exempt, but API 31+ still
// requires exact-alarm authorization.
fun setUserAlarm(context: Context, atMillis: Long, showIntent: PendingIntent, fire: PendingIntent) {
    val alarmManager = context.getSystemService(AlarmManager::class.java)
    check(Build.VERSION.SDK_INT < 31 || alarmManager.canScheduleExactAlarms()) {
        "Exact-alarm access is not granted"
    }
    alarmManager.setAlarmClock(AlarmManager.AlarmClockInfo(atMillis, showIntent), fire)
}
```
```xml
<!-- Generic exact-alarm model: special access, user-revocable on API 31+. -->
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
<!-- Qualifying alarm/timer/calendar apps may use USE_EXACT_ALARM instead,
     subject to Google Play policy. Do not declare both as a blanket fallback. -->
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

<receiver android:name=".BootReceiver" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

### 6 · ⚠️ Caveats & gotchas
- **`PendingIntent` equality ignores extras.** Two reminders with the same action/data/component and the same `requestCode` are the *same* alarm; the second silently replaces the first.
- **`FLAG_IMMUTABLE` or `FLAG_MUTABLE` is mandatory for targetSdk 31+.** Omitting it throws `IllegalArgumentException` at creation time.
- **`RTC` follows wall-clock epoch time.** Manual/network clock corrections change the remaining delay. A timezone change does not alter the stored epoch, so reschedule on `ACTION_TIMEZONE_CHANGED` when the product promise is a fixed *local* time; handle `ACTION_TIME_CHANGED` for clock corrections.
- **A `BroadcastReceiver` woken by an alarm has roughly 10 seconds** and the device may return to sleep the instant `onReceive` returns. Finish inside `goAsync()`, or hand off to a foreground service or expedited work.
- **While-idle alarms are rate-limited.** A once-per-minute `setExactAndAllowWhileIdle` will simply not fire once per minute during Doze.
- **A battery-optimisation exemption is not a design.** `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` is Play-policy restricted and users revoke it.
- `setRepeating()` on targetSdk 19+ has been inexact since 2013; code written expecting exactness has been quietly wrong ever since.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`setRepeating` gives me a reliable periodic task." | It is inexact and Doze-deferred. Periodic background work belongs in WorkManager. |
| "`SCHEDULE_EXACT_ALARM` and `USE_EXACT_ALARM` are interchangeable." | One is user-revocable special access (API 31+); the other is a normal install-time permission (API 33+) that Play restricts to alarm/timer/calendar apps. |
| "`canScheduleExactAlarms()` only needs checking once." | It is revocable at any time. Check before every schedule and handle the state-changed broadcast. |
| "`ELAPSED_REALTIME` pauses while the device sleeps." | It **includes** deep sleep. `SystemClock.uptimeMillis()` is the one that pauses — and that is what `Handler.postDelayed` uses. |
| "Listener alarms are a lightweight `setExact`." | They need no permission precisely *because* they die with the process. Not durable. |
| "Alarms survive reboot." | They do not. Reschedule from persistent storage on `BOOT_COMPLETED`. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Timing | The only API that wakes a suspended device at an instant | Exactness needs a permission that Play polices |
| Delivery | Works even when the app process is dead (`PendingIntent`) | The woken receiver gets ~10 s and no wakelock of its own |
| Battery | `setAlarmClock` is exempt *and* honest — the user can see it | Exact wakeups defeat batching; misuse is a measurable drain |
| Durability | Persists while the device stays up | ❌ Cleared on reboot; listener alarms cleared on process death |
| Clock semantics | Two clock bases for two genuinely different needs | Choosing `RTC` for a duration is a subtle, hard-to-reproduce bug |

### 9 · 🎯 When to use / avoid
| Use `AlarmManager` when | Avoid — use instead |
|---|---|
| A user-visible alarm clock or timer → `setAlarmClock` (exact-alarm authorization required on API 31+, Doze-exempt) | Deferrable sync/upload → **WorkManager** |
| A calendar or medication reminder at a wall-clock instant → `setExactAndAllowWhileIdle` + the right permission | Periodic maintenance → `PeriodicWorkRequest` (15 min floor) |
| A one-off inexact nudge that must survive process death → `set`/`setWindow` | Sub-second or in-frame timing → `Handler`/`Choreographer` |
| Rebuilding durable timers after `BOOT_COMPLETED` | 🔺 Polling ("wake every 15 min to check") → a server push (FCM) |

### 10 · 🔍 How to observe it
- `adb shell dumpsys alarm` lists every pending alarm with type, trigger time, package, and `PendingIntent` — plus per-package wakeup counts, which is how you prove a drain.
- `adb shell dumpsys deviceidle force-idle` forces Doze so you can verify while-idle behaviour; `adb shell dumpsys deviceidle unforce` restores normal state.
- Battery Historian over an `adb bugreport` attributes wakeups to alarms per package.
- The `AlarmManager` logcat tag reports rate-limit rejections and `SecurityException`s from missing exact-alarm permission.

### 11 · 📚 References
- `AlarmManager`: <https://developer.android.com/reference/android/app/AlarmManager>
- `AlarmManager.AlarmClockInfo`: <https://developer.android.com/reference/android/app/AlarmManager.AlarmClockInfo>
- `AlarmManager.OnAlarmListener`: <https://developer.android.com/reference/android/app/AlarmManager.OnAlarmListener>
- Schedule alarms guide: <https://developer.android.com/develop/background-work/services/alarms/schedule>
- Android 14 exact-alarm changes: <https://developer.android.com/about/versions/14/changes/schedule-exact-alarms>
- `PendingIntent` (mutability and equality): <https://developer.android.com/reference/android/app/PendingIntent>
- Doze and App Standby: <https://developer.android.com/training/monitoring-device-state/doze-standby>

---
## Services & foreground services

### 1 · In one line
A foreground service is **visible execution the user has agreed to** — it is the mechanism for work the user is watching, not a loophole for work you want the system to stop killing. (Component mechanics live in [06 · App Components, Manifest & Resources](06-app-components-manifest-resources.md); this section is about *choosing*.)

### 2 · The problem it solves
Until API 26 a background `Service` was an open-ended execution request for as long as the process remained alive: apps started one and polled invisibly. The platform could not distinguish a music player from a tracker. Android 8.0 restricted background service starts, leaving two honest models: *the user can see ongoing work* (foreground service, with a mandatory notification) or *the system decides when* (job/work). Everything since — FGS types, start restrictions, timeouts, quotas — closes the gap between "declared a foreground service" and "actually doing something the user asked for".

### 3 · Why it was designed this way
The design principle is **visibility buys privilege**. A foreground service gets `PROCESS_STATE_FOREGROUND_SERVICE` importance, is less likely to be killed, and receives foreground-process resource treatment — and in exchange the user gets system-visible disclosure, the type is declared in the manifest, and the type-specific permission is auditable by Play. The 5-second `startForeground()` deadline exists because the alternative — a service that starts, does not promote, and lingers — was the exact abuse pattern the API was meant to remove. The API 35 six-hour cap exists because "dataSync" had become the new unlimited-execution loophole.

### 4 · 🏗️ How it works internally
**The two failure modes people conflate:**

| Situation | Exception | Why |
|---|---|---|
| You called `startForegroundService()` but did not call `Service.startForeground()` within **5 s** | `RemoteServiceException$ForegroundServiceDidNotStartInTimeException` — a **crash**, not an ANR | The system promoted your process on the promise you would show a notification; you did not |
| The *start itself* is not allowed — app in background (API 31+), or the type's quota is exhausted (API 35+) | `ForegroundServiceStartNotAllowedException` | The start never happened; nothing was promoted |

`RemoteServiceException` subclasses are delivered by the system rather than thrown by your own call, so a `try/catch` around `startForeground()` does not help. `ForegroundServiceStartNotAllowedException` **is** catchable at the attempted start/promotion and is the one you should handle by degrading to a permitted mechanism.

**Version timeline that actually changes your code:**

| API | Change |
|---|---|
| 26 | Background service starts removed; `startForegroundService()` + the 5 s `startForeground()` deadline introduced |
| 31 | Foreground services generally cannot be **started** from the background; `ForegroundServiceStartNotAllowedException` |
| 34 | **Foreground service types mandatory** in the manifest, with type-specific permissions (`FOREGROUND_SERVICE_DATA_SYNC`, `FOREGROUND_SERVICE_CAMERA`, `FOREGROUND_SERVICE_MICROPHONE`, …) and a documented set of allowed use cases per type |
| 35 | **`dataSync` and `mediaProcessing` each get 6 cumulative hours per rolling 24 h** while backgrounded. At the limit the system calls **`Service.onTimeout(startId, fgsType)`**; you have a few seconds to `stopSelf()` or the system throws. Quotas are tracked **separately per type** and reset when the user brings the app to the foreground. Starting another service of an exhausted type throws `ForegroundServiceStartNotAllowedException` |
| 36 | Job execution quota is charged even for jobs started while the app was *top* or running a foreground service — the previous "start it while visible and run forever" pattern no longer works |

**`ServiceInfo.FOREGROUND_SERVICE_TYPE_*`** must be declared in the manifest `<service android:foregroundServiceType="...">` **and** passed to `startForeground(id, notification, type)` (or `ForegroundInfo` from a `CoroutineWorker`). A mismatch throws.

### 5 · Example
```kotlin
// Choosing correctly: the decision belongs at the call site, not in the Service.
class ExportCoordinator(private val context: Context) {

    fun exportLibrary(libraryId: String) {
        // User tapped "Export" and is watching a progress notification:
        // visible, long-running, user-initiated => foreground service.
        Notifications.ensureChannels(context)
        if (Build.VERSION.SDK_INT >= 31) {
            startOnAndroid12Plus(libraryId)
        } else {
            startService(libraryId)
        }
    }

    @RequiresApi(31)
    private fun startOnAndroid12Plus(libraryId: String) {
        try {
            startService(libraryId)
        } catch (e: ForegroundServiceStartNotAllowedException) {
            // API 31+: we were backgrounded, or the dataSync quota is exhausted (API 35+).
            // Degrade honestly instead of crashing.
            enqueueDurableExport(libraryId)
        }
    }

    private fun startService(libraryId: String) {
        ContextCompat.startForegroundService(
            context,
            Intent(context, ExportService::class.java).putExtra(EXTRA_ID, libraryId),
        )
    }

    private fun enqueueDurableExport(libraryId: String) {
        WorkManager.getInstance(context).enqueueUniqueWork(
            "export-$libraryId",
            ExistingWorkPolicy.KEEP,
            OneTimeWorkRequestBuilder<ExportWorker>()
                .setInputData(workDataOf(EXTRA_ID to libraryId))
                .build(),
        )
    }

    companion object { const val EXTRA_ID = "library_id" }
}

class ExportService : Service() {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    // Service callbacks and completion removals touch this map on main.
    private val activeExports = mutableMapOf<Int, String>()

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // MUST happen within 5 s of startForegroundService(), on every start path,
        // including the path where intent == null after a process restart.
        ServiceCompat.startForeground(
            this,
            NOTIFICATION_ID,
            buildProgressNotification(0),
            ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC,   // must match the manifest
        )
        val id = intent?.getStringExtra(ExportCoordinator.EXTRA_ID)
        if (id == null) { stopSelf(startId); return START_NOT_STICKY }
        activeExports[startId] = id

        scope.launch {
            try {
                exportLibrary(id) { pct ->
                    getSystemService(NotificationManager::class.java)
                        .notify(NOTIFICATION_ID, buildProgressNotification(pct))
                }
            } catch (io: IOException) {
                enqueueDurableExport(id)
            } finally {
                withContext(NonCancellable + Dispatchers.Main.immediate) {
                    activeExports.remove(startId)
                    if (activeExports.isEmpty()) stopSelf()
                }
            }
        }
        return START_NOT_STICKY   // we re-enqueue explicitly; no silent restarts
    }

    // API 35+: called a few seconds before the system force-stops us at the
    // 6-hour dataSync limit. Not calling stopSelf() here is a crash.
    override fun onTimeout(startId: Int, fgsType: Int) {
        Log.w("export", "FGS timeout for type=$fgsType; handing off to WorkManager")
        activeExports.values.toSet().forEach { id ->
            enqueueDurableExport(id)
        }
        activeExports.clear()
        stopSelf()
    }

    private fun enqueueDurableExport(id: String) {
        WorkManager.getInstance(this).enqueueUniqueWork(
            "export-$id",
            ExistingWorkPolicy.KEEP,
            OneTimeWorkRequestBuilder<ExportWorker>()
                .setInputData(workDataOf(ExportCoordinator.EXTRA_ID to id))
                .build(),
        )
    }

    override fun onDestroy() { scope.cancel(); super.onDestroy() }
    override fun onBind(intent: Intent?) = null
    companion object { private const val NOTIFICATION_ID = 7 }
}
```
```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<service
    android:name=".ExportService"
    android:exported="false"
    android:foregroundServiceType="dataSync" />
```

### 6 · ⚠️ Caveats & gotchas
- **The 5-second deadline covers every start path**, including the one where `onStartCommand` receives a `null` intent after a `START_STICKY` restart. Promote first, validate second.
- **`START_STICKY` restarts your service with a `null` intent** and no original extras. If the work is durable, that is WorkManager's job, not `START_STICKY`'s.
- `stopSelf()` without the `startId` can discard a start you have not handled yet. Use `stopSelf(startId)`.
- On API 35+, **`dataSync` quota is consumed by wall-clock runtime while backgrounded**, not by CPU. An idle-but-running service still burns the budget.
- The notification for an FGS cannot be dismissed by the user on older releases, but **can** be on Android 14+ for most types — do not rely on it as a permanent UI anchor.
- Binding to a service does not grant foreground status; a bound-only service still dies under memory pressure.
- Foreground services and `POST_NOTIFICATIONS`: on API 33+, if the user denied notifications the service still runs and remains visible in Task Manager, but its notification is absent from the notification drawer.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "A foreground service is how you get around background limits." | It is how you make work *visible*. API 31 restricts starting one, API 34 requires declaring what it does, API 35 caps how long it may run. |
| "`ForegroundServiceDidNotStartInTimeException` is an ANR." | It is a `RemoteServiceException` crash delivered by the system, and it is distinct from `ForegroundServiceStartNotAllowedException`. |
| "The 6-hour cap applies to all foreground services." | Only `dataSync` and `mediaProcessing`, tracked **separately**, for apps targeting API 35+, and only while backgrounded. |
| "`START_STICKY` makes work reliable." | It restarts a *service*, not your *work*, with no intent and no state. Durability lives in a database. |
| "Services run on a background thread." | Every `Service` callback runs on the main thread. A `Service` is a lifetime, not a thread. |
| "Music playback and file sync are the same kind of FGS." | They are different declared types with different permissions, different Play justifications, and — since API 35 — different quota rules. |

> 🎬 **Building a media playback foreground service?** Do not hand-roll a raw `Service` for audio or background video. Media3's `MediaSessionService` (`foregroundServiceType="mediaPlayback"`) automatically manages foreground promotion, lock-screen/Bluetooth/Android Auto `MediaSession` routing, and notification lifecycle. See [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) for the complete deep dive into `MediaPlayer` vs `ExoPlayer`, `LoadControl` buffering, Reels/TikTok `SimpleCache` preloading, `SurfaceView` vs `TextureView`, `MediaSessionService`, `AudioFocus`, and Widevine DRM.

### 8 · ✅❌ Pros & cons
| Aspect | Foreground service | Cost |
|---|---|---|
| Process priority | ✅ `PROCESS_STATE_FOREGROUND_SERVICE`; less likely to be killed | Keeps the app process resident and consuming memory |
| Network in Doze | No blanket exemption; Doze still suspends ordinary network access | User-visible work may need a purpose-specific API or allowlisted case |
| Start conditions | — | ❌ Generally blocked from background starts on API 31+, except documented exemptions |
| Duration | ✅ Playback/location do not inherit the API 35 six-hour cap | ❌ 6 h/24 h for `dataSync`/`mediaProcessing`; other type-specific limits still apply |
| User trust | ✅ Explicit, dismissible notification | ❌ A visible notification for invisible work reads as spyware |
| Play review | — | ❌ Each FGS type needs a justification; misuse blocks releases |

### 9 · 🎯 When to use / avoid — **the chapter's decision table**
| The work is… | Choose | Why not the others |
|---|---|---|
| Only meaningful while a screen is open (load, search, form submit) | `viewModelScope` / `lifecycleScope` coroutine | Anything durable is overkill and leaks lifetime |
| Deferrable, must survive process death and reboot (sync, upload queue, log flush) | **WorkManager** | FGS is invisible-work abuse; alarms have no constraints; raw threads die with the process |
| Deferrable, and you need a brand-new platform `JobInfo` knob | `JobScheduler` 🔺 | Persisted jobs can survive reboot, but you give up WorkManager's durable attempt state, chaining, and test tooling |
| Anchored to a wall-clock instant the user will notice (alarm, reminder, calendar) | **`AlarmManager`** (`setAlarmClock` / `setExactAndAllowWhileIdle`) | WorkManager has no timing guarantee at all |
| User-initiated, long-running, and the user is watching it now (playback, navigation, export, call) | **Foreground service** with the correct type | WorkManager can be deferred; the user would see nothing happening |
| Long user-initiated *data transfer* on API 34+ | User-initiated job (`setUserInitiated`) | Expedited work has its own quota; a long-running Worker uses an FGS and still burns the `dataSync` limit |
| Triggered by the server | FCM → enqueue WorkManager | A long `onMessageReceived` is killed mid-flight |

### 10 · 🔍 How to observe it
- `adb shell dumpsys activity services <package>` shows running services, their FGS types, and their start reasons.
- `adb shell dumpsys activity processes | grep <package>` shows the process state — confirm it really is `FGS` and not `cached`.
- Test the API 35 timeout without targeting 35: `adb shell am compat enable FGS_INTRODUCE_TIME_LIMITS <package>`, and shorten the window with `adb shell device_config put activity_manager data_sync_fgs_timeout_duration <ms>`.
- Logcat carries the exact message `A foreground service of type [type] did not stop within its timeout: [component]`.

### 11 · 📚 References
- Foreground services: <https://developer.android.com/develop/background-work/services/fgs>
- Foreground service types: <https://developer.android.com/develop/background-work/services/fgs/service-types>
- FGS timeouts (API 35 `dataSync`/`mediaProcessing`): <https://developer.android.com/develop/background-work/services/fgs/timeout>
- `ForegroundServiceStartNotAllowedException`: <https://developer.android.com/reference/android/app/ForegroundServiceStartNotAllowedException>
- FGS types required in Android 14: <https://developer.android.com/about/versions/14/changes/fgs-types-required>
- Android 8.0 background execution limits: <https://developer.android.com/about/versions/oreo/background>
- Bound services: <https://developer.android.com/develop/background-work/services/bound-services>
- Cross-chapter: [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) for `MediaSessionService`, `mediaPlayback` foreground services, `AudioFocus`, and background streaming.

---
## Power management & background limits

### 1 · In one line
Doze, App Standby Buckets, and the cached-app freezer are the actual runtime environment of your background code: they decide *whether* your correct, well-scheduled work is allowed to execute at all.

### 2 · The problem it solves
A phone spends most of its life in a pocket. Before Doze (API 23) an idle device still serviced every app's alarms, jobs, and syncs, so standby drain was dominated by apps doing nothing useful. Two independent mechanisms were added: **Doze** targets the *device* (ordinary work is deferred while the device is idle), and **App Standby Buckets** (API 28) target the *app* (less-used apps get less quota). The freezer then closed the last hole — a cached process that is not scheduled can still be woken by an in-process timer, so Android can stop giving it CPU at all.

### 3 · Why it was designed this way
The platform deliberately chose **deferral over denial**. Doze does not cancel your work; it batches it into periodic *maintenance windows* so many apps are serviced in one radio wake-up, which is dramatically cheaper than N independent wakeups. Buckets then add a usage-based gradient rather than a binary allow/deny, so a daily-used app is barely affected while an app opened once a year is effectively dormant. Both are opaque by design: exposing exact scheduling would let apps game it, so the platform publishes approximate quotas and reserves the right to change them.

### 4 · 🏗️ How it works internally
**Doze.** Screen off + unplugged + stationary for a while → the device enters deep idle. Network access is suspended, wakelocks are ignored, `AlarmManager` alarms are deferred (except `setAlarmClock` and rate-limited while-idle alarms), and jobs/syncs are deferred. Periodically the device wakes into a **maintenance window** where deferred work runs; the windows become less frequent the longer the device stays idle. Moving the device exits deep idle. API 24 added **Light Doze**, which applies after the screen has been off while unplugged without requiring the device to be stationary.

**App Standby Buckets** (`UsageStatsManager`): **Active**, **Working set**, **Frequent**, **Rare**, **Restricted**, plus **Never** (installed but never launched — device-managed, effectively no background execution). Published approximate limits:

| Bucket | Regular jobs | Expedited jobs | Alarms | Network |
|---|---|---|---|---|
| **Active** | ~20 min per rolling 60 min | ~30 min per rolling 24 h | No limit | Unrestricted |
| **Working set** | ~10 min per rolling 4 h | ~15 min per rolling 24 h | 10 per hour | Unrestricted |
| **Frequent** | ~10 min per rolling 12 h | ~10 min per rolling 24 h | 2 per hour | Unrestricted |
| **Rare** | ~10 min per rolling 24 h | ~10 min per rolling 24 h | 1 per hour | **Disabled** |
| **Restricted** | once per day, ≤10 min | ~5 min per rolling 24 h | 1 per day | **Disabled** |
| **Never** | No published minute quota; severe restrictions until first launch | No published quota | Severely restricted | Severely restricted |

> 🟡 These are documented as *approximate guidelines*, not guarantees; device state (charging, screen on) can supersede them, and Google states the values may change between releases. Since Android 16 the quota is charged even for jobs started while the app was top or running a foreground service.

**Background-start restrictions by API level:**

| API | Restriction |
|---|---|
| 26 | Background **service** starts blocked; most implicit broadcasts no longer delivered to manifest receivers |
| 29 | Background **activity** starts blocked (with a narrow allowlist: visible window, recent user interaction, etc.) |
| 31 | Background **foreground-service** starts blocked (`ForegroundServiceStartNotAllowedException`) |
| 34 | FGS types mandatory; `JobService` callback ANRs |
| 36 | Job quota charged even to top-started and FGS-backed jobs |

**Cached-app freezer.** Introduced in **Android 11 / API 30** and progressively tightened. Android 12 added queuing for async Binder transactions to frozen processes; Android 14 more consistently disallows background work shortly after a process becomes cached. A frozen process gets **no CPU at all**: your `Handler.postDelayed` does not fire, your coroutine does not resume, and your socket read cannot complete in app code until the process is thawed.

**There is no general escape hatch.** `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` is Play-policy restricted and user-revocable; foreground services and user-initiated jobs are valid only for their documented, user-visible cases. For ordinary background work, accepting deferral and persisting intent is the strategy that scales across releases and OEMs.

### 5 · Example
```kotlin
// Read your own bucket and degrade gracefully instead of fighting the platform.
class SyncPolicy(private val context: Context) {

    fun recommendedSyncInterval(): Duration {
        val usm = context.getSystemService(UsageStatsManager::class.java)
        return when (usm.appStandbyBucket) {
            UsageStatsManager.STANDBY_BUCKET_ACTIVE      -> Duration.ofMinutes(15)
            UsageStatsManager.STANDBY_BUCKET_WORKING_SET -> Duration.ofHours(1)
            UsageStatsManager.STANDBY_BUCKET_FREQUENT    -> Duration.ofHours(6)
            UsageStatsManager.STANDBY_BUCKET_RARE        -> Duration.ofHours(24)
            else                                         -> Duration.ofHours(24)
        }
    }

    fun schedule() {
        val interval = recommendedSyncInterval()
        WorkManager.getInstance(context).enqueueUniquePeriodicWork(
            "background-sync",
            // UPDATE, not KEEP: the interval genuinely changes as the bucket changes.
            ExistingPeriodicWorkPolicy.UPDATE,
            PeriodicWorkRequestBuilder<SyncWorker>(interval.toMinutes(), TimeUnit.MINUTES)
                .setConstraints(
                    Constraints.Builder()
                        .setRequiredNetworkType(NetworkType.CONNECTED)
                        .build()
                )
                .build(),
        )
    }
}

// ❌ BROKEN: assumes the process keeps running while cached.
// Under the freezer this coroutine simply never resumes, and the "timeout"
// you thought you implemented never fires.
private val appScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
fun startBackgroundHeartbeat() = appScope.launch {
    while (isActive) { delay(60_000); pingServer() }   // frozen ⇒ no CPU ⇒ no ping
}

// ✅ FIXED: express the intent to the system, which is the only thing
// that survives freezing, Doze, and process death.
fun scheduleHeartbeat(context: Context) {
    WorkManager.getInstance(context).enqueueUniquePeriodicWork(
        "heartbeat",
        ExistingPeriodicWorkPolicy.KEEP,
        PeriodicWorkRequestBuilder<HeartbeatWorker>(15, TimeUnit.MINUTES).build(),
    )
}
```
```bash
# Verify behaviour instead of guessing.
adb shell dumpsys deviceidle force-idle          # enter Doze now
adb shell dumpsys deviceidle step                # advance the Doze state machine
adb shell dumpsys deviceidle unforce             # back to normal

adb shell am set-standby-bucket <package> rare   # active|working_set|frequent|rare|restricted
adb shell am get-standby-bucket <package>

adb shell dumpsys jobscheduler | grep -A 20 <package>   # quota + constraint state
```

### 6 · ⚠️ Caveats & gotchas
- **Debug builds and connected devices lie.** A device on USB is "charging", which exempts it from most limits. Test on battery, screen off, disconnected — use `adb` over Wi-Fi or reproduce with `force-idle`.
- **The `restricted` bucket is user-visible and sticky.** Once a user restricts your app in battery settings, background work is effectively once a day. There is no API to leave it.
- **Bucket changes are not events you can subscribe to.** Read the current bucket when you schedule; do not cache it.
- **Frozen processes do not run timers.** Any in-process "keep-alive" design is dead on arrival from Android 11 onward.
- **OEM policies exceed AOSP.** Several vendors kill background processes on swipe-away or clear jobs on their own schedule; `dontkillmyapp.com` catalogues the behaviour per vendor. Neither WorkManager nor `JobScheduler` can override it.
- **Battery-allowlist prompts hurt Play review.** `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` requires a policy-approved use case; requesting it "to be safe" is a rejection risk.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Doze only affects whichever app was backgrounded." | Doze is a *device* state applied broadly while the device is idle, subject to narrow system/user allowlist exemptions. |
| "A foreground service exempts me from everything." | It raises process importance and makes work visible; it does **not** generally bypass Doze network suspension, API 36 job quota, or API 35 type timeouts. |
| "The freezer arrived in Android 14 / API 34." | The cached-app freezer originated in **Android 11 / API 30**; Android 14 tightened it. |
| "Buckets are assigned by how much CPU I use." | They are assigned by how recently and frequently *the user* engages with the app — usage, not resource consumption. |
| "Battery-optimisation exemption makes my app reliable." | It relaxes Doze and standby, not OEM killers, not the freezer for cached processes, and not FGS quotas. |
| "If work did not run, the OS lost it." | With WorkManager the request is persisted and re-derived. What you lost was *promptness*, and that was never promised. |

### 8 · ✅❌ Pros & cons
| Mechanism | ✅ Benefit to the user | ❌ Cost to you |
|---|---|---|
| Doze | Standby drain collapses; radio wakes are batched | Deferral windows grow with idle time; timing becomes unpredictable |
| Standby buckets | Rarely-used apps stop taxing the device | Your quota depends on user behaviour you cannot control |
| Freezer | Cached apps consume literally zero CPU | Every in-process timer/keep-alive design is invalid |
| Background-start limits | No invisible activity/service launches | You must express intent through schedulers, not through processes |
| Battery allowlist | User can rescue a genuinely needed app | Play-policy restricted; users revoke it; OEM behaviour still varies |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Read `appStandbyBucket` and choose a realistic interval | Scheduling every 15 min and assuming it runs |
| Design idempotent work that tolerates hours of delay | Adding retries until it "works" — retries consume the same quota |
| Use `setAlarmClock` for genuinely user-facing time | Requesting a battery-optimisation exemption 🔺 |
| Use a correctly-typed FGS for work the user is watching | A `dataSync` FGS as a general keep-alive (6 h/24 h cap on API 35+) |
| Test with `force-idle` and `set-standby-bucket` in CI-adjacent manual passes | Trusting a plugged-in debug device |

### 10 · 🔍 How to observe it
- `adb shell dumpsys deviceidle` prints the Doze state machine, current state, and the allowlist.
- `adb shell dumpsys usagestats` and `am get-standby-bucket <pkg>` show bucket assignment.
- `adb shell dumpsys jobscheduler` shows per-app quota consumption and why a job is not ready.
- `adb bugreport` → Battery Historian visualises Doze windows, wakeups, and per-app wakelocks over time.
- Play Console **Android vitals** reports excessive wakeups and stuck partial wakelocks against your app.

### 11 · 📚 References
- Doze and App Standby: <https://developer.android.com/training/monitoring-device-state/doze-standby>
- App Standby Buckets: <https://developer.android.com/topic/performance/appstandby>
- Power-management resource limits (the quota table above): <https://developer.android.com/topic/performance/power/power-details>
- Background execution limits (API 26): <https://developer.android.com/about/versions/oreo/background>
- Android 15 behaviour changes: <https://developer.android.com/about/versions/15/behavior-changes-15>
- Android 16 behaviour changes: <https://developer.android.com/about/versions/16/behavior-changes-16>
- Wakelocks: <https://developer.android.com/develop/background-work/background-tasks/scheduling/wakelock>
- OEM behaviour catalogue (community): <https://dontkillmyapp.com/>

---
## Notifications

### 1 · In one line
A notification is the **user-visible contract** attached to background work — the mechanism by which the system lets you interrupt, and the user lets you keep running.

### 2 · The problem it solves
Background work that finishes silently is invisible; background work that shouts is spam. Before API 26 the *app* decided how loud every notification was, and the only user control was "block this app entirely". **Channels** moved that decision to the user at a per-category granularity: alarms loud, promotions silent, and the app cannot override it. `POST_NOTIFICATIONS` (API 33) made ordinary notification posting subject to a runtime permission, with specific exemptions such as the Task Manager disclosure for foreground services.

### 3 · Why it was designed this way
Two design choices drive everything else. First, **importance is a property of the channel, not of the notification** — because a user's decision must outlive an individual message and must not be re-negotiable by the app; consequently a channel's importance is immutable after creation from your code's side. Second, **tapping a notification must go where it says it goes** — the API 31 ban on notification *trampolines* (a `PendingIntent` into a `BroadcastReceiver`/`Service` that then starts an Activity) removes an unnecessary hop and prevents apps from using a user tap to run hidden background work before opening UI.

### 4 · 🏗️ How it works internally
`NotificationManager.notify()` is a binder call to `NotificationManagerService` in `system_server`. NMS resolves the channel, applies user settings, and hands accepted records to listeners and System UI. AOSP currently defaults to shedding rapid **updates** above 5 enqueues/second per package, but that value is configurable and is not a public API contract.

**Importance vs priority.**

| | Pre-26 | API 26+ |
|---|---|---|
| Set by | `NotificationCompat.Builder.setPriority()` on each notification | `NotificationChannel` importance, once, at creation |
| Values | `PRIORITY_MIN…PRIORITY_MAX` | `IMPORTANCE_NONE/MIN/LOW/DEFAULT/HIGH` |
| Who wins | The app | **The user** |

Set both channel importance and compat priority when supporting pre-26 devices. On API 26+ notification priority is ignored, and `NotificationCompat` does **not** create a missing channel for you.

- **Channel rules that surprise people:** after registration, app code cannot change a channel's importance or other alerting behavior; deleting and recreating a channel with the same ID does **not** reset the user's settings; `NotificationChannelGroup` only groups the settings UI, not the notifications.
- **`PendingIntent` mutability.** From API 31 you must pass exactly one of `FLAG_IMMUTABLE` or `FLAG_MUTABLE`; omitting both throws `IllegalArgumentException`. Default to `FLAG_IMMUTABLE` — a mutable `PendingIntent` handed to another app lets that app fill in the unset fields and act as you. `FLAG_MUTABLE` is needed only for genuine fill-in cases such as `RemoteInput` replies and bubbles.
- **Full-screen intents.** `setFullScreenIntent()` requires `USE_FULL_SCREEN_INTENT`, **added in API 29** as a normal permission. Android 14 narrowed eligibility: for apps installed on 14+, the permission is granted by default only to apps whose function is calling or alarms; everyone else must send the user to `ACTION_MANAGE_APP_USE_FULL_SCREEN_INTENT` and check `NotificationManager.canUseFullScreenIntent()`. Without it the notification degrades to a heads-up, which is a UX change, not a crash.
- **Foreground-service notifications** are ordinary notifications with extra rules: one must be supplied for the life of the service, it should use a channel of at least `IMPORTANCE_LOW`, and on Android 14+ the user can dismiss most ongoing notifications without stopping the service.
- **Android 16** adds `Notification.ProgressStyle` and Live Updates — a first-class, system-styled representation of ongoing user-initiated progress (delivery, rideshare, navigation) that can be promoted to more prominent surfaces. It is the right home for the "long user-visible operation" case that previously abused custom layouts.

### 5 · Example
```kotlin
object Notifications {
    const val CHANNEL_SYNC = "sync"        // low importance, silent
    const val CHANNEL_ALERTS = "alerts"    // high importance, heads-up

    // Safe to call on every app start: creating an existing channel is a no-op
    // and never resets the user's choices.
    fun ensureChannels(context: Context) {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O) return
        val nm = context.getSystemService(NotificationManager::class.java)
        nm.createNotificationChannels(listOf(
            NotificationChannel(CHANNEL_SYNC, "Background sync", NotificationManager.IMPORTANCE_LOW)
                .apply { description = "Progress for uploads and syncs"; setShowBadge(false) },
            NotificationChannel(CHANNEL_ALERTS, "Alerts", NotificationManager.IMPORTANCE_HIGH),
        ))
    }

    fun progress(context: Context, done: Int, total: Int): Notification =
        NotificationCompat.Builder(context, CHANNEL_SYNC)
            .setSmallIcon(R.drawable.ic_sync)
            .setContentTitle(context.getString(R.string.syncing))
            .setProgress(total, done, /* indeterminate = */ total == 0)
            .setOngoing(true)
            .setPriority(NotificationCompat.PRIORITY_LOW)   // pre-26 fallback only
            .setContentIntent(
                PendingIntent.getActivity(
                    context, 0,
                    // ✅ Direct to the Activity: no BroadcastReceiver/Service hop.
                    //    Trampoline Activity launches are blocked from API 31.
                    Intent(context, SyncStatusActivity::class.java),
                    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
                )
            )
            .build()
}

// API 33+: posting is a runtime permission. Ask in context, not on first launch.
class SyncSettingsFragment : Fragment() {
    private val requestPost = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { reportCurrentNotificationState() }

    private fun enableSyncNotifications() {
        if (Build.VERSION.SDK_INT >= 33 &&
            ContextCompat.checkSelfPermission(requireContext(), Manifest.permission.POST_NOTIFICATIONS)
                != PackageManager.PERMISSION_GRANTED
        ) {
            requestPost.launch(Manifest.permission.POST_NOTIFICATIONS)
        } else {
            reportCurrentNotificationState()
        }
    }

    private fun reportCurrentNotificationState() {
        val context = requireContext()
        val runtimeGranted = Build.VERSION.SDK_INT < 33 ||
            ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) ==
                PackageManager.PERMISSION_GRANTED
        viewModel.onNotificationsAllowed(
            runtimeGranted && NotificationManagerCompat.from(context).areNotificationsEnabled()
        )
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`POST_NOTIFICATIONS` is denied by default for fresh installs on API 33+**. A foreground service still has a notice in Task Manager, but its notification is absent from the notification drawer when permission is denied.
- On API 32 and below the permission does not exist, but the user may still have blocked notifications; always check `NotificationManagerCompat.areNotificationsEnabled()`.
- **Rate limiting is silent.** Posting a progress notification per chunk can exceed the limit and simply stop updating. Throttle progress updates to a few per second at most.
- **Reusing a notification ID replaces the notification**; using a fresh ID per event floods the shade. Use a stable ID plus `setGroup()` and a summary notification.
- `FLAG_UPDATE_CURRENT` updates *extras* only if the `Intent` is `filterEquals`-equal to the existing one — action, data, type, package, component, categories. **Extras are not part of equality**, so "different" intents that differ only in extras collide. Use distinct request codes.
- **Trampolines fail confusingly**: from API 31 the Activity start is blocked and logged, so the notification appears to do nothing on tap.
- `setOngoing(true)` no longer guarantees undismissable on Android 14+.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`setPriority(PRIORITY_HIGH)` gives a heads-up on modern Android." | On API 26+ heads-up requires a channel with `IMPORTANCE_HIGH`. Priority is a pre-26 fallback. |
| "I can change a channel's importance after launch." | App code cannot change registered channel behavior. The user controls it; use a new channel ID only when the product category truly changed. |
| "Deleting and recreating a channel resets the user's settings." | The system remembers deleted channel IDs and restores the old settings. Use a new ID (and accept the UX debt). |
| "`FLAG_MUTABLE` is fine, it's just a flag." | A mutable `PendingIntent` is a capability handed to another process. Default to `FLAG_IMMUTABLE`. |
| "Full-screen intents were removed in Android 14." | `USE_FULL_SCREEN_INTENT` exists since **API 29**; Android 14 restricted *who is granted it by default*. Check `canUseFullScreenIntent()`. |
| "A notification trampoline is just an extra hop." | It is banned from API 31 — the Activity start is blocked outright. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Channels | User-level control; survives updates; no per-notification negotiation | Importance is effectively immutable; bad initial channel design is permanent |
| `POST_NOTIFICATIONS` | Users no longer carpet-bombed; opt-in is honest | A denial silently degrades FGS UX; needs an in-app rationale flow |
| `PendingIntent` | Deferred, cross-process, revocable execution token | Mutability and `filterEquals` collisions are classic security/logic bugs |
| Styles & grouping | Rich, native, accessible presentation for free | Custom layouts (`RemoteViews`) age badly across OEM themes |
| `ProgressStyle` (API 36) | System-styled Live Updates for ongoing user-initiated work | Newest API; needs a compat path for older devices |

### 9 · 🎯 When to use / avoid
| Use a notification when | Avoid when |
|---|---|
| A foreground service requires one (mandatory) | You just want the process kept alive 🔴 |
| The user started a long operation and left the app | Work is silent and deferrable — WorkManager needs no notification |
| The event is time-critical and user-addressed (message, alarm, call) | The event is a marketing prompt disguised as a system alert 🔴 |
| Progress is genuinely useful (upload, export, download) | You would post more than a few updates per second |
| A full-screen intent is the app's core function (alarm/calling) | Any other case — Android 14 will not grant it by default |

### 10 · 🔍 How to observe it
- `adb shell dumpsys notification --noredact` shows posted notifications, their channels, and importance as the system sees them.
- `adb shell cmd notification post -S bigtext -t 'title' tag 'text'` posts a test notification without app changes.
- Logcat `NotificationService` logs blocked trampolines and rate-limit drops.
- `NotificationManagerCompat.areNotificationsEnabled()` and `getNotificationChannel(id).importance` at runtime tell you the *effective* state — log them with your sync telemetry.

### 11 · 📚 References
- Notifications overview: <https://developer.android.com/develop/ui/views/notifications>
- Create and manage channels: <https://developer.android.com/develop/ui/views/notifications/channels>
- Notification runtime permission: <https://developer.android.com/develop/ui/views/notifications/notification-permission>
- Android 13 `POST_NOTIFICATIONS`: <https://developer.android.com/about/versions/13/changes/notification-permission>
- Time-sensitive notifications / full-screen intents: <https://developer.android.com/develop/ui/views/notifications/time-sensitive>
- Expanded layouts and styles: <https://developer.android.com/develop/ui/views/notifications/expanded>
- Grouped notifications: <https://developer.android.com/develop/ui/views/notifications/group>
- `PendingIntent`: <https://developer.android.com/reference/android/app/PendingIntent>
- Android 12 behaviour changes (trampoline ban): <https://developer.android.com/about/versions/12/behavior-changes-12>
- `Notification.ProgressStyle`: <https://developer.android.com/reference/android/app/Notification.ProgressStyle>
- Android 16 features (Live Updates): <https://developer.android.com/about/versions/16/features>

---
## FCM as a background trigger

### 1 · In one line
FCM is the standard Play-services mechanism for a server to wake a non-running app — and the correct use of that wake-up is to **enqueue work, not to do work**. (Full FCM coverage lives in [20 · Firebase & Play Services](20-firebase-and-play-services.md).)

### 2 · The problem it solves
Polling on a mobile device is a battery catastrophe: every poll wakes the radio, and N apps polling independently multiply that cost. FCM replaces per-app polling with **one shared, always-on socket** owned by Google Play services. Your app pays no keep-alive cost, and the platform gets a single choke point where it can apply Doze-aware delivery policy.

### 3 · Why it was designed this way
FCM distinguishes **notification messages** (the `notification` payload — Play services displays them itself when your app is backgrounded, and your code does not run at receipt time) from **data messages** (`data` only — delivered to `onMessageReceived` when delivery succeeds). This split exists so that the common case (show a message) costs zero app execution, while the case that needs logic (sync, decrypt, deduplicate) is explicit. Message **priority** is the second lever: `normal` messages are held during Doze; `high` priority can wake the device and is metered — abuse it and FCM downgrades your messages.

### 4 · 🏗️ How it works internally
Play services holds a persistent connection, receives the message, and dispatches it to your app's `FirebaseMessagingService` via an intent, starting your process if necessary.

| Payload | App in foreground | App backgrounded / not running |
|---|---|---|
| `notification` only | `onMessageReceived` | **Play services posts the notification; your code does not run** |
| `data` only | `onMessageReceived` | `onMessageReceived` (process started if needed) |
| both | `onMessageReceived` (full message) | Notification is posted **and** `data` is available in the launch intent's extras |

`onMessageReceived` runs on a **background thread** (not the main thread) with only a short processing window. Firebase documents enough time for immediate handling, not a stable 10- or 20-second contract; the process may be stopped afterward. Enqueue durable work and return.

**Doze interaction:** `normal`-priority messages are batched into maintenance windows. `high`-priority messages are delivered immediately and grant a brief network allowance, but the platform tracks how many high-priority messages actually result in user-visible outcomes. Marking everything `high` is the fastest way to have your delivery quality degraded.

**The handoff pattern** — the only pattern worth memorising:

```text
FCM message ──▶ onMessageReceived (short window, background thread)
                      │
                      ├─ validate + dedupe by message id
                      └─ WorkManager.enqueueUniqueWork(...)  ──▶ Worker runs with
                                                                  constraints, retries,
                                                                  and process-death durability
```

For genuinely urgent payloads, use **expedited work** (`setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)`), which runs as an expedited job where quota permits and silently degrades to normal work when it does not.

### 5 · Example
```kotlin
class AppMessagingService : FirebaseMessagingService() {

    // Runs on a background thread, with a short window. Do the minimum.
    override fun onMessageReceived(message: RemoteMessage) {
        when (message.data["type"]) {
            "sync" -> WorkManager.getInstance(this).enqueueUniqueWork(
                "fcm-sync",
                ExistingWorkPolicy.KEEP,          // coalesce a burst into one sync
                OneTimeWorkRequestBuilder<SyncWorker>()
                    .setInputData(workDataOf("messageId" to message.messageId))
                    .setConstraints(
                        Constraints.Builder()
                            .setRequiredNetworkType(NetworkType.CONNECTED)
                            .build()
                    )
                    .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
                    .build(),
            )
            else -> Notifications.showFrom(this, message)
        }
    }

    // Fires when the token rotates (reinstall, restore, data clear).
    // Not uploading it here is the single most common "push stopped working" bug.
    override fun onNewToken(token: String) {
        WorkManager.getInstance(this).enqueueUniqueWork(
            "upload-fcm-token",
            ExistingWorkPolicy.REPLACE,
            OneTimeWorkRequestBuilder<TokenUploadWorker>()
                .setInputData(workDataOf("token" to token))
                .build(),
        )
    }
}

// ❌ BROKEN: a long sync inside onMessageReceived. The process can be stopped
//    mid-flight; there is no retry, no constraint, and no durability.
// override fun onMessageReceived(m: RemoteMessage) = runBlocking { repository.fullSync() }
```

### 6 · ⚠️ Caveats & gotchas
- **A `notification` payload does not run your code** when the app is backgrounded — so any "sync on push" logic attached to it never executes. Use `data`-only messages for logic.
- **Delivery is best-effort.** FCM is not a transport with guarantees; design for missed and duplicated messages, and dedupe on `RemoteMessage.getMessageId()`.
- **`normal` priority + Doze = arbitrary delay.** If the payload is user-visible and time-critical, it must be `high`.
- **Token rotation is silent.** Handle `onNewToken` and re-upload; also re-upload on login and periodically, because a failed upload leaves you permanently unreachable.
- **Devices without Play services** (some regions, some OEMs, AOSP builds) never receive FCM at all — a periodic WorkManager sync is the fallback, not an optimisation.
- **Force-stopped apps receive nothing** until the user launches the app again.
- On API 33+, posting the resulting notification still requires `POST_NOTIFICATIONS`.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "FCM guarantees delivery." | It is best-effort, with TTL and collapse keys. Build for loss and duplication. |
| "`onMessageReceived` runs on the main thread." | It runs on a background thread — but with a short window, so it still must not block on real work. |
| "High priority means fast for everyone." | High priority is metered against user-visible outcomes; abuse degrades your app's delivery. |
| "Notification messages are just data messages with a UI." | With a `notification` payload and the app backgrounded, **your code never runs**. |
| "One FCM message equals one unit of work." | A burst of messages should coalesce; `ExistingWorkPolicy.KEEP` on a unique name does that for free. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Battery | One shared socket for the whole device | You depend on Play services being present |
| Latency | `high` priority pierces Doze | `normal` priority is deferred arbitrarily |
| Reach | Works from a cold, non-running app | Force-stopped and Play-less devices are unreachable |
| Cost | No infrastructure to run | Payload capped at 4 KB — send IDs, not documents |
| Correctness | Pairs cleanly with WorkManager | Doing work inline in `onMessageReceived` is fragile |

### 9 · 🎯 When to use / avoid
| Use FCM when | Avoid when |
|---|---|
| The server knows something the app must react to now | The app can poll on a schedule the user cannot perceive |
| You need to wake a non-running app | The app is already in the foreground — use your existing socket/stream |
| Data changed and the app should sync (data message → WorkManager) | You want to ship the data itself in the push 🔺 (4 KB cap, no durability) |
| A message must reach a device that is in Doze (`high` priority) | The payload is not user-visible — that is what `normal` priority is for |

### 10 · 🔍 How to observe it
- `adb logcat -s FirebaseMessaging` and `FA` show receipt and dispatch.
- Firebase console → Cloud Messaging reports send/receive/open funnels per campaign.
- Send a test message with the FCM HTTP v1 API and confirm the resulting `WorkRequest` appears in `adb shell dumpsys jobscheduler`.
- Force the failure mode: `adb shell dumpsys deviceidle force-idle`, then send a `normal`-priority message and watch it not arrive until you `unforce`.

### 11 · 📚 References
- Chapter 20 in this guide — the full FCM treatment: [20 · Firebase & Play Services](20-firebase-and-play-services.md)
- Receive messages on Android: <https://firebase.google.com/docs/cloud-messaging/android/receive>
- FCM Android client setup: <https://firebase.google.com/docs/cloud-messaging/android/client>
- HTTP v1 message payload reference: <https://firebase.google.com/docs/cloud-messaging/http-server-ref>
- Expedited work in WorkManager: <https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work>

---
## 🧩 Design patterns in play

The concurrency stack is not one pattern; it is a set of small, recognisable shapes. Treat the labels as a vocabulary for reasoning about the code, not as a claim that AOSP was written from a catalogue. For the pattern definitions themselves, cross-read the sibling guide: [Creational patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md), [Structural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md), [Behavioral patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

| Machinery | Pattern | Honesty | Participants | How the components are linked |
|---|---|---|---|---|
| `Handler` + `Looper` + `MessageQueue` | **Producer–Consumer** + **Event Loop** | ✅ | producers = any thread calling `sendMessage`; buffer = `MessageQueue`; consumer = the single `Looper.loop()` thread | Producers enqueue under the queue lock; one consumer dequeues forever. Confinement to a single consumer is what makes the UI thread safe without locks. |
| `Looper.loop()` blocking in `nativePollOnce` | **Reactor** | 🟡 *qualified analogy* | epoll fd set, native poll, dispatch to `Handler` | It is a demultiplexed event loop over epoll, which is Reactor-shaped. It is **not** the classic Reactor: there is no public handler-registration API for arbitrary fds (`addOnFileDescriptorEventListener` aside), and dispatch is by `Message.target`, not by event type. |
| `Message.obtain()` / `recycle()` / `sPool` | **[Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#object-pool)** | ✅ | pool = `sPool` linked list (max **50**); `obtain()` = acquire; `recycle()` = release | A textbook pool: fixed cap, reuse over allocation, and a use-after-release check ("already in use"). It reduces GC pressure; it does not prevent GC. |
| `Handler.post(Runnable)` / `Message.callback` | **[Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command)** | ✅ | `Runnable` = command; queue = command store; `dispatchMessage` = invoker | The action is reified, stored, moved across threads, delayed, and cancelled (`removeCallbacks`) independently of its sender. |
| `WorkRequest` / `Worker` | **[Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command)** | ✅ | request = serialised command; Room = command store; `Processor` = invoker | The request outlives the process because the command is data in a database, not a closure in memory. |
| `Worker.doWork()` / `CoroutineWorker.doWork()` | **[Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method)** | ✅ | framework algorithm (constraints → run → interpret `Result` → back off) + your one overridden step | You never call `doWork()`; WorkManager owns the skeleton and calls down into the single variable step. `ListenableWorker` is the abstract base. |
| `BackoffPolicy` (`LINEAR` / `EXPONENTIAL`) | **[Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy)** | ✅ | policy enum + the scheduler that applies it | Retry timing is an interchangeable policy selected per request; the retry mechanism itself is unchanged. |
| `ThreadPoolExecutor` (`BlockingQueue`, `ThreadFactory`, `RejectedExecutionHandler`) | **Strategy** ×3 | ✅ | queue strategy, thread-creation strategy, saturation strategy | Three orthogonal policies are injected into one fixed algorithm. `AbortPolicy`/`CallerRunsPolicy`/`DiscardPolicy` are the canonical strategy family. |
| `Executor` interface itself | **[Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command)** + decoupling seam | ✅ | `execute(Runnable)` | Submission is separated from execution policy — the entire reason `Executor` exists as a one-method interface. |
| `WorkManager` facade over `GreedyScheduler` / `SystemJobScheduler` | **[Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade)** + **Strategy** | ✅ | `WorkManagerImpl` facade; `Scheduler` implementations chosen by API level and constraints | One API hides `JobScheduler`, in-process execution, and legacy paths; the concrete scheduler is a runtime strategy. |
| `WorkerFactory` / `DelegatingWorkerFactory` / `HiltWorkerFactory` | **[Factory Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#factory-method)** | ✅ | `createWorker(appContext, className, params)` | Instantiation is deferred to a replaceable factory, which is exactly how DI gets into a class the framework constructs by reflection. |
| `Constraints.Builder`, `NotificationCompat.Builder`, `JobInfo.Builder`, `OneTimeWorkRequest.Builder` | **[Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder)** | ✅ | builder + immutable product | Many optional parameters, validation at `build()`, immutable result — the case Builder exists for. |
| `MessageQueue.IdleHandler` | **[Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer)** | 🟡 | `mIdleHandlers` list + `queueIdle()` callback | Registration/notification is Observer-shaped, but the "event" is the absence of events, and returning `false` unregisters — a subject that removes its own observers. |
| `WorkManager.getWorkInfoByIdLiveData` / `Flow` | **Observer** | ✅ | Room-backed observable + collectors | State changes are pushed to registered observers; the subject is a database table. |
| `PendingIntent` | **Command** (+ capability token) | 🟡 | intent + target + flags, held by another process | It is a reified, deferred, revocable action — Command-shaped. It is also a security capability, which no GoF pattern models. |
| `Choreographer` callback queues | **Observer** + **Chain of ordered phases** | 🟡 | per-phase callback lists, run in a fixed order per vsync | Registration is Observer-like, but delivery is a strictly ordered pipeline rather than an unordered broadcast. |

> ⚠️ **Naming trap.** `android.os.Handler` has nothing to do with the *Handler* role in [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility). A `Handler` does not forward unhandled messages to a successor; `Message.target` names exactly one recipient. The only chain-shaped thing here is `Handler.Callback` returning `false` to fall through to `handleMessage()` — one link, not a chain.

```mermaid
flowchart LR
    subgraph EventLoop["In-Process Event Loop"]
        Looper["Looper<br/>mQueue, mThread<br/>prepare / loop / quitSafely"]
        MessageQueue["MessageQueue<br/>mMessages, mBlocked<br/>next / enqueueMessage / postSyncBarrier"]
        Message["Message<br/>target, callback, when, next<br/>obtain / recycle"]
        Handler["Handler<br/>mLooper, mCallback<br/>post / sendMessageAtTime / dispatchMessage"]
        IdleHandler["IdleHandler (interface)<br/>queueIdle"]
        Choreographer["Choreographer<br/>postCallback / postFrameCallback"]
    end
    subgraph ThreadPools["Executors & Worker Hierarchy"]
        Executor["Executor (interface)<br/>execute"]
        ThreadPoolExecutor["ThreadPoolExecutor<br/>queue, factory, handler"]
        WorkManager["WorkManager<br/>enqueue / getWorkInfoByIdFlow"]
        Scheduler["Scheduler (interface)<br/>schedule"]
        ListenableWorker["ListenableWorker<br/>startWork"]
        Worker["Worker<br/>doWork"]
    end

    Looper -->|owns| MessageQueue
    MessageQueue -->|singly-linked by when| Message
    Message -->|target| Handler
    Handler -->|bound at construction| Looper
    MessageQueue -->|notifies when empty| IdleHandler
    Choreographer -->|async messages + sync barrier| Handler
    Executor -->|implemented by| ThreadPoolExecutor
    WorkManager -->|delegates| Scheduler
    ListenableWorker -->|extended by| Worker
    Worker -.->|runs on| Executor
```

🧠 **Structural insight:** every durable mechanism in this chapter is the same idea at a different scale — **reify the work as data, put it in an ordered store, and let an owner drain it**. `Handler` stores a `Message` in a heap queue drained by one `Looper`; WorkManager stores a `WorkSpec` in an app database; `JobScheduler` stores a `JobInfo` in `system_server`. Location determines lifetime: messages die with the process, both schedulers outlive the app process, WorkManager rebuilds after reboot, and a direct platform job crosses reboot only with `setPersisted(true)`.

---
## 🎤 Senior-level questions

| Question | Senior answer |
|---|---|
| **Why was the main thread designed as a `Looper` loop rather than a thread that returns after each event?** | UI state is a large mutable object graph. Making it thread-safe would need locks on every field, with deadlock and priority-inversion risk on the one thread that must never stall. A single long-lived consumer thread gives *thread confinement*: no locks, no torn reads, deterministic ordering. The loop never returns because returning would end the app's ability to receive input — `ActivityThread.main()` ends with `Looper.loop()` and only unwinds at process death. |
| **Why is `MessageQueue` a time-sorted singly-linked list instead of a ring buffer or priority heap?** | Dispatch is an O(1) head removal, insertion preserves timestamp/FIFO ordering with no separate node structure, and framework queues are expected to stay short. A ring buffer does not naturally encode "deliver at time T"; a heap improves asymptotic insertion but complicates stable ordering, arbitrary `removeMessages` scans, and the barrier scan for the first eligible async message. The implementation deliberately favors a tiny simple structure over large-queue asymptotics. |
| **How do sync barriers and async messages actually work, and who uses them?** | `MessageQueue.postSyncBarrier()` inserts a message with a **null `target`**. When `next()` reaches it, it stops considering synchronous messages and scans forward for the first message with `isAsynchronous() == true`. `ViewRootImpl` posts a barrier when it schedules a traversal, and `Choreographer` posts its scheduling messages as async — so frame work can run ahead of ordinary posts. The barrier is removed by token in `removeSyncBarrier()`. Public opt-ins are `Handler.createAsync(looper)` and `Message.setAsynchronous(true)`; they bypass barriers, not ordinary timestamp ordering, and indiscriminate use can interfere with frame ordering. |
| **`Handler.postDelayed(r, 60_000)` in a `Fragment`. What exactly leaks, and for how long?** | The `Message` stays in the main queue for at least 60 seconds of **uptime** (longer in wall time across deep sleep). `Message.target` → your `Handler` → (if non-static/lambda-capturing) the `Fragment` → its `View` hierarchy → the `Activity` `Context` → every bitmap in it. The chain is rooted in static `Looper.sMainLooper`, so the graph remains reachable after `onDestroyView()`. Fix: remove callbacks there, or use a non-inner handler with a `WeakReference`, or `viewLifecycleOwner.lifecycleScope`, which cancels automatically. |
| **Why did `AsyncTask` fail badly enough to be deprecated?** | It encouraged non-static inner tasks that retained an `Activity`, silently swapped between parallel execution on early releases and serial execution from Honeycomb, lost a meaningful delivery owner across configuration change, and its process-wide serial executor became a bottleneck shared by unrelated callers. The lesson is not "callbacks are bad" — it is that an execution API must have a *lifecycle owner*, and `AsyncTask` had none. |
| **When does a `ThreadPoolExecutor` with `corePoolSize=2, maximumPoolSize=32` ever create the 3rd thread?** | Only if the queue rejects the offer. `execute()` is: below core → new thread; else `queue.offer()` → if it succeeds, done; only if the offer **fails** does it grow toward max; only if that fails does the `RejectedExecutionHandler` run. With `LinkedBlockingQueue()` (unbounded) the offer never fails, so the pool stays at 2 forever and `maximumPoolSize` is dead configuration. If you want elasticity you need a bounded queue or a `SynchronousQueue`. |
| **Why is `Executors.newCachedThreadPool()` dangerous in an app?** | It is `corePoolSize=0, maximumPoolSize=Integer.MAX_VALUE, SynchronousQueue`. Every submission that cannot hand off immediately creates a thread. A burst of 2,000 tasks tries to create 2,000 threads, each reserving stack; you get `OutOfMemoryError: pthread_create failed` — an OOM that has nothing to do with heap size, which is why it survives heap tuning and confuses people. |
| **`Data` bigger than 10 KB — what happens and what do you do?** | `Data.MAX_DATA_BYTES` is **10,240 serialized bytes**; exceeding it throws `IllegalStateException` at build time, not at run time. The fix is architectural: `Data` is a *reference*, not a payload. Write the blob to a file or Room, pass the id/URI, and let the worker load it — which also makes the work correct across retries, because the payload cannot go stale inside a queued request. |
| **Production: "WorkManager never runs on some devices." Diagnose it.** | Order of checks: (1) restricted bucket or force-stop — `am get-standby-bucket`; (2) unsatisfied constraint — inspect `dumpsys jobscheduler`; (3) OEM job clearing after swipe-away; (4) custom-init mismatch — removing `WorkManagerInitializer` without `Configuration.Provider` leaves WorkManager uninitialized, while retaining the initializer makes the default factory win before Hilt; (5) a stable unique name with `KEEP` still points at an `ENQUEUED`/`BLOCKED` chain. Log `WorkInfo` transitions; guessing is not diagnosis. |
| **Production: after adding a feature, jank appears on a screen that did not change. Thread count doubled. Explain.** | A new library created its own pool (or you used `newCachedThreadPool`) and those threads are `THREAD_PRIORITY_DEFAULT`, i.e. the same nice value as the UI thread. The kernel now schedules them against the UI thread, so the frame callback loses CPU under load. Confirm with Perfetto and `adb shell ps -T`. Fix: have the `ThreadFactory` wrap each worker so `Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)` runs **inside the new thread**, and cap parallelism rather than adding another pool. |
| **`THREAD_PRIORITY_BACKGROUND` — what does it actually guarantee?** | Nothing in percentage terms. It sets Linux nice **+10** and places the thread in Android's background scheduling group/cgroup with reduced weight. Under contention it receives a smaller share; on an idle device it can still run at full speed. It is relative scheduling policy, not a quota, and it cannot prevent priority inversion through a lock. |
| **`SCHEDULE_EXACT_ALARM` vs `USE_EXACT_ALARM` — which do you ship?** | `USE_EXACT_ALARM` (API 33) is a *normal* permission granted at install with no user flow — but Google Play restricts it to apps whose core function is an alarm clock, timer, or calendar. Everything else uses `SCHEDULE_EXACT_ALARM` (API 31), a *special access* permission that is user-revocable and, on fresh Android 14 installs targeting API 33+, **denied by default**. So: check `AlarmManager.canScheduleExactAlarms()` every time, listen for `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`, and have an inexact fallback. If you find yourself wanting exact alarms for sync, you want WorkManager. |
| **Production: a service crashes with `ForegroundServiceDidNotStartInTimeException` only on slow devices.** | You called `startForegroundService()` and then did work — a DI graph build, a disk read, a database open — before `startForeground()`. The 5-second budget is wall-clock from the *start call*, and on a cold start with a contended disk you miss it. The exception is a `RemoteServiceException` delivered by the system, so wrapping your call in `try/catch` does nothing. Fix: promote before any blocking or expensive work on every start path, using an already-created channel and a cheap placeholder notification; enrich it afterwards. This differs from `ForegroundServiceStartNotAllowedException`, where the start or promotion is refused outright. |
| **Why does `Message.obtain()` exist if the JVM has a generational GC?** | It predates a good Android GC and still matters at the tail: high message rates add young-generation pressure on the rendering thread. The pool caps at **50** — it is a burst absorber, not a memory-management scheme. It reduces allocation; it does not prevent GC. There are two distinct guards: `recycle()` on an in-use message immediately throws `"This message cannot be recycled because it is still in use."`; trying to enqueue an already-in-use message throws `"<msg> This message is already in use."`. |
| **Two apps, same requirement: "upload the user's photo when they tap Share." One uses a foreground service, one uses WorkManager. Who is right?** | Both, for different products. If the user stays and watches progress, an FGS is honest and immediate. If the upload must survive leaving, process death, and reboot, WorkManager with a network constraint and unique work is correct. A long-running Worker can call `setForeground()` for visibility, but that uses WorkManager's `SystemForegroundService` and remains subject to the same API 35 `dataSync` quota and `onTimeout()` behavior. |
| **How do `Dispatchers.Main` and `Main.immediate` relate to the `Handler` machinery?** | Android's `Dispatchers.Main` is a `HandlerContext` backed by an async main-Looper Handler; dispatch posts a `Runnable` message. `Main.immediate` can run inline when already on that Looper. A switch to plain `Main` generally queues when the current dispatcher differs (for example from `Main.immediate`), but `withContext` can avoid dispatch when the target context is already identical. Do not treat every `withContext(Main)` as a guaranteed hop. |

---
## ✅ Best practices checklist

- [ ] 🔴 **Hard rule:** Never block the main thread — no disk, network, `Thread.sleep`, `runBlocking`, or synchronous IPC in a `Handler` callback, lifecycle method, or `Service` callback. Verify with `StrictMode` `penaltyDeath()` in debug builds.
- [ ] 🔴 **Hard rule:** Every `Handler.postDelayed` / `sendMessageDelayed` tied to a UI lifetime must have a matching `removeCallbacksAndMessages(null)` in `onDestroyView`/`onDestroy`. If you cannot name the removal site, use a lifecycle-scoped coroutine instead.
- [ ] 🔴 **Hard rule:** Never use a non-static inner `Handler` class in an `Activity`, `Fragment`, or `View`. Use `Handler(Looper.getMainLooper())` with a static/`object` subclass plus a `WeakReference`, or a coroutine.
- [ ] 🔴 **Hard rule:** Never call the no-arg `Handler()` constructor — it is deprecated and picks up whatever `Looper` the constructing thread happens to have, which is `null` on a plain background thread. Always pass an explicit `Looper`.
- [ ] 🔴 **Hard rule:** Call `HandlerThread.quitSafely()` when its owner is destroyed; an un-quit `HandlerThread` keeps a thread and its queue alive for the life of the process.
- [ ] 🔴 **Hard rule:** Never touch a `Message` after sending it, and never recycle a dispatched message yourself. `recycle()` on an in-use message fails immediately; enqueueing an already-in-use message is the separate `"This message is already in use"` failure.
- [ ] 🔴 **Hard rule:** Give every custom `ThreadPoolExecutor` a **bounded** queue, an explicit `RejectedExecutionHandler`, and a named `ThreadFactory` that wraps the worker so `Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)` runs inside the new thread.
- [ ] 🔴 **Hard rule:** Never use `Executors.newCachedThreadPool()` for user-driven or network work — an unbounded max pool size turns a burst into `OutOfMemoryError: pthread_create failed`.
- [ ] 🔴 **Hard rule:** Every `Worker`/`CoroutineWorker` must be **idempotent**. It will run again after `Result.retry()`, after process death, and after reboot. Guard with a server-side idempotency key or a local "already applied" record.
- [ ] 🔴 **Hard rule:** Pass identifiers through `Data`, never payloads. `Data.MAX_DATA_BYTES` is 10,240 serialized bytes and overflow throws `IllegalStateException` at build time.
- [ ] 🔴 **Hard rule:** Use `enqueueUniqueWork`/`enqueueUniquePeriodicWork` with a stable name for anything that must not run twice concurrently, and choose the policy deliberately (`KEEP` to coalesce, `REPLACE`/`UPDATE` when inputs changed, `APPEND_OR_REPLACE` for ordered pipelines).
- [ ] 🔴 **Hard rule:** If you supply a custom `WorkerFactory` (Hilt or otherwise), remove `androidx.work.WorkManagerInitializer` from `androidx.startup.InitializationProvider` **and** implement `Configuration.Provider`. Keeping the initializer makes the default factory win; removing it without a provider leaves WorkManager unconfigured.
- [ ] 🔴 **Hard rule:** Call `startForeground()` before blocking or expensive work on every `onStartCommand()` path, including a `null` restart intent. The 5 s budget is wall-clock from `startForegroundService()`, and missing it is a system-delivered crash you cannot catch at the promotion call.
- [ ] 🔴 **Hard rule:** Catch `ForegroundServiceStartNotAllowedException` at every `startForegroundService()` call site (API 31+) and degrade to WorkManager rather than crashing.
- [ ] 🔴 **Hard rule:** On API 35+, implement `Service.onTimeout(startId, fgsType)` for `dataSync` and `mediaProcessing` services and `stopSelf()` inside it. Not stopping is a crash at the 6 h / 24 h limit.
- [ ] 🔴 **Hard rule:** Before any PendingIntent-based exact API on API 31+ (`setExact*` or `setAlarmClock`), confirm `canScheduleExactAlarms()`. Handle the grant broadcast `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`; access is revocable and is denied by default for fresh Android 14 installs targeting API 33+.
- [ ] 🔴 **Hard rule:** Reschedule alarms from a `BOOT_COMPLETED` receiver — the alarm table does not survive reboot. Persist the schedule somewhere you can replay it from.
- [ ] 🔴 **Hard rule:** Specify `FLAG_IMMUTABLE` or `FLAG_MUTABLE` on every `PendingIntent` (mandatory API 31+), defaulting to `FLAG_IMMUTABLE`. Use distinct request codes when intents differ only in extras — `filterEquals` ignores extras.
- [ ] 🔴 **Hard rule:** Create notification channels before posting, and request `POST_NOTIFICATIONS` on API 33+ before relying on any notification — including a foreground service's.
- [ ] 🔴 **Hard rule:** Never route a notification tap through a `BroadcastReceiver` or `Service` that then starts an `Activity`. Trampolines are blocked from API 31; point the `PendingIntent` at the `Activity`.
- [ ] 🔴 **Hard rule:** Do the real work of an FCM message in a `Worker`, not in `onMessageReceived`. The execution window is short and the process can be stopped mid-flight.
- [ ] 🟠 **Judgement call:** Prefer coroutines over raw `Thread`/`Executor` in new code; drop to an `Executor` only for interop, for a genuinely dedicated single-threaded pipeline, or when a library requires one.
- [ ] 🟠 **Judgement call:** Prefer `Choreographer.postFrameCallback` over `Handler.postDelayed(16)` for anything that must align with a frame — the display is not always 60 Hz.
- [ ] 🟠 **Judgement call:** Use `Dispatchers.Main.immediate` where an extra message hop would cost a frame (state emission into UI), and plain `Dispatchers.Main` where ordering after the current message is what you want.
- [ ] 🟠 **Judgement call:** Set only constraints the work genuinely requires (`NetworkType`, charging, battery/storage state). Invented constraints delay work; omitted real constraints waste retries and quota.
- [ ] 🟠 **Judgement call:** Return `Result.retry()` only for transient failures (5xx, timeouts, IO). Returning it for a 4xx or a parse error burns the backoff schedule (default exponential, 30 s initial, 10 s minimum) and the standby-bucket quota forever.
- [ ] 🟠 **Judgement call:** Read `UsageStatsManager.appStandbyBucket` when scheduling periodic work and pick a realistic interval instead of always asking for the 15-minute minimum.
- [ ] 🟠 **Judgement call:** Reach for `JobScheduler` directly only when you need a platform `JobInfo` knob WorkManager has not exposed. `setPersisted(true)` can survive reboot, but you give up WorkManager's persisted attempt graph, chaining, and `WorkManagerTestInitHelper`.
- [ ] 🟠 **Judgement call:** Test background paths under adverse conditions in a manual pass before release: `dumpsys deviceidle force-idle`, `am set-standby-bucket <pkg> rare`, swipe-away on an OEM device, and airplane mode during a retry.
- [ ] 🟠 **Judgement call:** Instrument work outcomes (`WorkInfo` state transitions, attempt counts, `stopReason`) into your analytics. Background work that fails silently on 3% of devices is invisible without it.

---

**Previous:** [← 12 · Networking, Serialization & Images](12-networking-serialization-images.md) · **Index:** [README](README.md) · **Next:** [14 · Performance, Memory & Leaks →](14-performance-and-memory.md)