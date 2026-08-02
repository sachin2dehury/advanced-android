# 15 · Crashes, ANRs & Observability

> Shipping an Android app is easy. *Operating* one is the hard part: you cannot attach a debugger to a user's phone, so every production failure has to be reconstructed from a stack trace someone else's device wrote to disk, a thread dump the system captured while your app was already hung, and a Play dashboard whose denominators are not the ones your SDK uses. This chapter is about the machinery that produces those artefacts, and how to read them.

**In this chapter:**
[Precise definitions](#precise-definitions) · [Crashes](#crashes-on-android) · [ANRs](#anrs) · [Reading an ANR trace](#reading-an-anr-trace) · [`ApplicationExitInfo`](#applicationexitinfo) · [`StrictMode`](#strictmode) · [Logging & Timber](#logging--timber) · [Crash reporting](#crash-reporting--crashlytics) · [Play Vitals](#play-vitals--android-vitals) · [Build your own reporter](#building-your-own-crash-reporter-a-mini-crashlytics) · [Analytics](#analytics--product-observability) · [Firebase Performance](#firebase-performance-monitoring) · [Debugging toolbox](#debugging-toolbox) · [Triage playbook](#on-call-triage-playbook) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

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
  I --> J[Staged rollout: continue or halt]
```

---

## Precise definitions

Most production arguments are really definition arguments. Pin these down first.

| Term | Precise definition | Why the sloppy version misleads |
|---|---|---|
| **Crash** | Process termination initiated by the runtime because an exception propagated out of every handler on a thread, or because a fatal signal was delivered and not handled. | "The app closed" also covers LMK kills, `finish()`, and user swipe-away — none of which are crashes. |
| **Non-fatal** | An exception you caught and *chose* to report (`recordException`). The process keeps running. | Non-fatals do not affect Play Vitals and do not prove the user was affected. Thousands of them drown the crash list. |
| **Exit** | The process ceased to exist, for any of ~18 reasons enumerated by `ApplicationExitInfo`. | A crash is one kind of exit. Most exits are perfectly normal cached-process reclamation. |
| **ANR** | The system observed that your app failed to complete a *specific system-dispatched operation* (input, broadcast, service start, provider publish, job callback) within that operation's timeout, and recorded it. | An ANR is not "the app was slow". It is a missed deadline on a system contract; a busy app that never receives input can be slow forever without an ANR. |
| **User-perceived ANR** | Currently, only `Input dispatching timed out` ANRs. This is the core vital Play ranks on. | Broadcast/service ANRs still hurt users but are counted separately and do not gate discoverability the same way. |
| **Jank** | A single frame that missed its presentation deadline (16.6 ms at 60 Hz, 11.1 ms at 90 Hz, 8.3 ms at 120 Hz). | Jank is per-frame and recoverable. Tens of thousands of janky frames can occur with zero ANRs. |
| **Frozen frame** | A frame that took longer than ~700 ms to render, in Play Vitals terminology. | Feels like a hang, is *not* an ANR, and will never appear in an ANR dashboard. |
| **Crash rate (Vitals)** | Percentage of **daily active users** who experienced at least one crash. | Crashlytics' "crash-free users" uses a different window, a different denominator, and only counts crashes its SDK saw. The two numbers will never match. |
| **Tombstone** | The native crash report `debuggerd`/`crash_dump` writes to `/data/tombstones/`. Protobuf-encoded since Android 12. | It is not produced by your process; it is produced by a separate process that ptrace-attaches to yours. |
| **Breadcrumb** | A small, bounded, redacted event recorded during normal execution and attached to a later failure report. | It is not a log. Logcat is not uploaded; breadcrumbs are. Anything you put in one leaves the device. |

---

## Crashes on Android

### 1 · In one line
A crash is the runtime deciding your process cannot safely continue — and Android's contract lets you *observe* that decision through exactly one global, static hook that you must decorate rather than replace.

### 2 · The problem it solves
Plain Java lets a thread die from an uncaught exception while the JVM keeps running. On a phone that is the worst possible outcome: the process still holds its window tokens, its `Surface`, its foreground-service slot, its wake locks, and its Binder threads, but nothing will ever draw again. The user sees a frozen black window they cannot dismiss, and the system cannot reclaim the resources because the process is technically alive.

Android's answer, installed before any app code runs, is to make "uncaught exception" mean "this process dies, deterministically, and the system is told why". `RuntimeInit` sets that up in every forked process, which is why even a `Hello World` with no error handling produces a `FATAL EXCEPTION` block in logcat, a DropBox entry, and an `ApplicationExitInfo` record with `REASON_CRASH`.

### 3 · Why it was designed this way
Two constraints forced the design.

**Process isolation with shared system state.** Your process holds handles that live in `system_server`, `SurfaceFlinger`, and the kernel. A half-dead app leaks all of them. Fail-fast termination is the only way the system can reclaim them without inventing a per-resource liveness protocol.

**A single global hook.** `Thread.setDefaultUncaughtExceptionHandler` is `static` — there is exactly one slot for the entire process, shared by the platform, your crash SDK, your analytics SDK, and any vendor SDK. The ecosystem convention that emerged is therefore **decoration**: read the current handler, install yours, and forward to the one you replaced. An SDK that does not forward silently disables everything installed before it.

### 4 · 🏗️ How it works internally

**The JVM-side path, end to end.**

1. Zygote forks your process; `RuntimeInit.commonInit()` runs before `Application.onCreate()`. It installs *two* things: a **pre-handler** (`Thread.setUncaughtExceptionPreHandler`, a hidden platform API) whose only job is to write the `FATAL EXCEPTION` block to the crash log buffer, and the **default handler**, `KillApplicationHandler`.
2. A thread throws. `Thread.dispatchUncaughtException` runs the pre-handler first, then `getUncaughtExceptionHandler()`, which resolves to the per-thread handler if one was set, otherwise the `ThreadGroup`, which delegates to the default handler.
3. Because the pre-handler runs first and is not replaceable by app code, **logcat always shows the crash even when an app handler swallows it.** That asymmetry is a useful debugging fact: if logcat has a `FATAL EXCEPTION` but your crash SDK has nothing, an app handler ate it.
4. `KillApplicationHandler` calls `ActivityManager.getService().handleApplicationCrash(...)` with an `ApplicationErrorReport.ParcelableCrashInfo`. `AppErrors` in `system_server` decides whether to show the "app keeps stopping" dialog, writes a `data_app_crash` DropBox entry, and stores an `ApplicationExitInfo` record with `REASON_CRASH`.
5. The handler then calls `Process.killProcess(Process.myPid())` and `System.exit(10)`.

**Why chaining is not optional.** If you install a handler that does not forward, steps 4–5 do not run through the platform handler. Correct AMS attribution and process termination are no longer guaranteed, every SDK installed before you is disabled, and the process may linger with a dead main thread. `Runtime.getRuntime().halt(10)` is a last resort only when there is no previous handler: unlike `System.exit()`, it skips shutdown hooks, which is what you want when state is already unsound.

**The native path.** libc's `debuggerd_init` installs handlers for `SIGSEGV`, `SIGABRT`, `SIGBUS`, `SIGILL`, `SIGFPE`, `SIGTRAP`, and `SIGSYS` in *every* process, on an alternate signal stack (`sigaltstack`) so a stack overflow can still be reported. The handler does almost nothing in-process: it hands off to a separate `crash_dump` process which `ptrace`-attaches, unwinds the crashing thread out-of-process, and writes a **tombstone** to `/data/tombstones/`. Out-of-process unwinding is the whole point — after memory corruption, in-process unwinding is exactly the code least likely to work.

**The taxonomy that actually dominates real crash dashboards.**

| Exception | Typical root cause | The non-obvious part |
|---|---|---|
| `NullPointerException` | Platform/Java interop returning `null` through a Kotlin non-null type | Kotlin may fail at a generated boundary check or at a later dereference, depending on how the platform type was inferred — inspect the deobfuscated source line rather than assuming the producer is on top |
| `IllegalStateException` | Fragment/lifecycle contract violations (`commit()` after `onSaveInstanceState`, `ViewBinding` accessed after `onDestroyView`) | Usually a *timing* bug that only reproduces under memory pressure or slow devices |
| `OutOfMemoryError` | Bitmap decode, unbounded cache, leaked Activities | The failing allocation is rarely the culprit; it is the last straw. Needs a heap dump, not a stack trace |
| `TransactionTooLargeException` | > ~1 MB total across *all* concurrent Binder transactions in the process | The 1 MB is a per-process shared buffer, so an innocent `Intent` can fail because another thread is mid-transaction |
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
class ChainingCrashHandler(
    private val previous: Thread.UncaughtExceptionHandler?,
    private val store: CrashStore,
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
        // Hand back to whoever was installed before us. If nobody was, halt hard:
        // halt() skips shutdown hooks, which we do not trust after an uncaught throw.
        previous?.uncaughtException(thread, error) ?: Runtime.getRuntime().halt(10)
    }

    companion object {
        fun install(store: CrashStore) {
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
| Persist context in the handler | Turns an anonymous stack trace into a diagnosable report | Every byte written extends the window in which the process can die again; keep it under a few tens of KB |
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
The system hands your process work through Binder — input events, broadcasts, service starts, provider publishes, job callbacks — and it cannot proceed until you acknowledge. Without a deadline, one wedged app would stall input dispatch for the whole device, hold the broadcast queue so no other app receives `BOOT_COMPLETED`, or keep `system_server` blocked in a synchronous call.

ANR timeouts exist to bound *the system's* exposure to *your* slowness. The dialog the user sees is a side effect; the primary purpose is that `system_server` gets its thread back and moves on.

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

### 5 · Example
```kotlin
// 🔴 Broken — a "quick" foreground broadcast that is not quick.
class PushReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        // onReceive runs on the MAIN thread. The 10 s clock is already running.
        val payload = intent.getStringExtra("payload")
        database.messageDao().insertBlocking(payload)   // disk I/O + possible lock wait
        imageLoader.preloadBlocking(payload)            // network
    }                                                   // -> broadcast ANR under load
}

// 🟢 Fixed — acknowledge immediately, do the work under a scheduler that owns the deadline.
class PushReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val payload = intent.getStringExtra("payload") ?: return
        // Enqueue only a small identifier/payload and return promptly.
        WorkManager.getInstance(context).enqueue(
            OneTimeWorkRequestBuilder<IngestMessageWorker>()
                .setInputData(workDataOf("payload" to payload))   // Data has a ~10 KB cap
                .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
                .build()
        )
    }
}

