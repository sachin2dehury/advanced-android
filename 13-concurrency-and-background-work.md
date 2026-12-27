# 13 · Concurrency, Background Work & Platform Limits

> An app has to do several things at once, and it has to finish some of them after the user has left. The first problem is about threads sharing memory. The second is about a phone that would rather your app did nothing. This chapter starts with one bug of each kind.

You need `launch`, `withContext` and `Flow` from chapter 03, and the idea of process death from chapters 00 and 07. Where an example uses Hilt, chapter 10 explains it.

1. **Start here:** [two bugs](#-beginner-mental-model--60-second-intuition), a counter that loses updates and an upload that vanishes.
2. **Threads sharing memory:** [Threads](#threads-on-android) · [Java Memory Model](#java-memory-model-on-android) · [Executors](#executor--executorservice)
3. **How the main thread works:** [Looper](#looper) · [Handler](#handler) · [MessageQueue](#messagequeue-internals) · [Message](#message-and-the-object-pool) · [Choreographer](#choreographer-and-frame-scheduling)
4. **Work that outlives the screen:** [WorkManager](#workmanager) · [Power limits](#power-management--background-limits) · [Services](#services--foreground-services) · [AlarmManager](#alarmmanager) · [JobScheduler](#jobscheduler) · [Notifications](#notifications) · [FCM](#fcm-as-a-background-trigger)
5. **Test yourself:** [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do the opening, then subsections 1 to 3 of Threads, Java Memory Model, WorkManager, Power limits and Services, and the exercises. Part 3 explains what happens under `Dispatchers.Main`. Read it when a trace, a leak or an interview asks for it. In each section, subsections 4 and 5 hold the design and the internals.

Checked in December 2026 against Android 17 (API 37) and WorkManager 2.12.0. Commands containing `| grep` run as written on macOS and Linux; on Windows, put everything after `adb shell` in double quotes so that `grep` runs on the phone.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The first bug: a counter that forgets

Two threads each add 100,000 likes to one counter. A **thread** is a worker that runs code, one instruction after another. `thread { … }` starts one, and `join()` waits for it to finish.

```kotlin
import kotlin.concurrent.thread

var likes = 0

fun main() {
    val workers = List(2) {
        thread {
            repeat(100_000) { likes++ }
        }
    }
    workers.forEach { it.join() }
    println(likes)
}
```

It should print 200000. Six runs on a laptop printed 132674, 142143, 128228, 172586, 134788 and 149824. Yours will differ, and one of them may even be right.

`likes++` looks like one action, but the processor does three: read the number, add one, write it back. When two threads do this at the same moment, one write can erase the other:

| Moment | Thread A | Thread B | `likes` in memory |
|---|---|---|---|
| 1 | reads 41 | | 41 |
| 2 | | reads 41 | 41 |
| 3 | adds one, writes 42 | | 42 |
| 4 | | adds one, writes 42 | 42 |

Two likes were given and the counter rose by one. When the result depends on which thread happens to go first, the code has a **race condition**.

There are three ways out, and most concurrent code uses one of them.

**Take turns.** A **lock** lets one thread into a piece of code at a time. The others wait at the door.

```kotlin
val lock = Any()

repeat(100_000) { synchronized(lock) { likes++ } }
```

Now it prints 200000 every time. Every piece of code that touches `likes` must use the same lock, including code that only reads it.

**Use one indivisible step.** `AtomicInteger` does the read, the addition and the write as a single operation that no other thread can split. Such an operation is called **atomic**.

```kotlin
val likes = AtomicInteger(0)

repeat(100_000) { likes.incrementAndGet() }
```

This suits one number. It does not help when two values must change together, such as a balance and a list of payments.

**Do not share.** Let only one thread touch the data, and have the others send it requests. This is called **confinement**. Android chose it for the whole screen.

### The screen belongs to one thread

Everything you see is drawn from a tree of objects, and many events can change it: a tap, an animation, an arriving message. Protecting each object with a lock would be slow and easy to get wrong. So Android has a rule instead: only the **main thread** may change the screen.

That makes the main thread precious. Suppose loading a photo takes 300 ms:

```kotlin
button.setOnClickListener {
    imageView.setImageBitmap(loadPhoto())   // 300 ms during which nothing else happens
}
```

On a 60 Hz display a new picture is due every 16.7 ms, so about 18 of them are missed, and taps wait. Moving the work to another thread breaks the first rule:

```kotlin
thread {
    val photo = loadPhoto()
    imageView.setImageBitmap(photo)   // CalledFromWrongThreadException
}
```

What you need is a way to hand the last line back to the main thread. The main thread has a list of small jobs waiting to be done, and runs them one after another for as long as the app lives. Touches, drawing and your click code are all entries in that list. Any thread may add one:

```kotlin
val main = Handler(Looper.getMainLooper())

thread {
    val photo = loadPhoto()
    main.post { imageView.setImageBitmap(photo) }   // runs on the main thread, in its turn
}
```

The list is the **message queue**. The loop that takes jobs from it is the **Looper**, and the object you use to add a job is a **`Handler`**. You will seldom write this yourself, because a coroutine does the same thing for you:

```kotlin
lifecycleScope.launch {                                       // on the main thread
    val photo = withContext(Dispatchers.IO) { loadPhoto() }   // on another one
    imageView.setImageBitmap(photo)                           // back on the main thread
}
```

"Back on the main thread" is a job posted to that queue. Part 3 of the chapter follows it there.

### The second bug: an upload that vanishes

The user picks a photo and taps **Send**.

```kotlin
class SendViewModel(private val api: PhotoApi) : ViewModel() {
    fun send(photoId: String) {
        viewModelScope.launch { api.upload(photoId) }
    }
}
```

On your desk this works. In a train, the upload takes forty seconds. The user presses Back to leave the screen, the ViewModel is cleared, its scope is cancelled, and the upload stops halfway.

A scope that lives as long as the app does not save you. The user switches to another app, the phone runs short of memory, and Android ends your process. Every thread, coroutine and variable in it is gone, and so is the only record that a photo was waiting. No error is shown, because nothing is left to show it.

The promise "this photo must be sent" has to be written down somewhere that outlives the process. That is what **WorkManager** does. First describe the job as a class:

```kotlin
class UploadPhotoWorker(
    context: Context,
    params: WorkerParameters,
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val photoId = inputData.getString("photoId") ?: return Result.failure()
        return try {
            PhotoApi.upload(photoId)
            Result.success()
        } catch (e: IOException) {
            Result.retry()              // the network failed: try again later
        }
    }
}
```

Then ask for it to be done:

```kotlin
fun queueUpload(context: Context, photoId: String) {
    val request = OneTimeWorkRequestBuilder<UploadPhotoWorker>()
        .setInputData(workDataOf("photoId" to photoId))
        .setConstraints(
            Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()
        )
        .build()

    WorkManager.getInstance(context).enqueueUniqueWork(
        "upload-$photoId",              // one job per photo
        ExistingWorkPolicy.KEEP,        // a second tap does not start a second upload
        request,
    )
}
```

`enqueueUniqueWork` writes a row to a small database inside your app before anything runs. It then asks Android to start your app again when there is a network. The row is written on another thread a moment after the call returns. If the next thing you do is tell the user "it will be sent", wait for that moment first with `.await()` on the returned `Operation`, a suspend function. (`PhotoApi` stands for your own network code. It is an `object` here because WorkManager creates the worker itself and passes it only those two parameters. The WorkManager section shows how to inject what you need.)

You can watch the difference on a phone:

1. Turn on airplane mode and tap **Send**. The worker waits for a network.
2. Press Home and run `adb shell am kill com.example.photos`. This removes the process, as the phone does when memory is short. (It stops only background apps, so wait a few seconds after pressing Home.)
3. Turn airplane mode off without opening the app. The upload runs, usually soon afterwards.

With the `viewModelScope` version, step 3 does nothing.

One consequence is easy to miss. Suppose the server saves the photo and the process dies before `Result.success()` is recorded. WorkManager will run the job again. So a worker must be safe to run twice, for example by sending `photoId` so that the server can recognise a repeat. An operation with that property is **idempotent**.

### Why the phone gets to choose

WorkManager promises that the job will be tried, not when. A phone spends most of the day in a pocket, and if thirty apps each woke it when they liked, the battery would be empty by lunch. So Android groups background work and delays it, more for an app the user rarely opens. This is the subject of [Power management](#power-management--background-limits).

Some work cannot wait, and there is a different tool for each reason:

- The user is watching it now: a call, navigation, an export with a progress bar. Use a **foreground service**, which must show a notification.
- It is tied to a time the user chose, such as an alarm at 06:30. Use **`AlarmManager`**.
- The server has news. Use a push message (**FCM**), which wakes the app so that it can queue a job.

### The whole map

| The work… | Tool | If the process dies |
|---|---|---|
| Matters only while this screen is open | A coroutine in `viewModelScope` | It is lost, which is fine |
| Changes the screen | The main thread, by `Dispatchers.Main` or a `Handler` | Lost |
| Must finish eventually | `WorkManager` | It is still in the database and runs later |
| Is being watched by the user | A foreground service | Lost, unless you also wrote it down |
| Must happen at a set time | `AlarmManager` | The alarm still fires, but not after a restart of the phone unless you set it again |

```mermaid
flowchart LR
  subgraph P["Your process: everything here is lost when it dies"]
    T["Other threads"] -->|"post a job"| Q["Message queue"]
    Q --> L["Looper on the main thread"]
    L --> S["Screen"]
  end
  subgraph D["Outside your process's memory"]
    W["WorkManager's database"] --> J["JobScheduler, in the system"]
    A["AlarmManager, in the system"]
  end
  J -.->|"starts your process when allowed"| P
  A -.->|"starts your process at a time"| P
```

The next three sections are about the first bug. They start with what a thread is and what it costs.

---

## Threads on Android

### 1 · In one line
A thread is a worker that runs your code on one of the phone's processor cores. Each one costs memory and time to create, so an app keeps a few and reuses them instead of starting one per task.

### 2 · The problem it solves
Loading a photo takes 300 ms, and the main thread has 8 to 16 ms before the next picture is due. The photo has to be loaded by somebody else. A thread is that somebody.

It solves only that. Three problems are left to you, and most of Android's concurrency tools exist to take one of them away.

- **Getting the result back.** Only the main thread may touch the screen. `thread { textView.text = "…" }` usually throws `CalledFromWrongThreadException`. The check is made when the change needs a new layout, so some mistakes slip through and damage the screen silently.
- **Keeping the number down.** An early app that started a thread for each request could have sixty running on a phone with two cores. The cores spent their time switching between threads, and memory ran out.
- **Stopping.** A plain thread belongs to nobody. If the user leaves the screen, it carries on, and it keeps every object it refers to in memory.

The example shows the same photo loaded with none of these solved, then one, then all.

A few words you need for it. The **kernel** is the core of the operating system, and its **scheduler** decides which thread runs on which core, many times a second. When there are more threads than cores, priority decides who gets more time. Linux calls the priority a **nice value**: a higher number is "nicer" to others and gets less time. The main thread normally runs near 0, or a little below it, and background work belongs at +10.

### 3 · Example
```kotlin
// ❌ BROKEN: nobody owns the thread, it has the main thread's priority (inherited),
// it touches a View from the wrong thread, and it outlives the Activity.
fun loadBroken(activity: DetailActivity, url: String) {
    Thread {
        val bitmap = decode(url)                 // competes with the render thread
        activity.imageView.setImageBitmap(bitmap) // CalledFromWrongThreadException
    }.start()
}

// 🟠 Fixes only WHICH thread does what: named, lower priority, result posted to main.
// It still has no lifecycle owner, so prefer the coroutine form below.
fun loadOnRightThreads(activity: DetailActivity, url: String) {
    val main = Handler(Looper.getMainLooper())
    Thread({
        Process.setThreadPriority(Process.THREAD_PRIORITY_BACKGROUND) // nice +10, background group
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

### 4 · Why it was designed this way
Some languages have light threads of their own that share a few real ones. Android's runtime, **ART**, does not. Starting a Java or Kotlin `Thread` creates a real Linux thread, and the kernel decides when it runs. Two things follow.

- **Priority must be told to the kernel.** Android's `Process.setThreadPriority()` sets the Linux nice value and the scheduling group directly. Java's older `Thread.setPriority()` takes a number from 1 to 10 and hides those Android details.
- **Threads are expensive and the frame deadline is short,** so Android lets one thread own the screen instead of locking every view. That decision is why `Looper` and `Handler` exist.

Coroutines are the light layer that the runtime lacks. Thousands of them can wait while using no thread at all, and they share a small pool of real threads when they run.

### 5 · 🏗️ How it works internally
`Thread.start()` calls into ART, which calls `pthread_create`, the standard Linux function for starting a thread, with a stack of a chosen size.

- **Stack size.** A thread's **stack** is the memory that holds its unfinished function calls and their local variables. You will often read that it costs about 1 MB. That figure is *reserved address space*, a range of addresses set aside. Real memory is used only as the stack grows, page by page, so an idle thread occupies far less. (The memory really in use is called resident memory, or **RSS**.) The default differs between runtimes and between 32-bit and 64-bit phones. 🟡 Do not quote one number in a design review; measure.
- **Priority.** `Process.setThreadPriority(tid, priority)` calls Linux's `setpriority(PRIO_PROCESS, tid, nice)`. `THREAD_PRIORITY_BACKGROUND` is **+10**. Android also puts such threads in a **background scheduling group**, implemented with **cgroups**, the Linux feature that divides a resource between groups of processes or threads. When cores are busy, this group gets a smaller share. It is a share and not a limit: on an idle phone a background thread can use all of a core.
- **Inheritance.** A new thread starts with the priority of the thread that created it. A worker started from the main thread therefore competes with drawing until you lower its priority.
- **Naming.** Linux keeps 15 bytes of a thread's name (plus a terminating zero, set by `prctl(PR_SET_NAME)`). That is why long names look cut off in Perfetto and in `/proc/<pid>/task/<tid>/comm`.

### 6 · ⚠️ Caveats & gotchas
- `Thread.setPriority(1..10)` maps through ART's Java-priority table; it is **not** equivalent to choosing Android's named `Process.THREAD_PRIORITY_*` values and scheduling-group behavior. Prefer the `Process` API when Android scheduler intent matters.
- Demoting to `THREAD_PRIORITY_BACKGROUND` is not free insurance: a background thread holding a lock that the main thread wants causes **priority inversion**: the important thread is held up by the unimportant one, and the main thread waits at background speed.
- `Thread.stop()`/`suspend()` do not exist as usable APIs; `interrupt()` only unblocks interruptible operations and is ignored by a tight CPU loop.
- An uncaught exception on a plain `Thread` reaches `Thread.getDefaultUncaughtExceptionHandler()` and crashes the process — there is no `AsyncTask`-style swallowing, which is a feature.
- Daemon threads are killed abruptly at process exit with no chance to flush; never write files from one.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Each thread costs 1 MB of RAM." | A commonly observed default is roughly that much *reserved address space*, but both the reservation and resident pages are runtime/ABI/workload dependent. Measure the process you ship. |
| "`THREAD_PRIORITY_BACKGROUND` limits the thread to ~5–10% CPU." | It sets nice +10 and a low-weight background cgroup. That is a *share under contention*; an otherwise idle device grants it a full core. |
| "More threads = faster." | Past the core count you buy context switches, cache thrash, and competition with the render thread. Throughput usually falls. |
| "A background thread can't cause an ANR." | It can. If it holds a lock, a `ContentProvider`, or a Binder reply that the main thread needs, the main thread waits and the ANR is reported against main. |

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
- `adb shell ps -T -o TID,NI,PCY,CMD -p <pid>` lists every thread with its nice value (`NI`), scheduling group (`PCY`) and name; plain `ps -T` leaves the first two out. `adb shell cat /proc/<pid>/task/<tid>/stat` shows the raw priority.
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

## Java Memory Model on Android

### 1 · In one line
The Java Memory Model is the set of rules that says when a value written by one thread must be seen by another. Outside those rules, another thread may see an old value, or see changes in a different order from the one you wrote.

### 2 · The problem it solves
The counter lost updates because two threads interleaved. There is a second, stranger kind of bug, in which one thread writes a value and another *never sees it*.

```kotlin
class Poller : Thread() {
    private var running = true
    override fun run() { while (running) { poll() } }
    fun stopPolling() { running = false }
}
```

Another thread calls `stopPolling()`. The loop may go on for ever. Three things make that legal, and each is there to make ordinary code fast:

- The **compiler** sees that nothing inside the loop changes `running`, so it may read the field once and keep the value in a register, a storage place inside the core.
- The compiler and the processor may both **reorder** writes that do not depend on each other.
- Each **core** has its own cache and write buffer, so a write by one core reaches the others a little later, and not necessarily in order.

Inside a single thread you can never notice any of this. Between threads you can. The memory model gives you a short list of actions that force the order. If action A **happens before** action B under these rules, everything A's thread had written is visible to B. If no rule connects them, assume nothing.

Phones make this matter more. Almost all of them have ARM processors, which reorder memory operations freely. The x86 processor in your laptop reorders much less, so a bug can be invisible on an emulator and arrive later as a one-star review.

So there are three separate questions to ask about shared data:

| Question | Name | The counter's answer |
|---|---|---|
| Can another thread split my operation in the middle? | **Atomicity** | Yes: read, add, write |
| Will another thread see my write? | **Visibility** | Not guaranteed |
| Will it see my writes in the order I made them? | **Ordering** | Not guaranteed |

`@Volatile` answers the last two. `synchronized` and the atomic classes answer all three. The example takes four classic mistakes in turn.

### 3 · Example
```kotlin
// ❌ BROKEN 1: nothing connects the write to the read, so the loop is allowed
// never to see it.
class Poller : Thread() {
    private var running = true              // 🔴 plain field
    override fun run() { while (running) { poll() } }
    fun stopPolling() { running = false }   // may never be seen
}

// ✅ FIXED: with @Volatile, a write happens before every later read of the field.
class PollerFixed : Thread() {
    @Volatile private var running = true
    override fun run() { while (running) { poll() } }
    fun stopPolling() { running = false }
}

// ❌ BROKEN 2: visibility is fine, atomicity is not. Two threads lose increments.
@Volatile var brokenEventCount = 0
fun onEvent() { brokenEventCount++ }        // 🔴 read-modify-write, not atomic

// ✅ FIXED: one indivisible operation.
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

### 4 · Why it was designed this way
The rules are deliberately weak. If every field access had to be visible to every thread at once, in order, the compiler could keep nothing in registers and each write would have to wait for the other cores. Ordinary code would pay for a guarantee it does not need. So the model promises little by default and lets you ask for more where threads meet.

Kotlin adds no rules of its own on Android. `@Volatile`, `synchronized` and `java.util.concurrent` are the same mechanisms Java uses.

### 5 · 🏗️ How it works internally
Each rule that connects two threads is called a **happens-before edge**. These are the ones you will use. A **monitor** is the lock that every Java object carries, the one `synchronized` takes.

| Edge | Guarantee |
|---|---|
| Program order | Within one thread, everything appears in order (to that thread) |
| Monitor | An `unlock` on a monitor happens-before every subsequent `lock` on the same monitor |
| `volatile` | A write happens-before every subsequent read of the same field |
| Thread start | Everything before `t.start()` happens-before anything in `t` |
| Thread join | Everything in `t` happens-before `t.join()` returning |
| `final` freeze | `final` fields (Kotlin `val`s with a stored value) are visible without synchronisation once the constructor has finished, **if `this` did not escape from it** (see below) |

**Visibility vs atomicity — the distinction that breaks code:**
- `volatile` gives **visibility and ordering**, not atomicity. Incrementing a volatile counter is still a read, an addition and a write, so increments can be lost.
- `AtomicInteger.incrementAndGet()` uses a special processor operation. Often this is **compare-and-swap (CAS)**, which says "write 42, but only if the value is still 41". If somebody else got there first, it reads again and retries. Some processors can add in a single instruction instead. It is atomic and orders memory as a volatile access does.
- `synchronized` gives both, plus mutual exclusion over a *region* — which is the only one of the three that can make multiple fields consistent with each other.

**Safe publication and the `this`-escape rule.** To *publish* an object is to let another thread see it. Publication needs a real edge: for example a `volatile`/atomic write, a release from a synchronized region, class initialization, or construction before `Thread.start()`. A `final` field receives special initialization-safety once its containing object is observed, but merely storing a reference in an ordinary object's final field is not a general publication mechanism. Publishing `this` **from inside a constructor** — registering a listener, starting a thread, adding to a static registry — can hand another thread a half-initialised object before the constructor's final-field freeze.

**Double-checked locking** creates an object on first use and checks for null twice, once without the lock and once with it, so that later calls skip the lock. It is correct **only** if the field is `volatile`; without it another thread can observe a non-null reference to an object whose constructor writes have not been published. Kotlin's `by lazy` defaults to `LazyThreadSafetyMode.SYNCHRONIZED` and is the idiomatic replacement.

**`StrictMode`** is not part of the JMM but is the enforcement tool in the same category: `ThreadPolicy` catches main-thread disk/network, `VmPolicy` catches leaked closables, `Cursor`s, receivers and service connections that were never released (`detectLeakedRegistrationObjects`), and an intent from outside that your app launches unchecked (`detectUnsafeIntentLaunch`).

### 6 · ⚠️ Caveats & gotchas
- **A passing test proves little.** Running the opening counter again and again *inside one process* printed a wrong number the first time on our laptop and then 200000 seven times, most likely because the runtime had by then compiled the loop into one large addition. The bug is still there, and a different phone or load brings it back.
- Bugs of this class are **device-dependent**: x86_64 often hides hardware reorderings that ARM exposes, although compiler/JIT optimisations can reveal races on either. Include physical ARM hardware in reproduction.
- **In a coroutine, use `Mutex` instead of `synchronized` around anything that suspends.** `synchronized` belongs to a thread, and a coroutine may resume on a different one, so the compiler rejects a suspension point inside it. `mutex.withLock { … }` suspends instead of blocking. It is not re-entrant: taking it again inside itself waits for ever.
- **Two locks can deadlock.** Thread A holds lock 1 and wants 2, while thread B holds 2 and wants 1. Neither can go on. Always take locks in the same order, hold them briefly, and never call unknown code (a listener, a callback) while holding one.
- `@Volatile` on an array or a `MutableList` reference protects the **reference**, never the contents. `@Volatile var items = mutableListOf<Int>()` still leaves mutations of that list racing.
- `synchronized` on a Kotlin object still locks the same monitor as Java's; but `synchronized(this)` in a public class exposes your lock to callers. Prefer a private `Any()` lock object.
- Compose `MutableState` follows the snapshot system's isolation rules; it is not a substitute for an arbitrary thread-safe mutable collection. Confine UI-facing writes or use explicit snapshot/Flow boundaries rather than racing unsynchronized application state.
- `StrictMode` penalties are debug tools: `penaltyDeath()` in release builds converts a latency bug into a crash for users. Gate it on `BuildConfig.DEBUG`.
- Non-`final` fields read without synchronisation can be seen as their default value (`0`/`null`) even after the constructor has "obviously" finished, when `this` escaped.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`volatile` makes operations atomic." | It makes them *visible and ordered*. `++`, `+=`, and check-then-act remain races. |
| "`synchronized` is slow, so avoid it." | Taking a lock that nobody else holds costs about one compare-and-swap (ART calls this a thin lock). Waiting for a lock is what costs time. |
| "If a field is only ever written once, no synchronisation is needed." | Without an edge, another thread may never observe the write, or may observe the object before its fields. |
| "Kotlin's `val` means thread-safe." | `val` is *assign-once*, not *safely published*. A `val` read through an escaped `this` can be `null`. |
| "My unit tests pass, so it is race-free." | JVM/x86 tests often hide weak-ordering failures. Passing them does not establish a happens-before edge or prove the code race-free. |
| "`AtomicInteger` is just a faster `synchronized`." | It is atomic *per operation*. Two atomics do not compose into one atomic transaction. |

### 8 · ✅❌ Pros & cons
| Mechanism | ✅ | ❌ | Cost |
|---|---|---|---|
| `@Volatile` | Visibility + ordering, no lock, no allocation | No atomicity, no multi-field consistency | Loads and stores the processor may not reorder: cheap, but not free |
| `synchronized` | One thread at a time in a region, plus visibility | Blocks; risks priority inversion against main | One CAS when free; when taken, the kernel puts the thread to sleep (a **futex** wait) |
| `AtomicX` / CAS | Atomic read-modify-write without blocking | One variable only; many retries when many threads compete | CAS retry loop |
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
- Reproduce on a physical ARM phone and under load. Phones mix fast and slow cores (ARM calls this big.LITTLE), which makes unusual timings more likely. Run the suspect code thousands of times with several threads, and start them together with a `CountDownLatch`.
- Use `kotlinx-coroutines-test` to make coroutine scheduling order deterministic. True shared-memory races still need stress/repetition on relevant hardware; sleeps in instrumentation tests prove neither safety nor failure.

### 11 · 📚 References
- Java Language Specification, Chapter 17 — Threads and Locks (the normative memory model): <https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html>
- `AtomicInteger`: <https://developer.android.com/reference/java/util/concurrent/atomic/AtomicInteger>
- `ReentrantLock`: <https://developer.android.com/reference/java/util/concurrent/locks/ReentrantLock>
- `StrictMode`: <https://developer.android.com/reference/android/os/StrictMode>

---

## Executor / ExecutorService

### 1 · In one line
An executor is a small team of threads with a waiting line. You hand it tasks, and its settings decide how many run at once, where the rest wait, and what happens when the line is full.

### 2 · The problem it solves
A gallery opens and 200 photos need decoding. Two hundred threads would each need a stack, and they would fight the main thread for the cores. One thread would be slow. You want perhaps four threads that take photos from a line until it is empty.

That is a **thread pool**. `Executor` is the interface for handing over work (`execute(task)`), and `ThreadPoolExecutor` is the usual implementation. Because the interface says nothing about threads, a library can accept an `Executor` from you and leave that choice in your hands. Many AndroidX APIs do.

In new code you will mostly use `Dispatchers.IO` and `Dispatchers.Default`, which are pools too. You need this section when an API asks for an `Executor`, when old code creates one, or when you must control how much waits.

One setting surprises everybody, so here it is before the example. A pool has a **core size** and a **maximum size**. You would expect it to grow from the first to the second when it is busy. It does so only when the *line is full*. If the line has no limit, it is never full, and the maximum is never used.

### 3 · Example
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

### 4 · Why it was designed this way
Here is what happens to each task you submit:

```text
if (workerCount < corePoolSize)          → start a new core thread
else if (workQueue.offer(task))          → queued; done
else if (workerCount < maximumPoolSize)  → start a new non-core thread
else                                     → RejectedExecutionHandler.rejectedExecution()
```
The queue comes **before** extra threads on purpose. Waiting is cheap and threads are not. A full queue is also the only place where the pool can say "too much", which is called **backpressure**. So **with an unbounded queue, step 2 always succeeds, steps 3 and 4 never run, and `maximumPoolSize` has no effect**.

Follow the numbers for core 2, maximum 4 and a queue of 3, when nine long tasks arrive at once. Tasks 1 and 2 start on the core threads. Tasks 3, 4 and 5 wait in the queue. Tasks 6 and 7 find it full, so two more threads start and run them, *ahead of* 3, 4 and 5. Tasks 8 and 9 find the queue full and the pool at its maximum, and are rejected.

### 5 · 🏗️ How it works internally
| Parameter | Meaning | The trap |
|---|---|---|
| `corePoolSize` | Threads kept alive even when idle | With `allowCoreThreadTimeOut(true)` they can die too |
| `maximumPoolSize` | Ceiling on total threads | **Unreachable with an unbounded queue** |
| `keepAliveTime` | Idle timeout for non-core threads | Ignored for core threads unless the flag above is set |
| `workQueue` | Where tasks wait | `SynchronousQueue` holds nothing, `LinkedBlockingQueue` is unbounded unless you give a size, `ArrayBlockingQueue` is bounded |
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

**Coroutine relationship.** `Dispatchers.Default` is **not** a `ThreadPoolExecutor` — it is kotlinx-coroutines' own `CoroutineScheduler`, in which an idle thread takes work from a busy one's list (**work stealing**), with separate limits for CPU work and blocking (IO) work. `Dispatchers.IO` shares that scheduler and defaults to `max(64, availableProcessors)` parallel blocking tasks, configurable by `kotlinx.coroutines.io.parallelism`. Its `limitedParallelism(n)` views share scheduler resources but are elastic and can cause additional scheduler threads under peak blocking load; they do not create a dedicated pool.

**`AsyncTask` (🔴 deprecated API 30).** Historically it ran tasks on a pool, then serially after Honeycomb unless you called `executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR)`. Its failure modes — easy context leaks, callbacks detached from configuration lifetimes, and inconsistent serial/parallel behaviour across releases — are exactly the problems `Executor` + lifecycle scopes solve. There is no migration shim; rewrite to coroutines or a plain `Executor` plus a `Handler` for the result hop.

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

## `Looper`

### 1 · In one line
A `Looper` turns a thread into one that waits for jobs and runs them one at a time. The main thread has one, and that is why "run this on the main thread" is possible at all.

### 2 · The problem it solves
An ordinary thread runs its code from top to bottom and ends. You cannot ask it to do anything else, because it has nowhere to receive the request.

The main thread must not end, and it has to accept work from everywhere: touches, the display's tick, lifecycle callbacks, your own code. The answer is a loop around a queue. Stripped of details, it is this:

```kotlin
while (true) {
    val job = queue.next()   // sleeps until something is due
    job.run()
}
```

The object that holds the queue and runs that loop is the `Looper`. When your app starts, Android runs a method called `ActivityThread.main()`, whose last line starts this loop for the main thread. Everything you have ever written in `onCreate` or a click listener was one `job.run()` inside it.

This explains two things you have already met. If one job takes five seconds, nothing behind it runs, and that is a frozen screen. And if a job throws an exception that nobody catches, the loop ends and the app crashes.

You can give a thread of your own a Looper too. That is useful when an API delivers a stream of callbacks, such as locations or camera frames, and you want them in order on a thread that is not the main one.

### 3 · Example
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

### 4 · Why it was designed this way
The alternative to one owner thread is a lock in every `View`. Each property write would pay for it, and the main thread could still be stuck behind a slow thread holding a lock. With one owner, all changes happen one after another, and within a frame `Choreographer` adds a fixed order: input, then animation, then layout and drawing. The price is that one slow job delays everything, and Android accepts that openly by reporting it as an ANR.

Each thread's Looper is kept in a **`ThreadLocal`**, a variable of which every thread has its own copy. Finding it therefore needs no lock, which matters because it happens very often.

### 5 · 🏗️ How it works internally
```text
Looper
 ├─ static ThreadLocal<Looper> sThreadLocal   // one Looper per thread, ever
 ├─ static Looper sMainLooper                 // set once by ActivityThread, Android's start-up code
 ├─ final MessageQueue mQueue
 └─ final Thread mThread
```
- **`Looper.prepare()`** creates `new Looper(quitAllowed = true)` and stores it in `sThreadLocal`. Calling it twice on the same thread throws `RuntimeException("Only one Looper may be created per thread")` — it checks whether the `ThreadLocal` already holds one.
- **`Looper.prepareMainLooper()`** is called exactly once by `ActivityThread.main()` with `quitAllowed = false`, then publishes the instance to `sMainLooper`. That flag is the whole reason the main Looper cannot be shut down: `MessageQueue.quit()` throws `IllegalStateException("Main thread not allowed to quit.")`.
- **`Looper.loop()`** asserts a Looper exists on the current thread, then spins. Modern AOSP factors one iteration into `loopOnce()`, which fetches `queue.next()`, returns `false` when that returns `null`, and otherwise calls `msg.target.dispatchMessage(msg)` and recycles the message. `loop()` therefore **only returns when the queue is quitting** — a `null` from `next()` is the loop's termination signal, and only a quit-capable queue can produce it.
- **`quit()` vs `quitSafely()`**: `quit()` discards *all* pending messages including already-due ones; `quitSafely()` dispatches messages whose `when` has already elapsed, then stops. Both mark the queue as quitting so `next()` returns `null`.
- **`myLooper()`** is a `ThreadLocal.get()`; **`getMainLooper()`** is a static field read and is safe from any thread. `Looper.getMainLooper().thread === Looper.myLooper()?.thread` is the honest way to ask "am I on main".
- `Looper.setMessageLogging(Printer)` wraps every dispatch with `>>>>> Dispatching to …` / `<<<<< Finished to …` lines — the hook that libraries for detecting a blocked main thread build on.

### 6 · ⚠️ Caveats & gotchas
- `HandlerThread.getLooper()` returns `null` if the thread has not started; the real implementation `wait()`s until `run()` has prepared the Looper, so calling it *before* `start()` returns `null` and calling it *after* blocks briefly. Always `start()` first.
- Forgetting `quit()`/`quitSafely()` on a `HandlerThread` leaks a live kernel thread for the life of the process — it will never be garbage collected because a running thread is one of the places the garbage collector starts from (a **GC root**, chapter 14).
- `quit()` on a queue with a pending `postDelayed` cleanup callback silently drops that cleanup. Prefer `quitSafely()` unless you are tearing down for real.
- Any exception escaping `dispatchMessage` unwinds out of `Looper.loop()` and terminates that thread; Android's default uncaught-exception handler then kills the app process. If custom infrastructure intercepts the exception without terminating the process, the Looper thread is still gone and later posts fail.
- In a local JVM test, Android Looper APIs are stubbed (or return defaults only under special test configuration). Use Robolectric or an instrumentation test.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The main Looper can be paused or quit." | `prepareMainLooper()` passes `quitAllowed = false`; `quit()` throws `IllegalStateException`. Only the process ending stops it. |
| "`Looper.loop()` burns CPU spinning." | It sleeps. The kernel wakes it when something arrives (the call is `epoll_wait`, inside `nativePollOnce`), so an idle app's main thread uses almost no CPU. |
| "Each `Handler` has its own loop." | Many Handlers share one Looper. The Handler is just the `target` field on each `Message`. |
| "A thread can be given a second Looper for a different queue." | One Looper per thread for the thread's whole life; `prepare()` twice throws. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Ordering | One job at a time, in a known order | One slow job delays all the others (**head-of-line blocking**) |
| Cost | One thread and one queue; almost no cost while idle | Every Looper thread is a permanent GC root |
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
- Do not look for one slice per message in Perfetto: the Looper writes them only when a hidden trace tag is set, which ordinary apps cannot do. You see `Choreographer#doFrame`, lock contention and the sections you name yourself with `Trace.beginSection()`. For the rest, record a callstack sample or use the printer above.

### 11 · 📚 References
- `Looper`: <https://developer.android.com/reference/android/os/Looper>
- `Looper.quitSafely()`: <https://developer.android.com/reference/android/os/Looper#quitSafely()>
- `HandlerThread`: <https://developer.android.com/reference/android/os/HandlerThread>
- AOSP source: <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/Looper.java>

---

## `Handler`

### 1 · In one line
A `Handler` puts jobs into one particular thread's queue, now or after a delay, and is called back when they come out. While a job waits, it keeps its `Handler` in memory, and with it whatever the `Handler` refers to.

### 2 · The problem it solves
The Looper runs jobs, but how does another thread add one, and whose code runs when it comes out? In the opening you saw the short form:

```kotlin
val main = Handler(Looper.getMainLooper())
main.post { showDone() }                       // as soon as the main thread is free
main.postDelayed({ hideDone() }, 2_000)        // not before two seconds from now
```

The `Handler` is tied to one Looper when you create it, and every job you give it goes to that Looper's queue. Inside, each job is a small object called a **`Message`**. The Handler writes its own name on it (`message.target`), so that the Looper knows whom to call. Many Handlers can share one queue without knowing about each other.

You already use it without seeing it. `Activity.runOnUiThread` runs your code at once if you are on the main thread and posts it otherwise. `View.post` uses the view's Handler, or saves the job until the view is attached to a window. `Dispatchers.Main` posts to a Handler too.

The convenience hides a trap. In the example, a title should change after 30 seconds. The user leaves after five, and the whole screen stays in memory for the other twenty-five.

### 3 · Example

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
Something that keeps an object from being garbage collected is said to *retain* it, and an object kept after its useful life is a **leak**. This is the chain from a place that is always alive down to the dead Activity (chapter 14 shows how a tool prints it for you). It is shown for the classic queue; on Android 17 the queue's fields differ, but the last four links are the same.
```text
GC Root: system class
 └─ android.os.Looper.sMainLooper
     └─ Looper.mQueue                     (MessageQueue)
         └─ MessageQueue.mMessages        (head of the linked list)
             └─ Message.target            ← the anonymous Handler
                 └─ ScreenActivity$handler$1.this$0
                     └─ ScreenActivity    ✗ LEAKING (with its entire View tree)
```
So the Handler itself is harmless. The leak is that a **waiting `Message` is held by the main queue, which lives as long as the process**. A lambda that you post does the same through `Message.callback` if it uses anything from the Activity.

**✅ Fix 1 — remove the message when the screen goes (this also frees its place in the queue)**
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

### 4 · Why it was designed this way
The Looper is chosen **when the Handler is created, not when you post**, so that a given Handler always delivers to the same thread. The old constructor without arguments, `Handler()`, spoiled this. It silently took the Looper of whichever thread happened to create it, so the same class behaved differently in different places, and it threw a `RuntimeException` on a thread without a Looper. It was deprecated in API 30 in favour of `Handler(Looper)` / `Handler(Looper, Callback)` / `Handler.createAsync(Looper)`, and the framework's own guidance is to prefer an `Executor` where you only need "run this later".

When a message comes out, three places could handle it, and they are tried in order: the `Runnable` you posted (`msg.callback`), then an optional `Handler.Callback`, then the `handleMessage` method of a subclass. The order exists so that a `Handler.Callback` can be attached to an *existing* Handler subclass without subclassing it again — a returned `true` consumes the message and suppresses `handleMessage`.

### 5 · 🏗️ How it works internally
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
- **Removal.** `removeCallbacks(r)`, `removeMessages(what)`, and `removeCallbacksAndMessages(token)` all search the queue for matches, take them out and recycle them (in the classic queue, by walking the list under its lock). **`removeCallbacksAndMessages(null)` removes everything posted by this Handler** — the correct teardown call. Removal is by *identity* for Runnables: a fresh lambda instance will not match a previously posted one.
- **The `token`.** Every `Message` carries an `obj` that `postDelayed(r, token, delay)` uses as a grouping tag, so a component can cancel just its own subset without knowing the individual Runnables.
- **`HandlerThread`** = `Thread` + `Looper.prepare()` + `Looper.loop()` + a `getLooper()` that `wait()`s until the loop is ready, plus `quit()`/`quitSafely()`. Construct it with a `Process.THREAD_PRIORITY_*` value; without one it gets `THREAD_PRIORITY_DEFAULT` (nice 0) and competes with the main thread.
- **`MessageQueue.IdleHandler`** is registered per-queue, not per-Handler: `Looper.myQueue().addIdleHandler { … }`. Returning `false` unregisters it after one run.
- **Coroutine relationship.** `Dispatchers.Main` on Android is a `HandlerContext` wrapping `Handler(Looper.getMainLooper(), async = true)` — so the resumed parts of your coroutines travel as *async messages*, which a frame's sync barrier does not hold back (both terms are explained in the next section). `Dispatchers.Main.immediate` skips the `post` entirely when already on the main thread, executing inline; that is why `immediate` avoids a frame of latency but breaks the "always re-entrant later" assumption some code holds.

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
| Latency | A `post` is cheap when the queue is short | It waits behind whatever is running now |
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
- To list what is *waiting*, use `Looper.getMainLooper().dump(LogPrinter(Log.DEBUG, "loop"), "")` in debug code. It prints the pending messages with their targets and times. There is no API that returns them as objects.
- To see one slow `handleMessage` in Perfetto, put `Trace.beginSection("…")` and `Trace.endSection()` around its body. Ordinary app dispatches have no slice of their own, so without it you see only that the main thread was running.

### 11 · 📚 References
- `Handler` (incl. the deprecation rationale for the no-arg constructor): <https://developer.android.com/reference/android/os/Handler>
- `HandlerThread`: <https://developer.android.com/reference/android/os/HandlerThread>
- `MessageQueue.IdleHandler`: <https://developer.android.com/reference/android/os/MessageQueue.IdleHandler>
- AOSP source: <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/Handler.java>
- Coroutines on Android (dispatcher/Handler relationship): <https://developer.android.com/kotlin/coroutines>

---

## `MessageQueue` internals

### 1 · In one line
`MessageQueue` holds the waiting jobs of one Looper in the order they are due, and lets the thread sleep until the first one is.

### 2 · The problem it solves
A plain first-in, first-out line is not enough for a screen. Take these four requests:

```kotlin
main.postDelayed({ hideTooltip() }, 250)   // A: at time 250
main.post { showTooltip() }                // B: now
main.postDelayed({ blink() }, 100)         // C: at time 100
view.invalidate()                          // D: the next frame must be drawn on time
```

They run in the order B, C, A, although A was posted first. So the queue is ordered by the time each job is **due**, stored in the message's `when` field.

D is harder. The next frame must not wait behind a pile of ordinary jobs that were due earlier, or the animation stutters. So there has to be a way to let drawing pass.

And between jobs the thread should use no power, yet wake at once if another thread posts something, a finger touches the screen or the display ticks.

`MessageQueue` answers the three needs with a time order, a **sync barrier** and a sleep that others can interrupt. The rest of this section is about how. It is worth your time when a trace shows a job running later than it should.

### 3 · Why it was designed this way
**Delays are normal, so jobs are sorted by due time.** The time of the first one that may run is also the answer to "how long can I sleep?".

**The sleep must end for several reasons.** Linux can put a thread to sleep until any one of several sources has something to say. The call is `epoll_wait`, and each source is a **file descriptor**, a number that stands for an open file, socket or similar object. The queue has a descriptor of its own (an `eventfd`) that other threads write to in order to wake it. Touch input and the display's tick arrive on descriptors watched by the same call. So one sleeping place serves them all.

**The main queue used to be short,** so for most of Android's life the storage was the simplest thing that worked: a linked list under one lock. Finding the right place in a list of five is quicker than keeping a cleverer structure in order. As apps grew, two weaknesses showed. Inserting into a long list is slow, and a background thread that holds the lock while it inserts can make the *main thread* wait. Android 17 replaced it.

### 4 · 🏗️ How it works internally
There are now two implementations, and which one your app gets depends on the phone and on your `targetSdk`.

| | Classic queue | New queue |
|---|---|---|
| Who gets it | Android 16 and lower; on Android 17, apps with `targetSdk` 36 or lower | Android 17 and higher, apps with `targetSdk` 37 or higher |
| Waiting jobs are kept in | One linked list, sorted by due time | A stack of new arrivals, plus a **min-heap** (a tree whose smallest item is always on top) that only the Looper thread uses |
| Adding from another thread | Takes the lock, then walks the list | Puts the message on the stack with one compare-and-swap, without a lock |
| Cost of adding, with *n* waiting | Grows with *n* | One step for the sender; about log₂ *n* for the Looper when it moves it to the heap |
| What code that reads private fields finds | `mMessages`, the head of the list | `mMessages` is always `null` |

Google's name for the new one is DeliQueue. The rules you rely on are the same in both: due-time order, barriers, `IdleHandler`. What breaks is code that looks inside by reflection. Espresso needs 3.7.0 or newer and Robolectric 4.17 or newer. To check whether the new queue is behind a problem, switch it off for a debuggable build with `adb shell am compat disable USE_NEW_MESSAGEQUEUE <package>`.

The steps below describe the classic queue. It is the easier one to follow and is still what most installed phones run.

**Structure.** `Message mMessages` is the head. Each `Message` has a `next` pointer. There is no tail pointer and no array.

**`enqueueMessage(msg, when)`** — under `synchronized (this)`:
1. Throws `IllegalStateException("… This message is already in use.")` if `msg.isInUse()`, and throws if `msg.target == null` from public API (a null target is reserved for barriers).
2. If the queue is empty, or `when == 0`, or `when < head.when` → the message becomes the new head, and `needWake = mBlocked`.
3. Otherwise it walks the list to find the first node with a later `when` and links in front of it.
4. **Should the sleeping thread be woken?** Usually not: if the new message is not the first one due, the thread can sleep on. The exception is a message that may pass a sync barrier (explained below). For a mid-list insert, `needWake` therefore starts as `mBlocked && head.target == null && msg.isAsynchronous()`: the thread is asleep, a barrier is at the head, **and** the new message is asynchronous. During the walk, if any earlier asynchronous message is found, `needWake` is cleared again, because the sleeper is already scheduled to wake for that earlier one.
5. `nativeWake(mPtr)` is called only if `needWake` survived.

> The consequence: enqueuing a *synchronous* message behind an active sync barrier does **not** wake the poller at all. It will simply be found on the next natural wake-up. A late post during frame scheduling can therefore be barrier-induced; lateness can also come from an already-running callback, so a delay alone does not prove the cause.

**`next()`** — the consumer:
1. Calls `nativePollOnce(mPtr, nextPollTimeoutMillis)` which enters `epoll_wait()` on the wake `eventfd` plus any registered fds. `-1` means sleep indefinitely; `0` means poll and return.
2. On wake, under the lock, it inspects the head. **If `head.target == null` it is a sync barrier**: the loop walks forward to the first message with `isAsynchronous() == true` and dispatches only that. All synchronous messages are skipped while the barrier is present.
3. If the chosen message's `when > now`, it computes `nextPollTimeoutMillis = min(when - now, Integer.MAX_VALUE)` and loops back to sleep.
4. If nothing is ready, it runs registered **`IdleHandler`s** exactly once per idle transition; an `IdleHandler` returning `false` is unregistered, `true` keeps it. Because idle handlers ran, the queue then polls again with timeout `0` before sleeping.
5. If the queue is quitting, it returns `null` and `Looper.loop()` exits.

**Sync barriers.** This is how a frame passes older jobs. A barrier is a special message in the queue that means "ordinary messages behind me must wait". Only messages marked **asynchronous** may pass it. (The word is unlucky: it says nothing about threads or coroutines, only "may pass the barrier".) `postSyncBarrier()` inserts a target-less `Message` at the appropriate position and returns an int token; `removeSyncBarrier(token)` removes it. Both are `@hide` framework API — `ViewRootImpl` posts a barrier in `scheduleTraversals()` and removes it in `doTraversal()`. App code cannot call them (nor should it), but every app *observes* them.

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
 t=8–58 ms measuring and drawing take 50 ms (jank)
 t=58 ms   r finally dispatches; it was barrier-blocked first, then head-of-line blocked
```

**The same thing step by step.** Times are `uptimeMillis`. The queue is written with its first message on the left.

1. **t = 100.** One job waits: `[A, due 250]`. The main thread sleeps in `nativePollOnce` with a limit of 150 ms, using no CPU.
2. **t = 102.** A view calls `invalidate()`. `ViewRootImpl`, the object that connects a window's views to the system, plans a drawing pass (`scheduleTraversals()`). It puts a barrier in the queue and asks for the next display tick: `[BARRIER, A]`. The thread stays asleep, because a barrier alone gives it nothing to do.
3. **t = 104.** A background thread posts job B, due now: `[BARRIER, B, A]`. B is an ordinary message behind a barrier and could not run, so the thread is not even woken.
4. **t = 108.** The display ticks. `Choreographer` posts its frame message and marks it asynchronous: `[BARRIER, B, FRAME, A]`. Now the thread is woken. It sees the barrier, skips B and takes FRAME.
5. **t = 108 to 114.** The frame runs: input, animation, then the drawing pass. The drawing pass removes the barrier *before* it measures anything: `[B, A]`.
6. **t = 114.** The frame is done. B has been due since 104 and runs now, ten milliseconds late. A still waits for 250.

If you ever see a job run a few milliseconds after it was due although nothing slow was running, this is the usual reason.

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
- In the classic queue, inserting takes longer the more messages wait. With thousands of delayed messages (a common bug with one timer per list item), every `post` walks past them, and posting *n* of them costs about *n²* steps in all. Meanwhile the lock is held long enough for other threads to notice.
- `postAtFrontOfQueue()` sets `when = 0`, which jumps ahead of everything *including* other front-of-queue messages already there. Repeated use starves the rest of the queue and is explicitly discouraged.
- `IdleHandler` "idle" means **nothing is due right now**, not "nothing is pending". With a message scheduled 5 s out, the queue is idle immediately, and your idle handler runs while the app is visibly busy.
- Removing a message that is currently being dispatched does nothing — `next()` already unlinked it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "It is a FIFO queue." | It is time-ordered. A `postDelayed(r, 0)` posted later can run before a `postDelayed(r2, 50)` posted earlier. |
| "It is a ring buffer / `BlockingQueue`." | It is a sorted linked list (classic) or a stack and a heap (Android 17, target 37), with a native part for sleeping. There is no capacity and no `put`/`take`. |
| "Every enqueue wakes the looper." | Only when `needWake` is true — new earliest head while blocked, or the earliest eligible async message behind a barrier. |
| "Async messages are higher priority." | They are *barrier-immune*. Without an active sync barrier an async message has no advantage at all. |
| "The queue drops messages under load." | A live queue has no capacity-based dropping or backpressure; it can grow until jank/OOM. A queue that is quitting rejects new sends instead. |

### 8 · ✅❌ Pros & cons
| Property | ✅ Benefit | ❌ Cost |
|---|---|---|
| Sorted linked list (classic) | No extra object per insert; the first message that may run sets the length of the sleep | Slow with many waiting messages, and one lock for all threads |
| `epoll` + `eventfd` sleep | No busy-spin while idle; input/vsync/messages share one wait | Requires JNI + a native peer (`mPtr`); not testable in pure JVM |
| Sync barrier | Frame work preempts stale app work without priorities | `@hide`; invisible in stack traces; causes "late timer" mysteries |
| Unbounded | No capacity rejection while the queue is live | No backpressure — a spamming producer is only visible as jank/OOM |

### 9 · 🎯 When to use / avoid
| Use | Avoid — use instead |
|---|---|
| Reading `Looper.myQueue().isIdle` / `addIdleHandler` for deferred non-critical init | Deferring startup work with `postDelayed(…, 500)` → use `IdleHandler` or `Lifecycle` callbacks, which have real semantics |
| `Handler.createAsync()` in a library that must render during traversals | Marking your own messages async "for speed" → it only bypasses barriers and weakens ordering |
| A single coalescing message (`removeMessages(WHAT); sendEmptyMessageDelayed(WHAT, 16)`) for rapid updates | One `postDelayed` per list item → about *n²* steps in the classic queue |

### 10 · 🔍 How to observe it
- Perfetto with the `view` and `sched` categories shows the frame (`Choreographer#doFrame`) and whether the main thread was running or asleep. It does not draw the barrier. If a posted job waits while the thread sleeps before a frame, suspect one.
- `Looper.getMainLooper().setMessageLogging { … }` prints `>>>>> Dispatching to Handler(...) {callback} what=…`, giving you the target class of every queued item.
- ANR traces show `nativePollOnce` at the top of a *healthy* idle main thread; anything else at the top is your culprit.

### 11 · 📚 References
- `MessageQueue`: <https://developer.android.com/reference/android/os/MessageQueue>
- `MessageQueue.IdleHandler`: <https://developer.android.com/reference/android/os/MessageQueue.IdleHandler>
- The new queue in Android 17: <https://developer.android.com/about/versions/17/changes/messagequeue> · <https://android-developers.googleblog.com/2026/02/under-hood-android-17s-lock-free.html>
- AOSP source (barrier + `needWake` logic): <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/MessageQueue.java>

---

## `Message` and the object pool

### 1 · In one line
A `Message` is the envelope each job travels in. Android keeps up to 50 used envelopes and hands them out again, so that posting a job usually creates no new object.

### 2 · The problem it solves
Every `post`, every touch and every frame needs a `Message`, thousands of times a minute. Creating an object is cheap, but each one becomes rubbish that the garbage collector must clear, and on early Android versions that clearing stopped the whole app for a visible moment.

So `Message` has a **pool**: a small store of used envelopes. `Message.obtain()` takes one from the store, or creates one if the store is empty. After a job has run, the Looper wipes its envelope and puts it back.

You meet the pool when you break its rule, which is that an envelope belongs to the queue once you have sent it. The example breaks it by sending the same one twice.

### 3 · Example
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

### 4 · Why it was designed this way
The store is one chain of messages for the whole process, linked through the `next` field that each message already has, so it needs no memory of its own. It is limited to 50, so an app that sends 10,000 messages in a burst does not keep 10,000 envelopes for ever. Beyond 50, `recycleUnchecked()` simply drops the message on the floor and lets the GC take it. That is the honest trade-off: the pool covers the ordinary rate and does not promise zero garbage.

### 5 · 🏗️ How it works internally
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

### 6 · ⚠️ Caveats & gotchas
- `Message.obj` and `Message.data` are strong references retained for the *entire* delay. Delayed messages carrying bitmaps, `Cursor`s, or Activity-scoped objects are a real leak class, distinct from the Handler leak.
- `msg.data` maps to `getData()` and allocates a `Bundle` lazily; `peekData()` observes without allocating. Prefer `what`/`arg1`/`arg2` for primitives.
- A `Message` sent via `Messenger` to another process is parcelled: `obj` must be a framework `Parcelable` (not an app class) and `replyTo` carries the reply `Messenger`. In-process rules do not apply.
- `handler.obtainMessage(...)` is preferable to `Message.obtain(handler, ...)` only for readability — both hit the same pool.
- Never keep a reference to a `Message` after sending it. Once handled, it has been wiped and may already carry somebody else's job, so whatever you read from it is wrong.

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
- `Looper.dump()` (see `Handler`) prints the waiting messages as text. For the objects themselves, a heap dump can reveal retained `Message` instances and their `target`/`obj` chains when diagnosing a leak.

### 11 · 📚 References
- `Message`: <https://developer.android.com/reference/android/os/Message>
- `Message.obtain()`: <https://developer.android.com/reference/android/os/Message#obtain()>
- AOSP source (`MAX_POOL_SIZE`, `recycleUnchecked`): <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/Message.java>

---

## Choreographer and frame scheduling

### 1 · In one line
`Choreographer` waits for the display's tick and then runs everything a frame needs, in a fixed order: input, animations, layout and drawing.

### 2 · The problem it solves
You want to slide a box across the screen. The obvious way is a timer:

```kotlin
fun step() {
    box.translationX += 4f
    main.postDelayed({ step() }, 16)
}
```

It stutters. The display shows a new picture every 16.7 ms, and your timer fires every 16 ms or a bit later, so sometimes two steps fall into one picture and sometimes none does. On a 120 Hz phone the box moves only on every second picture. And if one step is late, the box falls behind for good, because the code counts steps and not time.

Two things are missing: a signal that says "a new picture is starting", and one shared time for everything in that picture. The display's signal is called **vsync**. `Choreographer` listens for it, and gives every animation in the frame the same timestamp. It also fixes the order. Touches are read first, animations move next, and layout and drawing come last, so that a frame never draws a position that is about to change.

Android has done this since version 4.1. `ValueAnimator` and Compose animations are built on it, so you use it directly only for a custom animation loop or to measure frames.

### 3 · Example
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

### 4 · Why it was designed this way
Two design choices carry the value:

1. **One clock per frame.** Every `FrameCallback` in a frame receives the same `frameTimeNanos`, taken from the vsync, so an animation's position does not depend on how long an earlier callback took. If each callback read `System.nanoTime()` itself, two things meant to move together would drift apart. The internal commit phase may correct the recorded frame time after a large overrun, which is why it exists as a separate final phase.
2. **Priority without priorities.** The queue has no notion of importance. The frame uses the two tools from the `MessageQueue` section: a *sync barrier* stops ordinary messages, and an *async* flag lets the frame's own message pass.

### 5 · 🏗️ How it works internally
One frame, from the request to the pixels. `SurfaceFlinger` is the system process that puts all windows together on the display, and the **RenderThread** is a second thread in your app that sends the recorded drawing commands to the graphics chip.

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
- Budgets: 60 Hz ≈ **16.7 ms**, 90 Hz ≈ **11.1 ms**, 120 Hz ≈ **8.3 ms** for *everything* — input, animation, layout, draw, and RenderThread sync.
- **Relation to coroutines.** `Dispatchers.Main` posts async messages, so a `launch(Dispatchers.Main)` resumption is barrier-immune but is **not** frame-aligned. To align with frames use `withFrameNanos { }` (Compose) or `Choreographer.postFrameCallback`. `Dispatchers.Main.immediate` runs inline when already on main and can avoid another queue hop; whether that changes the current frame still depends on the UI framework's current phase.

### 6 · ⚠️ Caveats & gotchas
- A `FrameCallback` is **one-shot**. Forgetting to re-post stops your animation; re-posting from inside `doFrame` and then also from elsewhere doubles your callback rate.
- Work done in `doFrame` runs *inside* the frame budget. A 6 ms callback on a 120 Hz display has already consumed 72% of the budget before layout starts.
- The refresh rate is not constant: adaptive-refresh displays switch between 60/90/120 Hz, and `frameTimeNanos` deltas change accordingly. Never hard-code 16.7 ms.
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

## WorkManager

### 1 · In one line
WorkManager keeps a list of jobs in a database inside your app and has Android run them when their conditions are met. The list survives the end of the process, an app update and a restart of the phone.

### 2 · The problem it solves
The opening showed the need: a photo has to be sent although the user has left and the process may be gone. The record of the job must be stored first, and running it comes second.

You could build this yourself with a database table and the system's scheduler. Early apps did, and had to handle a different scheduler on each Android version, retries, waiting for a network, and restarts of the phone. WorkManager is that code, written once. For each job it stores the class to run, a small amount of input, the conditions, the number of attempts so far, and what must finish before it.

A job moves through a few states, and most confusion clears up once you can name them:

- **ENQUEUED**: written down, waiting for its conditions or for its next attempt.
- **BLOCKED**: waiting for another job that must finish first.
- **RUNNING**: `doWork()` is executing.
- **SUCCEEDED**, **FAILED** or **CANCELLED**: finished. A periodic job never succeeds for good; it goes back to ENQUEUED for the next period.

`Result.retry()` sends a job from RUNNING back to ENQUEUED with a delay that grows each time. `Result.failure()` ends it, along with everything that was waiting for it.

The example is the production version of the opening's worker. It adds five things: a dependency supplied by Hilt, a limit on attempts, a notification for a long upload, the manifest entries this needs, and a test that does not have to wait for a real network. If you do not use Hilt, parts 3 and 4b are not needed.

### 3 · Example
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

        // Long-running WorkManager work uses SystemForegroundService. From Android 12 the
        // promotion is refused (ForegroundServiceStartNotAllowedException, which is an
        // IllegalStateException) when the job starts while the app is in the background.
        // Then go on as an ordinary job, which has about 10 minutes.
        try {
            setForeground(getForegroundInfo())
        } catch (notAllowed: IllegalStateException) {
            Log.w("sync", "running without a foreground service", notAllowed)
        }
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

### 4 · Why it was designed this way
The central decision is **write it down first, schedule it second**. Every enqueue is a database transaction that completes before the system's scheduler hears of the job. The guarantees follow from that:

- Process death loses nothing, because the row survives.
- Reboot loses nothing, because a `BOOT_COMPLETED` receiver inside the library rebuilds jobs from the table.
- Retry and backoff are computed from persisted `runAttemptCount` and `backoffPolicy` columns rather than in-memory state.
- Constraints are stored, so the library can re-evaluate them when the device state changes rather than needing the OS to remember them.

The price is a database write for each job, and no promise about *when* it runs. That is why WorkManager is meant for work that can wait, and is the wrong tool for anything with a deadline.

### 5 · 🏗️ How it works internally
The parts, from the top. A **`WorkSpec`** is the database row for one job. A **scheduler** decides who will start it: `GreedyScheduler` runs a job at once if your app is alive and the conditions are already met, and `SystemJobScheduler` registers it with Android's own `JobScheduler`, so that it can start your app later.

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

**One job through a bad night, step by step.** The brackets show the row in the database.

1. **The app calls `enqueueUniqueWork("sync", KEEP, request)` while offline.** `[ENQUEUED, attempts 0, needs a network]`. The row is saved, and only then is a job registered with Android. If the app crashes after the first and before the second, nothing is lost, because the row is found again at the next start.
2. **The phone is locked and goes into its deep sleep.** The row does not change. Android ends the app's process. Two copies of the plan remain: the row in the database, and the job in the system.
3. **The phone allows a short period of background work, and there is a network.** Android starts the app and calls WorkManager's service, which marks the row `[RUNNING, attempts 1]` *before* calling `doWork()`. A job that crashes the app every time is therefore still counted. (Inside the worker, `runAttemptCount` is 0 on this first run. It says how many attempts came before.)
4. **The server answers 503, and the worker returns `Result.retry()`.** `[ENQUEUED, attempts 1, not before 30 s from now]`. The delay is computed from the stored count, so it is right even if the process dies in between.
5. **At the next chance the server answers 200, and the worker returns `Result.success()`.** `[SUCCEEDED]`. Jobs that were waiting for this one may start, and any screen that observes it is told.

If the server had saved the data in step 4 and only the answer was lost, step 5 sends it a second time. The `batchId` lets the server notice that.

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

- **Constraints** (`Constraints.Builder`): `setRequiredNetworkType` (`CONNECTED`, `UNMETERED`, `NOT_ROAMING`, `METERED`, `TEMPORARILY_UNMETERED`), `setRequiresCharging`, `setRequiresDeviceIdle` (API 23+), `setRequiresBatteryNotLow`, `setRequiresStorageNotLow`, plus content-URI triggers.
- **Policies.** `ExistingWorkPolicy`: `REPLACE` (cancel existing, enqueue new), `KEEP` (no-op if existing work is running/enqueued), `APPEND` (chain after, and *fail/cancel* if the prerequisite failed), `APPEND_OR_REPLACE` (chain after, but start fresh if the prerequisite failed or was cancelled). `ExistingPeriodicWorkPolicy`: `KEEP`, `UPDATE` (updates the spec while preserving enqueue time), and `CANCEL_AND_REENQUEUE` (the clearer replacement for deprecated `REPLACE`; resets the schedule).
- **Chaining.** `beginWith(a).then(b).then(c).enqueue()` writes `Dependency` rows; `WorkContinuation.combine(listOf(cont1, cont2))` joins branches. Output `Data` of a parent becomes input of the child (merged by an `InputMerger`, `OverwritingInputMerger` by default).
- **Expedited work.** `setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)` maps to `JobInfo.setExpedited(true)` on API 31+; on older releases WorkManager falls back to a foreground service, which is why an expedited `CoroutineWorker` must implement `getForegroundInfo()`.
- **Hilt wiring** — all parts are required (see the example below): `@HiltWorker` + `@AssistedInject` on the Worker, `HiltWorkerFactory` injected into a `Configuration.Provider` on your `Application`, and **removal of `androidx.work.WorkManagerInitializer` from `androidx.startup.InitializationProvider`** in the manifest so App Startup does not initialise WorkManager with the default factory first. Omissions fail at runtime, either during WorkManager lookup or Worker construction.
- **Watching it.** Version 2.12.0 (September 2026, `minSdk` 24) adds experimental listeners on `Configuration.Builder` for worker start, finish, stop and uncaught exceptions, and a `work-analytics` artifact that records how long each job ran and how often it was tried.
- **Testing.** `WorkManagerTestInitHelper.initializeTestWorkManager(context, config)` installs WorkManager with the `Configuration` you supply; use a `SynchronousExecutor` there when the test needs inline execution. `getTestDriver(context)` returns a `TestDriver` whose `setAllConstraintsMet(id)`, `setInitialDelayMet(id)`, and `setPeriodDelayMet(id)` drive scheduler state deterministically instead of sleeping.

### 6 · ⚠️ Caveats & gotchas
- **`Data` is 10,240 serialized bytes, not 10,240 characters.** The check happens when the `Data` is serialized, throwing `IllegalStateException`. Keys, types, and array headers all count.
- **`enqueueUniquePeriodicWork` with `KEEP` is a common cause of "my changed schedule was ignored"** — the existing spec wins forever. Use `UPDATE` when the request's parameters changed.
- **Periodic work has no guaranteed alignment.** The 15-minute interval is a *floor*; Doze, buckets, and batching mean the real spacing drifts and can be hours in the `rare` bucket.
- **`setExpedited` is a request, not a grant.** Quota is per app and per bucket; `RUN_AS_NON_EXPEDITED_WORK_REQUEST` is the graceful degradation, while `DROP_WORK_REQUEST` cancels the request when quota is unavailable.
- **Cancellation is cooperative.** `onStopped()` / coroutine cancellation must actually stop your work; a `CoroutineWorker` that ignores cancellation keeps running until the OS kills the process.
- **OEM battery managers.** Several vendors kill background processes or clear jobs on swipe-away regardless of AndroidX guarantees. WorkManager persists and reschedules, but it cannot override vendor policy; design for eventual, not prompt, delivery.
- **`getWorkInfoByIdFlow` observation from a UI scope stops when the UI stops.** Do not treat the observer as the mechanism that completes the work.
- **`enqueue` returns before the row is saved.** The write happens on a background thread. A `BroadcastReceiver` that returns at once may lose the job, because its process can be ended straight away. Call `goAsync()`, wait for the returned `Operation`, and then call `finish()`. Chapter 15's [receiver example](15-crash-anr-and-observability.md#anrs) shows it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "WorkManager runs work in the background immediately." | It runs when constraints, quota, and Doze permit. `GreedyScheduler` opportunistically runs eligible work while the process is alive; the system scheduler provides durable wake-up and rescheduling. |
| "It replaces `AlarmManager`." | Only for *deferrable* work. Anything user-facing and time-critical needs an exact alarm — WorkManager offers no timing guarantee. |
| "Periodic work runs exactly every 15 minutes." | 15 minutes is the minimum interval, not a promise. Expect drift and batching. |
| "It guarantees execution." | It guarantees the *request survives*: process death, app upgrade, and reboot. Execution still requires the device to allow it. |
| "A `CoroutineWorker` gets a free foreground service." | `setForeground()` requires a notification, the `SystemForegroundService` manifest type on API 34+, and the relevant permissions. It is subject to the same FGS restrictions and type quotas, so on Android 12+ it throws when the worker starts in the background. Catch that, or the job fails for good. |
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

## Power management & background limits

### 1 · In one line
While nobody is using the phone, Android delays background work and runs it in groups. An app that is rarely opened gets less time than one used every day, and a hidden app may be given no processor time at all.

### 2 · The problem it solves
You schedule a sync every fifteen minutes and test it at your desk. The logs show 10:00, 10:15, 10:30. A user reports that her data is hours old. Both are right: your phone was awake and on a charger, and hers was in a bag.

Three independent mechanisms are at work, and each asks a different question.

- **Doze** asks about the *phone*. When the screen has been off for a while and the phone is unplugged and lying still, it goes into a deep sleep. The network is cut off for apps, and their jobs and ordinary alarms wait. Now and then the phone wakes for a short **maintenance window** and lets everybody's waiting work run together. The longer it lies still, the rarer the windows.
- **App Standby Buckets** ask about the *app*. Android sorts apps by how recently and how often the user opens them, from *active* to *restricted*. The lower the bucket, the less time the app's jobs may use.
- **The freezer** asks about the *process*. When your app is hidden and has nothing it is allowed to be doing, Android may keep it in memory but give it no processor time. Its timers and coroutines stop where they are.

Two examples show what the numbers mean. A sync job takes 30 seconds, and the app is in the *working set* bucket, where jobs may use about 10 minutes in any 4 hours. That is enough for 20 runs in 4 hours, more than the 16 that a fifteen-minute period needs. Move the same app to *rare*, with 10 minutes in 24 hours and no network, and most of the 96 runs a day cannot happen. No code of yours changed. The user simply stopped opening the app.

You cannot switch any of this off for an ordinary app. The design that works is to write the job down, let it run late, and have the app catch up when it is opened.

### 3 · Example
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
            // RefreshWorker fetches news and needs no input. (SyncWorker above would
            // fail here, because nobody gives it a batch id.)
            PeriodicWorkRequestBuilder<RefreshWorker>(interval.toMinutes(), TimeUnit.MINUTES)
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
adb shell dumpsys battery unplug                 # pretend the USB charger is not there
adb shell dumpsys deviceidle force-idle          # enter Doze now
adb shell dumpsys deviceidle step                # advance the Doze state machine
adb shell dumpsys deviceidle unforce             # back to normal

adb shell am set-standby-bucket <package> rare   # active|working_set|frequent|rare|restricted
adb shell am get-standby-bucket <package>

adb shell dumpsys jobscheduler | grep -A 20 <package>   # quota + constraint state

adb shell dumpsys battery reset                  # when done: report the real battery again
```

### 4 · Why it was designed this way
The platform deliberately chose **deferral over denial**. Doze does not cancel your work; it batches it into periodic *maintenance windows* so many apps are serviced in one radio wake-up, which is dramatically cheaper than N independent wakeups. Buckets then add a usage-based gradient rather than a binary allow/deny, so a daily-used app is barely affected while an app opened once a year is effectively dormant. The exact schedule is kept vague on purpose. If it were known, apps would be written to beat it, so Android publishes approximate limits and may change them.

### 5 · 🏗️ How it works internally
**Doze.** Screen off + unplugged + stationary for a while → the device enters deep idle. Network access is suspended, **wake locks** (requests to keep the processor running) are ignored (both except for an app that is running a foreground service), `AlarmManager` alarms are deferred (except `setAlarmClock` and rate-limited while-idle alarms), and jobs/syncs are deferred. Periodically the device wakes into a **maintenance window** where deferred work runs; the windows become less frequent the longer the device stays idle. Moving the device exits deep idle. API 24 added **Light Doze**, which applies after the screen has been off while unplugged without requiring the device to be stationary.

**App Standby Buckets** (`UsageStatsManager`): **Active**, **Working set**, **Frequent**, **Rare**, **Restricted**, plus **Never** (installed but never launched — device-managed, effectively no background execution). Published approximate limits:

| Bucket | Regular jobs | Expedited jobs | Alarms | Network |
|---|---|---|---|---|
| **Active** | ~20 min per rolling 60 min | ~30 min per rolling 24 h | No limit | Unrestricted |
| **Working set** | ~10 min per rolling 4 h | ~15 min per rolling 24 h | 10 per hour | Unrestricted |
| **Frequent** | ~10 min per rolling 12 h | ~10 min per rolling 24 h | 2 per hour | Unrestricted |
| **Rare** | ~10 min per rolling 24 h | ~10 min per rolling 24 h | 1 per hour | **Disabled** |
| **Restricted** | once per day, ≤10 min | ~5 min per rolling 24 h | 1 per day | **Disabled** |
| **Never** | No published minute quota; severe restrictions until first launch | No published quota | Severely restricted | Severely restricted |

> 🟡 These are documented as *approximate guidelines*, not guarantees; device state (charging, screen on) can supersede them, and Google states the values may change between releases. Since Android 16 the quota is charged even for jobs started while the app was top or running a foreground service, and *active* has a limit; before that it had none.

**Background-start restrictions by API level:**

| API | Restriction |
|---|---|
| 26 | Background **service** starts blocked; most implicit broadcasts no longer delivered to manifest receivers |
| 29 | Background **activity** starts blocked (with a narrow allowlist: visible window, recent user interaction, etc.) |
| 31 | Background **foreground-service** starts blocked (`ForegroundServiceStartNotAllowedException`) |
| 34 | FGS types mandatory; `JobService` callback ANRs |
| 36 | Job quota charged even to top-started and FGS-backed jobs |

**Cached-app freezer.** Introduced in **Android 11 / API 30** and progressively tightened. Android 12 added queuing for async Binder transactions to frozen processes; Android 14 more consistently disallows background work shortly after a process becomes cached. A frozen process gets **no CPU at all**: your `Handler.postDelayed` does not fire, your coroutine does not resume, and your socket read cannot complete in app code until the process is thawed.

While the phone is *charging*, jobs have no time limit except in the *restricted* bucket. While your app is *visible*, neither jobs nor alarms are limited.

**There is no general escape hatch.** `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` is Play-policy restricted and user-revocable; foreground services and user-initiated jobs are valid only for their documented, user-visible cases. For ordinary background work, accepting deferral and persisting intent is the strategy that scales across releases and OEMs.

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
| "A foreground service exempts me from everything." | It raises process importance and makes work visible; the service itself keeps its network and wake locks in Doze. But your app's jobs and ordinary alarms still wait, the API 36 job quota still counts, and some types time out from API 35. |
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
- `adb shell dumpsys jobscheduler` shows per-app quota consumption and why a job is not ready. In the app, `JobScheduler.getPendingJobReasons(jobId)` (API 36) gives the reason, `getPendingJobReasonsHistory(jobId)` (API 36) the recent ones, and `getPendingJobReasonStats()` (API 37) how long each kept the job waiting.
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

## Services & foreground services

### 1 · In one line
A **service** is a part of your app without a screen. A **foreground service** is one that shows a notification while it works, and in return Android lets it go on after the user leaves the screen. ([Chapter 06](06-app-components-manifest-resources.md) covers how services are declared and bound; this section is about choosing.)

### 2 · The problem it solves
A user starts exporting a video and switches to another app. The export will take ten minutes, and she expects it to continue. A coroutine in the ViewModel may be stopped. WorkManager may wait. This work has begun, and the user knows about it.

Android's bargain for this case is visibility in exchange for permission. The service shows a notification that cannot be missed, and while it does, the system treats the process as important.

It was not always a bargain. Until Android 8 an app could start a plain background service and run unseen for as long as it liked, and many did. Android could not tell a music player from a tracker. It then removed background services for hidden apps and kept two honest forms: work the user can see, and work whose time the system chooses.

Because the visible form is powerful, each Android version has closed another way of misusing it. You must say what *type* of work it is, you usually cannot start it from the background, and some types are limited in time. Most crashes with foreground services come from one of those rules, so the first table under *How it works internally* is worth knowing by heart.

Note what a service is *not*. It is not a thread. All its callbacks run on the main thread, so the example still starts a coroutine for the export.

### 3 · Example
```kotlin
// The place that starts the work decides how it runs, because it knows what the user did.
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
            // API 31+: we were in the background. Degrade honestly instead of crashing.
            // (A used-up dataSync quota shows itself later, in the service.)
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
    private var latestStartId = 0

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        latestStartId = startId
        val id = intent?.getStringExtra(ExportCoordinator.EXTRA_ID)
        // MUST happen within 5 s of startForegroundService(), on every start path,
        // including one where the intent or its extra is missing.
        try {
            ServiceCompat.startForeground(
                this,
                NOTIFICATION_ID,
                buildProgressNotification(0),
                ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC,   // must match the manifest
            )
        } catch (e: IllegalStateException) {
            // API 35+: the 6-hour dataSync quota is used up. The system learns the type
            // only here, so ForegroundServiceStartNotAllowedException is thrown here.
            id?.let { enqueueDurableExport(it) }
            stopIfIdle()
            return START_NOT_STICKY
        }
        if (id == null) { stopIfIdle(); return START_NOT_STICKY }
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
                    stopIfIdle()
                }
            }
        }
        return START_NOT_STICKY   // we re-enqueue explicitly; no silent restarts
    }

    // With the id of the newest start, a request that is still on its way is not lost.
    private fun stopIfIdle() {
        if (activeExports.isEmpty()) stopSelf(latestStartId)
    }

    // API 35+: called when the 6-hour dataSync limit is reached. We then have a few
    // seconds to call stopSelf(). Not calling it is a crash.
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

### 4 · Why it was designed this way
**Visibility buys privilege.** The process gets the importance level `PROCESS_STATE_FOREGROUND_SERVICE`, so it is less likely to be killed. In exchange the user sees it, the manifest declares its type, and Google Play can check the permission that goes with that type.

The short deadline for `startForeground()` exists because a service that was started as "foreground" and then never showed itself was exactly the abuse the API was meant to end. The six-hour limit in Android 15 exists because `dataSync` had become the new way to run for ever.

### 5 · 🏗️ How it works internally
**The two failure modes people conflate:**

| Situation | Exception | Why |
|---|---|---|
| You called `startForegroundService()` but the service did not call `Service.startForeground()` in time (documented as **5 s** for years, now as "a few seconds"; plan for 5) | `RemoteServiceException$ForegroundServiceDidNotStartInTimeException` — a **crash**, not an ANR | The system promoted your process on the promise you would show a notification; you did not |
| The *start itself* is not allowed — app in background (API 31+), or the type's quota is exhausted (API 35+) | `ForegroundServiceStartNotAllowedException` | Nothing was promoted. The background case throws at `startForegroundService()`; the quota case throws inside the service at `startForeground()`, because only there does the system learn the type |

`RemoteServiceException` subclasses are delivered by the system rather than thrown by your own call, so a `try/catch` around `startForeground()` does not catch them. `ForegroundServiceStartNotAllowedException` **is** catchable at the attempted start/promotion and is the one you should handle by degrading to a permitted mechanism.

**Version timeline that actually changes your code:**

| API | Change |
|---|---|
| 26 | Background service starts removed; `startForegroundService()` + the 5 s `startForeground()` deadline introduced |
| 31 | Foreground services generally cannot be **started** from the background; `ForegroundServiceStartNotAllowedException` |
| 34 | **Foreground service types mandatory** in the manifest, with type-specific permissions (`FOREGROUND_SERVICE_DATA_SYNC`, `FOREGROUND_SERVICE_CAMERA`, `FOREGROUND_SERVICE_MICROPHONE`, …) and a documented set of allowed use cases per type. New type `shortService` for a critical task of up to about 3 minutes: it needs no type permission, calls `onTimeout` when the time is up, and ends in an **ANR** if you do not stop |
| 35 | **`dataSync` and `mediaProcessing` each get 6 cumulative hours per rolling 24 h** while backgrounded. At the limit the system calls **`Service.onTimeout(startId, fgsType)`**; you have a few seconds to `stopSelf()` or the system throws. Quotas are tracked **separately per type** and reset when the user brings the app to the foreground. Starting another service of an exhausted type throws `ForegroundServiceStartNotAllowedException` |
| 35 | A receiver for `BOOT_COMPLETED` may no longer start a service of type `dataSync`, `camera`, `mediaPlayback`, `phoneCall`, `mediaProjection` or `microphone` (apps with `targetSdk` 35+) |
| 36 | Job execution quota is charged even for jobs started while the app was *top* or running a foreground service — the previous "start it while visible and run forever" pattern no longer works |
| 37 | A hidden app can play audio, take audio focus or change the volume only with a foreground service (not `shortService`). With `targetSdk` 37 that service must have been started while the app was visible or by a user action. An app with the exact-alarm permission is excused from that second condition for alarm sounds (`USAGE_ALARM`). Otherwise playback fails **silently** and a focus request returns `AUDIOFOCUS_REQUEST_FAILED` |

**`ServiceInfo.FOREGROUND_SERVICE_TYPE_*`** must be declared in the manifest `<service android:foregroundServiceType="...">` **and** passed to `startForeground(id, notification, type)` (or `ForegroundInfo` from a `CoroutineWorker`). A mismatch throws.

### 6 · ⚠️ Caveats & gotchas
- **The 5-second deadline covers every start path**, including the one where `onStartCommand` receives a `null` intent after a `START_STICKY` restart. Promote first, validate second.
- **`START_STICKY` restarts your service with a `null` intent** and no original extras. If the work is durable, that is WorkManager's job, not `START_STICKY`'s.
- `stopSelf()` without a `startId` can discard a start you have not handled yet. `stopSelf(startId)` stops only if that start is still the newest. With several jobs running at once, count them and call it when the last one ends, as the example does.
- On API 35+, **`dataSync` quota is consumed by wall-clock runtime while backgrounded**, not by CPU. An idle-but-running service still burns the budget.
- From Android 13 the user can swipe away the notification of a foreground service, and the service goes on. On older releases it stays. Do not rely on it as a permanent place for controls.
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
| Network in Doze | ✅ Kept while the service is in the foreground | Your app's jobs and ordinary alarms are still held back, so do not wait for one inside the service |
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
- FGS troubleshooting, including `shortService`: <https://developer.android.com/develop/background-work/services/fgs/troubleshooting>
- Background audio in Android 17: <https://developer.android.com/about/versions/17/changes/bg-audio>
- `ForegroundServiceStartNotAllowedException`: <https://developer.android.com/reference/android/app/ForegroundServiceStartNotAllowedException>
- FGS types required in Android 14: <https://developer.android.com/about/versions/14/changes/fgs-types-required>
- Android 8.0 background execution limits: <https://developer.android.com/about/versions/oreo/background>
- Bound services: <https://developer.android.com/develop/background-work/services/bound-services>
- Cross-chapter: [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) for `MediaSessionService`, `mediaPlayback` foreground services, `AudioFocus`, and background streaming.

---

## AlarmManager

### 1 · In one line
`AlarmManager` runs a piece of your app at a chosen time, even if the app is not running and the phone is asleep. An *exact* time is reserved for things the user has asked to be told about, and needs a permission.

### 2 · The problem it solves
A medicine reminder is set for 08:00. WorkManager might run it at 08:40, which makes it useless. A `delay()` in a coroutine dies with the process. Only the system itself can promise a time, because only the system is still there at 08:00.

You hand it a time and a **`PendingIntent`**: a sealed request ("send this broadcast to my app") that Android keeps and sends for you later, in your app's name. At 08:00 the system wakes the phone, starts your process if necessary and delivers the broadcast to your receiver, which shows the notification.

The power to wake a sleeping phone was misused, so it now has degrees:

- An **inexact** alarm needs no permission. Android 12 and later deliver it within an hour of the time you gave, or later if the phone is saving power.
- An **exact** alarm needs a permission that the user can refuse or withdraw, unless your app is an alarm clock, timer or calendar.
- An **alarm clock** (`setAlarmClock`) is exact, shows an icon to the user, and is never delayed.

Before you ask for an exact alarm, ask whether the user would notice ten minutes. For "sync at night" the answer is no, and that is a job for WorkManager. The first function below contains three bugs that a quick test does not show.

### 3 · Example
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
     subject to Google Play policy. USE_EXACT_ALARM does not exist on API 31-32, so such
     an app adds SCHEDULE_EXACT_ALARM with android:maxSdkVersion="32" for those two. -->
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

<receiver android:name=".BootReceiver" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

### 4 · Why it was designed this way
The API's shape is a decade of the platform progressively narrowing an over-used capability:

- **API 19 (KitKat):** `set()` and `setRepeating()` became **inexact** for apps targeting 19+, because exact repeating alarms across thousands of apps were a measurable battery cost. Exactness moved to the explicitly named `setExact()`.
- **API 23 (Doze):** the while-idle variants (`setAndAllowWhileIdle`, `setExactAndAllowWhileIdle`) were added *with* a limit per app. Google's current table gives 7 per hour during Doze, so they cannot serve as a frequent timer.
- **API 31:** `SCHEDULE_EXACT_ALARM` became a **special-access permission** the user can revoke, because exact alarms had become the standard workaround for background limits.
- **API 33:** `USE_EXACT_ALARM` was added as a **normal** (auto-granted, non-revocable) permission for apps whose *core function* is an alarm clock, timer, or calendar; Google Play policy restricts it to those categories.

The result: exactness is available, but you must declare — in the manifest and to Play — that you are one of the few apps that legitimately need it.

### 5 · 🏗️ How it works internally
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
| `set()` | ❌ inexact for targetSdk 19+ | none | Never early. On API 31+ normally within one hour after the time you gave |
| `setWindow(type, trigger, window, pi)` | ❌ within a window | none | With `targetSdk` 31+, a window under 10 minutes is usually stretched to 10 |
| `setRepeating()` | ❌ inexact for targetSdk 19+ | none | 🔵 Prefer a `PeriodicWorkRequest` |
| `setExact()` | ✅ | `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | Still deferred by Doze |
| `setExactAndAllowWhileIdle()` | ✅ | same | Fires during Doze, subject to the while-idle rate limit |
| `setAndAllowWhileIdle()` | ❌ | none | Inexact but Doze-permitted, same rate limit |
| `setAlarmClock(AlarmClockInfo, pi)` | ✅ | `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | **The user-visible alarm.** Shows in system UI and is exempt from Doze deferral |
| `setExact(type, trigger, tag, OnAlarmListener, handler)` | ✅ | none | **Listener alarm** — an in-process callback, no `PendingIntent`. API 37 adds the same form for `setExactAndAllowWhileIdle` |

**Permissions, precisely:**
- **`SCHEDULE_EXACT_ALARM`** (API 31+) is *special access*: no runtime dialog, the user toggles it in Settings, and it can be revoked at any time. On fresh Android 14+ installs for apps targeting API 33+ it is **denied by default**. Call `alarmManager.canScheduleExactAlarms()` before **every** exact schedule, send users to `Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM` if you genuinely need it, and listen for `AlarmManager.ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` to reschedule when it is granted. Scheduling without it throws `SecurityException`. When it is taken away, Android stops your app and cancels its exact alarms, and no broadcast tells you. So also check and reschedule when the app starts.
- **`USE_EXACT_ALARM`** (API 33+) is a *normal* permission: granted at install and not user-revocable, but Play restricts it to qualifying alarm/timer/calendar apps. Other apps that can justify exact alarms must declare `SCHEDULE_EXACT_ALARM` on API 31+ and handle its special-access flow. Choose one model; do not present `USE_EXACT_ALARM` as a generic API-33 replacement.

**Durability.** Alarms live in the system's alarm service, keyed by `PendingIntent` equality (`Intent.filterEquals`: action, data, type, package/component, categories — **extras are not compared**). They are **cleared on reboot**, so anything that must survive one needs a `RECEIVE_BOOT_COMPLETED` receiver that rebuilds them from storage. **Listener alarms (`OnAlarmListener`) die with the process** — they need no permission precisely because they offer no durability.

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
| Delivery | Works even when the app process is dead (`PendingIntent`) | The woken receiver gets ~10 s, and the phone may sleep again as soon as it finishes |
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

## JobScheduler

### 1 · In one line
`JobScheduler` is the part of Android that WorkManager hands its jobs to. It wakes the phone once and runs the waiting jobs of many apps together.

### 2 · The problem it solves
Ten apps want to sync "when there is Wi-Fi". Without a common scheduler, each watches the network itself and wakes the phone for its own check. That is ten wake-ups for one event.

`JobScheduler` moves the *condition* into the system. Each app says what it needs, and Android watches once, wakes once and runs all ten. It also holds the **wake lock** (the request that keeps the processor on) while your job runs, so your app cannot forget to release it. And it can say no: while the phone is dozing, or when your app has used up its time, the job waits. Having this in place is what allowed Android 8 to take away background services and most broadcasts.

You will rarely call it yourself, since WorkManager does so and adds a database, chains and tests. It is still worth reading about for two reasons. Its limits are WorkManager's limits, and its output is what you read when a job does not run. There is also one kind of job that WorkManager does not offer: the **user-initiated data transfer**, for a large download or upload that the user has just asked for.

The first version below shows the misunderstanding that causes most bugs here. `onStartJob` runs on the main thread, and returning `true` means "I am still working", not "it went well".

### 3 · Example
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
<!-- A job that asks for a network needs this when targetSdk is 34 or higher. -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<service
    android:name=".TransferService"
    android:permission="android.permission.BIND_JOB_SERVICE"
    android:exported="false" />
```

### 4 · Why it was designed this way
Two structural choices explain most of its behaviour:

1. **Constraints are declarative and system-owned.** You describe *when work may run*, never *when it will*. That is what makes cross-app batching possible — the system wakes once and runs everyone's "needs unmetered network" jobs together.
2. **Callbacks are asynchronous by contract.** `onStartJob()` returns a `boolean` meaning "am I still working?", and the system holds a wakelock until you call `jobFinished()`. This lets the system track your work without owning your threading — but it also means the callbacks themselves must be trivially fast, which is why Android 14 turned slow callbacks into explicit ANRs instead of silent stalls.

### 5 · 🏗️ How it works internally
- **`JobInfo.Builder(jobId, ComponentName)`** describes the work. Constraints include `setRequiredNetworkType`/`setRequiredNetwork`, `setRequiresCharging`, `setRequiresDeviceIdle`, `setRequiresBatteryNotLow`, `setRequiresStorageNotLow`, `setPeriodic(interval[, flex])`, `setMinimumLatency`, `setOverrideDeadline`, `setPersisted(true)` (needs `RECEIVE_BOOT_COMPLETED`), `setBackoffCriteria`, `addTriggerContentUri`, `setExpedited(true)`, and `setUserInitiated(true)`.
- **`jobId` is app-scoped, and scheduling with an existing id replaces the previous job.** That is the deduplication mechanism; there are no unique names. From API 34, `scheduler.forNamespace("my-library")` gives a library ids of its own.
- **`JobService.onStartJob(params)` and `onStopJob(params)` run on the main thread.** `onStartJob` returning `true` means "work continues on a thread I own; keep the wakelock until I call `jobFinished(params, wantsReschedule)`". Returning `false` means "already done". Forgetting `jobFinished()` holds a system wakelock until the job times out — a classic battery bug.
- **`onStopJob(params)`** is the system taking the job away (constraint lost, quota exhausted, doze). Returning `true` asks for a reschedule under the backoff policy. On API 31+, `params.getStopReason()` reports *why* (`STOP_REASON_TIMEOUT`, `STOP_REASON_CONSTRAINT_CONNECTIVITY`, `STOP_REASON_QUOTA`, `STOP_REASON_DEVICE_STATE`, …) — the single most useful diagnostic in this API.
- **Job cap: 100 scheduled jobs per app before API 31, raised to 150 from API 31+** (expedited jobs count toward the limit). Exceeding the distinct-job cap can throw `IllegalStateException`; do not model each queue item as its own platform job.
- **Quota**: runtime is charged against the app standby bucket's rolling window (see [Power management](#power-management--background-limits)). Android 16 additionally applies quota to jobs started while the app was *top* or while running a foreground service, which previously ran unmetered.
- **Android 14 (API 34)** introduced explicit ANRs, for apps with `targetSdk` 34 or higher, when `onStartJob()` or `onStopJob()` do not return promptly, and added **user-initiated data-transfer jobs**: `setUserInitiated(true)` with the `RUN_USER_INITIATED_JOBS` permission and a required network. It must be scheduled while the app is visible (or in one of a few documented exceptions), starts as soon as its conditions are met, and may run longer than ordinary jobs. It must call `JobService.setNotification(...)` **within 10 seconds** of `onStartJob()`, or the system triggers an ANR and stops the job. For one large transfer that the user is waiting for, this is now the better choice than a `dataSync` foreground service, whose time is limited. Below API 34, fall back to a long-running worker.
- **Expedited jobs** (`setExpedited(true)`) run promptly with a relaxed doze posture, but draw on a separate, smaller quota and cannot be periodic or carry a deadline.

### 6 · ⚠️ Caveats & gotchas
- **The `BIND_JOB_SERVICE` permission on the `<service>` is mandatory.** Without it the system refuses to bind and your job never runs, with only a logcat line to tell you.
- `setPersisted(true)` requires `RECEIVE_BOOT_COMPLETED` and survives reboot. A force-stop cancels scheduled execution until the user launches the app again; persistence is not permission to escape force-stop.
- `setOverrideDeadline(0)` makes the job immediately overdue, so its declared constraints no longer need to be satisfied; Doze, quota, and other system policy can still defer it. It is a common accidental battery drain.
- `jobId` collisions between your app and a bundled SDK silently cancel each other. If you ship a library, use a namespace (API 34+) and reserve an id range for older versions.
- The 10-second `setNotification()` deadline for user-initiated jobs is measured from job start, not from your first coroutine resumption.
- **Keep the `JobParameters` and always call `jobFinished()`.** From Android 16, a job whose parameters were garbage collected without that call is stopped with `STOP_REASON_TIMEOUT_ABANDONED`, and an app that does this often has its jobs run less.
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

## Notifications

### 1 · In one line
A notification is a message your app leaves with the system, which shows it outside your app. The user decides whether each kind may appear and how loud it is.

### 2 · The problem it solves
The export from the last section must be visible, and the reminder must be heard. Both are notifications, but the user may want one silent and the other loud.

Before Android 8 the *app* chose the loudness of each notification, and the only defence was to block the app completely. **Channels** changed that. You sort your notifications into kinds ("Uploads", "Reminders"), give each kind a channel and suggest its importance once, when you create it. From then on the setting belongs to the user, and your code cannot raise it again.

Since Android 13 a freshly installed app must also *ask* before it can post at all. If the user says no, `notify()` does nothing and reports no error. The commonest "my notification does not appear" bugs are, in order: the permission was not granted, the channel was never created, and the user has silenced the channel.

### 3 · Example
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

### 4 · Why it was designed this way
Two design choices drive everything else. First, **importance belongs to the channel, not to the notification**. The user's decision has to outlast a single message, and an app must not be able to reopen it, so after creation your code cannot change it. Second, **tapping a notification must go where it says it goes** — the API 31 ban on notification *trampolines* (a `PendingIntent` into a `BroadcastReceiver`/`Service` that then starts an Activity) removes an unnecessary detour, which made the app feel slow after a tap, and stops apps from using the tap to run hidden work.

### 5 · 🏗️ How it works internally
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
Firebase Cloud Messaging lets your server send a short message to a phone and wake your app. Use the wake-up to put a job in WorkManager's list, not to do the job. ([Chapter 20](20-firebase-and-play-services.md) covers FCM in full.)

### 2 · The problem it solves
A chat app has to learn about new messages while it is closed. It could ask the server every minute, but that is 1,440 wake-ups a day, nearly all of them for nothing, and every other app would do the same.

With FCM the phone keeps **one** connection open for all apps, held by Google Play services. When your server has news, it sends a small message through that connection. Android starts your app if necessary and calls `onMessageReceived()`.

You then have only a few seconds. If you start downloading forty photos there, Android may stop the process halfway. So the method does two things: it reads which conversation changed, and it queues a worker that fetches it.

### 3 · Example
```kotlin
class AppMessagingService : FirebaseMessagingService() {

    // Runs on a background thread, with a short window. Do the minimum.
    override fun onMessageReceived(message: RemoteMessage) {
        when (message.data["type"]) {
            "sync" -> WorkManager.getInstance(this).enqueueUniqueWork(
                "fcm-sync",
                ExistingWorkPolicy.KEEP,          // coalesce a burst into one sync
                OneTimeWorkRequestBuilder<RefreshWorker>()   // fetches whatever is new
                    .setInputData(workDataOf("messageId" to message.messageId))
                    .setConstraints(
                        Constraints.Builder()
                            .setRequiredNetworkType(NetworkType.CONNECTED)
                            .build()
                    )
                    .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
                    .build(),
            ).result.get()   // wait until the row is saved; we are not on the main thread
            else -> Notifications.showFrom(this, message)
        }
    }

    // The address of this installation. Called at start-up from time to time, and when the address
    // changes (reinstall, restore, data clear). A server that never hears of it cannot reach the app.
    override fun onRegistered(installationId: String) {
        WorkManager.getInstance(this).enqueueUniqueWork(
            "upload-push-address",
            ExistingWorkPolicy.REPLACE,
            OneTimeWorkRequestBuilder<RegistrationWorker>()
                .setInputData(workDataOf("installation_id" to installationId))
                .setConstraints(
                    Constraints.Builder()
                        .setRequiredNetworkType(NetworkType.CONNECTED)
                        .build()
                )
                .build(),
        ).result.get()   // saved before we return, as above
    }
}

// ❌ BROKEN: a long sync inside onMessageReceived. The process can be stopped
//    mid-flight; there is no retry, no constraint, and no durability.
// override fun onMessageReceived(m: RemoteMessage) = runBlocking { repository.fullSync() }
```

Like every service, `AppMessagingService` must be declared in the manifest, here with the intent filter `com.google.firebase.MESSAGING_EVENT` and `android:exported="false"`. `onRegistered` needs `firebase-messaging` 25.1.0 or newer and one more line: `<meta-data android:name="firebase_messaging_installation_id_enabled" android:value="true" />` inside `<application>`. The address it delivers is the **Firebase installation ID**. In older code you will find `onNewToken` and a **registration token** instead. That way is deprecated but still works, and an installation uses one of the two. [Chapter 20](20-firebase-and-play-services.md#-beginner-mental-model--60-second-intuition) builds the whole path, from the first address to the first message.

### 4 · Why it was designed this way
FCM distinguishes **notification messages** (the `notification` payload — Google's code displays them when your app is in the background, and your `onMessageReceived` is not called) from **data messages** (`data` only — delivered to `onMessageReceived` when delivery succeeds). This split exists so that the common case (show a message) needs no code of yours, while the case that needs logic (sync, decrypt, deduplicate) is explicit. Message **priority** is the second lever: `normal` messages are held during Doze; `high` priority can wake the device and is metered — if they often lead to no notification, FCM lowers their priority. (🧪 A new request format, `AndroidConfigV2`, was a preview in December 2026. There you name the *kind* of message, and the urgency follows from it. [Chapter 20](20-firebase-and-play-services.md#cloud-messaging-fcm) describes it; use the format above until it is stable.)

### 5 · 🏗️ How it works internally
Play services holds a persistent connection, receives the message, and passes it to your app via an intent, starting your process if necessary. There the FCM library, which is part of your app, either calls your `onMessageReceived` or shows the notification itself. (For some urgent notification messages Play services does the showing, without starting your app. FCM calls that *delegation*.)

| Payload | App in foreground | App backgrounded / not running |
|---|---|---|
| `notification` only | `onMessageReceived` | **The FCM library or Play services posts the notification; your function is not called** |
| `data` only | `onMessageReceived` | `onMessageReceived` (process started if needed) |
| both | `onMessageReceived` (full message) | Posted in the same way. `data` reaches you only if the user taps, in the launch intent's extras |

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

### 6 · ⚠️ Caveats & gotchas
- **A `notification` payload does not run your code** when the app is backgrounded — so any "sync on push" logic attached to it never executes. Use `data`-only messages for logic.
- **Delivery is best-effort.** FCM is not a transport with guarantees; design for missed and duplicated messages, and dedupe on `RemoteMessage.getMessageId()`.
- **`KEEP` can lose the last push.** If a message arrives while the worker is running, after it has asked the server, `KEEP` ignores the new request and the news waits for the next push. Let the worker check once more before it finishes, or use `APPEND_OR_REPLACE`, which runs again afterwards.
- **`normal` priority + Doze = arbitrary delay.** If the payload is user-visible and time-critical, it must be `high`.
- **The address can change without anybody noticing.** Upload it whenever `onRegistered` reports it, even if it is the same as before, and again when a user signs in. If one upload failed and you never repeat it, that phone gets no messages any more.
- **Devices without Play services** (some regions, some OEMs, AOSP builds) never receive FCM at all — a periodic WorkManager sync is the fallback, not an optimisation.
- **Force-stopped apps receive nothing** until the user launches the app again.
- On API 33+, posting the resulting notification still requires `POST_NOTIFICATIONS`.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "FCM guarantees delivery." | It is best-effort, with TTL and collapse keys. Build for loss and duplication. |
| "`onMessageReceived` runs on the main thread." | It runs on a background thread — but with a short window, so it still must not block on real work. |
| "High priority means fast for everyone." | High priority is metered against user-visible outcomes; abuse degrades your app's delivery. |
| "Notification messages are just data messages with a UI." | With a `notification` payload and the app in the background, **`onMessageReceived` is not called**. |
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

## Exercises

**1. Almost fixed.** Someone changes the opening counter to `@Volatile var likes = 0` and leaves the rest. Does it print 200000? Why?

**2. Choose the tool.** For each, name the tool and the reason: (a) filter a list of 5,000 contacts as the user types; (b) back up new photos while the phone is charging and the network is not paid by the megabyte; (c) ring at the end of a 25-minute focus timer, with the screen off; (d) turn-by-turn directions while the phone is in a pocket; (e) refresh the inbox when a mail arrives; (f) save a draft when the user presses Back.

**3. Predict the order.** This runs in `onCreate`. In which order are the letters printed, and what is certain about C?

```kotlin
val main = Handler(Looper.getMainLooper())
main.postDelayed({ print("A") }, 100)
main.post { Thread.sleep(300); print("B") }
main.postDelayed({ print("C") }, 50)
print("D")
```

**4. Count the threads.** A pool has a core size of 2, a maximum of 6 and an `ArrayBlockingQueue(10)`. Twenty tasks of one minute each arrive at once. How many run, how many wait, and how many are rejected? What changes with a `LinkedBlockingQueue()`?

**5. Review this worker.** It compiles and passes a quick test. Find four problems.

```kotlin
class ChargeWorker(c: Context, p: WorkerParameters) : CoroutineWorker(c, p) {
    override suspend fun doWork(): Result = try {
        val cart = inputData.getString("cartJson")!!       // the whole cart
        api.charge(cart)                                   // takes the money
        Result.success()
    } catch (e: Exception) {
        Result.retry()
    }
}
// WorkManager.getInstance(context).enqueue(OneTimeWorkRequestBuilder<ChargeWorker>()…)
```

**6. Two safe numbers.** `checking` and `savings` are both `AtomicInteger`. `transfer(n)` runs `checking.addAndGet(-n)` and then `savings.addAndGet(n)`. Each step is atomic. What can another thread see, and how do you prevent it?

**7. "It never syncs."** A tester's phone has not synced for two days. `adb shell am get-standby-bucket com.example.app` prints `40`. (10 is active, 20 working set, 30 frequent, 40 rare, 45 restricted.) The job needs a network. Explain what you see, and say what you would change.

**8. Build it and break it.** Write the photo upload from the opening with a fake `upload()` that calls `delay(20_000)` and logs its start and end. Kill the app in each of these states and write down what you expect *before* you look: waiting for a network; in the middle of `delay`; after success. For the second, use *Force stop* in Settings, then open the app again.

<details>
<summary>Answers</summary>

**1.** Not reliably. `@Volatile` makes each write visible to the other thread, but `likes++` is still a read, an addition and a write, and both threads can read 41 before either writes. It repairs visibility, and the bug is atomicity. Use `AtomicInteger` or a lock.

**2.** (a) A coroutine on `Dispatchers.Default`: it is processor work, and useless once the screen is gone. (b) WorkManager with the constraints `UNMETERED` and `setRequiresCharging(true)`. In practice that is often at night on Wi-Fi, but neither is promised. (c) `AlarmManager`, exact, because the user is waiting for that minute. A coroutine's `delay` stops when the phone sleeps. (d) A foreground service of type `location`. (e) FCM, which queues a worker. (f) Neither the ViewModel's scope nor a worker is the first choice: save while the user types, so that nothing is left to do on Back.

**3.** D, B, C, A. D is printed at once, because `onCreate` is itself a job on the main thread and nothing else can run until it ends. B is due at time 0. C was due at 50 and A at 100, but the main thread is asleep inside B until at least 300, so both are late, and they run in the order they were due. For C, only "not before 50 ms" is certain.

**4.** Two start on core threads, ten wait in the queue, and four more threads start, which reaches the maximum of six. The remaining four are rejected: 6 + 10 + 4 = 20. With an unlimited queue, two run and eighteen wait. The maximum of 6 is never reached.

**5.** First, it is not idempotent. If the charge succeeds and the process dies before the result is stored, the customer is charged again. Send an order id that the server recognises. Second, the cart may exceed the limit of 10,240 bytes for input data. Store it and pass its id. Third, it retries on *every* exception, including a refused card or a bug, for ever. Retry only on network failures and limit the attempts. It also catches `CancellationException`, which should be rethrown. Fourth, `enqueue` is not unique, so a double tap creates two jobs. And one more for discussion: a payment the user is waiting for should probably not be deferrable work at all. Do it on screen, and use the worker only to finish or check an attempt that was interrupted.

**6.** Another thread can read between the two steps and find that the money has left one account and not reached the other. Atomic operations do not combine into one. Use one lock around the transfer *and* around reading both, or keep both numbers in one immutable object inside an `AtomicReference` or `MutableStateFlow` and replace it in one step.

**7.** The app is in the *rare* bucket: the user hardly opens it. Its jobs may use about ten minutes in 24 hours, and its network access is disabled, so a job that needs a network waits. Nothing is broken. Accept long gaps, make the app sync when it is opened, and send a high-priority push for news the user really wants to see. Confirm with `adb shell am set-standby-bucket com.example.app active` and watch the job run. Then try it on a phone that is not plugged in, since charging lifts most limits.

**8.** Waiting for a network: the job is still in the database and runs later. In the middle: *Force stop* ends the process and also cancels the app's scheduled jobs until the user opens it again. Then WorkManager finds the row marked RUNNING, puts it back and runs it from the start, so you see a second start line. After success: nothing runs.

</details>

---

## Precise definitions

A reference list, to come back to. The last column names the mistake each one prevents.


| Term | Precise definition | Senior-level trap |
|---|---|---|
| **Thread** | A `java.lang.Thread` on ART is 1:1 with a kernel task created by `pthread_create`. It has its own stack, its own `nice` value, and its own scheduler entity. | There are no green threads on ART. Every `Thread` you create is a kernel-visible resource. |
| **Looper** | A per-thread object holding one `MessageQueue`, stored in a static `ThreadLocal`, that runs a dispatch loop until its queue is told to quit. | A thread has 0 or 1 Loopers for its lifetime. You cannot move a Looper between threads or prepare a second one after quitting. |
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

🧠 **Structural insight:** every durable mechanism in this chapter is the same idea at a different scale — **reify the work as data, put it in an ordered store, and let an owner drain it**. `Handler` stores a `Message` in memory, drained by one `Looper`; WorkManager stores a `WorkSpec` in an app database; `JobScheduler` stores a `JobInfo` in `system_server`. Location determines lifetime: messages die with the process, both schedulers outlive the app process, WorkManager rebuilds after reboot, and a direct platform job crosses reboot only with `setPersisted(true)`.

---

## 🎤 Senior-level questions

- **Q: Why was the main thread designed as a `Looper` loop rather than a thread that returns after each event?**
  **A:** UI state is a large mutable object graph. Making it thread-safe would need locks on every field, with deadlock and priority-inversion risk on the one thread that must never stall. A single long-lived consumer thread gives *thread confinement*: no locks, no torn reads, deterministic ordering. The loop never returns because returning would end the app's ability to receive input — `ActivityThread.main()` ends with `Looper.loop()` and only unwinds at process death.

- **Q: Why was `MessageQueue` a time-sorted singly-linked list instead of a ring buffer or priority heap, and why did Android 17 change it?**
  **A:** In the classic design, taking the next job is a single step, insertion preserves timestamp/FIFO ordering with no separate node structure, and framework queues are expected to stay short. A ring buffer does not naturally encode "deliver at time T"; a heap improves asymptotic insertion but complicates stable ordering, arbitrary `removeMessages` scans, and the barrier scan for the first eligible async message. It favoured a small, simple structure over speed with many messages. What outgrew it was mainly the single lock: a background thread inserting could block the main thread and cost a frame. For apps targeting API 37 on Android 17, senders push onto a lock-free stack, and the Looper alone moves messages into a min-heap, so insertion is logarithmic and nobody waits for a lock. Code that reflected on `mMessages` now finds `null`.

- **Q: How do sync barriers and async messages actually work, and who uses them?**
  **A:** `MessageQueue.postSyncBarrier()` inserts a message with a **null `target`**. When `next()` reaches it, it stops considering synchronous messages and scans forward for the first message with `isAsynchronous() == true`. `ViewRootImpl` posts a barrier when it schedules a traversal, and `Choreographer` posts its scheduling messages as async — so frame work can run ahead of ordinary posts. The barrier is removed by token in `removeSyncBarrier()`. Public opt-ins are `Handler.createAsync(looper)` and `Message.setAsynchronous(true)`; they bypass barriers, not ordinary timestamp ordering, and indiscriminate use can interfere with frame ordering.

- **Q: `Handler.postDelayed(r, 60_000)` in a `Fragment`. What exactly leaks, and for how long?**
  **A:** The `Message` stays in the main queue for at least 60 seconds of **uptime** (longer in wall time across deep sleep). `Message.target` → your `Handler` → (if non-static/lambda-capturing) the `Fragment` → its `View` hierarchy → the `Activity` `Context` → every bitmap in it. The chain is rooted in static `Looper.sMainLooper`, so the graph remains reachable after `onDestroyView()`. Fix: remove callbacks there, or use a non-inner handler with a `WeakReference`, or `viewLifecycleOwner.lifecycleScope`, which cancels automatically.

- **Q: Why did `AsyncTask` fail badly enough to be deprecated?**
  **A:** It encouraged non-static inner tasks that retained an `Activity`, silently swapped between parallel execution on early releases and serial execution from Honeycomb, lost a meaningful delivery owner across configuration change, and its process-wide serial executor became a bottleneck shared by unrelated callers. The lesson is not "callbacks are bad" — it is that an execution API must have a *lifecycle owner*, and `AsyncTask` had none.

- **Q: When does a `ThreadPoolExecutor` with `corePoolSize=2, maximumPoolSize=32` ever create the 3rd thread?**
  **A:** Only if the queue rejects the offer. `execute()` is: below core → new thread; else `queue.offer()` → if it succeeds, done; only if the offer **fails** does it grow toward max; only if that fails does the `RejectedExecutionHandler` run. With `LinkedBlockingQueue()` (unbounded) the offer never fails, so the pool stays at 2 forever and `maximumPoolSize` is dead configuration. If you want elasticity you need a bounded queue or a `SynchronousQueue`.

- **Q: Why is `Executors.newCachedThreadPool()` dangerous in an app?**
  **A:** It is `corePoolSize=0, maximumPoolSize=Integer.MAX_VALUE, SynchronousQueue`. Every submission that cannot hand off immediately creates a thread. A burst of 2,000 tasks tries to create 2,000 threads, each reserving stack; you get `OutOfMemoryError: pthread_create failed` — an OOM that has nothing to do with heap size, which is why it survives heap tuning and confuses people.

- **Q: `Data` bigger than 10 KB — what happens and what do you do?**
  **A:** `Data.MAX_DATA_BYTES` is **10,240 serialized bytes**; exceeding it throws `IllegalStateException` at build time, not at run time. The fix is architectural: `Data` is a *reference*, not a payload. Write the blob to a file or Room, pass the id/URI, and let the worker load it — which also makes the work correct across retries, because the payload cannot go stale inside a queued request.

- **Q: Production: "WorkManager never runs on some devices." Diagnose it.**
  **A:** Order of checks: (1) restricted bucket or force-stop — `am get-standby-bucket`; (2) unsatisfied constraint — inspect `dumpsys jobscheduler`; (3) OEM job clearing after swipe-away; (4) custom-init mismatch — removing `WorkManagerInitializer` without `Configuration.Provider` leaves WorkManager uninitialized, while retaining the initializer makes the default factory win before Hilt; (5) a stable unique name with `KEEP` still points at an `ENQUEUED`/`BLOCKED` chain. Log `WorkInfo` transitions; guessing is not diagnosis.

- **Q: Production: after adding a feature, jank appears on a screen that did not change. Thread count doubled. Explain.**
  **A:** A new library created its own pool (or you used `newCachedThreadPool`) and those threads are `THREAD_PRIORITY_DEFAULT`, i.e. the same nice value as the UI thread. The kernel now schedules them against the UI thread, so the frame callback loses CPU under load. Confirm with Perfetto and `adb shell ps -T`. Fix: have the `ThreadFactory` wrap each worker so `Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)` runs **inside the new thread**, and cap parallelism rather than adding another pool.

- **Q: `THREAD_PRIORITY_BACKGROUND` — what does it actually guarantee?**
  **A:** Nothing in percentage terms. It sets Linux nice **+10** and places the thread in Android's background scheduling group/cgroup with reduced weight. Under contention it receives a smaller share; on an idle device it can still run at full speed. It is relative scheduling policy, not a quota, and it cannot prevent priority inversion through a lock.

- **Q: `SCHEDULE_EXACT_ALARM` vs `USE_EXACT_ALARM` — which do you ship?**
  **A:** `USE_EXACT_ALARM` (API 33) is a *normal* permission granted at install with no user flow — but Google Play restricts it to apps whose core function is an alarm clock, timer, or calendar. Everything else uses `SCHEDULE_EXACT_ALARM` (API 31), a *special access* permission that is user-revocable and, on fresh Android 14 installs targeting API 33+, **denied by default**. So: check `AlarmManager.canScheduleExactAlarms()` every time, listen for `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`, and have an inexact fallback. If you find yourself wanting exact alarms for sync, you want WorkManager.

- **Q: Production: a service crashes with `ForegroundServiceDidNotStartInTimeException` only on slow devices.**
  **A:** You called `startForegroundService()` and then did work — a DI graph build, a disk read, a database open — before `startForeground()`. The budget (long documented as 5 seconds) is real time from the *start call*, and on a cold start with a contended disk you miss it. The exception is a `RemoteServiceException` delivered by the system, so wrapping your call in `try/catch` does nothing. Fix: promote before any blocking or expensive work on every start path, using an already-created channel and a cheap placeholder notification; enrich it afterwards. This differs from `ForegroundServiceStartNotAllowedException`, where the start or promotion is refused outright.

- **Q: Why does `Message.obtain()` exist if the JVM has a generational GC?**
  **A:** It predates a good Android GC and still matters at the tail: high message rates add young-generation pressure on the rendering thread. The pool caps at **50** — it is a burst absorber, not a memory-management scheme. It reduces allocation; it does not prevent GC. There are two distinct guards: `recycle()` on an in-use message immediately throws `"This message cannot be recycled because it is still in use."`; trying to enqueue an already-in-use message throws `"<msg> This message is already in use."`.

- **Q: Two apps, same requirement: "upload the user's photo when they tap Share." One uses a foreground service, one uses WorkManager. Who is right?**
  **A:** Both, for different products. If the user stays and watches progress, an FGS is honest and immediate. If the upload must survive leaving, process death, and reboot, WorkManager with a network constraint and unique work is correct. A long-running Worker can call `setForeground()` for visibility, but that uses WorkManager's `SystemForegroundService` and remains subject to the same API 35 `dataSync` quota and `onTimeout()` behavior.

- **Q: How do `Dispatchers.Main` and `Main.immediate` relate to the `Handler` machinery?**
  **A:** Android's `Dispatchers.Main` is a `HandlerContext` backed by an async main-Looper Handler; dispatch posts a `Runnable` message. `Main.immediate` can run inline when already on that Looper. A switch to plain `Main` generally queues when the current dispatcher differs (for example from `Main.immediate`), but `withContext` can avoid dispatch when the target context is already identical. Do not treat every `withContext(Main)` as a guaranteed hop.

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
- [ ] 🔴 **Hard rule:** Call `startForeground()` before blocking or expensive work on every `onStartCommand()` path, including a `null` restart intent. The budget of a few seconds is real time from `startForegroundService()`, and missing it is a system-delivered crash you cannot catch at the promotion call.
- [ ] 🔴 **Hard rule:** Catch `ForegroundServiceStartNotAllowedException` at every `startForegroundService()` call site (API 31+), and at `startForeground()` for types with a time limit (API 35+), and degrade to WorkManager rather than crashing.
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

You can now say why two threads corrupt a counter and choose a lock, an atomic or a single owner to stop it. You can move work off the main thread and back, and you can pick the tool that still finishes a job after the user has gone. When a job does not run, you know which limits to check.

**Next on the [README's route](README.md): [chapter 16](16-gradle-build-r8-delivery.md)**, which turns the app into a release. Come back to part 3 of this chapter with [chapter 14](14-performance-and-memory.md), when you start reading traces. The link below follows the file numbers.

**Previous:** [← 12 · Networking, Serialization & Images](12-networking-serialization-images.md) · **Index:** [README](README.md) · **Next:** [14 · Performance, Memory & Leaks →](14-performance-and-memory.md)
