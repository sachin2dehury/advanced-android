# 15 · Crashes, ANRs & Observability

> Shipping Android means operating Android with crash reports, ANR traces, logs, vitals, analytics, performance telemetry, and rollout gates.

**In this chapter:** [Crashes](#crashes) · [ANRs](#anrs) · [Logging](#logging) · [Crash reporting](#crash-reporting) · [Play Vitals & Android Vitals](#play-vitals-android-vitals) · [Analytics & product observability](#analytics-product-observability) · [Performance monitoring in production](#performance-monitoring-in-production) · [Debugging toolbox](#debugging-toolbox) · [Putting it together](#putting-it-together)

---

```mermaid
flowchart TD
Signal[Crash/ANR/Jank/Vitals]-->Triage[Cluster and reproduce]
Triage-->Evidence[Traces logs mappings symbols]
Evidence-->Fix[Patch and benchmark]
Fix-->Gate[Staged rollout halt or continue]
```

---

## Crashes

**In one line:** A crash is the runtime deciding the process cannot safely continue.

### The problem it solves
Without observability, production failures become reviews, churn, and guesses. This topic turns crashes, hangs, logs, vitals, analytics, and field performance into actionable release signals.

### Why it was designed this way
Android favors process isolation, user privacy, and system-collected quality signals. Observability tools must persist bounded context, upload later, respect consent, and avoid making the crash, ANR, or jank worse.

### 🏗️ How it works internally
- Thread.setDefaultUncaughtExceptionHandler
- RuntimeInit and ActivityManager crash dialog
- chain to default handler instead of swallowing
- native crashes through signals, tombstones, debuggerd, and NDK crash reporting
- dominant classes NPE, lifecycle IllegalStateException, ClassCastException, OutOfMemoryError, TransactionTooLargeException, ForegroundServiceDidNotStartInTimeException, NetworkOnMainThreadException, WindowLeaked, BadTokenException, DeadObjectException, CursorWindowAllocationException.



### 🔬 Release-only crash: obfuscated stack → retrace → missing keep rule

**Scenario:** Crashlytics shows a spike in version 4.2.0 release builds only. Debug builds reproduce nothing.

**Obfuscated stack from Crashlytics:**
```
Fatal Exception: java.lang.NullPointerException
  at com.example.app.b.a(SourceFile:12)
  at com.example.app.c.b.a(SourceFile:3)
  at com.example.app.c.b.b(SourceFile:9)
  at com.example.ui.HomeFragment.onViewCreated(HomeFragment.kt:55)
  at androidx.fragment.app.Fragment.performCreateView(Fragment.java:2963)
  ...
```
`HomeFragment.onViewCreated` survived with its name (a `-keep` rule exists for it). The frames `b.a`, `c.b.a`, `c.b.b` are R8-obfuscated.

#### Step 1 — Retrieve and apply the mapping file

```bash
# mapping.txt is written by R8 during release build to:
# app/build/outputs/mapping/release/mapping.txt
# It must be archived per build (keyed by versionCode + versionName or a build UUID).

# Retrace with the R8/ProGuard retrace tool:
java -jar $ANDROID_HOME/tools/proguard/lib/retrace.jar \
     app/build/outputs/mapping/release/mapping.txt \
     obfuscated_crash.txt

# Or with the cmdline-tools binary (preferred for R8 builds):
$ANDROID_HOME/cmdline-tools/latest/bin/retrace \
     app/build/outputs/mapping/release/mapping.txt \
     obfuscated_crash.txt
```

#### Step 2 — Deobfuscated output

```
Fatal Exception: java.lang.NullPointerException
  at com.example.app.data.UserSerializer.serialize(UserSerializer.java:12)
  at com.example.app.data.cache.DiskCache.write(DiskCache.kt:3)
  at com.example.app.data.cache.DiskCache.put(DiskCache.kt:9)
  at com.example.ui.HomeFragment.onViewCreated(HomeFragment.kt:55)
  ...
```
The NPE is in `UserSerializer.serialize` at line 12: `user.profileImageUrl.toUri()` where `profileImageUrl` is now nullable in the v4.2 schema but the method treated it as non-null.

#### Step 3 — Why debug builds did not crash

R8 in debug mode does not inline or optimise. In release mode, R8 inlined `DiskCache.write` into `DiskCache.put` and relocated a null check. The inlined path hit a code branch that the unoptimised debug build never reached.

#### Step 4 — Identify the missing keep rule

`UserSerializer` is instantiated via reflection by the Gson `TypeAdapter` registered in `GsonBuilder`. Without a `-keep` rule, R8 renamed the class and its constructor, which silently broke the reflective path in one serialisation flow.

```proguard
# proguard-rules.pro — ADD this rule:
-keep class com.example.app.data.UserSerializer { *; }

# For all Gson-serialised model classes:
-keepclassmembers class com.example.app.data.** {
    @com.google.gson.annotations.SerializedName <fields>;
}
```

#### Step 5 — Fix the NPE

```kotlin
// Before (broken): non-null assertion on nullable field
fun serialize(user: User): ByteArray {
    val uri = user.profileImageUrl.toUri()   // NPE when profileImageUrl is null
    return buildPayload(uri)
}

// After (fixed): safe call + fallback
fun serialize(user: User): ByteArray {
    val uri = user.profileImageUrl?.toUri() ?: Uri.EMPTY
    return buildPayload(uri)
}
```

**Takeaways:**
- Archive `mapping.txt` as a release-blocking build artifact keyed to the exact build.
- Always retrace before diagnosing obfuscated crashes; never guess from class names.
- Add `-keep` rules whenever a class is accessed via reflection (Gson, Moshi, custom serialisation).
- Upload `mapping.txt` to Crashlytics via the Firebase CLI or Gradle plugin so deobfuscation is automatic in the Crashlytics dashboard.

### Example
```kotlin
// Wrong: swallow a fatal crash or log sensitive payloads.
Thread.setDefaultUncaughtExceptionHandler { _, e -> Log.e("Crash", "ignored", e) }

// Right: persist bounded context, then chain to the previous/default handler.
class ChainingHandler(private val previous: Thread.UncaughtExceptionHandler?) : Thread.UncaughtExceptionHandler {
    override fun uncaughtException(t: Thread, e: Throwable) {
        Timber.e(e, "fatal on %s", t.name)
        previous?.uncaughtException(t, e) ?: Runtime.getRuntime().halt(10)
    }
}
```

### ⚠️ Caveats & gotchas
- Never log PII, tokens, auth headers, or full user payloads.
- SDK metrics and Play Vitals use different sampling, windows, and definitions.
- Deobfuscation depends on keeping the exact mapping/symbol files for every release.

### 🧠 Misconceptions
- “Crash-free means healthy.” ANRs, frozen frames, wakelocks, and funnel drops can be worse.
- “More logs means easier debugging.” Noisy or sensitive logs reduce signal and increase risk.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons | |---|---|
| Finds real-device failures | Requires privacy and consent design |
| Enables staged rollout gates | Sampling and lag hide some events |
| Connects engineering and product signals | SDK/plugin overhead must be managed |

### 🎯 When to use / avoid
| Use | Avoid / use instead | |---|---|
| Use for release health, on-call, and regression triage | Avoid collecting secrets or unlimited payloads |
| Use typed event schemas and bounded keys | Avoid scattering SDK calls through UI |
| Use debug-only inspection tools | Avoid shipping debug bridges to users |

### 🔍 How to observe it
- Play Console Crashes & ANRs, Crashlytics/Sentry/Bugsnag, Logcat, Perfetto, Firebase DebugView, Performance dashboards, and `ApplicationExitInfo`.
- `adb logcat -v threadtime`, `adb bugreport`, `adb shell dumpsys activity anr`, `dumpsys`, `am`, `pm`, and `setprop log.tag.X`.

📚 **References**
<https://developer.android.com/topic/performance/vitals/anr> · <https://developer.android.com/topic/performance/anrs/diagnose-and-fix-anrs> · <https://firebase.google.com/docs/crashlytics> · <https://firebase.google.com/docs/analytics> · <https://firebase.google.com/docs/perf-mon/disable-sdk?platform=android> · <https://developer.android.com/tools/logcat>

---

## ANRs

**In one line:** An ANR is a timeout proving the app failed to return control quickly enough.

### 🏗️ How it works internally
- Verified official values: input dispatch about 5 s
- startForeground after startForegroundService 5 s
- foreground broadcast ~10 s
- background broadcast ~60 s
- service start foreground ~20 s / background ~200 s
- ContentProvider publish ~10 s
- detection via InputDispatcher and ActivityManagerService
- traces in /data/anr/traces.txt or /data/anr/anr_*
- read main-thread stack
- causes main-thread IO, SharedPreferences commit and apply plus QueuedWork.waitToFinish, synchronous Binder, deadlocks, lock contention, slow BroadcastReceiver.onReceive, heavy onCreate, runBlocking on main, DB query on main, background CPU starving main
- Play Vitals threshold 0.47% overall and 8% device
- ApplicationExitInfo API 30+
- StrictMode thread and VM policies.



### 🔬 ANR trace diagnosis: step by step

**Scenario:** Play Vitals shows an input-dispatch ANR spike in version 3.4.1 on API 30–33. The ANR rate crossed 0.6 % (Play Vitals "bad behaviour" threshold).

#### The trace excerpt (`/data/anr/anr_2024-03-12-09-14-22.txt`)

```
----- pid 8432 at 2024-03-12 09:14:22 -----
Cmd line: com.example.app

DALVIK THREADS (29):
"main" prio=5 tid=1 Blocked
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x72a3bc10
  | sysTid=8432 nice=0 cgrp=default sched=0/0
  at android.database.sqlite.SQLiteConnectionPool.waitForConnection(SQLiteConnectionPool.java:717)
  - waiting to lock <0x08c5a7f8> (a com.example.data.db.AppDatabase_Impl)   ← ②
  at android.database.sqlite.SQLiteConnectionPool.acquireConnection(SQLiteConnectionPool.java:399)
  at android.database.sqlite.SQLiteSession.executeForCursorWindow(SQLiteSession.java:832)
  at android.database.sqlite.SQLiteCursor.getCount(SQLiteCursor.java:140)
  at com.example.data.UserRepository.countUsers(UserRepository.kt:44)        ← ③
  at com.example.ui.HomeViewModel$init$1.invokeSuspend(HomeViewModel.kt:31)
  at kotlin.coroutines.jvm.internal.BaseContinuationImpl.resumeWith
  at android.os.Handler.handleCallback(Handler.java:938)

"DefaultDispatcher-worker-3" prio=5 tid=23 Blocked
  | sysTid=8461
  at android.database.sqlite.SQLiteConnectionPool.waitForConnection(SQLiteConnectionPool.java:717)
  - locked <0x08c5a7f8> (a com.example.data.db.AppDatabase_Impl)              ← ④
  at com.example.data.SyncWorker.doWork(SyncWorker.kt:88)                     ← ⑤
  at androidx.work.CoroutineWorker$startWork$1.invokeSuspend
  ...
```

#### Step-by-step diagnosis

**① Main thread state: `Blocked` (not `Runnable`).**
State `Blocked` means the thread is sleeping waiting to acquire a Java monitor — it is consuming no CPU. InputDispatcher fires the ANR after ~5 s of not receiving an input acknowledgement from the app's main thread.

**② Lock the main thread is waiting on: `<0x08c5a7f8> (a com.example.data.db.AppDatabase_Impl)`.**
This is the Room connection-pool lock for `AppDatabase`. Find this hex address in another thread's `locked <0x08c5a7f8>` line.

**③ Main thread is running a Room query: `UserRepository.countUsers`.**
`HomeViewModel.init` launched a coroutine whose continuation resumed on `Dispatchers.Main` (common mistake when using `viewModelScope.launch {}` without an explicit dispatcher) and executed a Room DAO query synchronously on the main Looper.

**④ + ⑤ `DefaultDispatcher-worker-3` HOLDS the same lock, running `SyncWorker.doWork`.**
The WorkManager sync job opened a long Room transaction (bulk-migrating user records) and holds the connection-pool monitor. The main thread cannot acquire the connection until the worker finishes — which takes several seconds.

**Root cause:** Two bugs working together:
- `HomeViewModel.init` runs a Room query on `Dispatchers.Main`.
- `SyncWorker` holds an unbounded Room transaction during app startup.

#### Fix

```kotlin
// Before (broken): ViewModel init runs DB query on Main dispatcher
class HomeViewModel(private val repo: UserRepository) : ViewModel() {
    init {
        viewModelScope.launch {                    // implicit: Dispatchers.Main
            val count = repo.countUsers()          // ← blocks main on Room lock
            _badge.value = count
        }
    }
}

// After (fixed): explicit IO dispatcher
class HomeViewModel(private val repo: UserRepository) : ViewModel() {
    init {
        viewModelScope.launch(Dispatchers.IO) {    // off main thread
            val count = repo.countUsers()
            withContext(Dispatchers.Main) { _badge.value = count }
        }
    }
}

// SyncWorker: break the long transaction into bounded batches
override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
    var offset = 0
    do {
        val batch = db.withTransaction {
            val rows = dao.getUnsynced(limit = 50, offset = offset)
            rows.forEach { api.sync(it); dao.markSynced(it.id) }
            rows.size
        }
        offset += batch
    } while (batch == 50)
    Result.success()
}
```

**Verification:** Enable `StrictMode.ThreadPolicy.Builder().detectDatabaseAccess().penaltyLog()` in debug builds. After the fix, capture a Perfetto trace during startup and confirm there are no `SQLite` slices on the main thread track.

---

## Logging

**In one line:** Logcat is a finite ring-buffer diagnostic stream, not a telemetry database.

### 🏗️ How it works internally
- logd ring buffers per buffer
- buffer size and dropped logs
- log levels verbose/debug/info/warn/error
- Timber solves tag boilerplate with Trees
- DebugTree derives tags from stack trace so avoid release
- CrashReportingTree forwards warnings/errors
- Timber.tag
- R8 stripping of Log/Timber
- never log PII/tokens
- log injection
- users can read logcat with adb.

---

## Crash reporting

**In one line:** Crash reporters persist fatal context and upload symbolicated reports later.

### 🏗️ How it works internally
- Firebase Crashlytics uncaught exception handler plus native signal handler
- session files written to disk
- upload on next start
- mappingFileUploadEnabled and NDK symbols
- custom keys and logs
- non-fatals recordException
- user IDs and privacy
- setCrashlyticsCollectionEnabled for consent
- velocity alerts
- losing R8 mapping breaks deobfuscation
- alternatives Sentry, Bugsnag, Play Console
- App Center status should be verified before adoption.

---

## 🏗️ Building your own crash reporter (a mini-Crashlytics)

**In one line:** a crash reporter is a tiny, consent-aware, disk-first failure recorder plus a reliable next-start uploader; the hard parts are safety, grouping, symbolication, ANRs, privacy, and operations.

### 1) Requirements & constraints first

| Requirement | Why it exists | Design consequence |
|---|---|---|
| Capture before process death | A JVM/native crash is about to terminate the process | The handler must synchronously persist a minimal record |
| Never crash itself | A handler crash can recurse or lose the original failure | Use defensive code, `try/catch`, precreated directories, no reflection-heavy dependencies |
| Do not block indefinitely | The crashing thread may hold locks and the user is waiting | Use small bounded writes; no network; no joins; no unbounded locks |
| Survive process death | Async work, `Handler.post`, and in-memory queues die with the process | Write a durable file before chaining to the default handler |
| Work offline | Many crashes happen without connectivity | Upload later with WorkManager network constraints and backoff |
| Do not lose delayed reopen | User may reopen hours/days later | Keep records on disk with retention and size caps |
| Tiny startup cost | Crash reporting runs in every process start | Install handler, read sentinel, schedule upload; defer heavy work |
| Respect consent | Crash data can contain personal or regulated data | Record locally if allowed; upload only when consent permits; support opt-out/deletion |

> 🧠 **Mental model:** the crash path is a fire alarm, not a cleanup workflow. Do the smallest safe write, then let Android kill the process.

---

### 2) Capturing JVM crashes

`Thread.setDefaultUncaughtExceptionHandler` installs the default handler used when a thread terminates due to an uncaught exception. Individual threads may also have a per-thread handler; if absent, the default handler is used. A crash reporter usually **decorates** the previously installed default handler.

```kotlin
class MiniCrashReporter private constructor(
    private val store: CrashStore,
    private val breadcrumbs: BreadcrumbRing,
    private val customKeys: CustomKeys,
    private val previousHandler: Thread.UncaughtExceptionHandler?,
) : Thread.UncaughtExceptionHandler {

    private val handlingCrash = AtomicBoolean(false)

    override fun uncaughtException(thread: Thread, throwable: Throwable) {
        if (handlingCrash.compareAndSet(false, true)) {
            try {
                val record = CrashRecord.fromThrowable(
                    throwable = throwable,
                    crashedThreadName = thread.name,
                    allThreads = Thread.getAllStackTraces(),
                    breadcrumbs = breadcrumbs.snapshot(),
                    customKeys = customKeys.snapshot()
                )
                store.writeCrashSynchronously(record)
            } catch (handlerFailure: Throwable) {
                // Last resort only. Never throw from the crash handler.
                android.util.Log.e("MiniCrash", "Crash handler failed", handlerFailure)
            }
        }

        // Critical: delegate so the platform and other SDKs finish normal crash handling.
        previousHandler?.uncaughtException(thread, throwable)
            ?: Runtime.getRuntime().halt(10)
    }

    companion object {
        fun install(app: Application, consent: ConsentState): MiniCrashReporter {
            val previous = Thread.getDefaultUncaughtExceptionHandler()
            val reporter = MiniCrashReporter(
                store = CrashStore(app.filesDir.resolve("mini-crashes"), consent),
                breadcrumbs = BreadcrumbRing(capacity = 128),
                customKeys = CustomKeys(maxKeys = 64),
                previousHandler = previous
            )
            Thread.setDefaultUncaughtExceptionHandler(reporter)
            return reporter
        }
    }
}
```

**Safe inside the handler:** already-loaded classes, small object creation if memory permits, bounded stack-string conversion, atomic flags, and small file writes. **Unsafe:** network upload, waiting for a new thread to finish, posting to a Looper that may never run, taking app-wide locks, reflective serializers, database migrations, or dependency graph creation.

---

### 3) Serialising the crash record synchronously to disk

You write in the handler because the process is about to die. An async upload, coroutine, WorkManager enqueue, or `Handler.post` is not guaranteed to run. Use an append-only or atomic-write style: write a compact file to `*.tmp`, `fsync` best-effort if you can afford it, then rename to `*.json`/`*.pb`.

```kotlin
data class CrashRecord(
    val id: String,
    val fingerprint: String,
    val timestampEpochMs: Long,
    val sessionId: String,
    val crashedThread: String,
    val exceptionClass: String,
    val message: String?,
    val stackTrace: String,
    val allThreads: Map<String, String>,
    val appVersion: String,
    val buildId: String,
    val device: String,
    val apiLevel: Int,
    val freeMemoryBytes: Long,
    val usableDiskBytes: Long,
    val customKeys: Map<String, String>,
    val breadcrumbs: List<Breadcrumb>,
) {
    companion object {
        fun fromThrowable(
            throwable: Throwable,
            crashedThreadName: String,
            allThreads: Map<Thread, Array<StackTraceElement>>,
            breadcrumbs: List<Breadcrumb>,
            customKeys: Map<String, String>,
        ): CrashRecord {
            val stack = throwable.stackTraceToString().take(MAX_STACK_BYTES)
            return CrashRecord(
                id = UUID.randomUUID().toString(),
                fingerprint = CrashFingerprinter.fingerprint(throwable),
                timestampEpochMs = System.currentTimeMillis(),
                sessionId = SessionTracker.currentSessionId(),
                crashedThread = crashedThreadName.take(80),
                exceptionClass = throwable::class.java.name,
                message = throwable.message?.take(300),
                stackTrace = stack,
                allThreads = allThreads.entries.take(80).associate { (thread, frames) ->
                    thread.name.take(80) to frames.joinToString("\n").take(16_000)
                },
                appVersion = BuildConfig.VERSION_NAME,
                buildId = BuildConfig.BUILD_ID,
                device = "${Build.MANUFACTURER} ${Build.MODEL}".take(120),
                apiLevel = Build.VERSION.SDK_INT,
                freeMemoryBytes = Runtime.getRuntime().freeMemory(),
                usableDiskBytes = AppPaths.crashDir.usableSpace,
                customKeys = customKeys,
                breadcrumbs = breadcrumbs,
            )
        }
    }
}

class CrashStore(private val dir: File, private val consent: ConsentState) {
    fun writeCrashSynchronously(record: CrashRecord) {
        if (!consent.mayCollectCrashData()) return
        dir.mkdirs()
        val tmp = File(dir, "${record.id}.tmp")
        val final = File(dir, "${record.id}.json")
        val bytes = CrashJson.encode(record).encodeToByteArray().take(MAX_RECORD_BYTES)

        FileOutputStream(tmp).use { out ->
            out.write(bytes)
            out.fd.sync() // best effort; keep the file small so this is bounded
        }
        if (!tmp.renameTo(final)) {
            tmp.copyTo(final, overwrite = true)
            tmp.delete()
        }
    }
}
```

JSON and proto both work. JSON is inspectable; proto is compact and schema-friendly. Avoid reflective serializers on the crash path because class loading, reflection metadata, adapters, or allocation can fail during OOM or classloader corruption.

---

### 4) Breadcrumb/log ring buffer

Breadcrumbs are small events from normal execution: navigation, feature flags, network state, important user actions, and non-sensitive domain milestones. The buffer must be bounded for memory and cheap on the hot path.

```kotlin
data class Breadcrumb(val timeMs: Long, val level: String, val message: String)

class BreadcrumbRing(capacity: Int) {
    private val buffer = arrayOfNulls<Breadcrumb>(capacity)
    private val next = AtomicInteger(0)

    fun record(level: String, message: String) {
        val safe = Breadcrumb(
            timeMs = System.currentTimeMillis(),
            level = level.take(8),
            message = Redactor.redact(message).take(240)
        )
        buffer[Math.floorMod(next.getAndIncrement(), buffer.size)] = safe
    }

    fun snapshot(): List<Breadcrumb> {
        val start = next.get()
        return (0 until buffer.size)
            .mapNotNull { i -> buffer[Math.floorMod(start + i, buffer.size)] }
    }
}
```

This is “lock-free-ish”: writers use an atomic cursor and overwrite old slots. It is not a linearizable audit log, and that is fine; breadcrumbs are diagnostic hints, not financial records.

---

### 5) Session tracking and `ApplicationExitInfo`

At startup, create a session id and write a sentinel file such as `open-session.json`. On clean background/termination paths you control, mark it clean. On next startup, if the sentinel says the previous session never ended cleanly and no crash record exists, you can count it as an abnormal exit candidate.

```kotlin
class SessionTracker(private val dir: File) {
    fun startNewSession(): PreviousSessionResult {
        dir.mkdirs()
        val previous = File(dir, "open-session.json")
        val result = if (previous.exists()) PreviousSessionResult.Unclean(previous.readText()) else PreviousSessionResult.Clean
        previous.writeText("{\"id\":\"${UUID.randomUUID()}\",\"started\":${System.currentTimeMillis()}}");
        return result
    }

    fun markCleanShutdown() {
        File(dir, "open-session.json").delete()
    }
}
```

Crash-free-session rate is roughly `clean sessions / total sessions`, but define your denominator carefully: foreground sessions, app starts, or 24-hour active users will produce different numbers.

On API 30+, `ActivityManager.getHistoricalProcessExitReasons()` can attribute exits you never intercepted: `REASON_ANR`, `REASON_LOW_MEMORY`, `REASON_CRASH_NATIVE`, `REASON_SIGNALED`, `REASON_EXCESSIVE_RESOURCE_USAGE`, `REASON_FREEZER`, and others. For ANRs, `ApplicationExitInfo.getTraceInputStream()` may expose the ANR trace.

---

### 6) Detecting ANRs yourself

There are two classic approaches.

| Approach | How it works | Pros | Cons |
|---|---|---|---|
| Watchdog | Background thread posts a token to the main `Handler`; if main does not consume it within threshold, capture stacks | Can report while app is still alive | False positives during debugger pauses, device stalls, GC, Doze, or extreme CPU starvation |
| `ApplicationExitInfo` | On next launch, ask the system why the previous process died | Accurate platform attribution | Post-hoc only; API 30+; user must reopen |

Google's current guidance favors `ApplicationExitInfo` for reliable post-hoc ANR data, while watchdogs remain useful for debug builds or custom telemetry with careful false-positive handling.

```kotlin
class MainThreadWatchdog(
    private val mainHandler: Handler = Handler(Looper.getMainLooper()),
    private val thresholdMs: Long = 5_000,
    private val reporter: (AnrSnapshot) -> Unit,
) : Closeable {
    private val running = AtomicBoolean(true)
    private val tick = AtomicLong(0)
    private val thread = Thread({ loop() }, "mini-anr-watchdog")

    fun start() = thread.start()

    private fun loop() {
        while (running.get()) {
            if (Debug.isDebuggerConnected()) {
                Thread.sleep(thresholdMs)
                continue
            }
            val token = tick.incrementAndGet()
            mainHandler.post { tick.compareAndSet(token, 0) }
            Thread.sleep(thresholdMs)
            if (tick.get() == token) {
                reporter(AnrSnapshot(System.currentTimeMillis(), Thread.getAllStackTraces()))
            }
        }
    }

    override fun close() { running.set(false); thread.interrupt() }
}
```

A watchdog must capture all thread stacks with `Thread.getAllStackTraces()` and rate-limit reports. It must also suppress reports while a debugger is connected; breakpoints look exactly like ANRs to a watchdog.

---

### 7) Native crashes (NDK)

Native crash reporting is much harder. Fatal signals include `SIGSEGV`, `SIGABRT`, `SIGBUS`, `SIGILL`, and `SIGFPE`. A robust implementation installs signal handlers and an alternate signal stack with `sigaltstack`, because the crashing thread's normal stack may be corrupted or overflowed.

Inside a POSIX signal handler you must obey async-signal-safety: do not allocate, lock a mutex, call Kotlin/Java, format JSON, or use most libc APIs. A minimal handler writes a tiny record with `write(2)` to a pre-opened file descriptor or pipe, then chains/raises so the system still produces a tombstone. Real implementations unwind out-of-process because in-process unwinding after memory corruption is unreliable.

```text
// Pseudocode shape, not Kotlin:
install sigaltstack
open crash fd during startup
sigaction(SIGSEGV, handler)
handler(signal, siginfo, context):
    write(fd, minimal header + signal + fault address)
    restore previous handler / re-raise signal
```

In production, prefer Breakpad/Crashpad-style designs or vendor SDKs. Android's `debuggerd` writes tombstones, and NDK crash services focus on symbol upload and reliable unwinding rather than clever in-process work.

---

### 8) Upload & reliability

Upload on the next cold start, not in the handler. Use WorkManager with network constraints, exponential backoff, payload caps, deduplication, and deletion only after a 2xx response.

```kotlin
class CrashUploadWorker(
    appContext: Context,
    params: WorkerParameters,
    private val api: CrashApi,
    private val store: CrashStore,
) : CoroutineWorker(appContext, params) {
    override suspend fun doWork(): Result {
        val batch = store.pendingReports(limit = 20, maxBytes = 512_000)
        if (batch.isEmpty()) return Result.success()

        val response = api.upload(batch, clockSkewMs = ClockSkew.estimate())
        return if (response.isSuccessful) {
            store.delete(batch.map { it.id })
            Result.success()
        } else {
            Result.retry()
        }
    }
}
```

Deduplicate by fingerprint plus build id; batch small records; rate-limit and sample to protect your backend during crash storms. Clocks can be wrong, so store both device timestamp and server receive time.

---

### 9) Symbolication/deobfuscation

Every release must embed a stable **build id** and upload the matching R8 `mapping.txt` keyed by that build id. The server runs `retrace` to map obfuscated Java/Kotlin frames back to source names. For NDK, upload unstripped symbols or symbol files for every ABI. If you lose mappings, you cannot reliably reconstruct that release's stack traces later.

See [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md) for the build pipeline side.

---

### 10) Grouping & fingerprinting

A good fingerprint is stable across line-number shifts and noisy wrappers. A practical algorithm:

1. Walk the throwable cause chain and choose the most specific application-caused exception.
2. Keep the exception class plus top N app-owned frames.
3. Drop line numbers, framework/vendor frames, reflection frames, coroutine machinery frames, and generated synthetic noise where possible.
4. Include build id only for deobfuscation lookup, not necessarily for grouping across releases.
5. Hash the normalized string.

```kotlin
object CrashFingerprinter {
    fun fingerprint(t: Throwable): String {
        val root = generateSequence(t) { it.cause }.last()
        val appFrames = root.stackTrace
            .filter { it.className.startsWith("com.example.") }
            .take(5)
            .joinToString("|") { "${it.className}.${it.methodName}" }
        return sha256("${root::class.java.name}|$appFrames")
    }
}
```

Naive `exception.toString()` grouping explodes because messages contain IDs, URLs, counts, or localized text. Chained exceptions matter: the outer exception may be a generic wrapper while the cause contains the real failing component.

---

### 11) Privacy & safety

- Do not upload PII, auth tokens, raw request/response bodies, full URLs with secrets, contacts, precise location, or logcat wholesale.
- Redact breadcrumbs before storage, not only before upload.
- Gate upload on consent and provide opt-out.
- Support deletion requests by user identifier if you store user-linked reports.
- Keep retention short and access controlled.
- Treat crash files as sensitive local data.

---

### 12) Testing it

| Test | How |
|---|---|
| Forced JVM crash | Add debug-only button that throws `RuntimeException("test crash")` |
| Survives process death | Crash, then inspect `files/mini-crashes`; also `adb shell kill -9 <pid>` after writing a synthetic record |
| Offline upload | Disable network; verify WorkManager retries and deletes only after 2xx |
| OOM-ish path | Allocate in a debug-only stress test and ensure handler does not use reflective/heavy serializers |
| Watchdog | Block main with `Thread.sleep(7000)` in debug and verify all-thread stack capture; suppress when debugger connected |
| Instrumentation | Use fake `CrashApi`, fake clock, temp app-private directory, and WorkManager test driver |
| Mapping | Build obfuscated release, upload mapping keyed by build id, and verify server retrace |

---

### 13) ⚠️ …and why you probably shouldn't ship your own

Crashlytics, Sentry, Bugsnag, and similar systems already solve symbolication, NDK unwinding, grouping, deduplication, storage, alerting, privacy controls, release dashboards, velocity alerts, and backend crash storms. Rolling your own is justified mainly for offline/on-prem/regulated environments, custom pipelines, unusual consent constraints, or as a learning exercise. The value of building this mental model is that you become much better at diagnosing the real tools: you know why mappings matter, why handlers chain, why ANR data is post-hoc, why breadcrumbs are bounded, and why upload happens after restart.

---
## Play Vitals & Android Vitals

**In one line:** Vitals are Google Play field-quality signals with business impact.

### 🏗️ How it works internally
- Core vitals crash, ANR, and excessive partial wake locks
- verified bad-behavior thresholds crash 1.09% overall/8% device, ANR 0.47% overall/8% device, excessive partial wakelocks 5%
- excessive wakeups, stuck partial wakelocks, excessive background Wi-Fi/network, slow rendering, frozen frames, permission denials, ANR clusters
- affects Play ranking, discoverability, and warnings.

---

## Analytics & product observability

**In one line:** Analytics is an event taxonomy, not scattered logEvent calls.

### 🏗️ How it works internally
- Firebase Analytics/GA4 event model events plus params
- automatically collected events
- logEvent
- user properties
- audiences
- DebugView
- BigQuery export
- 500 distinct event-name limit
- screen tracking
- funnels
- typed analytics wrapper for provider swap and tests
- sampling
- consent/GDPR/CCPA
- Play Data safety declarations
- avoid UI-scattered calls
- alternatives Amplitude, Mixpanel, Segment, PostHog.

---

## Performance monitoring in production

**In one line:** Field performance monitoring complements lab benchmarks.

### 🏗️ How it works internally
- Firebase Performance Monitoring automatic traces app start, screen rendering, HTTP/S network via OkHttp/instrumentation hook
- custom Trace and metrics
- HttpMetric
- sampling
- Gradle plugin build-time instrumentation cost
- official debug disable via instrumentationEnabled false or firebasePerformanceInstrumentationEnabled=false
- overlap with Macrobenchmark lab versus field
- JankStats for frame data
- ApplicationExitInfo for process exits.

---

## Debugging toolbox

**In one line:** Debug builds should expose internals without shipping unsafe tools.

### 🏗️ How it works internally
- Chucker in-app network inspection
- Stetho is archived/read-only/unmaintained as of 2026 so prefer Chucker and Studio inspectors
- Android Studio Network, Database, Layout, Background Task Inspector for WorkManager
- adb essentials logcat -v threadtime, dumpsys, bugreport, am, pm, setprop log.tag.X
- Firebase Test Lab and App Distribution
- feature-flag debugging
- debug drawer.

---

## Putting it together

**In one line:** On-call is a table: signal, evidence, likely cause, fix, rollout gate.

### 🏗️ How it works internally
- Crash spike -> Crashlytics/mapping/release diff
- ANR -> Vitals/trace/Perfetto
- frozen frames -> JankStats/Frame Timeline
- wakelock -> Batterystats
- network bug -> Chucker
- funnel drop -> analytics plus crash/perf dimensions
- staged rollout with halt criteria.

---

## Triage playbook

| Signal | Where to look | Likely cause | Fix |
|---|---|---|---|
| Crash spike | Crashlytics + mapping + diff | Release regression | Hotfix and halt rollout |
| Input ANR | Vitals + ANR trace + Perfetto | Main IO/Binder/lock | Move work and add StrictMode test |
| Frozen frames | JankStats + Frame Timeline | Layout/draw/GC/image decode | Profile and remove frame work |
| Wakelock warning | Batterystats + Vitals | Missing release/long loop | Timeout and schedule constraints |
| Funnel drop | Analytics + crash/perf dimensions | UX, latency, or failure | Correlate and fix top segment |

---

## Precise definitions and end-to-end internals

| Term | Precise definition | Informal gloss | Senior caveat |
|---|---|---|---|
| **Crash** | Process termination caused by an unhandled fatal Java/Kotlin exception, native signal, or fatal runtime condition | App died | Do not swallow; state may be corrupt |
| **ANR** | System-detected failure to complete input/lifecycle/broadcast/service/job work within a timeout | App hung too long | Different from jank; ANR traces are sampled evidence |
| **Jank** | A frame misses its presentation deadline | Stutter | Can happen thousands of times without ANR |
| **Frozen frame** | A very long rendered frame, commonly >700 ms in Vitals terminology | Looks stuck | May not trigger ANR if callbacks return before timeout |
| **Non-fatal** | A caught exception/reportable error recorded without process death | Something failed but app continued | Use sparingly; too many non-fatals hide real crashes |
| **Breadcrumb** | Small ordered diagnostic event recorded before a failure | What happened before crash | Must be bounded and privacy-safe |
| **Crash-free users/sessions** | Ratio of users/sessions without recorded crashes under a tool's definition | Health percentage | Definitions differ between Crashlytics and Play Vitals |
| **User-perceived ANR** | ANR class counted by Play as directly affecting an engaged user, currently centered on input dispatch | Store-impacting hang | Background ANRs can still be important even if not user-perceived |
| **PII** | Data that identifies or can be linked to a person | Sensitive user data | Logs, analytics params, and crash keys can all contain PII |

### End-to-end call walks

#### Java/Kotlin uncaught crash

1. A thread throws an exception that is not caught before leaving `run()` or a framework callback.
2. The thread's `UncaughtExceptionHandler` is invoked; Crashlytics/Sentry/your handler may persist a small session event.
3. A correct handler chains to the previous/default handler rather than swallowing.
4. Android runtime/framework code reports the crash to ActivityManager, the process is terminated, and the user/system may see a crash dialog or silent restart behavior.
5. On next app start, the crash SDK uploads the persisted session with mapping/symbol context.

#### Input-dispatch ANR

1. InputDispatcher sends an input event to the app's window and waits for the main thread to process it.
2. The main thread is stuck in code, disk I/O, Binder, a monitor, `runBlocking`, long layout, or CPU starvation instead of returning to the Looper.
3. After the timeout (official docs: input dispatch 5 s), the system records an ANR and captures thread stacks.
4. The trace shows a snapshot: `main` may be RUNNABLE, BLOCKED, WAITING, in Binder, in SQLite, or in app code.
5. Triage correlates trace, Perfetto, logs, recent release diff, and Vitals cluster before choosing a fix.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `Thread.UncaughtExceptionHandler` chain | [Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Handler chaining is CoR-like because each handler can record then delegate, but Android expects termination rather than arbitrary request handling | Handler = crash SDK/app handler; successor = previous handler; request = `Throwable` + `Thread`; terminal receiver = platform default handler |
| Installing a mini crash reporter over the previous handler | [Decorator](../android-design-patterns/04-structural-patterns.md#decorator) ✅ | The reporter wraps the previous handler, adds disk persistence, then forwards the same call | Component = `UncaughtExceptionHandler`; Decorator = `MiniCrashReporter`; wrapped component = `previousHandler`; client = JVM thread crash dispatch |
| Breadcrumb ring buffer | Bounded [Producer-Consumer](../android-design-patterns/06-architectural-patterns.md) 🟡 | Many app call sites produce breadcrumbs into a fixed buffer; crash serialization consumes a snapshot | Producers = app logging/navigation code; buffer = `BreadcrumbRing`; consumer = crash handler; dependency points from app code to tiny recorder |
| Crash upload worker | [Command](../android-design-patterns/05-behavioral-patterns.md#command) + [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | A persisted upload request is executed later; retry/backoff/network policies are replaceable | Command = pending crash file/batch; Invoker = WorkManager; Receiver = `CrashApi`; Strategy = backoff, sampling, dedupe policy |
| Crashlytics custom keys/logs | [Memento](../android-design-patterns/05-behavioral-patterns.md#memento) 🟡 | Captures bounded state snapshots to interpret a later crash | Originator = app state; Memento = key/log/session file; caretaker = Crashlytics SDK |
| Timber `Tree` | [Composite](../android-design-patterns/04-structural-patterns.md#composite) + [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | Multiple trees receive the same log call; each tree is a replaceable logging policy | Component = `Tree`; Composite root = Timber forest; Strategy = DebugTree/CrashReportingTree |
| Analytics wrapper | [Facade](../android-design-patterns/04-structural-patterns.md#facade) ✅ | App code depends on product events rather than provider SDK details | Facade = `Analytics`; subsystem = Firebase/Amplitude/etc.; client = ViewModel/use case |
| Firebase Performance `Trace` | [Command/Memento](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | A trace object records start/stop plus metrics for later upload | Command-ish object = `Trace`; receiver = Firebase SDK; memento = timing/metrics payload |
| Chucker interceptor | [Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) ✅ | OkHttp interceptors can inspect, short-circuit, or call `chain.proceed()` | Handler = Chucker/other `Interceptor`; Context = `Chain`; Request/Response = message |
| Play Vitals dashboards | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | System observes app outcomes and reports aggregate signals; not app-local Observer | Subject = app process outcomes; observer = Android/Play collection; consumer = Play Console |
| Stetho name | **not** an Adapter despite bridge wording | It is a debug bridge/server, not a GoF Adapter converting one interface to another | Owner = debug app process; client = Chrome DevTools; replacement = Chucker/Studio tools |

```mermaid
flowchart LR
App[App code] --> Timber
Timber --> DebugTree
Timber --> CrashTree
CrashTree --> Crashlytics
App --> AnalyticsFacade
AnalyticsFacade --> FirebaseAnalytics
OkHttp --> ChuckerInterceptor --> Network
System[Android system] --> PlayVitals
```

> 🧠 Naming trap: a Crashlytics “log” is not Logcat; it is a bounded crash-session breadcrumb. `ApplicationExitInfo.REASON_ANR` is a post-hoc process-exit reason, not a live ANR detector.

---
## 🎤 Senior-level questions

**Q:** Why should a crash handler chain to the default handler instead of swallowing?  
**A:** An uncaught exception means the thread escaped its contract and process state may be inconsistent. Crash SDKs use `Thread.UncaughtExceptionHandler` to persist context, but Android's default/runtime path still needs to terminate and report correctly. Swallowing can leave locks, singletons, UI state, or native resources corrupted. The correct trade-off is fast disk-safe capture followed by delegation.

**Q:** Why are ANRs system-detected instead of just another exception thrown in app code?  
**A:** ANRs are about absence of progress, not a thrown error. InputDispatcher and ActivityManagerService watch whether the app returns from input, broadcast, service, or job paths within timeouts. The main thread may be blocked in native code, Binder, a monitor, or kernel I/O where no Java exception exists. The caveat is that traces are snapshots, so diagnosis needs correlation with Perfetto and release changes.

**Q:** Production bug: Play shows ANRs but Crashlytics has no matching issue. Why?  
**A:** Crashlytics primarily reports crashes and SDK-detectable signals, while Android Vitals is collected by the system and can include ANRs that happen before or outside SDK reporting paths. Older Android versions and background ANR behavior also differ between SDK visibility and platform reporting. Use Play ANR clusters, bugreports, `ApplicationExitInfo`, and traces. Do not assume one dashboard is the source of truth.

**Q:** Production bug: a release has unreadable obfuscated stack traces. What went wrong?  
**A:** The exact R8 mapping file for that version/code must be uploaded and retained. If the mapping is missing, replaced, or mismatched to the build, deobfuscation cannot reconstruct method/class names. Native crashes similarly need matching symbols. The fix is to make mapping/symbol upload and archival a release-blocking build step, cross-linked to chapter 16.

**Q:** Why should analytics go through a typed wrapper instead of direct `logEvent` calls?  
**A:** Direct SDK calls scatter schema decisions across UI code and make testing/provider migration hard. A typed wrapper expresses product events as domain concepts, centralizes naming/params, controls cardinality, and enforces consent. The wrapper is a Facade over Firebase/GA4 or alternatives. The caveat is that the taxonomy still needs governance or the wrapper becomes a dumping ground.

**Q:** Diagnose: users report frozen checkout, but ANR threshold is not crossed. What do you inspect?  
**A:** Treat it as rendering/performance first: JankStats, Firebase Performance custom traces, Perfetto Frame Timeline, and logs around checkout. A frozen frame over ~700 ms or repeated long frames can feel like a hang without an ANR. Look for main-thread I/O, synchronous network/Binder, layout inflation, GC, image decode, or lock contention under checkout. Add a trace section and field metric before attempting a broad rewrite.

**Q:** Why is logging PII risky even in debug or crash breadcrumbs?  
**A:** Logcat can be read by the user with adb, crash logs can leave the device, and analytics/crash keys may be retained under vendor policies. PII includes tokens, emails, phone numbers, location, full URLs with query params, and unique identifiers. Redaction must happen before logging, not later in the pipeline. Debug-only does not remove legal and trust obligations.

**Q:** How do you use `ApplicationExitInfo` at senior depth?  
**A:** Query `ActivityManager.getHistoricalProcessExitReasons` on API 30+ to learn whether the previous process ended from ANR, crash, native crash, low memory, freezer, excessive resource usage, permission change, or other reasons. It is post-hoc and limited, not a real-time monitor. Combine it with timestamps, release version, foreground state, and Crashlytics/Vitals identifiers. Be careful with privacy and retention when uploading summaries.

**Q:** Why can Firebase Performance Monitoring slow builds, and what is the mitigation?  
**A:** The Performance Monitoring Gradle plugin instruments bytecode for automatic traces and network monitoring, which adds build-time work. Official docs allow disabling instrumentation for debug variants with `instrumentationEnabled false` or the `firebasePerformanceInstrumentationEnabled=false` property. Keep runtime collection decisions separate from build-time instrumentation decisions. Validate release builds still include the intended monitoring.

**Q:** How would you detect an ANR from inside the app, and what are the trade-offs?  
**A:** The classic watchdog posts a token to the main `Handler` from a background thread and checks whether the main thread consumes it before a threshold. If not, it captures `Thread.getAllStackTraces()` and records a suspected ANR. This can catch hangs while the process is alive, but it has false positives during debugger pauses, long GC, extreme CPU starvation, or device sleep, so it must check `Debug.isDebuggerConnected()` and rate-limit. The more accurate modern approach is `ApplicationExitInfo` on next launch, which is post-hoc but system-attributed.

**Q:** Why must a mini crash reporter write synchronously to disk inside the crash handler?  
**A:** After an uncaught exception, the process is about to die, so coroutines, new threads, WorkManager enqueues, and network uploads may never run. A tiny synchronous write using a temp file plus rename gives the next process a durable record. The handler must keep the payload small, avoid reflection-heavy serializers, guard re-entrancy with `AtomicBoolean`, and chain to the previous handler. Upload belongs on next startup through WorkManager, not in the crashing process.

**Q:** How would you group crashes so one bug does not become thousands of issues?  
**A:** Normalize the throwable by selecting the meaningful cause, keeping the exception class and top app-owned frames, and dropping line numbers, framework/vendor frames, IDs, URLs, and localized message text. Hash that normalized signature and store build id separately for symbolication. Naive `exception.toString()` grouping explodes because messages often contain dynamic values. Coroutine, reflection, and wrapper exceptions need special handling so the grouped issue points to the real failing component.
---
## ✅ Best practices checklist

- Chain crash handlers and let default termination happen.
- Archive R8 mapping and native symbols for every release.
- Use ApplicationExitInfo for post-hoc exits.
- Read the main thread in ANR traces first.
- Enable StrictMode in debug.
- Never log PII, tokens, or full payloads.
- Use Timber or a facade with release-safe trees.
- Define SLOs stricter than Play thresholds.
- Use Crashlytics/Sentry plus Play Vitals.
- Design analytics behind a typed interface.
- Respect consent and Data safety.
- Disable Firebase Perf instrumentation for debug if needed.
- Use JankStats for field frame context.
- Keep Chucker/debug tools debug-only; avoid Stetho in new apps.
- Build a debug drawer and feature flags.
- Gate staged rollouts with halt criteria.

**Next:** [16 · Gradle, Build, R8 & App Delivery →](16-gradle-build-r8-delivery.md)