// If you genuinely must finish before the process can be killed, use goAsync() — but it
// inherits the SAME broadcast timeout. It buys you a background thread, not more time.
class PushReceiver : BroadcastReceiver() {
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
| "`startForeground()` timeout is an ANR." | It is `ForegroundServiceDidNotStartInTimeException`, a crash, for targetSdk 31+. |
| "Play's ANR rate and my SDK's ANR count should match." | Play collects system-side on all releases; third-party SDKs cannot report ANRs on Android 10 and below at all, and use different denominators everywhere else. |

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
```
----- pid 8432 at 2026-03-12 09:14:22 -----
Cmd line: com.example.app
```
Then, per thread:
```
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

**① `Blocked` with `utm=4`.** The main thread consumed 4 jiffies of user time. It is not slow code — it is asleep on a monitor. Do not profile the main thread; find the owner.

**② + ④** The same monitor address `0x08c5a7f8` appears as `waiting to lock` on `main` and `locked` on `DefaultDispatcher-worker-3`. That is the attribution, and it is the only line in the file that matters.

**③** `HomeViewModel.init` launched into `viewModelScope`, whose default dispatcher is `Dispatchers.Main.immediate`. The Room DAO call ran on the main thread.

**⑤** The worker holds the connection-pool monitor for an unbounded bulk transaction.

Two independent bugs compound: a main-thread query would have been merely janky, and a long transaction would have been invisible — together they are a 5 s hang.

```kotlin
// 🔴 Bug 1 — viewModelScope defaults to Dispatchers.Main.immediate.
class HomeViewModel(private val repo: UserRepository) : ViewModel() {
    init {
        viewModelScope.launch { _badge.value = repo.countUsers() }   // Room on main
    }
}

// 🟢 Fix 1 — make the repository main-safe. Do NOT sprinkle Dispatchers.IO at call sites;
//     Room's suspend DAOs already dispatch to its query executor, so prefer suspend DAOs.
class UserRepository(private val dao: UserDao) {
    suspend fun countUsers(): Int = dao.countUsers()   // @Query + suspend -> off-main by Room
}

// 🟢 Fix 2 — keep network completely outside the database transaction.
override suspend fun doWork(): Result {
    while (true) {
        val rows = dao.getUnsynced(limit = 50)
        if (rows.isEmpty()) break

        for (row in rows) {
            api.sync(row)                                   // no DB connection is held
            db.withTransaction {
                dao.markSynced(row.id)                       // short, local commit
            }
        }
        if (rows.size < 50) break
    }
    return Result.success()
}
```

> The original code called `api.sync(row)` *inside* `withTransaction`. Network latency inside a database transaction is the single most reliable way to turn a background job into a foreground ANR.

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
| ANR trace | Exact cross-thread lock attribution; free; always present | One instant only; no timeline; no CPU history per frame |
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
Before API 30, an app could observe exactly one class of death: a JVM exception on a thread it owned. Everything else — the low-memory killer, `SIGKILL` from the user's task switcher, an ANR, a native crash, a permission-change restart, the freezer — was indistinguishable from "the app was closed normally". Teams built elaborate sentinel-file heuristics that could not tell a swipe-away from a crash, and reported nonsense "crash-free" numbers as a result.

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
| `REASON_SIGNALED` | Killed by a signal (`getStatus()` carries the signal number) | `SIGKILL` (9) from force-stop, swipe-away, or the shell |
| `REASON_EXCESSIVE_RESOURCE_USAGE` | System-enforced resource cap | Rare, and always worth a bug |
| `REASON_USER_REQUESTED` / `REASON_USER_STOPPED` | Task-switcher swipe / user stop | **Normal.** Never count as a crash |
| `REASON_FREEZER` | Cached-app freezer | Normal on modern releases |
| `REASON_PACKAGE_UPDATED` / `REASON_PACKAGE_STATE_CHANGE` | Update or component state change | Explains "crash spikes" at release time that are not crashes |
| `REASON_DEPENDENCY_DIED` | A process this one depended on died | Usually a bound service or provider host |
| `REASON_OTHER` | Everything else — **read `getDescription()`** | See the Android 17 note below |
| `REASON_EXIT_SELF` | `System.exit()`/`Runtime.halt()` from your own code | If you see this where you expected `REASON_CRASH`, someone is calling `exit()` in a handler |

> ⚠️ **Android 17 · Memory Limiter.** The Memory Limiter reports kills as **`REASON_OTHER` with `getDescription()` starting `MemoryLimiter:`** (e.g. `MemoryLimiter:AnonSwap`), while the API reference also exposes a **`REASON_MEMORY_LIMITER`** constant. Handle **both**: match the constant when present, and fall back to a description prefix check. Classifying these as generic `REASON_OTHER` will silently understate your memory-kill rate on Android 17 devices.

Useful accessors beyond `getReason()`: `getTimestamp()`, `getImportance()` (was the app foreground when killed?), `getPss()`/`getRss()`, `getStatus()` (exit status or signal number), `getProcessName()` (multi-process apps), `getDescription()`, and `setProcessStateSummary()`/`getProcessStateSummary()` — a ≤128-byte blob **you** write during normal execution and read back after death.

### 5 · Example
```kotlin
class ExitReporter(private val context: Context, private val prefs: DataStore<Preferences>) {

    private val lastSeen = longPreferencesKey("last_exit_timestamp")

    /** Call once during app start, off the main thread. Returns only unseen exits. */
    suspend fun collectNewExits(): List<ExitEvent> {
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) return emptyList()
        val watermark = prefs.data.first()[lastSeen] ?: 0L
        val am = context.getSystemService(ActivityManager::class.java)

        val events = am.getHistoricalProcessExitReasons(null, 0, 0)
            .filter { it.timestamp > watermark }           // idempotent across restarts
            .map { info ->
                ExitEvent(
                    timestampMs = info.timestamp,
                    reason = classify(info),
                    importance = info.importance,          // RunningAppProcessInfo.IMPORTANCE_*
                    pssKb = info.pss,
                    // Whatever we stamped while alive: last screen, last flag set, session id.
                    stateSummary = info.processStateSummary?.decodeToString(),
                    // ANR trace (any API 30+) or protobuf tombstone (API 31+, native crash).
                    trace = if (info.reason == ApplicationExitInfo.REASON_ANR)
                        info.traceInputStream?.use { it.readBytes().decodeToString().take(64_000) }
                    else null,
                )
            }

        events.maxOfOrNull { it.timestampMs }?.let { newest ->
            prefs.edit { it[lastSeen] = newest }
        }
        return events
    }

    private fun classify(info: ApplicationExitInfo): String = when {
        info.reason == ApplicationExitInfo.REASON_ANR -> "anr"
        info.reason == ApplicationExitInfo.REASON_CRASH -> "crash_jvm"
        info.reason == ApplicationExitInfo.REASON_CRASH_NATIVE -> "crash_native"
        info.reason == ApplicationExitInfo.REASON_LOW_MEMORY -> "lmk"
        // Android 17 Memory Limiter surfaces through REASON_OTHER + a description prefix.
        info.description?.startsWith("MemoryLimiter:") == true -> "memory_limiter"
        else -> "other_${info.reason}"
    }
}

// Stamp context *while alive* so the next process can read it after an unexplained death.
fun onScreenEntered(screen: String, sessionId: String) {
    val summary = "$sessionId|$screen".encodeToByteArray()   // hard limit: 128 bytes
    getSystemService(ActivityManager::class.java).setProcessStateSummary(summary)
}
```

### 6 · ⚠️ Caveats & gotchas
- **`setProcessStateSummary` is capped at 128 bytes** and throws `IllegalArgumentException` above it. Store an id you can join server-side, not the data itself.
- **`getTraceInputStream()` returns different formats per reason.** Text for `REASON_ANR`; on API 31+, a **protobuf** tombstone for `REASON_CRASH_NATIVE` — parsing it needs the AOSP `tombstone.proto`, not a text reader.
- **History is small and shared across your processes.** Read early at startup and persist a watermark, or you will miss records.
- **The API is a `List` of records, not a stream.** Calling it on the main thread does a Binder round-trip that can take tens of ms with large records.
- **`REASON_SIGNALED` with `SIGKILL` is ambiguous** — force-stop, swipe-away, and some system kills all look identical. Use `getImportance()` to see whether you were foreground.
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
| To correlate an unclean-shutdown sentinel with a real reason | Sentinel-only crash inference — it cannot distinguish swipe-away from a crash |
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
| `detectNetwork()` | Socket operations. The **`NetworkOnMainThreadException`** you already know is `penaltyDeath` on this detector, applied by the VM policy by default since Honeycomb |
| `detectCustomSlowCalls()` | Your own `StrictMode.noteSlowCall("…")` markers |
| `detectResourceMismatches()` | `getInt()` on a `String` resource and similar type confusions |
| `detectUnbufferedIo()` (API 26+) | Reads/writes without buffering |
| `detectExplicitGc()` (API 31+) | Explicit `System.gc()` calls |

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

**Penalties.** `penaltyLog()` writes to logcat; `penaltyDialog()` shows a dialog; `penaltyFlashScreen()` flashes the screen edges; `penaltyDeath()` throws; `penaltyDeathOnNetwork()` throws only for network; `penaltyDropBox()` files a DropBox entry; `penaltyListener(executor, listener)` (API 28+) gives you the `Violation` object programmatically — the hook that lets you route violations to your crash reporter as non-fatals during internal dogfooding.

### 5 · Example
```kotlin
class ObservabilityApp : Application() {
    override fun onCreate() {
        // Install BEFORE anything else so library ContentProviders and SDK init are covered.
        if (BuildConfig.DEBUG) installStrictMode()
        super.onCreate()
    }

    private fun installStrictMode() {
        StrictMode.setThreadPolicy(
            StrictMode.ThreadPolicy.Builder()
                .detectDiskReads()
                .detectDiskWrites()
                .detectNetwork()
                .detectCustomSlowCalls()
                .penaltyLog()
                // 🟠 penaltyDeath() is correct only once the baseline is clean: the platform
                // itself violates the policy on some OEM builds during window/theme setup.
                .penaltyDeath()
                .build()
        )

        StrictMode.setVmPolicy(
            StrictMode.VmPolicy.Builder()
                .detectLeakedClosableObjects()
                .detectLeakedSqlLiteObjects()
                .detectLeakedRegistrationObjects()
                .detectActivityLeaks()
                .detectFileUriExposure()
                .apply {
                    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
                        detectUnsafeIntentLaunch()
                        detectIncorrectContextUse()
                    }
                }
                // API 28+: route violations somewhere durable instead of losing them in logcat.
                .penaltyListener(Executors.newSingleThreadExecutor()) { violation ->
                    Firebase.crashlytics.recordException(violation)   // Violation extends Throwable
                }
                .build()
        )
    }
}

// Deliberately allow a known-unfixable third-party violation without disabling the policy.
inline fun <T> permittingDiskReads(block: () -> T): T {
    val original = StrictMode.allowThreadDiskReads()   // returns the previous policy
    return try { block() } finally { StrictMode.setThreadPolicy(original) }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`penaltyDeath()` will crash on OEM framework code you cannot fix.** Roll it out detector-by-detector after the log is quiet, and keep `permittingDiskReads`-style escape hatches for known-bad third-party calls.
- **Thread policy is thread-local and not inherited.** New threads, executor threads, and coroutine dispatcher threads start with the default policy; setting it in `Application.onCreate` covers the main thread only.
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
Logcat is a fixed-size, world-readable ring buffer that silently drops your messages under load — treat it as a live debugging stream, never as telemetry.

### 2 · The problem it solves
`android.util.Log` requires a tag at every call site. In practice that meant a `private static final String TAG = "MyClass"` in every file, tags that went stale after refactors, tags silently truncated at 23 characters on older releases, and — the real cost — `Log.d` calls with eagerly built strings shipping to production because nobody could strip them safely.

Timber solves the boilerplate half by deriving tags automatically, and the routing half by letting the same call site go to logcat in debug and to a crash reporter in release, decided once at install time instead of at ten thousand call sites.

### 3 · Why it was designed this way
Timber's design is one call-site API plus a list of installed `Tree`s. That indirection is the point: `Timber.d("…")` has no idea whether anything is listening. In release you plant a tree that forwards warnings and errors to Crashlytics and drops everything else, so the *same source line* becomes a breadcrumb instead of a logcat write, with no `if (BuildConfig.DEBUG)` anywhere.

On the platform side, `logd` was moved out of the kernel (it used to be a kernel driver) into a userspace daemon with per-buffer ring storage precisely so that buffer sizes, per-UID quotas, and access control could be enforced without kernel changes.

### 4 · 🏗️ How it works internally

**Logcat.** `Log.d()` → `println_native` → a write to the `logd` socket → `logd` appends into the ring for that buffer. Buffers are separate: `main`, `system`, `crash`, `events`, `radio`, `kernel`. Each has a size cap (commonly 256 KB–1 MB per buffer, configurable via `adb logcat -G`). When full, the **oldest entries are dropped silently** — there is no error and no back-pressure to your process. A chatty app can evict its own earlier lines within seconds. `logd` also applies per-UID rate limiting, so a logging loop can get you throttled.

**Log levels are not filters at the call site.** `Log.isLoggable(TAG, Log.DEBUG)` consults `log.tag.<TAG>` system properties, but almost nobody calls it — which means the string argument is *fully built* before `Log.d` decides anything. That is the real cost of debug logging: allocation and `StringBuilder` work on hot paths, in release, forever.

**Timber's `DebugTree` tag derivation.** With no explicit tag, `DebugTree` calls `Throwable().stackTrace` and reads element index `CALL_STACK_INDEX` to recover the calling class name. Creating a `Throwable` captures the whole stack — it is *orders of magnitude* more expensive than the log write itself. This is why `DebugTree` is a **debug-only** tree, and why release trees must never derive tags this way. (R8 also renames classes, so a derived tag in release would read `b.a` anyway.)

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

// 🟢 Release tree: forward structure, never content.
class CrashReportingTree : Timber.Tree() {
    override fun isLoggable(tag: String?, priority: Int) = priority >= Log.WARN

    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        val crashlytics = Firebase.crashlytics
        // Bounded breadcrumb attached to the NEXT crash report; not written to logcat.
        crashlytics.log(if (tag != null) "$tag: $message" else message)
        if (priority >= Log.ERROR && t != null) {
            crashlytics.recordException(t)   // non-fatal, with the current custom keys
        }
    }
}

