# 15 · Crashes, ANRs & Observability

> Shipping an Android app is easy. *Operating* one is the hard part: you cannot attach a debugger to a user's phone, so every production failure has to be reconstructed from a stack trace someone else's device wrote to disk, a thread dump the system captured while your app was already hung, and a Play dashboard whose denominators are not the ones your SDK uses. This chapter is about the machinery that produces those artefacts, and how to read them.

**In this chapter:**
[Precise definitions](#precise-definitions) · [Crashes](#crashes-on-android) · [ANRs](#anrs) · [Reading an ANR trace](#reading-an-anr-trace) · [`ApplicationExitInfo`](#applicationexitinfo) · [`StrictMode`](#strictmode) · [Logging & Timber](#logging--timber) · [Crash reporting](#crash-reporting--crashlytics) · [Play Vitals](#play-vitals--android-vitals) · [Build your own reporter](#building-your-own-crash-reporter-a-mini-crashlytics) · [Analytics](#analytics--product-observability) · [Firebase Performance](#firebase-performance-monitoring) · [Debugging toolbox](#debugging-toolbox) · [Triage playbook](#on-call-triage-playbook) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Operating an Android app in production is like **investigating aircraft incidents using a flight-data black box (`ApplicationExitInfo`, Crashlytics disk reports, and `debuggerd` tombstones)**. You cannot sit in the cockpit with a live debugger attached to millions of user phones. When an unhandled JVM exception (**Crash**) or native memory violation (`SIGSEGV`) strikes, the cabin loses pressure immediately: your emergency recorder (`UncaughtExceptionHandler` or out-of-process `crash_dump`) has only milliseconds to scribble the last few cockpit actions (**breadcrumbs**) and stack frames onto fireproof flash storage before the process terminates—and that recording is only radioed back to headquarters **the next time the user boards and starts the plane**. An **ANR**, by contrast, is air-traffic control (`system_server`) calling the pilot over the radio ("user tapped the screen—acknowledge within **5 seconds**") and getting dead silence because the pilot (`Main Thread`) is locked in the lavatory waiting for a flight attendant (`Background Thread`) holding the only key (`synchronized` monitor or SQLite connection lock).

| Production Signal | Who Detects It | Where Evidence Lives | Play Vitals Bad-Behavior Threshold |
|---|---|---|---|
| **JVM Crash** (`Throwable`) | ART → `Thread.UncaughtExceptionHandler` chain | Crash SDK file in `filesDir` + `ApplicationExitInfo(REASON_CRASH)` | **1.09 %** of DAU globally / **8 %** per device model |
| **Native Crash** (`SIGSEGV`, `SIGABRT`) | Kernel signal → `debuggerd` / `crash_dump` via `ptrace` | `/data/tombstones/` protobuf + `ApplicationExitInfo(REASON_CRASH_NATIVE)` | Counted inside the **1.09 %** user-perceived crash rate |
| **User-Perceived ANR** | `InputDispatcher` (`system_server`) after **5 s** input timeout | `/data/anr/` dump via `SIGQUIT` (`SignalCatcher`) + `ApplicationExitInfo(REASON_ANR)` | **0.47 %** of DAU globally / **8 %** per device model |
| **Silent Process Kill** (`LMK` / Android 17 Limiter) | `lmkd` or cgroup v2 `MemoryLimiter` | `ApplicationExitInfo` (`REASON_LOW_MEMORY`, `REASON_MEMORY_LIMITER`) | Invisible to crash SDKs; surfaces as "app restarted itself" |

```mermaid
flowchart LR
  A[Device failure] --> B{Who observed it?}
  B -->|Runtime| C[UncaughtExceptionHandler]
  B -->|libc| D[debuggerd tombstone]
  B -->|system_server| E[ANR trace + DropBox]
  C --> F[Crash SDK file on disk]
  D --> F
  E --> G[ApplicationExitInfo on next start]
  F --> H[Upload on next cold start]
  G --> H
  H --> I[Symbolicate, group, alert]
  I --> J["Staged rollout: continue or halt"]
```

---

## Precise definitions

Most production arguments are really definition arguments. Pin these down first.

| Term | Precise definition | Why the sloppy version misleads |
|---|---|---|
| **Crash** | Process termination through Android's fatal uncaught-exception path or a fatal native signal. | "The app closed" also covers LMK kills, `finish()`, and user swipe-away — none of which are crashes. |
| **Non-fatal** | An exception you caught and *chose* to report (`recordException`). The process keeps running. | Non-fatals do not affect Play Vitals and do not prove the user was affected. Thousands of them drown the crash list. |
| **Exit** | The process ceased to exist, for any reason enumerated by `ApplicationExitInfo`. | A crash is one kind of exit. Most exits are perfectly normal cached-process reclamation. |
| **ANR** | The system observed that your app failed to complete a *specific system-dispatched operation* (input, broadcast, service start, provider publish, job callback) within that operation's timeout, and recorded it. | An ANR is not "the app was slow". It is a missed deadline on a system contract; a busy app that never receives input can be slow forever without an ANR. |
| **User-perceived ANR** | Currently, only `Input dispatching timed out` ANRs. This is the core vital Play ranks on. | Broadcast/service ANRs still hurt users but are counted separately and do not gate discoverability the same way. |
| **Jank** | A single frame that missed its presentation deadline (16.6 ms at 60 Hz, 11.1 ms at 90 Hz, 8.3 ms at 120 Hz). | Jank is per-frame and recoverable. Tens of thousands of janky frames can occur with zero ANRs. |
| **Frozen frame** | A frame that took longer than 700 ms to render, in Play Vitals terminology. | Feels like a hang, is *not* an ANR, and will never appear in an ANR dashboard. |
| **User-perceived crash rate (Vitals)** | Percentage of **daily active users** who experienced at least one crash while actively using the app. | Crashlytics' "crash-free users" uses a different window, a different denominator, and only counts crashes its SDK saw. The two numbers will never match. |
| **Tombstone** | The native crash report `debuggerd`/`crash_dump` writes to `/data/tombstones/`. Android 12+ also writes a protobuf form, which is the form exposed through `ApplicationExitInfo`. | It is not produced by your process; it is produced by a separate process that ptrace-attaches to yours. |
| **Breadcrumb** | A small, bounded, redacted event recorded during normal execution and attached to a later failure report. | It is not a log. Logcat is not uploaded; breadcrumbs are. Anything you put in one leaves the device. |

---

## Crashes on Android

### 1 · In one line
A crash is the runtime deciding your process cannot safely continue — and Android exposes one app-accessible global default hook that you must decorate rather than replace.

### 2 · The problem it solves
Plain Java lets a thread die from an uncaught exception while the JVM keeps running. On Android, a dead main thread leaves the window frozen; a dead background thread can leave shared state corrupt. In either case the still-live process keeps its system and kernel resources, so Android terminates the process instead of attempting partial recovery.

Android's answer, installed before any app code runs, is to make "uncaught exception" mean "this process dies, deterministically, and the system is told why". `RuntimeInit` sets that up in every forked process, which is why even a `Hello World` with no error handling produces a `FATAL EXCEPTION` block in logcat, a DropBox entry, and an `ApplicationExitInfo` record with `REASON_CRASH`.

### 3 · Why it was designed this way
Two constraints forced the design.

**Process isolation with shared system state.** Your process holds handles that live in `system_server`, `SurfaceFlinger`, and the kernel. A half-dead app leaks all of them. Fail-fast termination is the only way the system can reclaim them without inventing a per-resource liveness protocol.

**A single global hook.** `Thread.setDefaultUncaughtExceptionHandler` is `static` — there is exactly one slot for the entire process, shared by the platform, your crash SDK, your analytics SDK, and any vendor SDK. The ecosystem convention that emerged is therefore **decoration**: read the current handler, install yours, and forward to the one you replaced. An SDK that does not forward silently disables everything installed before it.

### 4 · 🏗️ How it works internally

**The JVM-side path, end to end.**

1. Zygote forks your process; `RuntimeInit.commonInit()` runs before `Application.onCreate()`. It installs *two* things: a **pre-handler** (`Thread.setUncaughtExceptionPreHandler`, a hidden platform API) whose only job is to write the `FATAL EXCEPTION` block to the crash log buffer, and the **default handler**, `KillApplicationHandler`.
2. A thread throws. `Thread.dispatchUncaughtException` runs the pre-handler first, then `getUncaughtExceptionHandler()`, which resolves to the per-thread handler if one was set, otherwise the `ThreadGroup`, which delegates to the default handler.
3. Because the pre-handler runs first and is not replaceable through the public app API, logcat normally shows the crash even when an app handler swallows it. That asymmetry is useful: a `FATAL EXCEPTION` with no SDK report is evidence of broken handler chaining or capture.
4. `KillApplicationHandler` calls `ActivityManager.getService().handleApplicationCrash(...)` with an `ApplicationErrorReport.ParcelableCrashInfo`. `AppErrors` in `system_server` decides whether to show the "app keeps stopping" dialog, writes a `data_app_crash` DropBox entry, and stores an `ApplicationExitInfo` record with `REASON_CRASH`.
5. The handler then calls `Process.killProcess(Process.myPid())` and `System.exit(10)`.

**Why chaining is not optional.** If you install a handler that does not forward, steps 4–5 do not run through the platform handler. Correct AMS attribution and process termination are no longer guaranteed, every SDK installed before you is disabled, and the process may linger with a dead main thread. Delegate first; `Runtime.getRuntime().halt(10)` is only the last resort when the previous handler is absent, throws, or unexpectedly returns. Unlike `System.exit()`, it skips shutdown hooks, which is what you want when state is already unsound.

**The native path.** libc's `debuggerd_init` installs process-wide handlers for `SIGSEGV`, `SIGABRT`, `SIGBUS`, `SIGILL`, `SIGFPE`, `SIGSTKFLT`, `SIGTRAP`, and `SIGSYS`, with `SA_ONSTACK`. `sigaltstack` state is per-thread, so the alternate stack is used only on threads for which one has actually been installed. The handler does almost nothing in-process: it hands off to a separate `crash_dump` process which `ptrace`-attaches, unwinds the crashing thread out-of-process, and writes a **tombstone** to `/data/tombstones/`. Out-of-process unwinding is the whole point — after memory corruption, in-process unwinding is exactly the code least likely to work.

**The taxonomy that actually dominates real crash dashboards.**

| Exception | Typical root cause | The non-obvious part |
|---|---|---|
| `NullPointerException` | Platform/Java interop returning `null` through a Kotlin non-null type | Kotlin may fail at a generated boundary check or at a later dereference, depending on how the platform type was inferred — inspect the deobfuscated source line rather than assuming the producer is on top |
| `IllegalStateException` | Fragment/lifecycle contract violations (`commit()` after `onSaveInstanceState`, `ViewBinding` accessed after `onDestroyView`) | Usually a *timing* bug that only reproduces under memory pressure or slow devices |
| `OutOfMemoryError` | Bitmap decode, unbounded cache, leaked Activities | The failing allocation is rarely the culprit; it is the last straw. Needs a heap dump, not a stack trace |
| `TransactionTooLargeException` | Binder's roughly 1 MB per-process transaction buffer is exhausted by in-flight data | The buffer is shared, so an innocent `Intent` can fail because another thread is mid-transaction |
| `NetworkOnMainThreadException` | Blocking network on the UI thread | Comes from the main thread's network policy/default target-SDK behavior, not the VM policy — it is deliberate enforcement, not a bug in the network stack |
| `WindowManager$BadTokenException` | Showing a dialog against a finished Activity's token | Common in async callbacks that outlive the Activity |
| `WindowLeaked` | Activity destroyed while a `Dialog`/`PopupWindow` is still attached | Logged by `WindowManagerGlobal`; on some paths it is a logged error rather than a fatal |
| `DeadObjectException` | The remote end of a Binder call died (subclass of `RemoteException`) | Catch it where an API actually exposes `RemoteException`; many framework facades translate Binder failure into a documented return value or runtime exception |
| `CursorWindowAllocationException` | A `CursorWindow` could not be allocated or filled (commonly a 2 MB window, but device/framework configuration can vary) | Caused by huge rows/blobs or leaked cursors as well as memory pressure — do not reduce it to one cause |
| `RemoteServiceException.ForegroundServiceDidNotStartInTimeException` | `startForegroundService()` without a prompt `startForeground()` call (the platform deadline is 5 s) | It is a **crash**, not an ANR — see the ANR section |

### 5 · Example
```kotlin
// 🔴 Broken — three separate bugs in two lines.
Thread.setDefaultUncaughtExceptionHandler { _, e ->
    Log.e("Crash", "ignored: ${e.message}", e)   // 1. logs the message (may contain PII)
}                                                 // 2. never forwards -> AMS never told
                                                  // 3. process lingers with a dead thread

// 🟢 Canonical — decorate, never replace.
fun interface CrashSink {
    fun writeSynchronously(thread: Thread, error: Throwable)
}

class ChainingCrashHandler(
    private val previous: Thread.UncaughtExceptionHandler?,
    private val store: CrashSink,
) : Thread.UncaughtExceptionHandler {

    // A crash inside the crash handler must not recurse forever.
    private val handling = AtomicBoolean(false)

    override fun uncaughtException(thread: Thread, error: Throwable) {
        if (handling.compareAndSet(false, true)) {
            try {
                store.writeSynchronously(thread, error)   // small, bounded, no network
            } catch (_: Throwable) {
                // Do not format or log another stack while the process may be out of memory.
            }
        }
        // Delegate first. If the delegate is absent, throws, or unexpectedly returns,
        // halt() is the last resort and deliberately skips untrusted shutdown hooks.
        try {
            if (previous != null && previous !== this) {
                previous.uncaughtException(thread, error)
            }
        } catch (_: Throwable) {
            // The VM ignores exceptions thrown by uncaught-exception handlers.
        }
        Runtime.getRuntime().halt(10)
    }

    companion object {
        fun install(store: CrashSink) {
            val previous = Thread.getDefaultUncaughtExceptionHandler()
            Thread.setDefaultUncaughtExceptionHandler(ChainingCrashHandler(previous, store))
        }
    }
}
```

Install order matters: initialise Crashlytics/Sentry **before** your own handler so that yours wraps theirs and theirs still wraps `KillApplicationHandler`.

### 6 · ⚠️ Caveats & gotchas
- **`OutOfMemoryError` reaches your handler with no memory to work with.** Anything that allocates — string building, `UUID.randomUUID()`, JSON encoding, opening a file — can throw again. Pre-allocate before the crash, not during it.
- **`StackOverflowError` reaches your handler with a nearly-full stack.** Deep call chains inside the handler will re-overflow.
- **A crash on a background thread still kills the process.** There is no "only that thread died" mode on Android.
- **The default handler is not literally universal.** A thread-specific handler can bypass it; a later SDK can replace it; native signals, ANRs, and system kills never enter it.
- **Root `launch` failures reach `CoroutineExceptionHandler` or the thread's uncaught-exception path on the current dispatcher thread.** The coroutine cause chain is usually more useful than the worker-thread name.
- **Native crashes never reach the JVM handler.** A SIGSEGV in a `.so` bypasses Java entirely; only a signal handler or the tombstone sees it.
- **`System.exit()` in a shutdown hook after a crash can deadlock**; use `halt()`.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "A `try/catch` around `onCreate` prevents crashes." | It converts a visible crash into an invisible corrupt state. The next NPE will happen somewhere unrelated and be undiagnosable. |
| "Setting the default handler means I get every crash." | You get every *JVM* crash on threads with no per-thread handler, and only if no later SDK replaced you without chaining. Native crashes, LMK kills, and ANRs are all invisible to you. |
| "`Runtime.halt()` and `System.exit()` are interchangeable." | `exit()` runs the shutdown sequence, including registered shutdown hooks; `halt()` does not. After an uncaught exception, hooks may deadlock or touch corrupt state. |
| "The crash dialog is what kills the app." | The process is killed by `KillApplicationHandler` regardless. The dialog is a separate `system_server` decision and is often suppressed. |
| "`WindowLeaked` is a crash." | It is logged by `WindowManagerGlobal` when an Activity is destroyed with a window still attached; the fatal variant is `BadTokenException` on the *next* attach. |

### 8 · ✅❌ Pros & cons
| Choice | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Chain to the previous handler | AMS attribution, DropBox entry, correct `ApplicationExitInfo` reason, other SDKs keep working | You cannot control what the successor does; a badly written vendor SDK can still hang the crash path |
| Persist context in the handler | Turns an anonymous stack trace into a diagnosable report | Every byte written extends the failure path; enforce a fixed, tested byte budget |
| Install a native signal handler | Captures failures that never reach Java in apps that ship native code | Async-signal-safety rules make it genuinely hard; a bad handler can corrupt or suppress the platform tombstone |
| Do nothing (platform default only) | Zero code, zero size, zero risk | You get a logcat line on a device you do not own; Play gives you aggregated clusters days later |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| A chaining handler for last-resort local persistence | A handler that swallows — use `CoroutineExceptionHandler` or a real `try/catch` at the actual failure site |
| `Thread.setDefaultUncaughtExceptionHandler` for process-wide capture | Per-thread handlers for app code — they silently bypass the default chain |
| Crashlytics/Sentry's own handler as the primary reporter | Writing a second full reporter alongside it — use `recordException` for the extra signal instead |
| Native signal handlers only if you ship `.so` files | Rolling your own unwinder — use Crashpad/Breakpad-derived tooling or a vendor NDK SDK |

### 10 · 🔍 How to observe it
```bash
adb logcat -b crash -v threadtime            # the dedicated crash ring buffer
adb shell dumpsys dropbox --print data_app_crash | head -100
adb shell ls -l /data/tombstones             # requires adb root or userdebug build
adb bugreport bug.zip                        # tombstones + ANR traces + dropbox, on user builds
$ANDROID_NDK/ndk-stack -sym app/build/intermediates/merged_native_libs/release/out/lib/arm64-v8a -dump tombstone.txt
```
In-app: `ActivityManager.getHistoricalProcessExitReasons()` (next section) is the only supported way to learn *after the fact* that the previous process crashed.

### 11 · 📚 References
- Uncaught-exception contract: <https://developer.android.com/reference/java/lang/Thread.UncaughtExceptionHandler> · <https://developer.android.com/reference/java/lang/Thread>
- Native crashes, `debuggerd`, tombstones: <https://source.android.com/docs/core/tests/debug/native-crash> · <https://developer.android.com/ndk/guides/ndk-stack>
- Crash vitals and thresholds: <https://developer.android.com/topic/performance/vitals/crash>
- Exception references: <https://developer.android.com/reference/android/os/TransactionTooLargeException> · <https://developer.android.com/reference/android/os/DeadObjectException> · <https://developer.android.com/reference/android/os/NetworkOnMainThreadException>
- Bug reports: <https://developer.android.com/studio/debug/bug-report>

---

## ANRs

### 1 · In one line
An ANR is not "the app was slow" — it is `system_server` recording that a *specific dispatched operation* blew a *specific timeout*, and each operation has its own clock.

### 2 · The problem it solves
The platform dispatches input events, broadcasts, service starts, provider publishes, and job callbacks into your process, then tracks whether each operation completes. Without deadlines, one wedged app could leave input pending indefinitely, hold an ordered broadcast queue, or leave component startup permanently incomplete.

ANR timeouts bound how long the relevant platform subsystem waits for your process to satisfy that contract. The dialog is only one possible consequence; recording the failure and allowing the system to recover or move on is the important part.

### 3 · Why it was designed this way
The timeouts are deliberately generous and deliberately *different per operation*, because the cost of a false positive differs. Input has the tightest budget (5 s) because a user is physically waiting. Background broadcasts get 60 s because nobody is watching and killing a legitimate sync would be worse than waiting.

Android 14 added a second dimension: the modern broadcast queue makes the broadcast deadline a **range** rather than a constant, extending it when the device is CPU-starved. The rationale is that a low-end device thrashing under memory pressure was generating ANRs that told developers nothing actionable — the app was fine, the device was not.

### 4 · 🏗️ How it works internally

**Detection is per-subsystem, not centralised.**

- **Input.** `InputDispatcher` (native, in `system_server`) publishes an event to your window's `InputChannel` and starts an "anr timer" for that connection. Your `Looper` drains the channel and the `InputConsumer` sends a *finished* signal back. If the dispatcher does not receive it in time, it calls up into `InputManagerService` → `ActivityManagerService.inputDispatchingTimedOut`.
- **Broadcast / service / provider / job.** `ActivityManagerService` posts a delayed message when it dispatches, and cancels it when your process reports completion over Binder. If the message fires first, `AppErrors.appNotResponding` runs.
- **Trace collection.** `appNotResponding` signals your process (and a set of "interesting" system processes) with `SIGQUIT`. ART's `SignalCatcher` thread — which exists in every process precisely for this — suspends all threads, walks each stack, and writes the dump. `system_server` collects it into `/data/anr/anr_<timestamp>` and a `data_app_anr` DropBox entry.

**The exact timeouts.**

| Operation | Through Android 13 | Android 14+ | Notes |
|---|---|---|---|
| Input dispatch | **5 s** | 5 s | The only kind counted as a **user-perceived ANR** by Play |
| Broadcast with `FLAG_RECEIVER_FOREGROUND` | **10 s** | **10–20 s**, widened under CPU starvation | "Foreground" = the *intent flag*, not your app's state |
| Broadcast without that flag | **60 s** | **60–120 s**, widened under CPU starvation | Applies to ordered and background-queue broadcasts |
| `Service.onCreate`/`onStartCommand`/`onBind` | **20 s** foreground / **200 s** background | same | "Foreground" here means the *process* importance |
| `ContentProvider` publish | **~10 s** | same | Blows up at cold start when a provider does I/O in `onCreate()` |
| `JobService.onStartJob`/`onStopJob` | a few seconds | same | Android 14 reports callback overruns as ANRs for apps targeting API 34+ |

These are AOSP/Pixel defaults used for diagnosis, not compatibility contracts; OEMs can tune several timeout values.

> 🔴 **The one that is not an ANR.** `startForegroundService()` followed by no `startForeground()` within the platform's **5 s** deadline causes a `RemoteServiceException.ForegroundServiceDidNotStartInTimeException` crash on current Android releases. The Vitals ANR page still groups this startup failure under ANR causes; operationally it lands in crash reporting, not as an ANR.

> 🔴 **Another timeout that ends as a crash.** For apps targeting Android 15/API 35+, `dataSync` and `mediaProcessing` foreground services share a budget of **6 hours per service type in a 24-hour period** while the app is in the background. The user bringing the app to the foreground resets the timer. At exhaustion the system calls `Service.onTimeout(int, int)`; failing to stop within a few seconds produces an internal `RemoteServiceException`, not an ANR.

> 🟡 **A second doc discrepancy worth knowing.** The Vitals ANR page phrases the broadcast timeout as "5 seconds if the app has any activity in the foreground". The platform constants are the ones in the table above (`BROADCAST_FG_TIMEOUT` / `BROADCAST_BG_TIMEOUT` in the AOSP broadcast queue), and the distinction they encode is `FLAG_RECEIVER_FOREGROUND` on the `Intent`, not your app's visibility. Treat the constants as authoritative and the doc sentence as a simplification.

**Where the traces are — and are not.** `/data/anr/` is owned by `system:system` with no world access. A normal app **cannot read its own ANR trace from disk**, on any release. The three supported routes are: `adb bugreport` (works on user builds), the Play Console ANR cluster view, and `ApplicationExitInfo.getTraceInputStream()` on API 30+.

> 🌍 **Real-world analogy:** An input-dispatch ANR is like a **drive-thru window timer with a freeze-frame security camera**. The moment a car pulls up to the speaker and orders (a touch event is dispatched to your window's `InputChannel`), a 5-second countdown starts for that oldest unacknowledged event. If the cashier (`Main Thread`) hasn't pressed the "order complete" button (`finishInputEvent`) when the 5-second buzzer sounds, the store manager (`system_server`) blows a whistle (`SIGQUIT`) that makes every employee in the building freeze in place (`SignalCatcher` stop-the-world thread suspend) so the security camera can photograph who is holding which kitchen key (`locked <0x08c5a7f8>`).

**Step-by-Step Dry Run: How an Input Dispatch Timeout Triggers an ANR Dump in `system_server`**

| Time / Step | `system_server` (`InputDispatcher` & `AMS`) | App Process (`main` thread & `SignalCatcher`) | Lock / Channel State | Why This Matters for Triage |
|---|---|---|---|---|
| **1 · `t = 0.0 s`** | User touches button; `InputDispatcher` writes `MotionEvent(DOWN)` to the window's socketpair (`InputChannel`), records a `WaitQueue` entry, and arms the **5 000 ms** dispatch timeout for that event | `main` thread just entered `SQLiteConnectionPool.waitForConnection()`, waiting on monitor `<0x08c5a7f8>` held by `DefaultDispatcher-worker-3` | `InputChannel` fd has unread bytes; `main` is `Blocked` (not polling `epoll_wait`) | The 5 s countdown measures **unacknowledged input**, not how long `main` has been blocked before the touch. |
| **2 · `t = 0.01 s – 4.99 s`** | Subsequent taps queue behind the head `WaitQueue` entry while the original 5 000 ms timer continues ticking down | `DefaultDispatcher-worker-3` is running a slow network call inside `db.withTransaction { ... }`, holding `<0x08c5a7f8>` | `main` remains `Blocked` on `<0x08c5a7f8>`; `utm` barely increases (`utm=4`) | Even though `main` is executing zero instructions (`utm=4`), the input acknowledgement cannot return over the `InputChannel`. |
| **3 · `t = 5.00 s`** | Timer expires → `InputDispatcher` invokes `InputManagerService` → `ActivityManagerService.inputDispatchingTimedOut()` → `AnrHelper.appNotResponding()` | Still blocked | ANR record created in `system_server` | Only input-dispatch ANRs count toward Play Vitals' **0.47 % user-perceived ANR** threshold. |
| **4 · `t = 5.02 s`** | `AppErrors` / `ProcessRecord` sends `SIGQUIT` (`kill -3`) to your app PID (and samples key system/hal processes) | Kernel delivers `SIGQUIT` to ART's dedicated `SignalCatcher` thread (`tid=3`) | `SignalCatcher` wakes up | Because `SignalCatcher` is a separate runtime thread, it can respond to `SIGQUIT` even when `main` is completely deadlocked. |
| **5 · `t = 5.05 s`** | `system_server` reads the dump over a pipe/file descriptor | `SignalCatcher` initiates a **stop-the-world runtime suspend**, walks every thread's stack and monitor table, and emits `waiting to lock <0x08c5a7f8>` (`main`) and `locked <0x08c5a7f8>` (`worker-3`) | All app threads frozen at the exact same instant | Stop-the-world suspension guarantees that the hex address `<0x08c5a7f8>` on `main` and `worker-3` refers to the exact same object at the same millisecond. |
| **6 · `t = 5.20 s`** | Writes `/data/anr/anr_<timestamp>`, appends `data_app_anr` to `DropBoxManager`, records `ApplicationExitInfo(REASON_ANR)` trace stream, and shows the "App isn't responding" dialog | Resumes (or dies if user taps **Close app**) | Trace persisted in `system_server` storage | On the *next* app launch, your code can read this exact trace via `ApplicationExitInfo.getTraceInputStream()` (API 30+). |

### 5 · Example
```kotlin
// 🔴 Broken — a "quick" foreground broadcast that is not quick.
class BlockingPushReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        // onReceive runs on the MAIN thread. The 10 s clock is already running.
        val payload = intent.getStringExtra("payload") ?: return
        database.messageDao().insertBlocking(payload)   // disk I/O + possible lock wait
        imageLoader.preloadBlocking(payload)            // network
    }                                                   // -> broadcast ANR under load
}

// 🟢 Fixed — acknowledge immediately, do the work under a scheduler that owns the deadline.
class EnqueuingPushReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val payload = intent.getStringExtra("payload") ?: return
        // Enqueue only a small identifier/payload and return promptly.
        WorkManager.getInstance(context).enqueue(
            OneTimeWorkRequestBuilder<IngestMessageWorker>()
                .setInputData(workDataOf("payload" to payload))   // Data is capped at 10,240 bytes
                .setConstraints(
                    Constraints.Builder()
                        .setRequiredNetworkType(NetworkType.CONNECTED)
                        .build()
                )
                .build()
        )
    }
}

// If you genuinely must finish before the process can be killed, use goAsync() — but it
// inherits the SAME broadcast timeout. It buys you a background thread, not more time.
class AsyncPushReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val result = goAsync()
        ioScope.launch {
            try { ingest(intent) } finally { result.finish() }   // must always be called
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`goAsync()` does not extend the timeout.** It moves work off the main thread while keeping the process alive; the 10 s/60 s clock is unchanged. Failing to call `finish()` can run the receiver into that timeout.
- **The main thread can be `RUNNABLE` and still ANR.** CPU starvation by your own background threads (or by another app) counts. Look at CPU usage in the ANR header, not only at the stack.
- **A `ContentProvider` that touches disk in `onCreate()` runs before `Application.onCreate()` is invoked.** Library auto-initialisers (including `androidx.startup`) are a classic cold-start ANR source.
- **`SharedPreferences.apply()` is not free at lifecycle boundaries.** `QueuedWork.waitToFinish()` is called from `ActivityThread` at `onPause`/`onStop`/service stops and *blocks the main thread* until every pending async write has flushed.
- **ANR traces are a snapshot taken after the timeout expired.** The thread may have moved on; a trace showing `main` idle means the block already cleared.
- **You cannot catch an ANR as an exception.** The supported app-facing evidence is post-hoc (`ApplicationExitInfo`) or externally collected; do not build recovery logic around an in-process "ANR callback".

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Foreground broadcast means my app is in the foreground." | It means the sender set `FLAG_RECEIVER_FOREGROUND` on the `Intent`. An app in the background receiving a foreground-flagged broadcast still gets the 10 s deadline. |
| "5 seconds is *the* ANR timeout." | 5 s is input dispatch only. Broadcast, service, provider, and job deadlines range from ~10 s to 200 s. |
| "I can read `/data/anr` and self-report ANRs." | Not from a normal app on any release. Use `ApplicationExitInfo`, bugreports, or Play. |
| "An ANR means the main thread was blocked for 5 s." | It means the *acknowledgement* did not arrive in 5 s. A main thread that is looping through a thousand fast messages never gets to the input event and ANRs while never blocking once. |
| "`startForeground()` timeout is an ANR." | On current Android it is a `RemoteServiceException.ForegroundServiceDidNotStartInTimeException` crash. |
| "Play's ANR rate and my SDK's ANR count should match." | Play collects authoritative system-side ANRs on all releases. Crashlytics only gets system-attributed ANRs through `ApplicationExitInfo` on Android 11+, while watchdog-based SDK signals are only suspicions; denominators also differ. |

### 8 · ✅❌ Pros & cons
| Approach to ANR data | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Play Vitals ANR clusters | System-collected, all Android versions, deduplicated, ties to the ranking signal | 1–2 day lag; sampled; no custom keys; no app-side context |
| `ApplicationExitInfo` + `getTraceInputStream()` | Exact platform attribution with the real trace, uploadable with your own context | API 30+, post-hoc only, requires the user to reopen the app, capped history (~16 records) |
| In-app watchdog | Fires while the process is alive, can capture your own state | False positives from debuggers, GC pauses, Doze and CPU starvation; costs a permanently running thread and a `Handler.post` every interval |
| `adb bugreport` in QA | Full traces plus system context, works on user builds | Manual, per-device, tens of MB per capture |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `WorkManager`/coroutines from `onReceive` | Blocking I/O in `onReceive` — the 10 s clock starts before your first line runs |
| `goAsync()` for sub-second follow-up work | `goAsync()` as a way to "get more time" — it gives none |
| `ApplicationExitInfo` as the primary in-app ANR source | A watchdog as the primary source — ship it in debug/internal builds first |
| `StrictMode` to catch main-thread I/O pre-production | Chasing ANRs only after Vitals flags them |
| Deferring provider/`androidx.startup` work | Doing disk or network work in `ContentProvider.onCreate()` |

### 10 · 🔍 How to observe it
```bash
adb shell am broadcast -a com.example.SYNC --receiver-foreground   # exercise the 10 s path
adb shell dumpsys activity processes | grep -A5 "ANR"
adb bugreport anr.zip                                              # contains /data/anr traces
adb shell dumpsys dropbox --print data_app_anr | head -200
```
Play Console → **Android vitals → ANRs**, filtered to *user-perceived*. Perfetto with the `android_anr` and `sched` data sources shows whether the main thread was blocked or merely starved of CPU.

### 11 · 📚 References
- ANR overview, rates, thresholds, and trace retrieval: <https://developer.android.com/topic/performance/vitals/anr>
- Diagnosis guide: <https://developer.android.com/topic/performance/anrs/diagnose-and-fix-anrs>
- Keeping the app responsive: <https://developer.android.com/topic/performance/anrs/keep-your-app-responsive>
- Android 14 behaviour changes (broadcast and FGS): <https://developer.android.com/about/versions/14/behavior-changes-all>
- Foreground services and the `startForeground()` deadline: <https://developer.android.com/develop/background-work/services/fgs>
- Android 15 foreground-service time budgets: <https://developer.android.com/develop/background-work/services/fgs/timeout>
- Broadcast queue constants in AOSP: <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/services/core/java/com/android/server/am/BroadcastConstants.java>

---
## Reading an ANR trace

### 1 · In one line
Find `"main"`, read its state, find the *lock it is waiting on*, then search the same file for the thread that `locked` that address — the culprit is almost never in the main-thread stack.

### 2 · The problem it solves
An ANR cluster in Play tells you "the main thread did not respond". That is useless on its own: the main thread is *always* the victim. The trace format exists to let you cross-reference monitor ownership across threads in a single frozen snapshot, which is the only way to attribute a hang to the code actually responsible.

### 3 · Why it was designed this way
The dump is produced by ART's `SignalCatcher` under a **stop-the-world suspension**, which is what makes cross-thread lock attribution sound: every `waiting to lock <addr>` and `locked <addr>` line in the file refers to the same instant. The price is that the format is a *snapshot* with no history — you get one frame in time, no timeline, and no CPU accounting per frame. That is why Perfetto exists alongside it, and why "the trace shows main is idle" is a real and common outcome.

### 4 · 🏗️ How it works internally

**Anatomy of the header.**
```text
----- pid 8432 at 2026-03-12 09:14:22 -----
Cmd line: com.example.app
```
Then, per thread:
```text
"main" prio=5 tid=1 Blocked
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x72a3bc10 self=0xb400007...
  | sysTid=8432 nice=0 cgrp=default sched=0/0 handle=0x...
  | state=S schedstat=( 412839210 88213770 1290 ) utm=31 stm=9 core=3 HZ=100
```

| Field | Meaning | What it tells you |
|---|---|---|
| Thread state | `Runnable`, `Blocked`, `Waiting`, `TimedWaiting`, `Native`, `Sleeping` | `Blocked` = waiting on a monitor (someone else holds it). `Runnable` = burning or waiting for CPU. `Native` = inside JNI, often a Binder call |
| `sCount` / `dsCount` | Suspend counts | Non-zero `dsCount` means a debugger suspended it |
| `utm` / `stm` | User / system jiffies consumed | A `Runnable` main thread with low `utm` was **starved of CPU**, not busy |
| `schedstat=(a b c)` | ns on CPU, ns waiting for CPU, context switches | Large second value is the smoking gun for CPU starvation |
| `nice`, `core` | Priority and last core | A main thread on a little core at nice 10 is being throttled |

**Monitor attribution.** `- waiting to lock <0x08c5a7f8> (a com.example.data.db.AppDatabase_Impl)` on the victim; `- locked <0x08c5a7f8> (...)` on the owner. The hex address is an object identity valid only within this dump — grep for it.

**Binder frames.** `android.os.BinderProxy.transactNative` under `main` means you are blocked *inside another process*. The trace of your app cannot tell you why; the bugreport's `system_server` dump usually can.

### 5 · Example

**Symptom:** Play Vitals shows an input-dispatch ANR spike in 3.4.1 on API 30–33, crossing the 0.47 % user-perceived threshold.

```text
"main" prio=5 tid=1 Blocked
  | sysTid=8432 nice=0 core=3
  | state=S schedstat=( 41283921 88213770 1290 ) utm=4 stm=1        ① barely any CPU used
  at android.database.sqlite.SQLiteConnectionPool.waitForConnection(SQLiteConnectionPool.java:717)
  - waiting to lock <0x08c5a7f8> (a com.example.data.db.AppDatabase_Impl)   ② the lock
  at android.database.sqlite.SQLiteSession.executeForCursorWindow(SQLiteSession.java:832)
  at com.example.data.UserRepository.countUsers(UserRepository.kt:44)       ③ our frame
  at com.example.ui.HomeViewModel$init$1.invokeSuspend(HomeViewModel.kt:31)
  at kotlinx.coroutines.internal.DispatchedContinuation.resumeWith(...)
  at android.os.Handler.handleCallback(Handler.java:938)

"DefaultDispatcher-worker-3" prio=5 tid=23 Runnable
  | sysTid=8461 utm=2140 stm=310                                    ⑤ this one IS busy
  - locked <0x08c5a7f8> (a com.example.data.db.AppDatabase_Impl)     ④ same address
  at com.example.data.SyncWorker.doWork(SyncWorker.kt:88)
```

- **① `Blocked` with `utm=4`.** The main thread consumed 4 jiffies of user time. It is not slow code — it is asleep on a monitor. Do not profile the main thread; find the owner.
- **② + ④** The same monitor address `0x08c5a7f8` appears as `waiting to lock` on `main` and `locked` on `DefaultDispatcher-worker-3`. That is the attribution, and it is the only line in the file that matters.
- **③** `HomeViewModel.init` launched into `viewModelScope`, whose default dispatcher is `Dispatchers.Main.immediate`. The Room DAO call ran on the main thread.
- **⑤** The worker holds the connection-pool monitor for an unbounded bulk transaction.

Two independent bugs compound: a main-thread query would have been merely janky, and a long transaction would have been invisible — together they are a 5 s hang.

```kotlin
// 🔴 Bug 1 — viewModelScope defaults to Dispatchers.Main.immediate.
class BlockingHomeViewModel(
    private val repo: BlockingUserRepository,
    private val badge: MutableStateFlow<Int>,
) : ViewModel() {
    init {
        viewModelScope.launch {
            badge.value = repo.countUsersBlocking()                  // Room on main
        }
    }
}

// 🟢 Fix 1 — make the repository main-safe. Do NOT sprinkle Dispatchers.IO at call sites;
//     Room's suspend DAOs already dispatch to its query executor, so prefer suspend DAOs.
class UserRepository(private val dao: UserDao) {
    suspend fun countUsers(): Int = dao.countUsers()   // @Query + suspend -> off-main by Room
}

class HomeViewModel(
    private val repo: UserRepository,
    private val badge: MutableStateFlow<Int>,
) : ViewModel() {
    init {
        viewModelScope.launch { badge.value = repo.countUsers() }
    }
}

// 🟢 Fix 2 — keep network completely outside the database transaction.
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val dao: SyncDao,
    private val api: SyncApi,
    private val db: AppDatabase,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        while (true) {
            val rows = dao.getUnsynced(limit = 50)
            if (rows.isEmpty()) break

            for (row in rows) {
                api.sync(row)                               // no DB connection is held
                db.withTransaction {
                    dao.markSynced(row.id)                   // short, local commit
                }
            }
            if (rows.size < 50) break
        }
        return Result.success()
    }
}
```

> The original code called `api.sync(row)` *inside* `withTransaction`. Holding the transaction across network latency can block foreground database work long enough to produce an ANR.

### 6 · ⚠️ Caveats & gotchas
- **A `Runnable` main thread with a huge `schedstat` wait value is a device problem, not a code problem.** Fixing your code will not move the metric; reducing background thread count or `THREAD_PRIORITY` might.
- **Line numbers in obfuscated release traces are meaningless** until you retrace; R8 line-number remapping is part of `mapping.txt`.
- **Coroutine frames are truncated.** `DispatchedContinuation.resumeWith` is where the trail ends unless you enable `kotlinx-coroutines-debug` (debug builds only — it installs an agent and costs allocations).
- **The dump lists native threads too**, including ART's own (`Jit thread pool`, `HeapTaskDaemon`, `Signal Catcher`). `HeapTaskDaemon` being busy points at GC pressure.
- **Absence of your frames is information**: if `main` sits in `NativePollOnce`/`epollWait`, the app was idle when the trace was taken and the block already cleared.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The top frame of `main` is the bug." | The top frame is where the victim stopped. The bug is in whichever thread holds the monitor it names. |
| "`Blocked` and `Waiting` are the same." | `Blocked` = contending for a monitor (has an owner you can find). `Waiting` = in `Object.wait()`/park, needs a `notify` — the owner may not exist. |
| "`main` is `Runnable`, so it was busy." | Check `utm`/`stm` and `schedstat`. `Runnable` includes *waiting in the run-queue for a core*. |
| "One trace is enough." | Play clusters dozens; read three or four. A single trace cannot distinguish a deadlock from a slow operation. |
| "`NativePollOnce` means a native bug." | It is the normal idle state of a `Looper`. It means the thread was idle. |

### 8 · ✅❌ Pros & cons
| Evidence source | ✅ Pros | ❌ Cons |
|---|---|---|
| ANR trace | Exact cross-thread lock attribution when collection succeeds; free | One instant only; collection can fail; no timeline or CPU history per frame |
| Perfetto trace | Full timeline, scheduling, binder transactions, frame lifecycle | Must be captured *while reproducing*; tens of MB; steep learning curve |
| `ApplicationExitInfo` trace | Same trace, retrievable in-app with your session context attached | API 30+; only after the user reopens |
| Play cluster view | Deduplicated across millions of devices, device/OS breakdown | Sampled, delayed, no custom context |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Grep the monitor address across threads first | Reading the main stack top-down and guessing |
| `schedstat`/`utm` when `main` is `Runnable` | Assuming `Runnable` means your code is slow |
| Perfetto when the trace shows an idle `main` | More ANR traces — they cannot show what already ended |
| `kotlinx-coroutines-debug` in debug builds to recover coroutine stacks | Shipping it in release — it installs an agent and allocates per continuation |

### 10 · 🔍 How to observe it
```bash
adb bugreport anr.zip                 # unzip; traces live under FS/data/anr/
adb shell kill -3 <pid>               # SIGQUIT: force a thread dump on a debuggable build
adb shell dumpsys activity anr        # recent ANR summary
```
In Perfetto, enable the `android_anr`, `sched`, `binder_driver`, and `android_frametimeline` data sources; the `ANR` track lines up the timeout with the scheduling picture.

### 11 · 📚 References
- Diagnosing ANRs, including trace anatomy: <https://developer.android.com/topic/performance/anrs/diagnose-and-fix-anrs>
- Capturing and reading bug reports: <https://developer.android.com/studio/debug/bug-report>
- `adb` command reference: <https://developer.android.com/tools/adb> · <https://developer.android.com/tools/dumpsys>
- ANR vitals and the trace-pull procedure: <https://developer.android.com/topic/performance/vitals/anr>

---

## `ApplicationExitInfo`

### 1 · In one line
API 30+ lets the *next* process ask the system why the *previous* one died — the only supported in-app source of truth for LMK kills, ANRs, native crashes, and force-stops.

### 2 · The problem it solves
Before API 30, Android exposed no supported post-hoc system record explaining a prior process death. A JVM handler could observe uncaught Java exceptions while the process was alive, and native SDKs could install signal machinery, but LMK kills, ANRs, force-stops, and many other exits remained indistinguishable after restart. Sentinel-file heuristics therefore confused ordinary exits with crashes.

### 3 · Why it was designed this way
Only `system_server` knows why a process ended, and it knows *after* the process is gone. So the API is deliberately **post-hoc and pull-based**: a bounded ring of records per package, readable by the next process of that package. There is no callback and no broadcast, because there is no process left to deliver one to. The record is retained across the app's own restarts but not forever — the system keeps a small number of recent records (16 by default) per package.

### 4 · 🏗️ How it works internally

`ActivityManagerService` writes an `ApplicationExitInfo` whenever it observes a process leaving: from `AppErrors` (crash, ANR), from `ProcessList` (LMK, cached reclaim), from the package manager (update, data clear), and from `Process.killProcess`. The records are persisted so they survive `system_server` restarts.

```kotlin
val am = getSystemService(ActivityManager::class.java)
// packageName = null -> our own package; pid = 0 -> any; maxNum = 0 -> all retained records.
val exits: List<ApplicationExitInfo> = am.getHistoricalProcessExitReasons(null, 0, 0)
```

| Reason | Meaning | Triage value |
|---|---|---|
| `REASON_CRASH` | Unhandled JVM exception (the `KillApplicationHandler` path) | Should have a matching record in your crash SDK; a gap means an SDK broke the handler chain |
| `REASON_CRASH_NATIVE` | Fatal signal, tombstone written | API 31+: `getTraceInputStream()` returns the **protobuf tombstone** |
| `REASON_ANR` | The ANR you cannot otherwise see | `getTraceInputStream()` returns the **text ANR trace** |
| `REASON_LOW_MEMORY` | Killed by LMKD under memory pressure | Correlate with `getPss()`/`getRss()` on the record |
| `REASON_SIGNALED` | Killed by an OS signal (`getStatus()` carries the signal number) | The signal alone does not identify who sent it; do not infer force-stop or swipe-away from `SIGKILL` |
| `REASON_EXCESSIVE_RESOURCE_USAGE` | System-enforced resource cap | Rare, and always worth a bug |
| `REASON_USER_REQUESTED` / `REASON_USER_STOPPED` | Force-stop or Recents swipe / the Android user profile being stopped | **Normal.** Never count as a crash |
| `REASON_FREEZER` | Process killed after an invalid interaction while frozen (for example, a synchronous Binder transaction) | System-enforced kill; do not count it as a JVM/native crash |
| `REASON_PACKAGE_UPDATED` / `REASON_PACKAGE_STATE_CHANGE` | Update or component state change | Explains "crash spikes" at release time that are not crashes |
| `REASON_DEPENDENCY_DIED` | A process this one depended on died | Usually a bound service or provider host |
| `REASON_MEMORY_LIMITER` (API 37) | Process exceeded a system memory limit | Handle it, but also handle the currently documented Android 17 encoding below |
| `REASON_OTHER` | Everything else — **read `getDescription()`** | See the Android 17 note below |
| `REASON_EXIT_SELF` | `System.exit()`/`Runtime.halt()` from your own code | If you see this where you expected `REASON_CRASH`, someone is calling `exit()` in a handler |

> ⚠️ **Android 17 · Memory Limiter.** Current Android 17 behavior documentation says these kills use **`REASON_OTHER`** and a description containing `MemoryLimiter:AnonSwap`; the API 37 reference also exposes **`REASON_MEMORY_LIMITER`**. Handle both encodings. Do not depend on the description's complete format: `getDescription()` is explicitly human-readable and unstable.

Useful accessors beyond `getReason()`: `getTimestamp()`, `getImportance()` (was the app foreground when killed?), `getPss()`/`getRss()`, `getStatus()` (exit status or signal number), `getProcessName()` (multi-process apps), `getDescription()`, and `setProcessStateSummary()`/`getProcessStateSummary()` — a ≤128-byte blob **you** write during normal execution and read back after death.

### 5 · Example
```kotlin
enum class ExitTraceFormat { ANR_TEXT, NATIVE_TOMBSTONE_PROTO }

