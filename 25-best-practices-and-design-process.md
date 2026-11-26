# 25 · Best Practices & Design Process

> Senior Android work is less about recalling APIs than about fixing constraints early, making trade-offs explicit and reviewable, and building a process that catches mistakes before users do. This chapter is the process layer over chapters 01–24: what to decide, in what order, and how to prove afterwards that the decision held.

**In this chapter:** [Precise definitions](#precise-definitions) · [Master checklist](#the-master-best-practices-checklist) · [Designing an app](#designing-an-app-from-scratch) · [Designing a feature](#designing-a-feature) · [Designing a library](#designing-a-library-or-sdk) · [ADRs](#architecture-decision-records) · [Code review](#code-review-for-android) · [Team conventions](#team-conventions) · [Quality gates & release](#quality-gates--release) · [Accessibility & localisation](#accessibility--localisation-as-process) · [Anti-patterns](#organisational-anti-patterns) · [30/60/90 plan](#the-306090-plan) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Building a production Android app without an engineering process is like constructing a 30-storey building by letting each floor's crew choose their own plumbing, wiring, and fire exits. Everything looks fast in week two—until you turn on the water and discover the pipes don't line up (`screen-first design`). A Staff-grade design process lays the foundation and structural load limits first (`Non-Functional Requirements` + `Walking Skeleton`), installs automated smoke detectors (`CI Lint` + `apiCheck` + `Macrobenchmark`), and opens the building one floor at a time (`Staged Rollout` + `Kill Switches`).

| If you are new to Android engineering process, start with this question | Jump to | Core rule to remember |
|---|---|---|
| *"What order should I design a new app or feature in?"* | [Designing an app](#designing-an-app-from-scratch) & [Designing a feature](#designing-a-feature) | Fix non-functional constraints and the data contract *before* drawing screens, then ship a 1-slice walking skeleton. |
| *"How do we stop repeating the same PR comments?"* | [The master best-practices checklist](#the-master-best-practices-checklist) | Promote rules from tribal memory → written checklist → CI blocking lint/test → compiler-enforced types. |
| *"Why can't we just roll back a bad Google Play release?"* | [Quality gates & release](#quality-gates--release) | Play rollouts can be **halted**, never reversed for already-updated users—pair every risky change with a remote kill switch and numeric halt criteria. |
| *"How do I level up systematically in my first 90 days?"* | [The 30/60/90 plan](#the-306090-plan) | Days 1–30 Measure baselines → Days 31–60 Systematize into CI gates → Days 61–90 Multiply across the team. |

---

## Precise definitions

Process words are used loosely and then argued about. These are the definitions this chapter uses.

| Term | Precise definition | What it is *not* |
|---|---|---|
| **Definition of ready** | The entry gate: the conditions a work item must satisfy *before* anyone starts it — problem stated, acceptance criteria written, non-functional constraints named, dependencies identified, design doc linked if the change is risky. | Not an estimate, and not "the ticket has a title". |
| **Definition of done** | The exit gate: the conditions a work item must satisfy before it counts as finished — merged, tested at the layer that can actually fail, accessibility and localisation checked, telemetry wired, rollout plan and kill switch decided. | Not "the PR is approved". Approval is one input to done, not done. |
| **Hard rule (🔴)** | A rule whose violation produces a defect class you will ship: data loss, a crash, a leak, a security hole, a broken ABI, or an unshippable release. Deviating requires a documented exception, not a preference. | Not "the way we like it". If a reasonable engineer can deviate without a bug appearing, it is not a hard rule. |
| **Judgement call (🟠)** | A default that is right most of the time and wrong in nameable circumstances. Deviating is allowed when the circumstance is stated in the PR or ADR. | Not a suggestion to ignore silently. The obligation is to say *why*. |
| **Design doc** | A pre-implementation document whose job is to make a decision reviewable while it is still cheap to change: problem, goals/non-goals, constraints, proposal, alternatives, risks. | Not a specification of the code you already wrote. A doc written after the branch exists is documentation, not design. |
| **ADR** (Architecture Decision Record) | A short, immutable record of one decision, its context, and its consequences. Superseded by a new ADR; never edited to say something different. | Not a design doc (which covers a whole feature) and not a wiki page (which is mutable and current). |
| **Walking skeleton** | The thinnest end-to-end slice that exercises every seam of the system — UI event → state holder → repository → network → database → telemetry → release build — with almost no feature content. | Not a prototype (throwaway) and not an MVP (a product scope decision). The skeleton is production code that stays. |
| **Feature flag** | A temporary switch that decouples deploy from release, with an owner and an expiry date. | Not configuration. A switch with no expiry date is either configuration or debt. |
| **Kill switch** | A permanent, deliberately tested remote control that disables one capability during an incident. | Not a feature flag. It has no expiry, and it is exercised in the release runbook rehearsal. |
| **Staged rollout** | Serving a new release to an increasing fraction of users, with numeric halt criteria agreed *before* the ramp starts. | Not a soak test. Time on a stage is worthless without a metric that can stop it. |
| **Halt criteria** | Numeric, pre-agreed thresholds that convert a rollout decision from a debate into a procedure. | Not "if it looks bad". A threshold decided while the graph is moving is decided by whoever argues hardest. |
| **Tech debt** | A deliberate or discovered shortfall between the current design and the design the current requirements deserve, with an estimated interest rate (how much it slows the next change). | Not "code I would have written differently". Debt without a cost estimate cannot be prioritised. |
| **Flaky test** | A test whose result varies without a change in the code under test. It is a defect in the test system with an owner and a deadline, not a nuisance. | Not "an environment problem". Flakiness that is tolerated silently removes CI's authority. |
| **Blameless post-mortem** | An incident write-up whose conclusions are all systemic: a missing gate, an unclear contract, an untested path. | Not a review of an individual's judgement. If the action item is "be more careful", the analysis stopped too early. |

---

## The master best-practices checklist

### 1 · In one line

A best-practices checklist is executable policy: every item names one specific failure, is verifiable by a person or a tool in seconds, and points at the chapter that explains why.

### 2 · The problem it solves

Before a written checklist, a team's standards live in whoever reviewed the last PR. Three failures follow. Review quality varies by reviewer and by time of day, so the same mistake ships on Friday that was blocked on Tuesday. Knowledge does not survive attrition — the engineer who remembered that `fallbackToDestructiveMigration()` deletes user data leaves, and the next migration ships without a `MigrationTestHelper` test. And incidents repeat: the same class of bug (a swallowed `CancellationException`, an unregistered receiver, a keep rule that hid an R8 break) recurs because nothing converted the post-mortem into a check.

### 3 · Why it was designed this way

The design constraint is **attention**, not knowledge. A reviewer has roughly the first twenty minutes of a review at full attention; everything after that is skimming. So the checklist is built to spend that attention on things only a human can judge, and to push everything mechanical into tooling.

Two tiers exist for the same reason. A flat list of 90 equally-weighted rules is read once and never again, because nothing in it signals where the risk is. Splitting into 🔴 *hard rule* (violation ships a defect) and 🟠 *judgement call* (default with nameable exceptions) makes the list survivable: a reviewer under time pressure can honestly check the 🔴 subset and note that they did.

### 4 · 🏗️ How it works internally

A checklist item has a lifecycle, and its value is decided by how far along that lifecycle it gets. An item that stays at stage 1 is a wish.

| Stage | Form | Enforcement | Cost of a violation |
|---|---|---|---|
| 1 · Tribal | "We don't do that here" | Memory of whoever reviews | Ships whenever that person is on holiday |
| 2 · Written | A row in this table | Human review | Ships when the review is rushed |
| 3 · Detected | Lint / detekt / a unit test / `apiCheck` | CI reports it | Ships if the check is advisory |
| 4 · Blocking | The same check with `abortOnError`/required status | CI refuses the merge | Cannot ship |
| 5 · Impossible | The API no longer allows it (type, `internal`, sealed, `explicitApi()`) | Compiler | Cannot be written |

The promotion path matters more than the list. Every rule that can be moved from stage 2 to stage 4 buys back reviewer attention permanently, which is why "turn the repeated review comment into a lint rule" is the single highest-leverage process habit in this chapter.

The mapping from rule class to mechanism is fairly mechanical:

- **Structural rules** (no `data class` in a public API, no UI→data dependency edge) → module boundaries, `internal`, `explicitApi()`, and `binary-compatibility-validator`.
- **Usage rules** (no `GlobalScope`, no `Handler()` no-arg constructor, no `runBlocking` on main) → lint/detekt rules, `StrictMode` in debug source sets.
- **Evidence rules** (migration tested, process-death tested, startup within budget) → tests and Macrobenchmark thresholds; nothing else can prove them.
- **Judgement rules** (is this the right scope? is this abstraction earning its keep?) → stay human forever. This is what the review time is *for*.

### 5 · Example

First, the shape of a checklist violation. Three 🔴 items are broken in eight lines, and all three are the kind that pass code review when the reviewer is scanning for feature correctness:

```kotlin
// ❌ Violates three hard rules at once.
class InboxViewModel(
    private val repository: NotificationRepository,
) : ViewModel() {

    // 🔴 Mutable state exposed: any caller can push a state the ViewModel never validated.
    val uiState = MutableStateFlow<InboxUiState>(InboxUiState.Loading)

    fun refresh() {
        // 🔴 Dispatcher hardcoded: a test cannot substitute the scheduler.
        viewModelScope.launch(Dispatchers.IO) {
            try {
                uiState.value = InboxUiState.Success(repository.refresh())
            } catch (e: Exception) {
                // 🔴 CancellationException is an Exception: cancellation is swallowed here,
                //    so the screen shows an error every time the user navigates away mid-refresh.
                uiState.value = InboxUiState.Error
            }
        }
    }
}
```

```kotlin
// ✅ Each fix corresponds to one checklist row below.
class InboxViewModel @Inject constructor(
    private val repository: NotificationRepository,
    @IoDispatcher private val io: CoroutineDispatcher,      // ch10 · injected, not resolved
) : ViewModel() {

    private val _uiState = MutableStateFlow<InboxUiState>(InboxUiState.Loading)
    val uiState: StateFlow<InboxUiState> = _uiState.asStateFlow()   // ch09 · read-only outward

    fun refresh() {
        viewModelScope.launch(io) {
            _uiState.value = try {
                InboxUiState.Success(repository.refresh())
            } catch (e: CancellationException) {
                throw e                                     // ch03 · rethrow before any broad catch
            } catch (e: IOException) {
                InboxUiState.Error
            }
        }
    }
}
```

The list below is deduplicated from every chapter's own checklist. Each item is one failure with one owner chapter.

#### Kotlin — [01 · Kotlin Language Deep Dive](01-kotlin-language-deep-dive.md)

| Rule | Item |
|---|---|
| 🔴 | Convert every Java platform type (`T!`) to an explicit `T` or `T?` in the first function that receives it, never deep in the call chain. |
| 🔴 | No `else ->` in a `when` over your own sealed hierarchy — it turns "you forgot a case" from a compile error into a silent production bug. |
| 🔴 | Never hold an `Activity`, `Fragment`, `View`, `Context`, or view binding in an `object`, `companion object`, or any process-lifetime singleton. |
| 🔴 | Public `const val` only for values that can never change; `const` is inlined into already-compiled consumers, so changing one breaks callers that never recompiled. |
| 🟠 | Model expected domain failures (404, offline, invalid input) as a sealed outcome — not as exceptions, and not as an untyped `Result<T>` the caller must re-inspect. |
| 🟠 | Prefer compile-time code generation (kotlinx.serialization, Moshi codegen, Room, Hilt) over anything reflective, on every Android surface. |

#### Coroutines & Flow — [03 · Coroutines and Flow](03-coroutines-and-flow.md)

| Rule | Item |
|---|---|
| 🔴 | Rethrow `CancellationException` before catching `Exception` or wrapping work in `runCatching`. |
| 🔴 | Make repository `suspend` APIs main-safe; move blocking work inside the implementation with an injected dispatcher. |
| 🔴 | Collect UI flows with `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()`, never a bare `lifecycleScope.launch { flow.collect { } }`. |
| 🔴 | Never call `runBlocking` from an Android callback, composable, ViewModel, repository, or Worker. |
| 🔴 | Bound channel and Flow buffering deliberately; `Channel.UNLIMITED` for a user, network, or sensor producer is an OOM with a delay fuse. |
| 🟠 | `SharingStarted.WhileSubscribed(5_000)` for UI state derived from a cold upstream; the 5 s window is what survives a rotation without a re-fetch. |

#### Jetpack Compose — [04 · Compose Internals and State](04-compose-internals-and-state.md) · [05 · Compose UI & Performance](05-compose-ui-performance-and-adaptive.md)

| Rule | Item |
|---|---|
| 🔴 | Treat every composable body as idempotent and side-effect-free; analytics, logging, navigation, and I/O belong in effects, callbacks, or the ViewModel. |
| 🔴 | Give every lazy item a stable, unique, process-death-surviving `key` — never `hashCode()`, never the index. |
| 🔴 | Pair every registration in a `DisposableEffect` with its inverse in `onDispose`. An empty `onDispose { }` is a bug, not a formality. |
| 🔴 | Read fast-changing state (scroll, drag, animation progress, back progress) in `Modifier.offset { }` or `graphicsLayer { }`, never in a composable body. |
| 🔴 | Replace every `onBackPressed()` override with `BackHandler` / `PredictiveBackHandler`; at `targetSdk` 36 the old path is silently dead. |
| 🟠 | Hoist state to the **lowest common ancestor** of its readers and writers — often a parent composable, not automatically the ViewModel. |

#### Architecture & modularisation — [09 · Architecture and Modularization](09-architecture-and-modularization.md)

| Rule | Item |
|---|---|
| 🔴 | Dependency direction is UI → domain → data. A UI module that imports a DAO has no boundary, only a convention. |
| 🔴 | Keep the module graph a DAG; a cycle is not a build problem to work around, it is a missing abstraction. |
| 🔴 | Expose one `UiState` per screen from one `StateFlow`; several independent `StateFlow`s diverge under concurrent updates and the divergence is only visible in production. |
| 🟠 | Feature modules publish a typed navigation key from `:feature:<name>:api`; the implementation lives in `:feature:<name>:impl` and `:app` never sees it. |
| 🟠 | Modularise for ownership, dependency direction, testability, and build time — in that order. Aesthetics is not a reason to split a module. |

#### Dependency injection — [10 · Dependency Injection](10-dependency-injection.md)

| Rule | Item |
|---|---|
| 🔴 | Constructor injection for every class you construct; member injection only for Android classes the framework creates. |
| 🔴 | Never bind an unqualified `String`, `Boolean`, `Int`, or `Long`. Bind a value class, `HttpUrl`, `Duration`, or add a `@Qualifier`. |
| 🔴 | Inject `CoroutineDispatcher` behind `@IoDispatcher`/`@DefaultDispatcher`, and inject `Clock`/`TimeSource` instead of calling `System.currentTimeMillis()` in business logic. |
| 🔴 | Scope for **identity**, not for speed: scope a binding when consumers must observe the same instance, and pick the shortest lifetime that satisfies that. |
| 🟠 | Prefer `@Binds` in an `interface` module over a pass-through `@Provides`; use `@Provides` only when construction needs executable code. |

#### Data & persistence — [11 · Data and Persistence](11-data-and-persistence.md)

| Rule | Item |
|---|---|
| 🔴 | Export Room schemas with `room.schemaLocation`, commit them, and test every migration with `MigrationTestHelper` from every shipped version. |
| 🔴 | `fallbackToDestructiveMigration()` is data loss. It is acceptable only for a cache the user cannot notice losing. |
| 🔴 | Return `Flow<List<T>>` from DAOs for anything the UI observes; a `suspend fun` query is a one-shot snapshot that will never update. |
| 🔴 | Keep exactly one active DataStore instance per file per process, and never mix single- and multi-process DataStore for the same file. |
| 🟠 | Make sync conflict resolution a product decision written in the design doc, not an implementation detail decided in the repository. |

#### Networking & serialisation — [12 · Networking, Serialization, Images](12-networking-serialization-images.md)

| Rule | Item |
|---|---|
| 🔴 | Set explicit `connectTimeout`, `readTimeout`, `writeTimeout`, **and** `callTimeout`; the first three do not bound a redirect-and-retry chain. |
| 🔴 | `HttpLoggingInterceptor.Level.BODY`, Chucker's real artifact, proxy trust, and debug certificates never reach a release build. |
| 🔴 | Make retried write requests idempotent with a server-supported idempotency key; retry without one duplicates orders. |
| 🔴 | Do not expose wire DTOs as domain or UI models; a field rename on the server should not be a UI change. |
| 🟠 | Certificate pinning only with backup pins, expiry monitoring, a kill switch, and a rehearsed rotation runbook. |

#### Background work — [13 · Concurrency and Background Work](13-concurrency-and-background-work.md)

| Rule | Item |
|---|---|
| 🔴 | Every `Worker` must be idempotent: it reruns after `Result.retry()`, after process death, and after reboot. |
| 🔴 | Pass identifiers through `Data`, never payloads — `Data.MAX_DATA_BYTES` is 10,240 serialized bytes and overflow throws at build time. |
| 🔴 | Use `enqueueUniqueWork`/`enqueueUniquePeriodicWork` with a stable name and a deliberately chosen `ExistingWorkPolicy`. |
| 🔴 | Call `startForeground()` as the first statement of `onStartCommand()` on every path; the 5 s budget is wall-clock from `startForegroundService()` and missing it is an uncatchable crash. |
| 🟠 | `Result.retry()` only for transient failures. Returning it for a 4xx burns the backoff schedule and the standby-bucket quota permanently. |

#### Performance — [14 · Performance and Memory](14-performance-and-memory.md)

| Rule | Item |
|---|---|
| 🔴 | Measure on release-like, non-debuggable builds on physical mid-range devices. Emulator and debug numbers are not evidence. |
| 🔴 | Ship a Baseline Profile **and verify it applied** with `ProfileVerifier` or `dumpsys package dexopt`; packaging is not the same as ART using it. |
| 🔴 | Budget frames against the panel's refresh period (16.6 / 11.1 / 8.3 ms), never a hard-coded 16 ms. |
| 🔴 | Call `reportFullyDrawn()` on the frame where real content appears — never earlier to improve a dashboard. |
| 🟠 | Guard every performance fix with a CI gate — a Macrobenchmark threshold, a size gate, or a leak assertion — or it regresses within two releases. |

#### Memory — [14 · Performance and Memory](14-performance-and-memory.md)

| Rule | Item |
|---|---|
| 🔴 | Mirror every `register`/`subscribe`/`addListener` with its removal, in the lifecycle callback that pairs with the registration. |
| 🔴 | Size every cache as a fraction of `ActivityManager.getMemoryClass()`, never as a fixed byte count. |
| 🔴 | Never call `System.gc()` in production, never use `SoftReference` as a cache, and never rely on `finalize()`. |
| 🔴 | `debugImplementation` LeakCanary, plus `LeakAssertions`/`DetectLeaksAfterTestSuccess` on core navigation tests so a leak fails CI instead of a dashboard. |
| 🟠 | Diff two heap dumps around a navigation loop before deciding whether growth is a leak or an unbounded cache. |

#### Security & privacy — [18 · Security and Privacy](18-security-and-privacy.md)

| Rule | Item |
|---|---|
| 🔴 | Default every component to `android:exported="false"`; export only with a documented caller and a permission story. |
| 🔴 | Validate every external `Intent`, deep link, file path, ZIP entry, and WebView URL at the trust boundary. |
| 🔴 | Keep secrets server-side: anything in the APK, `BuildConfig`, resources, or an `.so` is extractable. |
| 🔴 | Exclude tokens and secrets from Auto Backup / Data Extraction Rules, and audit `allowBackup` explicitly. |
| 🟠 | Use Play Integrity as a server-verified risk signal at decision points, never as a client-side gate on every launch. |

#### Authentication & identity — [23 · Authentication and Identity](23-authentication-and-identity.md)

| Rule | Item |
|---|---|
| 🔴 | Authorization Code + PKCE for every mobile OAuth flow; the app is a public client and must never ship a client secret. |
| 🔴 | Verify ID tokens on the server — signature, issuer, audience, expiry, nonce, key rotation. A decoded JWT is not a verified one. |
| 🔴 | Refresh tokens in an OkHttp `Authenticator` guarded by a single-flight `Mutex`, not in a normal interceptor. |
| 🔴 | On logout, revoke server-side **and** clear local tokens, cookies, WebView storage, WorkManager jobs, notifications, and caches. |
| 🟠 | Use `BiometricPrompt` with a Keystore `CryptoObject` when the operation must actually be protected; without the `CryptoObject` the prompt is UI. |

#### Testing — [17 · Testing](17-testing.md)

| Rule | Item |
|---|---|
| 🔴 | Classify tests by risk and size, not pyramid aesthetics; the question is "what can fail", not "what ratio looks right". |
| 🔴 | `runTest` with virtual time for coroutine tests; `Thread.sleep` as a synchronisation primitive is a flake generator. |
| 🔴 | Test every Room migration with `MigrationTestHelper`, and every process-death path by constructing the ViewModel from a populated `SavedStateHandle`. |
| 🔴 | Treat flaky tests as bugs with owners and expiry dates. |
| 🟠 | Prefer fakes over mocks at repository/service boundaries; mock only types you own. |

#### Build & Gradle — [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md)

| Rule | Item |
|---|---|
| 🔴 | Never commit signing keystores, `local.properties`, or Play credentials. |
| 🔴 | Centralise versions in `libs.versions.toml`; no dynamic versions (`1.+`, `latest.release`) in anything that ships. |
| 🔴 | Retain and upload every release's `mapping.txt`, keyed to `versionCode`; losing it makes that release permanently undecodable. |
| 🔴 | Validate a minified, release-like build before shipping — R8 breakage is invisible in debug. |
| 🟠 | Use included-build convention plugins for repeated policy, and the AGP Variant API rather than legacy variant mutation. |

#### Release & delivery — this chapter · [16](16-gradle-build-r8-delivery.md) · [20 · Firebase and Play Services](20-firebase-and-play-services.md)

| Rule | Item |
|---|---|
| 🔴 | Write halt criteria, on-call owner, and the hotfix path **before** the rollout starts; a Play rollout cannot be reversed, only halted and superseded. |
| 🔴 | Pair "halt rollout" with a server-side kill switch for every significant new code path. |
| 🔴 | Filter every dashboard by version code during a rollout; blended-version data will mislead you. |
| 🟠 | Set internal SLOs below Play's thresholds, because Vitals lags one to two days behind your own SDK-side signal. |
| 🟠 | Use in-app updates (flexible or immediate) deliberately; an immediate update flow is a blocking UX decision, not a technical default. |

#### Observability — [15 · Crash, ANR, Observability](15-crash-anr-and-observability.md)

| Rule | Item |
|---|---|
| 🔴 | Chain to the previously installed `UncaughtExceptionHandler`; capture, then delegate. Never swallow. |
| 🔴 | Never log PII, tokens, auth headers, full URLs with query parameters, or request/response bodies — `adb logcat` needs no root. |
| 🔴 | Redact before storing, not before uploading: anything in `filesDir` is already personal data on the device. |
| 🟠 | Put event variation in **parameters**, not event names; the 500-event-type budget is permanent and cannot be reclaimed. |
| 🟠 | Attach the active feature-flag identifiers to crash keys and traces — it is the only way to attribute a regression to a rollout cohort. |

#### Accessibility — [05 · Compose UI & Adaptive](05-compose-ui-performance-and-adaptive.md)

| Rule | Item |
|---|---|
| 🔴 | Every interactive node needs a 48 dp touch target and a `Role`; `testTag` is not accessibility. |
| 🔴 | Mark decorative images `contentDescription = null`, never `""`. |
| 🔴 | Give every custom gesture a `semantics { customActions }` entry, or it is unreachable for TalkBack and Switch Access. |
| 🔴 | Text contrast ≥ 4.5:1 for body text; ≥ 3:1 for large text and non-text UI elements. |
| 🟠 | Test at font scale 200%, in RTL, in dark theme, in split-screen, and on both gesture and 3-button navigation before calling a screen done. |

#### Localisation — [06 · App Components, Manifest, Resources](06-app-components-manifest-resources.md)

| Rule | Item |
|---|---|
| 🔴 | All user-visible strings in `strings.xml`; a literal in Kotlin is never sent to a translator and cannot be pseudolocale-tested. |
| 🔴 | Never concatenate localised strings — use positional formatting and `<plurals>`/ICU `MessageFormat`. |
| 🔴 | `start`/`end` everywhere, never `left`/`right`; the latter are not mirrored in RTL. |
| 🔴 | Provide default resources for every required string, layout, and drawable; qualifiers are alternatives, not replacements. |
| 🟠 | Run `en-XA` and `ar-XB` pseudolocale builds before handing strings to translation — they find truncation and RTL breakage for free. |

#### Library & API design — [24 · Library & API Design and Publishing](24-library-design-and-publishing.md)

| Rule | Item |
|---|---|
| 🔴 | Commit the `.api` baseline and gate every PR on `apiCheck`; a `-` line on a non-experimental symbol is a binary break. |
| 🔴 | Enable `explicitApi()` on every published module; undeclared visibility defaults to public and leaks surface you never intended to support. |
| 🔴 | Avoid public `data class` — `copy()` and `componentN()` become permanent ABI you cannot evolve. |
| 🔴 | Never republish the same version with different bytes. |
| 🟠 | Ship `consumerProguardFiles` for every reflection/JNI/serialisation pattern in the library rather than asking consumers to paste README rules. |

#### CI/CD & release automation — [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md)

| Rule | Item |
|---|---|
| 🔴 | Keep PR runners `cache-read-only: true`; only trusted post-merge `main` builds may push to the shared Gradle remote build cache. |
| 🔴 | Isolate signing keystores and Play service-account credentials inside protected release environments — never expose them to PR workflows. |
| 🟠 | Automate staged rollout circuit-breakers (crash rate, ANR rate, and version-filtered Vitals checks) alongside Fastlane / Gradle Play Publisher track promotion. |

#### Media playback & streaming — [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md)

| Rule | Item |
|---|---|
| 🔴 | Release every `ExoPlayer` **before** its `MediaSession` when playback ends; leaked hardware `MediaCodec` instances are a finite device-wide pool. |
| 🔴 | Host background audio/video in a `MediaSessionService` (`foregroundServiceType="mediaPlayback"`), and handle `AudioFocus` loss and ducking explicitly. |
| 🟠 | Use a single process-wide `SimpleCache` instance and a bounded player pool for vertical short-form video feeds — never instantiate one `ExoPlayer` per `LazyColumn` / `VerticalPager` item. |

#### Native C++, custom graphics & device hardware — [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) · [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md)

| Rule | Item |
|---|---|
| 🔴 | Compile and package every `.so` (including third-party prebuilts) with **16 KB ELF `LOAD` alignment** (`-Wl,-z,max-page-size=16384`), and verify with `llvm-objdump` / `zipalign` in CI. |
| 🔴 | Never cache a raw `JNIEnv*` across threads or hold a local `jobject` past the native call return; promote cross-call references with `NewGlobalRef` and pair with `DeleteGlobalRef`. |
| 🔴 | Always call `imageProxy.close()` in a `finally` / completion callback in CameraX `ImageAnalysis`, and serialise every BLE `BluetoothGatt` read/write/MTU operation through a command queue. |

### 6 · ⚠️ Caveats & gotchas

- **A checklist that only grows is being ignored.** Track the count. If nothing has ever been removed because it was promoted to a compiler error or a CI gate, the list is a museum.
- **🔴 inflation destroys the tier.** Once a third of the list is "hard", reviewers stop distinguishing and check none of it. Promote to 🔴 only when you can name the defect that ships.
- **Checklists do not catch design errors.** Every item here is local — this file, this PR. The wrong module boundary passes every one of them. That is what design docs and ADRs are for.
- **A per-PR checklist and a per-release checklist are different artefacts.** Mixing them produces a PR template nobody completes and a release gate that misses the release-only checks (minified build, pre-launch report, mapping upload).
- **Sourcing matters.** An item copied from a blog post without a failure attached becomes cargo cult within two hires. Every row above names the chapter that explains the mechanism.

### 7 · 🧠 Misconceptions

- **"More items means higher quality."** A 200-item list is read by nobody. Quality correlates with how many items reached stage 4 (blocking automation), not with list length.
- **"Automation replaces review."** Automation replaces the *mechanical* part of review. Its actual product is reviewer attention that can now be spent on scope, ownership, and failure modes.
- **"If it passed CI, it meets the standard."** CI checks only the items that reached stage 3+. Everything at stage 2 is still enforced by a human who may have been in a hurry.
- **"Hard rules are non-negotiable."** They are non-negotiable *silently*. A documented exception with a reason and a date is a correct use of a hard rule; an undocumented deviation is not.
- **"Best practices are universal."** Almost none are. Nearly every item above is conditioned on the platform's constraints — process death, frame deadlines, the 10 KB `Data` cap, R8. Move the code to a server and half the list evaporates.

### 8 · ✅❌ Pros & cons

| Dimension | With an enforced checklist | Without |
|---|---|---|
| Review time | ~40% shorter after mechanical items reach CI; reviewer reads design, not formatting | Every review re-derives the standard |
| Defect recurrence | Post-mortem → new gate closes the class | Same class recurs; each incident is treated as novel |
| CI wall time | +2–6 min pre-merge (lint, detekt, `apiCheck`, screenshot diff) | Faster CI, slower production |
| Build config complexity | Convention plugins and baselines to maintain; one more thing that breaks on AGP upgrades | Nothing to maintain, nothing enforced |
| Onboarding | New hire ships safely in week one by following the list | New hire ships a leak in week one and learns from the incident |
| Failure mode | List rots into ritual if nobody prunes it | Standards vary per reviewer and per day |
| Binary/runtime cost | Zero — every item is a build- or review-time construct | Zero |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Team ≥ 3 engineers, shipping to production | The full tiered list, with 🔴 items promoted to CI gates | Relying on the most experienced reviewer being available |
| Solo developer, pre-launch prototype | The 🔴 subset for data loss, security, and release only | A 90-item list you will not read |
| A rule you have explained in review 3+ times | Write a lint/detekt rule or a convention-plugin default | A fourth review comment |
| A rule that needs judgement (module boundary, abstraction) | Keep it human; add it to the design-review prompts instead | Trying to encode taste in a lint rule and getting false positives |
| A rule with no observable failure | Delete it | Keeping it "for consistency" |
| Onboarding an unfamiliar codebase | Read this list first, then the chapter each row links to | Reading the codebase top to bottom |

### 10 · 🔍 How to observe it

- **Is the list actually enforced?** `./gradlew lintRelease detekt apiCheck` — anything reported here is at stage 3; anything that fails the build is at stage 4.
- **What escaped?** Search your issue tracker for incidents in the last two quarters and map each to a row above. A row that has caught nothing and prevented nothing is a candidate for deletion; an incident that maps to no row is a missing item.
- **Is 🔴 inflated?** Count: `Select-String -Path 25-*.md -Pattern '^\| 🔴' | Measure-Object`. If 🔴 exceeds roughly two thirds of the list, the tiering has stopped carrying information.
- **Are suppressions growing?** `git log -S "@Suppress" --oneline` and the size of your detekt/lint baseline files over time. A baseline that only grows means the tool was neutralised rather than adopted.

### 11 · 📚 References

- [Android quality guidelines — the four pillars](https://developer.android.com/quality)
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality)
- [Architecture recommendations (strongly recommended / recommended / optional)](https://developer.android.com/topic/architecture/recommendations)
- Every chapter of this guide ends with its own `## ✅ Best practices checklist`; this section is the deduplicated union of those, and each row links to the chapter that explains the mechanism.
- Kotlin coding conventions (kotlinlang.org) and the Android Kotlin style guide for the formatting rules this list deliberately omits — those belong in ktlint/Spotless, not in review.

---

## Designing an app from scratch

### 1 · In one line

Fix the non-functional constraints and the data contract before anyone draws a screen, then prove the whole stack with one vertical slice before building breadth.

### 2 · The problem it solves

Screen-first design produces an architecture that is discovered rather than chosen. The recognisable sequence: eight screens exist and look right; then the API turns out to return an offset-paginated list that cannot be reconciled with an offline cache; then process death loses the half-filled form because nothing was ever put in `SavedStateHandle`; then someone asks what the startup budget is and the answer is 2.4 s on the device the users actually own. Each of those is cheap to decide in week one and expensive in month four, because by then the UI states have become promises that the backend, the storage layer, and the release process must satisfy.

### 3 · Why it was designed this way

Five platform forces decide Android architecture, and none of them is visible in a design mock: **process death** (your state is gone whenever the user backgrounds the app), **frame deadlines** (16.6 / 11.1 / 8.3 ms depending on the panel), **memory pressure** (`onTrimMemory`, the low-memory killer, per-app heap limits), **the sandbox** (permissions, scoped storage, exported components), and **fragmentation** (API level, OEM, form factor, locale).

Ordering the design around those forces is not bureaucracy; it is the only order in which the decisions are independent. Non-functional requirements constrain the domain model (offline requires stable IDs), the domain model constrains the module topology (what does `:core:data` own?), the topology constrains the navigation graph, and only then do screens have a shape that will not need to be re-derived.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TD
    A["Product framing: users, jobs, success metric"] --> B["Non-functional requirements"]
    B --> C["Domain model + backend contract"]
    C --> D["Architecture + module topology"]
    D --> E["Tech-stack decision record"]
    E --> F["Walking skeleton: one vertical slice"]
    F --> G["Instrumentation from day one"]
    G --> H["Release plan + staged rollout"]
    H -->|production evidence| B
```

Each step produces an artefact that the next step can be checked against — that is what makes the sequence a design process rather than a plan.

| Step | Decision it forces | Artefact | Gate that proves it happened |
|---|---|---|---|
| Product framing | Who, what job, which metric moves | One-page brief | The success metric is instrumented before launch |
| **Non-functional requirements** | `minSdk`, device tier, offline behaviour, cold-start and download-size budgets, privacy posture, accessibility scope, form factors, locale set | Budget table + test matrix | CI has a Macrobenchmark threshold and an APK/AAB size gate |
| Domain model + backend contract | Stable IDs, pagination style, error envelope, versioning, auth, cacheability | Contract doc + fixtures | Contract tests run against staging |
| Architecture + topology | Layer boundaries, module graph, navigation keys | Module graph + ADR | The graph is a DAG and CI fails on a new cycle |
| Tech stack | Every default below, with a reason | Decision record | Each row has a named alternative and a trigger to revisit |
| **Walking skeleton** | Nothing — it proves the seams | One vertical slice in `main` | One end-to-end test passes on a release build |
| Instrumentation | Event taxonomy, crash/ANR reporting, traces, flags | Dashboards | Crash reporting is live before the first internal build |
| Release plan | Tracks, ramp, halt criteria, kill switches, rollback | Runbook | The kill switch was toggled once in a rehearsal |

**Non-functional requirements, concretely.** These are the ones that change the architecture, not the ones that change a config value:

| Requirement | Decide | Architectural consequence if you get it wrong |
|---|---|---|
| `minSdk` / device tier | The 10th-percentile device, not the median | Everything measured on a flagship is a fiction; `java.time` needs desugaring below API 26 |
| Offline behaviour | Read-only cache, or offline writes with an outbox | Offline writes force conflict resolution, idempotency keys, and a sync worker into the domain model |
| Cold-start budget | A number in ms on the named device | Decides whether DI graph construction, SDK init, and first query may be on the startup path |
| Download size budget | A number in MB from `bundletool get-size total` | Decides dynamic feature modules, image formats, and how many SDKs you can afford |
| Privacy posture | What leaves the device, and what the Play Data safety form will say | Decides analytics taxonomy, crash-key redaction, and whether content may be logged at all |
| Accessibility scope | TalkBack + Switch Access + 200% font as a hard floor | Decides semantics work per component, not per release |
| Form factors | Phone / tablet / foldable / desktop windowing | Decides adaptive layout from the start; at `sw≥600dp` on API 36+ orientation locks are ignored anyway |
| Locale scope | Which locales, and whether any are RTL | Decides `start`/`end` discipline, string expansion allowance, and plural handling |

**Tech-stack decision record.** The value is in the last column: a default with no revisit trigger is a habit, not a decision.

| Choice | Default | Why | Revisit when |
|---|---|---|---|
| UI | Compose + Material 3 | State-driven; the platform's active investment | A large existing View codebase, or a rendering-custom surface |
| Architecture | UDF, state holder, repository | Matches Google's architecture recommendations and survives process death | Throwaway prototype |
| DI | Hilt (Dagger KSP) | Compile-time graph, Android component lifetimes built in | KMP shared code, or a graph small enough for manual wiring |
| Persistence | Room + DataStore | Relational queries as `Flow`; typed preferences | Pure cache (files), or KMP-shared storage |
| Networking | OkHttp + Retrofit | Mature, observable via `EventListener` | KMP shared networking → Ktor Client |
| Background | WorkManager | Guaranteed, constraint-aware, survives reboot | Active user-visible work → foreground service |
| Navigation | Nav3 for new Compose work | Typed keys; back stack as state | Fragment-based app, or migration cost exceeds benefit |
| Build | Convention plugins + `libs.versions.toml` | One place to change policy across N modules | Single-module sample |
| Testing | JUnit + Turbine + Compose + Macrobenchmark + screenshots | Layered by risk | — |

**The walking skeleton** is the step teams skip, and it is the one that pays. It proves, before there is anything to lose: that the dependency direction compiles; that the DTO→entity→domain mapping actually round-trips; that a Room migration path exists; that the release build survives R8; that a test can drive the whole slice; and that telemetry arrives in the dashboard. Every one of those is a week-long problem discovered in month three and an afternoon's problem discovered in week one.

### 5 · Example

The whole vertical slice for a travel app, four files, no features:

```kotlin
// :core:database — one table, one observed query.
@Entity(tableName = "trips")
data class TripEntity(
    @PrimaryKey val id: String,             // server-owned stable id: required for offline sync
    val title: String,
    val startDateEpochDay: Long,
)

@Dao
interface TripDao {
    @Query("SELECT * FROM trips ORDER BY startDateEpochDay")
    fun observeTrips(): Flow<List<TripEntity>>

    @Upsert
    suspend fun upsertAll(trips: List<TripEntity>)
}
```

```kotlin
// :core:data — the seam the skeleton exists to prove.
// Room is the single source of truth; the network only writes into it.
class OfflineFirstTripRepository @Inject constructor(
    private val dao: TripDao,
    private val network: TripNetworkDataSource,
    @IoDispatcher private val io: CoroutineDispatcher,
) : TripRepository {

    override fun observeTrips(): Flow<List<Trip>> =
        dao.observeTrips().map { entities -> entities.map(TripEntity::asDomain) }

    override suspend fun sync() = withContext(io) {
        dao.upsertAll(network.fetchTrips().map(NetworkTrip::asEntity))
    }
}
```

```kotlin
// :feature:trips:impl — state holder. Nothing here knows about Room or Retrofit.
@HiltViewModel
class TripListViewModel @Inject constructor(
    repository: TripRepository,
) : ViewModel() {

    val uiState: StateFlow<TripListUiState> =
        repository.observeTrips()
            .map<List<Trip>, TripListUiState>(TripListUiState::Success)
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5_000),  // survives rotation without re-collecting
                initialValue = TripListUiState.Loading,
            )
}
```

```kotlin
// :feature:trips:impl — the end-to-end test that must pass before screen two exists.
@Test
fun `network trips reach the ui state through room`() = runTest {
    val dao = FakeTripDao()
    val network = FakeTripNetworkDataSource(trips = listOf(networkTrip(id = "trip-1")))
    val repository = OfflineFirstTripRepository(dao, network, StandardTestDispatcher(testScheduler))
    val viewModel = TripListViewModel(repository)

    viewModel.uiState.test {
        assertEquals(TripListUiState.Loading, awaitItem())
        repository.sync()
        assertEquals(listOf("trip-1"), (awaitItem() as TripListUiState.Success).trips.map(Trip::id))
    }
}
```

That test is the skeleton's contract. It fails if the dependency direction is wrong, if the mapping loses a field, if the DAO query does not re-emit, or if `stateIn` is configured so the UI never sees the update.

### 6 · ⚠️ Caveats & gotchas

- **A budget with no CI gate is a wish.** "Cold start under 800 ms" that nobody measures on every release becomes 1.4 s within a quarter, one 30 ms library initialiser at a time.
- **The walking skeleton must go into `main`, not a branch.** A skeleton on a branch is a prototype; its whole value is that subsequent features are forced through the seams it established.
- **Deciding `minSdk` from the Play distribution dashboard is not the same as deciding it from *your* users.** Check your own install base; a global average has no bearing on a regional product.
- **"Offline" is at least three different requirements.** Read stale content, queue writes, and full offline authoring have wildly different costs. Pin down which one before the domain model is written — offline writes force idempotency keys and conflict resolution into the API contract.
- **Instrumentation added later cannot answer questions about the past.** Analytics and crash reporting must exist before the first internal build, because the interesting question after launch is always "was this happening before?".
- **The backend contract is the hardest dependency to change late.** If pagination, error envelopes, and ID stability are not agreed in week one, the mobile app absorbs the mismatch as permanent complexity.

### 7 · 🧠 Misconceptions

- **"Architecture is the module diagram."** The module diagram is an output. The architecture is the set of constraints — dependency direction, state ownership, threading policy, what is allowed to be a source of truth — that generated it.
- **"Start with the login screen."** Login is authentication, session storage, token refresh, error states, and often a third-party SDK. It is one of the *worst* first slices. Pick the thinnest read path instead.
- **"Design non-functional requirements later, once we know the product."** They are cheapest exactly when the product is undefined, because nothing has been built that assumes otherwise.
- **"A walking skeleton is a prototype."** A prototype is thrown away. The skeleton is production code with almost no features, and every later feature reuses its seams.
- **"We'll pick the architecture once we know the scale."** You will pick it implicitly on day two by where you put the first network call. The only choice is whether that decision is written down.

### 8 · ✅❌ Pros & cons

| Dimension | Constraints-first + walking skeleton | Screens-first |
|---|---|---|
| Time to first demo | Slower — often 1–2 weeks before there is much to show | Fast; several screens by week one |
| Time to first *shippable* slice | Faster; the shipping path already exists | Much slower; release, R8, and offline work all land at the end |
| Rework risk | Concentrated early, while it is cheap | Concentrated late, when screens encode the assumptions |
| Build/CI cost | Higher up front: module scaffolding, convention plugins, CI gates | Lower up front, then a large one-off migration |
| Runtime/binary cost | Neutral; modularisation can slightly increase method count and R8 time | Neutral |
| Failure mode | Over-engineering the skeleton into a framework nobody needed | Discovering in month four that the API cannot support offline |
| Stakeholder optics | Requires explaining why week one has no UI | Excellent, until the schedule slips at the end |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| New production app, team of any size | Full sequence: NFRs → contract → topology → skeleton | Screens first and architecture "when it settles" |
| Throwaway demo or spike with a deletion date | Single module, hardcoded data, no persistence | Module scaffolding for code that will be deleted |
| New feature inside a mature app | Skip framing and topology; reuse them. Still write NFRs and a thin slice | Re-running the whole app-design process per feature |
| Backend does not exist yet | Design the contract as fixtures and build against a fake data source | Blocking, or coupling to a shape that will change |
| Existing app, no written NFRs | Reverse-engineer them from Vitals and current budgets, then ratchet | Setting aspirational budgets nothing currently meets |
| Multiplatform is likely within a year | Decide the shared-code boundary now (`:shared:domain`), even if unused | Retrofitting a boundary through 40 modules later |

### 10 · 🔍 How to observe it

- **Module graph:** `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`, or a Gradle build scan, to see the real graph rather than the intended one.
- **Startup against budget:** a Macrobenchmark `StartupTimingMetric` run with `CompilationMode.Partial(BaselineProfileMode.Require)`, on the named device, in CI.
- **Download size against budget:** `bundletool get-size total` on the release AAB — the APK on disk is not what users download.
- **Process death:** background the app, then `adb shell am kill <package>` and return via Recents. Rotation does not test this, and swiping from Recents deletes the saved `Bundle` instead of exercising it.
- **Contract drift:** run the contract tests against staging on a schedule, not only in the feature branch that introduced them.

### 11 · 📚 References

- [Architecture recommendations](https://developer.android.com/topic/architecture/recommendations) — Google's own list, tiered "strongly recommended / recommended / optional".
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — the baseline this chapter's NFR table is calibrated against.
- [09 · Architecture and Modularization](09-architecture-and-modularization.md) · [11 · Data and Persistence](11-data-and-persistence.md) · [14 · Performance and Memory](14-performance-and-memory.md)
- Now in Android (`nowinandroid/`) is a working example of this topology: `:core:*`, `:feature:*`, and `build-logic/convention` with 16 convention plugins.
- The "walking skeleton" term is Alistair Cockburn's; the Android-specific value is that it forces process death, R8, and the release build into week one.

---

## Designing a feature

### 1 · In one line

A feature design doc converts ambiguity into decisions that can be reviewed and, later, falsified — while changing them still costs an afternoon.

### 2 · The problem it solves

Without a doc, the design happens in the pull request. That is the most expensive place for it: the author has already spent days, reviewers see implementation rather than intent, and the discussion collapses into naming and style because the structural questions ("should this be in the data layer at all?") are too costly to raise once the code exists. The second failure is invisibility of alternatives — nobody can tell whether the chosen approach beat two others or was simply the first one thought of. The third is that the constraints the feature must satisfy (offline, privacy, accessibility, rollout) surface during QA rather than during design, which is where "polish sprint" schedule slippage comes from.

### 3 · Why it was designed this way

A design doc's sections are not arbitrary; each exists to block one specific failure mode.

| Section | The failure it blocks |
|---|---|
| Problem (with evidence) | Solution-first design; building something nobody measured a need for |
| Goals / non-goals | Scope creep, and the reviewer who argues about something you deliberately excluded |
| Constraints | Discovering the platform's forces during QA |
| Proposed design | Hand-waving; naming the owned components makes ownership reviewable |
| Alternatives considered | Unfalsifiable proposals — a design with no rejected alternative cannot be evaluated |
| Data model / API changes | Contract mismatches found after the UI is built |
| Migration & rollout | Big-bang releases with no way back |
| Telemetry | Shipping a goal you cannot measure |
| Testing strategy | Tests designed after the code, which is how untestable designs happen |
| Risks / open questions | Vague worry instead of a work item with an owner and a date |

The document is a **control loop**: the doc is the model, review is the pre-merge sensor, staged rollout is the actuator, and crash/Vitals/support dashboards are the production sensors that feed back. Teams without these paths substitute memory and heroics.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    P[Problem + evidence] --> G[Goals / non-goals]
    G --> C[Constraints]
    C --> D[Proposed design]
    D --> A[Alternatives]
    A --> R[Risks + owners + dates]
    R --> V[Review]
    V --> S[Shippable increments behind a flag]
    S --> T[Tests + telemetry + staged rollout]
    T -->|evidence| P
```

**Reviewing the doc, not the prose.** A design review has a different failure mode from a code review: it converges too early. Useful discipline:

| Do | Avoid |
|---|---|
| Review the problem statement before the solution | Debating class names in the first ten minutes |
| Ask which alternative was closest, and why it lost | Treating the proposal as inevitable |
| Separate blockers from preferences explicitly | "I don't love this" with no consequence attached |
| Convert every risk into an owner and a date | Recording "we should watch out for X" |
| Invite backend, QA, accessibility, security, and release | An Android-only review of a cross-functional change |
| Promote durable decisions into an ADR afterwards | Relitigating the same decision next quarter |

**Template.** Copy this; the headings are `####` because they are the body of an example, not topics of this chapter.

````markdown
# Feature design: <feature name>

#### Problem
<What user, business, or technical problem is this? Include evidence: a metric, a
support volume, an incident, a Vitals cluster. "Users have asked for it" is not evidence.>

#### Goals
- <Measurable goal, with the number and the instrument that will read it>

#### Non-goals
- <Explicitly out of scope, so reviewers do not argue about it>

#### Constraints
- Users/devices: <minSdk, device tier, form factors>
- Offline/latency: <what must work with no network; what the budget is>
- Privacy/security: <what data, what classification, what must never be logged>
- Accessibility/localisation: <TalkBack, focus order, touch targets, locales, RTL>
- Deadline/dependencies: <who else must ship first>

#### Proposed design
##### User experience
<Entry points, states: loading, empty, error, offline, permission-denied.>
##### Architecture
<Modules, screens, state holders, repositories, workers, navigation keys.>
##### Data model
```kotlin
// Entities and domain types
```
##### API changes
```http
GET /v2/example?cursor=<cursor>&limit=50
```
##### Migration/rollout
<Flag name, staged ramp, kill switch, schema migration, backward compatibility.>
##### Telemetry
<Events, parameters, traces, redaction, and which goal each one measures.>
##### Testing strategy
<Unit, integration, UI, screenshot, accessibility, process death, R8-minified.>

#### Alternatives considered
| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|

#### Risks and open questions
| Item | Owner | Date | Exit criteria |
|---|---|---|---|
````

### 5 · Example

A filled-in doc for a realistic feature. The point of the example is the *specificity*: every section contains a number, a name, or a decision that could turn out to be wrong.

---

#### Feature design: offline-capable notifications inbox

##### Problem

18% of inbox sessions end on an error screen; 60% of those are network errors (source: `inbox_error` events, last 28 days, all versions). Users on poor connectivity cannot read notifications they have already received, which loses re-engagement from a surface whose entire purpose is re-engagement.

##### Goals

- Render the last 50 notifications from cache within 200 ms of screen entry, on any connectivity, measured with a `Trace` section reported to Firebase Performance.
- Mark-as-read is optimistic locally and reconciled on next connectivity, with zero lost read-marks after process death.
- Notification storage stays under 2 MB on disk (measured by table size after the 50-item cap).

##### Non-goals

- Real-time delivery while the app is not running — that is FCM's job and is out of scope.
- Media attachments in notification bodies — deferred; the schema leaves room but the UI does not render them.

##### Constraints

- **Users/devices:** `minSdk` 26; phone and 7-inch tablet.
- **Offline/latency:** must render from cache with no network; sync resumes when connectivity returns.
- **Privacy/security:** bodies may contain PII. Never logged, never in a crash key, excluded from Auto Backup.
- **Accessibility:** unread state must be announced, not only shown as a colour dot; the mark-read action must be reachable without a swipe gesture.
- **Deadline:** flag-gated; must be mergeable before the Q3 freeze even if the flag stays off.

##### Proposed design — user experience

Entry renders a `LazyColumn` from cache immediately; a thin indeterminate progress line signals background sync. Sync failure shows a non-blocking snackbar with retry; it never replaces the cached list. Empty state (no cache, no network) is a full-screen illustration with a retry action. Swipe-to-dismiss marks read optimistically with a 3-second undo snackbar; the same action is available from the row's overflow menu so it is reachable by Switch Access.

##### Proposed design — architecture

`:feature:inbox:impl` depends on `:feature:inbox:api` (typed navigation key only) and `:core:notifications`. `InboxViewModel` exposes `StateFlow<InboxUiState>`, a sealed interface with `Loading`, `Success(items, syncing)`, and `Error`. `NotificationRepository` in `:core:notifications` owns `NotificationDao` (Room, source of truth) and `NotificationRemoteDataSource` (Retrofit). `NotificationSyncWorker` is enqueued with `enqueueUniqueWork(name = "notification-sync", ExistingWorkPolicy.KEEP)` under a `NetworkType.CONNECTED` constraint.

##### Proposed design — data model

```kotlin
@Entity(tableName = "notifications")
data class NotificationEntity(
    @PrimaryKey val id: String,           // server id: read-marks must survive a re-sync
    val title: String,
    val body: String,
    val receivedAtEpochMs: Long,
    val isRead: Boolean,
    val readPendingSync: Boolean,         // the outbox bit: set optimistically, cleared on PATCH success
    val type: NotificationType,
)
```

##### Proposed design — API changes

```http
GET /v2/notifications?cursor=<cursor>&limit=50
200 OK
{ "items": [ { "id": "...", "title": "...", "body": "...", "receivedAt": "...", "read": false } ],
  "nextCursor": "..." }

PATCH /v2/notifications/read
Idempotency-Key: <uuid>
{ "ids": ["..."] }
```

Cursor pagination (not offset) because offset pagination and an offline cache disagree whenever the server list changes between pages. The idempotency key exists because `NotificationSyncWorker` may retry after process death.

##### Proposed design — migration and rollout

Room schema 7 → 8 adds the `notifications` table; covered by a `MigrationTestHelper` test from version 7. Flag `notifications_inbox_v2` gates the new screen; the old inbox stays until the flag is at 100% for two weeks. Kill switch: `notifications_inbox_v2` off restores the old screen without a release.

##### Proposed design — telemetry

`inbox_opened { source, offline: Boolean, cache_hit: Boolean }` and `inbox_render_ms` (trace) measure goal 1. `notification_read { type, pending_sync: Boolean }` measures goal 2. No title or body is ever attached to any event or crash key.

##### Proposed design — testing strategy

Repository unit tests with a fake DAO and fake remote covering pagination, deduplication, optimistic read-mark, and read-mark surviving a failed sync. `NotificationSyncWorker` via `TestListenableWorkerBuilder`. Migration 7→8 via `MigrationTestHelper`. Compose tests for loading, success, empty, error. Screenshot tests for read/unread and 200% font scale. One minified release-build smoke test because the DTOs are serialised.

##### Alternatives considered

| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| Paging 3 | Handles large lists, prefetch built in | Page boundaries conflict with optimistic local mutation; the outbox bit would live outside the paged source | We cap at 50 items, so a plain `Flow<List<…>>` query is sufficient and far easier to test |
| In-memory cache only | Trivial; no migration | Lost on process death, which contradicts goal 1 | Directly violates the offline goal |
| Server-rendered inbox in a WebView | No client data model at all | No offline, no TalkBack control, no optimistic read | Fails the offline and accessibility constraints |

##### Risks and open questions

| Item | Owner | Date | Exit criteria |
|---|---|---|---|
| Encryption at rest for bodies on API 26–27 | Platform | Week 3 | Written decision: Tink-wrapped field encryption, or reduce stored fields to title only |
| Cursor contract stability | Backend lead | Week 1 | Contract test green against staging, including an item inserted mid-pagination |
| Body length variance breaks the row layout | Design | Week 2 | Approved truncation rule verified in the `en-XA` pseudolocale |

#### Worked End-to-End Feature Design Walkthrough: How a Staff Engineer Derives This Step by Step

If you have never written a feature design doc from scratch, trace how each stage above forces concrete code decisions before a single composable is written:

| Stage | Question You Ask | Concrete Decision Made for Notifications Inbox | Platform Bug Prevented Before Coding |
|---:|---|---|---|
| **1 · Problem & Metric** | *What measured user pain are we fixing, and what telemetry proves we fixed it?* | Fix `18%` inbox error sessions → target `< 200 ms` p50 render from cache (`inbox_render_ms` trace) and `0` lost read-marks across kills (`notification_read` event). | Prevents shipping a "redesign" with no baseline or way to tell if offline mode actually helped. |
| **2 · Five-Forces Check** | *How do process death, 8.3 ms frames, memory, sandbox/PII, and fragmentation attack this screen?* | **Process death:** Room outbox bit (`readPendingSync`). **Frames:** stable `id` keys in `LazyColumn`. **Memory:** cap table at `50` rows (`< 2 MB`). **Privacy:** strip PII bodies from logs/crash keys & Auto Backup. **A11y/RTL:** overflow menu alternative to swipe + `en-XA`/`ar-XB` check. | Catches the 5 classic QA-week surprises (lost swipe state on kill, TalkBack-inaccessible swipe-only action, leaked PII in Crashlytics). |
| **3 · Data & Wire Contract** | *What is the single source of truth, and how do retries stay idempotent?* | Room `NotificationEntity` is sole source of truth; backend switches from offset to **cursor pagination** + `PATCH /v2/notifications/read` carrying a persistent UUID `Idempotency-Key`. | Eliminates duplicate/skipped rows when new notifications arrive mid-scroll and makes background worker retries idempotent. |
| **4 · UDF State & Events** | *Who owns screen state, and how do modules stay decoupled?* | `:feature:inbox:api` exports `@Serializable data object InboxRoute : NavKey`; `:feature:inbox:impl` `InboxViewModel` exposes one `StateFlow<InboxUiState>` (`WhileSubscribed(5_000)`); `NotificationSyncWorker` runs via `enqueueUniqueWork(..., KEEP)` on `CONNECTED` network. | Prevents split-brain UI booleans (`isLoading` + `isError` both true), survives rotation without re-querying, and keeps `:app` decoupled from implementation classes. |
| **5 · Failure & Kill Matrix** | *What happens when the network drops or `lmkd` sends `SIGKILL` mid-action?* | User swipes "Mark read" offline → DAO sets `isRead = true, readPendingSync = true` in `< 5 ms` (UI updates immediately via Room `Flow`) → `am kill` kills process → on reconnect/relaunch, `NotificationSyncWorker` reads `WHERE readPendingSync = 1`, sends `PATCH`, and clears the bit. | Guarantees optimistic UI never snaps back to "unread" and never loses user intent across process death. |
| **6 · Risk-Proportional Tests** | *What minimal test set falsifies our riskiest seams?* | Fake-DAO + Fake-Remote unit test for optimistic sync failure recovery; `MigrationTestHelper` (`v7 → v8`); `TestListenableWorkerBuilder`; Compose test asserting custom accessibility action; R8 minified smoke test on DTO serialisers. | Exercises SQL migration, coroutine scheduling, accessibility semantics, and R8 keep rules in minutes rather than manual QA. |
| **7 · Rollout & Kill Switch** | *How do we ship safely when Google Play has no rollback?* | Gate UI behind remote flag `notifications_inbox_v2`; rehearse toggling the flag off in staging; ramp `Internal → Closed → 1% (24 h) → 5% → 25% → 100%` watching version-filtered crash/ANR SLOs and `inbox_render_ms`. | Lets on-call revert to the v1 inbox in 60 seconds without a Play hotfix if a device-specific regression appears at 1%. |

---

### 6 · ⚠️ Caveats & gotchas

- **A doc written after the branch exists is documentation, not design.** It is still useful, but it cannot change the outcome — do not confuse the two in a process discussion.
- **"Alternatives considered" with one straw man is worse than none.** It signals rigour that was not applied, and reviewers stop reading the section entirely.
- **Goals without an instrument cannot be evaluated.** "Feels faster" has no exit condition; "p50 render under 200 ms measured by `inbox_render_ms`" does.
- **Design docs decay.** Once the feature ships, the doc records what was decided *then*. Promote the parts that will constrain future work into an ADR and let the rest go stale honestly.
- **Requiring a doc for every change kills throughput.** Gate it on risk: cross-team, schema-changing, security-relevant, or hard-to-reverse. A reversible one-screen change does not need one.
- **The reviewer set is part of the design.** A doc reviewed only by Android engineers will miss the API contract problem, the retention-policy problem, and the accessibility problem — the three that cost the most later.

### 7 · 🧠 Misconceptions

- **"The doc is for the reviewers."** Most of its value is extracted by the author while writing it: the constraints section is where you find out the API cannot do what the UI promised.
- **"Design docs slow teams down."** They move cost from the expensive end (rework after the code exists) to the cheap end. What actually slows teams down is a doc required for changes that carry no risk.
- **"A template guarantees a good doc."** The template only guarantees the *questions* are asked. A doc that fills every heading with generalities passes the template and fails the purpose.
- **"Non-goals are padding."** Non-goals are the highest-leverage section per line. They pre-empt the review's most expensive tangents.
- **"Telemetry is a launch task."** If the goal is numeric, the instrument is part of the design. Retrofitted analytics cannot answer questions about the release that already happened.

### 8 · ✅❌ Pros & cons

| Dimension | With a design doc | Without |
|---|---|---|
| Author time | 2–6 hours before implementation | Zero up front |
| Rework | Cheap: change a paragraph | Expensive: change a branch, re-review, re-test |
| Review quality | Structural questions are raised while they are still answerable | Review is scoped to the diff, so structure is out of scope |
| Cross-functional risk | Surfaced during design | Surfaced in QA or production |
| Onboarding value | A new engineer reads why, not just what | The code is the only record and it records no alternatives |
| Failure mode | Doc theatre — writing them for changes that carry no risk | Design decided by whoever typed first |
| Runtime cost | None | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Schema change, new API contract, cross-team dependency | Full doc, cross-functional review | A PR description |
| Security-, privacy-, or payments-relevant change | Full doc plus a named security reviewer | Relying on the standard review rota |
| Hard-to-reverse change (data migration, public API) | Full doc plus an ADR for the durable part | A doc alone, which will go stale |
| Single-screen, flag-gated, reversible change | A structured PR description with the same headings | A document nobody will read |
| Bug fix with a known root cause | A test that fails before the fix | Any document at all |
| The team disagrees and the discussion is looping | Write the alternatives table; the disagreement is usually about an unstated constraint | Another meeting |

### 10 · 🔍 How to observe it

- **Did the doc change the design?** Check the doc's revision history for edits between "posted for review" and "implementation started". A doc with no edits was either perfect or not read.
- **Did the risks get closed?** Every row in the risks table should end as a linked, closed ticket. Open rows at launch are the shape of the next incident.
- **Did the telemetry ship?** Query the event names from the doc in your analytics console after the first canary. Missing events mean the goal is unmeasurable.
- **Traceability:** `git log --grep "design doc"` or a required "Design doc" field in the PR template makes the link auditable rather than cultural.

### 11 · 📚 References

- [Architecture recommendations](https://developer.android.com/topic/architecture/recommendations) — the layer and state-ownership defaults a feature design should be checked against.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — the constraints section's minimum bar.
- [09 · Architecture and Modularization](09-architecture-and-modularization.md) · [11 · Data and Persistence](11-data-and-persistence.md) · [17 · Testing](17-testing.md) · [15 · Crash, ANR, Observability](15-crash-anr-and-observability.md)
- Backpack's component standards (`backpack-android/.github/copilot-instructions.md`) are a good example of design constraints written as *requirements* per area — accessibility, API design, tokens and strings, testing, documentation.

---

## Designing a library or SDK

### 1 · In one line

Design the consumer's call site before the implementation, treat every public symbol as a permanent commitment, and decide the support model before the first release rather than after the first bug report.

### 2 · The problem it solves

An app's mistakes are correctable in the next release; a library's are not. Once a symbol is published to Maven Central it is immutable and someone has compiled against it, so the cost of a wrong signature is paid by every consumer, forever, in every version you ship afterwards. The failure modes are specific and repeat across ecosystems: a `data class` in the public API whose `copy()` signature becomes ABI; a public constructor that prevents you ever adding a parameter; a third-party type in a return position that pins consumers to your dependency's version; a reflective code path with no `consumerProguardFiles` rule, which works in every debug build and crashes in every consumer's release build.

### 3 · Why it was designed this way

The staged lifecycle — sample → API review → alpha → beta → stable → deprecated → removed — exists because the cost of changing an API rises by roughly an order of magnitude at each stage. Alpha changes cost a changelog line. Beta changes cost consumer migrations. Stable changes cost a major version and a migration guide for everyone.

Sample-driven design (write the README call site before the class exists) inverts the usual pressure. Implementation-first design leaks internal structure into signatures: the API ends up shaped like the code that produces it rather than like the problem the consumer has. Writing the call site first makes the consumer's ergonomics the constraint and the implementation the free variable — which is the correct direction, because you can refactor internals forever and cannot refactor signatures at all.

### 4 · 🏗️ How it works internally

```mermaid
stateDiagram-v2
    [*] --> Sample: README call site
    Sample --> APIReview: .api diff + KDoc + Java call site
    APIReview --> Alpha: opt-in marker
    Alpha --> Beta: no casual renames
    Beta --> Stable: support + deprecation policy active
    Stable --> Deprecated: @Deprecated(ReplaceWith)
    Deprecated --> Removed: next major only
```

| Stage | Gate that must pass to leave it | What breaking a consumer costs here |
|---|---|---|
| Audience | Named: Kotlin-only, Java interop required, internal, partner, or public | — |
| Contract | Binary, source, and *behavioural* compatibility promises written down | — |
| Sample | A five-line README usage that a stranger can copy | Nothing yet |
| API review | `.api` diff read line by line; KDoc on every public symbol; the Java call site tried; R8 rules present | Nothing yet |
| Alpha | `@RequiresOptIn` marker; changelog; real feedback from ≥1 external consumer | A changelog line |
| Beta | Renames stop; only additive change and documented breaks | A migration note |
| Stable | Deprecation policy and support window published | A major version |
| Deprecated | `@Deprecated(ReplaceWith(...))` plus a migration guide, for at least one minor cycle | — |
| Removed | Major version only | — |

**What "binary compatible" actually constrains.** `binary-compatibility-validator` writes a `.api` file that is the ABI in text form; a `-` line on a non-experimental symbol is a break. The non-obvious members that become ABI in Kotlin: every `data class`'s `copy()` and `componentN()`; every default-argument function's synthetic `$default` bridge; every `const val` (inlined into consumers that will never recompile); every public property's getter/setter names; and every interface method (adding one breaks existing implementers unless it has a default body compiled with the right JVM default mode).

**The three compatibility axes, which are frequently confused:**

| Axis | Question | Broken by | Detected by |
|---|---|---|---|
| Source | Does consumer code still compile? | Renames, added required parameters | Consumer build |
| Binary (ABI) | Does already-compiled consumer code still link? | Signature changes, removed members, `const val` changes | `apiCheck` |
| Behavioural | Does it still *do* the same thing? | Threading changes, nullability, error semantics, ordering | Your tests and the consumer's incident |

Behavioural compatibility is the one with no tool. It is why the KDoc obligation for a published API is specifically: nullability, threading and dispatcher, cancellation behaviour, and which exceptions escape.

### 5 · Example

Step 1 is the README, written before any class exists:

```kotlin
// README.md — the call site is the design. If this is awkward, the API is wrong.
val analytics = DeviceAnalytics.create(context.applicationContext)
analytics.record(DeviceEvent.ScreenView(name = "ProductDetail"))
```

Step 2 is the smallest API that makes that call site work, and no more:

```kotlin
// explicitApi() is on, so every visibility is deliberate and reviewable in the .api diff.
public interface DeviceAnalytics {

    /**
     * Records [event]. Safe to call from any thread; the call returns immediately and
     * the write is performed on the library's own dispatcher. Never throws.
     */
    public fun record(event: DeviceEvent)

    public companion object {
        /** [context] must be an application context; a retained Activity context is a leak. */
        public fun create(context: Context): DeviceAnalytics = RealDeviceAnalytics(context)
    }
}

// Not a data class: copy() and componentN() would become permanent ABI for zero benefit.
public sealed interface DeviceEvent {
    public class ScreenView(public val name: String) : DeviceEvent
    public class Action(public val name: String, public val target: String) : DeviceEvent
}
```

Three deliberate choices are visible: the KDoc states threading and failure behaviour (behavioural contract), `DeviceEvent` avoids `data class` (ABI), and `create` takes a `Context` documented as an application context rather than storing whatever it is given.

Step 3 — the deprecation, done properly, when the design turns out to be wrong later:

```kotlin
@Deprecated(
    message = "Screen names are now typed; string names cannot be validated at compile time.",
    replaceWith = ReplaceWith("DeviceEvent.ScreenView(Screen.ProductDetail)"),
    level = DeprecationLevel.WARNING,   // WARNING for one minor cycle, then ERROR, then removal
)
public class ScreenView(public val name: String) : DeviceEvent
```

The `WARNING → ERROR → removed` ladder over at least one minor cycle is what makes a deprecation a migration rather than a break. Jumping straight to removal in a minor version is the single most common library-versioning error.

> 🟡 *Java consumers reach an interface companion function as `DeviceAnalytics.Companion.create(...)`. If Java ergonomics are part of the audience decision, verify the generated shape against the Kotlin/Java interop guide before committing to it — this is exactly what the "try the Java call site" gate in the API review is for.*

### 6 · ⚠️ Caveats & gotchas

- **`implementation` vs `api` is a consumer-visible decision.** Any type that appears in a public signature must come from an `api` dependency, or consumers get a "cannot access class" error at their compile time, not yours.
- **Consumer R8 rules are your responsibility.** If the library reflects, uses JNI, or deserialises, ship `consumerProguardFiles`. A README section saying "add these rules" guarantees a percentage of consumers crash in release.
- **`flatDir` is not publishing validation.** It skips Gradle module metadata entirely, so it hides exactly the transitive-dependency problems you need to catch. Validate with `publishToMavenLocal()` and a genuinely separate consumer project.
- **Maven Central coordinates are immutable.** There is no unpublish. The recovery path for a bad release is a new patch version plus an announcement, so the pre-publication gate is the only gate that exists.
- **A `const val` change is silent.** Consumers that inlined the old literal keep the old value until they recompile, so the bug appears only in some consumers and only sometimes.
- **Experimental markers are only as good as their enforcement.** `@RequiresOptIn` on a symbol that also appears in a stable signature leaks the experimental type into the stable surface.

### 7 · 🧠 Misconceptions

- **"It compiles, so the API is stable."** Compilation proves source compatibility for *your* code. ABI stability is proven by `apiCheck` against a committed baseline; behavioural stability is proven by tests and documentation.
- **"Semantic versioning protects consumers."** SemVer communicates a promise; it enforces nothing. Without an ABI gate in CI, a minor version can and will contain a binary break.
- **"Internal libraries don't need this."** An internal library with 20 consuming modules has the same migration cost as a public one; it just bills the cost to your own team's calendar.
- **"Deprecation means it still works."** It means it still *links*. A deprecation with no `ReplaceWith` and no migration guide is a removal with a delay.
- **"More configuration options make a library more useful."** Every option is a supported combination you must test and cannot remove. A builder with twelve setters has more states than your test matrix.

### 8 · ✅❌ Pros & cons

| Dimension | Staged, sample-driven library design | Ship-and-iterate |
|---|---|---|
| Time to first release | Slower: API review, `.api` baseline, Dokka, POM, signing | Fast |
| Cost of a design error | Bounded — alpha/beta absorb it | Unbounded — paid by every consumer forever |
| CI cost | `apiCheck`, minified consumer smoke, screenshot baselines: minutes per PR | Minimal |
| Consumer trust | High; breaking changes are announced and migratable | Erodes after the first silent break |
| Maintenance | Higher: a support window and a deprecation ladder to honour | Lower until consumers pin an old version and stop upgrading |
| Binary cost for consumers | Controlled: narrow keep rules, light transitive graph | Uncontrolled; `-keep class ** { *; }` in consumer rules blocks their shrinking |
| Failure mode | Over-staging: an API stuck in alpha for two years | A stable API that breaks in a patch release |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Public artefact on Maven Central | Full lifecycle, `explicitApi()`, `apiCheck`, Dokka, consumer rules, deprecation policy | Publishing from a laptop with no ABI baseline |
| Internal shared module, one repo | `explicitApi()` and `apiCheck`; skip publishing ceremony | Treating it as app code, which is how a 20-module refactor starts |
| Partner SDK with a contract | Everything public requires, plus a support window and a security contact | Public-library process with no named support model |
| Prototype library for one consumer | Keep it `internal`, in the same repo, unpublished | Publishing 0.0.x versions that someone will depend on |
| Wrapping a third-party dependency | Expose your own types only; keep the dependency `implementation` | Re-exporting the third-party type and inheriting its versioning |
| The API needs a breaking change post-1.0 | Add the new API, deprecate the old with `ReplaceWith`, remove at the next major | Changing the existing signature and bumping the minor version |

### 10 · 🔍 How to observe it

- **ABI:** `./gradlew apiCheck` locally and as a required check; read the `.api` diff in the PR the same way you read code.
- **What consumers actually receive:** `./gradlew :library:dependencies --configuration releaseApiElements` shows the compile classpath your consumers inherit — this is where an `api`→`implementation` mistake becomes visible.
- **Release-build reality:** build a separate consumer project against `publishToMavenLocal()` with `isMinifyEnabled = true` and exercise every reflective path.
- **Published artefact:** after publication, resolve it from `mavenCentral()` in a fresh project with no `mavenLocal()`, and confirm the sources and Dokka jars are navigable in the IDE.
- **Surface growth:** track the line count of the `.api` file per release. Monotonic growth with no removals means nothing is ever being retired.

### 11 · 📚 References

- [24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md) — the full publishing pipeline, POM requirements, and signing.
- [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) — consumer keep rules and minification.
- [21 · The Library Ecosystem](21-library-ecosystem.md) — how consumers evaluate a dependency, which is the other side of this design.
- [Structural patterns · Facade & Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) — wrapping a dependency behind your own type is a Facade, and it is the mechanism that keeps a third-party version out of your ABI.
- Kotlin binary compatibility validator, Kotlin `explicitApi()` documentation, and the Sonatype Central Portal publishing guide — cited by name; see chapter 24 for the exact task names.

---

## Architecture Decision Records

### 1 · In one line

An ADR is a short, immutable record of one decision, its context, and its consequences — so that a future engineer can change it deliberately instead of accidentally.

### 2 · The problem it solves

Code records what was decided, never why, and never what was rejected. Two failures follow. The first is **relitigation**: the same question ("should we move to Ktor?") returns every year, and each time the team reconstructs the arguments from memory, badly. The second, more expensive, is **accidental reversal**: an engineer sees a constraint in the code that looks arbitrary — a manual serialisation step, a duplicated model, an odd module boundary — removes it as cleanup, and re-introduces the incident it was preventing. Neither failure is a knowledge problem; both are a *durability* problem. Team memory does not survive hiring, reorganisation, or eighteen months.

### 3 · Why it was designed this way

Three properties do all the work, and each is a deliberate constraint:

- **Short.** One page, one decision. A long ADR is not read, and an ADR covering three decisions cannot be superseded independently.
- **Immutable.** An ADR is never edited to say something different; a new ADR supersedes it. This is what makes the record a timeline rather than a wiki page whose history nobody reads — you can see what was believed *at the time*, which is the only thing that explains the decision.
- **Stored with the code.** In the repository, versioned with the thing it constrains. An ADR in a wiki drifts out of sight of the people it is meant to inform, and dies with the wiki.

Structurally this is a [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) 🟡: the ADR is the memento, the team's decision state is the originator, and version control is the caretaker. The analogy is approximate — nothing programmatically restores state from it — but it captures the intent precisely, which is that context is preserved outside the object that will change.

### 4 · 🏗️ How it works internally

**Status is a state machine, and only these transitions are legal:**

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted
    Proposed --> Rejected
    Accepted --> Superseded: a new ADR replaces it
    Accepted --> Deprecated: no longer relevant, nothing replaced it
```

An accepted ADR never becomes "proposed" again and is never edited into a different decision. The write-up you would have edited becomes ADR-00NN, whose Context section starts by naming what it supersedes.

**When to write one.** The test is *durability × cost to reverse*, not importance:

| Write an ADR | Do not write one |
|---|---|
| The decision constrains code you have not written yet (navigation, DI, serialisation, module topology) | The decision is local to one file |
| Reversing it later would touch many modules or require a data migration | Reversing it is a one-PR change |
| A reasonable engineer arriving later would assume the opposite | The choice is obvious from the code |
| It was contested, and the losing argument was good | Nobody disagreed and nobody would |
| It is a policy, not a fact (release cadence, minSdk, supported locales) | It is documented upstream and you simply followed it |

**Template.** Headings at `####` because they are the body of the example, not topics of this chapter.

```markdown
# ADR-0001: <Decision, phrased as an action>

#### Status
Proposed | Accepted | Rejected | Superseded by ADR-00NN | Deprecated

#### Context
<The forces: constraints, incidents, product goals, what is already true.
Write this so it stays true even if the decision is later reversed.>

#### Decision
<One or two paragraphs, in the active voice. "We will…", not "It is proposed that…">

#### Consequences
##### Positive
##### Negative
##### Neutral / operational
<Tooling, docs, lint rules, and process that must change because of this.>

#### Alternatives considered
| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|

#### Review date
<A date at which someone should check whether the context still holds.>
```

The Consequences section is the one teams under-write and the one that pays off. Positives are why you did it; **negatives are what the next engineer will actually encounter** and mistake for a bug.

### 5 · Example

A complete ADR for a decision most Compose teams have faced.

---

#### ADR-0042: Adopt Navigation 3 for all new Compose features

##### Status

Accepted · supersedes nothing · review date 2027-03

##### Context

The app is Compose-first; every screen added in the last year uses a `ViewModel` with typed arguments read from `SavedStateHandle`. Navigation 2 models the back stack as routes and string arguments, so every typed argument is serialised into a string by hand at the call site and parsed back at the destination. Two production incidents in the last cycle were argument-key mismatches that compiled cleanly and crashed at navigation time.

Navigation 3 models the back stack as a list of typed keys held as state, and each screen receives its key directly. That maps onto the `:feature:<name>:api` / `:feature:<name>:impl` split we already use: the API module can publish the key type, and `:app` can compose features without depending on any implementation.

`:feature:home`, `:feature:search`, and `:feature:account` are on Navigation 2 today. Deep links currently resolve to Navigation 2 destinations.

##### Decision

All new Compose screens use Navigation 3. Each feature publishes its navigation key from `:feature:<name>:api`; `:app` owns the top-level back stack and switches on key type. Existing Navigation 2 screens stay as they are — no mixed-graph adapter is built, and no bulk migration is scheduled. Deep links continue to target Navigation 2 destinations until a specific feature migrates.

##### Consequences — positive

- Argument mismatches become compile errors instead of runtime crashes, which removes the entire class behind both incidents.
- The feature API/impl boundary becomes structural: `:app` depends on key types only, so a feature's internals stop being reachable.
- Process-death restoration becomes "serialise and restore the key list", which is directly testable without re-navigating through the UI.

##### Consequences — negative

- A mixed Nav2/Nav3 period with two navigation mental models in one codebase, for as long as the legacy screens live.
- Deep links that must target a Nav3 screen need an explicit bridge written when the first such case appears; it does not exist yet.
- Ramp-up cost: back-stack-as-state is a genuinely different model from `NavController`, and reviewers need to learn it before they can review it.

##### Consequences — neutral / operational

- `AGENTS.md` gains a navigation conventions section.
- A lint rule flags `NavController.navigate(route: String)` in any module created after this ADR.
- New feature templates ship with an `api`/`impl` pair rather than a single module.

##### Alternatives considered

| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| Nav2 with type-safe serializable routes | Already understood by the team; incremental | Still string-based for deep links; does not give the feature api/impl isolation we want | Solves the symptom (typing) but not the coupling |
| Hand-rolled router over a `List<Screen>` state | Full control; no Jetpack dependency | We own back handling, predictive back, process-death restore, and deep links forever | Maintenance cost is not justified at our team size |
| Migrate everything to Nav3 at once | One mental model | Multi-sprint freeze on three feature teams with no user-visible benefit | Cost is real and immediate; benefit is deferred |

---

The decision produces exactly one piece of consumer-visible code, and putting it in the ADR is what makes the ADR checkable:

```kotlin
// :feature:inbox:api — the only type :app is allowed to depend on.
// @Serializable so the back stack can be persisted and restored after process death.
@Serializable
data object InboxRoute : AppNavKey
```

> 🟡 *`AppNavKey` here is the project's own marker interface. The exact Navigation 3 key and entry-provider types are library API — verify them against the current Navigation 3 release notes before copying signatures into code.*

### 6 · ⚠️ Caveats & gotchas

- **An ADR nobody links to is a diary.** Link them from the module README, the PR description, and the `AGENTS.md`. An unindexed ADR directory is write-only.
- **Editing an accepted ADR destroys the property that makes it useful.** If the decision changed, write a new one that says "supersedes ADR-0042" and set the old status to Superseded — nothing else.
- **Context rots faster than decisions.** Write Context so it remains true as a historical statement ("at the time, Nav3 had just stabilised"), not as a present-tense claim that will silently become false.
- **Review dates are ignored unless someone owns them.** Either put the date in a tracked ticket or accept that "review date" is decoration.
- **ADRs for reversible decisions burn credibility.** If the team starts skimming because half the ADRs are trivial, the important one gets skimmed too.
- **An ADR is not a design doc.** A design doc covers a feature and goes stale on merge; an ADR covers one decision and stays true as history. Writing one in place of the other produces a document that fails at both jobs.

### 7 · 🧠 Misconceptions

- **"We'll remember why."** You will remember *that*. The alternatives, and specifically why the closest one lost, are gone within about three months.
- **"ADRs are documentation overhead."** A one-page ADR takes twenty minutes. One prevented relitigation cycle pays for a year of them.
- **"They must be written by an architect."** The person who made the decision writes it, whatever their title. An ADR written by someone reconstructing another person's reasoning records the reconstruction, not the decision.
- **"Rejected decisions aren't worth recording."** A rejected ADR is often the most valuable one, because it is the exact document you need when the idea returns.
- **"The ADR is the source of truth for current behaviour."** It is a source of truth for a *decision at a point in time*. Current behaviour lives in the code and the tests.

### 8 · ✅❌ Pros & cons

| Dimension | With ADRs | Without |
|---|---|---|
| Author cost | ~20 minutes per decision | Zero |
| Onboarding | New engineers read the constraint set; questions become specific | Constraints inferred from code, sometimes wrongly |
| Relitigation | Bounded — the alternatives table is already written | Recurs annually with degraded arguments |
| Accidental reversal | Prevented — the "why" is next to the code | The commonest cause of re-introduced incidents |
| Maintenance | Small: statuses and an index | None |
| Failure mode | Ceremony: ADRs for decisions that carry no durability | Design decided by whoever was in the room |
| Runtime/binary cost | None | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Navigation, DI, serialisation, module topology, minSdk | ADR — these constrain code that does not exist yet | A Slack thread |
| A decision that survived a contested debate | ADR, with the losing argument recorded honestly | Recording only the winner |
| A feature's internal design | Design doc; promote only the durable parts to an ADR afterwards | An ADR per feature, which produces unreadable volume |
| Reversing an existing ADR | A new ADR that supersedes it | Editing the old one |
| A choice dictated by an upstream requirement | A one-line note linking upstream | An ADR that only restates the vendor's docs |
| Something you will re-evaluate in a month | Nothing, or a ticket | An ADR you will immediately supersede |

### 10 · 🔍 How to observe it

- **Are they reachable?** An `docs/adr/README.md` index with title, status, and date. If finding an ADR requires `grep`, they are not being used.
- **Are they cited?** `git log --grep "ADR-"` and a search of PR descriptions. Citation frequency is the only honest usage metric.
- **Are statuses maintained?** Any ADR whose decision is no longer true and whose status is still Accepted is actively misleading — worse than no ADR.
- **Is the negative-consequences section honest?** Compare the negatives listed against the tickets filed in the six months after. A pattern of unlisted negatives means the section is being written as advocacy.

### 11 · 📚 References

- The ADR format originates with Michael Nygard's "Documenting Architecture Decisions" (2011); the `adr-tools` and `adr.github.io` community collections are the usual starting points — cited by name.
- [Behavioural patterns · Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) — why an ADR is a Memento 🟡 and where the analogy stops.
- [07 · Lifecycle, ViewModel, Navigation](07-lifecycle-viewmodel-navigation.md) — the Nav2/Nav3 trade-off the example ADR decides.
- [09 · Architecture and Modularization](09-architecture-and-modularization.md) — the feature `api`/`impl` split the example depends on.
- Now in Android's `AGENTS.md` (`nowinandroid/AGENTS.md`) shows the lighter-weight alternative: architecture and module conventions recorded directly in a repo-root conventions file.

---

## Code review for Android

### 1 · In one line

Automate everything mechanical, then spend the entire human review on the eight risk areas where Android specifically bites: lifetime, threading, process death, permissions, insets, accessibility, minification, and test coverage of the risky path.

### 2 · The problem it solves

Unstructured review converges on what is easy to see. Formatting, naming, and null-handling are visible in a diff; a retained `Activity` reference, a `SavedStateHandle` that was never written to, and a Moshi adapter that will disappear under R8 are not. So reviews get slower and less effective at the same time: reviewers spend attention on things a formatter should own, and the defects that reach production are almost always in the categories a diff does not show.

The second failure is size. Review effectiveness falls off sharply once a diff exceeds a few hundred lines — beyond that, approval rates go up and defect detection goes down, which is the worst possible combination.

### 3 · Why it was designed this way

The design principle is a division of labour by what each reviewer type is good at:

| Check type | Best reviewer | Why |
|---|---|---|
| Formatting, import order, naming conventions | ktlint / Spotless | Deterministic, zero judgement, infinite patience |
| Known-bad API usage (`GlobalScope`, `Handler()`, hardcoded strings) | lint / detekt | Pattern matching over the AST, no fatigue |
| ABI changes | `apiCheck` | Humans cannot reliably read a signature diff |
| Visual regressions | Screenshot tests | Humans do not notice a 4 dp shift |
| Does this state survive process death? | **Human** | Requires knowing what the user would be angry to lose |
| Is this the right module for this code? | **Human** | Requires knowing where the team is going |
| Can this leak? | **Human** | Requires reasoning about lifetimes across files |

Phrasing every human check as a *question the reviewer asks* rather than a rule to verify matters more than it looks. "Does the ViewModel hold a Context?" is answerable by scanning; "what holds a reference to this object, and can it outlive the screen?" forces the reviewer to reason about the lifetime, which is where the bug actually is.

### 4 · 🏗️ How it works internally

**The review checklist, by risk area. Each item is a question, and each maps to a defect class that reaches production.**

**🔴 Lifetime and leaks**
- What holds a reference to this object, and can that holder outlive the screen?
- Is any `Activity`, `Fragment`, `View`, or view binding reachable from something with a longer lifetime — a singleton, a companion object, a static, or a `ViewModel`?
- Is every `register`/`subscribe`/`addListener` matched by a removal in the paired lifecycle callback?
- In a Fragment, is this observing `viewLifecycleOwner` rather than the Fragment's own lifecycle?

**🔴 Main-thread work**
- Could any disk read, JSON or Protobuf decode, cryptographic operation, or network call in this diff run on `Dispatchers.Main`?
- Does the diff add a `runBlocking`, and is the calling thread ever the main thread?
- Is the dispatcher injected, or resolved inside the class where a test cannot replace it?

**🔴 Process death and state restoration**
- If the process is killed while this screen is backgrounded, what does the user lose?
- Is that state in `SavedStateHandle`, `rememberSaveable`, DataStore, or Room — and is there a test that constructs the state holder from a populated `SavedStateHandle`?
- Are Activity Result launchers registered unconditionally during initialisation, so a restored result is not dropped?

**🟠 Permissions**
- Is any new permission in the merged manifest actually needed by this change, or did a library add it?
- Are the denied and permanently-denied paths implemented and reachable in a test?
- Could a narrower contract (Photo Picker, SAF, Credential Manager) replace the permission entirely?

**🟠 Insets and edge-to-edge**
- Is each typed inset applied at exactly one layer, with `consumeWindowInsets` below it?
- Is the IME inset handled so the keyboard cannot cover the field being typed into or its action button?
- Has this been seen on gesture navigation *and* three-button navigation?

**🟠 Accessibility**
- Does every interactive node have a 48 dp target, a `Role`, and a label that says what it does rather than what it is?
- Is every custom gesture also reachable as a semantics custom action or a visible control?
- Are decorative images `contentDescription = null` rather than `""`?

**🟠 Hardcoded and concatenated strings**
- Is every user-visible string from `strings.xml`, and every quantity from a `<plurals>` resource?
- Is any localised string being built by concatenation or Kotlin interpolation rather than positional formatting?

**🔴 R8 and keep rules**
- Does this diff add a type reached only by reflection, `Class.forName`, serialisation, or JNI?
- Are new model types annotated for codegen (`@Serializable`, `@JsonClass(generateAdapter = true)`) rather than relying on reflection?
- If a keep rule was added, is it the narrowest rule that works, and was the minified build actually run?

**🔴 Tests on the risky path**
- What is the riskiest behaviour in this diff, and can it fail a test independently of a device?
- If it involves a `Flow`, is it asserted with Turbine rather than a manual collect and a sleep?
- If it is visual, is there a screenshot baseline, including the 200% font-scale variant?

**Review size.** Diffs above roughly 400 changed lines should be split, and a diff that mixes a refactor with a behaviour change should always be split — the reviewer cannot tell which lines are the behaviour. Where a large mechanical change is unavoidable (a rename, a formatter run), make it a separate commit with no behavioural content so it can be reviewed by reading the command that produced it.

### 5 · Example

The value of question-shaped review is that it catches things which look fine. This composable passes lint and reviews cleanly if you are reading for correctness:

```kotlin
// ❌ In review. Four questions from the list above have non-obvious answers.
@Composable
fun PriceRow(price: Double, onBuy: () -> Unit) {
    Row(Modifier.clickable(onClick = onBuy)) {
        Text("Total: $$price")                                        // hardcoded, unlocalised, unrounded
        Icon(Icons.Default.ShoppingCart, contentDescription = null)   // the only affordance, unlabelled
    }
}
```

- *Hardcoded strings:* the label and the currency symbol are literals, so neither is translatable and neither is pseudolocale-testable.
- *Accessibility:* the row is the click target with no label and no `Role`, and the icon that communicates the action is marked decorative. TalkBack announces the price and nothing about what tapping does.
- *Touch target:* the row's height is content-driven; with a short price it can fall below 48 dp.
- *Domain modelling:* `Double` for money rounds wrong, and the formatting is not locale-aware.

```kotlin
// ✅ Every fix answers one of those questions.
@Composable
fun PriceRow(
    price: Money,                                   // domain type, not Double
    onBuy: () -> Unit,
    modifier: Modifier = Modifier,                  // hoisted, last, applied to the outermost node
) {
    Row(
        modifier = modifier
            .minimumInteractiveComponentSize()      // 48 dp floor, Material 3
            .clickable(
                onClickLabel = stringResource(R.string.buy_now),   // TalkBack: "double tap to buy now"
                role = Role.Button,
                onClick = onBuy,
            ),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Text(stringResource(R.string.cart_total, price.formatted))  // positional format, localisable
        Icon(Icons.Default.ShoppingCart, contentDescription = null) // genuinely decorative now
    }
}
```

### 6 · ⚠️ Caveats & gotchas

- **A checklist in a PR template gets tick-boxed.** Ticks are cheap. Ask for the *evidence* instead — the trace, the screenshot, the test name — for the two or three items that matter for this diff.
- **"LGTM" on a 900-line diff is not a review.** If a diff is too large to review honestly, the correct review comment is to ask for it to be split.
- **Automated comments crowd out human ones.** A bot that posts twenty style notes buries the one comment about a leak. Make style failures build failures, not comments.
- **The author's context is invisible to the reviewer.** A PR description that states the risky part and what was verified converts a hunt into a check, and it is the single cheapest improvement to review quality.
- **Rubber-stamping is contagious and measurable.** If approvals routinely arrive within a minute of a large diff being opened, the process has stopped functioning regardless of what the template says.
- **Review is not a substitute for design.** A design problem raised in review is being raised at the most expensive possible moment. If reviews keep surfacing structural questions, the team needs design docs, not stricter reviews.

### 7 · 🧠 Misconceptions

- **"More reviewers means better review."** Beyond two, diffusion of responsibility dominates. One reviewer who owns the area plus one specialist when the diff touches a specialist risk area beats five approvals.
- **"Reviewers should catch bugs."** Reviewers catch *design and risk* problems; tests catch bugs. A team that relies on review to catch regressions has a testing problem it is paying for in reviewer hours.
- **"Style comments are harmless."** They consume the reviewer's attention budget and the author's goodwill, both of which are needed for the substantive comment later in the same review.
- **"A green CI means the diff is safe."** CI checks the automated subset. Process death, lifetime, and permission-denial paths are almost never covered by it.
- **"Approving means I agree with everything."** Approval means you believe the risk is acceptable to merge. Making that explicit ("non-blocking:" prefixes) speeds reviews up more than any tooling change.

### 8 · ✅❌ Pros & cons

| Dimension | Risk-area review with mechanical checks automated | Ad-hoc review |
|---|---|---|
| Reviewer time per PR | Lower after automation lands; attention concentrated | Higher and less effective |
| Defect classes caught | Leaks, main-thread work, process death, R8 — the ones that reach production | Whatever is visible in the diff |
| CI time | +2–6 min per PR for lint, detekt, `apiCheck`, screenshots | Minimal |
| Author cycle time | Slightly longer to open (checks must pass) | Faster to open, slower to merge after review churn |
| Consistency | High: the same questions regardless of reviewer | Varies by reviewer and by day |
| Failure mode | Checklist theatre; ticks with no evidence | Style bikeshedding while a leak merges |
| Runtime/binary cost | None | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Diff touches lifecycle, threading, or persistence | Full risk-area questions; ask for the process-death test | A general read-through |
| Diff is a formatter or rename | Review the command that produced it, not the lines | Reading 4,000 mechanical lines |
| Diff is a new public library symbol | Read the `.api` diff first; the code second | Reviewing implementation and missing the ABI change |
| Diff is UI-only | Screenshot diff plus the accessibility questions | Reading Compose code for visual correctness |
| Diff exceeds ~400 lines with mixed intent | Ask for a split before reviewing | Approving because splitting is inconvenient |
| The same comment has been made 3+ times across PRs | Write the lint rule; close the loop | Making it a fourth time |
| Hotfix during an incident | Two reviewers, minimal surgical diff, no refactoring | Normal process, or no process |

### 10 · 🔍 How to observe it

- **What automation already covers:** `./gradlew lintRelease detekt apiCheck` — anything it reports should never appear as a review comment again.
- **Main-thread violations:** `StrictMode` in a `src/debug` source set with `penaltyLog()`, then read logcat while exercising the changed screen.
- **Leaks:** LeakCanary in debug plus `DetectLeaksAfterTestSuccess` on navigation tests, so a retained Activity fails CI rather than appearing in a report nobody opens.
- **Process death:** background the app, `adb shell am kill <package>`, return via Recents.
- **Minification:** build the release variant and exercise the reflective paths; deobfuscate any crash with the archived `mapping.txt`.
- **Review health:** median time-to-first-review, median diff size, and the share of PRs approved in under a minute. The last one is the honest rubber-stamp metric.

### 11 · 📚 References

- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — many review questions here are the per-PR form of one of its tests.
- [Accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing) — the manual pass a reviewer should ask for on any UI diff.
- [14 · Performance and Memory](14-performance-and-memory.md) · [13 · Concurrency and Background Work](13-concurrency-and-background-work.md) · [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) · [17 · Testing](17-testing.md)
- Backpack's component standards (`backpack-android/.github/copilot-instructions.md`) encode this as a per-component checklist covering accessibility, API design, tokens and strings, testing, and documentation — a good model for turning review questions into written requirements.

---

## Team conventions

### 1 · In one line

Conventions are the API your contributors program against: write them down in the repository, and enforce every one that a machine can enforce.

### 2 · The problem it solves

Undocumented conventions have a cost that scales with team size and turnover. Every new contributor infers the rules from whichever module they happened to open first, so the codebase drifts into dialects — three ways of naming feature modules, four build files that configure `compileSdk` differently, two competing state-holder shapes. Then upgrades become archaeology: bumping AGP means editing forty build files, and each one has diverged just enough that the edit is not mechanical.

The second, subtler cost is review load. Every convention that lives only in reviewers' heads is re-explained per contributor, per PR, forever — and it is re-explained inconsistently, which is worse than not having the convention.

### 3 · Why it was designed this way

The design principle is **single point of change**. A convention is worth writing down in proportion to how many places it would otherwise have to be repeated, and it is worth *encoding* in proportion to how expensive drift is.

That is exactly why convention plugins exist rather than a copy-pasted `build.gradle.kts`. Gradle's included-build plugins let module policy be written once as Kotlin and applied as a plugin ID. Changing `compileSdk` across forty modules becomes one line. The alternative — a shared script plugin or `subprojects { }` in the root build file — either breaks the configuration cache or couples every module to the root project's evaluation order.

The version catalog (`libs.versions.toml`) is the same idea applied to dependencies: one declaration site, type-safe accessors, and version alignment that is visible in a diff instead of scattered across build files.

And the reason a repo-root conventions file (`AGENTS.md`, `CONTRIBUTING.md`, `.github/copilot-instructions.md`) has become standard is that it is now read by two audiences: new engineers and coding agents. Both fail the same way — they infer conventions from the nearest example — and both are fixed by the same artefact.

### 4 · 🏗️ How it works internally

**Real examples on this machine**, worth reading before inventing your own:

| File | What it encodes | Why it is a good model |
|---|---|---|
| `nowinandroid/AGENTS.md` | Architecture, modules, build and test commands, instrumented-test setup, how to create tests, CI, and where code lives | Short, and every section answers a question a newcomer asks in week one |
| `backpack-android/.github/copilot-instructions.md` | Accessibility standards, API design principles, UI tokens and strings, testing requirements, documentation standards, Compose vs View, a component checklist | Each area is written as **Requirements**, so it is checkable rather than aspirational |
| `Android/.github/copilot-instructions.md` | Workflow rules and documentation precedence | Makes the *order of authority* explicit — which source wins when two disagree |
| `nowinandroid/build-logic/convention/` | 16 convention plugins: application, library, Compose, feature api/impl, Hilt, Room, lint, Jacoco, flavors, test, JVM library | Policy as code, split by concern rather than one god-plugin |
| `nowinandroid/gradle/libs.versions.toml` | Versions, libraries, plugins, and bundles | One diff shows every dependency change in a PR |

**The conventions that are worth having, with the enforcement that makes each one real.** The enforcement column is the point: a convention in the left column with nothing in the right column is a preference.

| Convention | What to decide | Enforced by |
|---|---|---|
| Module & package naming | `:core:*` / `:feature:<name>:{api,impl}` and the package prefix per module | A convention plugin that sets `namespace` and `resourcePrefix` from the Gradle path |
| Resource prefixes | Per-module prefix so resource names cannot collide | `resourcePrefix` in the library convention plugin; AGP warns on violations |
| Version catalog discipline | All versions in `libs.versions.toml`; no inline versions; no dynamic versions | A CI grep for `implementation("` with a version literal; dependency-guard baseline |
| Branching | Trunk-based: short-lived branches off `main`, merged behind flags | Branch protection; a maximum branch-age dashboard |
| Commit messages | Conventional Commits, because the changelog and the version bump are generated from them | A commit-message hook plus a CI check on the PR title |
| PR template | Required fields: risk, what was verified, design doc or ADR link, rollout plan | `.github/pull_request_template.md`; required-field check in CI |
| CODEOWNERS | Which humans must approve which paths | `.github/CODEOWNERS` and branch protection requiring owner review |
| Feature-flag lifecycle | Name format, default, owner, expiry date, and who deletes it | A registry in code plus a test that fails on an expired flag (see the example below) |
| Tech-debt register | One row per item: cost, interest rate, the change it will block | A ticket label plus a standing commitment of one item per sprint |
| Dependency updates | Cadence, who reviews, and what a bump must not change silently | Automated update PRs; merged-manifest diff on every bump |
| Onboarding | What a new engineer must be able to do on day one, day five, day thirty | The `AGENTS.md` build/test commands must work from a clean clone; test them in CI |

**Feature flags deserve their own lifecycle** because they are the convention most often skipped at exactly the step that matters:

| Stage | Owner | Gate |
|---|---|---|
| Created | Feature engineer | Name follows the convention; default documented; **expiry date recorded in code** |
| Development | Feature engineer | All new paths behind the flag; rollout plan written before merge |
| Canary | Engineer + PM | ≤ 5% exposure; telemetry can distinguish the two branches |
| Full rollout | PM + engineer | 100% for ≥ 2 weeks with no regression |
| **Cleanup** | Feature engineer | Old branch deleted, flag removed from remote config, tests updated |
| Kill switch | Platform | Permanent by design, documented in the runbook, exercised in a rehearsal |

### 5 · Example

A library convention plugin, in the shape Now in Android uses. Every module then gets SDK levels, Java version, resource prefix, test options, and lint policy from one file:

```kotlin
// build-logic/convention/src/main/kotlin/AndroidLibraryConventionPlugin.kt
import com.android.build.gradle.LibraryExtension
import org.gradle.api.JavaVersion
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure

class AndroidLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        with(pluginManager) {
            apply("com.android.library")
            apply("org.jetbrains.kotlin.android")
            apply("org.jetbrains.kotlinx.binary-compatibility-validator")
        }

        extensions.configure<LibraryExtension> {
            compileSdk = 37
            defaultConfig {
                minSdk = 26
                // ":core:network" -> "core_network_" : resource collisions become impossible
                resourcePrefix = path.split(":").drop(1).joinToString("_") { it.replace("-", "_") } + "_"
                consumerProguardFiles("consumer-rules.pro")
            }
            compileOptions {
                sourceCompatibility = JavaVersion.VERSION_17
                targetCompatibility = JavaVersion.VERSION_17
            }
            testOptions.unitTests {
                isIncludeAndroidResources = true
                isReturnDefaultValues = true
            }
            lint {
                checkReleaseBuilds = true
                abortOnError = true
                warningsAsErrors = true
            }
        }
    }
}
```

```kotlin
// build-logic/convention/build.gradle.kts
gradlePlugin {
    plugins {
        register("androidLibrary") {
            id = "myapp.android.library"
            implementationClass = "AndroidLibraryConventionPlugin"
        }
    }
}

// :core:network/build.gradle.kts — the entire build file
plugins { alias(libs.plugins.myapp.android.library) }
```

Flag expiry, enforced by a test rather than by a reminder. This is the single highest-value convention to automate, because flag cleanup is the step every team skips:

```kotlin
// :core:common — the registry. A flag that is not here cannot be read.
enum class FeatureFlag(val key: String, val expiresOn: LocalDate) {
    NOTIFICATIONS_INBOX_V2("notifications_inbox_v2", LocalDate.of(2026, 3, 31)),
    OFFLINE_MAPS("offline_maps", LocalDate.of(2026, 9, 30)),
}
```

```kotlin
// :core:common — the gate. Fails the build the day a flag outlives its plan.
class FeatureFlagExpiryTest {
    @Test
    fun `no feature flag is past its expiry date`() {
        val expired = FeatureFlag.entries.filter { it.expiresOn.isBefore(LocalDate.now()) }
        assertTrue(
            "Expired flags must be deleted with their dead branch, not extended: " +
                expired.joinToString { it.key },
            expired.isEmpty(),
        )
    }
}
```

The failure message matters as much as the assertion: it names the required action ("delete, with the dead branch") rather than leaving "extend the date" as the obvious fix.

> Below `minSdk` 26, `java.time` types such as `LocalDate` require core library desugaring — enable it in the convention plugin, or use a `yyyy-MM-dd` string in the registry.

### 6 · ⚠️ Caveats & gotchas

- **A convention plugin that does everything gets applied by modules that need a third of it.** Split by concern — `android.library`, `android.library.compose`, `android.library.publish` — the way Now in Android does.
- **Convention plugins need tests.** They break silently on an AGP or Kotlin upgrade, and the symptom appears in an unrelated module. `ProjectBuilder` or a Gradle TestKit integration test is the difference between a five-minute and a five-hour upgrade.
- **No extension point means teams work around the plugin.** A module with a legitimate difference will copy the plugin's contents into its build file, and now you have drift plus a plugin. Provide an explicit opt-out.
- **A conventions file that is not tested rots within a quarter.** The build and test commands in `AGENTS.md` should be exactly the commands CI runs, or they will diverge and mislead the next newcomer.
- **`libs.versions.toml` discipline erodes at the edges.** A single inline version in one module defeats the "one diff shows every change" property. Grep for it in CI.
- **Conventional commits without generation are ceremony.** The format is worth enforcing only if something consumes it — a changelog, a version bump, or release notes.

### 7 · 🧠 Misconceptions

- **"Conventions constrain good engineers."** They remove decisions that carry no information. Nobody's judgement is expressed through the argument order of `compileOptions`.
- **"We'll write the docs once things settle."** Nothing settles. The conventions file is most valuable while things are moving, because that is when inference from existing code is least reliable.
- **"A wiki page is the same thing."** It is not versioned with the code, not reviewed with the code, and not read by anyone in an editor. Conventions belong in the repository.
- **"Convention plugins are just for large teams."** The break-even is around three modules. Below that, they are overhead; above it, they save an upgrade every quarter.
- **"Feature flags are free."** Every live flag doubles the reasoning and testing surface of the code it guards. Two overlapping flags produce four states, and your test matrix covers one of them.

### 8 · ✅❌ Pros & cons

| Dimension | Encoded conventions | Tribal conventions |
|---|---|---|
| Build maintenance | One file per policy; an AGP bump is one edit | N build files, each subtly different |
| Configuration time | Slightly higher: `build-logic` is an included build that must be configured first | Marginally lower |
| Onboarding | Day-one productivity from `AGENTS.md` and a working command list | Weeks of inference and correction |
| Review load | Falls: mechanical rules are enforced, not discussed | Constant re-explanation, inconsistently |
| Upgrade cost | Concentrated in `build-logic`, where it is testable | Distributed across every module |
| Flexibility | Requires deliberate extension points | Total, including the freedom to drift |
| Failure mode | Over-abstracted plugins that teams route around | Forty dialects and an unupgradable build |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| ≥ 3 modules, ≥ 2 engineers | Convention plugins + version catalog + `AGENTS.md` | Copy-pasting build files |
| Single-module app or sample | Version catalog only | Setting up `build-logic` for one build file |
| Two modules that legitimately differ | An extension point in the plugin | A second near-identical plugin |
| Rule you have explained 3+ times in review | Lint rule or convention-plugin default | A fourth review comment |
| Rule requiring judgement (module boundaries, abstraction) | Write it in the conventions file as guidance and keep it human | Encoding taste as a lint rule and drowning in false positives |
| Feature flag shipped to 100% and stable for two weeks | Delete the flag and the dead branch this sprint | Extending the expiry date |
| Repository read by coding agents | An `AGENTS.md` with commands, architecture, and precedence rules | Assuming inference from code will produce the right conventions |

### 10 · 🔍 How to observe it

- **Is the policy actually centralised?** `Select-String -Path **/build.gradle.kts -Pattern 'compileSdk|minSdk'` — every hit outside `build-logic` is drift.
- **Is the catalog respected?** Grep build files for a version literal inside a dependency declaration; the count should be zero.
- **Do the documented commands work?** Run exactly what `AGENTS.md` says, from a clean clone, in CI. This is the only way a conventions file stays true.
- **Are flags being cleaned up?** The expiry test above; plus `git log -S "FeatureFlag." --oneline` to see whether flags are ever actually deleted.
- **Is ownership real?** `.github/CODEOWNERS` coverage against the module list — an unowned module is an unreviewed module.
- **Merged manifest drift:** diff the merged manifest on every dependency bump; that is how a library silently adds a permission or an exported component.

### 11 · 📚 References

- `nowinandroid/AGENTS.md` and `nowinandroid/build-logic/convention/` — a working 16-plugin convention setup and a conventions file, both maintained by Google as part of the Now in Android sample.
- `backpack-android/.github/copilot-instructions.md` — component standards written as per-area **Requirements** (accessibility, API design, tokens and strings, testing, documentation).
- `Android/.github/copilot-instructions.md` — workflow rules and explicit documentation precedence.
- [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) — convention plugin mechanics, the Variant API, and configuration cache constraints.
- [Architecture recommendations](https://developer.android.com/topic/architecture/recommendations) — the defaults a conventions file should not have to restate.

---

## Quality gates & release

### 1 · In one line

Pre-merge gates protect `main`, pre-release gates protect the release candidate, and a staged rollout with numeric halt criteria protects users — because Play rollouts can be halted but never reversed.

### 2 · The problem it solves

Without staged rollout, a release is a single irreversible event: the entire install base receives a build whose behaviour on real devices you have inferred rather than measured. Emulators do not reproduce OEM behaviour, your test devices are newer than your users' devices, and the config delta between staging and production — flags, remote config, A/B allocations, certificate chains — is exactly where configuration-sensitive bugs live.

The gate structure solves a second problem: which check runs where. Running the full pre-release matrix on every commit makes CI so slow that developers batch changes or route around it; running only fast checks before release ships R8 breakage, because minification is not exercised in debug builds at all.

### 3 · Why it was designed this way

Three separate constraints produce three tiers:

- **Pre-merge is bounded by human attention.** Once a pre-merge gate exceeds roughly five minutes, developers context-switch away and return to a stale branch, so the gate's real cost is measured in lost focus rather than CPU. That budget only buys lint, unit tests for changed modules, `apiCheck`, and a screenshot diff.
- **Pre-release is bounded by release cadence.** It runs once per candidate, so 20–40 minutes is affordable. That budget buys the things that cannot be afforded per commit: the full instrumented matrix across API levels, Macrobenchmark against the previous baseline, the minified consumer smoke test, and the Play pre-launch report.
- **Rollout is bounded by irreversibility.** Google Play has no rollback: a halted rollout stops new users receiving the build, but everyone who already updated stays on it. The only forward path is a higher version code. That single property is why halt criteria must be numeric and agreed *before* the ramp — a threshold argued about while the graph moves is decided by whoever argues hardest.

> 💡 **Play Vitals as outer bounds, not targets:** Android vitals defines **user-perceived crash rate** and **user-perceived ANR rate** as core vitals, each with an overall bad-behaviour threshold and a separate per-device-model threshold; exceeding either can reduce your app's visibility on Play. Your internal alert thresholds must be tighter, both because you want to catch a regression before Play notices and because Vitals lags your own SDK-side signal by a day or two.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    PR["Pull request"] --> PM["Pre-merge: 5 min"]
    PM --> Main["main"]
    Main --> RC["Release candidate"]
    RC --> PRel["Pre-release: 20-40 min"]
    PRel --> Internal["Internal track"]
    Internal --> Closed["Closed testing"]
    Closed --> Canary["1%"]
    Canary --> Ramp["5 → 25 → 50%"]
    Ramp --> Full["100%"]
    Canary --> Halt["Halt + kill switch + forward hotfix"]
    Ramp --> Halt
    Full --> Monitor["Post-release monitoring"]
```

**Gate placement, and why each check sits where it does:**

| Check | Pre-merge | Pre-release | Why there |
|---|---|---|---|
| Format / lint / detekt | ✅ all modules | Re-run | Fast, deterministic, blocks the cheapest defects |
| Unit tests | Changed modules | Full suite | Full suite exceeds the pre-merge attention budget |
| Instrumented tests | Risk-based subset | Full matrix (min, current, and target API) | Emulator matrices are slow and flaky under per-commit load |
| Screenshot diff | Changed UI | Full visual contract | Per-PR diffs stay reviewable; full run catches cross-cutting theme changes |
| `apiCheck` | Every library PR | Release baseline | An ABI break must never reach `main` |
| Macrobenchmark | No | Against previous release baseline | Needs a physical device and repeated iterations |
| Minified consumer smoke | No | ✅ | R8 behaviour does not exist in debug builds |
| Play pre-launch report | No | ✅ | Requires an uploaded artefact; catches OEM and R8 crashes |
| Security / privacy review | Triggered by risk area | Checklist sign-off | Judgement, not automation |
| `mapping.txt` archived | No | ✅ blocking | Losing it makes the release permanently undecodable |
| Kill switches verified live | No | ✅ | A kill switch never exercised is a kill switch that does not work |

**Google's Core App Quality pillars**, expressed as gates you can actually fail:

| Pillar | What it covers | Actionable gate |
|---|---|---|
| Value | Core journeys work; errors and offline states are clear and recoverable | An end-to-end test per core journey, including the offline and error branches |
| Delight | Fast startup, smooth scrolling, adaptive layouts, state preserved across configuration change and fold | Macrobenchmark startup and frame budgets in CI; state-restoration tests |
| Premium devices | Large screens, foldables, high refresh rates, desktop windowing, no letterboxing | Adaptive-layout tests at compact/medium/expanded; orientation and fold transition tests |
| Safety | Minimal permissions, transparent data handling, crash and ANR rates below the bad-behaviour thresholds | Merged-manifest permission diff; Vitals-based rollout halt criteria |

**Staged rollout with halt criteria.** The percentages are conventional; the halt criteria are what make the stage mean anything.

| Stage | Exposure | Hold | Halt if |
|---|---|---|---|
| Internal | Team devices | 1–2 days | Any crash, data loss, or signing/metadata failure |
| Closed testing | ≤ ~200 testers | 2–3 days | Any data-loss report, or a new crash cluster on a core journey |
| Canary | 1% | ≥ 24 h | Crash-free sessions drop > 0.5 pp below the previous release; ANR rate above the internal SLO; core-journey conversion down > 5% relative; startup p95 > 10% worse |
| Ramp | 5 → 25 → 50% | ≥ 24 h each | Same criteria, **plus** any single device model or API level breaching its own threshold |
| Full | 100% | 48 h watch | Same criteria; prepare a forward hotfix rather than expecting a rollback |

Play's documented bad-behaviour thresholds sit above all of those: user-perceived crash rate above **1.09%** and user-perceived ANR rate above **0.47%** of daily active users (DAU) overall, with a much higher per-device-model bound (on the order of **8%** for a single phone model) that exists to catch a device-specific failure that is invisible in the aggregate. Also monitor excessive partial wake locks — it is a core vital too, and it is the one teams forget until visibility drops.

**When the canary breaks — the first thirty minutes:**

1. Halt the rollout in Play Console *before* investigating. Halting is free; a further 10% rollout slice is not.
2. Open Android vitals filtered to the new version code only. Blended-version data hides the signal.
3. If a kill switch covers the regressed path, toggle it and watch for 15 minutes; that is usually faster than any code fix.
4. Post version, exposure, crash/ANR rate, top stack trace, and rollout state in the incident channel — that message is what stops five people investigating in parallel.
5. Deobfuscate with the archived `mapping.txt` for that exact `versionCode`. If it was not archived, the stack trace is not decodable and the incident just became much longer.
6. Prepare a minimal, surgical hotfix, run the full pre-release gate on it, and restart the ramp from canary — not from where it was halted.

### 5 · Example

The startup gate that makes "cold start under 800 ms" a fact rather than an aspiration:

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {

    @get:Rule val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = benchmarkRule.measureRepeated(
        packageName = "com.example.travel",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD,
        // Require, not Enable: the test fails if the Baseline Profile is missing,
        // instead of silently measuring a build users will never install.
        compilationMode = CompilationMode.Partial(BaselineProfileMode.Require),
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

Two details carry the weight. `BaselineProfileMode.Require` turns "we forgot to ship the profile" from a silent 30–40% regression into a red test. And the metric must be compared against the *previous release's* baseline stored in CI, not against a fixed number, because a fixed number either fails constantly on a slow runner or never fails at all.

### 6 · ⚠️ Caveats & gotchas

- **Play rollouts halt; they do not roll back.** Users who already updated stay updated. Every rollout plan needs a forward-hotfix path, and the kill switch is what buys the time to build it.
- **Vitals lags.** Play's data is typically a day or two behind. Gate the ramp on your own SDK-side crash and ANR signal, and use Vitals to confirm rather than to detect.
- **Aggregate metrics hide device-specific failures.** A crash on one OEM's Android 14 build can be catastrophic for those users and invisible at 0.2% overall. Segment by device model and API level at every stage from canary onwards.
- **A pre-merge gate above five minutes gets routed around.** Developers batch commits, push directly, or stop running it locally. Gate slowness is a correctness problem, not a convenience problem.
- **The pre-launch report is not a test suite.** It is a crawler on a handful of devices. It catches startup crashes, obvious R8 breakage, and some accessibility issues — nothing about your business logic.
- **`mapping.txt` must be archived per `versionCode`, not per branch.** Two builds from the same commit with different build numbers produce different mappings, and using the wrong one produces plausible-looking nonsense.
- **A kill switch that has never been toggled in production does not work.** Exercise it in a rehearsal, on the release branch, before you need it at 2 a.m.

### 7 · 🧠 Misconceptions

- **"Staged rollout is a soak test."** Time alone proves nothing. A stage is only meaningful if a metric can stop it, and someone is watching that metric.
- **"We can roll back if it goes wrong."** Not on Google Play. Halting stops the spread; the fix is always forward.
- **"Below Play's thresholds means healthy."** 1.09% crash rate is the *visibility penalty* boundary, not a quality target. Your internal SLO should be far below it.
- **"Crash-free sessions is the metric."** ANR rate is a separate core vital with a separate threshold, and an ANR spike with stable crashes is the classic signature of main-thread blocking, a slow migration, or binder contention.
- **"Pre-launch report passing means it is safe."** It exercises a crawl of a few screens on a few devices. It is a smoke test with good device coverage, nothing more.
- **"The release runbook is for the release manager."** It is for whoever is on call at 2 a.m., who has never seen this feature. Write it for them.

### 8 · ✅❌ Pros & cons

| Dimension | Tiered gates + staged rollout | Ship to 100% on green CI |
|---|---|---|
| Blast radius of a bad build | ~1% rollout cohort for ~24 h | 100% within hours |
| Time to full rollout | 4–7 days | Hours |
| CI cost | +2–6 min per PR; 20–40 min per candidate | Minimal |
| Operational cost | Someone must watch dashboards during each ramp | None until the incident |
| Detection | Regressions found at 1% with real device diversity | Found by users, then by support, then by you |
| Hotfix cost | Small: halt, kill switch, forward fix | Large: the whole install base is affected |
| Failure mode | Ramp fatigue — stages advanced without anyone reading the metrics | One bad release defines the quarter |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Regular feature release | Full ladder: internal → closed → 1% → 5/25/50 → 100% | Straight to 100% because CI was green |
| Critical hotfix for an active incident | Start at 0.5–1%, watch for 2–4 h, then accelerate deliberately | Skipping staging entirely under time pressure |
| Change is fully behind a flag | Ship the binary at normal pace; stage the **flag**, not the release | Staging a release whose new code is dormant |
| Server-driven change | Stage on the server; do not couple it to the app release cycle | Waiting for a client release to change a server behaviour |
| Library release | Pre-release gates apply; there is no rollout percentage — publication is global and immutable | Treating a Maven release like an app rollout |
| Very small user base | Vitals will be statistically thin; lean on internal and closed tracks and on SDK-side signal | Trusting a 1% canary that represents twelve sessions |
| Pre-merge gate now exceeds 5 minutes | Move the slowest check to pre-release or to a nightly | Accepting the slowdown and watching people route around it |

### 10 · 🔍 How to observe it

- **Play Console → Android vitals**, filtered to a single version code, with the per-device-model view checked whenever a metric moves without a code change.
- **Pre-launch report** in the Play Console after each candidate upload — the crawler's crashes are usually startup or R8 problems.
- **Your own SDK-side dashboard** (Crashlytics or equivalent) for the ramp decisions, because it is 1–2 days ahead of Vitals.
- **Startup and frame budgets:** Macrobenchmark output in CI, compared against the stored previous-release baseline.
- **Download size:** `bundletool get-size total` on the release AAB, gated against the budget from the design doc.
- **Rollout state:** the halt criteria and the current exposure should be visible on a shared dashboard, not in one person's browser tab.

### 11 · 📚 References

- [Android vitals — core vitals and bad-behaviour thresholds](https://developer.android.com/topic/performance/vitals) — user-perceived crash rate, user-perceived ANR rate, excessive partial wake locks, and the overall/per-device threshold structure.
- [Android quality guidelines](https://developer.android.com/quality) — the four pillars.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — the per-test IDs behind the pillar table above.
- [In-app updates](https://developer.android.com/guide/playcore/in-app-updates) — flexible vs immediate flows, when the release itself needs a client-side push.
- [15 · Crash, ANR, Observability](15-crash-anr-and-observability.md) · [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) · [20 · Firebase and Play Services](20-firebase-and-play-services.md) · [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) · [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) (16 KB `.so` pre-release gate)

---

## Accessibility & localisation as process

### 1 · In one line

Both are definition-of-done items with numeric acceptance criteria, because both are cheap to design in and expensive to retrofit into finished layouts and finished strings.

### 2 · The problem it solves

Treated as end-of-cycle QA tasks, accessibility and localisation fail in the same way and for the same reason: by the time anyone checks, the layouts have already encoded assumptions that are wrong. A row height derived from a 14 sp English label breaks at 200% font scale and breaks again in German. A swipe-only action is unreachable for Switch Access, and making it reachable means adding a control, which means redesigning the row. A sentence assembled by concatenation cannot be translated at all, because word order is not universal — and the fix is a string resource change in every locale.

Late discovery is also *expensive in calendar time* rather than engineering time: translation has a turnaround, and a string change after handoff means either a delayed release or an untranslated screen.

### 3 · Why it was designed this way

The platform gives you deterministic, cheap simulations of both problems — and both were designed specifically so the check can happen before the expensive input arrives.

**Pseudolocales** exist so layout problems can be found *before* translation. `en-XA` adds accents, expands text, and brackets each message unit, which exposes both truncation and message-splitting bugs; `ar-XB` reverses text direction so the whole layout can be checked for mirroring without anyone on the team reading Arabic. Untranslated text stands out immediately, because anything not pseudolocalised is a hardcoded string. Both are ordinary BCP 47 locales, so nothing special is needed to run them.

**Accessibility semantics** are a separate tree from the layout tree for the same reason: they let assistive technology receive a description of *purpose* rather than of pixels. That is why a custom gesture is invisible to TalkBack unless you declare it — the gesture exists in the pointer-input layer, which the semantics tree knows nothing about.

The numeric thresholds are not arbitrary either. 48 dp is roughly the physical size of a finger pad, so smaller targets fail for reasons that have nothing to do with disability. The 4.5:1 and 3:1 contrast ratios come from WCAG's model of contrast sensitivity loss. 200% font scale is the platform's supported maximum, so any layout that breaks below it is broken for a user who is using a documented setting.

### 4 · 🏗️ How it works internally

**Where each check belongs in the cycle.** The left column is the point at which the check is cheapest; every row moved rightwards multiplies its cost.

| Process point | Accessibility | Localisation |
|---|---|---|
| Framing | Which assistive technologies are in scope; is this a compliance requirement? | Which locales; are any RTL; who owns legal/regulatory copy |
| Design | Contrast ≥ 4.5:1 body / ≥ 3:1 large and UI; 48 dp targets; focus order; state announced not just coloured | Layouts that tolerate ~40% text expansion; no text baked into images |
| Implementation | `Role`, `contentDescription`, `stateDescription`, custom actions for every gesture | `strings.xml` only, positional formatting, `<plurals>`, `start`/`end` |
| Test | TalkBack, Switch Access, font scale 200%, automated checks in instrumented tests | `en-XA`, `ar-XB`, longest-translation set, plural quantities |
| Release | Accessibility bugs triaged at the same severity as visual bugs | Translation complete for every declared locale; no fallback text shipped |

**A real accessibility audit — five passes, not one TalkBack run:**

1. **Linear traversal.** Swipe right through the entire screen. Every interactive element receives focus, in reading order; decorative elements and containers receive none.
2. **Roles and state.** Each control announces what it is ("button", "switch") and its current state ("checked", "expanded", "3 unread"). A colour-only state is a failure.
3. **Custom actions.** Swipe-to-dismiss, drag-to-reorder, pull-to-refresh — none of these exist for assistive technology unless declared as semantics custom actions or duplicated as a visible control.
4. **Switch Access scan.** Two-switch scanning reaches every element and traps in none. This finds focus cycles that TalkBack's linear traversal hides.
5. **Font scale 200%.** No clipping, no overlap, no text truncated mid-word in a way that changes meaning. Combined with the largest supported display size, this is the real worst case.

**A real localisation audit:**

1. **`en-XA`.** Anything not accented is a hardcoded string. Anything truncated is a layout bug. Anything appearing as several bracketed fragments is a concatenated sentence.
2. **`ar-XB`.** Layout mirrors: leading icons move right, chevrons point left, progress fills right-to-left. Anything that stays put is using `left`/`right` instead of `start`/`end`.
3. **Longest translations.** German and Finnish routinely run 30–40% longer than English, and compound words do not break on spaces. Ask for a worst-case set before design handoff, not after.
4. **Plurals.** Test quantities 0, 1, 2, and 11. Languages differ in how many plural forms they have — Arabic has six, Russian four — which is precisely why `if (n == 1)` is not a localisation strategy.
5. **Bidi user content.** If users can enter Arabic or Hebrew text into an LTR layout, check that the mixed run renders correctly and that punctuation lands on the right side.

### 5 · Example

Turn on pseudolocale resources for debug builds so the check is one setting away rather than a special build:

```kotlin
// app/build.gradle.kts
android {
    buildTypes.getByName("debug") {
        isPseudoLocalesEnabled = true   // generates en-XA and ar-XB resources for this build type
    }
}
```

Then select the pseudolocale in Settings → System → Languages (developer options enabled). Everything that does not change is hardcoded.

The component side, where both concerns are satisfied by construction rather than by audit:

```kotlin
@Composable
fun NotificationRow(
    notification: NotificationItem,
    onToggleRead: () -> Unit,
    modifier: Modifier = Modifier,
) {
    // Plural resource, not string concatenation: Arabic has six forms, Russian four.
    val unreadLabel = pluralStringResource(
        R.plurals.unread_notifications,
        notification.unreadCount,
        notification.unreadCount,
    )

    Row(
        modifier = modifier
            .fillMaxWidth()
            .minimumInteractiveComponentSize()      // 48 dp floor even when the content is short
            .clickable(
                onClickLabel = stringResource(R.string.open_notification),
                role = Role.Button,
                onClick = { /* open */ },
            )
            // The swipe gesture is invisible to TalkBack and Switch Access unless declared here.
            .semantics {
                stateDescription = if (notification.isRead) {
                    readState
                } else {
                    unreadLabel
                }
                customActions = listOf(
                    CustomAccessibilityAction(markReadLabel) { onToggleRead(); true },
                )
            },
        verticalAlignment = Alignment.CenterVertically,
    ) {
        // paddingStart/End equivalents: Compose is direction-aware by default, so this mirrors in ar-XB.
        Text(notification.title, Modifier.padding(start = 16.dp).weight(1f))
    }
}
```

Two things are deliberate: `stateDescription` carries the unread state so it is not communicated by a colour dot alone, and the swipe action is duplicated as a semantics custom action, because a pointer-input gesture does not exist in the semantics tree.

### 6 · ⚠️ Caveats & gotchas

- **`contentDescription = ""` and `null` are different.** `null` removes the node from the accessibility tree (correct for decoration); `""` leaves a focusable node that announces nothing (a trap).
- **An automated accessibility check cannot judge a label.** It verifies presence, size, and contrast. Whether "Button" is a useful description is a human judgement, and it is the one that matters.
- **Pseudolocales do not test translation quality.** They test *layout* and *extraction*. A screen that survives `en-XA` can still be gibberish in French.
- **Compose is direction-aware by default; interop is not.** `padding(start = …)` mirrors, but a `View` in an `AndroidView`, a manual `Canvas` draw, or a hardcoded drawable can all break RTL independently.
- **Font scale and display size are two settings.** Users combine them. Test the worst realistic combination, not each in isolation.
- **Screenshot tests only cover the variants you generate.** An RTL, dark, 200% variant only exists if the test declares it.
- **Non-text contrast is often missed.** Icons, focus indicators, and control borders need ≥ 3:1 as well; a mid-grey icon on white commonly fails.

### 7 · 🧠 Misconceptions

- **"Accessibility means blind users."** It covers low vision, motor impairment (Switch Access, external keyboards), cognitive load, and — through font scale and touch targets — a large fraction of ordinary users in imperfect conditions.
- **"TalkBack works, so we are accessible."** TalkBack is one service. Switch Access finds focus traps that linear traversal never reaches, and font scale finds layout failures neither of them shows.
- **"RTL is only about text direction."** It mirrors layout direction, icon direction, animation direction, and gesture semantics. A back chevron pointing the wrong way is a functional bug.
- **"We only ship English, so localisation does not apply."** String extraction, `<plurals>`, and `start`/`end` still matter — for font scale, for accessibility services, and for the day the product ships a second locale in a quarter rather than a year.
- **"`<plurals>` handles all languages."** It handles the language's *quantity categories*, but only if you use it. `if (count == 1)` is wrong in most languages and unfixable by translators.
- **"We can add accessibility at the end."** Focus order and custom actions are layout decisions. Retrofitting them means changing layouts, which means re-doing visual QA.

### 8 · ✅❌ Pros & cons

| Dimension | Accessibility & localisation as DoD | As an end-of-cycle QA pass |
|---|---|---|
| Per-feature engineering cost | ~5–10% added to UI work, spread across the feature | A concentrated retrofit sprint, plus visual re-QA |
| Rework | Minimal; layouts are designed for the worst case | Layout changes after design sign-off |
| Release risk | Low | Late-breaking layout bugs; untranslated strings blocking the release |
| Test-matrix size | Larger: RTL, dark, 200% screenshot variants per component | Smaller, and blind to those axes |
| CI time | Screenshot variants multiply run time and baseline storage | Lower |
| Reach | Usable at documented system settings; eligible for accessibility-related store surfaces | Bug reports from users you did not test for |
| Failure mode | Checkbox compliance — labels present, meaningless | Discovering at the freeze that a core action is unreachable |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Any user-facing component | Semantics, 48 dp, contrast, string resources — at implementation time | A pre-release audit |
| Custom gesture (swipe, drag, long-press) | Semantics custom action **and** a visible alternative control | Assuming the gesture is discoverable |
| Design-system component | Screenshot baselines for default, dark, RTL, and 200% font | One default-state baseline |
| Single-locale product | Extraction, plurals, and `start`/`end` still apply | Hardcoded strings "because we only ship English" |
| Adding a second locale | Pseudolocale pass first; it finds the layout bugs before translation money is spent | Sending strings to translation and finding layout bugs afterwards |
| Purely decorative image | `contentDescription = null` | `""`, which leaves a silent focusable node |
| Data-dense screen (charts, tables) | Design a semantics summary; a per-cell announcement is unusable | Labelling every cell |

### 10 · 🔍 How to observe it

- **TalkBack:** Settings → Accessibility → TalkBack, then linear-swipe the whole screen. Turn on *Display speech output* in TalkBack's developer settings to read announcements on screen while testing.
- **Switch Access:** two-switch scanning across the screen; look for elements that cannot be reached or cannot be advanced past.
- **Font scale and display size:** Settings → Display → Font size at maximum, combined with the largest display size.
- **Accessibility Scanner** (Play Store app) for contrast, touch-target, and label findings on a running build; automated accessibility checks in instrumented tests for regression coverage.
- **Pseudolocales:** `isPseudoLocalesEnabled = true` on the debug build type, then select English (XA) or AR (XB) in system language settings.
- **Screenshot baselines:** one variant per component for default, dark, RTL, and 200% font — the regression net that keeps all of the above from silently degrading.

### 11 · 📚 References

- [Accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing) — manual (TalkBack, Switch Access), analysis tools, automated Compose testing, and user testing.
- [Pseudolocales](https://developer.android.com/guide/topics/resources/pseudolocales) — what `en-XA` and `ar-XB` simulate, and `pseudoLocalesEnabled` / `isPseudoLocalesEnabled` in the build type.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — accessibility and adaptive-layout tests as release criteria.
- [05 · Compose UI, Performance, Adaptive](05-compose-ui-performance-and-adaptive.md) — semantics, custom actions, and adaptive layout mechanics.
- [06 · App Components, Manifest, Resources](06-app-components-manifest-resources.md) — resource qualifiers, plurals, and ICU formatting.
- WCAG 2.x contrast requirements (4.5:1 body text, 3:1 large text and non-text UI) — cited by name; Material 3's accessibility guidance restates them for Android.

---

## Organisational anti-patterns

### 1 · In one line

Process debt converts into technical debt, which converts into product risk — and every one of these anti-patterns is a locally rational decision whose cost lands on someone else later.

### 2 · The problem it solves

Naming these matters because none of them looks like a mistake at the moment it happens. "We'll fix performance later" is a reasonable prioritisation call in week two. Nobody decides to have no owner for the dependency graph; the role simply never exists. A per-module build tweak is a five-minute unblock. Skipping a test because the deadline is Friday is defensible once. The failure is always in the *accumulation*, and accumulation is invisible without a name to count.

### 3 · Why it was designed this way

Each of these has the same structure: an immediate, visible, local benefit, paid for by a delayed, diffuse, global cost. That asymmetry is why they are stable — the person taking the shortcut is rarely the person who pays, and by the time the cost lands, the causal chain is too long to trace back.

Which is why the countermeasure is almost never "try harder". It is to move the cost forward in time so the person making the decision feels it: a CI gate makes the performance regression fail *now*; a flag expiry test makes the uncleaned flag fail *now*; a tech-debt register with an interest estimate makes the cost visible at prioritisation time rather than at incident time.

### 4 · 🏗️ How it works internally

| Anti-pattern | Observable symptom | Why it persists | Countermeasure that moves the cost forward |
|---|---|---|---|
| "We'll fix performance later" | No budget in any design doc; startup drifts up a little each release | Every individual regression is small and arguable | Budgets in the design doc, enforced by a Macrobenchmark CI gate against the previous release |
| No owner for the dependency graph | Surprise transitives, duplicate libraries doing the same job, a permission that appeared from nowhere | Adding a dependency is one line and needs no approval | A named owner in CODEOWNERS for `libs.versions.toml`; merged-manifest and dependency-guard diffs on every bump |
| Snowflake per-module build config | 40 build files, no two alike; an AGP bump takes a week | Editing one build file is faster than editing a plugin | Convention plugins; a CI grep that fails on `compileSdk` outside `build-logic` |
| Tests written after the deadline | Untestable design: hardcoded dispatchers, static singletons, no seams | Tests are the only deliverable with no visible customer | Test strategy in the design doc; dispatcher/clock injection as a hard rule |
| Tolerated flaky tests | "Just re-run it"; real failures hidden in noise | Re-running is faster than diagnosing | Quarantine with a named owner and an expiry date; track flake rate as a metric |
| Feature flags never cleaned up | Branches nobody can delete because nobody knows if they are live | Cleanup has no visible customer either | Expiry date in the flag registry, enforced by a test (see Team conventions) |
| Monolith `:app` | Every change rebuilds everything; ownership is "the Android team" | Splitting a module is a large refactor; adding one file is not | Enforce the module topology at creation time; no new feature code in `:app` |
| Architecture astronautics | Four abstraction layers, one implementation each; use cases that only forward | Abstraction feels like seniority | Walking skeleton first; require a second implementation or a test double before an interface is added |
| Design system as screenshots | Components re-implemented per feature with slightly different padding | No governance, no ownership, no gate | Design tokens as code, screenshot baselines as contracts, and an owning team |
| Release hero culture | One person can ship; releases wait for them | It works, right up until they are on holiday | Runbooks plus rotation; every release rehearsed by someone who did not write the code |
| Accessibility as a QA task | A11y bugs discovered at the freeze, deferred to "next release" | It is invisible to the people writing the code | Accessibility in the definition of done and in the design review |
| Localisation handoff at feature-complete | Strings locked with no time for layout fixes | Translation is someone else's calendar | Pseudolocale gate from day one; translation slots planned alongside development |
| "It compiles, so the API is stable" | A binary break ships in a patch version | Nothing in the build says otherwise | `binary-compatibility-validator` with a committed `.api` baseline as a required check |
| ADRs exist but nobody reads them | The same decision relitigated annually | Unindexed and unlinked | An ADR index in the README; ADR links required in PR descriptions that touch the decision |
| Convention plugins too abstract | Teams copy the plugin's contents into their build files to escape it | The plugin had no extension point | Explicit opt-outs; split plugins by concern rather than one god-plugin |
| Design happens in the pull request | Structural comments arrive after days of implementation | Opening a PR is easier than writing a doc | Require a design doc for cross-team, schema-changing, or hard-to-reverse work |
| Tech-debt register that is never scheduled | The list grows; nothing leaves it | Debt items compete with features and always lose | One debt item per sprint, prioritised by interest rate (how much it slows the next change) |
| "Good enough for now" caching | Stale data bugs nobody can reproduce | Caching feels like an implementation detail | TTL, eviction, and conflict-resolution policy written in the design doc before shipping |

### 5 · Example

The flaky-test anti-pattern, concretely, because it is the one that quietly removes CI's authority. This test passes on a fast laptop and fails on a loaded CI runner about one time in twenty:

```kotlin
// ❌ Flaky: wall-clock delay against a real dispatcher.
// The failure is blamed on "CI being slow" and the test is re-run.
@Test
fun `search debounces`() = runBlocking {
    val viewModel = SearchViewModel(repository, Dispatchers.Default)
    viewModel.onQueryChanged("kot")
    delay(400)                                    // hope 400 ms is enough
    assertEquals(1, repository.queries.size)
}
```

```kotlin
// ✅ Deterministic: virtual time, injected dispatcher, explicit ordering.
// Cannot pass or fail because of machine load.
@Test
fun `search issues one request for a burst of keystrokes`() = runTest {
    val repository = FakeSearchRepository()
    val viewModel = SearchViewModel(repository, StandardTestDispatcher(testScheduler))

    viewModel.onQueryChanged("k")
    advanceTimeBy(100)
    viewModel.onQueryChanged("ko")
    advanceTimeBy(100)
    viewModel.onQueryChanged("kot")
    advanceTimeBy(300)          // past the 300 ms debounce window
    runCurrent()

    assertEquals(listOf("kot"), repository.queries)
}
```

The organisational point is not the test. It is that the first version *cannot* be made reliable by re-running it, and every re-run teaches the team that a red build is an opinion. One tolerated flake per hundred tests is enough to make a red build routinely ignorable.

### 6 · ⚠️ Caveats & gotchas

- **Naming an anti-pattern in a retro is not fixing it.** Every row above needs a named owner and a gate; recognition without a mechanism produces a team that can describe its problems precisely and still has them.
- **Some of these are correct decisions under real constraints.** A funded demo with a hard date genuinely should skip modularisation. The anti-pattern is failing to write down that it was a decision, with a date to revisit.
- **Over-correcting produces its own anti-patterns.** The cure for "monolith `:app`" is not eighty modules; the cure for "tests written late" is not a coverage target. Both replace judgement with a number.
- **Countermeasures have a cost you must be willing to pay.** A Macrobenchmark gate fails sometimes for reasons unrelated to your change. If nobody is willing to investigate those, the gate will be disabled and you will have spent the effort for nothing.
- **The register is not a backlog.** A tech-debt register whose items have no estimated interest rate is a list of complaints; prioritisation needs the cost of *not* fixing it.

### 7 · 🧠 Misconceptions

- **"These are cultural problems, not technical ones."** Most are fixed technically. Flag expiry, ABI checks, budget gates, and dependency diffs are all code, and code does not get tired on a Friday.
- **"Senior engineers avoid these naturally."** Seniority makes them faster to *recognise*, not immune. The pressures that create them are structural.
- **"A monolith is always wrong."** A monolith with clear internal boundaries beats forty modules with none. The failure is unclear ownership and rebuild cost, not module count.
- **"Flaky tests are an environment problem."** Almost always they are a determinism problem in the test: a wall clock, a real dispatcher, an unpinned font, an unstubbed animation.
- **"Tech debt is bad code."** Debt is a gap between the current design and what the *current* requirements deserve. Perfectly good code becomes debt when the requirements move.
- **"We'll clean up the flags during the next quiet period."** There is no quiet period. Cleanup happens because a test fails, or it does not happen.

### 8 · ✅❌ Pros & cons

Anti-patterns are not choices to weigh, so this table weighs the *countermeasures* — because they are not free, and pretending otherwise is how they get abandoned.

| Countermeasure | Cost | What it buys | When it is not worth it |
|---|---|---|---|
| Macrobenchmark budget gate | A physical device in CI; occasional investigation of unrelated variance | Startup and frame regressions caught in the PR that caused them | Pre-launch app with no users and no baseline |
| Flag expiry test | Two minutes to add; a build failure someone must act on | Flags are deleted instead of accumulating | Fewer than ~3 flags, all owned by one person |
| `apiCheck` on a committed `.api` baseline | A baseline to maintain; a required check | Binary breaks become impossible to merge silently | Application module with no external consumers |
| Convention plugins | An included build; plugin tests; extension points | One-line policy changes across N modules | Fewer than ~3 modules |
| Design docs for risky work | 2–6 author hours per feature | Structural rework moved to the cheapest moment | Reversible, single-screen changes |
| Tech-debt register with interest rates | Estimation effort per item; standing sprint capacity | Debt competes on cost rather than on advocacy | A codebase small enough to hold in one head |
| Release runbook + rotation | Writing it; rehearsing it; more than one person trained | Releases stop depending on one person's availability | Solo developer — though the runbook still helps at 2 a.m. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Incident post-mortem | Map the incident to a row above and add the missing gate | An action item that says "be more careful" |
| Same class of bug twice in a quarter | Add the gate; this is the definition of a systemic gap | Fixing the second instance and moving on |
| Startup or size has drifted with no single cause | Set the budget from today's number and gate it; ratchet down later | Aspirational budgets nothing currently meets |
| CI is routinely red and routinely ignored | Stop the line: quarantine flakes with owners and deadlines before adding any new gate | Adding more checks to a signal nobody trusts |
| Genuine hard deadline | Take the shortcut deliberately, write it in the register with a revisit date | Taking it silently and calling it a decision later |
| Small team, low change rate | Adopt the cheap countermeasures (flag expiry, dependency diff) and skip the rest | Full process ceremony that will be abandoned in a month |

### 10 · 🔍 How to observe it

- **Dependency drift:** `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`, a dependency-guard baseline diff, and a merged-manifest diff on every dependency bump.
- **Build config drift:** `Select-String -Path **/build.gradle.kts -Pattern 'compileSdk|minSdk|targetSdk'` — anything outside `build-logic` is a snowflake.
- **Flake rate:** count re-runs per merged PR in your CI provider. Above a few percent, the build is advisory.
- **Flag age:** the expiry test from the Team conventions section, plus `git log -S "FeatureFlag." --oneline` to check whether flags are ever deleted rather than only added.
- **Debt trend:** the size of the detekt/lint baseline files over time, and the count of `TODO(TICKET-…)` comments. Both should be flat or falling.
- **Hero risk:** how many distinct people appear as the release owner in the last six releases. One is a risk, not an achievement.

### 11 · 📚 References

- [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) · [17 · Testing](17-testing.md) · [14 · Performance and Memory](14-performance-and-memory.md) · [21 · The Library Ecosystem](21-library-ecosystem.md)
- [Android vitals](https://developer.android.com/topic/performance/vitals) — the production signal that makes "we'll fix performance later" measurable rather than arguable.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — several rows above are the process form of one of its tests.
- Now in Android's `build-logic/convention` (`nowinandroid/build-logic/convention/`) — the concrete antidote to snowflake build configuration.

---

## The 30/60/90 plan

### 1 · In one line

Ninety days of one distinct, evidence-producing action every few days: measure first, then systematise, then multiply — each step tied to a specific chapter of this guide.

### 2 · The problem it solves

"Get better at Android" is not actionable, so it decays into reading. Reading produces recognition, not capability: you can follow an explanation of `Snapshot` conflict resolution and still not know whether your own app leaks. The gap is that senior capability is mostly *diagnostic* — knowing what your specific codebase does under process death, under R8, at 200% font scale, on a mid-range device — and diagnosis only comes from running the tools against your own code.

The second problem is that improvement without evidence cannot be defended. "We should modularise" loses to a feature every time; "our incremental build is 94 seconds and 78% of it is one module" does not.

### 3 · Why it was designed this way

The three phases are ordered by dependency, not by difficulty:

- **Measure first (days 1–30)** because you cannot prioritise without a baseline, and because a baseline captured before you change anything is the only honest before/after you will ever get. Every action in phase one produces a number or an artefact.
- **Systematise second (days 31–60)** because a fix that is not encoded regresses. This phase converts findings into gates, tests, docs, and plugins — the stage-3-and-4 promotions from the master checklist.
- **Multiply third (days 61–90)** because at senior and staff level your output is other people's output. This phase is about review facilitation, mentoring, and getting a quality metric adopted by people who do not report to you.

> 💡 **Completion rule:** Every entry is dated and produces an artefact, because "read chapter 14" has no completion criterion and "record the three largest retained object sets from a heap dump after a five-minute session" does.

### 4 · 🏗️ How it works internally

**Days 1–30 · Measure and understand.** Output: a baseline document with numbers.

| Day | Action | Chapter | Evidence it produces |
|---|---|---|---|
| 1 | Capture a Perfetto cold-start trace on a physical mid-range device, release build | [14](14-performance-and-memory.md) | The three slowest spans, named, with durations |
| 3 | Read every warning from `./gradlew lintRelease`, not only the errors | [16](16-gradle-build-r8-delivery.md) | A ticket for each finding you cannot explain |
| 5 | Render the module dependency graph and look for cycles and surprise transitives | [09](09-architecture-and-modularization.md) | The real graph, annotated with what should not be there |
| 7 | Map one existing feature onto the layered architecture and mark every violation | [09](09-architecture-and-modularization.md) | A list of UI→data edges that should not exist |
| 10 | Enable `StrictMode` in the debug source set and run the core journey | [13](13-concurrency-and-background-work.md) | A violation count and the worst offender's stack |
| 12 | Attach LeakCanary and navigate the top five screens plus rotation | [14](14-performance-and-memory.md) | Each retained-object path, triaged as leak or cache |
| 14 | Record 28-day Play Vitals: user-perceived crash rate, ANR rate, startup p50/p95 | [15](15-crash-anr-and-observability.md) | The baseline every later claim is measured against |
| 17 | Run the app as a minified release build and exercise every reflective path | [16](16-gradle-build-r8-delivery.md) | Any `ClassNotFoundException`, plus the missing keep rules |
| 20 | Count untested public methods on one feature's ViewModels and rank them by blast radius | [17](17-testing.md) | A risk-ordered list, not a coverage percentage |
| 23 | Use Layout Inspector recomposition counts on the most complex screen | [04](04-compose-internals-and-state.md) | One identified unnecessary recomposition and its cause |
| 26 | Take a heap dump after a five-minute interactive session | [14](14-performance-and-memory.md) | The three largest retained sets, with owners |
| 28 | Trace one past production incident back to a specific mechanism in this guide | [15](15-crash-anr-and-observability.md) | The missing gate that would have caught it |
| 30 | Write the baseline document: current state, target state, one concrete first step | — | The artefact the next 60 days are measured against |

**Days 31–60 · Design and systematise.** Output: gates and documents that outlive you.

| Day | Action | Chapter | Evidence it produces |
|---|---|---|---|
| 32 | Convert your most-repeated review comment into a lint or detekt rule | [16](16-gradle-build-r8-delivery.md) | A rule that fails a deliberately broken branch |
| 34 | Write an ADR for a decision made verbally that has since been questioned | this chapter | ADR-0001, linked from the module README |
| 36 | Write a design doc for an upcoming feature and review it outside your team | this chapter | Reviewer comments that changed the design |
| 38 | Audit dispatcher and clock injection in one feature and fix what is hardcoded | [03](03-coroutines-and-flow.md) · [10](10-dependency-injection.md) | Tests that no longer need `Thread.sleep` |
| 40 | Write a `MigrationTestHelper` test for the oldest untested Room migration | [11](11-data-and-persistence.md) | A test that fails against the broken migration |
| 43 | Run one feature against the OWASP MASVS list and document the gaps | [18](18-security-and-privacy.md) | A findings list with severities and owners |
| 45 | Write a process-death test that constructs the ViewModel from a populated `SavedStateHandle` | [07](07-lifecycle-viewmodel-navigation.md) | A test that fails when the save path is removed |
| 47 | Add `androidx.tracing` sections to the three slow spans from day 1 | [14](14-performance-and-memory.md) | A Perfetto trace where the slow work is attributable |
| 50 | Add the first CI gate from the quality-gates table and prove it fails | this chapter | A red build on a known-bad branch |
| 52 | Run a full TalkBack plus Switch Access pass on the most-used screen | [05](05-compose-ui-performance-and-adaptive.md) | A ticket per unreachable or unlabelled element |
| 55 | Review a published or consumed library against `.api` and POM quality criteria | [24](24-library-design-and-publishing.md) | A list of ABI risks in your own public surface |
| 58 | Run `en-XA` and `ar-XB` pseudolocale passes on two screens | [06](06-app-components-manifest-resources.md) | Truncation and mirroring bugs found before translation |
| 60 | Build a walking skeleton for a feature currently blocked by design uncertainty | this chapter | One vertical slice with an end-to-end test |

**Days 61–90 · Lead and multiply.** Output: changes in what the team does, not what you do.

| Day | Action | Chapter | Evidence it produces |
|---|---|---|---|
| 62 | Facilitate a design review focused on the alternatives section, not the proposal | this chapter | A recorded alternative that was seriously considered |
| 64 | Present the day-14 baseline and propose one numeric quality target for the quarter | [15](15-crash-anr-and-observability.md) | An agreed threshold with a named owner |
| 66 | Lead an accessibility pass on a shipped feature with owners assigned per finding | [05](05-compose-ui-performance-and-adaptive.md) | Tickets in the sprint, not in a document |
| 68 | Run a dependency audit and resolve one version conflict or duplicate library | [21](21-library-ecosystem.md) | A smaller graph and a dependency-guard baseline diff |
| 70 | Write or update `AGENTS.md` to document one convention that is currently tribal | this chapter | A convention a newcomer can follow without asking |
| 73 | Run a release retro after the next production release | this chapter | One process change that would have caught the last incident earlier |
| 75 | Migrate one module's ad-hoc build config into a convention plugin | [16](16-gradle-build-r8-delivery.md) | A build file reduced to a single `plugins { }` block |
| 78 | Compare current startup, frame, and size numbers against the design-doc budgets | [14](14-performance-and-memory.md) | Either a passing gate or a written, owned exception |
| 80 | Mentor someone through writing their first lint rule or ADR, pairing on the review | — | Their artefact, merged, with their name on it |
| 83 | Schedule a cross-functional review (security, accessibility, or data contract) that is currently informal | [18](18-security-and-privacy.md) | A recurring review with a named owner |
| 86 | Write a blameless post-mortem for a bug that reached production this quarter | [15](15-crash-anr-and-observability.md) | A systemic action item, closed |
| 88 | Rehearse the release runbook end to end, including toggling a kill switch | this chapter | A runbook someone else can execute at 2 a.m. |
| 90 | Present one quality initiative to leadership with before/after data from day 14 | — | A funded commitment, or a written reason it was declined |

### 5 · Example

Day 10, done properly. The point is that the tooling lives in the debug source set, so the release build has no copy of it at all — `if (BuildConfig.DEBUG)` still compiles the code into the release APK:

```kotlin
// src/debug/kotlin/com/example/travel/debug/StrictModeInitializer.kt
// This file does not exist in the release variant, so nothing can accidentally ship.
class StrictModeInitializer : Initializer<Unit> {

    override fun create(context: Context) {
        StrictMode.setThreadPolicy(
            StrictMode.ThreadPolicy.Builder()
                .detectDiskReads()
                .detectDiskWrites()
                .detectNetwork()
                .penaltyLog()          // start with log; promote one detector at a time to penaltyDeath()
                .build()
        )
        StrictMode.setVmPolicy(
            StrictMode.VmPolicy.Builder()
                .detectActivityLeaks()
                .detectLeakedClosableObjects()
                .detectLeakedRegistrationObjects()
                .penaltyLog()
                .build()
        )
    }

    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}
```

Run the core journey, count the violations, and record the number in the day-30 baseline document. `detectAll()` is deliberately avoided: it enables detectors that fire on framework code you do not control, which produces noise and then learned indifference.

### 6 · ⚠️ Caveats & gotchas

- **The dates are a cadence, not a schedule.** Slipping a day is fine; skipping the *measurement* phase is not, because everything after it depends on the baseline.
- **A baseline taken on a debug build is not a baseline.** Debug numbers can invert the ranking of costs entirely, so days 1, 17, and 26 must all be release-mode measurements.
- **Doing this alone caps the return at 30 days.** Phases two and three require other people to accept a gate and change a habit; budget social effort, not only engineering effort.
- **Findings without tickets evaporate.** Every action above produces an artefact specifically so it survives the week in which you did it.
- **Do not add gates while CI is untrusted.** If builds are routinely red and routinely ignored, day 50 must be preceded by stabilising the existing signal.
- **Some findings will be unfixable this quarter.** Write them in the tech-debt register with an interest estimate rather than carrying them as anxiety.

### 7 · 🧠 Misconceptions

- **"Ninety days makes you senior."** It makes you *evidence-driven* about one codebase. Seniority is that habit repeated across several systems and several incidents.
- **"Reading the guide is the plan."** Reading produces recognition. Every entry above deliberately produces an artefact from your own app, because that is what converts recognition into capability.
- **"Phase three is management work."** Facilitating a design review, writing a post-mortem, and getting a gate adopted are engineering work with a different medium. They are also what distinguishes senior from staff.
- **"I need permission to start."** Days 1–30 are entirely observational: traces, dumps, reports, and reading. Nothing needs approval until you propose a gate.
- **"Skip to the interesting parts."** The interesting parts are the ones your baseline says are interesting. Someone else's ranking of what matters is a guess about your codebase.

### 8 · ✅❌ Pros & cons

| Dimension | Structured 90-day plan | Ad-hoc learning |
|---|---|---|
| Time cost | ~2–4 hours per entry, roughly a day a week | Unbounded and invisible |
| Output | Baselines, gates, docs, tests — artefacts that outlive the quarter | Knowledge that fades without application |
| Team effect | Phases two and three change what everyone does | Confined to one person |
| Defensibility | Improvements arrive with before/after numbers | "I think we should…" |
| Risk | Becomes a checklist executed without reflection | Effort drifts to whatever is most recently interesting |
| Prerequisites | A real codebase, a physical device, production dashboards | A browser |
| Runtime/binary cost | The debug-only tooling never ships | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| New to a large existing codebase | Days 1–30 verbatim; the baseline *is* your onboarding | Reading the code top to bottom |
| Experienced on this codebase already | Skip to phase two; you have the baseline in your head — write it down anyway | Repeating measurements you can already predict |
| Team already has strong gates | Phase three only: reviews, mentoring, cross-functional process | Adding gates to a well-gated build |
| Pre-launch app with no production data | Substitute local measurements for days 14 and 28; everything else applies | Waiting for production data to start |
| Solo developer | All three phases, but phase three becomes writing things down for future-you | Skipping phase three as "team stuff" |
| In the middle of an incident | Stop. Handle the incident; day 86 will be about it | Running a learning plan during an outage |

### 10 · 🔍 How to observe it

- **Day 1 / day 47:** two Perfetto traces of the same journey; the improvement should be visible as named, shortened spans, not as a feeling.
- **Day 14 / day 90:** the same Vitals view, filtered by version code, for the release before and the release after.
- **Day 3 / day 50:** the lint and detekt baseline file sizes. Falling is the goal; growing means the tool was neutralised.
- **Day 12 / day 60:** LeakCanary findings across the same navigation loop, ideally now asserted in CI so a regression fails the build.
- **Days 32, 50, 70, 75:** each produced an artefact in the repository. `git log --author=<you> -- build-logic/ docs/` is the honest record of phases two and three.

### 11 · 📚 References

- Every row above links to the chapter that explains the mechanism; this section is a schedule, not a source.
- [Android vitals](https://developer.android.com/topic/performance/vitals) — the day-14 and day-90 baseline.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — a good source of additional, concrete phase-one measurements.
- [Accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing) — the day-52 pass.
- [26 · Cheatsheet & Interview Bank](26-cheatsheet-and-interview.md) — use it as a self-quiz at day 30, 60, and 90 to find the gaps the plan did not cover.

---

## 🧩 Design patterns in play

Process artefacts are not runtime objects, so several of these are deliberately tagged 🟡 *approximate*: the collaboration is real, the participants are documents and tools rather than instances.

| Component | Pattern | Why it qualifies | Participants and wiring |
|---|---|---|---|
| Design-doc template | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | The template fixes the invariant sequence of sections; each feature supplies the varying content at fixed hook points | Abstract skeleton = the section list; hooks = problem/constraints/alternatives filled per feature; the reviewer depends on the skeleton, not on the feature |
| ADR | [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) 🟡 | Captures decision context at a point in time so it can be understood later without exposing the internals that produced it | Memento = the ADR file; Originator = the team's decision state; Caretaker = version control, which stores it without interpreting it |
| Feature flag | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Runtime configuration selects one of two interchangeable implementations behind a fixed call site | Context = the feature entry point; ConcreteStrategy = old path / new path; the selector is the flag service, so callers are unchanged |
| Kill switch | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) 🟡 | A remote operational instruction is reified as a named, transportable request executed elsewhere | Command = "disable capability X"; Invoker = remote-config console; Receiver = the app's feature gate; the client is on-call, not the code |
| Repository in app architecture | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) 🟡 | Presents one coherent data API over DAO, network, DataStore, and sync internals | Facade = the repository interface; Subsystems = DAO / remote data source / worker; Client = ViewModel or use case, which depends only on the facade |
| UDF state rendering | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) 🟡 | UI subscribes to state change notifications — but lifecycle-aware collection, conflation, replay, and cancellation make it strictly richer than GoF Observer | Subject = `StateFlow` in the state holder; Observer = the lifecycle-scoped collector; the dependency points from UI to state holder, never back |
| Convention Gradle plugin | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) + [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | Hides AGP/KGP wiring behind one plugin ID, and applies a fixed configuration skeleton with module-specific values | Facade = the plugin ID; Subsystems = AGP, Kotlin, lint, test options; hook = the module's own `build.gradle.kts` and extension points |
| CODEOWNERS routing | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | A changed path is matched against ordered ownership rules; later rules can override earlier ones | Handlers = the ordered CODEOWNERS entries; Request = the changed file path; the repository host walks the chain and stops at the last match |
| Staged rollout | [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state) 🟡 | Exposure percentage is a state machine whose transitions are gated by metric predicates, and the same "release" behaves differently in each state | States = internal / closed / 1% / 5–50% / 100% / halted; transition guards = halt criteria; the release is the context object |
| `AGENTS.md` conventions file | Not a GoF pattern 🔴 | Written rules interpreted by humans and tools; there is no runtime object collaboration to describe | Calling it Interpreter is a category error — Interpreter needs a grammar, an AST, and an `interpret` operation over a context |
| PR checklist | Not a GoF pattern 🔴 | A process artefact, not an object structure. It supports Single Responsibility in *process* design, which is a different discipline | Participants are humans and CI jobs; there is no participant that could be substituted at runtime |

```mermaid
flowchart LR
    Doc[Design doc · Template Method] --> Review[Design review]
    Review --> ADR[ADR · Memento]
    ADR --> Conv[Conventions + convention plugins · Facade]
    Conv --> CI[Automated gates]
    CI --> Rollout[Staged rollout · State]
    Rollout --> Obs[Vitals + crash dashboards]
    Obs -->|evidence| Doc
```

The direction of dependency matters: conventions and ADRs live in the repository and are consumed by CI; CI gates the artefact that the rollout system exposes; observability feeds evidence back into the next design doc. The loop is deliberately cyclic because Android production behaviour — OEM, API level, network, locale, assistive technology — is only partially knowable before release.

---

## 🎤 Senior-level questions

1. **Why must non-functional requirements be fixed before UI design, rather than in parallel?**
   - **Answer:** Because UI states become promises. Once a screen shows a list with optimistic mark-read and an offline empty state, the backend must support cursor pagination and idempotent writes, storage must be durable across process death, and the release must be gated on a startup budget that includes the extra initialisation. Deciding offline behaviour, `minSdk`, startup budget, privacy posture, form factors, and locale scope first is not process ceremony — it is the only order in which those decisions are independent of each other. The caveat: a visual prototype can absolutely be built first; the mistake is letting the prototype's assumptions become the contract without anyone deciding they should.

2. **Why is a walking skeleton better than building each layer completely before moving to the next?**
   - **Answer:** A layer-complete approach defers all integration risk to the end, and integration is where Android-specific failures live: dependency direction, DTO mapping, Room migration paths, R8 behaviour, threading, and process-death restore. A skeleton exercises every seam while there is almost nothing to change. The trade-off is real — the first slice takes longer and shows less — and the failure mode is over-building it into a framework. Keep it thin: one query, one repository, one state holder, one test.

3. **A rollout at 25% shows ANRs rising while crash-free sessions are flat. What do you do, and what does that pattern tell you?**
   - **Answer:** Halt first, investigate second; halting is free and each additional percentage point is not. The pattern — ANRs without crashes — points at main-thread blocking rather than a logic error: a slow Room migration on first launch after update, a synchronous disk read added to startup, lock contention, binder stalls into `system_server`, or a broadcast receiver doing work. Filter Vitals by this version code only, then segment by device model and API level, because an ANR concentrated on one OEM's build will be invisible in the aggregate. If a kill switch covers the new path, toggle it and watch for 15 minutes before writing any code. Remember Vitals lags one to two days, so your own SDK-side signal is the one to gate on.

4. **A feature passes QA and fails in production after process death. Where is the design gap?**
   - **Answer:** State ownership was never decided. The state lives in the ViewModel or in composition, both of which survive configuration change and neither of which survives process death; only `SavedStateHandle`, `rememberSaveable`, DataStore, Room, or the server do. QA did not catch it because rotation is not process death and swiping from Recents deletes the saved `Bundle` rather than exercising it — the reproduction is backgrounding the app and then `adb shell am kill <package>`. The fix is a written policy per screen: what the user would be angry to lose goes to durable storage, what is merely inconvenient goes to saved state, and the rest is legitimately transient.

5. **Why does an ADR have to be immutable, when a wiki page could just be kept current?**
   - **Answer:** Because the question an ADR answers is "what did we believe when we chose this?", and a current-state document cannot answer it. The most expensive failure ADRs prevent is accidental reversal: an engineer sees a constraint that looks arbitrary, removes it as cleanup, and re-introduces the incident it prevented. That only works if the record preserves the context as it was, including alternatives that were rejected for reasons which may no longer apply. A wiki page edited into its new form erases exactly the information you needed. Superseding rather than editing keeps the timeline intact; the cost is that you must maintain statuses, and a stale "Accepted" ADR is worse than none.

6. **Your team has many flaky tests and developers have started ignoring CI. Diagnose the organisational failure and fix it.**
   - **Answer:** CI has lost authority because it no longer carries information. Flakiness teaches a specific lesson — a red build is an opinion — and once learned it applies to real failures too, so genuine regressions merge. The fix is sequenced: stop adding gates, quarantine every flake with a named owner and a deadline, track flake rate as a visible metric, and rewrite or delete the ones that cannot be stabilised. Technically, nearly all Android flakiness is non-determinism in the test rather than in the environment: wall-clock delays instead of `runTest` virtual time, real dispatchers instead of injected ones, unpinned JDK font metrics under a JVM screenshot renderer, animations not disabled, or non-deterministic dark-mode detection. The trade-off is short-term velocity loss; the alternative is a permanently advisory build.

7. **Why phrase a code-review checklist as questions rather than rules?**
   - **Answer:** A rule ("the ViewModel must not hold a Context") is answered by scanning for a symbol; a question ("what holds a reference to this object, and can that holder outlive the screen?") forces the reviewer to reason about lifetime across files, which is where the defect actually is. Rules also compose badly: the leak you ship is usually a combination — a listener registered in `onCreate`, removed in `onDestroyView`, on an object retained by a singleton — that no single rule names. The counter-argument is real: questions are slower and harder for a junior reviewer, which is exactly why everything mechanical should be automated so the human budget is spent here.

8. **Why centralise Gradle configuration in convention plugins instead of letting each module configure itself?**
   - **Answer:** Because Android build policy is cross-cutting — SDK levels, Java and Kotlin options, desugaring, resource prefixes, lint, test options, Compose setup, publishing — and duplicating it across N modules means an AGP upgrade is N edits against N slightly-drifted files. A convention plugin is a Facade over AGP and KGP plus a Template Method for module configuration: one edit, applied everywhere, in code that can be tested with `ProjectBuilder` or TestKit. Now in Android splits this into sixteen plugins by concern rather than one large one, which matters because a module that needs only library configuration should not inherit Compose and Hilt setup. The failure mode is over-abstraction: without explicit extension points, a module with a legitimate difference copies the plugin's contents into its own build file and you get drift *plus* a plugin.

9. **A team consistently ships features that pass every test and fail in production. What systemic gaps does that indicate?**
   - **Answer:** The test environment does not model production along at least three axes. **Build:** tests run against debug builds, so R8 shrinking, obfuscation, and missing keep rules are never exercised — the fix is a minified smoke test on a real device as a release gate. **Device:** one emulator API level does not represent the user API-level and OEM distribution — the fix is a pre-launch report plus a matrix at min, current, and target API. **Configuration:** flags, remote-config values, A/B allocations, and certificate chains differ between staging and production, and configuration-sensitive bugs only appear when real configuration meets real users — which is precisely what a 1% canary is for. A fourth, often missed: tests run with "Don't keep activities" off and unlimited network, so process death and slow networks are never in the matrix.

10. **A feature flag saved you during an incident, and six months later the codebase is full of dead branches. What went wrong, and what is the mechanism that prevents it?**
    - **Answer:** The flag had no expiry and no owner, so cleanup — the only stage with no visible customer — never happened. Each live flag doubles the reasoning and test surface of the code it guards, and two overlapping flags produce four states of which your tests cover one. The mechanism is to make the flag a typed registry entry with an expiry date and add a unit test that fails once any flag is past it, with a failure message that names deletion (not extension) as the required action. Separately, distinguish a flag from a kill switch: a kill switch is permanent by design, documented in the runbook, and rehearsed — it should never be on the expiry list, and conflating the two is why teams either keep everything forever or delete something they needed at 2 a.m.

11. **How do you decide whether a rule belongs in a lint rule, a test, a review question, or nowhere?**
    - **Answer:** By asking what evidence could prove the rule was violated. If a static pattern proves it (`GlobalScope`, the no-arg `Handler()` constructor, a hardcoded user-visible string), it is a lint or detekt rule — deterministic and free forever. If only runtime behaviour proves it (a migration works, state survives process death, startup is within budget), it must be a test or a benchmark, because no static check can establish it. If the answer depends on where the team is going (is this the right module? does this abstraction earn its keep?), it stays a human review question permanently. And if no evidence could distinguish compliance from violation, the rule is a preference and belongs nowhere — that last case is the most common and the least often admitted.

12. **Play rollouts cannot be rolled back. What does that single property change about how you design a release process?**
    - **Answer:** Everything downstream of the upload. Because halting only stops *new* users from receiving the build, the population already on the bad version is permanent until a higher version code reaches them — so the process optimises for two things: reducing exposure before detection, and shortening time-to-mitigation without a release. Reducing exposure gives you the canary and the ramp with pre-agreed numeric halt criteria, since a threshold argued about while the graph moves is decided by whoever argues hardest. Shortening mitigation gives you a server-side kill switch on every significant new path, because toggling config is minutes and shipping a build is hours or days. It also makes two gates non-negotiable: archiving `mapping.txt` per `versionCode` (without it the stack traces are undecodable exactly when you need them) and rehearsing the kill switch, because one that has never been toggled in production is not known to work.

---

## ✅ Best practices checklist

- [ ] 🔴 Write non-functional requirements — `minSdk`, device tier, offline behaviour, startup and size budgets, privacy posture, accessibility scope, form factors, locales — before any screen design.
- [ ] 🔴 Agree the backend and data contract, including pagination style, error envelope, and ID stability, before building against it.
- [ ] 🟢 Build a walking skeleton in `main` — one vertical slice with an end-to-end test — before building breadth.
- [ ] 🔴 Install crash and ANR reporting, the analytics taxonomy, and performance baselines before the first internal build; they cannot answer questions about the past.
- [ ] 🔴 Require a design doc for cross-team, schema-changing, security-relevant, or hard-to-reverse work; a structured PR description is enough for anything reversible.
- [ ] 🟢 Write an ADR when the decision constrains code that does not exist yet; supersede rather than edit, and keep an index the team can find.
- [ ] 🔴 State every goal with the instrument that will measure it; a goal with no instrument cannot be reviewed after launch.
- [ ] 🟢 Design a library's call site in the README before the implementation, and treat every published symbol as permanent.
- [ ] 🔴 Gate every library PR on `apiCheck` against a committed `.api` baseline, and deprecate through `WARNING → ERROR → removed` over at least one minor cycle.
- [ ] 🔴 Automate everything mechanical — format, lint, detekt, unit tests, ABI checks, screenshot diffs — so human review is spent on lifetime, threading, process death, permissions, insets, accessibility, minification, and test coverage.
- [ ] 🟠 Split any diff above roughly 400 lines, and always split a refactor from a behaviour change.
- [ ] 🔴 Promote every review comment you have made three times into a lint rule, a convention-plugin default, or a written convention.
- [ ] 🟢 Centralise build policy in convention plugins and versions in `libs.versions.toml`; test the plugins, and give them explicit extension points.
- [ ] 🟢 Keep an `AGENTS.md`-style conventions file in the repository whose build and test commands are exactly what CI runs.
- [ ] 🔴 Give every feature flag an owner and an expiry date in a typed registry, and fail the build when one expires.
- [ ] 🟢 Keep pre-merge gates under five minutes; move anything slower to pre-release or nightly.
- [ ] 🔴 Run a minified release build against a real device as a release gate — R8 behaviour does not exist in debug builds.
- [ ] 🔴 Archive `mapping.txt` per `versionCode`; without it that release's crashes are permanently undecodable.
- [ ] 🔴 Write numeric halt criteria, the on-call owner, and the forward-hotfix path before a rollout starts, and segment metrics by version code and device model at every stage.
- [ ] 🔴 Pair every significant new code path with a server-side kill switch, and rehearse toggling it before you need it.
- [ ] 🔴 Make accessibility and localisation definition-of-done items with numeric criteria: 48 dp targets, 4.5:1 / 3:1 contrast, 200% font scale, `en-XA` and `ar-XB` pseudolocale passes, and RTL.
- [ ] 🔴 Treat flaky tests as defects with owners and deadlines; stop adding gates until the existing signal is trusted again.
- [ ] 🟠 Keep a tech-debt register with an interest estimate per item, and schedule at least one item per sprint.
- [ ] 🟢 After every incident, map it to a missing gate and add that gate; an action item that says "be more careful" means the analysis stopped too early.

---

**Previous:** [← 24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md) · **Index:** [README](README.md) · **Next:** [26 · Cheatsheet & Interview Bank →](26-cheatsheet-and-interview.md)