class ObservabilityApp : Application() {
    override fun onCreate() {
        super.onCreate()
        // DebugTree builds a Throwable per call to derive the tag: debug builds only.
        if (BuildConfig.DEBUG) Timber.plant(Timber.DebugTree())
        Timber.plant(CrashReportingTree())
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
- **Crashlytics' `log()` is not logcat.** It is a bounded in-memory ring attached to the next report and it *does* leave the device — apply the same PII rules, harder.
- **`Timber.tag("X")` is single-use**: it applies to the very next log call on that thread and then resets.
- **Logging inside a tight loop can evict your own crash context** from the ring before you read it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Logcat keeps my logs." | It is a ring buffer, per-buffer, a few hundred KB. Under load your lines are gone in seconds, with no notification. |
| "`-assumenosideeffects` removes the log line completely." | It removes the *call*. The `StringBuilder` that produced the argument survives unless R8 proves it pure — which string templates with method calls usually are not. |
| "Debug logs are safe because they're debug." | Variant-conditional code is routinely shipped by accident, and a debug APK given to a partner is a data-leak vector. Redact at the call site. |
| "Timber is a logging framework." | Timber is a *facade with a tree list*. It has no formatter, no appender, no file output, no async pipeline. That minimalism is the design. |
| "`Log.d` is free in release." | The call may be stripped; the argument construction usually is not. |

### 8 · ✅❌ Pros & cons
| Option | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| `android.util.Log` directly | Zero dependency, platform-native | Tag boilerplate; no routing; stripping needs proguard rules per method |
| Timber | ~50 KB of code, one API, variant-specific routing, trivially fakeable in tests | Another dependency; `DebugTree`'s stack capture is expensive if planted in release |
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

**Native path.** The NDK component installs signal handlers plus a Crashpad-derived out-of-process handler. Because in-process unwinding after memory corruption is unreliable, the report is produced by a separate handler process reading the crashed process's memory.

**Upload.** On the next start, the SDK scans the session directory, converts sessions to reports, and uploads with retry. Reports are removed only after acknowledgement.

**Symbolication — two separate mechanisms that are routinely confused.**

| | Java/Kotlin deobfuscation | NDK symbolication |
|---|---|---|
| Artefact | `mapping.txt` from R8 | Unstripped `.so` per ABI, or generated symbol files |
| Who uploads | The Crashlytics Gradle plugin, **automatically** for release builds (`mappingFileUploadEnabled`) | The `uploadCrashlyticsSymbolFile<Variant>` task, only when `nativeSymbolUploadEnabled = true` |
| Join key | Mapping file ID injected into the APK | The ELF **build ID** of each `.so`, which must match the shipped binary exactly |
| Common failure | Mapping never uploaded for a hotfix built off-CI | Symbols uploaded from a *different* build of the same version → build IDs differ → hex addresses forever |
| Extra requirement | none | The **NDK must be installed** on the machine running the upload task, and `unstrippedNativeLibsDir` must point at the pre-strip output |

```kotlin
// app/build.gradle.kts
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
                unstrippedNativeLibsDir =
                    file("build/intermediates/merged_native_libs/release/out/lib")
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
./gradlew assembleRelease uploadCrashlyticsSymbolFileRelease
```

**Custom keys, logs, and non-fatals.** Custom keys are a bounded key/value map (a few dozen entries, short values) snapshotted into the report. `crashlytics.log()` appends to a bounded ring. `recordException(t)` files a **non-fatal**: a full report with the current keys and logs, uploaded on a background thread while the app keeps running.

**Consent.** `setCrashlyticsCollectionEnabled(false)` (or the `firebase_crashlytics_collection_enabled` manifest flag) suppresses collection until you enable it at runtime. Do this *before* any data is written if your legal basis requires opt-in.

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
# Finding 2 — why only release crashed. UserSerializer is constructed reflectively by a
# Gson TypeAdapter; R8 renamed it and the reflective lookup silently took a different path.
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
- **Non-fatals are not free.** Each one is a full report upload with its own quota; a `recordException` in a retry loop can generate thousands per user.
- **Crash-free rate is not comparable to Play's crash rate.** Different denominators, different windows, and Crashlytics only sees crashes its SDK captured.
- **A late-installed SDK that replaces the handler without chaining silently disables yours.** Initialise crash reporting first, and verify with a forced test crash on a release-configured build.
- **User identifiers turn every report into personal data.** `setUserId` is a retention and deletion obligation.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`mappingFileUploadEnabled = true` also uploads NDK symbols." | Two independent mechanisms. Native needs `nativeSymbolUploadEnabled`, the NDK on the build machine, unstripped libs, and an explicit Gradle task. |
| "Crashlytics reports ANRs." | It surfaces ANR information derived from `ApplicationExitInfo` on supported releases; it cannot see ANRs on Android 10 and below at all. Play Vitals is the authority. |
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
| `setCrashlyticsCollectionEnabled(false)` until consent, where required | Collecting first and asking later |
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
Vitals is the only quality signal that is measured *by Google, on every device, for every release*, and the only one that changes how discoverable your app is on Play.

### 2 · The problem it solves
Every SDK-side metric shares one blind spot: it needs your code to be running. Crashes during startup before SDK init, ANRs on Android 10 and below, LMK kills, and battery misbehaviour are all invisible to your own telemetry. Vitals is collected by the platform and aggregated by Play, so it sees the failures your app was never alive to report — and it applies the same definitions to your competitors, which is what makes it a ranking input.

### 3 · Why it was designed this way
The metrics are normalised **per daily active user**, not per session or per launch, because sessions are gameable: an app that crashes on launch has short sessions and would look *better* on a per-session denominator. A daily active user is one user on one device on one day, regardless of how many sessions.

Play publishes **two** thresholds per core vital for the same reason: an app can be fine overall and catastrophic on one OEM's device. The per-model threshold exists so that a device-specific regression is surfaced and penalised only on those devices, rather than being averaged away.

### 4 · 🏗️ How it works internally

Data is gathered by the platform (Play services + `system_server` signals) on devices where the user opted into sharing usage and diagnostics, then aggregated per package, per version, per device model, and per Android version. That opt-in dependency is why Vitals is **sampled** — the absolute counts are not your install base.

**Core vitals — these affect discoverability.**

| Metric | Definition | Overall bad-behaviour threshold | Per-device-model threshold |
|---|---|---|---|
| **User-perceived crash rate** | % of **daily active users** with ≥ 1 crash while they were using the app | **1.09 %** | **8 %** |
| **User-perceived ANR rate** | % of **daily active users** with ≥ 1 ANR of type *Input dispatching timed out* | **0.47 %** | **8 %** |

> 🧠 The `8 %` figures are **per phone model**, not a second overall threshold. Quoting "8 % crash rate" as an app-wide target is one of the most common misreadings of this page.

Play additionally reports an **overall** crash/ANR rate (all crash types, not just user-perceived) and a **multiple-ANR rate** (users hitting ≥ 2 ANRs). These are diagnostic, not ranking inputs.

**Other Vitals metrics — diagnostic, surfaced as warnings.**

| Metric | Definition |
|---|---|
| **Stuck partial wake locks** | A wake lock held for **≥ 2 hours cumulatively within a 24-hour session**, flagged when it affects **> 5 % of sessions over the trailing 28 days** |
| **Excessive wakeups** | Sessions where the app schedules alarm wakeups above the Vitals rate threshold, draining battery in the background |
| **Excessive background Wi-Fi / mobile data** | Network sent/received while the app has no foreground presence |
| **Slow rendering** | Sessions where a significant share of frames exceed the frame budget |
| **Frozen frames** | Sessions with frames taking longer than ~**700 ms** |
| **App startup time** | Cold/warm/hot start distributions against Play's excessive-start-time thresholds |
| **Permission denials** | Users denying a permission, which usually means you asked at the wrong moment |

**How it affects the store.** Exceeding an overall threshold makes the app less discoverable everywhere. Exceeding a per-model threshold makes it less discoverable *on those models* and can trigger a warning on the store listing. Play Console can also alert you when a metric spikes, and staged-rollout halting is the operational response.

### 5 · Example
```kotlin
// Turn Vitals' definitions into an in-app SLO you can gate a rollout on, well below Play's
// thresholds. Play reports per DAU with ~1-2 days of lag, so your own signal must be faster.
data class ReleaseHealth(
    val dauSampled: Int,
    val usersWithCrash: Int,
    val usersWithUserPerceivedAnr: Int,
) {
    val crashRate: Double get() = usersWithCrash.toDouble() / dauSampled
    val anrRate: Double get() = usersWithUserPerceivedAnr.toDouble() / dauSampled

    // Internal gate at roughly half of Play's bad-behaviour thresholds.
    fun rolloutDecision(): Decision = when {
        dauSampled < 5_000 -> Decision.WaitForSignal        // not enough data to act on
        crashRate > 0.0109 || anrRate > 0.0047 -> Decision.Halt      // Play thresholds hit
        crashRate > 0.0055 || anrRate > 0.0024 -> Decision.Hold      // internal SLO breached
        else -> Decision.Continue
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
// keeps a single bug from becoming a "stuck partial wake lock" over a 2-hour window.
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
| "Wake-lock warnings mean my code holds a lock forever." | The threshold is **cumulative** within a session — many short leaks add up to 2 hours just as well as one long one. |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Platform-collected: sees failures your SDK cannot | 1–2 day lag; useless for fast rollback decisions |
| Identical definitions across all apps — genuinely comparable | Sampled; noisy below a few thousand DAU |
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
- Stuck partial wake locks: <https://developer.android.com/topic/performance/vitals/wakelock>
- Excessive wakeups: <https://developer.android.com/topic/performance/vitals/wakeup>
- Rendering and frozen frames: <https://developer.android.com/topic/performance/vitals/render>
- App start-up time: <https://developer.android.com/topic/performance/vitals/launch-time>
- Play Console vitals documentation: <https://support.google.com/googleplay/android-developer/answer/9844486>

---
## Building your own crash reporter (a mini-Crashlytics)

### 1 · In one line
A crash reporter is a consent-aware, disk-first failure recorder plus a reliable next-start uploader — and every genuinely hard part (allocating nothing while dying, proving a session was clean, grouping, symbolication, ANR attribution) is a correctness problem, not a plumbing problem.

> 🏗️ This section builds the thing. Everything below compiles as written **except** the two blocks explicitly labelled *pseudocode*; `CrashApi`, `ConsentState`, and `Redactor` are your own interfaces and are left abstract, and `CustomKeys` is omitted because it is `BreadcrumbRing` with a `name`/`value` pair instead of a `level`/`message` pair — same preallocated arrays, same `snapshot(): IntArray` contract, same redact-on-write rule.

### 2 · The problem it solves
You would build this for exactly four reasons: an on-prem/air-gapped or regulated environment where no vendor SDK may receive data; a consent regime no vendor SDK models; an existing internal incident pipeline you must feed; or — most commonly and most legitimately — to understand what Crashlytics is doing so you can debug it when it lies to you.

The reason it is instructive is that the crash path violates every normal engineering assumption: you cannot allocate, cannot block, cannot use the network, cannot trust the heap, cannot post to a `Looper`, and cannot run anything after you return.

### 3 · Why it was designed this way

| Requirement | Why it exists | Design consequence |
|---|---|---|
| Capture before process death | The process is milliseconds from `SIGKILL` | The handler must write **synchronously**; anything asynchronous will not run |
| Never crash itself | A throw inside the handler recurses or loses the original failure | `AtomicBoolean` re-entry guard, `try/catch` around everything, no reflection |
| Allocate nothing | The crash may be an `OutOfMemoryError`; the next `new` throws too | Preallocate buffers, paths, and identifiers during **normal** execution |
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
) {
    companion object {
        fun capture(): StaticContext = StaticContext(
            appVersion = BuildConfig.VERSION_NAME,
            buildId = BuildConfig.BUILD_ID,          // see §4.6 — you must declare this yourself
            device = "${Build.MANUFACTURER} ${Build.MODEL}",
            apiLevel = Build.VERSION.SDK_INT,
        )
    }
}

/** A file pair reserved up front so the handler never allocates a UUID or creates a directory. */
class CrashSlot(val id: String, val tmp: File, val target: File)

class SlotPool(dir: File, count: Int = 3) {
    private val slots: Array<CrashSlot>
    private val next = AtomicInteger(0)

    init {
        dir.mkdirs()                                  // NOW, not while crashing
        slots = Array(count) {
            val id = UUID.randomUUID().toString()     // NOW, not while crashing
            CrashSlot(id, File(dir, "$id.tmp"), File(dir, "$id.json"))
        }
    }

    /** Null once exhausted: three crashes in one process life is already pathological. */
    fun take(): CrashSlot? = next.getAndIncrement().let { if (it < slots.size) slots[it] else null }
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

The fix is to bound the *inputs* and emit one complete, valid document. The encoder below writes **pure ASCII** — every non-ASCII character is escaped as `\uXXXX` — so one character equals one byte, the byte budget is exact, and splitting a UTF-8 sequence becomes structurally impossible.

```kotlin
/**
 * Allocation-free ASCII JSON writer. Preallocated at install time and reused by the crash path.
 * Emitting `\uXXXX` for everything outside 0x20..0x7E makes the byte budget exact.
 */
class AsciiJsonSink(maxBytes: Int) {
    private val buffer = ByteArrayOutputStream(maxBytes)
    private val digits = ByteArray(24)

    fun reset() = buffer.reset()
    fun size(): Int = buffer.size()
    fun writeTo(out: OutputStream) = buffer.writeTo(out)

    fun raw(c: Char) = buffer.write(c.code)
    fun literal(text: String) { for (c in text) buffer.write(c.code) }
    fun key(name: String) { string(name); raw(':') }

    /** Escaped JSON string, hard-capped at [maxChars] source characters. */
    fun string(value: String?, maxChars: Int = Int.MAX_VALUE) {
        if (value == null) { literal("null"); return }
        raw('"')
        val end = minOf(value.length, maxChars)
        for (i in 0 until end) {
            when (val c = value[i]) {
                '"' -> literal("\\\"")
                '\\' -> literal("\\\\")
                '\n' -> literal("\\n")
                '\r' -> literal("\\r")
                '\t' -> literal("\\t")
                else -> if (c.code in 0x20..0x7E) buffer.write(c.code) else unicodeEscape(c.code)
            }
        }
        raw('"')
    }

    fun number(value: Long) {
        if (value == 0L) { raw('0'); return }
        if (value < 0) raw('-')
        var v = value
        var n = 0
        while (v != 0L) {
            val d = (v % 10).toInt()
            digits[n++] = ('0'.code + if (d < 0) -d else d).toByte()
            v /= 10
        }
        while (n > 0) buffer.write(digits[--n].toInt())
    }

    private fun unicodeEscape(code: Int) {
        literal("\\u")
        for (shift in intArrayOf(12, 8, 4, 0)) raw(HEX[(code shr shift) and 0xF])
    }

    private companion object { const val HEX = "0123456789abcdef" }
}
```

Now the shrink loop. It re-encodes with progressively fewer optional fields until the document fits — at most six passes, each into the same reused buffer:

```kotlin
class CrashEncoder(private val maxBytes: Int = 48 * 1024) {

    private val sink = AsciiJsonSink(maxBytes)

    /**
     * Produces ONE complete, valid JSON document of at most [maxBytes] bytes by dropping
     * optional fields — never by truncating encoded output.
     * Returns false if even the irreducible minimum exceeds the budget (then the caller
     * writes it anyway: a slightly oversized valid document beats a truncated one).
     */
    fun encodeBounded(record: RawCrash): Boolean {
        var otherThreads = record.otherThreadCount
        var breadcrumbs = record.breadcrumbCount
        var keys = record.keyCount
        var frames = MAX_FRAMES
        var messageChars = 300

        while (true) {
            sink.reset()
            encode(record, otherThreads, breadcrumbs, keys, frames, messageChars)
            if (sink.size() <= maxBytes) return true
            when {
                otherThreads > 0 -> otherThreads = 0
                breadcrumbs > 16 -> breadcrumbs = 16
                keys > 8 -> keys = 8
                frames > 64 -> frames = 64
                breadcrumbs > 0 -> { breadcrumbs = 0; keys = 0 }
                messageChars > 80 -> { messageChars = 80; frames = 32 }
                else -> return false          // type + top 32 frames is the floor
            }
        }
    }

    fun writeTo(out: OutputStream) = sink.writeTo(out)

    private fun encode(/* … writes the document into `sink` … */) { /* … */ }

    private companion object { const val MAX_FRAMES = 256 }
}
```

Two deliberate choices in `encode`: capture **only the crashing thread** by default (`Thread.getAllStackTraces()` suspends every thread and allocates a `StackTraceElement[]` per thread — exactly the wrong thing to do while dying), and walk `throwable.stackTrace` frame by frame rather than calling `stackTraceToString()`, which builds one multi-kilobyte `String`.

#### 4.3 The handler itself

`RawCrash` is the only object the handler allocates. It is deliberately flat and array-free — every field is either a primitive, an already-interned `String`, or a reference to something the ring buffers preallocated:

```kotlin
class RawCrash(
    val error: Throwable,
    val threadName: String,
    val statics: StaticContext,
    val sessionId: String,
    val timestampMs: Long,
    val breadcrumbs: IntArray,      // borrowed from BreadcrumbRing — not a copy
    val keys: IntArray,             // borrowed from CustomKeys — not a copy
    val javaHeapFreeBytes: Long,
    val javaHeapSizeBytes: Long,
    val javaHeapMaxBytes: Long,
) {
    /** 0 by design: only the crashing thread is captured. Raise it and you re-introduce
     *  Thread.getAllStackTraces(), which suspends every thread while the process is dying. */
    val otherThreadCount: Int get() = 0
    val breadcrumbCount: Int get() = breadcrumbs.size
    val keyCount: Int get() = keys.size
}

class MiniCrashReporter private constructor(
    private val store: CrashStore,
    private val slots: SlotPool,
    private val breadcrumbs: BreadcrumbRing,
    private val keys: CustomKeys,
    private val statics: StaticContext,
    private val sessionId: String,
    private val previous: Thread.UncaughtExceptionHandler?,
) : Thread.UncaughtExceptionHandler {

    private val handling = AtomicBoolean(false)

    override fun uncaughtException(thread: Thread, error: Throwable) {
        // Re-entrancy guard: if writing the report throws, we must not handle that too.
        if (handling.compareAndSet(false, true)) {
            try {
                slots.take()?.let { slot ->
                    store.write(
                        slot,
                        RawCrash(
                            error = error,
                            threadName = thread.name,
                            statics = statics,
                            sessionId = sessionId,
                            timestampMs = System.currentTimeMillis(),
                            breadcrumbs = breadcrumbs.snapshot(),   // reused array, no copy
                            keys = keys.snapshot(),                 // reused array, no copy
                            // NOT free device memory. See the note below the listing.
                            javaHeapFreeBytes = Runtime.getRuntime().freeMemory(),
                            javaHeapSizeBytes = Runtime.getRuntime().totalMemory(),
                            javaHeapMaxBytes = Runtime.getRuntime().maxMemory(),
                        ),
                    )
                }
            } catch (secondary: Throwable) {
                Log.w("MiniCrash", "reporter failed", secondary)   // never rethrow
            }
        }
        previous?.uncaughtException(thread, error) ?: Runtime.getRuntime().halt(10)
    }

    companion object {
        fun install(app: Application, consent: ConsentState, sessionId: String): MiniCrashReporter {
            val dir = File(app.filesDir, "mini-crashes")
            val reporter = MiniCrashReporter(
                store = CrashStore(consent, CrashEncoder()),
                slots = SlotPool(dir),
                breadcrumbs = BreadcrumbRing(capacity = 128),
                keys = CustomKeys(maxKeys = 64),
                statics = StaticContext.capture(),
                sessionId = sessionId,
                previous = Thread.getDefaultUncaughtExceptionHandler(),
            )
            Thread.setDefaultUncaughtExceptionHandler(reporter)
            return reporter
        }
    }
}

class CrashStore(private val consent: ConsentState, private val encoder: CrashEncoder) {
    fun write(slot: CrashSlot, record: RawCrash) {
        if (!consent.mayCollectCrashData()) return   // gate WRITING, not just uploading
        encoder.encodeBounded(record)
        FileOutputStream(slot.tmp).use { out ->
            encoder.writeTo(out)
            out.flush()
            out.fd.sync()                            // bounded because the payload is bounded
        }
        // Atomic publish. If rename fails we drop the report rather than copying: a copy
        // allocates a buffer and can be interrupted, leaving a half-written *.json that the
        // uploader would treat as complete.
        if (!slot.tmp.renameTo(slot.target)) slot.tmp.delete()
    }
}
```

**Safe in the handler:** already-loaded classes, preallocated buffers, atomic flags, small bounded file writes. **Unsafe:** network, `Handler.post`, waiting on a thread, app-wide locks, reflective serializers (`kotlinx.serialization`'s reflective path, Gson, Moshi), dependency-graph creation, database access.

🔴 **`Runtime.getRuntime().freeMemory()` is not free device memory, and naming it `freeMemoryBytes` will get your OOM triage wrong.** The three `Runtime` values describe the *current process's Java heap only*: `totalMemory()` is the heap the runtime has committed so far, `freeMemory()` is the unused portion of that committed heap, and `maxMemory()` is the per-process cap ART will grow to (`dalvik.vm.heapgrowthlimit`, typically 128–512 MB depending on the device and `largeHeap`). A crash record showing `javaHeapFreeBytes = 2 MB` therefore says nothing about device RAM — and an `OutOfMemoryError` can fire while the device has gigabytes free, because the process hit `maxMemory()`. The useful derived signal is `javaHeapSizeBytes / javaHeapMaxBytes`: close to 1.0 at crash time means genuine Java-heap exhaustion. It also says nothing about native allocations, bitmaps on the native heap since API 26, or `mmap`ed regions, which is why an LMK kill shows a *healthy* Java heap. For device-level pressure you need `ActivityManager.MemoryInfo` (`availMem`, `lowMemory`, `threshold`) — but that is a Binder call, so read it on a background thread during normal execution and cache it, never from inside the handler. All three `Runtime` calls are safe in the handler: they are intrinsics that allocate nothing.

#### 4.4 Breadcrumbs

```kotlin
class BreadcrumbRing(capacity: Int) {
    private val times = LongArray(capacity)
    private val levels = arrayOfNulls<String>(capacity)
    private val messages = arrayOfNulls<String>(capacity)
    private val snapshotOrder = IntArray(capacity)     // preallocated: reused by the crash path
    private val cursor = AtomicInteger(0)

    /** Called from normal execution — redaction and truncation happen HERE, not at crash time. */
    fun record(level: String, message: String) {
        val i = Math.floorMod(cursor.getAndIncrement(), messages.size)
        times[i] = System.currentTimeMillis()
        levels[i] = level
        messages[i] = Redactor.redact(message).take(240)
    }

    /** Oldest-first indices. Returns the same array every time; the caller must not retain it. */
    fun snapshot(): IntArray {
        val start = Math.floorMod(cursor.get(), messages.size)
        for (n in snapshotOrder.indices) snapshotOrder[n] = (start + n) % messages.size
        return snapshotOrder
    }

    fun timeAt(i: Int) = times[i]
    fun levelAt(i: Int) = levels[i]
    fun messageAt(i: Int) = messages[i]
}
```

Writers race on the cursor and may overwrite a slot mid-read. That is acceptable: breadcrumbs are diagnostic hints, not an audit log. What is *not* acceptable is redacting at crash time — `Redactor.redact` allocates, so it runs on the normal path.

#### 4.5 What a sentinel file can and cannot prove

The classic design writes `open-session.json` at start and deletes it on a clean shutdown, then treats "sentinel still present at next start" as a crash. **This is wrong**, and it is wrong in a way that inflates your crash rate by an order of magnitude. The sentinel survives all of:

low-memory-killer reclamation · `am force-stop` · swipe-away from Recents · device reboot · app update · cached-process reclamation · battery removal · the freezer · a `SIGKILL` from any source.

None of those are crashes. Worse, there is **no clean-shutdown callback on Android**: `onDestroy()` is not guaranteed, `onTerminate()` is never called on a real device, and `ProcessLifecycleOwner`'s `ON_STOP` only means "backgrounded". A sentinel can therefore prove "we did not observe a clean exit" and nothing more.

The only correct move is to treat sentinel-present as **unknown** and let `ApplicationExitInfo` decide:

```kotlin
enum class PreviousExit { Crash, Anr, NativeCrash, SystemKill, Normal, Unknown }

class SessionCorrelator(private val context: Context, private val sentinel: File) {

    fun classifyPreviousSession(ownCrashFileExists: Boolean): PreviousExit {
        if (!sentinel.exists()) return PreviousExit.Normal      // we marked it clean ourselves
        if (ownCrashFileExists) return PreviousExit.Crash       // our handler ran: certain
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) return PreviousExit.Unknown

        val am = context.getSystemService(ActivityManager::class.java)
        val exit = am.getHistoricalProcessExitReasons(null, 0, 1).firstOrNull()
            ?: return PreviousExit.Unknown

        return when (exit.reason) {
            ApplicationExitInfo.REASON_ANR -> PreviousExit.Anr
            ApplicationExitInfo.REASON_CRASH -> PreviousExit.Crash
            ApplicationExitInfo.REASON_CRASH_NATIVE -> PreviousExit.NativeCrash
            ApplicationExitInfo.REASON_LOW_MEMORY,
            ApplicationExitInfo.REASON_EXCESSIVE_RESOURCE_USAGE -> PreviousExit.SystemKill
            ApplicationExitInfo.REASON_USER_REQUESTED,      // force-stop or swipe from Recents
            ApplicationExitInfo.REASON_USER_STOPPED,
            ApplicationExitInfo.REASON_PACKAGE_UPDATED,
            ApplicationExitInfo.REASON_FREEZER,
            ApplicationExitInfo.REASON_EXIT_SELF -> PreviousExit.Normal
            else -> PreviousExit.Unknown                     // includes REASON_OTHER: log the
        }                                                    // description, do not guess
    }
}
```

#### 4.6 `BuildConfig.BUILD_ID` does not exist until you create it

AGP generates `APPLICATION_ID`, `BUILD_TYPE`, `DEBUG`, `VERSION_CODE`, and `VERSION_NAME`. **`BUILD_ID` is not among them.** Code that reads it will not compile unless you declare it — and the value must be *the same one CI archives alongside `mapping.txt`*, or symbolication silently fails.

```kotlin
// app/build.gradle.kts
val buildId: String = providers
    .fileContents(layout.projectDirectory.file("build-id.txt"))
    .asText.orNull?.trim()
    ?: "local-${System.currentTimeMillis()}"      // CI writes the file; local builds are unique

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
    sigaltstack(alt_stack)                  // the crashing stack may be corrupt or overflowed
    crash_fd = open(path, O_WRONLY|O_CREAT) // opened NOW; open() is not async-signal-safe
    for sig in {SIGSEGV, SIGABRT, SIGBUS, SIGILL, SIGFPE, SIGTRAP}:
        sigaction(sig, handler, SA_ONSTACK|SA_SIGINFO, save previous)

handler(sig, info, ucontext):
    write(crash_fd, fixed-size header: signal, si_code, fault address, tid, uptime)
    restore previous handler for sig
    raise(sig)                              // let debuggerd write the real tombstone
```

In production, use a Crashpad/Breakpad-derived implementation or a vendor NDK SDK. They unwind **out of process** because in-process unwinding after memory corruption is precisely the code least likely to still work.

### 5 · Example

#### 5.1 A worker WorkManager can actually construct

The version of this that circulates online cannot be instantiated:

```kotlin
// 🔴 WorkManager's default reflective factory only knows the
//    (Context, WorkerParameters) constructor. Extra parameters -> the worker fails to
//    instantiate at runtime and the work is marked FAILED.
class CrashUploadWorker(
    appContext: Context,
    params: WorkerParameters,
    private val api: CrashApi,      // <- unreachable via reflection
    private val store: CrashStore,
) : CoroutineWorker(appContext, params)
```

```kotlin
// 🟢 Hilt route: @HiltWorker + @AssistedInject + HiltWorkerFactory + custom Configuration.
@HiltWorker
class CrashUploadWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val api: CrashApi,
    private val store: CrashStore,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        val batch = store.pending(limit = 20, maxBytes = 512 * 1024)
        if (batch.isEmpty()) return Result.success()

