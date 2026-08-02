# 13 · Concurrency, Background Work & Platform Limits

> Android concurrency is not just “use a background thread”; it is a negotiation with the UI frame deadline, process death, battery policy, and schedulers.

**In this chapter:** [Threads on Android](#threads-on-android) · [Handler / Looper / MessageQueue](#handler--looper--messagequeue) · [Choreographer and frame scheduling](#choreographer-and-frame-scheduling) · [Executor / ExecutorService](#executor--executorservice) · [Java Memory Model on Android](#java-memory-model-on-android) · [WorkManager](#workmanager) · [JobScheduler](#jobscheduler) · [AlarmManager](#alarmmanager) · [Services & foreground services](#services--foreground-services) · [Power management & background limits](#power-management--background-limits) · [Notifications](#notifications) · [FCM as a background trigger](#fcm-as-a-background-trigger)

---

```mermaid
flowchart LR
UI[UI event]-->H[Handler]-->MQ[MessageQueue sorted by uptime]-->Poll[nativePollOnce epoll]-->Loop[Looper.loop dispatch]-->App[Runnable/handleMessage]
WM[WorkManager Room DB]-->Scheduler[JobScheduler/Alarm bridge]-->Worker[Worker executor]
```

```mermaid
sequenceDiagram
participant V as Vsync
participant C as Choreographer
participant I as Input
participant A as Animation
participant IA as InsetsAnimation
participant T as Traversal
participant R as RenderThread/GPU
V->>C: vsync
C->>I: CALLBACK_INPUT
C->>A: CALLBACK_ANIMATION
C->>IA: INSETS_ANIMATION
C->>T: CALLBACK_TRAVERSAL
T->>R: submit frame
```

---

## Threads on Android

**In one line:** A `Thread` is a real Linux-scheduled resource with stack, priority, and battery cost.

### The problem it solves
Android background work used to be a maze of raw threads, services, alarms, receivers, and API-level behavior. This topic explains the exact failure it prevents: blocked UI, lost work, battery drain, leaks, quota denial, or misleading timing.

### Why it was designed this way
The design is driven by the five forces from chapter 00: memory pressure, frame deadline, process lifecycle, security sandbox, and fragmentation. Android prefers explicit ownership, batching, user visibility, and durable state over invisible unlimited execution.

### 🏗️ How it works internally
- Thread stack reservation is commonly around 1 MB
- kernel scheduling and context switches are not free
- unbounded thread creation kills memory and responsiveness
- `Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)` applies Linux nice +10 and moves the thread into a reduced-weight background cgroup; under CPU contention background threads yield to foreground, but the "5–10% CPU" figure is an approximate relative weight under contention, not a guaranteed percentage
- daemon threads do not create reliable Android shutdown semantics

### Example
```kotlin
// Wrong: unowned work outlives the screen and may touch UI from a worker.
fun wrong(activity: Activity) { Thread { activity.title = "done" }.start() }

// Right: name the owner, dispatch to the right Looper/scheduler, and make cancellation visible.
class SafeOwner(private val scope: CoroutineScope) {
    fun refresh() = scope.launch {
        trace("refresh") { /* suspend work; update UI on Main */ }
    }
}
```

### ⚠️ Caveats & gotchas
- Debug builds lie about performance, R8, profiles, and logging overhead.
- Doze, standby buckets, thermal throttling, and OEM battery managers can delay correct code.
- Target-SDK changes alter foreground-service, alarm, notification, and job behavior.

### 🧠 Misconceptions
- “Background thread means background work is safe.” Actually work also needs lifecycle, quota, cancellation, and observation.
- “The platform promised exact time.” Only exact-alarm APIs make that narrow promise, and they are permission/policy gated.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Platform-aware scheduling and ordering | More rules than desktop/server Java |
| Observable with Perfetto, dumpsys, Vitals | OEM and power policy still matter |
| Avoids leaks and ANRs when used correctly | Misuse is often worse than no abstraction |

### 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Use when the API contract exactly matches the work | Avoid for short UI-only work; use lifecycle coroutines |
| Use when you can test process death, Doze, and reboot | Avoid exact timing with WorkManager |
| Use when the user can understand visible work | Avoid hidden foreground services |

### 🔍 How to observe it
- Perfetto main-thread, Binder, CPU, and frame tracks.
- `adb shell dumpsys jobscheduler`, `dumpsys alarm`, `dumpsys deviceidle`, `am set-standby-bucket`.
- Android Studio Background Task Inspector, Logcat, Play Vitals, and WorkManager test helpers.

📚 **References**
<https://developer.android.com/develop/background-work> · <https://developer.android.com/reference/android/os/Looper> · <https://developer.android.com/topic/libraries/architecture/workmanager> · <https://developer.android.com/develop/background-work/services/fgs/timeout>

---

## Handler / Looper / MessageQueue

**In one line:** Android UI work is a per-thread message loop instead of shared-state locking.

### 🏗️ How it works internally
- Looper.prepare stores a Looper in ThreadLocal and prepare twice throws
- `Looper.loop()` dispatches until `MessageQueue.next()` returns null; the main Looper's queue cannot be quit (quit/quitSafely throw on main)
- myLooper and getMainLooper expose current/main loopers
- MessageQueue is a singly-linked list sorted by uptime `when`, not FIFO
- next blocks in nativePollOnce on epoll/eventfd
- enqueueMessage inserts by timestamp and may nativeWake
- sync barriers and async messages let Choreographer/ViewRootImpl frame work jump the queue
- `Message.obtain()` uses `sPool` (exact cap: 50 entries) to reduce GC pressure by reusing `Message` objects; recycling reduces allocation but does not eliminate GC entirely
- reusing an in-use Message crashes
- Handler binds to Looper and supports post, postDelayed, postAtFrontOfQueue, sendMessage, sendMessageAtTime, handleMessage, Runnable callbacks, removeCallbacksAndMessages
- non-static inner Handler plus delayed message leaks Activity
- fixes are static WeakReference, lifecycle cancellation, or coroutines
- HandlerThread, Handler(Looper.getMainLooper), deprecated no-arg Handler, createAsync, IdleHandler, ANR from blocked Looper, Dispatchers.Main and Main.immediate are essential



### 🔬 Trace: `handler.postDelayed(r, 100)` step by step

Call site:
```kotlin
val handler = Handler(Looper.getMainLooper())
val r = Runnable { updateBadge() }
handler.postDelayed(r, 100)
```

**1. `Handler.postDelayed(r, 100)`**
`Handler.postDelayed` calls `sendMessageDelayed` → `sendMessageAtTime(msg, SystemClock.uptimeMillis() + 100)`. Internally it wraps the Runnable in a `Message` obtained from the pool (`Message.obtain()`), sets `msg.callback = r`, `msg.target = this` (the Handler), and `msg.when = uptimeMillis + 100`.

**2. `MessageQueue.enqueueMessage`**
`enqueueMessage` acquires the queue lock and inserts the new node into the singly-linked list sorted by `when` (O(n) walk). `nativeWake(mPtr)` is conditional, not unconditional: it is called only when the queue is currently blocked (`mBlocked == true`) AND the new message becomes the new earliest-due head. If there is an active sync barrier, an async insertion wakes only if the new message is the earliest eligible async message; adding a synchronous message behind the barrier does not wake the poller.

**3. `nativePollOnce` — the Looper thread sleeps here**
`Looper.loop()` calls `MessageQueue.next()`, which calls native `nativePollOnce(mPtr, timeoutMs)`. That blocks the main thread on `epoll_wait(efd, …)` with a timeout derived from the head message's `when`. When either the timeout fires or `nativeWake` is called, the kernel wakes the thread.

**4. Dispatch**
`MessageQueue.next()` returns the head `Message`. `Looper.loop()` calls `msg.target.dispatchMessage(msg)`. Because `msg.callback != null`, dispatch runs `msg.callback.run()` directly (the Runnable path), bypassing `Handler.handleMessage`.

**5. Recycle**
After dispatch, `msg.recycleUnchecked()` clears all fields and pushes the Message back onto the `sPool` object pool (max pool size: 50).

**Where a sync barrier lets a frame callback jump ahead**

When `ViewRootImpl` schedules a traversal, it posts a *sync barrier* to the `MessageQueue`:
```kotlin
// Simplified equivalent of what ViewRootImpl does internally:
val barrierToken = messageQueue.postSyncBarrier()
```
A sync barrier is a `Message` with `target == null`. While a barrier is at the head of the queue, `MessageQueue.next()` skips ALL synchronous messages and only dispatches *async* messages (`msg.isAsynchronous() == true`). Choreographer's `postFrameCallback` calls `Handler.createAsync()` which marks messages async, so frame callbacks pass through the barrier. Your `postDelayed` Runnable is a synchronous message and stays queued until the barrier is removed with `removeSyncBarrier(barrierToken)` after the frame is committed. This is why a long frame can delay your timer callback by several milliseconds even when the delay has long since elapsed.

```
Timeline (main thread):
  t=0 ms  — frame scheduled; sync barrier posted
  t=0 ms  — postDelayed(r, 100) enqueued (synchronous msg, when=100 ms)
  t=16 ms — frame callback dispatched (async, bypasses barrier) ✓
  t=16 ms — barrier removed; sync queue unblocked
  t=100 ms — nativePollOnce times out; r is now eligible to run
  t=100 ms — r dispatched via msg.callback.run()
```
If the frame takes 50 ms (jank), `r` is blocked until t=50 ms even though it was eligible at t=100 ms only by the timeout, not by the barrier — barrier removal happens at frame commit regardless. The key insight: the barrier only delays sync messages during the active frame interval; once the frame commits, sync messages resume in `when`-order.

---

### Handler memory leak: broken → fixed

**Broken — non-static inner Handler captures Activity via outer `this`**
```kotlin
// BROKEN: the anonymous Handler is a non-static inner class.
// It holds an implicit reference to the enclosing Activity.
class ScreenActivity : AppCompatActivity() {
    private val handler = object : Handler(Looper.getMainLooper()) {
        override fun handleMessage(msg: Message) {
            // After a 10-second rotation the Activity is destroyed,
            // but this handler still holds `this@ScreenActivity`.
            updateTitle("done")
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler.sendEmptyMessageDelayed(0, 10_000)
    }
}
```

**Exact retention chain (as LeakCanary labels it):**
```
GC root: main thread
  └─ Thread
       └─ Looper.sMainLooper
            └─ Looper#mQueue (MessageQueue)
                 └─ MessageQueue#mMessages (Message linked-list head)
                      └─ Message#target  ← the anonymous Handler instance
                           └─ ScreenActivity$handler$1  (inner class)
                                └─ implicit outer reference  ← ScreenActivity  ✗ LEAKING
```
The `Message` lives in the `MessageQueue` for 10 seconds. The Handler keeps the Activity strongly reachable for that duration even after the user rotated the device and Android destroyed the instance.

**Fixed — lifecycle cancellation (preferred)**
```kotlin
class ScreenActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    private val updateRunnable = Runnable { updateTitle("done") }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler.postDelayed(updateRunnable, 10_000)
    }

    override fun onDestroy() {
        // Dequeues the Message; recycles it; breaks the reference chain.
        handler.removeCallbacks(updateRunnable)
        super.onDestroy()
    }
}
```
`removeCallbacks` finds all messages whose `callback == updateRunnable`, unlinks them from the `MessageQueue` linked list, and calls `msg.recycleUnchecked()`. The retention chain is severed at `MessageQueue → Message`.

**Alternative — static class + WeakReference (older pattern)**
```kotlin
class ScreenActivity : AppCompatActivity() {
    private lateinit var handler: UpdateHandler

    private class UpdateHandler(activity: ScreenActivity) : Handler(Looper.getMainLooper()) {
        private val ref = WeakReference(activity)
        override fun handleMessage(msg: Message) {
            ref.get()?.updateTitle("done")  // no-op if Activity was GC'd
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handler = UpdateHandler(this)
        handler.sendEmptyMessageDelayed(0, 10_000)
    }
}
```
The `WeakReference` breaks the strong path from Handler to Activity, so the Activity is eligible for GC after `onDestroy`. The Message still lives in the queue; `updateTitle` simply does not execute if the Activity is collected. Prefer lifecycle cancellation to also reclaim the queue slot.

---

## Choreographer and frame scheduling

**In one line:** `Choreographer` converts vsync into ordered input, animation, traversal, and commit callbacks.

### 🏗️ How it works internally
- postFrameCallback receives vsync time
- Callback phases in order: `CALLBACK_INPUT` → `CALLBACK_ANIMATION` → `CALLBACK_INSETS_ANIMATION` → `CALLBACK_TRAVERSAL` → `CALLBACK_COMMIT`
- ViewRootImpl schedules traversal
- async messages and sync barriers prioritize frame work
- 60/90/120 Hz budgets are about 16.6/11.1/8.3 ms

---

## Executor / ExecutorService

**In one line:** Executors are queue and thread policies; the queue often matters more than maxPoolSize.

### 🏗️ How it works internally
- ThreadPoolExecutor core/max/keepAlive/queue/rejection interactions
- unbounded queue means maximumPoolSize is never reached
- fixed thread pool hides backlog
- cached thread pool can explode
- single-thread executor serializes
- ScheduledExecutorService is process-local
- ForkJoinPool work stealing dislikes blocking
- AsyncTask is deprecated with SERIAL_EXECUTOR versus THREAD_POOL_EXECUTOR history
- androidx.concurrent.futures and ListenableFuture bridge Java
- coroutine dispatchers sit on Handlers and pools

---

## Java Memory Model on Android

**In one line:** Correct concurrency needs happens-before edges.

### 🏗️ How it works internally
- synchronized unlock-lock, volatile visibility not atomicity, AtomicX CAS, false sharing, double-checked locking with volatile, StrictMode catching main-thread IO that becomes ANR risk

---

## WorkManager

**In one line:** WorkManager is the durable constraint-aware queue for deferrable work surviving process death and reboot.

### 🏗️ How it works internally
- Room database of WorkSpec/dependencies/progress
- WorkManagerImpl, Processor, Schedulers and Worker executor
- OneTimeWorkRequest vs PeriodicWorkRequest with 15-minute minimum and flex
- constraints network/charging/idle/storage/battery
- ExistingWorkPolicy and ExistingPeriodicWorkPolicy
- unique work
- WorkContinuation chaining and combine
- `Data.MAX_DATA_BYTES = 10,240` serialized bytes; exceeding it throws `IllegalStateException` at build time; store large payloads on disk and pass a key/ID instead
- `Result.success()`/`failure()`/`retry()`; default `BackoffPolicy.EXPONENTIAL` with initial delay 30 s and minimum 10 s
- CoroutineWorker and setForeground
- Hilt wiring: `@HiltWorker` on the Worker + `@AssistedInject` constructor + install `HiltWorkerFactory` via `Configuration.Provider.workManagerConfiguration()` + remove `androidx.work.WorkManagerInitializer` from `InitializationProvider` in the manifest; without this step WorkManager initializes before Hilt can inject
- ListenableWorker
- getWorkInfoByIdFlow
- WorkManagerTestInitHelper and TestDriver
- OEM killers, Doze delays, drift, and Chinese OEM caveats

---

## JobScheduler

**In one line:** JobScheduler is the API 21+ platform scheduler WorkManager delegates to.

### 🏗️ How it works internally
- JobInfo constraints
- JobService onStartJob/onStopJob run on main thread
- offload and call jobFinished
- standby-bucket quotas
- setExpedited
- job cap: 100 per app before API 31; **150 from API 31+** (expedited jobs count toward the limit)
- API 34+ raises explicit ANRs for slow `onStartJob()`/`onStopJob()` callbacks
- `setUserInitiated()` API 34+; user-initiated jobs must call `setNotification()` within 10 s or the system terminates them
- direct use rarely correct

---

## AlarmManager

**In one line:** Alarms are for user-facing time; WorkManager is for deferrable work.

### 🏗️ How it works internally
- set, setExact, setExactAndAllowWhileIdle, setWindow, setAlarmClock, setRepeating
- inexact since API 19
- `SCHEDULE_EXACT_ALARM`: API 31 special access, revocable by the user, check `canScheduleExactAlarms()` at runtime; **denied by default** on fresh Android 14 installs with targetSdk 33+
- `USE_EXACT_ALARM`: API 33 normal permission; Play-policy-restricted to alarm-clock, timer, and calendar apps; not revocable
- listener-based exact alarms (`setExact` with `OnAlarmListener`) need no special permission but are not durable across process death
- `RTC`/`RTC_WAKEUP`: wall clock (affected by clock/timezone changes); `ELAPSED_REALTIME`/`ELAPSED_REALTIME_WAKEUP`: monotonic time since boot including sleep
- wakeup vs non-wakeup; Doze considerations
- Doze
- BOOT_COMPLETED rescheduling

---

## Services & foreground services

**In one line:** Foreground services are visible execution, not a background loophole.

### 🏗️ How it works internally
- Foreground service types mandatory API 34+
- `startForeground()` must be called within 5 s of `startForegroundService()` or the system throws `RemoteServiceException$ForegroundServiceDidNotStartInTimeException` (this is a crash, not an ANR; it is not a stable public exception you can catch by name)
- `ForegroundServiceStartNotAllowedException` is a separate exception thrown when a foreground service *start* itself is disallowed (e.g., app is in background, FGS quota exhausted at API 35+)
- API 35 (targetSdk 35+): `dataSync` and `mediaProcessing` FGS types each have a **separate** 6-cumulative-hours-per-rolling-24h quota while the app is backgrounded; `Service.onTimeout(int startId, int fgsType)` is called a few seconds before force-stop; reset after the user brings the app to the foreground; `ForegroundServiceStartNotAllowedException` thrown after quota exhaustion
- API 36: JobScheduler/WorkManager/DownloadManager quota enforcement applies even to top-started jobs
- API 37: background-audio hardening — invalid playback/volume calls fail silently; `requestAudioFocus()` returns `AUDIOFOCUS_REQUEST_FAILED` for background apps without media session
- API 34 (targetSdk 34+): foreground service types mandatory in manifest; type-specific permissions required (e.g., `FOREGROUND_SERVICE_CAMERA`, `FOREGROUND_SERVICE_MICROPHONE`)
- decision table WorkManager vs FGS vs JobScheduler vs AlarmManager vs ViewModel coroutine

---

## Power management & background limits

**In one line:** Doze, standby buckets, and freezer states are the real background regime.

### 🏗️ How it works internally
- Doze maintenance windows and deep Doze
- App Standby Buckets: **Active**, **Working set**, **Frequent**, **Rare**, **Restricted**, and **Never** (device-managed, no quota)
- Bucket job/alarm quotas (run-time/window per bucket): Active 20 min/60 min (expedited 30 min/24 h, alarms+network unrestricted); Working set 10 min/4 h (expedited 15 min/24 h, 10 alarms/h); Frequent 10 min/12 h (expedited 10 min/24 h, 2 alarms/h); Rare 10 min/24 h (1 alarm/h, network disabled); Restricted 1 session/day ≤10 min (expedited 5 min/24 h, 1 alarm/day, network disabled)
- API 26 service starts, API 29 activity starts, API 31 FGS starts restricted
- battery optimization allowlist and Play policy
- cached-app freezer originated in **Android 11 / API 30**; Android 14 tightened freeze aggressiveness (not "API 34+")
- OEM aggressiveness and dontkillmyapp
- `adb shell am force-idle`, `am set-standby-bucket`, `am get-standby-bucket`

---

## Notifications

**In one line:** Notifications gate most background-work UX.

### 🏗️ How it works internally
- Channels API 26+ immutable settings
- importance vs priority
- POST_NOTIFICATIONS runtime permission API 33+
- FGS notifications
- NotificationCompat.Builder
- BigText, BigPicture, Inbox, MessagingStyle
- grouping and summary
- PendingIntent mutability
- `USE_FULL_SCREEN_INTENT` permission added in **API 29**; Android 14 tightened default eligibility to phone/alarm apps only; other apps must request via Play Console
- Android 16 introduced `Notification.ProgressStyle` for long-running operations and promoted-ongoing Live Update eligibility for media/calls/navigation
- setOngoing
- notification trampolines banned API 31+
- Live Updates/progress-style additions should be verified against Android 16+ docs

---

## FCM as a background trigger

**In one line:** FCM can wake briefly; enqueue durable WorkManager work.

### 🏗️ How it works internally
- Data vs notification messages
- priority and Doze
- onMessageReceived short execution window
- robust pattern is FCM to idempotent WorkManager sync

---

## Decision tables and debugging recipes

| Scenario | Choose | Avoid |
|---|---|---|
| Screen-only request | ViewModel coroutine | WorkManager |
| Offline sync | WorkManager | Raw thread |
| Clock reminder | AlarmManager exact if eligible | PeriodicWorkRequest |
| User-visible long export | FGS or user-initiated job | Hidden service |
| Server push | FCM -> WorkManager | Long onMessageReceived |

---

## Precise definitions and end-to-end internals

| Term | Precise definition | Informal gloss | Senior caveat |
|---|---|---|---|
| **Blocking** | Occupying a thread until an operation completes, usually by parking, waiting, sleeping, or doing synchronous I/O | The thread cannot run anything else | Blocking main blocks `Looper.loop()`; blocking a small pool can starve unrelated work |
| **Suspending** | Saving a coroutine continuation and returning the carrier thread to its dispatcher until resumption | The task waits without owning the thread | Suspension is not magic persistence; process death still loses in-memory coroutines |
| **Thread-safe** | Correct when called concurrently according to a documented contract | Safe from data races for that API | Thread-safe does not imply main-safe, fast, reentrant, or atomic across multiple calls |
| **Reentrant** | Can be entered again before a previous call completes without corrupting invariants | Safe during callbacks/nesting | Many Android callbacks are not reentrant even if they are thread-confined |
| **Atomic** | A single indivisible operation with specified memory ordering | All-or-nothing for one operation | `volatile count++` is not atomic; use `AtomicInteger.incrementAndGet()` |
| **Backpressure** | A mechanism that slows or rejects producers when consumers cannot keep up | Do not queue forever | Bounded executor queues and `RejectedExecutionHandler` are backpressure; unbounded WorkManager enqueue is not |
| **Idempotence** | Repeating the same operation has the same externally visible result as doing it once | Safe retry | WorkManager retries require idempotent uploads, server request IDs, or transactional local state |
| **Structured concurrency** | Child work is owned by a scope whose lifetime bounds cancellation and failure propagation | No orphan work | `viewModelScope` is structured for UI lifetime; WorkManager is needed for process-death durability |

### End-to-end call walks

#### `Handler.postDelayed { ... }`

1. `Handler.postDelayed` wraps the `Runnable` in a `Message` with `callback = runnable` and `target = handler`.
2. The Handler computes `when = SystemClock.uptimeMillis() + delayMillis` and calls `MessageQueue.enqueueMessage`.
3. `MessageQueue` inserts the message into its singly-linked list sorted by `when`; if the new node is the head it wakes the native poller with `nativeWake`.
4. The Looper thread is inside `Looper.loop()`, repeatedly calling `MessageQueue.next()`.
5. `next()` blocks in native `nativePollOnce`, backed by epoll/eventfd, until a file descriptor event or the head message timeout is ready.
6. The Looper dispatches through `msg.target.dispatchMessage(msg)`: callback `Runnable` first, then Handler `Callback`, then `handleMessage`.
7. After dispatch, the framework recycles the Message into the `sPool` object pool unless it is still marked in use.

#### `WorkManager.enqueueUniqueWork(...)`

1. `WorkManagerImpl` validates the request and opens a Room transaction against the WorkManager database.
2. It writes `WorkSpec`, tags, dependencies, constraints, backoff, input `Data`, and unique-name rows.
3. `ExistingWorkPolicy` decides whether to keep, replace, append, or fail against existing unfinished specs.
4. Schedulers inspect eligible specs; on modern API levels `SystemJobScheduler` translates them into `JobInfo` for `JobScheduler`.
5. When the OS starts the job, WorkManager's `Processor` creates the `ListenableWorker` through the configured `WorkerFactory`.
6. A `CoroutineWorker` runs on WorkManager's executor/coroutine context, reports progress/foreground info, and returns `Result`.
7. WorkManager updates database state, computes dependents, applies retry/backoff, and reschedules as needed.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `Handler` + `Message` + `Looper` | [Command](../android-design-patterns/05-behavioral-patterns.md#command) ✅ + Producer–Consumer + Event Loop (Reactor as qualified analogy) | A `Message`/`Runnable` packages work; producers enqueue from any thread; the Looper is a single-threaded event loop | Command = `Message`/`Runnable`; Invoker/queue = `MessageQueue`; Receiver = `Handler`; event loop = `Looper.loop()`; pure GoF Reactor does not fit because Android's loop is not an I/O multiplexer |
| `Message.obtain()` | [Object Pool](../android-design-patterns/03-creational-patterns.md#object-pool) ✅ | Reuses up to ~50 Message objects to reduce allocation and GC churn | Pool owner = static `Message.sPool`; pooled product = `Message`; client = `Handler`/framework dispatch |
| `MessageQueue.IdleHandler` | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | Clients register callbacks notified when the queue becomes idle; it is observer-like but not a general event bus | Subject = `MessageQueue`; Observer = `IdleHandler`; ownership = queue holds handlers until they return false or are removed |
| `ThreadPoolExecutor` | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Queue, `ThreadFactory`, and `RejectedExecutionHandler` are replaceable policies | Context = `ThreadPoolExecutor`; Strategy = queue/rejection/thread factory; client submits `Runnable` |
| WorkManager schedulers | [Facade](../android-design-patterns/04-structural-patterns.md#facade) + [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | WorkManager hides platform scheduler differences and chooses scheduler implementations | Facade = `WorkManager`; Strategies = `Scheduler` implementations; persistent model = Room `WorkSpec` |
| `WorkerFactory` / Hilt workers | [Factory Method](../android-design-patterns/03-creational-patterns.md#factory-method) 🟡 | Creation is delegated to a factory because Workers need runtime params plus DI objects | Creator = `WorkerFactory`; Product = `ListenableWorker`; runtime params = `Context` + `WorkerParameters`; DI graph supplies collaborators |
| `AlarmManager` pending operation | [Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | A `PendingIntent` is a token for future work executed by the system on behalf of your app | Command token = `PendingIntent`; invoker = system alarm service; receiver = Activity/Service/BroadcastReceiver |
| `WorkRequest` / `Runnable` | [Command](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | Encapsulates the unit of work as an object that can be queued, persisted, and executed later | Command = `WorkRequest`/`Runnable`; Invoker = `WorkManager`/`Executor`; Receiver = `Worker`/runnable target |
| `BackoffPolicy` | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Replaceable retry delay calculation | Context = WorkManager retry logic; Strategies = `EXPONENTIAL`/`LINEAR`; consumed at retry scheduling time |
| WorkManager `doWork()` hook | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) ✅ | `ListenableWorker` defines the lifecycle scaffold (start, setForeground, constraints check, result persistence); `doWork()` is the hook subclasses implement | Template = `CoroutineWorker`; Hook = `doWork()`; invariant steps = Worker lifecycle managed by `Processor` |
| `NotificationCompat.Builder` | [Builder](../android-design-patterns/03-creational-patterns.md#builder) ✅ | Incrementally assembles an immutable-ish notification payload with many optional fields | Builder = `NotificationCompat.Builder`; Product = `Notification`; Director = app code/FGS |

```mermaid
classDiagram
    class WorkManager { enqueue(request) }
    class RoomDb { WorkSpec rows }
    class Scheduler { <<interface>> schedule(spec) }
    class SystemJobScheduler
    class Processor { startWork(specId) }
    class WorkerFactory { createWorker() }
    WorkManager o--> RoomDb
    WorkManager o--> Scheduler
    Scheduler <|.. SystemJobScheduler
    WorkManager o--> Processor
    Processor --> WorkerFactory
```

> 🧠 Naming trap: `Handler` is not a GoF Handler in Chain of Responsibility; it is closer to an Invoker/Receiver for queued Commands. `PendingIntent` is also not an Intent; it is a capability token the system can execute later.

---
## 🎤 Senior-level questions

**Q:** Why does Android use a per-thread `Looper` for UI work instead of letting any thread mutate Views with locks?  
**A:** The main design constraint is the frame deadline: input, animation, layout, draw, and app callbacks must be serialized so the framework can reason about ordering. `Looper`, `MessageQueue`, and `Handler` confine UI mutation to one thread, avoiding pervasive locks inside the View hierarchy. The trade-off is that any blocking callback blocks all UI progress and can become jank or ANR. The caveat is that thread confinement gives safety only if you never bypass it with shared mutable state.

**Q:** Why is `MessageQueue` a time-sorted linked list rather than a simple FIFO queue?  
**A:** Android needs delayed messages, timed frame callbacks, input ordering, and wakeup time computation in one structure. `enqueueMessage` inserts by `when` uptime, while `next()` can sleep until the head is due. This design makes `postDelayed` cheap in API surface but insertion is O(n), which is acceptable for the usually-small main queue. Sync barriers and async messages complicate the model because frame-critical work may bypass older synchronous messages.

**Q:** Production bug: WorkManager jobs run on Pixel but rarely on a Chinese OEM device. How do you diagnose it?  
**A:** First confirm the WorkSpecs exist and are eligible with WorkManager inspection or database/test logs, then inspect delegated jobs with `adb shell dumpsys jobscheduler`. Check constraints, standby bucket, battery saver, Doze state, notification/FGS permission, and whether the OEM kills background processes unless allowlisted. WorkManager can persist and reschedule, but it cannot override vendor battery policy. The fix is usually idempotent sync, user-visible expectations, push-to-sync hints, and OEM-specific support documentation rather than raw services.

**Q:** Production bug: background image decoding made the app slower after adding more threads. Why?  
**A:** More threads increase stack reservation, scheduling overhead, cache contention, and CPU competition with the main/render threads. If those threads run at normal priority, they can steal time from frames; if background priority, they may be throttled by cgroups and appear slow. A bounded executor with named lower-priority threads and a bounded queue provides backpressure. Perfetto should show runnable contention, CPU frequency, and main-thread frame misses.

**Q:** Why is `newCachedThreadPool()` dangerous on Android?  
**A:** It uses a direct handoff queue and can create many threads when tasks arrive faster than they complete. On mobile, each thread has memory and scheduler cost, so a burst can become OOM, context-switch thrash, or main-thread starvation. It also has no lifecycle owner by default. Prefer a bounded `ThreadPoolExecutor`, coroutine dispatcher with limited parallelism, or WorkManager for durable work.

**Q:** Diagnose: a delayed `Handler` callback leaks an Activity after rotation. What is the retention path?  
**A:** The main `MessageQueue` holds a `Message` whose `callback` is a `Runnable` or whose `target` is a non-static inner `Handler`. That object captures the Activity instance, so the old Activity remains reachable from the main Looper until dispatch or removal. LeakCanary will show a GC-root path through the main thread/MessageQueue to the callback. Fix by removing callbacks in `onDestroy`, using lifecycle coroutines, or making the handler static with a `WeakReference` only when truly necessary.

**Q:** Why does WorkManager require idempotent workers?  
**A:** WorkManager persists intent and retries after crashes, network failures, process death, or OS rescheduling. The same logical operation can run more than once, especially around `Result.retry`, app upgrades, or uncertain server responses. Workers should use stable IDs, database transactions, and server idempotency keys so repeated execution is safe. Without idempotence, reliability turns into duplicate uploads or corrupted state.

**Q:** When would you use JobScheduler directly instead of WorkManager?  
**A:** Rarely: mostly when you need a platform-only knob such as a current `JobInfo` feature, user-initiated job behavior, or low-level dumpsys parity. WorkManager is better for persistence, chaining, constraints, testing, and API-level compatibility. Direct `JobService` callbacks run on main, so offloading and `jobFinished` correctness become your responsibility. The caveat is that WorkManager may lag the newest platform surface.

**Q:** Why can an async Handler message jump ahead of older messages?  
**A:** Sync barriers in `MessageQueue` intentionally stop synchronous messages while allowing asynchronous ones through. `Choreographer` and `ViewRootImpl` use this so frame input/animation/traversal is not stuck behind stale app work. `Handler.createAsync` and `Message.setAsynchronous` expose the same mechanism, but app code should use it sparingly because it weakens intuitive ordering. It improves frame scheduling, not CPU speed.

---
## ✅ Best practices checklist

- Use lifecycle coroutines for UI-scoped work and WorkManager for durable work.
- Never block the main Looper.
- Use explicit Handler constructors.
- Cancel delayed callbacks.
- Use bounded executors.
- Treat background priority slowness as expected.
- Use unique WorkManager names.
- Keep Data under 10 KB.
- Remember periodic work minimum 15 minutes.
- Offload from JobService main callbacks.
- Use exact alarms only for user-facing time.
- Declare FGS types and handle API 35 timeouts.
- Create notification channels and request POST_NOTIFICATIONS.
- Use immutable PendingIntent by default.
- Test Doze and standby with adb.
- Verify OEM behavior.

**Next:** [14 · Performance, Memory & Leaks →](14-performance-and-memory.md)