data class ExitKey(
    val timestampMs: Long,
    val pid: Int,
    val processName: String,
    val reasonCode: Int,
    val status: Int,
)

data class ExitEvent(
    val key: ExitKey,
    val timestampMs: Long,
    val pid: Int,
    val processName: String,
    val reason: String,
    val importance: Int,
    val pssKb: Long,
    val rssKb: Long,
    val description: String?,
    val stateSummary: String?,
    val traceFormat: ExitTraceFormat?,
    val traceBytes: ByteArray?,
    val traceTruncated: Boolean,
)

data class ExitBatch(
    val events: List<ExitEvent>,
    val throughTimestampMs: Long?,
)

class ExitReporter(private val context: Context, private val prefs: DataStore<Preferences>) {

    private val lastSeen = longPreferencesKey("last_exit_timestamp")

    /** Read at startup. Advance the cursor only after the returned events are durably queued. */
    suspend fun readNewExits(): ExitBatch = withContext(Dispatchers.IO) {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) {
            return@withContext ExitBatch(emptyList(), null)
        }
        val watermark = prefs.data.first()[lastSeen] ?: 0L
        val am = context.getSystemService(ActivityManager::class.java)

        val events = am.getHistoricalProcessExitReasons(null, 0, 0)
            // Inclusive comparison prevents losing a concurrent multi-process exit that
            // receives the same millisecond timestamp. ExitKey deduplicates the replay.
            .filter { it.timestamp >= watermark }
            .sortedBy { it.timestamp }
            .map(::toEvent)

        ExitBatch(events, events.maxOfOrNull { it.timestampMs })
    }

    /** Call only after the batch has reached a durable local upload queue. */
    suspend fun markPersisted(batch: ExitBatch) {
        val newest = batch.throughTimestampMs ?: return
        prefs.edit { values ->
            if (newest > (values[lastSeen] ?: 0L)) {
                values[lastSeen] = newest
            }
        }
    }

    @RequiresApi(Build.VERSION_CODES.R)
    private fun toEvent(info: ApplicationExitInfo): ExitEvent {
        val traceFormat = when {
            info.reason == ApplicationExitInfo.REASON_ANR -> ExitTraceFormat.ANR_TEXT
            Build.VERSION.SDK_INT >= Build.VERSION_CODES.S &&
                info.reason == ApplicationExitInfo.REASON_CRASH_NATIVE ->
                ExitTraceFormat.NATIVE_TOMBSTONE_PROTO
            else -> null
        }
        val trace = if (traceFormat == null) {
            null
        } else {
            try {
                info.traceInputStream?.use { readAtMost(it, 64 * 1024) }
            } catch (_: IOException) {
                null // A missing/unreadable trace must not block the rest of the exit batch.
            }
        }
        return ExitEvent(
            key = ExitKey(
                timestampMs = info.timestamp,
                pid = info.pid,
                processName = info.processName,
                reasonCode = info.reason,
                status = info.status,
            ),
            timestampMs = info.timestamp,
            pid = info.pid,
            processName = info.processName,
            reason = classify(info),
            importance = info.importance,
            pssKb = info.pss,
            rssKb = info.rss,
            description = info.description,
            stateSummary = info.processStateSummary?.let { String(it, Charsets.UTF_8) },
            traceFormat = traceFormat,
            traceBytes = trace?.bytes,
            traceTruncated = trace?.truncated == true,
        )
    }

    @RequiresApi(Build.VERSION_CODES.R)
    private fun classify(info: ApplicationExitInfo): String = when {
        info.reason == ApplicationExitInfo.REASON_ANR -> "anr"
        info.reason == ApplicationExitInfo.REASON_CRASH -> "crash_jvm"
        info.reason == ApplicationExitInfo.REASON_CRASH_NATIVE -> "crash_native"
        info.reason == ApplicationExitInfo.REASON_LOW_MEMORY -> "lmk"
        Build.VERSION.SDK_INT >= 37 &&
            info.reason == ApplicationExitInfo.REASON_MEMORY_LIMITER -> "memory_limiter"
        info.reason == ApplicationExitInfo.REASON_OTHER &&
            info.description?.contains("MemoryLimiter:") == true -> "memory_limiter"
        else -> "other_${info.reason}"
    }

    private data class BoundedBytes(val bytes: ByteArray, val truncated: Boolean)

    private fun readAtMost(input: InputStream, maxBytes: Int): BoundedBytes {
        require(maxBytes > 0)
        val bytes = ByteArray(maxBytes)
        var offset = 0
        while (offset < bytes.size) {
            val read = input.read(bytes, offset, bytes.size - offset)
            if (read < 0) break
            if (read == 0) {
                val one = input.read()
                if (one < 0) break
                bytes[offset++] = one.toByte()
            } else {
                offset += read
            }
        }
        val truncated = offset == bytes.size && input.read() >= 0
        return BoundedBytes(
            bytes = if (offset == bytes.size) bytes else bytes.copyOf(offset),
            truncated = truncated,
        )
    }
}