        val response = try {
            api.upload(batch)
        } catch (io: IOException) {
            return Result.retry()                       // transport failure: always retryable
        }

        return when {
            response.isSuccessful -> {
                // Per-record acks make the upload idempotent: a batch that half-succeeded is
                // safe to resend, and only acknowledged ids are deleted.
                store.delete(response.acknowledgedIds)
                if (store.hasPending()) Result.retry() else Result.success()
            }
            // Transient: back off and try again.
            response.code == 408 || response.code == 429 -> Result.retry()
            response.code in 500..504 -> Result.retry()
            // Permanent: a rejected or malformed record will never succeed. Quarantine it so
            // one poison report cannot burn the queue forever.
            response.code in 400..499 -> {
                store.quarantine(batch.map { it.id })
                Result.success()
            }
            else -> Result.retry()
        }
    }
}

@HiltAndroidApp
class ObservabilityApp : Application(), Configuration.Provider {
    @Inject lateinit var workerFactory: HiltWorkerFactory

    // WorkManager 2.9+: Configuration.Provider exposes a property, not a getter method.
    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .setMinimumLoggingLevel(if (BuildConfig.DEBUG) Log.DEBUG else Log.ERROR)
            .build()
}
```
```xml
<!-- AndroidManifest.xml — a custom Configuration requires disabling on-demand auto-init. -->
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
class RateLimiter(private val maxEvents: Int, private val windowMs: Long) {
    private val stamps = LongArray(maxEvents)
    private var index = 0

