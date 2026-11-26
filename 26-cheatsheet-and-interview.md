# 26 · Cheatsheet & Interview Bank

> Everything in the guide, compressed. Use this to **revise**, to **decide fast**, and to
> **rehearse**. Each row links to the chapter that explains the *why*.

**In this chapter:**
[Beginner Mental Model](#-beginner-mental-model--60-second-intuition) ·
[The 60-second model](#the-60-second-model) ·
[Decision tables](#decision-tables) ·
[Commonly confused](#commonly-confused-pairs) ·
[Numbers to know](#numbers-every-android-engineer-should-know) ·
[Tooling cheatsheet](#tooling--adb-cheatsheet) ·
[The trap list](#the-trap-list-production-gotchas) ·
[Interview bank](#-senior-level-questions--interview-bank) ·
[System design](#android-system-design-questions) ·
[How to answer](#how-to-answer-well)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of this chapter as an airline pilot's **laminated cockpit quick-reference card**. You do not read the 1,000-page aircraft engineering manual (`Chapters 01–25` & `27–30`) while lining up for takeoff—you use the quick-reference card to verify your decision (`Decision tables`), double-check lookalike switches (`Commonly confused pairs`), and rehearse emergency procedures (`Interview bank` & `Trap list`).

| Your Goal | How to Read This Page |
|---|---|
| 🌱 **Beginner building intuition** | Read [The 60-second model](#the-60-second-model) and [Decision tables](#decision-tables) first. Whenever a pair of terms looks similar in code, check [Commonly confused pairs](#commonly-confused-pairs) and click the linked chapter's **🌱 Beginner Mental Model**. |
| 🛠️ **Engineer making an architecture choice** | Jump straight to [Decision tables](#decision-tables) and [The trap list](#the-trap-list-production-gotchas) before writing your ADR or PR. |
| 🎤 **Candidate rehearsing for interviews** | Practice answering every prompt in the [Interview bank](#-senior-level-questions--interview-bank) and [Android system design](#android-system-design-questions) using the **Force → Mechanism → Failure Mode → Verification Tool** structure in [How to answer well](#how-to-answer-well). |

---

## The 60-second model

Say this in an interview and you've framed every follow-up question in your favour:

> Android is a **multi-process, resource-arbitrated, security-sandboxed OS**. Five
> constraints explain nearly every API:
> 1. **Your process can die at any time** → state must be reconstructible.
> 2. **One UI thread also draws every frame** (8.3 ms at 120 Hz) → never block it.
> 3. **Cross-process calls are Binder** with a ~1 MB shared buffer → keep payloads small.
> 4. **Battery is shared and scarce** → background work is deferred and quota'd.
> 5. **Devices fragment and never update** → features ship as libraries (AndroidX), and
>    behaviour changes are gated on `targetSdk`.

| Constraint | APIs it explains |
|---|---|
| Process death | `SavedStateHandle`, `onSaveInstanceState`, DataStore, WorkManager, `rememberSaveable` |
| Frame deadline | Dispatchers, Compose phases, RecyclerView recycling, Baseline Profiles, StrictMode |
| Binder limits | `TransactionTooLargeException`, `Parcelable`, `ContentProvider`, `PendingIntent` |
| Battery | Doze, standby buckets, background-start limits, `WorkManager`, exact-alarm permission |
| Fragmentation | AndroidX, `*Compat`, desugaring, `targetSdk` gating, Play services |

📚 [00 · Introduction](00-introduction.md)

---

## Decision tables

### Where do I put this data?
| Need | Use | Chapter |
|---|---|---|
| A few typed key/values, observable, async | **Preferences DataStore** 🟢 | [11](11-data-and-persistence.md) |
| A structured settings object with a schema | **Proto DataStore** 🟢 | [11](11-data-and-persistence.md) |
| Queryable/relational data, offline SSoT | **Room** 🟢 | [11](11-data-and-persistence.md) |
| Legacy key/values you haven't migrated | `SharedPreferences` 🔵 | [11](11-data-and-persistence.md) |
| Secrets/tokens | Keystore-backed storage with backup exclusion (verify current Jetpack Security guidance) | [18](18-security-and-privacy.md) · [23](23-authentication-and-identity.md) |
| Large binaries / media | Files + `MediaStore`/SAF, store the **URI or MediaStore id** in the DB | [11](11-data-and-persistence.md) |
| Transient UI state | `ViewModel` / `remember` | [07](07-lifecycle-viewmodel-navigation.md) |
| Must survive process death | `SavedStateHandle` / `rememberSaveable` / disk | [07](07-lifecycle-viewmodel-navigation.md) |

### What survives what?
| Mechanism | Config change | Process death | Cold start |
|---|:---:|:---:|:---:|
| Local variable / `remember` | ❌ | ❌ | ❌ |
| `ViewModel` | ✅ | ❌ | ❌ |
| `rememberSaveable` / `onSaveInstanceState` | ✅ | ✅ | ❌ |
| `SavedStateHandle` | ✅ | ✅ | ❌ |
| DataStore / Room / files | ✅ | ✅ | ✅ |
| Process singleton (`object`) | ✅ | ❌ | ❌ |

### Which async primitive?
| Need | Use |
|---|---|
| One-shot async result | `suspend fun` |
| Stream of values, cold | `Flow` |
| Observable current state (always has a value) | `StateFlow` |
| Broadcast events to N collectors, replay control | `SharedFlow` |
| Exactly-once delivery to one consumer | `Channel` |
| Legacy/Java interop, lifecycle-bound observation | `LiveData` 🔵 |
| CPU-bound work | `Dispatchers.Default` |
| Blocking I/O | `Dispatchers.IO` |
| Parallelism cap on a shared pool | `limitedParallelism(n)` |

📚 [03 · Coroutines & Flow](03-coroutines-and-flow.md)

### Which background mechanism?
| Requirement | Use |
|---|---|
| Deferrable, must survive reboot/process death | **WorkManager** 🟢 |
| User-visible, must run now, long-running | **Foreground service** (with a type) |
| Exact user-facing time (alarm clock, calendar) | **AlarmManager** `setExactAndAllowWhileIdle` + permission |
| Tied to a visible screen only | Coroutine in `viewModelScope` |
| Triggered by server | **FCM** → enqueue WorkManager |
| Immediate, short, in-process | `Dispatchers.Default/IO` |

📚 [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)

### Which library?
| Category | Default 🟢 | Also fine 🟠 | Avoid for new code 🔴/🔵 |
|---|---|---|---|
| DI | Hilt | Dagger, Koin, kotlin-inject | — |
| Network | Retrofit + OkHttp | Ktor (KMP) | — |
| JSON | kotlinx.serialization | Moshi | Gson 🔵 |
| Images | Coil | Glide | Picasso 🔵, Fresco 🔵 |
| DB | Room | SQLDelight (KMP) | raw `SQLiteOpenHelper` 🔵 |
| Prefs | DataStore | — | `SharedPreferences` 🔵 |
| Nav (Compose) | Navigation 3 | Nav2 (existing apps) | — |
| Async | Coroutines/Flow | — | RxJava 🔵, AsyncTask 🔴 |
| Lists | Compose lazy layouts | RecyclerView + ListAdapter | Epoxy 🔵, ListView 🔴 |
| Logging | Timber | — | raw `Log` in libraries |
| Leaks | LeakCanary (debug only) | — | — |
| Video / streaming | Jetpack Media3 (`ExoPlayer`) | — | `VideoView` 🔴, raw `MediaPlayer` for streams 🔴 |
| Short UI/game SFX (`< 20 ms`) | `SoundPool` | `Oboe` / `AAudio` (real-time DSP) | `ExoPlayer` per button tap 🔴 |
| Camera | CameraX | Camera2 (custom ISP control) | `android.hardware.Camera` 🔴 |

📚 [21 · Library Ecosystem](21-library-ecosystem.md) · [28 · Media Playback](28-media-exoplayer-mediaplayer-pipeline.md) · [30 · Graphics, CameraX & BLE](30-graphics-shaders-camera-and-connectivity.md)

### Which media / video surface & API?
| Need | Use | Why |
|---|---|---|
| Standard video, HDR10/Dolby Vision, or Widevine L1 DRM | **`SurfaceView`** (`PlayerSurface` default) 🟢 | Hardware Composer (`HWC`) overlay bypasses GPU copy, saves power, required for secure DRM path |
| Legacy View transformations where `SurfaceView` Z-order clips | **`TextureView`** 🟠 | Copies every frame through GPU texture; higher battery cost and **breaks Widevine L1 DRM** |
| Background audio/podcast + lock screen / Bluetooth / Auto | **`MediaSessionService` + `MediaController`** 🟢 | Decouples `ExoPlayer` in a `mediaPlayback` foreground service from disposable UI |
| Video trim, resize, or HDR-to-SDR tone-map for upload | **Media3 `Transformer`** 🟢 | Uses hardware `MediaCodec` without bundling a 20+ MB GPL FFmpeg `.so` |

📚 [28 · Media Playback, ExoPlayer & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md)

### Which CI/CD & release tool?
| Need | Use | Why |
|---|---|---|
| Cloud-hosted repos wanting zero controller maintenance + Linux KVM | **GitHub Actions** (`gradle/actions/setup-gradle@v4`) 🟢 | Ephemeral VMs, native `/dev/kvm` for GMD emulators, OIDC keyless cloud auth, Merge Queues |
| Air-gapped enterprise VPC, custom hardware racks, or dedicated bare-metal fleet | **Jenkins** (Declarative `Jenkinsfile` + Shared Libraries) 🟢 | Full infra control and zero per-minute SaaS billing at scale; requires strict agent/daemon hygiene |
| Pure Gradle-native Play Store AAB + `mapping.txt` upload | **Gradle Play Publisher (GPP)** 🟢 | Variant-aware Gradle tasks, zero Ruby toolchain |
| Cross-platform (Android + iOS) release lanes, changelogs & Slack/Jira orchestration | **Fastlane (`supply`)** 🟢 | Shared mobile release scripting across Android and iOS teams |

📚 [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md)

---

## Commonly confused pairs

| A vs B | The real difference |
|---|---|
| `val` vs `const val` | `const` is inlined into call sites at compile time → changing it requires recompiling consumers (binary-compat hazard) |
| `lateinit` vs `by lazy` | `lateinit`: mutable, you set it, throws if unset, no primitives. `lazy`: immutable, computed on first read, thread-safe by default |
| Extension fn vs member fn | Extensions are **static, resolved at compile time** — no polymorphism, members always win |
| `List` vs `ImmutableList` | `List` is a read-only *interface*, the underlying object may still be mutated. Only `PersistentList`/`ImmutableList` guarantee immutability (and Compose stability) |
| `Sequence` vs `Iterable` | Sequence is lazy per-element; Iterable is eager per-operation. Sequences win on large/short-circuited chains, lose on small lists |
| `launch` vs `async` | `launch` → `Job`, exceptions propagate immediately. `async` → `Deferred`, exception is held until `await()` |
| `coroutineScope` vs `supervisorScope` | Child failure cancels siblings vs child failure is isolated |
| `withContext` vs `launch` | `withContext` suspends and returns a value; `launch` starts concurrent work and returns a `Job` |
| `StateFlow` vs `SharedFlow` | StateFlow: always has a value, conflates, **drops equal values**. SharedFlow: configurable replay/buffer, no equality filter |
| `combine` vs `zip` | `combine` emits on **any** upstream emission (using latest of each); `zip` pairs emissions 1:1 and waits |
| `flatMapLatest` vs `flatMapMerge` vs `flatMapConcat` | cancel-previous vs run-concurrently vs run-sequentially |
| `collectAsState` vs `collectAsStateWithLifecycle` | The latter stops collecting when the lifecycle drops below STARTED — **use it on Android** |
| `Main` vs `Main.immediate` | `immediate` executes inline if already on the main thread (no extra frame delay) |
| `setValue` vs `postValue` (LiveData) | `postValue` is async and **drops intermediate values** if called rapidly |
| ViewModel vs SavedStateHandle | Config change only vs config change **and** process death |
| `Activity` context vs `applicationContext` | Themed, UI-capable, short-lived vs process-lifetime, **not** valid for themed UI/dialogs |
| Fragment vs `viewLifecycleOwner` | The fragment outlives its view — observing with `this` leaks the old view |
| `@Binds` vs `@Provides` | `@Binds` is an abstract 1:1 interface→impl mapping (cheaper generated code); `@Provides` runs real construction code |
| `@Singleton` (Dagger) | Means "one per component instance", **not** "global" |
| `api` vs `implementation` | `api` leaks the dependency onto consumers' compile classpath → ABI changes force wide recompiles |
| KAPT vs KSP | KAPT generates Java stubs for `javac` processors (slow); KSP reads Kotlin symbols directly (~2× faster) |
| `minSdk`/`targetSdk`/`compileSdk` | Lowest supported / behaviour-change opt-in / API surface you compile against |
| ProGuard vs R8 | R8 is the current default and does shrink+optimise+obfuscate+dex in one pass |
| APK vs AAB | You upload an AAB; Play generates optimised split APKs per device |
| `requestLayout()` vs `invalidate()` | Re-measure/layout the tree vs redraw only |
| `Serializable` vs `Parcelable` | Reflection-based and slow vs explicit marshalling built for Binder |
| Espresso vs Robolectric | Real device/emulator, real framework vs JVM with shadow classes (fast, less faithful) |
| Fake vs Mock | A working lightweight implementation vs a recorded/verified stub — **prefer fakes** |
| Cold vs hot flow | Producer starts per collector vs producer runs independently of collectors |
| `Mutex` vs `synchronized` | `Mutex.withLock` **suspends**; `synchronized` **blocks a thread** (never use it around suspension) |
| `MediaPlayer` vs `ExoPlayer` (Media3) | Rigid OS C++ state machine (fragmented, no ABR/custom caching) vs app-bundled modular player with HLS/DASH, `LoadControl`, `SimpleCache`, and unified `Player` interface |
| `SurfaceView` vs `TextureView` | Direct Hardware Composer overlay (power-efficient, HDR & Widevine L1 DRM safe) vs GPU texture copy (higher battery, breaks L1 secure path) |
| Upload key vs App Signing key | Key your CI signs the `.aab` with (resettable if lost) vs permanent key Google Play uses to sign device splits (register *this* SHA-256 for OAuth/Maps/Passkeys) |
| GitHub Actions runner vs stateful Jenkins agent | Fresh disposable VM wiped per job vs long-lived workspace/daemon where zombie JVMs, stale locks, and dirty checkouts persist unless cleaned |
| `JavaVM*` vs `JNIEnv*` | Process-global (safe to cache in `JNI_OnLoad`) vs strictly **thread-local** (never share across threads; call `AttachCurrentThread`) |
| JNI Local Ref vs Global Ref | Freed automatically when the native method returns (caps around 512 in loops!) vs survives across calls and threads until `DeleteGlobalRef` |
| BLE `disconnect()` vs `close()` | Ends the radio link vs releases the OS `BluetoothGatt` client slot (~32 system-wide limit; skipping `close()` causes `GATT_ERROR = 133`) |
| Nav 2.8+ `@Serializable` routes vs Nav 3 | Type-safe Kotlin serialization wrappers over legacy `NavController` vs Compose-first `NavDisplay` where *you* own the `SnapshotStateList` back stack |

---

## Numbers every Android engineer should know

| Number | What it is |
|---|---|
| **16.6 / 11.1 / 8.3 ms** | Frame budget at 60 / 90 / 120 Hz |
| **~700 ms** | "Frozen frame" threshold |
| **~1 MB** | Binder transaction buffer, **shared per process** |
| **~500 KB** | Practical `onSaveInstanceState` Bundle ceiling before `TransactionTooLargeException` |
| **2 MB** | `CursorWindow` size |
| **10 KB** | WorkManager `Data` payload limit |
| **4 KB** | FCM message payload limit |
| **5 s** | Input-dispatch ANR timeout; also the `startForeground()` deadline |
| **10 s / 60 s** | Broadcast ANR timeout (foreground / background) |
| **20 s / 200 s** | Service-start ANR timeout (foreground / background) |
| **15 min** | Minimum `PeriodicWorkRequest` interval |
| **64K** | Method references per dex file |
| **64 / 5** | OkHttp `Dispatcher` maxRequests / maxRequestsPerHost |
| **100** | JobScheduler jobs per app |
| **500** | Distinct Firebase Analytics event names per app instance / user |
| **5 000 ms** | The canonical `SharingStarted.WhileSubscribed` timeout |
| **48 dp** | Minimum touch target |
| **-128..127** | `Integer` autobox cache range |
| **16 KB** | Required native ELF & zipalign page size for Play uploads targeting API 36+ (`align 2**14`) |
| **4–16** | Typical system-wide concurrent hardware `MediaCodec` decoder limit (why 1 `ExoPlayer` per feed row crashes) |
| **16 / 512 / ∞** | JNI local refs: `16` guaranteed per frame by spec; `512` cap on API < 26; unlimited on API 26+ (pins/leaks until return or `DetachCurrentThread`) |
| **23 B / 517 B** | Default vs maximum negotiated BLE ATT MTU (`20 B` payload default without `requestMtu`) |
| **~32** | Approximate system-wide `BluetoothGatt` client registration cap before `status = 133` |

---

## Tooling & adb cheatsheet

```bash
# Lifecycle / process death
adb shell am kill <pkg>                       # simulate process death (app must be backgrounded)
adb shell am start -W <pkg>/<activity>        # cold start timing
adb shell am force-stop <pkg>

# Permissions & state
adb shell pm grant <pkg> android.permission.CAMERA
adb shell pm revoke <pkg> android.permission.CAMERA
adb shell pm clear <pkg>
adb shell pm get-app-links <pkg>              # App Links verification status

# Background execution
adb shell dumpsys deviceidle force-idle       # force Doze
adb shell am set-standby-bucket <pkg> rare
adb shell dumpsys jobscheduler | grep <pkg>

# Diagnostics
adb shell dumpsys meminfo <pkg>               # PSS/RSS, private dirty
adb shell dumpsys activity anr
adb shell dumpsys gfxinfo <pkg> framestats
adb shell dumpsys package <pkg> dexopt        # is the baseline profile applied?
adb bugreport bug.zip
adb logcat -v threadtime

# Deep links
adb shell am start -a android.intent.action.VIEW -d "https://example.com/x" <pkg>

# Build / analysis
./gradlew :app:dependencies --configuration releaseRuntimeClasspath
./gradlew :app:analyzeReleaseR8Config          # AGP 9.3+
./gradlew --scan
./gradlew :app:assembleRelease --profile
```

| Question | Tool |
|---|---|
| What happens per frame? | **Perfetto** |
| Why is this recomposing? | Layout Inspector recomposition counts · Compose compiler metrics |
| What retains this object? | Memory Profiler heap dump · **LeakCanary** |
| What does this Kotlin compile to? | *Tools ▸ Kotlin ▸ Show Kotlin Bytecode ▸ Decompile* |
| What's in my APK? | **APK Analyzer** |
| Is startup actually fast? | **Macrobenchmark** `StartupTimingMetric` |
| Why is my build slow? | **Build scan** (`--scan`) |

---

## The trap list (production gotchas)

Each of these has bitten real apps. Know the fix.

1. `runCatching`/`catch (e: Exception)` **swallows `CancellationException`** and breaks structured concurrency.
2. `StateFlow` **drops emissions that are `equals()`** to the current value — mutating a list in place then re-emitting does nothing.
3. Forgetting `cachedIn(viewModelScope)` before transforming `PagingData` → crash on recreation.
4. Observing with `this` instead of `viewLifecycleOwner` in a Fragment → leaked view.
5. Not nulling `_binding` in `onDestroyView` → leaked binding.
6. `ComposeView` in a Fragment/RecyclerView with the default `ViewCompositionStrategy` → leak.
7. Storing an `Activity`/`View`/themed `Context` in a singleton or `ViewModel` → leak.
8. A non-static `Handler` with a delayed message → keeps the Activity alive.
9. `SharedPreferences.apply()` still blocks at lifecycle transitions via `QueuedWork` → ANR.
10. Two `DataStore` instances for the same file → `IllegalStateException`.
11. Room `Flow` re-emits on **any** write to the table, not just your rows → add `distinctUntilChanged`.
12. Shipping without exporting/committing Room schema JSON → untestable migrations.
13. `fallbackToDestructiveMigration()` in production → silent data loss.
14. Concurrent 401s each firing a token refresh → refresh stampede + logout loops.
15. `HttpLoggingInterceptor(BODY)` left on in release → PII in logcat.
16. Certificate pinning with no backup pin → app-wide outage on cert rotation.
17. Gson producing `null` in a non-null Kotlin field via `Unsafe` → NPE far from the cause.
18. Missing R8 keep rules for reflection/serialization → works in debug, crashes in release.
19. Losing `mapping.txt` → undecodable crash reports forever.
20. `targetSdk 36` without insets handling → content under the system bars.
21. `targetSdk 36` still using `onBackPressed()` → back button does nothing.
22. `screenOrientation="portrait"` ignored on `sw≥600dp` at API 36+.
23. `PendingIntent` without an explicit mutability flag (`FLAG_IMMUTABLE` unless mutability is required) → crash on API 31+ and can become a security bug.
24. Missing `android:exported` → install failure on API 31+.
25. Context-registered receiver missing `RECEIVER_EXPORTED`/`RECEIVER_NOT_EXPORTED` on API 34+ → crash.
26. Foreground service without a declared type on API 34+ → crash.
27. Not calling `startForeground()` within 5 s → `ForegroundServiceDidNotStartInTimeException`.
28. `ImageProxy` not closed in CameraX `ImageAnalysis` → analyzer stalls.
29. Unverified custom-scheme deep links → hijackable by another app.
30. Large `Bundle` in `onSaveInstanceState` → `TransactionTooLargeException`.
31. Assuming `ANDROID_ID` is a stable device identifier — it is scoped per app + signing key.
32. `WorkManager` + Hilt without removing the default initializer → crash at startup.
33. `JobService.onStartJob` runs on the **main thread**.
34. `GlobalScope` work outliving the screen that started it.
35. `Dispatchers.IO` starved by blocking calls that never yield.
36. Benchmarking a **debug** build and drawing conclusions.
37. Judging Compose performance without R8 + Baseline Profiles.
38. Sign-in works in debug, fails in release → the Play **app-signing** SHA-256 was never registered.
39. `mutableStateOf(listOf())` + `.add()` on the inner list → no recomposition.
40. Missing `key` in `LazyColumn` items → wrong scroll/animation state on reorder.
41. Calling `ExoPlayer` methods off its configured `Looper` thread → `IllegalStateException: Player is accessed on the wrong thread`.
42. Creating an `ExoPlayer` per item in a `VerticalPager`/`LazyColumn` → hardware `MediaCodec` exhaustion crash; pool 1 player + `SimpleCache`.
43. Giving untrusted PR fork builds write access to the remote Gradle build cache → cache poisoning across `main`.
44. Using double-quoted `sh """..."""` with Jenkins credentials → Groovy interpolates secrets before Jenkins can mask them.
45. Caching `JNIEnv*` across native pthreads or creating local refs in a 10,000-step C++ loop without `DeleteLocalRef` → `SIGABRT` / `SIGSEGV`.
46. Shipping `4 KB`-aligned native `.so` binaries (`align 2**12`) on `targetSdk 36+` → `dlopen` crash on 16 KB devices.
47. Firing back-to-back `BluetoothGatt` reads/writes without waiting for the previous callback → second call silently returns `false`.
48. Calling `gatt.disconnect()` without `gatt.close()` → leaks OS GATT client slots until Bluetooth fails with `status = 133`.

---

## 🎤 Senior-level questions — interview bank

Answers should always follow: **what it is → why it exists → how it works → the caveat.**

### Kotlin
| Level | Question | The answer they want |
|---|---|---|
| Mid | Why doesn't Kotlin have checked exceptions? | Java's checked exceptions caused empty catch blocks and unusable APIs at scale; Kotlin trades compiler-enforced handling for documented contracts and `Result`. |
| Mid | `lateinit` vs `by lazy`? | Mutability, who initialises, primitives support, thread safety. |
| Senior | Are extension functions polymorphic? | **No** — static dispatch, resolved on the *declared* type at compile time; members win over extensions. |
| Senior | When does a `value class` box? | Nullable, generic, used as a supertype/interface, in collections, or crossing a reflective/Java boundary. |
| Senior | Why is `@field:` vs `@get:` vs `@param:` important? | Kotlin generates several JVM elements per property; the annotation must land on the one the processor (Room/Moshi/Hilt) inspects. |
| Staff | Cost of `inline`? | Removes lambda allocation and enables non-local returns and `reified`, but duplicates bytecode at every call site → dex growth and worse I-cache/cold start if abused. |
| Staff | Why avoid `data class` in a public library API? | `copy()`/`componentN()`/`equals` become part of your ABI; adding a constructor parameter is a binary-breaking change. |

### Coroutines & Flow
| Level | Question | The answer they want |
|---|---|---|
| Mid | What does `suspend` compile to? | CPS: a hidden `Continuation` parameter plus a generated state machine with a `label`; returns `COROUTINE_SUSPENDED` when it suspends. |
| Mid | Cold vs hot flow? | Producer per-collector vs producer independent of collectors; `StateFlow`/`SharedFlow` are hot. |
| Senior | Why doesn't `try/catch` around `launch` catch the exception? | The exception surfaces in the child coroutine and propagates through the `Job` hierarchy to the parent/handler, not through the call that started it. |
| Senior | Why `WhileSubscribed(5_000)`? | Keeps the upstream alive across a configuration change (subscriber gap of a few hundred ms) without keeping it alive when the user genuinely leaves. |
| Senior | Why is cancellation cooperative? | Killing a thread mid-operation is unsafe; coroutines check `isActive` at suspension points, so a tight CPU loop must call `ensureActive()`/`yield()`. |
| Staff | `Dispatchers.IO` and `Default` share threads — implications? | IO is an elastic view over the same pool with a higher parallelism limit; blocking calls can still starve you, so use `limitedParallelism` for hard caps. |
| Staff | How do you deliver one-off events correctly? | Discuss `Channel` + `receiveAsFlow` vs `SharedFlow` vs modelling as consumable state; mention loss on process death and lifecycle gaps. |

### Compose
| Level | Question | The answer they want |
|---|---|---|
| Mid | What is recomposition? | Re-running composables whose observed snapshot state changed; may be skipped, reordered, restarted, or run in parallel — so composables must be side-effect free. |
| Senior | How does Compose know what to re-run? | Snapshot state reads are recorded per composable scope; a write invalidates exactly those scopes, and the `Recomposer` re-runs them on the next frame. |
| Senior | Why is `List<T>` unstable? | The compiler can't prove the implementation is immutable, so it can't guarantee `equals` reflects change → use `ImmutableList`/`PersistentList`. |
| Senior | `LaunchedEffect` vs `rememberCoroutineScope`? | Effect tied to composition with keys, cancelled on leave/key change vs a scope you launch from callbacks. |
| Staff | What is the `SlotTable`? | A gap-buffer of groups/slots storing composition state positionally; `remember` is a slot read/write, which is why `key()` matters in loops. |
| Staff | How do you avoid recomposition for a frequently-changing value? | Defer the read to layout/draw — `Modifier.offset { }`, `graphicsLayer { }`, `drawBehind { }` — so only the later phase re-runs. |

### Lifecycle, architecture & DI
| Level | Question | The answer they want |
|---|---|---|
| Mid | How does `ViewModel` survive rotation? | It's retained via the Activity's non-configuration instance in a `ViewModelStore`; it does **not** survive process death. |
| Mid | Difference between `onStop` and `onDestroy` guarantees? | `onDestroy` may never run if the process is killed — never rely on it for persistence. |
| Senior | How do you test that your app handles process death? | Background the app, `adb shell am kill`, relaunch; also enable *Don't keep activities*. Swiping from recents is **not** the same. |
| Senior | `@Singleton` in Dagger — global? | No: one instance **per component instance**. Two component instances → two "singletons". |
| Senior | What does `@AndroidEntryPoint` actually do? | The Hilt Gradle plugin rewrites the class to extend a generated `Hilt_*` superclass that performs member injection at the right lifecycle point. |
| Staff | Why modularize? | Parallel/incremental compilation and ABI-scoped recompilation, ownership boundaries, feature delivery — traded against Gradle overhead and DI/navigation plumbing. |
| Staff | `api` vs `implementation` impact? | `api` exposes the dependency to consumers, so its ABI changes cascade recompiles across the graph; `implementation` cuts the graph. |

### Data, network & platform
| Level | Question | The answer they want |
|---|---|---|
| Mid | Why DataStore over SharedPreferences? | Async/Flow-based, transactional, typed, error-signalling; no `commit()` main-thread I/O and no `apply()` ANR at lifecycle transitions. |
| Senior | How does Room's `Flow` know to re-emit? | `InvalidationTracker` installs SQLite TRIGGERs on the observed tables and notifies observers — table-granular, so over-emission is normal. |
| Senior | Application vs network interceptor in OkHttp? | Application interceptors run once per call (before redirects/retries and cache); network interceptors run per network request and see redirects and encoded bodies. |
| Senior | Why did `AsyncTask` die? | Leaks via inner classes, no config-change or cancellation story, and a confusing serial/parallel executor history. |
| Staff | What is Binder and why not use POSIX IPC? | Kernel driver giving per-call UID identity, cross-process refcounting, a managed thread pool with priority inheritance, and single-copy `mmap` transfers — with a ~1 MB per-process buffer. |
| Staff | Why did my app "restart" after being backgrounded? | LMKD killed the process by `oom_adj` band to reclaim memory; the Activity is recreated from the saved `Bundle`. |

### Performance, build & security
| Level | Question | The answer they want |
|---|---|---|
| Mid | Cold vs warm vs hot start? | Whether the process, and then the Activity, already existed. |
| Senior | What do Baseline Profiles do? | Ship a list of hot methods/classes so `dex2oat` AOT-compiles them at install, skipping the interpret-then-JIT warm-up — typically 20–40% faster startup. |
| Senior | How does LeakCanary find a leak? | Watches destroyed objects with a `WeakReference` + `ReferenceQueue`, forces a GC, dumps the heap, and uses Shark to compute the shortest strong reference path from a GC root. |
| Senior | Debug works, release crashes — why? | R8 removed/renamed something reached only by reflection or serialization; missing keep rules. Check with the R8 config analyzer and `mapping.txt`. |
| Staff | KAPT vs KSP internals? | KAPT generates Java stubs for all Kotlin sources so `javac` processors can run; KSP consumes Kotlin symbols directly with an incremental API. |
| Staff | How would you cut a 4-minute build to 1 minute? | Configuration cache, remote build cache, `implementation` over `api`, KSP over KAPT, convention plugins over `buildSrc`, fewer variants, module split — then prove it with build scans. |
| Staff | Is client-side root detection worth it? | Only as friction; the client is attacker-controlled. Real assurance comes from **Play Integrity verified server-side** plus server-side authorization. |

### CI/CD, Jenkins & GitHub Actions
| Level | Question | The answer they want |
|---|---|---|
| Mid | Why do PR builds read from the remote Gradle cache but never write to it? | Untrusted fork/PR code could poison cache entries consumed by `main` release builds; enforce read-only on PRs and read-write only on trusted post-merge `main` builds. |
| Senior | Why can two green PRs still break `main` after merging, and what fixes it? | Semantic merge skew (PR A changes a signature while PR B adds a caller against an older `main` base). Fix with a **Merge Queue (`merge_group`)** that tests speculative merged commits sequentially. |
| Senior | Ephemeral GitHub Actions runner vs stateful Jenkins agent — what breaks on Jenkins? | Long-lived Jenkins workspaces accumulate zombie Gradle/Kotlin daemons (`exit 137` OOM), stale lock files, ADB port clashes, and dirty build artifacts unless isolated and cleaned in `post { always { cleanWs() } }`. |
| Staff | How do you roll back a bad 10% Play Store release? | Android forbids `versionCode` downgrades (`INSTALL_FAILED_VERSION_DOWNGRADE`). Immediately **halt** the staged rollout (automated via Play Developer Reporting API Vitals thresholds), flip your server kill-switch, and ship a forward hotfix with `versionCode + 1`. |

### Media3, ExoPlayer & MediaPlayer
| Level | Question | The answer they want |
|---|---|---|
| Mid | Why prefer Jetpack Media3 `ExoPlayer` over `android.media.MediaPlayer`? | `MediaPlayer` is a rigid OS C++ black box with fragmented OEM behavior and no adaptive streaming or custom cache hooks; `ExoPlayer` ships in your APK with HLS/DASH, `LoadControl`, `SimpleCache`, and `MediaSessionService` integration. |
| Senior | `SurfaceView` vs `TextureView` for video in Compose? | `SurfaceView` (`PlayerSurface` default) renders via a dedicated Hardware Composer plane — lower battery, HDR capable, and **mandatory for Widevine L1 DRM**. `TextureView` copies through GPU textures and breaks L1 DRM. |
| Staff | Why does creating an `ExoPlayer` per item in a Reels/TikTok pager crash? | SoCs expose only ~4–16 hardware `MediaCodec` instances across the whole OS. Use **one shared `ExoPlayer`** re-bound to the active page plus `CacheDataSource` / `SimpleCache` byte-range preloading for upcoming items. |

### NDK, JNI, 16 KB Pages & Hardware (CameraX / BLE)
| Level | Question | The answer they want |
|---|---|---|
| Senior | Why can't you cache `JNIEnv*` in a C++ global variable? | `JNIEnv*` is strictly thread-local. Cache `JavaVM*` in `JNI_OnLoad`, and attach native worker threads with `AttachCurrentThread` (and `DetachCurrentThread` via RAII before thread exit). |
| Senior | Why do old `.so` libraries fail on 16 KB page devices (`targetSdk 36+`)? | Kernel `mmap()` requires ELF `PT_LOAD` segments and uncompressed APK zip entries to align to `16,384` bytes (`2**14`); `4 KB`-aligned binaries fail `dlopen`. Upgrade to NDK r28+ / `-Wl,-z,max-page-size=16384` and AGP 8.5.1+. |
| Senior | Why did my CameraX `ImageAnalysis` callback fire once and freeze forever? | `ImageReader` uses a small fixed `HardwareBuffer` ring pool; any branch that skips `imageProxy.close()` (always use `imageProxy.use { }`) starves the pool permanently. |
| Staff | Why do rapid Android BLE GATT reads/writes silently return `false`? | `BluetoothGatt` allows only **one in-flight GATT operation per connection**; serialize every `readCharacteristic`/`writeCharacteristic`/`writeDescriptor`/`requestMtu` through a coroutine `Mutex`/`Channel` queue waiting on the matching callback. |

---

## Android system design questions

Structure every answer as: **requirements → data model → architecture → failure modes → scale/measure**.

| Question | Must-hit points |
|---|---|
| **Design an offline-first feed** | Room as SSoT; `RemoteMediator` + Paging 3; `WorkManager` sync with constraints; conflict resolution; optimistic updates + rollback; cache eviction; `StateFlow` to UI; test process death. |
| **Design an image-loading library** | Memory LRU + disk cache; downsampling and `Bitmap.Config`; request keyed by URL+size+transforms; cancellation on view detach; thread pools; hardware bitmaps; back-pressure; measurable hit rate. |
| **Design an analytics SDK** | Typed event API; in-process queue → durable store (Room) → batched upload via WorkManager; retry/backoff; sampling; consent gating; schema versioning; no PII; minimal method count; no main-thread work. |
| **Design a chat screen** | Paging with stable keys; `LazyColumn` reverse layout; optimistic send with a pending state; websocket/FCM delivery; read receipts; offline queue; process-death restore; typing indicator debounce. |
| **Design a downloads/sync engine** | WorkManager unique chains; foreground service for user-visible progress; resumable HTTP ranges; storage quota checks; Doze/standby behaviour; notification progress; failure taxonomy + retry policy. |
| **Design a feature-flag system** | Remote Config or your own; defaults bundled; never block startup on fetch; typed accessors; kill switches; targeting/rollout %; flag cleanup policy; testability of combinations. |
| **Make cold start 40% faster** | Measure first (Macrobenchmark + Perfetto); Baseline + startup profiles; remove library `ContentProvider`s via App Startup; lazy DI; defer non-critical init to `IdleHandler`; trim `Application.onCreate`; R8; verify on a low-end device. |
| **Design a short-form vertical video feed (Reels/TikTok)** | Single pooled `ExoPlayer` attached to active page's `SurfaceView` (`PlayerSurface`); background byte-range prefetch (`SimpleCache` + `CacheDataSource`) of first 500 KB–1 MB of next 2–3 items; tuned `DefaultLoadControl` watermarks; pause in `ON_STOP`; `AudioFocus` + `MediaSession`; metered-network ABR bitrate cap. |

---

## 🧩 Design patterns in play — the master map

Where the GoF and architectural patterns actually live inside Android. Full participant
mappings are in each chapter's own `🧩 Design patterns in play` section; this is the index.
Pattern explanations live in the sibling guide:
[creational](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ·
[structural](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ·
[behavioral](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ·
[architectural](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md).

| Pattern | Where it shows up in the platform | Chapter |
|---|---|---|
| **Singleton** | Kotlin `object`, Room DB instance, Dagger `@Singleton` scope (⚠️ per-component, not global) | [10](10-dependency-injection.md) |
| **Object Pool** | `Message.obtain()` (`sPool`, max 50), RecyclerView `RecycledViewPool`, Glide `BitmapPool`, Okio `SegmentPool`, OkHttp `ConnectionPool`, ExoPlayer `DefaultAllocator`, CameraX `ImageReader` | [13](13-concurrency-and-background-work.md) · [08](08-view-system-and-recyclerview.md) · [28](28-media-exoplayer-mediaplayer-pipeline.md) · [30](30-graphics-shaders-camera-and-connectivity.md) |
| **Factory Method** | `ViewModelProvider.Factory`, `RecyclerView.Adapter.onCreateViewHolder`, `WorkerFactory`, `Fragment Factory` | [07](07-lifecycle-viewmodel-navigation.md) |
| **Static/Simple Factory** | `BitmapFactory`, `Calendar.getInstance()`, `Intent.createChooser` (⚠️ *not* GoF Factory Method) | [06](06-app-components-manifest-resources.md) |
| **Abstract Factory** | `XmlPullParserFactory`, `SSLSocketFactory`, `AppComponentFactory` | [12](12-networking-serialization-images.md) |
| **Builder** | `AlertDialog.Builder`, `NotificationCompat.Builder`, `OkHttpClient.Builder`, `Retrofit.Builder`, `WorkRequest.Builder`, `Room.databaseBuilder` | [12](12-networking-serialization-images.md) · [13](13-concurrency-and-background-work.md) |
| **Prototype** | `data class copy()`, `Intent(Intent)`, `Bundle.deepCopy` | [01](01-kotlin-language-deep-dive.md) |
| **Dependency Injection** | Hilt/Dagger generated graph, constructor injection | [10](10-dependency-injection.md) |
| **Adapter** | `InputStreamReader`, Retrofit `CallAdapter`, coroutine ↔ Rx bridges (⚠️ `RecyclerView.Adapter` is closer to Factory + data source) | [12](12-networking-serialization-images.md) |
| **Decorator** | `ContextWrapper`, `java.io` streams, **every Flow operator wrapping its upstream**, `DispatchedContinuation`, Kotlin `by` delegation, Media3 `CacheDataSource` & `ForwardingPlayer` | [03](03-coroutines-and-flow.md) · [28](28-media-exoplayer-mediaplayer-pipeline.md) |
| **Composite** | `View`/`ViewGroup`, `CoroutineContext`'s `CombinedContext`, the `Job` parent/child tree, `ConcatAdapter` | [08](08-view-system-and-recyclerview.md) · [03](03-coroutines-and-flow.md) |
| **Facade** | Retrofit, Glide/Coil, `*Compat` classes, `WorkManager`, `CameraX` over Camera2 | [21](21-library-ecosystem.md) |
| **Proxy** | **Retrofit's `java.lang.reflect.Proxy`**, AIDL `Stub`/`Proxy` over Binder, `by lazy`, `BinderProxy`, Media3 `MediaController` | [12](12-networking-serialization-images.md) · [19](19-platform-internals.md) · [28](28-media-exoplayer-mediaplayer-pipeline.md) |
| **Flyweight** | `Integer.valueOf` cache (−128..127), `Drawable.ConstantState`, resource sharing, string interning | [02](02-kotlin-stdlib-and-apis.md) |
| **Bridge** | `SupportSQLiteOpenHelper` (Room API ↔ SQLite/SQLCipher driver), Ktor client engines | [11](11-data-and-persistence.md) |
| **Chain of Responsibility** | **OkHttp `Interceptor` chain**, touch dispatch (`dispatchTouchEvent`), `NestedScrollConnection`, `CoroutineContext` lookup 🟡 | [12](12-networking-serialization-images.md) · [08](08-view-system-and-recyclerview.md) |
| **Observer** | `LiveData`, `Flow`/`StateFlow` 🟡, `LifecycleObserver`, `ContentObserver`, Room `InvalidationTracker`, Compose snapshot observation | [03](03-coroutines-and-flow.md) · [04](04-compose-internals-and-state.md) |
| **Strategy** | `CoroutineDispatcher`, `SharingStarted`, `RecyclerView.LayoutManager`, `Interpolator`, `DiskCacheStrategy`, `BackoffPolicy` | [03](03-coroutines-and-flow.md) · [08](08-view-system-and-recyclerview.md) |
| **State** | Sealed UI state, `Job`'s state machine, `WorkInfo.State`, `Lifecycle.State` | [09](09-architecture-and-modularization.md) |
| **Command** | `Runnable`/`Message`, `WorkRequest`, `PendingIntent`, a coroutine `Continuation` 🟡, serialized BLE GATT command queue | [13](13-concurrency-and-background-work.md) · [30](30-graphics-shaders-camera-and-connectivity.md) |
| **Template Method** | `Activity`/`Fragment` lifecycle callbacks, `RecyclerView.Adapter`, `CoroutineWorker.doWork`, Jenkins Shared Library `androidPipeline` | [06](06-app-components-manifest-resources.md) · [27](27-cicd-github-actions-jenkins-release.md) |
| **Iterator** | `Cursor`, `Sequence`, `Iterator`, `PagingSource` 🟡 | [02](02-kotlin-stdlib-and-apis.md) |
| **Mediator** | `TabLayoutMediator`, `CoordinatorLayout.Behavior`, `MotionLayout` | [08](08-view-system-and-recyclerview.md) |
| **Memento** | `onSaveInstanceState`/`Bundle`, `rememberSaveable` + `Saver`, `SavedStateHandle` | [07](07-lifecycle-viewmodel-navigation.md) |
| **Producer–Consumer** | `Channel`, `MessageQueue`, `ThreadPoolExecutor`'s work queue, `CoroutineScheduler` | [13](13-concurrency-and-background-work.md) |
| **Repository / UDF / MVI** | Google's recommended architecture | [09](09-architecture-and-modularization.md) |

> 🧠 **Interview gold:** most candidates can name a pattern. Few can map the *participants*.
> Practise saying: *"OkHttp's chain is Chain of Responsibility — the Handler is `Interceptor`,
> the request context is `Chain`, and `chain.proceed()` is the delegate-to-successor call.
> Application interceptors sit before the retry/redirect handler, which is why they run once
> per call and network interceptors run once per network request."*

---

## How to answer well

**Do:**
- Name the constraint first ("because the process can die…").
- Say what you'd **measure** and with **which tool** — this separates senior from mid.
- Give the trade-off, not just the recommendation.
- Say "it depends" *and then commit* to a default with a reason.
- Admit version uncertainty explicitly: "as of the 2026 releases, and I'd check the release notes."

**Don't:**
- Recite lifecycle callbacks without saying which are *guaranteed*.
- Claim a library is best without naming its cost.
- Say "use coroutines" as an answer to a threading question — say *which dispatcher and why*.
- Assert performance claims you've never measured.
- Describe `@Singleton` as global, `List` as immutable, or extensions as overridable.

> 🧠 **The single best signal you can give:** turn a trivia question into a constraint
> discussion. Asked "what's the difference between `apply` and `commit`?", the mid answer
> is "async vs sync". The senior answer adds: *"…and `apply` still blocks at lifecycle
> transitions through `QueuedWork`, which is a real ANR source — which is exactly the
> problem DataStore was built to remove."*

---

## ✅ Best practices checklist

- 🔴 Never block the main thread — enforce it with `StrictMode` in debug builds.
- 🔴 Assume process death on every screen; persist anything the user typed.
- 🔴 Never retain an `Activity`/`View`/themed `Context` beyond its lifecycle.
- 🔴 Measure performance only in **release** builds on **low-end** devices.
- 🔴 Keep `mapping.txt` for every shipped release.
- 🔴 Never ship secrets in the APK; never log PII or tokens.
- 🔴 Set an explicit `PendingIntent` mutability flag (`FLAG_IMMUTABLE` unless mutability is required) and declare `android:exported` explicitly.
- 🔴 Handle insets and predictive back — both are mandatory at `targetSdk 36`.
- 🟠 Prefer the AndroidX/platform solution unless a third-party library clearly wins.
- 🟠 Prefer fakes over mocks; test behaviour, not implementation.
- 🟠 Inject dispatchers, clocks, and randomness rather than calling them statically.
- 🟠 Expose immutable state (`StateFlow`), never a `MutableStateFlow`, from a state holder.
- 🟠 Use `collectAsStateWithLifecycle()` in Compose, not `collectAsState()`.
- 🟠 Use `implementation` by default; reach for `api` deliberately.
- 🟠 Commit Room schema JSON and write migration tests before shipping a schema change.
- 🟠 Add Baseline Profiles before optimising anything else about startup.
- 🟠 Gate releases on Vitals thresholds and roll out in stages with a kill switch.
- 🟠 Delete a feature flag once it has fully rolled out.
- 🟢 Re-derive answers from the five forces instead of memorising API trivia.

---

**Previous:** [← 25 · Best Practices & Design Process](25-best-practices-and-design-process.md) · **Index:** [README](README.md) · **Next:** [27 · CI/CD, GitHub Actions, Jenkins & Release Automation →](27-cicd-github-actions-jenkins-release.md)