// Stamp context *while alive* so the next process can read it after an unexplained death.
fun onScreenEntered(context: Context, screen: String, sessionId: String) {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) return
    val encoded = "$sessionId|$screen".encodeToByteArray()
    val summary = if (encoded.size <= 128) {
        encoded
    } else {
        var end = 128
        // Do not split a multi-byte UTF-8 sequence at the 128-byte boundary.
        while (end > 0 && (encoded[end - 1].toInt() and 0xC0) == 0x80) end--
        encoded.copyOf(end)
    }
    context.getSystemService(ActivityManager::class.java).setProcessStateSummary(summary)
}
```

Persist `ExitBatch.events` to an idempotent local queue before calling `markPersisted`; advancing the watermark first creates a loss window if the process dies between collection and enqueue. Use `ExitKey` to deduplicate retries rather than treating the timestamp alone as an event id. `traceTruncated` is also part of the contract: a truncated ANR text prefix can still help, but a truncated native protobuf must not be handed to a protobuf parser as if it were complete.

### 6 · ⚠️ Caveats & gotchas
- **`setProcessStateSummary` is capped at 128 bytes** and throws `IllegalArgumentException` above it. Store an id you can join server-side, not the data itself.
- **`getTraceInputStream()` returns different formats per reason.** Text for `REASON_ANR`; on API 31+, a **protobuf** tombstone for `REASON_CRASH_NATIVE` — parsing it needs the AOSP `tombstone.proto`, not a text reader.
- **A retained exit can have no readable trace.** Treat a null/failed stream as missing evidence and continue processing the rest of the batch.
- **History is small and shared across your processes.** Read early, durably queue the batch, and only then advance its watermark.
- **The API is a `List` of records, not a stream.** Calling it on the main thread does a Binder round-trip that can take tens of ms with large records.
- **`REASON_SIGNALED` with `SIGKILL` is ambiguous.** Use the other fields as evidence, but do not promote importance or description heuristics into a definitive source attribution.
- **Do not upload trace bytes without redaction review.** ANR traces contain every thread name and class name in the process, including feature-flag and account-manager internals.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "It's a real-time process-death listener." | It is a pull API read by the *next* process. If the user never reopens the app, you never learn anything. |
| "It replaces a crash reporter." | It gives you a *reason code* and, for ANR/native, a trace — no exception object, no message, no custom keys, no breadcrumbs. |
| "Every record is a problem." | Most records are `REASON_USER_REQUESTED`, `REASON_FREEZER`, or cached-process reclaim. Counting them as crashes produces absurd numbers. |
| "`REASON_OTHER` is uninteresting." | On Android 17 it carries Memory Limiter kills in `getDescription()`. Always log the description. |
| "It works everywhere." | API 30+. On API 29 and below there is no supported equivalent. |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| The only in-app source for ANRs, LMK kills, and native crashes | API 30+ only; nothing for older devices |
| System-attributed — cannot be broken by a badly behaved SDK | Post-hoc; requires the user to relaunch |
| Carries PSS/RSS, importance, and your own 128-byte summary | 128 bytes is genuinely tiny; history capped (~16 records) |
| Real ANR traces and protobuf tombstones, free | Protobuf tombstones need AOSP schema knowledge to decode |
| One Binder call, no SDK, no size cost | Reason codes evolve per release (`REASON_FREEZER`, Memory Limiter) — needs a fallback branch |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| As the authoritative "why did we die" signal at startup | As a live crash handler — chain `UncaughtExceptionHandler` for that |
| To correlate a previous-session marker with a real reason | Marker-only crash inference — it cannot distinguish swipe-away from a crash |
| To measure your true LMK/OOM-kill rate | To measure jank or slow frames — use `JankStats`/Frame Timeline |
| `setProcessStateSummary` for a joinable session id | Packing user data into the 128-byte summary |

### 10 · 🔍 How to observe it
```bash
adb shell dumpsys activity exit-info                  # the system-side view of the same records
adb shell am kill com.example.app                     # produces REASON_USER_REQUESTED-ish records
adb shell am force-stop com.example.app               # produces REASON_USER_REQUESTED
adb shell dumpsys meminfo com.example.app             # PSS to correlate with REASON_LOW_MEMORY
```

### 11 · 📚 References
- `ApplicationExitInfo` reference and reason constants: <https://developer.android.com/reference/android/app/ApplicationExitInfo>
- Android 17 app memory-limit reporting: <https://developer.android.com/about/versions/17/behavior-changes-all#memory-limiter>
- `getHistoricalProcessExitReasons` on `ActivityManager`: <https://developer.android.com/reference/android/app/ActivityManager>
- ANR guidance that recommends it: <https://developer.android.com/topic/performance/vitals/anr>
- Native tombstone format: <https://source.android.com/docs/core/tests/debug/native-crash>

---

## `StrictMode`

### 1 · In one line
A per-thread and per-VM instrumentation layer that turns "works on my Pixel" latency and lifecycle bugs into loud, attributable failures during development.

### 2 · The problem it solves
Main-thread disk reads take 0.2 ms on a flagship with a warm page cache and 400 ms on a budget device with an encrypted, nearly full filesystem. The bug is identical; only the hardware differs. Before `StrictMode`, the only way to find it was to own the bad hardware.

`StrictMode` moves detection from *latency measurement* (device-dependent, flaky) to *policy violation* (deterministic): any disk or network access on the main thread is a violation regardless of how fast it was.

### 3 · Why it was designed this way
The instrumentation is inserted at the lowest layers — `BlockGuard` hooks in `libcore`'s file and socket implementations, `CloseGuard` finalizer tracking for closeable resources — so it catches violations from *library and framework* code, not just yours. That is why `StrictMode` is a platform feature rather than a lint rule: lint sees your source, `BlockGuard` sees every read that reaches the filesystem, including the one inside a third-party SDK's `ContentProvider`.

The two-policy split exists because the two classes of problem have different lifetimes. **Thread policy** violations are instantaneous and attributable to the current stack. **VM policy** violations (leaked closeables, leaked Activities, unclosed cursors) are only detectable *later*, at finalization, so they are reported process-wide with the allocation-site stack captured earlier.

### 4 · 🏗️ How it works internally

**Thread policy** is stored in a thread-local bitmask. `BlockGuard.getThreadPolicy().onReadFromDisk()` / `onWriteToDisk()` / `onNetwork()` are called from `libcore` I/O primitives; `StrictMode`'s implementation checks the mask and, on a match, builds a `ViolationInfo` with the current stack.

| Thread detector | Catches |
|---|---|
| `detectDiskReads()` / `detectDiskWrites()` | Any file I/O through `libcore`, including `SharedPreferences` first load and Room's first open |
| `detectNetwork()` | Socket operations. `NetworkOnMainThreadException` is thread-policy/default target-SDK enforcement, not a VM-policy penalty |
| `detectCustomSlowCalls()` | Your own `StrictMode.noteSlowCall("…")` markers |
| `detectResourceMismatches()` | `getInt()` on a `String` resource and similar type confusions |
| `detectUnbufferedIo()` (API 26+) | Reads/writes without buffering |
| `detectExplicitGc()` (API 34+) | Explicit `System.gc()` calls |

| VM detector | Catches |
|---|---|
| `detectLeakedSqlLiteObjects()` / `detectLeakedClosableObjects()` | `CloseGuard`-tracked resources finalized while still open |
| `detectActivityLeaks()` | More `Activity` instances alive than expected |
| `detectLeakedRegistrationObjects()` | `BroadcastReceiver`/`ServiceConnection` never unregistered |
| `detectFileUriExposure()` | `file://` `Uri` crossing a process boundary — throws `FileUriExposedException` |
| `detectCleartextNetwork()` | Plaintext sockets |
| `detectContentUriWithoutPermission()` | Passing a content URI without granting permission |
| `detectNonSdkApiUsage()` (API 28+) | Reflection on greylisted/blocklisted APIs |
| `detectUnsafeIntentLaunch()` (API 31+) | Launching an `Intent` parsed from an untrusted source |
| `detectIncorrectContextUse()` (API 31+) | UI APIs on a non-UI `Context` |

**Penalties.** `penaltyLog()` writes to logcat; `penaltyDialog()` shows a dialog; `penaltyFlashScreen()` flashes the screen edges; `penaltyDeath()` terminates on a violation; `penaltyDeathOnNetwork()` throws for network; `penaltyDropBox()` files a DropBox entry; `penaltyListener(executor, listener)` (API 28+) gives you the `Violation` object programmatically — the hook that lets you sample violations into internal telemetry.

### 5 · Example
```kotlin
class ObservabilityApp : Application() {
    private val strictModeExecutor by lazy(LazyThreadSafetyMode.NONE) {
        Executors.newSingleThreadExecutor()
    }
    private val reportedStrictModeViolation = AtomicBoolean(false)

    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) installStrictMode()
    }

    private fun installStrictMode() {
        val threadPolicy = StrictMode.ThreadPolicy.Builder()
            .detectDiskReads()
            .detectDiskWrites()
            .detectNetwork()
            .detectCustomSlowCalls()
            .apply {
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) detectUnbufferedIo()
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
                    detectExplicitGc()
                }
            }
            .penaltyLog()
            .build()

        val vmPolicy = StrictMode.VmPolicy.Builder()
            .detectLeakedClosableObjects()
            .detectLeakedSqlLiteObjects()
            .detectLeakedRegistrationObjects()
            .detectActivityLeaks()
            .detectFileUriExposure()
            .apply {
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
                    detectIncorrectContextUse()
                }
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
                    detectUnsafeIntentLaunch()
                }
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                    // Dogfood only: one non-fatal sample per process prevents violation storms.
                    penaltyListener(strictModeExecutor) { violation ->
                        if (reportedStrictModeViolation.compareAndSet(false, true)) {
                            Firebase.crashlytics.recordException(violation)
                        }
                    }
                }
            }
            .penaltyLog()
            .build()

        StrictMode.setThreadPolicy(threadPolicy)
        StrictMode.setVmPolicy(vmPolicy)
    }
}

// Deliberately allow a known-unfixable third-party violation without disabling the policy.
inline fun <T> permittingDiskReads(block: () -> T): T {
    val original = StrictMode.allowThreadDiskReads()   // returns the previous policy
    return try { block() } finally { StrictMode.setThreadPolicy(original) }
}
```

Installing in `Application.onCreate()` covers subsequent work on the main thread, **not** library `ContentProvider` initialisation: providers run first. Diagnose provider startup with startup traces/Perfetto, disable unnecessary auto-initialisers, or install a deliberately early provider while acknowledging that provider ordering across libraries is not absolute.

If you want violations to crash a cleaned-up debug build, add `penaltyDeath()` only after the log is quiet. It is intentionally absent from the baseline above.

### 6 · ⚠️ Caveats & gotchas
- **`penaltyDeath()` will crash on OEM framework code you cannot fix.** Roll it out detector-by-detector after the log is quiet, and keep `permittingDiskReads`-style escape hatches for known-bad third-party calls.
- **Thread policy is thread-local and not inherited.** New threads, executor threads, and coroutine dispatcher threads start with the default policy; setting it in `Application.onCreate` covers the main thread only.
- **`Application.onCreate()` is too late for manifest `ContentProvider`s.** It cannot retroactively catch I/O done by Firebase, AndroidX Startup, or another provider during process bootstrap.
- **VM policy violations are reported at finalization**, so the reported stack is the *allocation* site captured earlier — the leak may have happened seconds or minutes before the report.
- **`penaltyDeath()` on the VM policy kills the process from a finalizer thread**, producing a confusing stack.
- **Never enable it in release.** The `BlockGuard` checks are on every I/O call; `penaltyDialog`/`penaltyFlashScreen` are user-visible; and `penaltyDeath` turns a slow read into a crash for real users.
- **`detectAll()` is a trap** — it enables detectors that will be *added in future API levels*, so a platform upgrade can start crashing your debug builds.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`StrictMode` is a profiler." | It detects *policy violations*, not slowness. A 900 ms main-thread computation with no I/O is invisible to it. |
| "`NetworkOnMainThreadException` is thrown by OkHttp." | It is `StrictMode`'s network penalty, enabled by default for apps targeting Honeycomb and later. |
| "It slows the app down measurably." | Enabled, the checks cost little; the expensive parts are `penaltyDialog`, stack capture on violation, and `detectActivityLeaks`. Disabled in release, the cost is a thread-local read. |
| "If StrictMode is clean, there are no ANRs." | It says nothing about lock contention, Binder latency, CPU starvation, or long computations — all common ANR causes. |
| "It only catches my code." | It catches everything that reaches `libcore` I/O, which is why SDK-owned violations dominate a first run. |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Deterministic, device-independent detection of main-thread I/O | Finds only the *policy* classes it models — no CPU-bound or lock-contention detection |
| Sees framework and third-party violations, not just yours | A first enable produces dozens of unfixable third-party violations; needs triage discipline |
| `penaltyListener` routes violations into your crash pipeline as non-fatals | Available only on API 28+; needs an `Executor` |
| Zero release cost when not installed | Must be genuinely gated — an accidental release enable is a user-visible regression |
| Catches leaked cursors/receivers that LeakCanary's heap analysis might miss | Report site is the allocation stack, not the leak moment |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `penaltyLog()` for every debug build, from day one | `detectAll()` — enumerate detectors so an SDK bump cannot surprise you |
| `penaltyDeath()` once the log is clean, per detector | `penaltyDeath()` on a legacy codebase — you will spend a week on OEM noise |
| `penaltyListener` + non-fatals on internal/dogfood builds | Shipping any policy to production users |
| `noteSlowCall` around known-heavy operations | Using it to find slow *computation* — use Perfetto/Macrobenchmark |
| `allowThreadDiskReads()` around unfixable SDK calls | Removing the whole policy because one SDK misbehaves |

### 10 · 🔍 How to observe it
```bash
adb logcat -s StrictMode                          # penaltyLog output
adb shell dumpsys dropbox --print data_app_strictmode   # penaltyDropBox entries
```
`penaltyListener` gives you the typed `Violation` subclasses (`DiskReadViolation`, `NetworkViolation`, `LeakedClosableViolation`, …) so you can count and alert on them per build.

### 11 · 📚 References
- `StrictMode`: <https://developer.android.com/reference/android/os/StrictMode>
- Thread policy builder: <https://developer.android.com/reference/android/os/StrictMode.ThreadPolicy.Builder>
- VM policy builder: <https://developer.android.com/reference/android/os/StrictMode.VmPolicy.Builder>
- ANR guidance recommending StrictMode: <https://developer.android.com/topic/performance/anrs/keep-your-app-responsive>

---
## Logging & Timber

### 1 · In one line
Logcat is a fixed-size debugging ring buffer that silently drops messages under load and is readable by the device owner/debugging tools — never treat it as telemetry.

### 2 · The problem it solves
`android.util.Log` requires a tag at every call site. In practice that meant a `private static final String TAG = "MyClass"` in every file, tags that went stale after refactors, tags silently truncated at 23 characters on older releases, and — the real cost — `Log.d` calls with eagerly built strings shipping to production because nobody could strip them safely.

Timber solves the boilerplate half by deriving tags automatically, and the routing half by letting the same call site go to logcat in debug and to a crash reporter in release, decided once at install time instead of at ten thousand call sites.

### 3 · Why it was designed this way
Timber's design is one call-site API plus a list of installed `Tree`s. That indirection is the point: `Timber.d("…")` has no idea whether anything is listening. In release you plant a tree that forwards warnings and errors to Crashlytics and drops everything else, so the *same source line* becomes a breadcrumb instead of a logcat write, with no `if (BuildConfig.DEBUG)` anywhere.

On the platform side, `logd` was moved out of the kernel (it used to be a kernel driver) into a userspace daemon with per-buffer ring storage precisely so that buffer sizes, per-UID quotas, and access control could be enforced without kernel changes.

### 4 · 🏗️ How it works internally

**Logcat.** `Log.d()` → `println_native` → a write to the `logd` socket → `logd` appends into the selected ring buffer. Common buffers include `main`, `system`, `crash`, `events`, and `radio`; sizes are device-configurable with `adb logcat -G`. When full, the **oldest entries are dropped silently** — there is no error and no back-pressure to your process. A chatty app can evict its own earlier lines quickly. `logd` also applies rate limiting, so a logging loop can be throttled.

**Log levels are not filters at the call site.** `Log.isLoggable(TAG, Log.DEBUG)` consults `log.tag.<TAG>` system properties, but `Log.d()` does not call it for you. Unless the caller checks first, the string argument is *fully built* before `Log.d()` is invoked. That is the real cost of debug logging: allocation and `StringBuilder` work on hot paths, in release, forever.

**Timber's `DebugTree` tag derivation.** With no explicit tag, `DebugTree` obtains a stack trace to recover the calling class name. That stack capture allocates and is materially more expensive than a direct tagged log call. This is why `DebugTree` is a **debug-only** tree, and why release trees should not derive tags this way. (R8 also renames classes, so a derived tag in release would read `b.a` anyway.)

**Stripping in release.** R8 can remove `android.util.Log` calls entirely, but only if it can prove the arguments have no side effects:
```proguard
-assumenosideeffects class android.util.Log {
    public static int v(...);
    public static int d(...);
}
```
This removes the *call*; it does **not** remove the string concatenation that built the argument unless R8 can also prove that pure. Prefer lazily built messages, or Timber's format-args overload (`Timber.d("user %s", id)`) so the formatting happens only if a tree consumes it.

### 5 · Example
```kotlin
// 🔴 Broken — three production hazards in one line.
Log.d(TAG, "login ok user=${user.email} token=${session.accessToken} body=$responseBody")
//          ^ PII               ^ credential          ^ unbounded payload
// Any user can read this with `adb logcat` over USB or wireless debugging. No root needed.

// 🟢 Release tree: forward only warnings/errors; call-site redaction is still mandatory.
class CrashReportingTree : Timber.Tree() {
    override fun isLoggable(tag: String?, priority: Int) = priority >= Log.WARN

    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        val crashlytics = Firebase.crashlytics
        // Bounded breadcrumb attached to the NEXT crash report; not written to logcat.
        val breadcrumb = if (tag != null) "$tag: $message" else message
        crashlytics.log(breadcrumb.take(1_024))
        if (priority >= Log.ERROR && t != null) {
            crashlytics.recordException(t)   // queued locally; normally sent on next launch/fatal
        }
    }
}

class ObservabilityApp : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) {
            Timber.plant(Timber.DebugTree())
        } else {
            Timber.plant(CrashReportingTree())
        }
    }
}

// Call sites stay identical across variants.
Timber.i("checkout completed order=%s items=%d", orderId, itemCount)  // ids, not PII
Timber.e(error, "payment authorisation failed provider=%s", providerName)
```

```proguard
# Timber's own API can be stripped the same way. Keep w/e so release breadcrumbs survive.
-assumenosideeffects class timber.log.Timber {
    public static void v(...);
    public static void d(...);
}
```

### 6 · ⚠️ Caveats & gotchas
- **`adb logcat` needs no root and no special permission** once developer options and USB debugging are on. Anything you log is readable by the device owner and by anything with debugging access. Since API 16 an app can only read *its own* logs, but that is not the threat model that matters here.
- **`DebugTree` in release is a double bug**: a stack-capturing allocation on every call, producing an obfuscated tag.
- **Tags are truncated to 23 characters** on older releases (`Log.isLoggable` throws above that limit). Auto-derived tags from long class names silently lose their tail.
- **Crashlytics' `log()` is not logcat.** It is a bounded 64 KB session log attached to subsequent reports and it *does* leave the device — apply stricter PII rules.
- **`Timber.tag("X")` is single-use**: it applies to the very next log call on that thread and then resets.
- **Logging inside a tight loop can evict your own crash context** from the ring before you read it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Logcat keeps my logs." | It is a finite, device-configured ring buffer. Under load your earlier lines disappear without notification. |
| "`-assumenosideeffects` removes the log line completely." | It removes the *call*. The `StringBuilder` that produced the argument survives unless R8 proves it pure — which string templates with method calls usually are not. |
| "Debug logs are safe because they're debug." | Variant-conditional code is routinely shipped by accident, and a debug APK given to a partner is a data-leak vector. Redact at the call site. |
| "Timber is a logging framework." | Timber is a *facade with a tree list*. It has no formatter, no appender, no file output, no async pipeline. That minimalism is the design. |
| "`Log.d` is free in release." | The call may be stripped; the argument construction usually is not. |

### 8 · ✅❌ Pros & cons
| Option | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| `android.util.Log` directly | Zero dependency, platform-native | Tag boilerplate; no routing; stripping needs proguard rules per method |
| Timber | Small dependency, one API, variant-specific routing, trivially fakeable in tests | Another dependency; `DebugTree`'s stack capture is expensive if planted in release |
| Custom `Tree` → Crashlytics | Turns existing log calls into breadcrumbs with no call-site change | Every forwarded line now leaves the device — PII review becomes mandatory |
| Structured logging to a file | Survives the ring buffer, greppable in a bug report | You own rotation, size caps, encryption, and deletion; it is a data-retention obligation |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Timber with `DebugTree` in debug and a forwarding tree in release | `DebugTree()` unconditionally — it is the most common Timber misuse |
| Format-arg overloads (`Timber.d("x=%s", x)`) | String templates in hot paths — they allocate before the tree decides |
| `crashlytics.log()` for breadcrumbs that must survive a crash | Logcat for anything you need after the fact — it will be gone |
| Ids, enum names, counts, durations | Emails, tokens, request/response bodies, full URLs with query params |
| `-assumenosideeffects` for `v`/`d` | Stripping `w`/`e` — you will lose your release breadcrumbs |

### 10 · 🔍 How to observe it
```bash
adb logcat -v threadtime                 # timestamps + pid/tid: the only format worth using
adb logcat -b crash -b main -b events    # multiple buffers at once
adb logcat -G 4M                         # grow the ring so bursts are not lost
adb logcat -s OkHttp:D MyTag:V           # tag:level filters
adb shell setprop log.tag.MyTag VERBOSE  # flip Log.isLoggable() without a rebuild
adb logcat --pid=$(adb shell pidof -s com.example.app)
```

### 11 · 📚 References
- Logcat command reference, buffers, and filters: <https://developer.android.com/tools/logcat>
- Timber: <https://github.com/JakeWharton/timber>
- Crashlytics custom logs and keys: <https://firebase.google.com/docs/crashlytics/customize-crash-reports?platform=android>

---

## Crash reporting & Crashlytics

### 1 · In one line
A crash reporter is a disk-first recorder plus a next-start uploader — and its hardest problem is not capture, it is making sure the symbol files that decode the report still exist months later.

### 2 · The problem it solves
A stack trace from a release build reads `at a.b.c(SourceFile:3)`. Without `mapping.txt` for *that exact build*, it is permanently undecodable — R8's renaming is not reversible. Native frames are worse: without unstripped `.so` files matching the build ID, you get hex addresses.

Crash reporting products exist to make the boring half reliable: writing a report while the process is dying, uploading it when the network eventually returns, deduplicating a million copies of one bug into one issue, and keeping the symbol files joined to the right build.

### 3 · Why it was designed this way
**Disk first, network later.** The crashing process has seconds at most and may have no connectivity. So the SDK writes a compact session file synchronously in the handler and uploads on the *next* cold start. This is why a crash reported by a user at 09:00 may appear in the dashboard at 14:00 — the app had to be reopened.

**Separate handlers per runtime.** The JVM handler cannot see SIGSEGV; a signal handler cannot safely call into ART. So there are two independent capture paths writing into one on-disk session, joined at upload time.

**Symbol upload is decoupled from crash upload** because they happen at different times, from different machines: `mapping.txt` is uploaded by CI at build time, the crash by the device days later. The join key is the build/mapping ID baked into the APK.

### 4 · 🏗️ How it works internally

**JVM path.** Crashlytics installs its `UncaughtExceptionHandler` decorating whatever was there. On a crash it writes a session directory containing the exception, all thread stacks, the device/app metadata, the custom keys, the log ring, and the session id — then delegates to the previous handler so the platform still terminates and reports.

**Native path.** The NDK component captures fatal native signals and produces the data Crashlytics needs for an NDK report. Firebase's public Android documentation does not promise a particular Crashpad/helper-process architecture, so treat that implementation as SDK-version-specific rather than an API contract.

**Upload.** On a later launch, the SDK finalises stored sessions and schedules report transmission/retry. Local lifecycle details are implementation-specific; the public contract is the send/check/delete API when automatic collection is disabled.

**Symbolication — two separate mechanisms that are routinely confused.**

| | Java/Kotlin deobfuscation | NDK symbolication |
|---|---|---|
| Artefact | `mapping.txt` from R8 | Unstripped `.so` per ABI, or generated symbol files |
| Who uploads | The Crashlytics Gradle plugin, **automatically** for release builds (`mappingFileUploadEnabled`) | The `uploadCrashlyticsSymbolFile<Variant>` task, only when `nativeSymbolUploadEnabled = true` |
| Join key | Mapping file ID injected into the APK | The ELF **build ID** of each `.so`, which must match the shipped binary exactly |
| Common failure | Mapping never uploaded for a hotfix built off-CI | Symbols uploaded from a *different* build of the same version → build IDs differ → hex addresses forever |
| Extra requirement | none | The **NDK must be installed** on the upload machine. Standard CMake/ndk-build layouts are discovered automatically; set `unstrippedNativeLibsDir` only for custom/library-provided layouts |