    @Synchronized fun tryAcquire(): Boolean {
        val now = SystemClock.elapsedRealtime()
        val oldest = stamps[index]
        if (oldest != 0L && now - oldest < windowMs) return false
        stamps[index] = now
        index = (index + 1) % maxEvents
        return true
    }
}

class MainThreadWatchdog(
    private val probeIntervalMs: Long = 1_000,
    private val missesBeforeReport: Int = 5,        // ~5 s of no main-thread progress
    private val maxFrames: Int = 64,
    private val limiter: RateLimiter = RateLimiter(maxEvents = 3, windowMs = 60 * 60_000L),
    private val onSuspectedAnr: (Long, String, List<StackTraceElement>) -> Unit,
) : Closeable {

    private val mainHandler = Handler(Looper.getMainLooper())
    private val running = AtomicBoolean(true)
    private val pending = AtomicInteger(0)
    private val thread = Thread(::loop, "mini-anr-watchdog").apply {
        priority = Thread.MIN_PRIORITY
        isDaemon = true
    }

    fun start() = thread.start()
    override fun close() { running.set(false); thread.interrupt() }

    private fun loop() {
        var misses = 0
        while (running.get()) {
            // 1. A breakpoint is indistinguishable from a hang. Never report under a debugger.
            if (Debug.isDebuggerConnected() || Debug.waitingForDebugger()) {
                misses = 0; pending.set(0); sleep(); continue
            }
            // 2. Only a foreground process can produce a user-perceived ANR. A cached process
            //    whose main thread is simply descheduled is not a bug.
            if (!isForeground()) { misses = 0; pending.set(0); sleep(); continue }

            pending.incrementAndGet()
            mainHandler.post { pending.decrementAndGet() }
            sleep()

            if (pending.get() > 0) {
                misses++
                // 3. Confirmation: one missed probe is a GC pause or a scheduling hiccup.
                if (misses >= missesBeforeReport && limiter.tryAcquire()) {
                    val main = Looper.getMainLooper().thread
                    // 4. Bounded capture: the crashing thread only, capped frames. NOT
                    //    getAllStackTraces(), which suspends every thread in the process.
                    onSuspectedAnr(
                        System.currentTimeMillis(),
                        main.name,
                        main.stackTrace.take(maxFrames),
                    )
                    misses = 0
                }
            } else {
                misses = 0
            }
        }
    }

    private fun isForeground(): Boolean {
        val state = ActivityManager.RunningAppProcessInfo()
        ActivityManager.getMyMemoryState(state)
        return state.importance <=
            ActivityManager.RunningAppProcessInfo.IMPORTANCE_FOREGROUND_SERVICE
    }

    private fun sleep() {
        try { Thread.sleep(probeIntervalMs) } catch (interrupted: InterruptedException) {
            running.set(false)
        }
    }
}
```

Even with all four guards, a watchdog report is a **suspicion**, not an ANR. Only `ApplicationExitInfo.REASON_ANR` confirms one.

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
- **`fsync` is bounded only because the payload is.** A 48 KB write on a busy eMMC device can still take tens of milliseconds; a 5 MB one can take seconds and the process may be killed mid-write.
- **A slot pool that runs out silently drops reports.** Three is a deliberate choice: a process crashing four times has bigger problems, and refilling means allocating.
- **`renameTo` is atomic only within the same filesystem.** Keep tmp and target in the same directory.
- **Quarantine needs its own retention cap**, or a persistently rejected record becomes a permanent disk leak.
- **The watchdog thread keeps the process alive in `Thread` accounting** but is a daemon, so it will not block JVM exit; it *will* show up in your own ANR traces, which is confusing until you recognise the name.
- **Consent must gate the write, not just the upload.** Reports sitting in `filesDir` are personal data on the device.
- **Retention:** delete records older than N days on every start, or a user who is offline for a month accumulates megabytes.
- **You cannot capture ANRs this way.** No API on any release lets an app read its own ANR trace from `/data/anr`.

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
| No third-party SDK sees your users' data — the only argument that survives scrutiny | ~1,500–2,500 lines plus a backend, a symbolication service, and dedup/storage |
| Exact control over payload, redaction, retention, and deletion | You now own a data-retention and deletion-request obligation |
| Fits an existing internal incident pipeline | No NDK unwinding unless you also integrate Crashpad |
| Tiny APK cost (~20–40 KB) vs a vendor SDK (hundreds of KB plus native) | No ANR coverage beyond `ApplicationExitInfo` — the same ceiling vendors hit |
| You genuinely understand your own crash pipeline | Crash storms: one bad release can DDoS your own backend without sampling and quotas |
| Works fully offline / on-prem | No velocity alerts, no release dashboards, no regression detection until you build them |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Air-gapped, on-prem, or regulated deployments where no vendor may receive data | Anywhere Crashlytics/Sentry is legally permitted — they are free or cheap and already solved this |
| A consent regime no vendor SDK models | "We want more control" without a named requirement |
| Feeding an existing internal incident pipeline | Replacing an existing reporter that works |
| As a learning exercise to debug the real tools | As a second reporter alongside Crashlytics — two handlers doubles the crash-path risk |
| The breadcrumb ring and typed keys *alone*, feeding Crashlytics | Rolling your own native signal handling — use Crashpad-derived code |

### 10 · 🔍 How to observe it
```bash
adb shell run-as com.example.app ls -l files/mini-crashes   # debuggable builds only
adb shell run-as com.example.app cat files/mini-crashes/<id>.json | python -m json.tool
adb shell am kill com.example.app       # simulate an LMK-like kill; sentinel survives -> Unknown
adb shell am force-stop com.example.app # REASON_USER_REQUESTED -> must classify as Normal
```
| Test | How |
|---|---|
| Forced crash | Debug-only entry point throwing `RuntimeException("test crash")`; verify a `.json` appears **and** the platform crash dialog/log still happens (proves chaining) |
| Survives process death | Crash, then `adb shell kill -9 <pid>` before restart; the record must still be there |
| OOM path | Debug stress test that allocates until `OutOfMemoryError`; the handler must still produce a valid document |
| Byte bound | Property test: random unicode messages of every length must produce parseable JSON ≤ budget |
| Offline upload | Airplane mode; verify `Result.retry()`, exponential backoff, and deletion only after acks |
| Poison record | Server returns 400; verify quarantine, not an infinite retry loop |
| Watchdog | `Thread.sleep(7000)` on main in a debug build; verify one report, then verify the limiter suppresses a second within the hour |
| Sentinel correctness | Force-stop, swipe-away, and reboot must all classify as `Normal`/`Unknown`, never `Crash` |

### 🔴 …and the honest verdict

**You probably should not ship this.** Crashlytics, Sentry, and Bugsnag already solve out-of-process native unwinding, symbol storage keyed by build ID, grouping, deduplication, retention, alerting, velocity detection, consent tooling, and — the one people always underestimate — surviving a crash storm when a bad release makes ten million devices upload simultaneously.

The value of building it is diagnostic literacy. Once you have written the handler, you know *why* a report shows up hours late, *why* a missing `mapping.txt` is unrecoverable, *why* your crash-free rate disagrees with Play's, *why* the SDK cannot see ANRs on Android 10, and *why* the one SDK that installed its handler without chaining silently deleted a week of data. That is worth a weekend. Shipping it is worth a year, and you will still be behind.

### 11 · 📚 References
- Uncaught-exception contract: <https://developer.android.com/reference/java/lang/Thread.UncaughtExceptionHandler>
- Exit reasons for sentinel correlation: <https://developer.android.com/reference/android/app/ApplicationExitInfo>
- Custom `WorkerFactory` and `Configuration.Provider`: <https://developer.android.com/topic/libraries/architecture/workmanager/advanced/custom-configuration> · <https://developer.android.com/reference/androidx/work/WorkerFactory> · <https://developer.android.com/reference/androidx/work/Configuration.Provider>
- `@HiltWorker`: <https://developer.android.com/reference/androidx/hilt/work/HiltWorker> · <https://developer.android.com/training/dependency-injection/hilt-jetpack>
- Native crash handling and tombstones: <https://source.android.com/docs/core/tests/debug/native-crash>
- What a production reporter does instead: <https://firebase.google.com/docs/crashlytics/ndk-reports>
- Build pipeline and mapping archival: [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md)

---
## Analytics & product observability

### 1 · In one line
Analytics is a schema you govern, not a function you call — and GA4's hard limits (**500 distinct event names, 25 user properties**) are the reason governance has to exist before the first `logEvent`.

### 2 · The problem it solves
Crash and ANR data answer "did it break". They cannot answer "did anyone reach checkout", "did the new onboarding lose 8 % of users", or "is the failure concentrated in one country". Product observability closes that loop, and it is also how you detect the *silent* regressions: a release with a perfect crash rate that quietly halves conversion because a button became invisible on one screen size.

### 3 · Why it was designed this way
GA4's model — an **event name** plus up to **25 parameters**, with **user properties** as slow-changing per-user dimensions — replaced Universal Analytics' rigid category/action/label triple because mobile behaviour does not decompose into three strings. The trade-off is that a free-form event space needs a cap, and GA4's cap is **500 distinct event names per app**. Once you hit it, new names are silently dropped.

That single constraint drives the correct design: **parameters carry variation, names carry kind.** `checkout_step_completed(step="payment")` scales; `checkout_step_payment_completed` burns one of your 500 names per step, per variant, forever — event names cannot be deleted or renamed.

### 4 · 🏗️ How it works internally

The SDK buffers events on disk and uploads in batches (roughly hourly on Android, immediately in DebugView, and faster for high-value conversion events). Automatically collected events — `first_open`, `session_start`, `screen_view`, `app_update`, `app_remove`, `app_exception`, in-app purchase events — arrive without any code.

| Limit | Value | Consequence when exceeded |
|---|---|---|
| Distinct event names per app | **500** | New names are dropped, silently |
| User properties per project | **25** | Registration of the 26th fails |
| Parameters per event | 25 | Extra parameters dropped |
| Event name length | 40 chars | Rejected |
| Parameter name / value length | 40 / 100 chars | Truncated or rejected |

**Reserved prefixes.** `firebase_`, `google_`, and `ga_` are reserved for event names, parameter names, and user property names alike.

**DebugView** shows a single device's event stream in near real time once debug mode is enabled — the only practical way to validate a taxonomy before it is baked into a release.

**BigQuery export** is where analytics stops being a dashboard and becomes data: one row per event with nested parameter records, joinable against Crashlytics' BigQuery export by `app_instance_id`. That join — "which users who hit this crash abandoned checkout" — is the entire reason to wire both exports up.

**Why a wrapper.** Calling `FirebaseAnalytics.logEvent` from a Composable or ViewModel spreads three separate decisions (name, parameter schema, consent) across hundreds of files. A typed facade centralises all three, makes the taxonomy reviewable in one place, makes the whole thing fakeable in tests, and makes a vendor swap a one-module change.

### 5 · Example
```kotlin
// 🔴 Anti-pattern: schema decisions scattered through the UI layer.
@Composable
fun CheckoutButton(cart: Cart) {
    Button(onClick = {
        Firebase.analytics.logEvent("checkout_button_tapped_v2") {   // one of 500, forever
            param("cart", cart.toString())                           // unbounded + PII risk
            param("user_email", cart.userEmail)                      // 🔴 never
        }
        onCheckout()
    }) { Text("Checkout") }
}

// 🟢 A sealed taxonomy: reviewable in one file, testable, vendor-agnostic.
sealed interface AnalyticsEvent {
    val name: String
    val params: Map<String, Any>

    data class CheckoutStarted(val itemCount: Int, val totalCents: Long, val currency: String) :
        AnalyticsEvent {
        override val name = "checkout_started"
        override val params = mapOf(
            "item_count" to itemCount,
            "value" to totalCents / 100.0,
            "currency" to currency,          // ISO code, never a formatted price string
        )
    }

    // Variation lives in a PARAMETER, so adding a step costs zero event names.
    data class CheckoutStepCompleted(val step: String) : AnalyticsEvent {
        override val name = "checkout_step_completed"
        override val params = mapOf("step" to step)
    }
}

interface Analytics {
    fun track(event: AnalyticsEvent)
    fun setUserProperty(key: String, value: String?)   // max 25 distinct keys per project
}

class FirebaseAnalyticsClient(
    private val delegate: FirebaseAnalytics,
    private val consent: ConsentRepository,
) : Analytics {
    override fun track(event: AnalyticsEvent) {
        if (!consent.analyticsAllowed()) return
        delegate.logEvent(event.name, bundleOf(*event.params.toList().toTypedArray()))
    }

    override fun setUserProperty(key: String, value: String?) {
        if (!consent.analyticsAllowed()) return
        delegate.setUserProperty(key, value?.take(36))
    }
}