```kotlin
// app/build.gradle.kts
import com.google.firebase.crashlytics.buildtools.gradle.CrashlyticsExtension

plugins {
    id("com.google.firebase.crashlytics")
}

android {
    buildTypes {
        release {
            isMinifyEnabled = true
            configure<CrashlyticsExtension> {
                mappingFileUploadEnabled = true    // R8 mapping.txt -> automatic
                nativeSymbolUploadEnabled = true   // NDK symbols -> a SEPARATE task
            }
        }
        debug {
            // Don't pay the mapping-upload cost on every debug build.
            configure<CrashlyticsExtension> { mappingFileUploadEnabled = false }
        }
    }
}
```
```bash
# The native symbol task is NOT wired into assemble; CI must run it explicitly.
./gradlew :app:assembleRelease :app:uploadCrashlyticsSymbolFileRelease
```

**Custom keys, logs, and non-fatals.** Crashlytics accepts at most **64** custom key/value pairs and truncates keys or values beyond **1,024 characters**. `crashlytics.log()` appends to a rolling 64 KB session log. `recordException(t)` records a **non-fatal** on-device; non-fatals are normally batched with the next fatal report or sent when the app next launches. Only the most recent **eight** recorded non-fatals are retained for one session.

**Consent.** `setCrashlyticsCollectionEnabled(false)` (or the `firebase_crashlytics_collection_enabled` manifest flag) disables **automatic transmission**, but Crashlytics still stores reports on-device. `checkForUnsentReports()`, `sendUnsentReports()`, and `deleteUnsentReports()` manage that queue. If policy forbids even local pre-consent storage, this switch is insufficient: do not ship/initialise the SDK in that variant or obtain legal approval for the local capture.

### 5 · Example — a release-only crash, decoded

**Symptom:** a spike in 4.2.0 release builds only; debug builds reproduce nothing.

```text
Fatal Exception: java.lang.NullPointerException
  at com.example.app.b.a(SourceFile:12)
  at com.example.app.c.b.a(SourceFile:3)
  at com.example.ui.HomeFragment.onViewCreated(HomeFragment.kt:55)   ← survived: a -keep rule exists
```
```bash
# Retrace with the R8 tool that shipped with the build (versions must match).
$ANDROID_HOME/cmdline-tools/latest/bin/retrace \
    app/build/outputs/mapping/release/mapping.txt \
    obfuscated_crash.txt
```
```text
Fatal Exception: java.lang.NullPointerException
  at com.example.app.data.UserSerializer.serialize(UserSerializer.kt:12)
  at com.example.app.data.cache.DiskCache.put(DiskCache.kt:31)
  at com.example.ui.HomeFragment.onViewCreated(HomeFragment.kt:55)
```

Two findings, and only the second one is the interesting one:

```kotlin
// Finding 1 — the NPE itself. profileImageUrl became nullable in the v4.2 schema.
// 🔴 before
fun serialize(user: User): ByteArray = buildPayload(user.profileImageUrl.toUri())
// 🟢 after
fun serialize(user: User): ByteArray =
    buildPayload(user.profileImageUrl?.toUri() ?: Uri.EMPTY)
```
```proguard
# Finding 2 — why only release crashed. This app's legacy adapter registry loads
# UserSerializer by class-name string; Gson itself does not discover adapters this way.
# R8 renamed the class, so that registry silently fell back to Gson's default path.
-keep class com.example.app.data.UserSerializer { <init>(...); }
-keepclassmembers class com.example.app.data.model.** {
    @com.google.gson.annotations.SerializedName <fields>;
}
```
The debug build never crashed because nothing was renamed and nothing was inlined — the release-only shape of the bug *is* the diagnostic clue, not an inconvenience.

### 6 · ⚠️ Caveats & gotchas
- **Losing `mapping.txt` is unrecoverable.** Archive it as a build artefact keyed to `versionCode` *and* the mapping ID, retained at least as long as the release is installable.
- **Native symbols must come from the same build**, not the same version string. Rebuilding "the same" commit produces different build IDs unless the toolchain is byte-reproducible.
- **The native symbol upload task is not part of `assembleRelease`.** CI must invoke it, and the NDK must be present on that machine.
- **Non-fatals are not breadcrumbs.** They carry exception/report context and only eight are retained per session; a hot retry loop both wastes work and evicts the exceptions you wanted.
- **Crash-free rate is not comparable to Play's crash rate.** Different denominators, different windows, and Crashlytics only sees crashes its SDK captured.
- **A late-installed SDK that replaces the handler without chaining silently disables yours.** Initialise crash reporting first, and verify with a forced test crash on a release-configured build.
- **User identifiers turn every report into personal data.** `setUserId` is a retention and deletion obligation.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`mappingFileUploadEnabled = true` also uploads NDK symbols." | Two independent mechanisms. Native needs `nativeSymbolUploadEnabled`, the NDK on the build machine, unstripped libs, and an explicit Gradle task. |
| "Crashlytics reports ANRs." | It surfaces system-attributed ANR information through `ApplicationExitInfo` on Android 11+; it has no equivalent platform record on Android 10 and below. Play Vitals is the authority. |
| "The crash uploads immediately." | It is written to disk and uploaded on the **next** app start. If the user uninstalls instead of reopening, you never see it. |
| "Crash-free users of 99.9 % means we're fine." | It excludes ANRs, LMK kills, frozen frames, and every failure the SDK did not capture. |
| "App Center is a reasonable alternative." | 🔴 **App Center is retired** — main services ended **31 Mar 2025** and Analytics/Diagnostics end **30 Jun 2026**. It must not be adopted for anything new; existing users must migrate. |
| "Non-fatals are cheap breadcrumbs." | They are full reports. Use `crashlytics.log()` for breadcrumbs and reserve `recordException` for genuinely actionable handled errors. |

### 8 · ✅❌ Pros & cons
| Option | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Firebase Crashlytics | Free at any volume, NDK support, Gradle plugin does mapping upload, velocity alerts, Play/BigQuery integration | Ties you to Firebase; limited retention/query model; ANR coverage depends on `ApplicationExitInfo` |
| Sentry | Crashes + performance + release health in one product, self-hostable, rich search | Paid by event volume; heavier SDK; self-hosting is real operational work |
| Bugsnag | Strong stability-score/release-gating model | Paid; smaller ecosystem integration |
| Play Console only | Zero SDK, zero size, all Android versions, system-collected ANRs | 1–2 day lag, no custom keys, no breadcrumbs, no non-fatals |
| 🔴 App Center | — | Retired. Do not adopt. |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Crashlytics (or Sentry/Bugsnag) **plus** Play Vitals — they see different failures | Relying on one dashboard as the source of truth |
| `recordException` for handled-but-wrong states worth acting on | `recordException` inside retry loops or hot paths |
| Custom keys for the 10–20 dimensions you actually slice by | Dumping request bodies or user objects into keys |
| Automatic reporting disabled until consent, plus an explicit send/delete choice for stored reports | Assuming `setCrashlyticsCollectionEnabled(false)` prevents local report creation |
| CI-owned `mapping.txt` archival with the release artefacts | Local release builds — the mapping dies with the developer's machine |
| 🔴 Never | App Center |

### 10 · 🔍 How to observe it
```bash
# Verify the SDK is wired up on a release-configured build.
adb shell setprop log.tag.FirebaseCrashlytics DEBUG
adb logcat -s FirebaseCrashlytics

# Force a test crash from a debug-only entry point:
#   throw RuntimeException("Test Crash")
# then RESTART the app — the report uploads on next start, not on the crash.

./gradlew :app:uploadCrashlyticsSymbolFileRelease --info   # confirm build IDs are found
```

### 11 · 📚 References
- Crashlytics overview and setup: <https://firebase.google.com/docs/crashlytics> · <https://firebase.google.com/docs/crashlytics/get-started?platform=android>
- Custom keys, logs, non-fatals, consent: <https://firebase.google.com/docs/crashlytics/customize-crash-reports?platform=android>
- Deobfuscated reports and `mapping.txt`: <https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports?platform=android>
- NDK crash reports and symbol upload: <https://firebase.google.com/docs/crashlytics/ndk-reports>
- Alternatives: <https://docs.sentry.io/platforms/android/> · <https://docs.bugsnag.com/platforms/android/>
- App Center retirement dates: <https://learn.microsoft.com/en-us/appcenter/retirement>

---

## Play Vitals & Android Vitals

### 1 · In one line
Vitals is the Play-owned quality signal collected on opted-in devices for every release, and the one tied directly to discoverability on Google Play.

### 2 · The problem it solves
Every SDK-side metric shares one blind spot: it needs your code to be running. Crashes before SDK init, authoritative pre-Android-11 ANR records, LMK kills, and battery enforcement signals are not available through ordinary in-process telemetry. Vitals is collected by the platform and aggregated by Play, so it sees failures your app was never alive to report — and it applies the same definitions across apps, which is what makes it a ranking input.

### 3 · Why it was designed this way
The metrics are normalised **per daily active user**, not per session or per launch, because sessions are gameable: an app that crashes on launch has short sessions and would look *better* on a per-session denominator. A daily active user is one user on one device on one day, regardless of how many sessions.

Play publishes **two** thresholds per core vital for the same reason: an app can be fine overall and catastrophic on one OEM's device. The per-model threshold lets Play surface and act on a device-specific regression without averaging it away.

### 4 · 🏗️ How it works internally

Data is gathered by Android and the Google Play telemetry pipeline on devices where the user opted into sharing usage and diagnostics, then aggregated per package, per version, per device model, and per Android version. That opt-in dependency is why Vitals is **sampled** — the absolute counts are not your install base.

**Core vitals — these affect discoverability.**

| Metric | Definition | Overall bad-behaviour threshold | Per-device-model threshold |
|---|---|---|---|
| **User-perceived crash rate** | % of **daily active users** with ≥ 1 crash while they were using the app | **1.09 %** | **8 %** |
| **User-perceived ANR rate** | % of **daily active users** with ≥ 1 ANR of type *Input dispatching timed out* | **0.47 %** | **8 %** |

> 🧠 The `8 %` figures are **per phone model**, not a second overall threshold. Quoting "8 % crash rate" as an app-wide target is one of the most common misreadings of this page.

Play additionally reports an **overall** crash/ANR rate (all crash types, not just user-perceived) and a **multiple-ANR rate** (users hitting ≥ 2 ANRs). These are diagnostic, not ranking inputs.

**Other Vitals metrics.** Most are diagnostic; excessive partial wake locks can also affect Play visibility at the threshold shown.

| Metric | Definition |
|---|---|
| **Excessive partial wake locks** | All non-exempt partial wake locks total **≥ 2 hours within a 24-hour period**; Play visibility can be affected when this occurs in **> 5 % of sessions over 28 days** |
| **Excessive wakeups** | Sessions where the app schedules alarm wakeups above the Vitals rate threshold, draining battery in the background |
| **Excessive background Wi-Fi / mobile data** | Network sent/received while the app has no foreground presence |
| **Slow rendering** | Sessions where a significant share of frames exceed the frame budget |
| **Frozen frames** | Sessions with frames taking longer than **700 ms** |
| **App startup time** | Cold/warm/hot start distributions against Play's excessive-start-time thresholds |
| **Permission denials** | Users denying a permission, which usually means you asked at the wrong moment |

**How it affects the store.** Exceeding a core-vital threshold can reduce app visibility; a per-model breach can affect visibility on those models and can trigger a store-listing warning. Excessive partial wake locks can also affect visibility under their separate threshold. Play Console can alert on metric spikes, and staged-rollout halting is the operational response.

### 5 · Example
```kotlin
// Turn Vitals' definitions into an in-app SLO you can gate a rollout on, well below Play's
// thresholds. Play reports per DAU with ~1-2 days of lag, so your own signal must be faster.
data class ReleaseHealth(
    val dauSampled: Int,
    val usersWithCrash: Int,
    val usersWithUserPerceivedAnr: Int,
) {
    init {
        require(dauSampled >= 0)
        require(usersWithCrash in 0..dauSampled)
        require(usersWithUserPerceivedAnr in 0..dauSampled)
    }

    private fun rate(count: Int): Double =
        if (dauSampled == 0) 0.0 else count.toDouble() / dauSampled

    val crashRate: Double get() = rate(usersWithCrash)
    val anrRate: Double get() = rate(usersWithUserPerceivedAnr)

    // Supply release-specific values from your power analysis and internal SLO.
    fun rolloutDecision(
        minimumDau: Int,
        internalCrashSlo: Double,
        internalAnrSlo: Double,
    ): Decision {
        require(minimumDau > 0)
        require(internalCrashSlo in 0.0..1.0)
        require(internalAnrSlo in 0.0..1.0)
        return when {
            dauSampled < minimumDau -> Decision.WaitForSignal
            crashRate > 0.0109 || anrRate > 0.0047 -> Decision.Halt
            crashRate > internalCrashSlo || anrRate > internalAnrSlo -> Decision.Hold
            else -> Decision.Continue
        }
    }
}

enum class Decision { Continue, Hold, Halt, WaitForSignal }
```

```kotlin
// Wake locks are the Vitals metric most often failed by accident: the release is skipped
// on the exception path.
// 🔴 Broken — leaks the lock whenever sync() throws.
wakeLock.acquire()
sync()
wakeLock.release()

// 🟢 Fixed — bounded timeout AND guaranteed release. The timeout is the backstop that
// keeps repeated leaks from crossing Vitals' cumulative two-hour threshold.
wakeLock.acquire(30_000L)
try { sync() } finally { if (wakeLock.isHeld) wakeLock.release() }
```

### 6 · ⚠️ Caveats & gotchas
- **1–2 days of lag.** Vitals cannot gate a same-day rollout decision; you need SDK-side signal for that and Vitals for the authoritative verdict.
- **Sampling depends on user opt-in to usage and diagnostics sharing.** Absolute counts are not install counts, and low-volume apps see noisy rates.
- **Denominators differ from every SDK you use.** Play counts daily active *users on a device*; Crashlytics counts sessions or users its SDK observed. They will never agree, and reconciling them is wasted effort.
- **A per-model breach on one cheap OEM device can be invisible in the overall number** and still cost you discoverability on that model.
- **Vitals attributes to the version the user is running**, so a staged rollout mixes versions in the same window until you filter.
- **"Excessive wakeups" often comes from a library**, not your code — `AlarmManager` usage inside an SDK counts against you.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The crash threshold is 8 %." | 8 % is the **per-phone-model** threshold. The overall threshold is **1.09 %** of daily active users. |
| "ANR rate 0.47 % means 0.47 % of sessions." | Per **daily active user**, and only *user-perceived* (input-dispatch) ANRs. |
| "My Crashlytics crash-free rate is 99.95 %, so Vitals will be fine." | Vitals also counts crashes before SDK init, on OS versions the SDK cannot instrument, and in processes the SDK is not installed in. |
| "Vitals only matters for ranking." | The per-model warning is shown on your store listing — it is visible to users deciding whether to install. |
| "Frozen frames will trigger an ANR." | A 700 ms frame is nowhere near the 5 s input-dispatch deadline. Frozen frames are a separate metric with separate causes. |
| "Wake-lock warnings mean my code holds one lock forever." | Vitals adds all non-exempt partial wake-lock time over 24 hours, so many shorter holds can cross the two-hour threshold. |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Platform-collected: sees failures your SDK cannot | 1–2 day lag; useless for fast rollback decisions |
| Identical definitions across all apps — genuinely comparable | Sampled; uncertainty grows quickly at low volume and must be quantified |
| Per-device-model breakdown finds OEM-specific regressions | No custom keys, breadcrumbs, or app context whatsoever |
| Free, no SDK, no APK size, no runtime cost | Cannot be extended, queried, or exported the way your own telemetry can |
| Directly ties quality to discoverability, which makes it fundable | The link to ranking is not quantified — you cannot model the payoff |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| As the authoritative release-quality verdict | As the rollout tripwire — use SDK-side signal, which arrives in minutes |
| Per-device-model view when a metric moves without a code change | Averaging across models and concluding "it's fine" |
| Internal SLOs set well under Play's thresholds | Treating Play's threshold as a target — it is the *failure* line |
| The wake-lock/wakeup views to audit third-party SDKs | Assuming battery warnings come from your own code |
| Staged rollout + halt criteria wired to these metrics | Full rollouts of high-risk releases |

### 10 · 🔍 How to observe it
Play Console → **Quality → Android vitals**, then **Crashes and ANRs**, **Excessive wake locks**, **Excessive wakeups**, **Slow rendering / Frozen frames**, and **App start-up time**. Filter by app version, Android version, and device model; the per-model view is where OEM regressions show up. The Play Developer Reporting API exposes the same metrics programmatically for dashboards and rollout automation.

### 11 · 📚 References
- Crash rate metric and thresholds: <https://developer.android.com/topic/performance/vitals/crash>
- ANR rate, user-perceived definition, and thresholds: <https://developer.android.com/topic/performance/vitals/anr>
- Vitals overview: <https://developer.android.com/topic/performance/vitals>
- Excessive partial wake locks: <https://developer.android.com/topic/performance/vitals/wakelock>
- Excessive wakeups: <https://developer.android.com/topic/performance/vitals/wakeup>
- Rendering and frozen frames: <https://developer.android.com/topic/performance/vitals/render>
- App start-up time: <https://developer.android.com/topic/performance/vitals/launch-time>
- Play Console vitals documentation: <https://support.google.com/googleplay/android-developer/answer/9844486>

---
## Building your own crash reporter (a mini-Crashlytics)

### 1 · In one line
A crash reporter is a consent-aware, disk-first failure recorder plus a reliable next-start uploader — and every genuinely hard part (surviving a damaged process, correlating sessions, grouping, symbolication, ANR attribution) is a correctness problem, not plumbing.

> 🏗️ This is a reference design, not a drop-in library. App-specific contracts such as `CrashApi`, redaction, consent persistence, and Hilt bindings are shown as explicit interfaces. The JVM exposes no public allocation-free stack iterator: non-OOM capture is bounded **best effort**, and the OOM path deliberately omits the message and frames.

### 2 · The problem it solves
Defensible reasons to build this include an on-prem/air-gapped or regulated environment where no vendor SDK may receive data; a consent regime no vendor SDK models; an existing internal incident pipeline you must feed; or a learning implementation used to understand and debug vendor behavior.

The reason it is instructive is that the crash path violates normal engineering assumptions: allocation can fail, blocking can outlive the process, the network is unusable, the heap and stack may be damaged, and asynchronous work may never run.

### 3 · Why it was designed this way

| Requirement | Why it exists | Design consequence |
|---|---|---|
| Capture before process death | The process is already on a terminal path; no later callback is guaranteed | The handler must write **synchronously**; anything asynchronous may never run |
| Never crash itself | A throw inside the handler recurses or loses the original failure | `AtomicBoolean` re-entry guard, `try/catch` around everything, no reflection |
| Minimise and bound allocation | The crash may be an `OutOfMemoryError`; public stack APIs allocate | Preallocate buffers/paths, omit the OOM message/frames, and treat capture as best effort |
| Bounded write | The user is waiting and the kernel may be busy | Fixed byte budget, one `fsync`, no fallback copying |
| Survive process death | In-memory queues die with the process | Atomic temp-file + rename, then chain to the previous handler |
| Work offline | Crashes cluster in bad-connectivity conditions | Upload on next cold start via WorkManager, never in the handler |
| Tiny startup cost | This runs in every process start | Install handler, reserve slots, enqueue upload; defer everything else |
| Respect consent | Crash reports are personal data in most jurisdictions | Gate *writing*, not just uploading; support deletion |

> 🧠 **Mental model:** the crash path is a fire alarm, not a cleanup workflow. Do the smallest safe write, then let Android kill you.

### 4 · 🏗️ How it works internally

#### 4.1 Everything expensive happens *before* the crash

The single most common bug in hand-rolled reporters is applying caps *after* allocating: generating a UUID, calling `Thread.getAllStackTraces()`, building a `Map<String, String>` of all threads, calling `mkdirs()`, then trimming the result. Under `OutOfMemoryError` every one of those steps can throw, and you lose the report you were trying to write.

```kotlin
/** Precomputed at install time. Building these strings during a crash can OOM. */
class StaticContext(
    val appVersion: String,
    val buildId: String,
    val device: String,
    val apiLevel: Int,
    val processName: String,
) {
    companion object {
        fun capture(app: Application): StaticContext = StaticContext(
            appVersion = BuildConfig.VERSION_NAME,
            buildId = BuildConfig.BUILD_ID,          // see §4.6 — you must declare this yourself
            device = "${Build.MANUFACTURER} ${Build.MODEL}",
            apiLevel = Build.VERSION.SDK_INT,
            processName = processName(app),
        )

        private fun processName(app: Application): String {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
                return Application.getProcessName()
            }
            val am = app.getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager
            return am.runningAppProcesses
                ?.firstOrNull { process -> process.pid == android.os.Process.myPid() }
                ?.processName
                ?: app.packageName
        }
    }
}

/** Paths and the output object are reserved before a crash. Each slot is single-use. */
class CrashSlot(
    val id: String,
    val tmp: File,
    val target: File,
    val tmpPath: String,
    val targetPath: String,
    val output: FileOutputStream,
)

class SlotPool(dir: File, ownerId: String, count: Int = 1) : Closeable {
    private val slots: Array<CrashSlot>
    private val next = AtomicInteger(0)

    init {
        require(count > 0)
        require(ownerId.matches(Regex("[A-Za-z0-9-]{1,64}")))
        if (!dir.isDirectory && !dir.mkdirs()) throw IOException("Cannot create $dir")
        // Process-scoped ownership avoids unlinking another live process's pre-opened slot.
        dir.listFiles { file ->
            file.name.startsWith("$ownerId-") && file.extension == "tmp"
        }?.forEach { file -> file.delete() }
        val created = ArrayList<CrashSlot>(count)
        slots = try {
            repeat(count) {
                val id = "$ownerId-${UUID.randomUUID()}"
                val tmp = File(dir, "$id.tmp")
                val target = File(dir, "$id.json")
                val output = FileOutputStream(tmp, false)
                try {
                    created += CrashSlot(
                        id = id,
                        tmp = tmp,
                        target = target,
                        tmpPath = tmp.absolutePath,
                        targetPath = target.absolutePath,
                        output = output,
                    )
                } catch (error: Throwable) {
                    try { output.close() } catch (_: IOException) { }
                    tmp.delete()
                    throw error
                }
            }
            created.toTypedArray()
        } catch (error: Throwable) {
            created.forEach { slot ->
                try { slot.output.close() } catch (_: IOException) { }
                slot.tmp.delete()
            }
            throw error
        }
    }

    /** Null once exhausted. The global re-entry guard captures only the first uncaught failure. */
    fun take(): CrashSlot? = next.getAndIncrement().let { if (it < slots.size) slots[it] else null }

    override fun close() {
        for (slot in slots) {
            try {
                slot.output.close()
            } catch (_: IOException) {
                // Best-effort cleanup for tests or explicit reporter shutdown.
            }
            slot.tmp.delete()
        }
    }
}
```

#### 4.2 Bounding the payload — before encoding, never after

A widely copied snippet does this:

```kotlin
// 🔴 WRONG, three separate ways.
val bytes = CrashJson.encode(record).encodeToByteArray().take(MAX_RECORD_BYTES)
out.write(bytes)
```
1. `ByteArray.take(n)` returns **`List<Byte>`**. `OutputStream.write` has no `List<Byte>` overload — this does not compile.
2. Even with `.take(n).toByteArray()`, cutting an encoded document at byte *n* can split a multi-byte UTF-8 sequence, producing invalid UTF-8.
3. It also cuts JSON mid-token, producing an unparseable document — you traded a truncated report for no report.
4. And `String.take(n)` (used for the fields) counts **UTF-16 code units**, not bytes, so a Cyrillic or emoji-heavy message is 2–4× the byte budget you thought you set.

The fix is to bound the *inputs* and emit one complete, valid document. The encoder below writes **pure ASCII** — every non-ASCII UTF-16 code unit is escaped as `\uXXXX` — so every emitted code unit occupies one byte, the byte budget is exact, and splitting a UTF-8 sequence becomes structurally impossible.

```kotlin
/** Fixed-capacity ASCII JSON writer, allocated at reporter installation. */
class AsciiJsonSink(maxBytes: Int) {
    init {
        // The minimum fallback has capped fields whose worst-case JSON Unicode expansion is ~3 KB.
        require(maxBytes >= 4 * 1024)
    }

    private val buffer = ByteArray(maxBytes)
    private val digits = ByteArray(24)
    private var length = 0

    var overflowed: Boolean = false
        private set

    fun reset() {
        length = 0
        overflowed = false
    }

    fun writeTo(out: OutputStream) {
        check(!overflowed)
        out.write(buffer, 0, length)
    }

    fun raw(c: Char) = put(c.code)
    fun literal(text: String) { for (c in text) put(c.code) }
    fun key(name: String) { string(name); raw(':') }

    /** Escaped JSON string, hard-capped at [maxChars] UTF-16 code units. */
    fun string(value: String?, maxChars: Int = Int.MAX_VALUE) {
        if (value == null) { literal("null"); return }
        raw('"')
        var end = minOf(value.length, maxChars)
        if (end > 0 && end < value.length &&
            Character.isHighSurrogate(value[end - 1]) &&
            Character.isLowSurrogate(value[end])
        ) {
            end--
        }
        for (i in 0 until end) {
            when (val c = value[i]) {
                '"' -> literal("\\\"")
                '\\' -> literal("\\\\")
                '\n' -> literal("\\n")
                '\r' -> literal("\\r")
                '\t' -> literal("\\t")
                else -> if (c.code in 0x20..0x7E) put(c.code) else unicodeEscape(c.code)
            }
        }
        raw('"')
    }

    fun number(value: Long) {
        if (value == 0L) { raw('0'); return }
        if (value < 0) raw('-')
        var remaining = value
        var n = 0
        while (remaining != 0L) {
            val d = (remaining % 10).toInt()
            digits[n++] = ('0'.code + if (d < 0) -d else d).toByte()
            remaining /= 10
        }
        while (n > 0) put(digits[--n].toInt())
    }

    private fun unicodeEscape(code: Int) {
        literal("\\u")
        raw(HEX[(code shr 12) and 0xF])
        raw(HEX[(code shr 8) and 0xF])
        raw(HEX[(code shr 4) and 0xF])
        raw(HEX[code and 0xF])
    }

    private fun put(value: Int) {
        if (length == buffer.size) {
            overflowed = true
        } else {
            buffer[length++] = value.toByte()
        }
    }

    private companion object { const val HEX = "0123456789abcdef" }
}
```

Now the shrink loop. It re-encodes with progressively fewer optional fields until the document fits, using a bounded series of passes over the same fixed buffer:

```kotlin
class CrashEncoder(maxBytes: Int = 48 * 1024) {

    private val sink = AsciiJsonSink(maxBytes)

    fun encodeBounded(
        thread: Thread,
        error: Throwable,
        statics: StaticContext,
        sessionId: String,
        timestampMs: Long,
        breadcrumbs: BreadcrumbRing,
        keys: CustomKeys,
        javaHeapFreeBytes: Long,
        javaHeapSizeBytes: Long,
        javaHeapMaxBytes: Long,
    ) {
        val outOfMemory = error is OutOfMemoryError
        val type = if (outOfMemory) "java.lang.OutOfMemoryError" else error.javaClass.name
        val message = if (outOfMemory) {
            null
        } else {
            try {
                error.message
            } catch (_: Throwable) {
                null
            }
        }
        val stack = if (outOfMemory) {
            NO_FRAMES
        } else {
            try {
                error.stackTrace       // Public API materialises the complete array.
            } catch (_: Throwable) {
                NO_FRAMES
            }
        }
        val breadcrumbSequence = breadcrumbs.sequence()
        var breadcrumbLimit = minOf(breadcrumbs.countAt(breadcrumbSequence), 128)
        var keyLimit = minOf(keys.size(), 64)
        var frameLimit = minOf(stack.size, MAX_FRAMES)
        var messageChars = if (outOfMemory) 0 else 300

        while (true) {
            sink.reset()
            encode(
                thread = thread,
                type = type,
                message = message,
                stack = stack,
                statics = statics,
                sessionId = sessionId,
                timestampMs = timestampMs,
                breadcrumbs = breadcrumbs,
                breadcrumbSequence = breadcrumbSequence,
                breadcrumbLimit = breadcrumbLimit,
                keys = keys,
                keyLimit = keyLimit,
                frameLimit = frameLimit,
                messageChars = messageChars,
                javaHeapFreeBytes = javaHeapFreeBytes,
                javaHeapSizeBytes = javaHeapSizeBytes,
                javaHeapMaxBytes = javaHeapMaxBytes,
            )
            if (!sink.overflowed) return
            when {
                breadcrumbLimit > 16 -> breadcrumbLimit = 16
                keyLimit > 8 -> keyLimit = 8
                frameLimit > 64 -> frameLimit = 64
                breadcrumbLimit > 0 -> breadcrumbLimit = 0
                keyLimit > 0 -> keyLimit = 0
                messageChars > 80 -> messageChars = 80
                frameLimit > 16 -> frameLimit = 16
                else -> {
                    encodeMinimum(type, statics, sessionId, timestampMs)
                    return
                }
            }
        }
    }

    fun writeTo(out: OutputStream) = sink.writeTo(out)

    private fun encode(
        thread: Thread,
        type: String,
        message: String?,
        stack: Array<StackTraceElement>,
        statics: StaticContext,
        sessionId: String,
        timestampMs: Long,
        breadcrumbs: BreadcrumbRing,
        breadcrumbSequence: Long,
        breadcrumbLimit: Int,
        keys: CustomKeys,
        keyLimit: Int,
        frameLimit: Int,
        messageChars: Int,
        javaHeapFreeBytes: Long,
        javaHeapSizeBytes: Long,
        javaHeapMaxBytes: Long,
    ) {
        sink.raw('{')
        sink.key("schema"); sink.number(1L); sink.raw(',')
        sink.key("timestamp_ms"); sink.number(timestampMs); sink.raw(',')
        sink.key("session_id"); sink.string(sessionId, 128); sink.raw(',')
        sink.key("process"); sink.string(statics.processName, 160); sink.raw(',')
        sink.key("thread"); sink.string(thread.name, 160); sink.raw(',')

        sink.key("exception"); sink.raw('{')
        sink.key("type"); sink.string(type, 200); sink.raw(',')
        sink.key("message")
        sink.string(if (messageChars == 0) null else message, messageChars)
        sink.raw(',')
        sink.key("frames"); sink.raw('[')
        for (i in 0 until frameLimit) {
            if (i > 0) sink.raw(',')
            val frame = stack[i]
            sink.raw('{')
            sink.key("class"); sink.string(frame.className, 200); sink.raw(',')
            sink.key("method"); sink.string(frame.methodName, 160); sink.raw(',')
            sink.key("file"); sink.string(frame.fileName, 120); sink.raw(',')
            sink.key("line"); sink.number(frame.lineNumber.toLong())
            sink.raw('}')
        }
        sink.raw(']'); sink.raw('}'); sink.raw(',')

        sink.key("app"); sink.raw('{')
        sink.key("version"); sink.string(statics.appVersion, 80); sink.raw(',')
        sink.key("build_id"); sink.string(statics.buildId, 128); sink.raw(',')
        sink.key("device"); sink.string(statics.device, 160); sink.raw(',')
        sink.key("api"); sink.number(statics.apiLevel.toLong())
        sink.raw('}'); sink.raw(',')

        sink.key("java_heap"); sink.raw('{')
        sink.key("free"); sink.number(javaHeapFreeBytes); sink.raw(',')
        sink.key("size"); sink.number(javaHeapSizeBytes); sink.raw(',')
        sink.key("max"); sink.number(javaHeapMaxBytes)
        sink.raw('}'); sink.raw(',')

        sink.key("breadcrumbs"); sink.raw('[')
        val firstSequence = breadcrumbSequence - breadcrumbLimit
        for (offset in 0 until breadcrumbLimit) {
            if (offset > 0) sink.raw(',')
            val sequence = firstSequence + offset
            sink.raw('{')
            sink.key("time_ms"); sink.number(breadcrumbs.timeAt(sequence)); sink.raw(',')
            sink.key("level"); sink.string(breadcrumbs.levelAt(sequence), 16); sink.raw(',')
            sink.key("message"); sink.string(breadcrumbs.messageAt(sequence), 240)
            sink.raw('}')
        }
        sink.raw(']'); sink.raw(',')

        sink.key("keys"); sink.raw('[')
        for (i in 0 until keyLimit) {
            if (i > 0) sink.raw(',')
            sink.raw('{')
            sink.key("name"); sink.string(keys.nameAt(i), 64); sink.raw(',')
            sink.key("value"); sink.string(keys.valueAt(i), 240)
            sink.raw('}')
        }
        sink.raw(']')
        sink.raw('}')
    }

    private fun encodeMinimum(
        type: String,
        statics: StaticContext,
        sessionId: String,
        timestampMs: Long,
    ) {
        sink.reset()
        sink.raw('{')
        sink.key("schema"); sink.number(1L); sink.raw(',')
        sink.key("timestamp_ms"); sink.number(timestampMs); sink.raw(',')
        sink.key("session_id"); sink.string(sessionId, 128); sink.raw(',')
        sink.key("process"); sink.string(statics.processName, 160); sink.raw(',')
        sink.key("type"); sink.string(type, 200)
        sink.raw('}')
        check(!sink.overflowed)
    }

    private companion object {
        const val MAX_FRAMES = 256
        val NO_FRAMES = emptyArray<StackTraceElement>()
    }
}
```

Two deliberate choices in `encode`: capture **only the crashing thread** (`Thread.getAllStackTraces()` suspends every thread and allocates per thread), and avoid both `message` and `stackTrace` access for `OutOfMemoryError`. For other failures, `Throwable.stackTrace` still materialises the complete array before the encoder caps what it writes; Android exposes no public bounded iterator. This is why the design is best effort, not allocation-free.

#### 4.3 The handler itself

Consent is copied into an atomic gate during normal execution. The handler does not call a repository, decrypt preferences, or invoke app-provided callbacks while the process is failing.

```kotlin
class CrashCollectionGate(initiallyEnabled: Boolean = false) {
    private val enabled = AtomicBoolean(initiallyEnabled)

    fun update(enabled: Boolean) {
        this.enabled.set(enabled)
    }

    fun mayWrite(): Boolean = enabled.get()
}

class MiniCrashReporter private constructor(
    private val store: CrashStore,
    private val breadcrumbs: BreadcrumbRing,
    private val keys: CustomKeys,
    private val statics: StaticContext,
    private val sessionId: String,
    private val previous: Thread.UncaughtExceptionHandler?,
) : Thread.UncaughtExceptionHandler {

    private val handling = AtomicBoolean(false)

    fun recordBreadcrumb(level: String, message: String) {
        breadcrumbs.record(level, message)
    }

    fun setKey(name: String, value: String) {
        keys.put(name, value)
    }

    override fun uncaughtException(thread: Thread, error: Throwable) {
        // Re-entrancy guard: if writing the report throws, we must not handle that too.
        if (handling.compareAndSet(false, true)) {
            try {
                store.writeSynchronously(
                    thread = thread,
                    error = error,
                    statics = statics,
                    sessionId = sessionId,
                    timestampMs = System.currentTimeMillis(),
                    breadcrumbs = breadcrumbs,
                    keys = keys,
                )
            } catch (_: Throwable) {
                // Do not format or log a secondary stack in an OOM/stack-overflow path.
            }
        }
        try {
            if (previous != null && previous !== this) {
                previous.uncaughtException(thread, error)
            }
        } catch (_: Throwable) {
            // Never let a broken delegate leave a damaged process running.
        }
        Runtime.getRuntime().halt(10)
    }

    companion object {
        private val installed = AtomicBoolean(false)

        fun install(
            app: Application,
            gate: CrashCollectionGate,
            sessionId: String,
            redactor: TextRedactor,
        ): MiniCrashReporter {
            check(installed.compareAndSet(false, true)) { "MiniCrashReporter already installed" }
            var slots: SlotPool? = null
            try {
                val statics = StaticContext.capture(app)
                val ownerId = UUID.nameUUIDFromBytes(
                    statics.processName.toByteArray(Charsets.UTF_8)
                ).toString()
                val dir = File(app.filesDir, "mini-crashes")
                val preparedSlots = SlotPool(dir, ownerId)
                slots = preparedSlots
                val breadcrumbs = BreadcrumbRing(capacity = 128, redactor = redactor)
                val keys = CustomKeys(maxKeys = 64, redactor = redactor)
                val reporter = MiniCrashReporter(
                    store = CrashStore(gate, preparedSlots, CrashEncoder()),
                    breadcrumbs = breadcrumbs,
                    keys = keys,
                    statics = statics,
                    sessionId = sessionId,
                    previous = Thread.getDefaultUncaughtExceptionHandler(),
                )
                Thread.setDefaultUncaughtExceptionHandler(reporter)
                return reporter
            } catch (error: Throwable) {
                slots?.close()
                installed.set(false)
                throw error
            }
        }
    }
}

class CrashStore(
    private val gate: CrashCollectionGate,
    private val slots: SlotPool,
    private val encoder: CrashEncoder,
) {
    fun writeSynchronously(
        thread: Thread,
        error: Throwable,
        statics: StaticContext,
        sessionId: String,
        timestampMs: Long,
        breadcrumbs: BreadcrumbRing,
        keys: CustomKeys,
    ) {
        if (!gate.mayWrite()) return
        val slot = slots.take() ?: return
        var published = false
        try {
            val runtime = Runtime.getRuntime()
            encoder.encodeBounded(
                thread = thread,
                error = error,
                statics = statics,
                sessionId = sessionId,
                timestampMs = timestampMs,
                breadcrumbs = breadcrumbs,
                keys = keys,
                javaHeapFreeBytes = runtime.freeMemory(),
                javaHeapSizeBytes = runtime.totalMemory(),
                javaHeapMaxBytes = runtime.maxMemory(),
            )

            val out = slot.output
            encoder.writeTo(out)
            out.flush()
            out.fd.sync()
            out.close()

            // Both paths are in one directory/filesystem. Os.rename() has rename(2) semantics;
            // File.renameTo() does not itself promise atomicity in its Java contract.
            Os.rename(slot.tmpPath, slot.targetPath)
            published = true
        } finally {
            if (!published) {
                try {
                    slot.output.close()
                } catch (_: Throwable) {
                    // Best effort while already handling a failure.
                }
                slot.tmp.delete()
            }
        }
    }
}
```

**Reasonable best effort in the handler:** pre-created paths/output objects, fixed buffers, atomic flags, and one small synchronous write. **Unsafe:** network, `Handler.post`, waiting on another thread, app-wide locks, reflective serializers, dependency-graph creation, and database access. Even this code can lose a report if the heap, stack, filesystem, or runtime is already damaged; no JVM handler can promise otherwise.

🔴 **`Runtime.getRuntime().freeMemory()` is not free device memory, and naming it `freeMemoryBytes` will get your OOM triage wrong.** The three values describe the *current process's Java heap only*: `totalMemory()` is the heap ART has committed so far, `freeMemory()` is the unused portion of that committed heap, and `maxMemory()` is the process heap cap. A crash record showing `javaHeapFreeBytes = 2 MB` says nothing about device RAM, native allocations, API 26+ bitmap storage, or `mmap`ed regions. For device-level pressure use a normally sampled and cached `ActivityManager.MemoryInfo`; querying it in the handler would add a Binder call. The whole handler remains best effort even though these `Runtime` queries are small and local.

#### 4.4 Breadcrumbs

```kotlin
fun interface TextRedactor {
    fun redact(value: String): String
}

private fun String.takeUtf16Safely(maxCodeUnits: Int): String {
    require(maxCodeUnits >= 0)
    if (length <= maxCodeUnits) return this
    var end = maxCodeUnits
    if (end > 0 &&
        Character.isHighSurrogate(this[end - 1]) &&
        Character.isLowSurrogate(this[end])
    ) {
        end--
    }
    return substring(0, end)
}

class BreadcrumbRing(
    capacity: Int,
    private val redactor: TextRedactor,
) {
    val capacity = capacity.also { require(it > 0) }
    private val times = LongArray(this.capacity)
    private val levels = arrayOfNulls<String>(this.capacity)
    private val messages = arrayOfNulls<String>(this.capacity)
    private val slotSequences = AtomicLongArray(this.capacity)
    private val published = AtomicLong(0)

    init {
        for (i in 0 until capacity) slotSequences.set(i, Long.MIN_VALUE)
    }

    /** Called from normal execution — redaction and truncation happen HERE, not at crash time. */
    @Synchronized
    fun record(level: String, message: String) {
        val sequence = published.get()
        val i = (sequence % capacity.toLong()).toInt() // sequence is monotonic and non-negative
        slotSequences.set(i, Long.MIN_VALUE)
        times[i] = System.currentTimeMillis()
        levels[i] = redactor.redact(level).takeUtf16Safely(16)
        messages[i] = redactor.redact(message).takeUtf16Safely(240)
        slotSequences.set(i, sequence)
        published.set(sequence + 1)
    }

    fun sequence(): Long = published.get()

    fun countAt(sequence: Long): Int =
        minOf(sequence.coerceAtLeast(0L), capacity.toLong()).toInt()

    fun timeAt(sequence: Long): Long {
        val i = (sequence % capacity.toLong()).toInt()
        if (slotSequences.get(i) != sequence) return 0L
        val value = times[i]
        return if (slotSequences.get(i) == sequence) value else 0L
    }

    fun levelAt(sequence: Long): String? {
        val i = (sequence % capacity.toLong()).toInt()
        if (slotSequences.get(i) != sequence) return null
        val value = levels[i]
        return if (slotSequences.get(i) == sequence) value else null
    }

    fun messageAt(sequence: Long): String? {
        val i = (sequence % capacity.toLong()).toInt()
        if (slotSequences.get(i) != sequence) return null
        val value = messages[i]
        return if (slotSequences.get(i) == sequence) value else null
    }
}

class CustomKeys(
    maxKeys: Int,
    private val redactor: TextRedactor,
) {
    private val capacity = maxKeys.also { require(it > 0) }
    private val names = AtomicReferenceArray<String?>(capacity)
    private val values = AtomicReferenceArray<String?>(capacity)
    private val publishedSize = AtomicInteger(0)

    @Synchronized
    fun put(name: String, value: String) {
        val safeName = redactor.redact(name).takeUtf16Safely(64)
        val safeValue = redactor.redact(value).takeUtf16Safely(240)
        val count = publishedSize.get()
        for (i in 0 until count) {
            if (names.get(i) == safeName) {
                values.set(i, safeValue)
                return
            }
        }
        if (count == capacity) return
        names.set(count, safeName)
        values.set(count, safeValue)
        publishedSize.set(count + 1)
    }

    fun size(): Int = publishedSize.get()
    fun nameAt(index: Int): String? = names.get(index)
    fun valueAt(index: Int): String? = values.get(index)
}
```

The publication sequence advances only after a slot is populated, so a partially written new entry is not counted. A writer can still wrap and replace an old slot while the handler reads it; the per-slot sequence check turns that race into a missing breadcrumb instead of a fabricated one. Redaction and truncation remain on the normal path.

#### 4.5 What a session marker can and cannot prove

The classic design writes `open-session.json` at start and deletes it on a clean shutdown, then treats "sentinel still present at next start" as a crash. **This is wrong**, and can grossly inflate the reported crash rate. The sentinel survives all of:

low-memory-killer reclamation · `am force-stop` · swipe-away from Recents · device reboot · app update · cached-process reclamation · battery removal · the freezer · a `SIGKILL` from any source.

None of those are crashes. Worse, there is **no clean-shutdown callback on Android**: `onDestroy()` is not guaranteed, `onTerminate()` is never called on a real device, and `ProcessLifecycleOwner`'s `ON_STOP` only means "backgrounded".

A marker is still useful as a **correlation key**. At cold start, read the previous marker before atomically replacing it with the new session's id, process name, and wall-clock start. Then match only your own crash header or an `ApplicationExitInfo` record from that process and time window:

```kotlin
enum class PreviousExit { Crash, Anr, NativeCrash, SystemKill, Normal, Unknown }

data class SessionMarker(
    val sessionId: String,
    val processName: String,
    val startedAtMs: Long,
)

data class CrashHeader(
    val sessionId: String,
    val processName: String,
    val timestampMs: Long,
)

class SessionCorrelator(private val context: Context) {

    suspend fun classifyPreviousSession(
        previous: SessionMarker?,
        currentSessionStartedAtMs: Long,
        ownCrashes: List<CrashHeader>,
    ): PreviousExit = withContext(Dispatchers.IO) {
        previous ?: return@withContext PreviousExit.Unknown

        val ownCrash = ownCrashes.any { crash ->
            crash.sessionId == previous.sessionId &&
                crash.processName == previous.processName &&
                crash.timestampMs >= previous.startedAtMs &&
                crash.timestampMs < currentSessionStartedAtMs
        }
        if (ownCrash) return@withContext PreviousExit.Crash
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) {
            return@withContext PreviousExit.Unknown
        }

        val am = context.getSystemService(ActivityManager::class.java)
        val exit = am.getHistoricalProcessExitReasons(null, 0, 32)
            .firstOrNull { info ->
                info.processName == previous.processName &&
                    info.timestamp >= previous.startedAtMs &&
                    info.timestamp < currentSessionStartedAtMs
            }
            ?: return@withContext PreviousExit.Unknown

        classify(exit)
    }

    @RequiresApi(Build.VERSION_CODES.R)
    private fun classify(exit: ApplicationExitInfo): PreviousExit =
        when {
            exit.reason == ApplicationExitInfo.REASON_ANR -> PreviousExit.Anr
            exit.reason == ApplicationExitInfo.REASON_CRASH ||
                exit.reason == ApplicationExitInfo.REASON_INITIALIZATION_FAILURE ->
                PreviousExit.Crash
            exit.reason == ApplicationExitInfo.REASON_CRASH_NATIVE -> PreviousExit.NativeCrash
            exit.reason == ApplicationExitInfo.REASON_LOW_MEMORY ||
                exit.reason == ApplicationExitInfo.REASON_EXCESSIVE_RESOURCE_USAGE ||
                exit.reason == ApplicationExitInfo.REASON_FREEZER ||
                exit.reason == ApplicationExitInfo.REASON_DEPENDENCY_DIED ->
                PreviousExit.SystemKill
            Build.VERSION.SDK_INT >= 37 &&
                exit.reason == ApplicationExitInfo.REASON_MEMORY_LIMITER ->
                PreviousExit.SystemKill
            exit.reason == ApplicationExitInfo.REASON_OTHER &&
                exit.description?.contains("MemoryLimiter:") == true ->
                PreviousExit.SystemKill
            exit.reason == ApplicationExitInfo.REASON_USER_REQUESTED ||
                exit.reason == ApplicationExitInfo.REASON_USER_STOPPED ||
                exit.reason == ApplicationExitInfo.REASON_PACKAGE_UPDATED ||
                exit.reason == ApplicationExitInfo.REASON_PACKAGE_STATE_CHANGE ||
                exit.reason == ApplicationExitInfo.REASON_PERMISSION_CHANGE ||
                exit.reason == ApplicationExitInfo.REASON_EXIT_SELF ->
                PreviousExit.Normal
            else -> PreviousExit.Unknown
        }
}
```

This remains best-effort: `ApplicationExitInfo` has no app session id, wall-clock changes can break the time window, and history can be evicted. The key correction is that an unrelated stale `.json` or the newest exit from another process can no longer classify the previous session.

#### 4.6 `BuildConfig.BUILD_ID` does not exist until you create it

AGP generates `APPLICATION_ID`, `BUILD_TYPE`, `DEBUG`, `VERSION_CODE`, and `VERSION_NAME`. **`BUILD_ID` is not among them.** Code that reads it will not compile unless you declare it — and the value must be *the same one CI archives alongside `mapping.txt`*, or symbolication silently fails.

```kotlin
// app/build.gradle.kts
val buildId: String = providers
    .fileContents(layout.projectDirectory.file("build-id.txt"))
    .asText.orNull?.trim()
    ?: "local"                                    // CI writes the file; local builds stay cacheable
require(buildId.matches(Regex("[A-Za-z0-9._-]{1,128}"))) {
    "build-id.txt must contain 1..128 safe ASCII characters"
}

android {
    buildFeatures { buildConfig = true }
    defaultConfig {
        buildConfigField("String", "BUILD_ID", "\"$buildId\"")
    }
}
```

#### 4.7 Native crashes — pseudocode, deliberately

Inside a POSIX signal handler you must obey **async-signal-safety**: no `malloc`, no locks, no JNI, no `printf`, no Kotlin. The realistic shape is a tiny in-handler write to a file descriptor opened at startup, plus re-raising so `debuggerd` still produces the tombstone.

```text
// PSEUDOCODE — not compilable, and deliberately so.
at startup:
    crash_fd = open(path, O_WRONLY|O_CREAT|O_TRUNC|O_CLOEXEC, 0600)
    // open(2) is on POSIX's async-signal-safe list, but pre-opening removes path lookup,
    // descriptor exhaustion, and more failure modes from the crash path.
    as each thread that must be covered starts:
        sigaltstack(thread_alt_stack)        // alternate signal stacks are per-thread
    for sig in {SIGSEGV, SIGABRT, SIGBUS, SIGILL, SIGFPE, SIGSTKFLT, SIGTRAP, SIGSYS}:
        sigaction(sig, handler, SA_ONSTACK|SA_SIGINFO, save previous)
    handling = clear                         // lock-free atomic_flag

handler(sig, info, ucontext):
    if atomic_flag_test_and_set(handling): _exit(128 + sig)
    save errno
    best-effort write loop for a fixed-size BINARY header; handle EINTR/short writes
    restore saved disposition for sig
    restore the pre-handler signal mask from ucontext, with sig unblocked
        using pthread_sigmask
    restore errno
    raise(sig)                               // targets the calling/crashing thread
    _exit(128 + sig)                        // fallback only if re-delivery returns
```

`write`, `open`, `sigaction`, `pthread_sigmask`, `raise`, and `_exit` are on POSIX's async-signal-safe list; POSIX also permits C atomic operations when the atomic object is lock-free. Verify that condition for the target ABI rather than using a library-backed atomic or a mutex. `malloc`, C++ allocation, locks, JNI, and stdio are not safe here. The fatal signal is normally blocked while its handler runs, so restoring the prior disposition and immediately calling `raise()` **without unblocking it** only queues the signal; an `_exit()` fallback would then suppress the prior handler and Android's `debuggerd` path. Preserving the previous action, signal mask, and crashing thread is subtle. Use a maintained NDK crash SDK rather than assuming every vendor uses the same Crashpad/Breakpad or helper-process implementation.

### 5 · Example

#### 5.1 A worker WorkManager can actually construct

The version of this that circulates online cannot be instantiated:

```kotlin
// 🔴 WorkManager's default reflective factory only knows the
//    (Context, WorkerParameters) constructor. Extra parameters -> the worker fails to
//    instantiate at runtime and the work is marked FAILED.
class BrokenCrashUploadWorker(
    appContext: Context,
    params: WorkerParameters,
    private val api: CrashApi,      // <- unreachable via reflection
    private val queue: CrashQueue,
) : CoroutineWorker(appContext, params) {
    override suspend fun doWork(): Result = Result.success()
}
```