// Tests assert on a list instead of mocking a final SDK class.
class RecordingAnalytics : Analytics {
    val events = mutableListOf<AnalyticsEvent>()
    override fun track(event: AnalyticsEvent) { events += event }
    override fun setUserProperty(key: String, value: String?) = Unit
}
```
```kotlin
// Consent must reach the SDK, not just your wrapper: GA4 has its own consent signals.
Firebase.analytics.setConsent {
    analyticsStorage(if (granted) ConsentStatus.GRANTED else ConsentStatus.DENIED)
    adStorage(ConsentStatus.DENIED)
}
Firebase.analytics.setAnalyticsCollectionEnabled(granted)
```
```bash
adb shell setprop debug.firebase.analytics.app com.example.app   # stream to DebugView
adb shell setprop debug.firebase.analytics.app .none.            # turn it off again
```

### 6 · ⚠️ Caveats & gotchas
- **Event names are permanent.** You cannot delete or rename one. A typo shipped once occupies a slot for the life of the project.
- **High-cardinality parameters make reports unusable.** `order_id` as a parameter is fine for BigQuery and useless in the console; the UI cannot aggregate millions of values.
- **`setUserId` and any user-linked property are personal data** and must be covered by your privacy policy and Play Data safety declaration.
- **Debug builds pollute production data** unless you use a separate Firebase project or filter by a `build_type` user property.
- **`screen_view` auto-collection is Activity-based.** A single-Activity Compose app reports one screen unless you log screen views manually at navigation boundaries.
- **Events are batched, not realtime.** Absence of an event in the console within an hour means nothing.
- **BigQuery export is not retroactive** — enable it before you need the history.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "500 events is plenty." | It is 500 distinct **names**, cumulative and permanent, across every experiment and every deprecated feature. Teams hit it in 2–3 years without governance. |
| "Log everything now, decide later." | Cardinality is a one-way door. Cheap to add, impossible to reclaim. |
| "Analytics is the product team's problem." | Analytics failures look exactly like product failures. Owning the schema is an engineering responsibility. |
| "A wrapper is over-engineering." | The wrapper is what makes consent enforceable in one place and the taxonomy reviewable in one diff. |
| "GA4 gives realtime data." | DebugView is near-realtime for one device. Standard reporting lags hours. |
| "User properties are just more parameters." | They are per-user state, capped at **25**, and applied to every subsequent event. |

### 8 · ✅❌ Pros & cons
| Option | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Firebase/GA4 | Free at high volume, BigQuery export, joins with Crashlytics, DebugView | 500-name and 25-property caps; console aggregation is weak for high cardinality |
| Amplitude / Mixpanel | Purpose-built funnels/cohorts, better exploratory UI | Priced per event or MTU; another SDK and another consent surface |
| Segment-style routing | One instrumentation, many destinations | Adds a hop, a cost, and a second place consent can go wrong |
| Self-hosted (PostHog etc.) | Full data ownership and residency control | You operate ingestion, storage, and dashboards |
| Typed wrapper over any of the above | Vendor swap is one module; tests assert on typed events; consent in one place | ~200–400 lines and the discipline to keep the taxonomy curated |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Parameters for variation (`step`, `source`, `result`) | A new event name per variation — it burns the 500-name budget |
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
Instrumenting app start, screen rendering, and every HTTP call *without* code changes requires touching bytecode, so Firebase ships a Gradle plugin that rewrites classes at build time. That is the central trade-off: you get zero-instrumentation coverage of `OkHttp`/`HttpURLConnection` and activity rendering, and you pay a real, measurable increase in build time on every assemble.

The SDK samples aggressively because uploading a trace per screen per session from every user would cost more than the insight is worth. That makes it a **distribution** tool, not an audit log: you can trust p50/p90 shapes, and you cannot ask "what happened to this specific user at 14:32".

### 4 · 🏗️ How it works internally

**Automatic traces.**

| Trace | What it measures |
|---|---|
| `_app_start` | Time from process creation to the first `onResume()` of the first Activity |
| `_app_in_foreground` / `_app_in_background` | Session-level foreground/background durations |
| Screen traces | Per-Activity frame statistics: slow frames (> 16 ms) and frozen frames (> 700 ms) |
| Network requests | Response time, payload sizes, and response codes for `OkHttp` and `HttpURLConnection` calls, captured by the instrumentation plugin |

**Custom traces.** `Trace` is a start/stop timer that can also carry counters (`incrementMetric`) and attributes (string dimensions you can filter by in the console). `HttpMetric` is the manual equivalent for a network client the plugin does not instrument.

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
    val trace = Firebase.performance.newTrace("feed_load").apply {
        // Attributes are console filter dimensions. Max 5 per trace, low cardinality only.
        putAttribute("source", source.name)
        putAttribute("connection", networkClass())   // "wifi" | "cellular" | "offline"
        start()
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
- **Full URLs go into network traces.** Query-string tokens or ids end up in the dashboard — strip them or use path templates.
- **Sampling means small-N traces are noise.** A custom trace on a screen 0.1 % of users reach will not produce a usable distribution.
- **Data appears in the console with a delay** (typically up to ~12 hours for aggregates); it is not a live debugging tool.
- **The plugin instruments *your* code paths, not the OS.** A slow frame caused by another app's background work still lands on your screen trace.
- **App-start traces on Android 10+ measure from process fork**, so `ContentProvider` initialisation from libraries is inside your number whether you wrote it or not.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Disabling collection speeds up builds." | Collection is runtime; the build cost is the *instrumentation plugin*. They are different switches. |
| "It replaces Macrobenchmark." | Macrobenchmark is a controlled, reproducible, pre-merge regression gate. Firebase Perf is an uncontrolled field distribution. You need both. |
| "It replaces JankStats." | Firebase Perf reports slow/frozen frame *counts* per screen. `JankStats` gives per-frame data with your own state attached, so you can attribute jank to a specific UI condition. |
| "Network traces cover everything." | Only clients the plugin instruments. gRPC, WebSocket, and custom transports need `HttpMetric`. |
| "`_app_start` is my cold-start time." | It ends at the first `onResume()`, which is usually *before* first meaningful content. Instrument your own fully-drawn point. |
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
# Force immediate dispatch and verbose logs while validating instrumentation.
adb shell setprop log.tag.FirebasePerformance DEBUG
adb logcat -s FirebasePerformance
```
Console → **Performance**: the *Traces* tab for custom and automatic traces (with the attribute filters you set), the *Network* tab for per-endpoint success rate and latency, and per-screen slow/frozen frame percentages. Cross-check against `adb shell dumpsys gfxinfo <package>` and Perfetto's Frame Timeline for anything that looks wrong.

### 11 · 📚 References
- Get started on Android: <https://firebase.google.com/docs/perf-mon/get-started-android>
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
Both artefacts expose the same `ChuckerInterceptor` type, so the OkHttp wiring compiles in every variant while the release build contains an implementation that does nothing. R8 then removes the dead call entirely.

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
| "A debug drawer is a nice-to-have." | It is usually the highest-leverage internal tool a team builds: forcing token expiry, empty states, and error paths turns a two-day repro into two taps. |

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
Staged rollout exists because a percentage is a **circuit breaker**: at 1 % you have statistically useful signal within hours while 99 % of users are untouched. The halt criteria have to be written *before* the release, because during an incident everyone is motivated to interpret ambiguous data optimistically. Committing to numbers in advance is the entire mechanism.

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
| Funnel drop, clean crash rate | GA4 funnel + BigQuery join with Crashlytics | Silent failure, layout break, latency | Segment by version, device, locale, connection |
| Report volume collapses | Crashlytics upload logs + release config | SDK init broken, consent gate stuck, handler chain broken | Verify with a forced test crash on a release-configured build |
| LMK-kill rate rises | `ApplicationExitInfo` `REASON_LOW_MEMORY` + PSS | Leak or new cache | Heap dump; compare PSS across versions |

**Release-health gating.** A workable staged sequence, with each stage held long enough to accumulate signal:

```
1 % → 5 % → 20 % → 50 % → 100 %,  minimum 24 h per stage
```