```kotlin
data class PendingCrash(val id: String, val file: File)

data class CrashUploadResponse(
    val code: Int,
    val acknowledgedIds: Set<String>,
    /** IDs the server explicitly rejected as malformed or unsupported. */
    val permanentlyRejectedIds: Set<String> = emptySet(),
) {
    val isSuccessful: Boolean get() = code in 200..299
}

interface CrashApi {
    suspend fun upload(records: List<PendingCrash>): CrashUploadResponse
}

interface CrashUploadConsent {
    /** Reads the persisted decision; unlike the crash-path gate, this may suspend. */
    suspend fun mayUpload(): Boolean
}

interface CrashQueue {
    fun pending(limit: Int, maxBytes: Long): List<PendingCrash>
    fun delete(ids: Set<String>)
    fun deleteAll()
    fun hasPending(): Boolean
    fun quarantine(ids: Set<String>)
}

// 🟢 Hilt route: @HiltWorker + @AssistedInject + HiltWorkerFactory + custom Configuration.
@HiltWorker
class CrashUploadWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val api: CrashApi,
    private val queue: CrashQueue,
    private val consent: CrashUploadConsent,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        val mayUpload = try {
            consent.mayUpload()
        } catch (io: IOException) {
            return@withContext Result.retry()
        }
        if (!mayUpload) {
            queue.deleteAll() // revocation means pending personal data must not remain on disk
            return@withContext Result.success()
        }

        val batch = queue.pending(limit = 20, maxBytes = 512 * 1024L)
        if (batch.isEmpty()) return@withContext Result.success()

        val response = try {
            api.upload(batch)
        } catch (io: IOException) {
            return@withContext Result.retry()           // transport failure: always retryable
        }
        val submittedIds = batch.mapTo(mutableSetOf()) { it.id }
        val acknowledged = response.acknowledgedIds intersect submittedIds
        val rejected = response.permanentlyRejectedIds intersect submittedIds

        when {
            response.isSuccessful -> {
                // Per-record outcomes make partial success idempotent. Never let a buggy
                // response delete an id that was not in this request.
                queue.delete(acknowledged)
                queue.quarantine(rejected)
                if (queue.hasPending()) Result.retry() else Result.success()
            }
            // Transient: back off and try again.
            response.code == 408 || response.code == 429 -> Result.retry()
            response.code in 500..599 -> Result.retry()
            // Quarantine only records the server identified individually. A batch-level 4xx
            // is not proof that every record is poison (401/403 and 413 are common examples).
            response.code in 400..499 && rejected.isNotEmpty() -> {
                queue.quarantine(rejected)
                if (queue.hasPending()) Result.retry() else Result.success()
            }
            // Preserve the queue but stop automatic retries for an ambiguous permanent
            // protocol/configuration failure. The next cold start can enqueue fresh work.
            else -> Result.failure()
        }
    }
}

@HiltAndroidApp
class ObservabilityApp : Application(), Configuration.Provider {
    @Inject lateinit var workerFactory: HiltWorkerFactory

    // The Kotlin API exposes Configuration.Provider as a property.
    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .setMinimumLoggingLevel(if (BuildConfig.DEBUG) Log.DEBUG else Log.ERROR)
            .build()
}
```
`CrashApi`, `CrashQueue`, and `CrashUploadConsent` need concrete Hilt bindings installed in `SingletonComponent`; `@HiltWorker` dependencies may only come from that component (or be unscoped). Initialise the crash-path `CrashCollectionGate` from the same persisted decision before installing the handler. Revocation must update that gate, cancel the unique work, cancel any in-flight transport if supported, and delete pending files. The worker's persisted preflight check narrows the race but cannot eliminate a check-then-upload window by itself. `withContext(Dispatchers.IO)` keeps blocking queue work off `CoroutineWorker`'s default dispatcher.

```xml
<!-- AndroidManifest.xml — a custom Configuration requires removing the default initializer. -->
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
```
Without Hilt, implement `WorkerFactory.createWorker(appContext, workerClassName, workerParameters)` yourself and pass it to the same `Configuration.Builder`.

```kotlin
// Enqueue once per cold start. KEEP so repeated launches do not multiply the work.
WorkManager.getInstance(context).enqueueUniqueWork(
    "crash-upload",
    ExistingWorkPolicy.KEEP,
    OneTimeWorkRequestBuilder<CrashUploadWorker>()
        .setConstraints(
            Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()
        )
        .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
        .build(),
)
```

#### 5.2 A watchdog that actually rate-limits

The commonly published watchdog *claims* rate limiting and implements none: it posts every interval, reports on the first miss, and calls `Thread.getAllStackTraces()` — suspending every thread on a device that is, by hypothesis, already stalled.

```kotlin
/** Sliding window over the last [maxEvents] acquisitions. */
class RateLimiter(maxEvents: Int, private val windowMs: Long) {
    init {
        require(maxEvents > 0)
        require(windowMs > 0)
    }

    private val capacity = maxEvents
    private val stamps = LongArray(capacity)
    private var index = 0
    private var size = 0

    @Synchronized fun tryAcquire(): Boolean {
        val now = SystemClock.elapsedRealtime()
        val oldest = stamps[index]
        if (size == capacity && now - oldest < windowMs) return false
        stamps[index] = now
        index = (index + 1) % capacity
        if (size < capacity) size++
        return true
    }
}

class UiVisibility : DefaultLifecycleObserver {
    private val visible = AtomicBoolean(false)

    override fun onStart(owner: LifecycleOwner) {
        visible.set(true)
    }

    override fun onStop(owner: LifecycleOwner) {
        visible.set(false)
    }

    fun isVisible(): Boolean = visible.get()
}

class MainThreadWatchdog(
    private val probeIntervalMs: Long = 1_000,
    private val missesBeforeReport: Int = 5,        // ~5 s of no main-thread progress
    private val maxFrames: Int = 64,
    private val limiter: RateLimiter = RateLimiter(maxEvents = 3, windowMs = 60 * 60_000L),
    private val isUiVisible: () -> Boolean,
    private val onSuspectedAnr: (Long, String, Array<StackTraceElement>) -> Unit,
) : Closeable {

    private val mainHandler = Handler(Looper.getMainLooper())
    private val running = AtomicBoolean(true)
    private val started = AtomicBoolean(false)
    private val postedSequence = AtomicLong(0)
    private val acknowledgedSequence = AtomicLong(0)
    private val thread = Thread(::loop, "mini-anr-watchdog").apply {
        priority = Thread.MIN_PRIORITY
        isDaemon = true
    }

    init {
        require(probeIntervalMs > 0)
        require(missesBeforeReport > 0)
        require(maxFrames > 0)
    }

    fun start() {
        check(running.get()) { "Watchdog is closed" }
        check(started.compareAndSet(false, true)) { "Watchdog already started" }
        thread.start()
    }

    override fun close() { running.set(false); thread.interrupt() }

    private fun loop() {
        var misses = 0
        var awaitingSequence = 0L
        while (running.get()) {
            // 1. A breakpoint is indistinguishable from a hang. Never report under a debugger.
            if (Debug.isDebuggerConnected() || Debug.waitingForDebugger()) {
                misses = 0
                awaitingSequence = 0L
                sleep()
                continue
            }
            // 2. Foreground-service importance is not visible UI. ProcessLifecycleOwner's
            //    STARTED state tracks at least one visible Activity, including multi-window.
            if (!uiIsVisible()) {
                misses = 0
                awaitingSequence = 0L
                sleep()
                continue
            }

            if (awaitingSequence == 0L ||
                acknowledgedSequence.get() >= awaitingSequence
            ) {
                val sequence = postedSequence.incrementAndGet()
                awaitingSequence = sequence
                val posted = try {
                    mainHandler.post {
                        if (sequence > acknowledgedSequence.get()) {
                            acknowledgedSequence.set(sequence)
                        }
                    }
                } catch (_: Throwable) {
                    false
                }
                if (!posted) {
                    running.set(false)
                    break
                }
            }
            sleep()
            if (!running.get()) break

            if (acknowledgedSequence.get() < awaitingSequence) {
                misses++
                // 3. Confirmation: one missed probe is a GC pause or a scheduling hiccup.
                if (misses >= missesBeforeReport) {
                    if (limiter.tryAcquire()) {
                        captureAndReport()
                    }
                    misses = 0
                }
            } else {
                misses = 0
                awaitingSequence = 0L
            }
        }
    }

    private fun uiIsVisible(): Boolean =
        try { isUiVisible() } catch (_: Throwable) { false }

    private fun captureAndReport() {
        try {
            val main = Looper.getMainLooper().thread
            // Thread.stackTrace materialises the full array. We cap only the retained
            // report because no public API accepts a frame limit.
            val fullStack = main.stackTrace
            val reportedStack = if (fullStack.size <= maxFrames) {
                fullStack
            } else {
                fullStack.copyOfRange(0, maxFrames)
            }
            onSuspectedAnr(
                System.currentTimeMillis(),
                main.name,
                reportedStack,
            )
        } catch (_: Throwable) {
            // A diagnostic watchdog must never become the reason the app crashes.
        }
    }

    private fun sleep() {
        try { Thread.sleep(probeIntervalMs) } catch (_: InterruptedException) {
            running.set(false)
        }
    }
}
```

Register `UiVisibility` with `ProcessLifecycleOwner.get().lifecycle` on the main thread, then pass `visibility::isVisible`. Sequence numbers prevent stale queued callbacks from corrupting probe state, and only one unacknowledged probe is queued at a time. The visibility callback, stack capture, and report callback are contained so diagnostic code cannot become a fatal exception. Even with these guards, a watchdog report is a **suspicion**, not an ANR. Only `ApplicationExitInfo.REASON_ANR` confirms one.

Keep `onSuspectedAnr` bounded to a local enqueue or file write. A blocking network callback would merely move the watchdog's failure mode onto its own thread.

#### 5.3 Fingerprinting — a versioned policy whose code matches its prose

The usual bug is prose that says "choose the most specific application-caused exception" sitting above code that does `generateSequence(t) { it.cause }.last()` — always the deepest cause, app-owned or not. That collapses every network failure in the app into one `SocketTimeoutException` issue with only OkHttp frames.

```kotlin
data class FrameRecord(val className: String, val methodName: String)
data class ThrowableRecord(val type: String, val frames: List<FrameRecord>, val cause: ThrowableRecord?)

object CrashFingerprinter {
    /**
     * POLICY v2. The server groups on (policyVersion, hash), so changing this bumps the
     * version and forks new issues instead of silently merging with v1 groups.
     *
     *  1. Walk the cause chain and select the DEEPEST throwable that has at least one
     *     app-owned frame — "most specific application-caused", which is NOT the same as
     *     "the root cause".
     *  2. If no throwable in the chain has an app frame (a pure platform or third-party
     *     crash), fall back to the OUTERMOST throwable and its top 3 frames of any origin.
     *  3. Hash type + selected frames WITHOUT line numbers, so an unrelated one-line edit
     *     does not fork the issue across releases.
     *  4. The build id is stored beside the fingerprint for symbolication, never inside it.
     */
    const val POLICY_VERSION = 2
    private const val APP_PREFIX = "com.example."

    fun fingerprint(top: ThrowableRecord): String {
        val chain = generateSequence(top) { it.cause }.toList()
        val selected = chain.lastOrNull { record -> record.frames.any(::isAppFrame) }

        val type: String
        val frames: List<FrameRecord>
        if (selected != null) {
            type = selected.type
            frames = selected.frames.filter(::isAppFrame).take(5)
        } else {
            type = top.type
            frames = top.frames.take(3)
        }

        val normalized = buildString {
            append("v").append(POLICY_VERSION).append('|').append(type)
            frames.forEach { append('|').append(it.className).append('.').append(it.methodName) }
        }
        return "v$POLICY_VERSION:${sha256(normalized)}"
    }

    private fun isAppFrame(frame: FrameRecord): Boolean =
        frame.className.startsWith(APP_PREFIX) &&
            !frame.className.startsWith("${APP_PREFIX}Hilt_") &&
            !frame.className.contains("_Factory") &&
            !frame.className.contains("_Impl")

    private fun sha256(input: String): String {
        val bytes = MessageDigest.getInstance("SHA-256").digest(input.toByteArray(Charsets.UTF_8))
        val out = StringBuilder(64)
        for (b in bytes) {
            out.append(HEX[(b.toInt() shr 4) and 0xF]).append(HEX[b.toInt() and 0xF])
        }
        return out.toString()
    }

    private const val HEX = "0123456789abcdef"
}
```

Fingerprinting runs at **upload** time, in the next process, not in the handler — `MessageDigest.getInstance` loads a provider and allocates, which is exactly what the crash path must not do.

### 6 · ⚠️ Caveats & gotchas
- **The payload is bounded; `fsync` latency is not.** Even a 48 KB write can stall on unhealthy storage, and the process can still be killed mid-write.
- **The sample reserves one single-use slot.** The global guard lets only the first uncaught failure touch the mutable encoder. A concurrent second failure delegates immediately and can terminate the process before the first `fsync` finishes, so even this design can lose that report.
- **A pre-opened slot consumes a file descriptor for the process lifetime.** Process death closes it; tests that construct a `SlotPool` directly must close it.
- **Temporary-slot cleanup must be process-scoped.** In a multi-process app, unlinking another live process's pre-opened path guarantees that process's later `rename` fails. The sample prefixes slots with a deterministic process owner id and deletes only that owner's leftovers.
- **Atomic publication depends on `rename(2)` semantics.** Keep tmp and target in the same directory/filesystem and use `Os.rename`, not a contractual assumption about `File.renameTo()`.
- **Quarantine needs its own retention cap**, or a persistently rejected record becomes a permanent disk leak.
- **The watchdog thread keeps the process alive in `Thread` accounting** but is a daemon, so it will not block JVM exit; it *will* show up in your own ANR traces, which is confusing until you recognise the name.
- **Consent must gate the write, not just the upload.** Reports sitting in `filesDir` are personal data on the device.
- **Revocation is an operation, not a boolean.** Update the atomic crash-path gate, cancel/neutralise scheduled upload, and delete pending, temporary, and quarantined records.
- **Consent checks have a race window.** A worker can read "allowed" immediately before revocation. Cancel in-flight transport where possible and define server-side deletion semantics if policy requires stronger guarantees.
- **Retention:** delete records older than N days on every start, or a user who is offline for a month accumulates megabytes.
- **The handler cannot capture ANRs.** Apps cannot read `/data/anr`; API 30+ can retrieve a retained trace only after the process exits through `ApplicationExitInfo`.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "A sentinel file detects crashes." | It detects "we did not observe a clean exit", which includes reboots, updates, LMK kills, swipe-aways, and force-stops. Correlate with `ApplicationExitInfo` or your crash rate is fiction. |
| "`encodeToByteArray().take(n)` truncates safely." | It returns `List<Byte>` (does not compile with `write`), splits UTF-8, and breaks JSON. Bound the fields before encoding. |
| "`String.take(n)` bounds bytes." | It bounds UTF-16 code units. Emoji are 2 units and 4 UTF-8 bytes. |
| "The handler can call `Thread.getAllStackTraces()`." | It suspends every thread and allocates per thread — during an OOM, on a stalled device. Capture the crashing thread. |
| "A watchdog detects ANRs." | It detects *main-thread unresponsiveness in your process*, which overlaps with but is not equal to a system-recorded ANR. |
| "`BuildConfig.BUILD_ID` is generated." | It is not. Declare it with `buildConfigField` and archive the same value with `mapping.txt`. |
| "WorkManager can inject dependencies into any worker." | Only `(Context, WorkerParameters)` is reachable reflectively. Anything else needs a `WorkerFactory`. |
| "Deepest cause = best fingerprint." | The deepest cause is usually framework-owned and groups unrelated bugs together. Select the deepest cause *that has app frames*. |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons / real cost |
|---|---|
| No third-party SDK sees your users' data — the only argument that survives scrutiny | A substantial client implementation plus a backend, symbolication service, and dedup/storage |
| Exact control over payload, redaction, retention, and deletion | You now own a data-retention and deletion-request obligation |
| Fits an existing internal incident pipeline | No NDK unwinding unless you integrate a maintained native crash component |
| Potentially smaller than a full vendor SDK if the scope stays minimal | No ANR coverage beyond `ApplicationExitInfo` — the same platform ceiling vendors face |
| You genuinely understand your own crash pipeline | Crash storms: one bad release can DDoS your own backend without sampling and quotas |
| Works fully offline / on-prem | No velocity alerts, no release dashboards, no regression detection until you build them |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Air-gapped, on-prem, or regulated deployments where no vendor may receive data | Anywhere Crashlytics/Sentry is legally permitted — they are free or cheap and already solved this |
| A consent regime no vendor SDK models | "We want more control" without a named requirement |
| Feeding an existing internal incident pipeline | Replacing an existing reporter that works |
| As a learning exercise to debug the real tools | As a second reporter alongside Crashlytics — two handlers doubles the crash-path risk |
| The breadcrumb ring and typed keys *alone*, feeding an existing reporter | Rolling your own native unwinder — use a maintained vendor NDK SDK |

### 10 · 🔍 How to observe it
```bash
adb shell run-as com.example.app ls -l files/mini-crashes   # debuggable builds only
adb shell run-as com.example.app cat files/mini-crashes/<id>.json | python -m json.tool
adb shell am kill com.example.app       # a system-requested kill; a marker alone remains Unknown
adb shell am force-stop com.example.app # REASON_USER_REQUESTED -> must classify as Normal
```
| Test | How |
|---|---|
| Forced crash | Debug-only entry point throwing `RuntimeException("test crash")`; verify a `.json` appears **and** the platform crash dialog/log still happens (proves chaining) |
| Survives process death | Crash, then `adb shell kill -9 <pid>` before restart; the record must still be there |
| OOM path | Debug stress test that allocates until `OutOfMemoryError`; verify the no-frame fallback when possible, and record loss as an accepted outcome |
| Byte bound | Property test: random unicode messages of every length must produce parseable JSON ≤ budget |
| Offline upload | Airplane mode; verify `Result.retry()`, exponential backoff, and deletion only after acks |
| Poison record | Server returns 400; verify quarantine, not an infinite retry loop |
| Watchdog | Block main repeatedly; with the sample `3/hour` limiter, the first three reports pass and the fourth is suppressed |
| Marker correlation | Force-stop, swipe-away, reboot, stale files, and a different process's exit must never become `Crash` |

### 🔴 …and the honest verdict

**You probably should not ship this.** Crashlytics, Sentry, and Bugsnag already solve out-of-process native unwinding, symbol storage keyed by build ID, grouping, deduplication, retention, alerting, velocity detection, consent tooling, and fleet-wide crash-storm load shedding.

The value of building it is diagnostic literacy. Once you have written the handler, you know *why* a report shows up hours late, *why* a missing `mapping.txt` is unrecoverable, *why* your crash-free rate disagrees with Play's, *why* Crashlytics has no system-attributed ANRs before Android 11, and *why* an SDK that installs its handler without chaining can erase another reporter's coverage. A prototype teaches those lessons; operating it as a production service is an ongoing product and reliability commitment.

### 11 · 📚 References
- Uncaught-exception contract: <https://developer.android.com/reference/java/lang/Thread.UncaughtExceptionHandler>
- Exit reasons for session-marker correlation: <https://developer.android.com/reference/android/app/ApplicationExitInfo>
- Custom `WorkerFactory` and `Configuration.Provider`: <https://developer.android.com/topic/libraries/architecture/workmanager/advanced/custom-configuration> · <https://developer.android.com/reference/androidx/work/WorkerFactory> · <https://developer.android.com/reference/androidx/work/Configuration.Provider>
- `@HiltWorker`: <https://developer.android.com/reference/androidx/hilt/work/HiltWorker> · <https://developer.android.com/training/dependency-injection/hilt-jetpack>
- Native crash handling and tombstones: <https://source.android.com/docs/core/tests/debug/native-crash>
- POSIX signal safety and alternate stacks: <https://man7.org/linux/man-pages/man7/signal-safety.7.html> · <https://man7.org/linux/man-pages/man2/sigaltstack.2.html>
- What a production reporter does instead: <https://firebase.google.com/docs/crashlytics/ndk-reports>
- Build pipeline and mapping archival: [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md)

---
## Analytics & product observability

### 1 · In one line
Analytics is a schema you govern, not a function you call — GA4 app streams allow up to **500 developer-defined event names per app user**, while Firebase supports **25 user-property names**.

### 2 · The problem it solves
Crash and ANR data answer "did it break". They cannot answer "did anyone reach checkout", "did the new onboarding lose 8 % of users", or "is the failure concentrated in one country". Product observability closes that loop, and it is also how you detect the *silent* regressions: a release with a perfect crash rate that quietly halves conversion because a button became invisible on one screen size.

### 3 · Why it was designed this way
GA4's model — an **event name** plus up to **25 parameters**, with **user properties** as slow-changing per-user dimensions — replaced Universal Analytics' rigid category/action/label triple because mobile behaviour does not decompose into three strings. For app streams, the collection cap is **500 distinct developer-defined event names per app user**; automatically collected events do not count. This is not a permanent project-wide registry: different users can trigger different sets, so a property can display more than 500 names in aggregate.

The constraint still drives the correct design: **parameters carry variation, names carry kind.** `checkout_step_completed(step="payment")` scales; `checkout_step_payment_completed` fragments reports and consumes one of an individual user's 500 names if that user encounters it. Historical events cannot be retroactively renamed, but stopping an event does not reserve a project slot forever.

### 4 · 🏗️ How it works internally

The SDK buffers events locally and uploads them in batches. Debug mode reduces the delay for device-level validation in DebugView; standard reports remain processed, aggregate data. Automatically collected events such as `first_open`, `session_start`, `screen_view`, `app_update`, and `app_exception` arrive without your own `logEvent` call.

| Limit | Value | Consequence when exceeded |
|---|---|---|
| Developer-defined event names per app user (app streams) | **500** | Additional distinct names for that user are not collected; automatic events are excluded |
| User-property names | **25** | Additional names are not supported/collected |
| Parameters per event | 25 | Extra parameters dropped |
| Event name length | 40 chars | Rejected |
| User-property name / value length | 24 / 36 chars | Invalid names are rejected; overlong values are not a safe truncation strategy |

**Reserved prefixes.** `firebase_`, `google_`, and `ga_` are reserved for event names, parameter names, and user property names alike.

**DebugView** shows a single device's event stream in near real time once debug mode is enabled — the only practical way to validate a taxonomy before it is baked into a release.

**BigQuery export** is where analytics stops being a dashboard and becomes data: one row per event with nested parameter records. Do **not** assume GA4's `user_pseudo_id` and Crashlytics' `installation_uuid` are a guaranteed common `app_instance_id`; they are different schema fields with no documented automatic join contract. Cross-product joins need an explicitly shared, privacy-reviewed identifier or a documented Firebase Sessions integration where the products expose the same session id.

**Why a wrapper.** Calling `FirebaseAnalytics.logEvent` from a Composable or ViewModel spreads three separate decisions (name, parameter schema, consent) across hundreds of files. A typed facade centralises all three, makes the taxonomy reviewable in one place, makes the whole thing fakeable in tests, and makes a vendor swap a one-module change.

### 5 · Example
```kotlin
// 🔴 Anti-pattern: schema decisions scattered through the UI layer.
@Composable
fun CheckoutButton(cart: Cart, onCheckout: () -> Unit) {
    Button(onClick = {
        Firebase.analytics.logEvent("checkout_button_tapped_v2") {   // schema drift
            param("cart", cart.toString())                           // unbounded + PII risk
            param("user_email", cart.userEmail)                      // 🔴 never
        }
        onCheckout()
    }) { Text("Checkout") }
}

// 🟢 A sealed taxonomy: reviewable in one file, testable, vendor-agnostic.
sealed interface AnalyticsEvent {
    val name: String
    fun parameters(): Bundle

    data class CheckoutStarted(val itemCount: Int, val totalCents: Long, val currency: String) :
        AnalyticsEvent {
        override val name = "checkout_started"
        override fun parameters() = bundleOf(
            "item_count" to itemCount.toLong(),
            "value" to totalCents / 100.0,
            "currency" to currency,          // ISO code, never a formatted price string
        )
    }

    // Variation lives in a PARAMETER, so adding a step costs zero event names.
    data class CheckoutStepCompleted(val step: String) : AnalyticsEvent {
        override val name = "checkout_step_completed"
        override fun parameters() = bundleOf("step" to step)
    }
}

interface Analytics {
    fun track(event: AnalyticsEvent)
    fun setUserProperty(key: String, value: String?)   // max 25 distinct names
}

class FirebaseAnalyticsClient(
    private val delegate: FirebaseAnalytics,
    private val consent: ConsentRepository,
) : Analytics {
    override fun track(event: AnalyticsEvent) {
        if (!consent.analyticsAllowed()) return
        delegate.logEvent(event.name, event.parameters())
    }

    override fun setUserProperty(key: String, value: String?) {
        if (!consent.analyticsAllowed()) return
        require(
            USER_PROPERTY_NAME.matches(key) &&
                RESERVED_PREFIXES.none { prefix -> key.startsWith(prefix, ignoreCase = true) }
        ) {
            "Invalid or reserved Analytics user-property name: $key"
        }
        require(value == null || value.length <= 36) {
            "Analytics user-property values are limited to 36 characters"
        }
        delegate.setUserProperty(key, value)
    }

    private companion object {
        val USER_PROPERTY_NAME = Regex("[A-Za-z][A-Za-z0-9_]{0,23}")
        val RESERVED_PREFIXES = listOf("firebase_", "google_", "ga_")
    }
}

// Tests assert on a list instead of mocking a final SDK class.
class RecordingAnalytics : Analytics {
    val events = mutableListOf<AnalyticsEvent>()
    override fun track(event: AnalyticsEvent) { events += event }
    override fun setUserProperty(key: String, value: String?) = Unit
}
```
For opt-in collection, also set `firebase_analytics_collection_enabled=false` in the manifest so the SDK does not collect before the first runtime decision; the runtime override persists across launches.