| Halt criterion | Threshold |
|---|---|
| Crash rate vs the previous stable release | Any statistically significant increase |
| Absolute user-perceived crash rate | > **1.09 %** of daily active users (Play's bad-behaviour line) |
| Absolute user-perceived ANR rate | > **0.47 %** of daily active users |
| Any single new crash signature | > 0.1 % of sessions in the stage |
| Per-device-model crash or ANR rate | > **8 %** on any model with meaningful volume |
| Non-crash guard (checkout/sign-in success) | Any drop outside the pre-agreed noise band |

Below roughly 5,000 sampled daily active users per stage, none of these rates are significant — the correct action is to wait, not to promote.

### 5 · Example
```kotlin
/**
 * Encode the halt criteria so promotion is a computation, not an argument. Run this against
 * the Play Developer Reporting API and your own SDK metrics on a schedule.
 */
data class StageMetrics(
    val sampledDau: Int,
    val crashRate: Double,          // user-perceived, per DAU
    val anrRate: Double,            // user-perceived (input dispatch), per DAU
    val baselineCrashRate: Double,  // the currently stable release
    val worstModelCrashRate: Double,
    val checkoutSuccessRate: Double,
    val baselineCheckoutSuccessRate: Double,
)

sealed interface RolloutAction {
    data object Promote : RolloutAction
    data object Hold : RolloutAction
    data class Halt(val reason: String) : RolloutAction
}

fun evaluate(m: StageMetrics): RolloutAction = when {
    m.sampledDau < 5_000 -> RolloutAction.Hold                      // not enough signal yet
    m.crashRate > 0.0109 -> RolloutAction.Halt("crash rate ${pct(m.crashRate)} > Play 1.09%")
    m.anrRate > 0.0047 -> RolloutAction.Halt("ANR rate ${pct(m.anrRate)} > Play 0.47%")
    m.worstModelCrashRate > 0.08 -> RolloutAction.Halt("per-model crash rate > 8%")
    m.crashRate > m.baselineCrashRate * 1.20 ->
        RolloutAction.Halt("crash rate regressed 20% vs stable")
    m.checkoutSuccessRate < m.baselineCheckoutSuccessRate - 0.01 ->
        RolloutAction.Halt("checkout success dropped >1pp with a clean crash rate")
    else -> RolloutAction.Promote
}

private fun pct(v: Double) = "%.3f%%".format(v * 100)
```

The business guard on the last branch is the one teams forget: a release can be *more* stable and still be a disaster, because the crash you removed was the one that reset a broken cart.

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
| "1 % is too small to learn anything." | For a large app, 1 % is hundreds of thousands of users — plenty for crash rates, though not for rare funnels. |
| "The on-call engineer decides whether to halt." | Halt criteria are decided before the release. On-call executes them. |
| "One dashboard is the source of truth." | Vitals, your crash SDK, and your analytics disagree by design. Know which is authoritative for which question. |
| "Fix forward is always faster." | Only if the release train is fast. If a hotfix takes 12 hours through review, halting sooner matters more. |

### 8 · ✅❌ Pros & cons
| Practice | ✅ Pros | ❌ Cons / real cost |
|---|---|---|
| Staged rollout with written halt criteria | Bounds blast radius; removes argument from the decision | Slows every release by days; needs enough DAU per stage |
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
| `CrashUploadWorker` + `BackoffPolicy` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) 🟡 + [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | The enqueued `WorkRequest` is a serialised, persisted, deferred invocation — Command-like, though it carries no undo and the receiver is resolved at execution time. `BackoffPolicy` is a canonical Strategy | Command = the persisted `WorkRequest`; Invoker = WorkManager's scheduler; Receiver = `CrashApi`; Strategy = `BackoffPolicy.EXPONENTIAL`; Factory = `HiltWorkerFactory` (which is why the reflective default cannot build it) |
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
  App --> Disk[(Crash file)]
  Disk --> Worker[CrashUploadWorker]
  Worker --> Backend[CrashApi]
```

---

## 🎤 Senior-level questions

**Q: Why must a crash handler chain instead of swallowing — what concretely breaks?**
**A:** Four things, in order of how badly they bite. `ActivityManagerService` is never told, so no DropBox entry is written and `ApplicationExitInfo` records `REASON_EXIT_SELF` or `REASON_SIGNALED` instead of `REASON_CRASH`. Every handler installed before yours is silently disabled — including the crash SDK you are paying for. The process is not terminated, so it lingers holding window tokens, wake locks, and its foreground-service slot with a dead thread. And the state that caused the exception is still there, so the next failure happens somewhere unrelated and is undiagnosable. The correct shape is: bounded synchronous capture, then `previous?.uncaughtException(...) ?: Runtime.getRuntime().halt(10)`.

**Q: Why did Android make ANR detection a system responsibility with per-operation timeouts, rather than a single global "app is slow" watchdog?**
**A:** Because the cost of a false positive differs per operation. Input has a user physically waiting, so 5 s is right. A background sync broadcast has nobody watching, and killing a legitimate 30 s sync would be worse than waiting — hence 60 s. A single global timeout would have to be the maximum of all of them, making it useless for input, or the minimum, making it destructive for background work. The per-operation design also puts the deadline where the *system's* exposure is: each timeout bounds how long `system_server` waits on your process for that specific contract. Android 14 then made broadcast deadlines a *range* rather than a constant, because a CPU-starved low-end device was generating ANRs that told developers nothing actionable.

**Q: Why is `ApplicationExitInfo` a pull API with no callback?**
**A:** Because there is no process left to call back into. The information only exists once the process is gone, and it is produced by `ActivityManagerService`, not by your app. A push design would require either resurrecting your process to deliver the news — which is exactly the battery behaviour the platform spent a decade eliminating — or a persistent listener process, which no app is allowed. So the API is a bounded per-package ring that the *next* process reads. The consequence you have to design around is that a user who never reopens the app is permanently invisible to you.

**Q: Production. Play Vitals shows a rising ANR rate; Crashlytics shows nothing. Diagnose.**
**A:** Expected, not contradictory. Third-party SDKs cannot report ANRs on Android 10 and below at all, and above that they depend on `ApplicationExitInfo`, which requires the user to relaunch. Vitals is collected system-side on every release. So: confirm in Vitals whether the ANRs are *user-perceived* (input dispatch) or broadcast/service, filter by version code and device model, pull traces from the ANR cluster, and separately add `ApplicationExitInfo` collection at startup so you get the trace plus your own session context. Do not "fix" the discrepancy — the dashboards answer different questions.

**Q: Production. Crash-free users is 99.96 %, but support volume tripled after the release. Where do you look?**
**A:** Everything that is not a crash. Frozen frames (~700 ms) feel like a hang and never appear in a crash dashboard. ANRs, which your SDK may not see. LMK kills — `ApplicationExitInfo.REASON_LOW_MEMORY` — which look to the user like the app "closing itself". And silent functional regressions: a funnel drop with a clean crash rate. The concrete sequence is Vitals ANR + frozen-frame views, `ApplicationExitInfo` reason histogram by version, then a GA4 funnel comparison filtered by version code. This is exactly why a release gate should include one business metric alongside crash and ANR rates.

**Q: A release ships with unreadable obfuscated stacks. What went wrong, and what is the permanent fix?**
**A:** `mapping.txt` for that exact build was never uploaded or was overwritten. R8 renaming is not reversible — without the mapping, those traces are permanently undecodable. Usually the cause is a release built outside CI, or a rebuild that produced a different mapping for the same `versionCode`. The permanent fix has three parts: `mappingFileUploadEnabled = true`, archiving `mapping.txt` as a release-blocking CI artefact keyed to `versionCode` *and* a build ID you also bake into `BuildConfig`, and making release builds impossible outside CI. Note that NDK symbols are a *separate* mechanism — they need `nativeSymbolUploadEnabled`, unstripped `.so` files whose ELF build IDs match the shipped binaries, the NDK installed on the upload machine, and an explicit `uploadCrashlyticsSymbolFile<Variant>` task that `assembleRelease` does not run for you.

**Q: You are given an ANR trace where `main` is `Runnable`. How does your analysis differ from a `Blocked` main thread?**
**A:** `Blocked` gives you an attribution path: read the `waiting to lock <addr>` line and grep the same address for the `locked <addr>` owner. `Runnable` gives you none, so you go to the header instead: `utm`/`stm` tell you how much CPU the thread actually consumed, and `schedstat`'s second field tells you how long it spent waiting for a core. High `utm` means your code is genuinely busy — profile it. Low `utm` with a large run-queue wait means CPU starvation: the fix is fewer or lower-priority background threads, or nothing at all if another app is responsible. Confirm with Perfetto's `sched` track; the ANR trace alone cannot distinguish the two.

**Q: Why does a crash reported by a user at 09:00 appear in the dashboard at 14:00?**
**A:** The report is written synchronously to disk in the handler and uploaded on the **next cold start**. The crashing process has no time and often no connectivity, and any async work — coroutine, `Handler.post`, WorkManager enqueue — is not guaranteed to run before `SIGKILL`. So the timeline is: crash at 09:00, user reopens at 13:40, upload, processing and grouping, visible at 14:00. The corollary is that a crash so severe that users uninstall instead of reopening is systematically **under**-reported by every SDK — Play Vitals is the only source that sees it.

**Q: `encodeToByteArray().take(MAX)` appears in a crash serialiser under review. What do you say?**
**A:** It does not compile — `ByteArray.take(n)` returns `List<Byte>` and `OutputStream.write` has no such overload. Fixing the type is not enough: cutting an encoded document at an arbitrary byte can split a multi-byte UTF-8 sequence and always breaks JSON structure, so you have traded a truncated report for an unparseable one. And the `String.take(n)` calls on the fields bound UTF-16 code units, not bytes, so a message with emoji is up to 4× the budget. The fix is to bound the *inputs* and re-encode: drop optional fields in priority order until the encoded document fits, and emit one complete valid `ByteArray`. Encoding non-ASCII as `\uXXXX` makes the budget exact and makes UTF-8 splitting structurally impossible.

**Q: A team wants to classify "sentinel file still present at startup" as a crash. Why is that wrong?**
**A:** Because the sentinel survives low-memory kills, `am force-stop`, swipe-away from Recents, reboots, app updates, cached-process reclamation, and the freezer — none of which are crashes. There is also no reliable clean-shutdown callback on Android: `onDestroy()` is not guaranteed and `Application.onTerminate()` is never called on a device. So the sentinel can only prove "we did not observe a clean exit". The correct design is to treat sentinel-present as **unknown** and resolve it with `ApplicationExitInfo`: `REASON_USER_REQUESTED` and `REASON_FREEZER` are normal, `REASON_ANR`/`REASON_CRASH`/`REASON_CRASH_NATIVE` are real, and anything else stays unknown.

**Q: Why can't WorkManager instantiate a `Worker` with injected constructor parameters, and what are the two ways to fix it?**
**A:** WorkManager recreates workers by reflection after process death, from a class name persisted in its database. Its default factory only knows the `(Context, WorkerParameters)` constructor, so any extra parameter makes instantiation fail and the work is marked `FAILED`. Fix one: `@HiltWorker` with `@AssistedInject` on the constructor and `@Assisted` on the two known parameters, then a `HiltWorkerFactory` supplied through `Configuration.Provider` — and you must remove `WorkManagerInitializer` from `androidx.startup` in the manifest, or the default configuration wins. Fix two: implement `WorkerFactory.createWorker` yourself and pass it to the same `Configuration.Builder`.

**Q: Why should analytics go through a typed facade, given the extra indirection?**
**A:** Three reasons that are not stylistic. GA4 allows **500 distinct event names** for the lifetime of the project and they cannot be deleted or renamed, so the taxonomy needs a single reviewable location before it is spent. Consent has to be enforced at exactly one point, and scattered `logEvent` calls guarantee one of them is missed. And a sealed event hierarchy makes tests assert on a typed list instead of mocking a final SDK class. The vendor-swap argument people usually lead with is the weakest of the four — it is real, but it is not what pays for the wrapper.

**Q: What does Play's "8 %" figure actually mean, and why does the distinction matter operationally?**
**A:** It is the **per-phone-model** bad-behaviour threshold, for both crashes and ANRs. The overall thresholds are **1.09 %** of daily active users for user-perceived crashes and **0.47 %** for user-perceived ANRs. It matters because an app can sit comfortably under both overall thresholds while being catastrophic on one OEM device, and Play penalises discoverability *on those models* and can show a warning on the store listing. Averaging across models is exactly how that regression stays invisible — the per-model view is the first place to look when a metric moves without a code change.

**Q: When would you genuinely build your own crash reporter?**
**A:** Air-gapped, on-prem, or regulated deployments where no vendor may receive data; a consent regime no vendor SDK models; or feeding an existing internal incident pipeline. "We want more control" is not a reason. The honest cost is out-of-process native unwinding, symbol storage keyed by build ID, grouping and deduplication, retention and deletion obligations, and surviving a crash storm when a bad release makes millions of devices upload at once. The *educational* value is high and cheap: writing the handler is what teaches you why reports arrive hours late, why a lost `mapping.txt` is unrecoverable, and why your crash-free rate will never match Play's.

---

## ✅ Best practices checklist

- 🔴 **Chain to the previously installed `UncaughtExceptionHandler`.** Capture, then `previous?.uncaughtException(...) ?: Runtime.getRuntime().halt(10)`. Never swallow.
- 🔴 **Archive `mapping.txt` per release** keyed to `versionCode` and a build ID you also bake into `BuildConfig`. Losing it makes that release permanently undecodable.
- 🔴 **Run the NDK symbol-upload task explicitly in CI** if you ship `.so` files — `assembleRelease` does not, and the ELF build IDs must match the shipped binaries exactly.
- 🔴 **Never log PII, tokens, auth headers, full URLs with query parameters, or request/response bodies.** `adb logcat` needs no root, and crash breadcrumbs leave the device.
- 🔴 **Redact before storing, not before uploading.** Anything sitting in `filesDir` is already personal data on the device.
- 🔴 **Do no disk or network work in `ContentProvider.onCreate()`, `BroadcastReceiver.onReceive()`, or `Service.onCreate()`.** Those are the ~10 s and 20 s ANR deadlines, and they start before your first line runs.
- 🔴 **Never ship `StrictMode`, Chucker's real artefact, Stetho, or a debug drawer in release.** Use `debugImplementation` plus a `-no-op` release artefact, or a `src/debug` source set — not `if (BuildConfig.DEBUG)`.
- 🔴 **Bound every crash payload before encoding**, never by truncating encoded bytes. `ByteArray.take()` returns `List<Byte>`; `String.take()` counts UTF-16 units.
- 🔴 **Never classify a surviving sentinel file as a crash.** Correlate with `ApplicationExitInfo` or your crash rate is fiction.
- 🔴 **Release the wake lock in a `finally`, and always pass a timeout to `acquire()`.** Vitals' stuck-wake-lock threshold is cumulative over a 24-hour session.
- 🟠 Enable `StrictMode` `penaltyLog()` in every debug build from day one; introduce `penaltyDeath()` one detector at a time, and never use `detectAll()`.
- 🟠 Collect `ApplicationExitInfo` at every startup with a persisted timestamp watermark, and handle both `REASON_MEMORY_LIMITER` and `REASON_OTHER` + a `MemoryLimiter:` description prefix.
- 🟠 Plant `Timber.DebugTree()` only in debug — its stack-capturing tag derivation is expensive and yields obfuscated tags in release.
- 🟠 Strip `Log.v`/`Log.d` with `-assumenosideeffects`, keep `w`/`e`, and prefer format-arg overloads so the message is not built when nothing consumes it.
- 🟠 Put event variation in **parameters**, not in event names — the 500-name GA4 budget is permanent and cannot be reclaimed.
- 🟠 Keep analytics behind a typed facade and enforce consent there **and** at the SDK (`setConsent`, `setAnalyticsCollectionEnabled`).
- 🟠 Use a separate Firebase project for debug builds so test data never enters production analytics.
- 🟠 Disable Firebase Performance's build-time instrumentation for debug variants; keep runtime collection settings separate from it.
- 🟠 Always `stop()` a `Trace` in a `finally` — an abandoned trace is discarded, which biases the metric towards successes.
- 🟠 Reserve `recordException` for handled errors you would actually act on; use `crashlytics.log()` for breadcrumbs. Non-fatals are full report uploads.
- 🟠 Set internal SLOs well below Play's thresholds (1.09 % crash / 0.47 % ANR per DAU) and gate staged rollouts on SDK-side signal, because Vitals lags 1–2 days.
- 🟠 Write halt criteria **before** the release, include one business metric alongside crash and ANR rates, and plan the forward hotfix at the same time — Play rollouts cannot be reversed.
- 🟠 Filter every dashboard by version code during a rollout; blended-version data will mislead you.
- 🟠 If you run an in-app ANR watchdog, gate it on foreground process state, require several consecutive missed probes, suppress it under a debugger, rate-limit it, and capture only the main thread's stack.
- 🟠 Check the per-device-model Vitals view first when a metric moves with no code change.

---

**Next:** [16 · Gradle, Build, R8 & App Delivery →](16-gradle-build-r8-delivery.md)