```kotlin
// Consent must reach the SDK, not just your wrapper: GA4 has its own consent signals.
Firebase.analytics.setConsent(
    mapOf(
        FirebaseAnalytics.ConsentType.ANALYTICS_STORAGE to
            if (granted) FirebaseAnalytics.ConsentStatus.GRANTED
            else FirebaseAnalytics.ConsentStatus.DENIED,
        FirebaseAnalytics.ConsentType.AD_STORAGE to
            FirebaseAnalytics.ConsentStatus.DENIED,
        FirebaseAnalytics.ConsentType.AD_USER_DATA to
            FirebaseAnalytics.ConsentStatus.DENIED,
        FirebaseAnalytics.ConsentType.AD_PERSONALIZATION to
            FirebaseAnalytics.ConsentStatus.DENIED,
    )
)
Firebase.analytics.setAnalyticsCollectionEnabled(granted)
```
```bash
adb shell setprop debug.firebase.analytics.app com.example.app   # stream to DebugView
adb shell setprop debug.firebase.analytics.app .none.            # turn it off again
```

### 6 · ⚠️ Caveats & gotchas
- **Historical event names remain historical.** You cannot retroactively rename a typo in already collected data, but the 500-name limit is per app user, not a permanent project slot.
- **High-cardinality parameters make reports unusable.** `order_id` as a parameter is fine for BigQuery and useless in the console; the UI cannot aggregate millions of values.
- **`setUserId` and any user-linked property are personal data** and must be covered by your privacy policy and Play Data safety declaration.
- **Debug builds pollute production data** unless you use a separate Firebase project or filter by a `build_type` user property.
- **`screen_view` auto-collection is Activity-based.** A single-Activity Compose app reports one screen unless you log screen views manually at navigation boundaries.
- **Events are batched, not realtime.** Absence of an event in the console within an hour means nothing.
- **BigQuery export is not retroactive** — enable it before you need the history.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "500 events is plenty." | It is 500 distinct developer-defined names **per app user**. Ungoverned experiments still fragment reports and can exhaust the cap for heavy users. |
| "Log everything now, decide later." | Historical data cannot be renamed retroactively, and high-cardinality schemas remain expensive to query and govern. |
| "Analytics is the product team's problem." | Analytics failures look exactly like product failures. Owning the schema is an engineering responsibility. |
| "A wrapper is over-engineering." | The wrapper is what makes consent enforceable in one place and the taxonomy reviewable in one diff. |
| "GA4 gives realtime data." | DebugView is near-realtime for one device. Standard reporting lags hours. |
| "User properties are just more parameters." | They are per-user state, capped at **25**, and applied to every subsequent event. |

### 8 · ✅❌ Pros & cons
| Option | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Firebase/GA4 | Free at high volume, BigQuery export, DebugView | 500-name-per-user and 25-property caps; no automatic documented Crashlytics join key |
| Amplitude / Mixpanel | Purpose-built funnels/cohorts, better exploratory UI | Priced per event or MTU; another SDK and another consent surface |
| Segment-style routing | One instrumentation, many destinations | Adds a hop, a cost, and a second place consent can go wrong |
| Self-hosted (PostHog etc.) | Full data ownership and residency control | You operate ingestion, storage, and dashboards |
| Typed wrapper over any of the above | Vendor swap is one module; tests assert on typed events; consent in one place | Additional API/governance work and the discipline to keep the taxonomy curated |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Parameters for variation (`step`, `source`, `result`) | A new name per variation — it fragments reporting and counts toward each exposed user's 500-name cap |
| A sealed/typed event hierarchy behind an interface | `logEvent` calls in Composables and Fragments |
| A separate Firebase project for debug builds | Filtering production data after the fact |
| BigQuery export from day one for anything analytical | The console UI for high-cardinality analysis |
| Manual `screen_view` in single-Activity Compose apps | Relying on automatic screen tracking there |
| Ids you can join server-side | Emails, names, addresses, or free text in parameters |

### 10 · 🔍 How to observe it
DebugView (per-device live stream) for taxonomy validation; **Realtime** for a 30-minute aggregate sanity check; **Events** for the name inventory and the count against 500; BigQuery for anything that needs a join, a funnel with retroactive definitions, or a crash-to-conversion correlation. `adb logcat -s FA FA-SVC` shows the SDK's own event dispatch when debug logging is enabled.

### 11 · 📚 References
- GA4 event model and reference events: <https://firebase.google.com/docs/analytics/events?platform=android>
- User properties: <https://firebase.google.com/docs/analytics/user-properties?platform=android>
- DebugView: <https://firebase.google.com/docs/analytics/debugview>
- GA4 collection and configuration limits: <https://support.google.com/analytics/answer/9267744>
- Firebase Android setup (project separation per variant): <https://firebase.google.com/docs/android/setup>

---

## Firebase Performance Monitoring

### 1 · In one line
Field performance telemetry — automatic app-start, screen-rendering, and network traces plus your own `Trace`s — bought at the price of a build-time bytecode instrumentation pass you should disable for debug builds.

### 2 · The problem it solves
Macrobenchmark tells you what your app does on *your* device, on a warm filesystem, at full CPU frequency, with no other apps installed. The p90 of your real user base is a different app: thermally throttled, on an encrypted nearly-full filesystem, behind a congested cell tower, with 40 other apps competing for memory. Lab numbers set direction; field numbers set priorities.

### 3 · Why it was designed this way
Instrumenting app start, screen rendering, and supported HTTP client calls *without* code changes requires touching bytecode, so Firebase ships a Gradle plugin that rewrites classes at build time. That is the central trade-off: you get automatic coverage of supported `OkHttp`/`URLConnection` paths and activity rendering, and you pay a measurable build-time cost.

The SDK samples aggressively because uploading a trace per screen per session from every user would cost more than the insight is worth. That makes it a **distribution** tool, not an audit log: you can trust p50/p90 shapes, and you cannot ask "what happened to this specific user at 14:32".

### 4 · 🏗️ How it works internally

**Automatic traces.**

| Trace | What it measures |
|---|---|
| `_app_start` | Completion of Firebase Performance's documented early provider initialisation to the first Activity's `onResume()`; no trace for a process cold-started only by a service or receiver |
| `_app_in_foreground` / `_app_in_background` | Session-level foreground/background durations |
| Screen traces | Per-Activity frame statistics: slow frames (> 16 ms) and frozen frames (> 700 ms) |
| Network requests | Response time, payload sizes, and response codes for `OkHttp` and `HttpURLConnection` calls, captured by the instrumentation plugin |

**Custom traces.** `Trace` is a start/stop timer that can also carry counters (`incrementMetric`) and attributes (string dimensions you can filter by in the console). `HttpMetric` is the manual equivalent for a network client the plugin does not instrument.

> 🟡 *Verify against current release notes.* Firebase's public trace-boundary page names an internal provider class, but that class is not an app-facing API and current SDK startup wiring is implementation-specific. Depend on the `_app_start` metric contract, not the provider's name.

**Build-time cost and how to remove it.** The plugin's transform runs per variant. On large multi-module builds this is one of the more expensive plugins in the graph, and it hurts most where it matters least — the debug edit-build-run loop.

```kotlin
// app/build.gradle.kts — official switch: skip instrumentation for debug variants.
plugins { id("com.google.firebase.firebase-perf") }

android {
    buildTypes {
        debug {
            configure<com.google.firebase.perf.plugin.FirebasePerfExtension> {
                setInstrumentationEnabled(false)
            }
        }
    }
}
```
```properties
# gradle.properties — same effect globally, e.g. for CI unit-test jobs.
firebasePerformanceInstrumentationEnabled=false
```

**Runtime collection is a separate switch** from build-time instrumentation, and confusing the two is the usual source of "we disabled it but builds are still slow" (or "builds are fast but we lost release data"):
- `firebase_performance_collection_enabled=false` in the manifest → collection off, toggleable at runtime via `FirebasePerformance.getInstance().isPerformanceCollectionEnabled = true`.
- `firebase_performance_collection_deactivated=true` → hard off for that build; **cannot** be re-enabled at runtime.

### 5 · Example
```kotlin
// 🔴 Broken — the trace leaks on every failure path, so the metric only ever samples successes.
suspend fun loadFeed(): Feed {
    val trace = Firebase.performance.newTrace("feed_load")
    trace.start()
    val feed = api.feed()          // throws -> stop() never called -> trace discarded
    trace.stop()
    return feed
}

// 🟢 Fixed — always stopped, with attributes for slicing and counters for cache behaviour.
suspend fun loadFeed(source: FeedSource): Feed {
    val connection = networkClass()
    val trace = Firebase.performance.newTrace("feed_load").apply {
        start()
        // Attributes are console filter dimensions. Max 5 per trace, low cardinality only.
        putAttribute("source", source.name)
        putAttribute("connection", connection)       // "wifi" | "cellular" | "offline"
    }
    return try {
        val feed = repository.feed(source)
        trace.incrementMetric("items", feed.items.size.toLong())
        trace.incrementMetric("cache_hits", feed.cacheHits.toLong())
        trace.putAttribute("result", "ok")
        feed
    } catch (error: IOException) {
        trace.putAttribute("result", "io_error")     // failures must be sampled too
        throw error
    } finally {
        trace.stop()
    }
}

// A client the plugin cannot instrument (custom transport, gRPC, WebSocket upgrade).
fun recordUpload(url: String, bytes: Long, block: () -> Int) {
    val metric = Firebase.performance.newHttpMetric(url, FirebasePerformance.HttpMethod.POST)
    metric.setRequestPayloadSize(bytes)
    metric.start()
    try {
        metric.setHttpResponseCode(block())
    } finally {
        metric.stop()
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **A `Trace` that is never `stop()`ped is silently discarded**, which biases the metric towards success. Always `finally`.
- **Attributes are for low-cardinality dimensions** (max 5 per trace). A user id or URL as an attribute makes the console useless and is a privacy problem.
- **Firebase aggregates network traces under URL patterns and does not use query parameters in the reported pattern.** Still never put credentials or personal data in URLs: proxies, servers, other logs, and manual instrumentation can expose them.
- **Sampling means small-N traces are noise.** A custom trace on a screen 0.1 % of users reach will not produce a usable distribution.
- **Console processing is not guaranteed to be immediate.** Use local SDK logs to validate capture; use the console for aggregated field data.
- **The plugin instruments *your* code paths, not the OS.** A slow frame caused by another app's background work still lands on your screen trace.
- **`_app_start` is not process-fork-to-fully-drawn.** It uses Firebase's SDK-defined early-start boundary and ends at the first `onResume()`, so it excludes some bootstrap work and usually ends before meaningful content. Use Macrobenchmark/Perfetto for end-to-end startup.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Disabling collection speeds up builds." | Collection is runtime; the build cost is the *instrumentation plugin*. They are different switches. |
| "It replaces Macrobenchmark." | Macrobenchmark is a controlled, reproducible, pre-merge regression gate. Firebase Perf is an uncontrolled field distribution. You need both. |
| "It replaces JankStats." | Firebase Perf reports slow/frozen frame *counts* per screen. `JankStats` gives per-frame data with your own state attached, so you can attribute jank to a specific UI condition. |
| "Network traces cover everything." | Only clients the plugin instruments. gRPC, WebSocket, and custom transports need `HttpMetric`. |
| "`_app_start` is my complete cold-start time." | It uses an SDK-defined early-start point and ends at first `onResume()`, usually before meaningful content. Use platform startup metrics and instrument your fully-drawn point. |
| "Traces are exact." | They are sampled. Treat them as distributions, not as an event log. |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons / real cost |
|---|---|
| Real-device, real-network percentiles you cannot get in a lab | Sampled and delayed; useless for individual-user debugging |
| Automatic app-start, screen, and network traces with no code | The instrumentation plugin adds real build time on every assemble |
| Custom traces with counters and filterable attributes | 5 attributes/trace and low-cardinality only |
| Free tier covers most apps | Adds SDK size and a small runtime overhead |
| Screen traces give slow/frozen frame counts without wiring anything | Coarser than `JankStats`/Frame Timeline; no per-frame attribution |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Field p50/p90 for start-up, key screens, and API latency | Debugging one user's slow session — use logs and traces you control |
| Custom traces around business-critical flows (checkout, sync, first render) | A trace around every function — sampling will bury the signal |
| `setInstrumentationEnabled(false)` for debug variants | Leaving the plugin on for the edit-build-run loop |
| `HttpMetric` for non-instrumented transports | Assuming coverage you have not verified in the console |
| Macrobenchmark in CI as the regression gate | Firebase Perf as a pre-merge gate — it is too slow and too noisy |
| `JankStats` when you need per-frame attribution | Screen traces for that purpose |

### 10 · 🔍 How to observe it
```bash
# With firebase_performance_logcat_enabled=true in a debug manifest overlay:
adb logcat -s FirebasePerformance
```
Verbose logging confirms that the SDK recorded a trace or request; it does **not** force immediate upload or console processing.
Console → **Performance**: the *Traces* tab for custom and automatic traces (with the attribute filters you set), the *Network* tab for per-endpoint success rate and latency, and per-screen slow/frozen frame percentages. Cross-check against `adb shell dumpsys gfxinfo <package>` and Perfetto's Frame Timeline for anything that looks wrong.

### 11 · 📚 References
- Get started on Android: <https://firebase.google.com/docs/perf-mon/get-started-android>
- App-start/foreground/background trace boundaries: <https://firebase.google.com/docs/perf-mon/app-start-foreground-background-traces?platform=android>
- Custom code traces, counters, and attributes: <https://firebase.google.com/docs/perf-mon/custom-code-traces?platform=android>
- Disabling the SDK and the build-time instrumentation: <https://firebase.google.com/docs/perf-mon/disable-sdk?platform=android>
- `JankStats` for per-frame field data: <https://developer.android.com/topic/performance/jankstats>
- Rendering vitals for the Play-side view: <https://developer.android.com/topic/performance/vitals/render>

---

## Debugging toolbox

### 1 · In one line
Ship debug capability, never debug *surface*: everything in this section belongs to `debugImplementation` or a variant-gated source set, because each one is a working exfiltration path if it reaches production.

### 2 · The problem it solves
The failures that survive to production are the ones you cannot reproduce on your desk: a specific OEM, a specific locale, a 3 % rollout, a cold cache, an expired token. A debug toolbox exists to compress the loop from "user reports it" to "I can see it" — network bodies, database rows, view hierarchy, scheduled work, and feature-flag state, all inspectable on the device that has the bug.

### 3 · Why it was designed this way
The industry moved from **in-app debug servers** to **host-side inspectors** for one reason: an in-app server is code in your APK that speaks a protocol to an outside process. Stetho exposed a Chrome DevTools endpoint from inside the app; if it ever shipped in a release build, it was a data-exfiltration surface.

Android Studio's inspectors instead attach over `adb` to a **debuggable** process using the JVMTI/app-inspection transport. There is nothing in your APK to leak, the capability is gated by the `debuggable` manifest flag rather than by your build discipline, and the platform enforces it.

### 4 · 🏗️ How it works internally

| Tool | What it is | Status |
|---|---|---|
| **Chucker** | An OkHttp `Interceptor` that persists request/response pairs to a Room database and surfaces them in an in-app UI plus a notification | ✅ Actively maintained; publishes a no-op release artefact |
| **Stetho** | An in-app server exposing the Chrome DevTools protocol over `adb forward` | 🔴 **Archived / read-only.** Not maintained. Do not adopt |
| **Network Inspector** | Studio inspector over the app-inspection transport; full request/response, timing, and threads | ✅ Replaces Stetho's network tab |
| **Database Inspector** | Live SQLite browsing and query execution against the running app, with live-updating queries | ✅ Replaces Stetho's database tab |
| **Layout Inspector** | Live view/Compose hierarchy with attributes and recomposition counts | ✅ Replaces Stetho's DOM tab |
| **Background Task Inspector** | WorkManager graph: worker state, constraints, retry counts, chained dependencies | ✅ No Stetho equivalent ever existed |

**Chucker's split-artefact trick** is worth copying in your own debug tooling:
```kotlin
dependencies {
    debugImplementation("com.github.chuckerteam.chucker:library:<version>")
    releaseImplementation("com.github.chuckerteam.chucker:library-no-op:<version>")
}
```
Both artefacts expose the same `ChuckerInterceptor` type, so the OkHttp wiring compiles in every variant while the release build contains an implementation that does nothing. R8 can then remove no-op wiring that it proves dead; the safety property does not depend on that optimisation.

**adb essentials.**

| Command | Use |
|---|---|
| `adb logcat -v threadtime` | The only format with timestamp + pid + tid; everything else loses correlation |
| `adb shell dumpsys activity <pkg>` | Activity/task/process state |
| `adb shell dumpsys gfxinfo <pkg> framestats` | Per-frame timings for the last 120 frames |
| `adb shell dumpsys meminfo <pkg>` | PSS breakdown: Java heap, native heap, graphics, code |
| `adb shell dumpsys jobscheduler` | Whether your `WorkManager` job is actually scheduled |
| `adb shell dumpsys batterystats --charged <pkg>` | Wake locks and wakeups behind Vitals battery warnings |
| `adb bugreport out.zip` | Everything at once — tombstones, ANR traces, dropbox, dumpsys, logs |
| `adb shell am start -W -n <pkg>/<activity>` | Cold-start timing (`TotalTime`) |
| `adb shell am broadcast -a <action> --receiver-foreground` | Exercise the 10 s broadcast ANR path |
| `adb shell pm clear <pkg>` / `pm revoke <pkg> <perm>` | First-run and permission-denial states without a reinstall |
| `adb shell setprop log.tag.<TAG> VERBOSE` | Flip `Log.isLoggable` gates without rebuilding |

**Distribution and lab.** Firebase App Distribution gets a build onto testers' devices without the Play review loop; Firebase Test Lab runs instrumented tests and Robo crawls on physical devices across OEMs and API levels — the practical way to catch the OEM-specific crash that only Vitals' per-model view would otherwise find.

### 5 · Example
```kotlin
// A debug drawer that exists ONLY in the debug source set. The release variant has no such
// class, so there is nothing to accidentally route to.

// src/debug/java/com/example/debug/DebugDrawer.kt
@Composable
fun DebugDrawer(state: DebugState, actions: DebugActions) {
    Column(Modifier.padding(16.dp)) {
        Text("Build ${BuildConfig.VERSION_NAME} (${BuildConfig.BUILD_ID})")
        Text("Endpoint: ${state.apiEndpoint}")
        HorizontalDivider()
        state.featureFlags.forEach { (flag, enabled) ->
            Row(verticalAlignment = Alignment.CenterVertically) {
                Switch(checked = enabled, onCheckedChange = { actions.setFlag(flag, it) })
                Text(flag)
            }
        }
        Button(onClick = actions::clearHttpCache) { Text("Clear HTTP cache") }
        Button(onClick = actions::forceTokenExpiry) { Text("Expire access token") }
        Button(onClick = actions::triggerTestCrash) { Text("Throw test crash") }
    }
}
```
```kotlin
// OkHttp wiring that is identical in every variant. In release, ChuckerInterceptor comes
// from the no-op artefact and R8 removes it.
val client = OkHttpClient.Builder()
    .addInterceptor(AuthInterceptor(tokenStore))
    .addNetworkInterceptor(
        ChuckerInterceptor.Builder(context)
            .maxContentLength(250_000L)
            .redactHeaders("Authorization", "Cookie", "Set-Cookie")   // 🔴 non-negotiable
            .build()
    )
    .build()
```
```kotlin
// build.gradle.kts — make it structurally impossible to ship the drawer.
android {
    sourceSets {
        getByName("debug") { java.srcDir("src/debug/java") }
    }
    buildTypes {
        debug { applicationIdSuffix = ".debug" }   // debug and release coexist on one device
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Chucker persists bodies to the app's database.** Without `redactHeaders`, every access token a tester's device saw is sitting on disk and in a notification preview.
- **Studio inspectors require `android:debuggable="true"`**, which means a *profileable* release build is not enough for Database or Network Inspector.
- **`adb bugreport` is tens of megabytes and contains everything** — other apps' package names, account types, Wi-Fi SSIDs. Treat it as sensitive when attaching to a ticket.
- **`dumpsys batterystats` needs `--charged` after a reset** to give a usable window; otherwise it reports since-boot noise.
- **A debug drawer that flips real feature flags can corrupt real data** if it points at production. Force a non-production endpoint whenever the drawer is present.
- **`applicationIdSuffix` changes the package**, which breaks deep links, OAuth redirect URIs, Firebase config, and signing-hash-based SDKs unless you register the debug id too.
- **Stetho's archive means unpatched transitive dependencies**, which is a supply-chain concern independent of its functionality.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Stetho still works, so it's fine." | 🔴 It is archived and read-only. No fixes, no releases, unpatched transitive dependencies. Studio's inspectors cover every tab it had. |
| "`debugImplementation` guarantees safety." | Only if nothing in a shared source set references it. The no-op-artefact pattern is what makes the wiring compile everywhere while shipping nothing. |
| "Network Inspector shows what Chucker shows." | Chucker runs *on the device* and is available to testers with no cable and no Studio; the inspector needs a connected debuggable process. They are complements. |
| "Test Lab replaces real-device testing." | It catches OEM/API-level breakage. It cannot reproduce thermal throttling, poor connectivity, or a two-year-old device with 400 apps installed. |
| "A debug drawer is a nice-to-have." | It is often a high-leverage internal tool: forcing token expiry, empty states, and error paths makes otherwise difficult states deterministic. |

### 8 · ✅❌ Pros & cons
| Tool | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Chucker | On-device, no cable, works for non-technical testers, notification shortcut | Persists bodies to disk; needs header redaction; a real (if small) debug APK size cost |
| Studio Network/Database/Layout Inspectors | Nothing in the APK; live queries; recomposition counts | Requires a debuggable process and a connected Studio |
| Background Task Inspector | The only good view of WorkManager state and constraints | Debuggable builds only |
| Debug drawer | Turns unreachable states into one tap | You maintain it; a leak into release is a security incident |
| Firebase Test Lab / App Distribution | Real OEM coverage; fast tester distribution | Per-minute cost; flaky-device noise; tester onboarding friction |
| 🔴 Stetho | — | Archived. Do not adopt |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Chucker for tester-facing network inspection | Chucker without `redactHeaders` |
| Studio inspectors for developer-machine debugging | Stetho — archived; the inspectors replace it entirely |
| `debugImplementation` + a `-no-op` release artefact | `if (BuildConfig.DEBUG)` guards around real debug code — it still ships |
| A `src/debug` source set for the whole drawer | A drawer behind a runtime flag in the release variant |
| `adb bugreport` when you need everything at once | Attaching a raw bugreport to a public ticket |
| Test Lab for OEM/API matrix coverage | Test Lab as a substitute for field telemetry |

### 10 · 🔍 How to observe it
```bash
adb shell dumpsys package com.example.app | grep -i debuggable   # confirm what you shipped
adb shell am start -W -n com.example.app/.MainActivity           # TotalTime = cold start
adb shell dumpsys gfxinfo com.example.app framestats | head -40
adb shell dumpsys jobscheduler | grep -A20 com.example.app
```
Studio: **View → Tool Windows → App Inspection** hosts the Network, Database, and Background Task inspectors against a running debuggable process.

### 11 · 📚 References
- Chucker: <https://github.com/ChuckerTeam/chucker>
- Stetho (🔴 archived): <https://github.com/facebookarchive/stetho>
- Network profiler/inspector: <https://developer.android.com/studio/profile/network-profiler>
- Database Inspector: <https://developer.android.com/studio/inspect/database>
- Layout Inspector: <https://developer.android.com/studio/debug/layout-inspector>
- Background Task Inspector for WorkManager: <https://developer.android.com/topic/libraries/architecture/workmanager/how-to/debugging>
- `adb` and `dumpsys`: <https://developer.android.com/tools/adb> · <https://developer.android.com/tools/dumpsys>
- Firebase Test Lab and App Distribution: <https://firebase.google.com/docs/test-lab> · <https://firebase.google.com/docs/app-distribution>

---

## On-call triage playbook

### 1 · In one line
Triage is a lookup table from *signal* to *evidence* to *decision* — its value is that it removes judgement from the first ten minutes, when judgement is worst.

### 2 · The problem it solves
At 02:00, with a metric moving and a rollout in flight, the failure mode is not ignorance — it is **searching**. Which dashboard, which filter, which artefact, who can halt the rollout. A playbook converts that search into a lookup, and converts "should we roll back?" from an argument into a pre-agreed threshold.

### 3 · Why it was designed this way
Staged rollout is a **circuit breaker**: a small initial percentage limits blast radius while the release accumulates its precomputed sample requirement. The halt criteria have to be written *before* the release, because during an incident everyone is motivated to interpret ambiguous data optimistically. Committing to numbers in advance is the entire mechanism.

Rollout percentage cannot be *decreased* on Play, and users who took the new version keep it — so "halt" means stop new users receiving it, not undo. That asymmetry is why the criteria must be conservative and why a forward hotfix is usually faster than any rollback.

### 4 · 🏗️ How it works internally

| Signal | Where to look | Likely cause | First fix |
|---|---|---|---|
| Crash spike in one version | Crashlytics issue + retraced stack + release diff | Regression; often a missing `-keep` rule or a schema change | Halt rollout, hotfix, verify `mapping.txt` archived |
| Crash spike on **one device model** | Vitals per-model view | OEM/driver/ABI-specific path | Reproduce in Test Lab on that model |
| Crash spike with **no code change** | Vitals + backend deploy log | Server contract change, expired cert, flag flip | Roll back the *server* change first |
| User-perceived ANR rise | Vitals ANR cluster → `ApplicationExitInfo` trace → Perfetto | Main-thread I/O, lock contention, slow provider/receiver | Move work off main; bound transactions |
| ANR with `main` `Runnable`, low `utm` | ANR trace `schedstat` | CPU starvation, not your code path | Reduce background thread count/priority |
| Frozen frames, no ANR | `JankStats` + Frame Timeline + Firebase Perf screen traces | Layout/draw cost, GC, image decode, main-thread decode | Profile the screen, defer or cache |
| Wake-lock warning | `dumpsys batterystats --charged` + Vitals | Missing `release()` on an exception path; unbounded loop | Timeout on `acquire()`, `finally { release() }` |
| Excessive wakeups | Vitals + `dumpsys alarm` | Aggressive `AlarmManager` use, often inside an SDK | Move to WorkManager with constraints |
| Funnel drop, clean crash rate | GA4 funnel; Crashlytics correlation only with a privacy-reviewed shared key | Silent failure, layout break, latency | Segment by version, device, locale, connection |
| Report volume collapses | Crashlytics upload logs + release config | SDK init broken, consent gate stuck, handler chain broken | Verify with a forced test crash on a release-configured build |
| LMK-kill rate rises | `ApplicationExitInfo` `REASON_LOW_MEMORY` + PSS | Leak or new cache | Heap dump; compare PSS across versions |

**Release-health gating.** An illustrative staged sequence, with each stage held until its precomputed sample requirement is met:

```text
1 % → 5 % → 20 % → 50 % → 100 %
```

| Halt criterion | Threshold |
|---|---|
| Crash rate vs the previous stable release | Any statistically significant increase |
| Absolute user-perceived crash rate | > **1.09 %** of daily active users (Play's bad-behaviour line) |
| Absolute user-perceived ANR rate | > **0.47 %** of daily active users |
| Any single new crash signature | > 0.1 % of sessions in the stage |
| Per-device-model crash or ANR rate | > **8 %** on any model with meaningful volume |
| Non-crash guard (checkout/sign-in success) | Any drop outside the pre-agreed noise band |

Only the bold Play thresholds are platform-defined. The signature and business thresholds above are example team policy and require release-specific sample/error bounds.

There is no universal "5,000 DAU" significance floor. Compute the required sample from the baseline rate, minimum detectable regression, desired power, and sequential-testing policy; until that release-specific floor is reached, hold rather than promote.

### 5 · Example
```kotlin
/**
 * Encode the halt criteria so promotion is a computation, not an argument. Run this against
 * the Play Developer Reporting API and your own SDK metrics on a schedule.
 */
data class StageMetrics(
    val sampledDau: Int,
    val minimumSampledDau: Int,   // computed before release from baseline/effect size/power
    val crashRate: Double,          // user-perceived, per DAU
    val anrRate: Double,            // user-perceived (input dispatch), per DAU
    val baselineCrashRate: Double,  // the currently stable release
    val worstModelCrashRate: Double,
    val worstCrashModelSampledDau: Int,
    val worstModelAnrRate: Double,
    val worstAnrModelSampledDau: Int,
    val minimumModelSampledDau: Int,
    val crashRegressionConfirmed: Boolean,
    val checkoutSuccessRate: Double,
    val baselineCheckoutSuccessRate: Double,
    val checkoutRegressionConfirmed: Boolean,
)

sealed interface RolloutAction {
    data object Promote : RolloutAction
    data object Hold : RolloutAction
    data class Halt(val reason: String) : RolloutAction
}

fun evaluate(m: StageMetrics): RolloutAction = when {
    m.sampledDau < m.minimumSampledDau -> RolloutAction.Hold
    m.crashRate > 0.0109 -> RolloutAction.Halt("crash rate ${pct(m.crashRate)} > Play 1.09%")
    m.anrRate > 0.0047 -> RolloutAction.Halt("ANR rate ${pct(m.anrRate)} > Play 0.47%")
    m.worstCrashModelSampledDau >= m.minimumModelSampledDau &&
        m.worstModelCrashRate > 0.08 ->
        RolloutAction.Halt("per-model crash rate > 8%")
    m.worstAnrModelSampledDau >= m.minimumModelSampledDau &&
        m.worstModelAnrRate > 0.08 ->
        RolloutAction.Halt("per-model ANR rate > 8%")
    m.crashRegressionConfirmed && m.crashRate > m.baselineCrashRate * 1.20 ->
        RolloutAction.Halt("crash rate regressed 20% vs stable")
    m.checkoutRegressionConfirmed &&
        m.checkoutSuccessRate < m.baselineCheckoutSuccessRate - 0.01 ->
        RolloutAction.Halt("checkout success dropped >1pp with a clean crash rate")
    else -> RolloutAction.Promote
}

private fun pct(v: Double) = "%.3f%%".format(v * 100)
```

The business guard on the last branch is the one teams forget: a release can be *more* stable and still be a disaster, because the crash you removed was the one that reset a broken cart. The 20 % and one-point comparisons are policy thresholds; the two `...Confirmed` inputs represent the chosen confidence/credible-interval test crossing those boundaries.

### 6 · ⚠️ Caveats & gotchas
- **Vitals lags 1–2 days.** Your rollout tripwire must be SDK-side; Vitals is the verdict, not the alarm.
- **Play rollout percentage cannot be decreased**, and existing installs keep the new version. Halting stops *new* users only.
- **A halted rollout still leaves users on the bad build.** Plan the forward hotfix at the same time you halt.
- **Version mixing.** During a rollout, dashboards blend versions unless filtered — always filter by version code before drawing a conclusion.
- **Crash-rate improvements can be artefacts.** A crash on startup means fewer sessions, which can *lower* per-session rates. Per-DAU denominators are less gameable.
- **A "no code change" spike is usually a server or flag change.** Check deploy and flag timelines before reading a single stack trace.
- **Alert fatigue is the real failure mode.** An alert nobody acts on is worse than no alert.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Rolling back the release fixes it." | Play cannot un-install a version. Halt + hotfix is the only real path; a rollback only helps users who have not updated yet. |
| "Crash-free rate is the release gate." | It misses ANRs, frozen frames, LMK kills, and every silent functional regression. Gate on a small set including a business metric. |
| "1 % is always enough to learn." | The useful sample depends on total DAU, baseline rate, and the effect size; compute it rather than reasoning from rollout percentage. |
| "The on-call engineer decides whether to halt." | Halt criteria are decided before the release. On-call executes them. |
| "One dashboard is the source of truth." | Vitals, your crash SDK, and your analytics disagree by design. Know which is authoritative for which question. |
| "Fix forward is always faster." | Only if the release train is fast. If a hotfix takes 12 hours through review, halting sooner matters more. |

### 8 · ✅❌ Pros & cons
| Practice | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Staged rollout with written halt criteria | Bounds blast radius; removes argument from the decision | Adds hold time; needs enough DAU per stage |
| Automated evaluation against the Reporting API | Consistent, unemotional, runs at 02:00 | Needs API integration and maintenance; false halts erode trust |
| A business-metric guard alongside crash/ANR | Catches silent functional regressions | Requires a stable, low-noise metric and an agreed noise band |
| Per-model Vitals monitoring | Finds OEM-specific breakage the average hides | Noisy for low-volume models |
| A written triage table | Compresses the first ten minutes | Goes stale unless it is updated after each incident |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Staged rollout for every release | 100 % rollouts for anything but a verified hotfix |
| SDK-side metrics as the tripwire | Vitals as the tripwire — it is 1–2 days late |
| Per-DAU denominators | Per-session rates — a startup crash improves them |
| Halting at the first threshold breach | Debating whether the signal is real while the rollout continues |
| A pre-agreed hotfix path | Planning the hotfix after halting |
| Filtering every dashboard by version code | Reading blended-version data during a rollout |

### 10 · 🔍 How to observe it
Play Console → **Release → Production** shows the rollout percentage, the per-version Vitals split, and the halt control. The Play Developer Reporting API exposes crash/ANR rate metric sets programmatically for automated gating. Pair it with your crash SDK's velocity alerts (minutes, not days) and a single dashboard that shows crash rate, ANR rate, and one business metric side by side, all filtered by version code.

### 11 · 📚 References
- Vitals metrics used as gates: <https://developer.android.com/topic/performance/vitals/crash> · <https://developer.android.com/topic/performance/vitals/anr>
- Vitals overview and Play Console integration: <https://developer.android.com/topic/performance/vitals> · <https://support.google.com/googleplay/android-developer/answer/9844486>
- Post-mortem evidence sources: <https://developer.android.com/studio/debug/bug-report> · <https://developer.android.com/reference/android/app/ApplicationExitInfo>

---
## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `Thread.UncaughtExceptionHandler` chain | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Each handler receives the same request and may forward to its successor — but *every* handler in a correct chain processes it, and the chain must terminate in process death rather than in "someone handled it". A qualified CoR, not the canonical one | Handler = each installed `UncaughtExceptionHandler`; successor = the reference captured at install time; request = `(Thread, Throwable)`; terminal handler = `RuntimeInit.KillApplicationHandler`. Dependency points **backwards in install order**: the last installed runs first |
| `ChainingCrashHandler` / Crashlytics wrapping the previous handler | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) ✅ | Same interface in and out, added behaviour (persist to disk) before delegating to the wrapped instance. Canonical | Component = `Thread.UncaughtExceptionHandler`; ConcreteComponent = the previously installed handler; Decorator = your reporter; Client = `Thread.dispatchUncaughtException` |
| `Timber.Tree` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) + [Composite](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#composite) 🟡 | Each `Tree` is an interchangeable logging policy (Strategy); `Timber` itself implements the same `log` contract and fans out to the forest, so callers cannot tell a single tree from many (Composite) | Strategy = `DebugTree` / `CrashReportingTree`; Context = call sites; Composite = the `Timber` static forest; Leaf = each planted `Tree`. Call sites depend only on `Timber` |
| OkHttp `Interceptor` (Chucker, auth, logging) | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) ✅ | An interceptor may short-circuit by returning a `Response` or forward via `chain.proceed(request)`. Canonical, including the ability to stop the chain | Handler = each `Interceptor`; Context = `Interceptor.Chain`; request/response = the message; terminal handler = `CallServerInterceptor` |
| `Analytics` / `CrashApi` wrapper over vendor SDKs | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) ✅ | Presents a small domain-shaped API over a larger third-party subsystem, and is the single place consent and naming are enforced | Facade = `Analytics`; Subsystem = `FirebaseAnalytics` + consent SDK; Clients = ViewModels and use cases, which never see the vendor type |
| `StrictMode.ThreadPolicy.Builder` / `VmPolicy.Builder` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) ✅ | Stepwise configuration of an immutable policy with many optional detectors and penalties | Builder = the nested `Builder`; Product = the immutable `ThreadPolicy`/`VmPolicy`; Director = your `Application` |
| `CrashUploadWorker` / `WorkRequest` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) 🟡 | The persisted `WorkRequest` is a deferred invocation, but it has no undo and WorkManager resolves the receiver at execution time. `BackoffPolicy` is merely a configuration enum, not a Strategy object | Command-like value = the persisted `WorkRequest`; Invoker = WorkManager's scheduler; Receiver = `CrashUploadWorker`/`CrashApi`; Factory = `HiltWorkerFactory` |
| Crashlytics custom keys + breadcrumb ring | [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) 🟡 | Captures bounded external state to be restored *for interpretation* later — but it is never restored *into* the originator, which is what makes it approximate | Originator = app state; Memento = the key/breadcrumb snapshot in the session file; Caretaker = the crash SDK |
| `BreadcrumbRing` | **not** a GoF pattern | A fixed-capacity circular buffer. Calling it Producer-Consumer overstates it — there is no queue, no blocking, and no consumer until a crash | — |
| `CrashFingerprinter` | **not** a GoF pattern | A versioned pure function. It is a *policy* with a version number, not a Strategy: nothing selects between implementations at runtime | — |
| Firebase Performance `Trace` | **not** Command, **not** Memento | `start()`/`stop()` on a mutable timer that reports to the SDK. It carries no receiver, no invoker, no undo, and its metrics are never restored into anything. It is a scoped measurement handle | — |
| Play Vitals | **not** Observer | Nothing registers, nothing is notified, and there is no subject-observer link in your process. Play aggregates platform telemetry out-of-band; the direction of data flow is the *only* thing it shares with Observer | — |
| `ApplicationExitInfo` | **not** Observer, **not** a listener | A pull-based historical query answered by `ActivityManagerService`. There is deliberately no callback, because the process that would receive it no longer exists | — |
| Stetho | **not** an Adapter despite the "bridge" wording | An in-app server speaking the Chrome DevTools protocol. It converts nothing between two client-expected interfaces | 🔴 archived; replaced by Studio's App Inspection tools |

```mermaid
flowchart TD
  subgraph Chain["UncaughtExceptionHandler chain (last installed runs first)"]
    App[Your ChainingCrashHandler] --> Sdk[Crashlytics handler]
    Sdk --> Kill[RuntimeInit.KillApplicationHandler]
  end
  Call[App call sites] --> Timber
  Timber --> DebugTree
  Timber --> CrashTree[CrashReportingTree]
  CrashTree --> Sdk
  Call --> Facade[Analytics facade]
  Facade --> GA4[FirebaseAnalytics]
  App --> Disk["Crash file (disk)"]
  Disk --> Worker[CrashUploadWorker]
  Worker --> Backend[CrashApi]
```

---

## 🎤 Senior-level questions

- **Q: Why must a crash handler chain instead of swallowing — what concretely breaks?**
  **A:** Four things, in order of how badly they bite. `ActivityManagerService` is never told through the crash path, so no crash DropBox entry is written and a later `ApplicationExitInfo` record is not guaranteed to say `REASON_CRASH`. Every handler installed before yours is silently disabled — including the crash SDK you are paying for. Android's terminal handler does not kill the process, so a main-thread failure can leave it holding windows, wake locks, and service state; a background-thread failure can leave corrupted state running. The next failure then occurs somewhere unrelated. The correct shape is bounded synchronous capture, delegation to the previous handler, and `Runtime.halt(10)` if that handler is absent, throws, or unexpectedly returns.

- **Q: Why did Android make ANR detection a system responsibility with per-operation timeouts, rather than a single global "app is slow" watchdog?**
  **A:** Because the cost of a false positive differs per operation. Input has a user physically waiting, so 5 s is right. A background sync broadcast has nobody watching, and killing a legitimate 30 s sync would be worse than waiting — hence 60 s. A single global timeout would have to be the maximum of all of them, making it useless for input, or the minimum, making it destructive for background work. The per-operation design puts the deadline where the platform subsystem is awaiting completion of that specific contract. Android 14 then made broadcast deadlines a *range* rather than a constant, because a CPU-starved low-end device was generating ANRs that told developers nothing actionable.

- **Q: Why is `ApplicationExitInfo` a pull API with no callback?**
  **A:** Because there is no process left to call back into. The information only exists once the process is gone, and it is produced by `ActivityManagerService`, not by your app. A push design would require either resurrecting your process to deliver the news — which is exactly the battery behaviour the platform spent a decade eliminating — or a persistent listener process, which no app is allowed. So the API is a bounded per-package ring that the *next* process reads. The consequence you have to design around is that a user who never reopens the app is permanently invisible to you.

- **Q: Production. Play Vitals shows a rising ANR rate; Crashlytics shows nothing. Diagnose.**
  **A:** Expected, not contradictory. Crashlytics relies on `ApplicationExitInfo` for system-attributed ANRs, so it has no such records on Android 10 and below and needs the user to relaunch on supported versions. Other SDK watchdogs can report suspected hangs, but those are not authoritative ANR records. Vitals is collected system-side on every release. So: confirm in Vitals whether the ANRs are *user-perceived* (input dispatch) or broadcast/service, filter by version code and device model, pull traces from the ANR cluster, and separately add `ApplicationExitInfo` collection at startup so you get the trace plus your own session context.

- **Q: Production. Crash-free users is 99.96 %, but support volume tripled after the release. Where do you look?**
  **A:** Everything that is not a crash. Frames over 700 ms feel like a hang and never appear in a crash dashboard. ANRs, which your SDK may not see. LMK kills — `ApplicationExitInfo.REASON_LOW_MEMORY` — which look to the user like the app "closing itself". And silent functional regressions: a funnel drop with a clean crash rate. The concrete sequence is Vitals ANR + frozen-frame views, `ApplicationExitInfo` reason histogram by version, then a GA4 funnel comparison filtered by version code. This is exactly why a release gate should include one business metric alongside crash and ANR rates.

- **Q: A release ships with unreadable obfuscated stacks. What went wrong, and what is the permanent fix?**
  **A:** `mapping.txt` for that exact build was never uploaded or was overwritten. R8 renaming is not reversible — without the mapping, those traces are permanently undecodable. Usually the cause is a release built outside CI, or a rebuild that produced a different mapping for the same `versionCode`. The permanent fix has three parts: `mappingFileUploadEnabled = true`, archiving `mapping.txt` as a release-blocking CI artefact keyed to `versionCode` *and* a build ID you also bake into `BuildConfig`, and making release builds impossible outside CI. Note that NDK symbols are a *separate* mechanism — they need `nativeSymbolUploadEnabled`, unstripped `.so` files whose ELF build IDs match the shipped binaries, the NDK installed on the upload machine, and an explicit `uploadCrashlyticsSymbolFile<Variant>` task that `assembleRelease` does not run for you.

- **Q: You are given an ANR trace where `main` is `Runnable`. How does your analysis differ from a `Blocked` main thread?**
  **A:** `Blocked` gives you an attribution path: read the `waiting to lock <addr>` line and grep the same address for the `locked <addr>` owner. `Runnable` gives you none, so you go to the header instead: `utm`/`stm` tell you how much CPU the thread actually consumed, and `schedstat`'s second field tells you how long it spent waiting for a core. High `utm` means your code is genuinely busy — profile it. Low `utm` with a large run-queue wait means CPU starvation: the fix is fewer or lower-priority background threads, or nothing at all if another app is responsible. Confirm with Perfetto's `sched` track; the ANR trace alone cannot distinguish the two.

- **Q: Why does a crash reported by a user at 09:00 appear in the dashboard at 14:00?**
  **A:** The report is written synchronously to disk in the handler and uploaded on the **next cold start**. The crashing process has no time and often no connectivity, and any async work — coroutine, `Handler.post`, WorkManager enqueue — is not guaranteed to run before `SIGKILL`. So the timeline is: crash at 09:00, user reopens at 13:40, upload, processing and grouping, visible at 14:00. The corollary is that a crash so severe that users uninstall instead of reopening is systematically **under**-reported by every SDK — Play Vitals is the only source that sees it.

- **Q: `encodeToByteArray().take(MAX)` appears in a crash serialiser under review. What do you say?**
  **A:** It does not compile — `ByteArray.take(n)` returns `List<Byte>` and `OutputStream.write` has no such overload. Fixing the type is not enough: cutting an encoded document at an arbitrary byte can split a multi-byte UTF-8 sequence and always breaks JSON structure, so you have traded a truncated report for an unparseable one. And the `String.take(n)` calls on the fields bound UTF-16 code units, not bytes, so a message with emoji is up to 4× the budget. The fix is to bound the *inputs* and re-encode: drop optional fields in priority order until one complete document fits the fixed buffer. Escaping non-ASCII as `\uXXXX` makes the byte accounting exact and makes UTF-8 splitting structurally impossible.

- **Q: A team wants to classify "sentinel file still present at startup" as a crash. Why is that wrong?**
  **A:** Because the sentinel survives low-memory kills, `am force-stop`, swipe-away from Recents, reboots, app updates, cached-process reclamation, and the freezer — none of which are crashes. There is also no reliable clean-shutdown callback on Android: `onDestroy()` is not guaranteed and `Application.onTerminate()` is never called on a device. So the sentinel can only prove "we did not observe a clean exit". Use it only as a session marker, then correlate process name/time with `ApplicationExitInfo`: user-requested exits and system/freezer kills are non-crashes; `REASON_ANR`, `REASON_CRASH`, and `REASON_CRASH_NATIVE` are failures; unmatched records stay unknown.

- **Q: Why can't WorkManager instantiate a `Worker` with injected constructor parameters, and what are the two ways to fix it?**
  **A:** WorkManager recreates workers by reflection after process death, from a class name persisted in its database. Its default factory only knows the `(Context, WorkerParameters)` constructor, so any extra parameter makes instantiation fail and the work is marked `FAILED`. Fix one: `@HiltWorker` with `@AssistedInject` on the constructor and `@Assisted` on the two known parameters, then a `HiltWorkerFactory` supplied through `Configuration.Provider` — and you must remove `WorkManagerInitializer` from `androidx.startup` in the manifest, or the default configuration wins. Fix two: implement `WorkerFactory.createWorker` yourself and pass it to the same `Configuration.Builder`.

- **Q: Why should analytics go through a typed facade, given the extra indirection?**
  **A:** Four reasons that are not stylistic. GA4 app streams support **500 distinctly named events per app user**; that is not a permanent project-wide slot pool, but an ungoverned taxonomy still fragments reports and can exhaust the cap for heavy users. Historical events cannot be retroactively renamed, so names need one reviewable location. Consent must be enforced at one boundary and at the SDK, and a sealed hierarchy lets tests assert on typed values instead of mocking a final SDK class. Vendor replacement is the fourth and weakest benefit.

- **Q: What does Play's "8 %" figure actually mean, and why does the distinction matter operationally?**
  **A:** It is the **per-phone-model** bad-behaviour threshold, for both crashes and ANRs. The overall thresholds are **1.09 %** of daily active users for user-perceived crashes and **0.47 %** for user-perceived ANRs. It matters because an app can sit comfortably under both overall thresholds while being catastrophic on one OEM device; Play can reduce visibility on those models and show a store-listing warning. Averaging across models is exactly how that regression stays invisible — the per-model view is the first place to look when a metric moves without a code change.

- **Q: When would you genuinely build your own crash reporter?**
  **A:** Air-gapped, on-prem, or regulated deployments where no vendor may receive data; a consent regime no vendor SDK models; or feeding an existing internal incident pipeline. "We want more control" is not a reason. The honest cost is out-of-process native unwinding, symbol storage keyed by build ID, grouping and deduplication, retention and deletion obligations, and surviving a crash storm when a bad release makes millions of devices upload at once. The *educational* value is high and cheap: writing the handler is what teaches you why reports arrive hours late, why a lost `mapping.txt` is unrecoverable, and why your crash-free rate will never match Play's.

---

## ✅ Best practices checklist

- 🔴 **Chain to the previously installed `UncaughtExceptionHandler`.** Capture, delegate, and use `Runtime.halt(10)` only if the delegate is absent, throws, or returns. Never swallow.
- 🔴 **Archive `mapping.txt` per release** keyed to `versionCode` and a build ID you also bake into `BuildConfig`. Losing it makes that release permanently undecodable.
- 🔴 **Run the NDK symbol-upload task explicitly in CI** if you ship `.so` files — `assembleRelease` does not, and the ELF build IDs must match the shipped binaries exactly.
- 🔴 **Never log PII, tokens, auth headers, full URLs with query parameters, or request/response bodies.** `adb logcat` needs no root, and crash breadcrumbs leave the device.
- 🔴 **Redact before storing, not before uploading.** Anything sitting in `filesDir` is already personal data on the device.
- 🔴 **Do no blocking disk or network work in `ContentProvider.onCreate()`, `BroadcastReceiver.onReceive()`, or `Service.onCreate()`.** Their platform deadlines vary by operation and process state, and the clock starts before your first line runs.
- 🔴 **Never ship `StrictMode`, Chucker's real artefact, Stetho, or a debug drawer in release.** Use `debugImplementation` plus a `-no-op` release artefact, or a `src/debug` source set — not `if (BuildConfig.DEBUG)`.
- 🔴 **Bound every crash payload before encoding**, never by truncating encoded bytes. `ByteArray.take()` returns `List<Byte>`; `String.take()` counts UTF-16 units.
- 🔴 **Never classify a surviving sentinel file as a crash.** Correlate with `ApplicationExitInfo` or your crash rate is fiction.
- 🔴 **Release the wake lock in a `finally`, and always pass a timeout to `acquire()`.** Vitals totals all non-exempt partial wake locks over a 24-hour period.
- 🟠 Enable `StrictMode` `penaltyLog()` in every debug build from day one; introduce `penaltyDeath()` one detector at a time, and never use `detectAll()`.
- 🟠 Collect `ApplicationExitInfo` at startup and handle both `REASON_MEMORY_LIMITER` and `REASON_OTHER` with a description containing `MemoryLimiter:`; do not parse the rest of that unstable string.
- 🟠 Plant `Timber.DebugTree()` only in debug — its stack-capturing tag derivation is expensive and yields obfuscated tags in release.
- 🟠 Strip `Log.v`/`Log.d` with `-assumenosideeffects`, keep `w`/`e`, and prefer format-arg overloads so the message is not built when nothing consumes it.
- 🟠 Put event variation in **parameters**, not in event names — GA4's 500 developer-defined names are capped per app user, and historical schema mistakes cannot be renamed retroactively.
- 🟠 Keep analytics behind a typed facade and enforce consent there **and** at the SDK (`setConsent`, `setAnalyticsCollectionEnabled`).
- 🟠 Use a separate Firebase project for debug builds so test data never enters production analytics.
- 🟠 Disable Firebase Performance's build-time instrumentation for debug variants; keep runtime collection settings separate from it.
- 🟠 Always `stop()` a `Trace` in a `finally` — an abandoned trace is discarded, which biases the metric towards successes.
- 🟠 Reserve `recordException` for handled errors you would act on; use `crashlytics.log()` for breadcrumbs. Non-fatals are queued report events, only eight are retained per session, and they normally send on a later launch/fatal.
- 🟠 Set internal SLOs well below Play's thresholds (1.09 % crash / 0.47 % ANR per DAU) and gate staged rollouts on SDK-side signal, because Vitals lags 1–2 days.
- 🟠 Write halt criteria **before** the release, include one business metric alongside crash and ANR rates, and plan the forward hotfix at the same time — Play rollouts cannot be reversed.
- 🟠 Filter every dashboard by version code during a rollout; blended-version data will mislead you.
- 🟠 If you run an in-app ANR watchdog, gate it on visible UI rather than foreground-service process importance, require consecutive misses, suppress it under a debugger, rate-limit it, and sample only the main thread.
- 🟠 Check the per-device-model Vitals view first when a metric moves with no code change.

---

**Previous:** [← 14 · Performance, Memory & Leaks](14-performance-and-memory.md) · **Index:** [README](README.md) · **Next:** [16 · Gradle, Build, R8 & App Delivery →](16-gradle-build-r8-delivery.md)
