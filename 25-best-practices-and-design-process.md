# 25 · Best Practices & Design Process

> Senior Android work is less about memorising APIs and more about choosing constraints early, making trade-offs explicit, and building a process that catches mistakes before users do.

**In this chapter:** [Master checklist](#master-best-practices-checklist) · [Designing an app](#designing-an-app-from-scratch) · [Designing a feature](#designing-a-feature) · [Designing a library](#designing-a-librarysdk) · [ADRs](#architecture-decision-records-adrs) · [Code review](#code-review) · [Team conventions](#team-conventions) · [Quality gates and release](#quality-gates-and-release-process) · [Accessibility and localisation](#accessibility-and-localisation-as-process) · [Anti-patterns](#common-organisational-anti-patterns) · [30/60/90 plan](#a-306090-self-improvement-plan)

---

## Master best-practices checklist

**In one line:** best practices are executable constraints: a good checklist is specific enough that a reviewer, test, or tool can say pass/fail.

| Tag | Meaning |
|---|---|
| 🔴 Hard rule | Correctness, security, reliability, or release risk. |
| 🟠 Judgement call | Allowed when documented. |
| 🟢 Do this | Current default. |
| 🔺 Rarely correct | Needs explicit justification. |

### Kotlin
*Source: [01 · Kotlin Language Deep Dive](01-kotlin-language-deep-dive.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Never use `lateinit var` for values that can be null or have known initialization order; use delegated `val` (`by lazy`, `by viewModels()`, etc.) |
| 🔴 | Mark all lambda parameters that execute inline as `crossinline`/`noinline`/`inline` explicitly; unmarked lambdas allocate a new object on every call |
| 🟠 | Prefer `value class` over type aliases for primitive domain IDs (`UserId`, `TraceId`); adds compile-time type safety without allocation overhead |
| 🔴 | `@JvmField`, `@JvmStatic`, `@JvmOverloads`, and property accessors are ABI changes in library modules; treat them with the same rigor as method signature changes |
| 🟢 | Scope extension functions to the receiver type that semantically owns the concept; avoid polluting global `kotlin.*` scope with project-specific extensions |
| 🔴 | Sealed hierarchies must be exhaustive `when` in production code; add an `else ->` branch only with an explicit `throw` or `error()` that names the unhandled variant |

### Coroutines and Flow
*Source: [03 · Coroutines and Flow](03-coroutines-and-flow.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Inject `CoroutineDispatcher` through the constructor, not as a default parameter value; tests must override dispatchers without reflection |
| 🔴 | Use `SupervisorJob` for sibling work that should not cancel each other; a plain `Job` in a scope cancels all siblings on the first child failure |
| 🔴 | Never catch `CancellationException` without immediately rethrowing it; swallowing it prevents structured cancellation from propagating |
| 🟠 | Prefer `callbackFlow { }` over a raw `Channel` for callback-to-Flow bridging; `callbackFlow` handles backpressure and lifetime automatically |
| 🟢 | Use `withTimeout` for calls to external systems; cancellation is the only safe recovery path from a stuck network or I/O operation |
| 🔴 | Never share a `MutableSharedFlow` or `MutableStateFlow` across modules through a public API; expose the read-only `Flow` or `StateFlow` interface |

### Jetpack Compose
*Source: [04 · Compose Internals and State](04-compose-internals-and-state.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Hoist all mutable state out of leaf composables to the nearest common owner; state inside a leaf is invisible to callers and not saveable |
| 🔴 | Pass `Modifier` as the last named parameter on every public composable; accept exactly one, apply it only to the outermost layout node |
| 🔴 | Never hold `Context`, `Activity`, or a View reference in a `State` variable; it will survive recomposition and cause a leak |
| 🟠 | Use `remember { derivedStateOf { } }` when computing derived state that should only recompose when the derived value changes, not on every source read |
| 🟢 | Annotate pure functions that read `@Stable`/`@Immutable` types as `@Composable` only when they need to recompose; non-composable helpers are cheaper |
| 🔴 | Use `LaunchedEffect(key)` for side effects scoped to composition; never launch coroutines in the composable body directly |

### Architecture and modularisation
*Source: [09 · Architecture and Modularization](09-architecture-and-modularization.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | UI layer must never import from the data layer directly; dependency direction is UI → domain → data |
| 🔴 | `ViewModel` must not hold `View`, `Activity`, `Fragment`, `Context`, or `Resources`; inject only `applicationContext` through `@ApplicationContext` |
| 🟠 | Use `SavedStateHandle` for ViewModel state that must survive process death; do not assume the ViewModel survives process recreation |
| 🟢 | Expose a single `UiState` sealed/data class per screen from `StateFlow`; avoid multiple independent `StateFlow`s that diverge under concurrent updates |
| 🔴 | Module dependency graph must be a DAG; circular module dependencies cause build failures and indicate a missing abstraction |
| 🟠 | Feature modules export a typed navigation key from `:feature:name:api`; the implementation lives in `:feature:name:impl` and is invisible to the `:app` module except through the key |

### Dependency injection (Hilt)
*Source: [10 · Dependency Injection](10-dependency-injection.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Never annotate objects that hold `Activity` or View references with `@Singleton`; scope to `@ActivityRetainedScoped` or shorter |
| 🟠 | Prefer `@Binds` over `@Provides` for interface-to-implementation bindings; `@Binds` is an abstract function and generates no additional bytecode |
| 🔴 | Use `@ApplicationContext` and `@ActivityContext` qualifiers everywhere; bare `Context` injection is ambiguous and causes scope errors |
| 🟢 | Scope components to the shortest lifecycle that satisfies their users; over-scoping creates hidden shared mutable state across unrelated features |
| 🔴 | In tests, use `@UninstallModules` + `@TestInstallIn` to replace production bindings; do not write code that bypasses the DI graph for testability |

### Data and persistence
*Source: [11 · Data and Persistence](11-data-and-persistence.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | All Room schema migrations must be tested with `MigrationTestHelper`; `fallbackToDestructiveMigration` is never acceptable in a production release |
| 🔴 | Expose `Flow<List<Entity>>` from DAOs for live queries; `suspend fun getAll(): List<Entity>` is a one-shot snapshot and will not update the UI |
| 🟠 | Wrap multi-step Room writes in `database.withTransaction { }`; a process kill mid-sequence without a transaction leaves corrupted state |
| 🟢 | Use `Jetpack DataStore` (proto or preferences) for non-relational config data; `SharedPreferences` has no type safety and blocks the main thread on first access |
| 🔴 | Use network-provided stable IDs as Room primary keys; auto-generated `@PrimaryKey(autoGenerate = true)` IDs break identity when data is re-synced |

### Networking and serialisation
*Source: [12 · Networking, Serialization, and Images](12-networking-serialization-images.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Certificate pinning must be regression-tested against planned cert rotation; a bad pin deployed in production blocks all traffic for affected users |
| 🔴 | Never perform network calls on the main thread; even `suspend` Retrofit functions block the calling thread if the dispatcher is `Main` |
| 🟠 | Centralise HTTP error mapping at the repository layer with a typed `Result`/`ApiError`; never let raw `HttpException` propagate to the ViewModel |
| 🔴 | Never log raw request/response bodies in production; use `HttpLoggingInterceptor.Level.BASIC` and explicitly redact PII before any logging |
| 🟢 | Use `@JsonClass(generateAdapter = true)` (Moshi) or `@Serializable` (kotlinx) rather than reflection-based adapters; reflection adapters fail silently under R8 without keep rules |

### Background work
*Source: [13 · Concurrency and Background Work](13-concurrency-and-background-work.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Use `WorkManager` for deferrable guaranteed work; do not keep a foreground service alive just to ensure work runs when the app is in background |
| 🔴 | Pass a unique tag to every `WorkRequest` and specify `ExistingWorkPolicy` explicitly; un-named enqueues can duplicate or silently disappear |
| 🟠 | `Data` payloads sent to Workers are capped at 10 KB; pass only primitive/string parameters and resolve complex data from the database inside `doWork()` |
| 🟢 | Return `Result.retry()` for transient errors with exponential backoff; `Result.failure()` marks the work permanently failed and it will not run again |
| 🔴 | Test Workers with `TestWorkerBuilder`; unit tests that mock WorkManager call sites are not sufficient — the Worker implementation itself must be tested |

### Performance
*Source: [14 · Performance and Memory](14-performance-and-memory.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Measure performance in release mode on a physical mid-range device; emulator timings do not represent production across your user base |
| 🔴 | Include a baseline profile in every production release; verified cold start is 30–40% faster with it than without on first launch after install |
| 🟠 | Annotate hot paths with `Trace.beginSection("tag")` / `endSection()`; Perfetto cannot attribute CPU time to application code without trace annotations |
| 🟢 | Treat startup as a metered budget agreed in a design doc; fail CI with `Macrobenchmark` if startup exceeds the agreed threshold in milliseconds |
| 🔴 | Enforce `StrictMode.ThreadPolicy.detectDiskReads().detectNetworkAccess()` in debug builds; every violation in staging is a production ANR waiting to happen |

### Memory
*Source: [14 · Performance and Memory](14-performance-and-memory.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | LeakCanary must be present in debug builds and its findings treated as blocking bugs; ignoring reported leaks normalises retention |
| 🔴 | Never reference the outer class from an anonymous inner class callback that outlives the outer object; use a `WeakReference` or a top-level function |
| 🟠 | Match decoded bitmap dimensions to the target view size before decoding; Coil/Glide do this automatically only when the target `ImageView` has a known measured size |
| 🟢 | Pool heavyweight objects (Paint, ByteArray, large Bitmap buffers) with `Pools.SynchronizedPool`; allocating them per frame causes GC jank |
| 🔴 | Unregister all listeners, callbacks, and `BroadcastReceiver`s whose lifecycle is shorter than their source; a missed unregister is an implicit `WeakReference` failure |

### Security and privacy
*Source: [18 · Security and Privacy](18-security-and-privacy.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Validate all inputs at the first public trust boundary: `:feature` public APIs, `BroadcastReceiver.onReceive`, deep-link parameters, and IPC `Bundle`s |
| 🔴 | Never store secrets in `BuildConfig`, `strings.xml`, cleartext `SharedPreferences`, or Logcat; use Keystore-backed encrypted storage |
| 🟠 | Disable cleartext traffic globally in `network_security_config.xml`; explicitly whitelist only the specific domains that require it, with an expiry comment |
| 🔴 | Authenticate before decrypting sensitive data; wrapping a key with user auth is ineffective if a separate screen can access decrypted output without auth |
| 🟢 | Call Play Integrity API before high-value server-side transactions, not on every launch; the verdict is meaningful at decision points, not as a passive monitor |

### Authentication and identity
*Source: [23 · Authentication and Identity](23-authentication-and-identity.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Never cache a decrypted access token beyond the duration of a single request; use an OS-backed secure store and decrypt on demand |
| 🔴 | Trigger token refresh proactively before expiry, not reactively on `401`; reactive refresh under concurrency generates multiple simultaneous refresh attempts |
| 🟠 | Use PKCE (`code_challenge_method=S256`) for every OAuth/OIDC mobile flow; the implicit flow is deprecated by RFC 8252 and is unsafe in mobile clients |
| 🟢 | Cover token expiry, network failure during refresh, and logout scenarios with unit tests against a fake token store; do not test these paths only with integration tests |
| 🔴 | A client secret committed to an Android APK is compromised; mobile apps are public-client OAuth clients and must never carry server secrets |

### Testing
*Source: [17 · Testing](17-testing.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Restore `SavedStateHandle` state in every ViewModel test that covers process-death paths; construct with `SavedStateHandle(mapOf("key" to value))` |
| 🔴 | Use `Turbine` for testing `Flow`; manual `collect` + coroutine jobs without structured assertions silently swallow emissions and time out unexpectedly |
| 🟠 | Mock only types you own; use real Room/Retrofit/WorkManager implementations in integration tests backed by a test database or WireMock server |
| 🟢 | Write one Roborazzi screenshot test per component variant: default, error/empty, loading, RTL layout, dark mode, and 200% font scale |
| 🔴 | Flag Robolectric tests that are known to diverge from device behaviour with a comment; they are a false confidence source for hardware-specific paths |

### Build and release engineering
*Source: [16 · Gradle, Build, R8, and Delivery](16-gradle-build-r8-delivery.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Never commit signing keystores, `local.properties`, or CI secrets to source control; use GitHub/pipeline secrets and `useInMemoryPgpKeys` for library signing |
| 🔴 | Pin the Gradle wrapper checksum in `gradle-wrapper.properties`; an unsigned wrapper is a supply-chain attack vector |
| 🟠 | Run `lint` with `checkReleaseBuilds = true`; errors in the release variant must block the release workflow |
| 🟢 | Derive `versionCode` from the CI build number deterministically; manual `versionCode` increments cause version collisions between build environments |
| 🔴 | Test the minified release build with a real consumer app before every library release; `publishToMavenLocal` plus an isolated consumer project is the minimum bar |

### Observability and crash triage
*Source: [15 · Crash, ANR, and Observability](15-crash-anr-and-observability.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Crash and ANR reporting must be active before any production traffic, including dark-launch builds; crashes during unreported rollouts are invisible |
| 🔴 | Never log PII in Crashlytics custom keys, breadcrumbs, or log statements; those fields are stored off-device and may be accessible to support teams |
| 🟠 | Adopt a structured analytics taxonomy (e.g. `screen_view`, `user_action`, `system_error`) from day one; unstructured event names cannot be queried consistently |
| 🟢 | Include feature-flag identifiers as custom dimensions in crash reports and performance traces; this is the only way to attribute regressions to specific rollout cohorts |
| 🔴 | Monitor ANR rate separately from crash rate; an ANR spike without a crash spike indicates main-thread blocking, database migration, or binder timeout |

### Accessibility
*Source: [05 · Compose UI, Performance, and Adaptive](05-compose-ui-performance-and-adaptive.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Every interactive element must expose a non-empty `contentDescription` or `semantics { contentDescription = "..." }`; TalkBack announces the value verbatim |
| 🔴 | Touch targets must be at least 48 × 48 dp; use `Modifier.minimumInteractiveComponentSize()` in Material 3 to enforce this |
| 🟠 | Do not apply `semantics { clearAndSetSemantics { } }` to navigation items, tabs, or FABs; accessibility services need the full semantic tree for those surfaces |
| 🟢 | Test with Switch Access independently from TalkBack; switch users navigate by focus order and are blocked by interactive elements without focus targets |
| 🔴 | Text contrast ratio must be ≥ 4.5:1 for body text, ≥ 3:1 for large text (≥ 18pt) and non-text UI elements; verify with the accessibility inspector and screenshot analysis |

### Library and API design
*Source: [24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | The `.api` baseline file must be committed and `apiCheck` must gate every PR; a `-` line on a non-experimental symbol in the diff is a binary break |
| 🔴 | Public `data class` types must not appear in stable library API; use an ordinary class with a factory/builder and explicit `equals`/`hashCode` |
| 🔴 | Every `const val` in a public API must be a deliberate, definitionally-stable constant; changing a `const val` breaks callers that inlined the old literal |
| 🟠 | Kotlin `explicitApi()` must be enabled for all published Kotlin modules; undeclared visibility defaults to `public` and expands the unintentional API surface |
| 🔴 | New public interface methods require a migration path (extension function or `DefaultImpls`) before they can be released; existing implementers will break otherwise |
| 🟢 | `consumerProguardFiles` must ship keep rules for any reflection/JNI/serialization pattern in the library; do not rely on every consumer to paste README rules |
| 🔴 | Maven Central requires: POM with `name`/`description`/`url`/`license`/`developers`/`scm`, sources jar, Dokka/Javadoc jar, PGP signature, and verified namespace |
| 🔴 | Use the Sonatype Central Portal (`central.sonatype.com`) for public Maven Central releases; OSSRH is end-of-life and should not be used for new libraries |
| 🟠 | Test the published AAR by consuming it from a separate project with `publishToMavenLocal()`; `flatDir` does not test metadata and hides transitive-dependency problems |
| 🔴 | Screenshot tests (default, dark, RTL, large font) must be included as release gates for UI component libraries; binary compatibility alone does not protect visual contracts |

### Localisation
*Source: [06 · App Components, Manifest, and Resources](06-app-components-manifest-resources.md)*

| Rule | Checklist item |
|---|---|
| 🔴 | Never concatenate localized strings; use `getString(R.string.template, arg1, arg2)` or `plurals` resources; concatenation produces untranslatable sentences |
| 🔴 | All user-visible strings must live in `strings.xml`; hardcoded string literals in source files are not sent to translators and cannot be pseudolocale-tested |
| 🟠 | Use ICU MessageFormat patterns (`{count, plural, one{# item} other{# items}}`) for plural and ordinal forms; `<plurals>` quantity strings fail for languages with more than two plural forms |
| 🟢 | Run pseudolocale builds (`en-XA` for expanded text/accents, `ar-XB` for RTL) before handing off to translation; they reveal layout truncation and RTL failures free of charge |
| 🔴 | Use `android:paddingStart`/`End` and `android:layoutGravity` `start`/`end` everywhere; `left`/`right` values are not mirrored in RTL and will trigger `RtlHardcoded` lint errors |

---

## Designing an app from scratch

**In one line:** design constraints, data contract, architecture, observability, and release path before painting screens.

```mermaid
flowchart TD
    A[Product framing] --> B[Non-functional requirements first]
    B --> C[Domain model and backend contract]
    C --> D[Architecture and module topology]
    D --> E[Tech-stack decision record]
    E --> F[Walking skeleton vertical slice]
    F --> G[Instrumentation from day one]
    G --> H[Release plan and staged rollout]
    H --> I[Operate, learn, iterate]
```

| Step | Decision | Observable gate |
|---|---|---|
| Product framing | Users, jobs-to-be-done, success metrics, constraints | Product brief. |
| NFR first | minSdk, offline, startup, size, privacy, a11y, form factors, l10n | Budgets and test matrix. |
| Domain/backend contract | IDs, pagination, errors, versioning, auth, caching | Contract tests. |
| Architecture | Chapter 09 guidance, module graph, navigation graph | ADR + dependency graph. |
| Tech stack | Table of choices and reasons | Decision record. |
| Walking skeleton | One vertical slice UI → VM → repo → network → DB | End-to-end test. |
| Instrumentation | Crash, analytics taxonomy, performance, flags | Dashboards. |
| Release | Tracks, staged rollout, kill switches, rollback | Runbook. |

### Tech-stack decision record

| Choice | Default | Reason | When different |
|---|---|---|---|
| UI | Compose + Material 3 | State-driven modern UI | Legacy SDK/View embedding. |
| Architecture | UDF + VM + repositories | Official guidance | Tiny prototype. |
| DI | Hilt | Android standard | KMP/manual/Koin need. |
| Persistence | Room + DataStore | Relational + prefs/proto | Pure cache/KMP. |
| Network | OkHttp + Retrofit/Ktor | Mature/observable | KMP may prefer Ktor. |
| Background | WorkManager | Deferrable guaranteed work | Foreground service for active user-visible work. |
| Testing | JUnit/Compose/Macrobenchmark/screenshots | Layered confidence | Rendering/game custom harness. |
| Build | Convention plugins + version catalog | Consistency | Small sample. |

---

## Designing a feature

**In one line:** a feature design doc turns ambiguity into reviewable decisions before code hardens them.

```mermaid
flowchart LR
    Problem --> Goals --> Constraints --> Proposal --> Alternatives --> Risks --> Review --> Slice[Shippable increments behind flags] --> Verify[Tests + telemetry + rollout]
```

````markdown
# Feature design: <feature name>

## Problem
<What user/business/technical problem are we solving? Include evidence.>

## Goals
- <Measurable goal 1>

## Non-goals
- <Out of scope>

## Constraints
- Users/devices:
- Offline/latency:
- Privacy/security/compliance:
- Accessibility/localisation:
- Release deadline/dependencies:

## Proposed design
### User experience
<Flow, states, errors, empty/loading, permissions, offline.>
### Architecture
<Modules, screens, ViewModels/state holders, repositories/use cases.>
### Data model
```kotlin
// Domain model sketch
```
### API changes
```http
GET /v1/example?cursor=<cursor>
```
### Migration/rollout
<Flags, staged rollout, kill switch, compatibility.>
### Telemetry
<Events, traces, redaction.>
### Testing strategy
<Unit, UI, screenshot/a11y, integration, performance, R8.>

## Alternatives considered
| Alternative | Why rejected |
|---|---|
| <A> | <Reason> |

## Risks / open questions / timeline
| Item | Owner | Date | Exit criteria |
|---|---|---|---|
| <item> | <owner> | <date> | <criteria> |
````

| Review etiquette do | Avoid |
|---|---|
| Review problem before solution | Bikeshedding names first. |
| Ask for alternatives | Treating proposal as inevitable. |
| Separate blockers from preferences | Vague dislike. |
| Record decisions in ADRs | Relitigating. |
| Invite backend/QA/a11y/security/release/support | Android-only review for cross-functional risk. |

---

## Completed technical design doc example

The template above is useful; what distinguishes good docs is filled-in specificity. Below is a completed example for a realistic Android feature.

---

# Feature design: Offline-capable notifications inbox

## Problem
Users who open the app with poor or no connectivity see an error screen where the notifications inbox should be. Support data shows 18% of inbox sessions result in an error, of which 60% are network errors. We lose re-engagement signals when users can't read stale notifications offline.

## Goals
- Show the last 50 read/unread notifications from cache within 200 ms of screen entry on any connectivity.
- Mark notifications read optimistically and sync on next connectivity.
- Keep disk footprint below 2 MB for notification data.

## Non-goals
- Real-time push while the app is not running (handled by FCM, out of scope).
- Notification content with media attachments (deferred to follow-up).

## Constraints
- **Users/devices:** minSdk 26; target form factors: phone and 7" tablet.
- **Offline/latency:** must render from cache if network unavailable; sync in background when network returns.
- **Privacy/security:** notification content may include PII; must not log notification body; encrypted at rest if device supports it.
- **Accessibility:** notification items must announce unread status to TalkBack; mark-read action must be accessible without long-press.
- **Release deadline:** flag-gated; Q3 feature freeze.

## Proposed design

### User experience
- On entry: LazyColumn renders notifications from cache immediately. A thin horizontal progress indicator signals background sync. On sync error, a non-blocking snackbar with a retry button. Empty state: full-screen illustration if no cache and no network.
- Swipe-to-dismiss marks a notification read immediately (optimistic). Undo snackbar for 3 seconds.

### Architecture
- **Module:** `:feature:inbox:impl` depends on `:feature:inbox:api` (typed nav key) and `:core:notifications`.
- **ViewModel:** `InboxViewModel` exposes `StateFlow<InboxUiState>` where `InboxUiState` is `sealed { Loading; Success(items: ImmutableList<NotificationItem>, syncing: Boolean); Error }`.
- **Repository:** `NotificationRepository` (`:core:notifications`) owns `NotificationDao` (Room) + `NotificationRemoteDataSource` (Retrofit).
- **Sync:** `NotificationSyncWorker` (WorkManager, `KEEP` policy, network constraint) fetches and upserts into Room; enqueued on first app launch and on notification received.

### Data model
```kotlin
@Entity(tableName = "notifications")
data class NotificationEntity(
    @PrimaryKey val id: String,
    val title: String,
    val body: String,
    val timestampEpochMs: Long,
    val isRead: Boolean,
    val type: String,   // "promo" | "transactional" | "system"
    val syncedAt: Long,
)
```

### API changes
```http
GET /v2/notifications?cursor=<cursor>&limit=50
Authorization: Bearer <token>

200 OK
{
  "items": [{ "id": "...", "title": "...", "body": "...", "timestamp": "...", "read": false }],
  "nextCursor": "..."
}

PATCH /v2/notifications/read
Authorization: Bearer <token>
{ "ids": ["..."] }
```

### Migration/rollout
- Feature flag `notifications_inbox_v2` gates the new screen; old inbox remains behind the old flag.
- Room migration from schema version 7 to 8 adds the `notifications` table; `MigrationTestHelper` test covers it.

### Telemetry
- `inbox_opened` with `{source: string, offline: boolean}`.
- `notification_read` with `{notification_type: string, latency_ms: long}`.
- No notification body or title logged.

### Testing strategy
- Unit: `NotificationRepository` with fake DAO and fake remote, covering pagination, deduplication, optimistic read-mark, and conflict resolution.
- Integration: WorkManager `TestWorkerBuilder` for `NotificationSyncWorker`.
- UI: Compose `composeTestRule` for loading, success, empty, and error states; screenshot test for default and unread badge variants.
- Minified sample: Retrofit + Room R8 rules tested in a separate consumer project.

## Alternatives considered

| Alternative | Why rejected |
|---|---|
| Firebase Realtime Database for inbox | Adds a heavyweight dependency for a read-mostly list; Room + REST is sufficient and simpler to test |
| Paging 3 library | Page boundaries complicate optimistic updates; we cap at 50 items so a simple `Flow<List<...>>` DAO query is adequate |
| In-memory cache only | Process death loses state; the explicit offline goal requires persistent storage |

## Risks / open questions / timeline

| Item | Owner | Date | Exit criteria |
|---|---|---|---|
| Encryption at rest on <API 28 devices | Platform team | Week 3 | Decision doc on whether to use SQLCipher or accept plaintext with reduced scope |
| Backend cursor pagination contract | Backend lead | Week 1 | Contract test passing with real staging endpoint |
| Notification body length variability | Design | Week 2 | Approved max-line and truncation designs for body text |

---

## Completed ADR example

---

# ADR-0042: Adopt Navigation 3 for all new Compose features

## Status
Accepted (2025-09)

## Context
The app is Compose-first. New screens use `ViewModel`s with typed arguments passed via `SavedStateHandle`. Navigation 2 (`NavController`) passes arguments as strings on the back stack, requiring manual serialization and making the navigation graph opaque. Two incidents in 2024 were caused by argument key mismatches between features. Navigation 3 (type-safe, backstack-as-state) was declared stable in mid-2025.

Navigation 3's back stack is a Kotlin `List<Any>` of typed keys; each screen receives its key directly. Feature API modules expose typed keys so the `:app` module composes them without knowing implementation details. `SavedStateHandle` integration allows process-death reconstruction from the key.

The existing `:feature:home`, `:feature:search`, and `:feature:account` use Navigation 2 and will not be migrated; new screens will use Navigation 3.

## Decision
All new Compose screens created after this ADR use Navigation 3. Features expose a typed navigation key from `:feature:<name>:api`. The `:app` module's top-level nav graph switches on key type. Navigation 2 screens are kept as-is; no mixed-graph adapter is introduced.

## Consequences

### Positive
- Typed keys replace string argument bundles; key mismatches are compile errors, not runtime crashes.
- Feature API/impl separation becomes the default; `:app` depends only on keys, not on composable implementations.
- Easier process-death testing: recreating the back stack is passing the serialized key list to `BackStack`, rather than re-navigating.

### Negative
- Mixed Nav2/Nav3 period: deep links currently targeting Nav2 destinations require an adapter or migration before they can target Nav3 screens.
- Navigation 3 is newer; team needs ramp-up on back-stack-as-state model.

### Neutral/operational
- Updated `AGENTS.md` to document navigation conventions.
- `lint` rule added to flag `NavController.navigate(route: String)` calls in new modules.

## Alternatives considered

| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| Stay on Nav2 + typed routes (Kotlin serializable routes from Compose Navigation 2.8) | Already known by team; incremental improvement | Still string-based under the hood for deep links; does not solve feature isolation | Insufficient for the feature API/impl pattern we want |
| Custom hand-rolled router | Maximum control; no Jetpack dependency | High maintenance; no Compose integration, no process-death support out of the box | Team size does not justify the maintenance overhead |

## Review date
2026-03

| Increment | Behind flag | Validation |
|---|---|---|
| API contract + fake UI | Yes | Contract tests. |
| Read-only vertical slice | Yes | UI + integration. |
| Write path | Yes | Idempotency/retry tests. |
| Offline/error states | Yes | Airplane/process death. |
| Rollout | Remote flag | Telemetry + staged rollout. |

---

## Designing a library/SDK

**In one line:** audience and contract first; implementation second; publication and support model always. See [24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md).

```mermaid
stateDiagram-v2
    [*] --> Sample
    Sample --> APIReview
    APIReview --> Alpha
    Alpha --> Beta
    Beta --> Stable
    Stable --> Deprecated
    Deprecated --> Removed
```

| Stage | Gate |
|---|---|
| Audience | Kotlin, Java, internal, public, partner? |
| Contract | Binary/source/behavior documented. |
| Sample | README has 5-line usage. |
| API review | `.api` diff, KDoc, Java, R8, resources. |
| Alpha | Opt-in, changelog, feedback. |
| Beta | No casual renames. |
| Stable | Support and deprecation policy. |
| Deprecation | ReplaceWith + migration guide. |

---

## Architecture Decision Records (ADRs)

**In one line:** an ADR preserves why a decision was made, so future engineers can change it consciously.

```markdown
# ADR-0001: <Decision title>

## Status
Proposed | Accepted | Superseded | Deprecated
## Context
<Forces, constraints, incidents, product goals.>
## Decision
<Decision in one or two paragraphs.>
## Consequences
### Positive
- <Benefit>
### Negative
- <Cost>
### Neutral/operational
- <Tooling/process/doc impact>
## Alternatives considered
| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| <A> | <Pros> | <Cons> | <Reason> |
## Review date
<date>
```

```markdown
# ADR-0042: Adopt Nav3 for new Compose features

## Status
Accepted
## Context
The app is Compose-first and new features need typed navigation keys, process-death state handling, and clearer feature API/implementation boundaries.
## Decision
New Compose features expose typed navigation keys from `:feature:<name>:api` and implement screens in `:feature:<name>:impl` using Navigation 3. The app module owns the top-level graph.
## Consequences
Positive: stronger boundaries and typed contracts. Negative: mixed Nav2/Nav3 migration period.
## Alternatives considered
Stay on Nav2: stable but legacy for new baseline. Custom router: maximum control but high maintenance.
```

---

## Code review

**In one line:** humans review design, risk, and user impact; automation reviews formatting, lint, API diffs, and mechanical checks.

| Area | Question |
|---|---|
| Lifecycle | Does state survive rotation/process death? |
| Leaks | Any Activity/View context retained? |
| Main thread | Disk/network/crypto/JSON on main? |
| Permissions | Denial and rationale path tested? |
| Insets | Edge-to-edge/IME handled? |
| Predictive back | Modern APIs used? |
| Accessibility | Labels, roles, touch targets, contrast, focus? |
| Localisation | No hardcoded/concatenated strings? |
| R8 | Release-minified path works? |
| Tests | Risky path covered? |
| Security | Inputs validated and no PII logs? |
| Observability | Events/traces redacted? |
| Build | Version catalog/convention? |
| Performance | Budgets preserved? |

```markdown
## Android PR checklist
- [ ] Linked design doc/ADR or explained small reversible change.
- [ ] Tested configuration change and process death where relevant.
- [ ] Checked main-thread work with StrictMode/traces where risky.
- [ ] Checked accessibility labels, roles, touch targets, contrast, focus.
- [ ] Checked localisation: strings, plurals, RTL, pseudolocale/long text.
- [ ] Added/updated tests for riskiest behavior.
- [ ] Ran smallest relevant validation and pasted results.
- [ ] Considered R8/consumer rules if reflection/serialization/JNI changed.
- [ ] Updated docs/release notes/migration notes if behavior changed.
- [ ] Added telemetry/redaction and rollout/kill-switch plan for risky changes.
```

### Android code-review checklist — organised by risk area

Use these questions at review time. Each is a check the reviewer asks, not a template to tick mechanically.

**🔴 Lifecycle and leaks**
- Does the change create, store, or pass an `Activity` or `View` reference to a scope that outlives it?
- Is there a coroutine launched in a non-structured scope (`GlobalScope`, `lifecycleOwner.lifecycle.coroutineScope` with a `DESTROYED` state bug)?
- Are all `BroadcastReceiver`, `ContentObserver`, listener, and callback registrations paired with corresponding unregistrations?
- Does any `ViewModel` hold a `Fragment`, `Activity`, or `Context` reference beyond `applicationContext`?

**🔴 Main-thread work**
- Is there any disk read/write, JSON parsing, Protobuf decoding, cryptographic operation, or network call that could execute on `Dispatchers.Main`?
- Does the diff add any `runBlocking` call on the main thread?
- Are database queries or `SharedPreferences` reads wrapped in `withContext(Dispatchers.IO)`?

**🔴 Process death and state restoration**
- If the screen has form input or navigation state, is it stored in `SavedStateHandle`, `DataStore`, or `Room`?
- Are there tests that explicitly construct the ViewModel with `SavedStateHandle(mapOf(...))` containing a saved value?
- Does the feature work if the app process is killed and the user returns from the system back stack?

**🟠 Permissions**
- Are new permissions declared in the manifest necessary for the changed feature, or are they inadvertently added by a library?
- Is the permission request flow tested for permanent denial and rationale display?
- Are `READ_CONTACTS`, `CAMERA`, `LOCATION`, or other dangerous permissions behind the minimum required scope?

**🟠 Insets and edge-to-edge**
- Does the changed screen apply `WindowInsets` correctly so the system bars do not clip content?
- Is the IME inset handled so the keyboard doesn't overlap input fields or action buttons?
- Has the change been checked on a device with a gesture nav bar vs button nav bar?

**🟠 Accessibility**
- Do all new interactive elements have `contentDescription` or `semantics { contentDescription = "..." }`?
- Do custom touch targets meet 48 × 48 dp minimum, enforced by `minimumInteractiveComponentSize`?
- Is focus order correct for screen readers (tested with TalkBack or `composeTestRule.onRoot().captureToImage()` semantics)?
- Does any new icon-only button use `IconButton` with a `contentDescription` rather than a bare `Icon`?

**🟠 Hardcoded strings**
- Are there any user-visible string literals in Kotlin/Compose source that should be in `strings.xml`?
- Are string format operations using `getString(R.string.x, arg)` rather than Kotlin string interpolation on localized text?
- Are plural forms using `<plurals>` resources rather than `if (count == 1) "item" else "items"`?

**🔴 R8 and keep rules**
- Does the diff add a new class accessed through reflection, `Class.forName`, `@Keep`, or annotation processing?
- Are new Retrofit/Moshi/kotlinx-serialization model types annotated correctly (`@JsonClass(generateAdapter = true)` or `@Serializable`)?
- If a new `consumerProguardFiles` or `proguard-rules.pro` rule was added, is it scoped as narrowly as possible?

**🔴 Test coverage of the risky path**
- Is the new/changed behavior covered by at least one unit test that can fail independently of the device?
- If the path involves `Flow`, is it tested with `Turbine` rather than `runCurrent` + manual `collect`?
- Is there a screenshot or UI test for the changed composable if it is a visual component?

---

## Release runbook

**Scope:** an app release from `main` → staged rollout → 100%. Adapt percentages for hotfixes (start at 0.5% or revert-first).

### Phase 0 — Pre-release gate (blocking)

| Check | Command / location | Pass condition |
|---|---|---|
| All unit tests | `./gradlew testReleaseUnitTest` | Zero failures |
| Instrumented tests | CI emulator matrix | Zero failures |
| Lint (release flavor) | `./gradlew lintRelease` | Zero errors |
| API check (library) | `./gradlew apiCheck` | No unexpected diff |
| Screenshot baseline | Roborazzi / CI artifact | Zero unexplained diffs |
| Macrobenchmark startup | CI perf runner | Within agreed budget |
| R8/minified smoke | Separate consumer project | No crashes |
| Play pre-launch report | Play Console | No new blocking issues |
| Security/privacy checklist | Sign-off doc | Signed by engineering lead |
| Release notes drafted | CHANGELOG / store listing | Reviewed by PM |
| Kill switches verified live | Remote config console | Confirmed off/default |

### Phase 1 — Internal (team devices, ~1–5 users)

- **Duration:** 1–2 days.
- **Purpose:** validate signing, metadata, Play Console ingestion, crash/ANR dashboard connectivity, and flag availability.
- **Halt criteria:** any crash, data loss, or build validation failure.

### Phase 2 — Closed testing (trusted testers, up to 200 users)

- **Duration:** 2–3 days.
- **Purpose:** validate core journeys on real devices, catch device-specific regressions, confirm telemetry flows.
- **Halt criteria:** crash rate > 1%, any data-loss report, support escalation on a new behaviour.

### Phase 3 — Canary rollout (1% of production)

- **Duration:** 24 h minimum.
- **Key metrics to watch every 2–4 h:**
  - Crash-free session rate: halt if drops > 0.5% below release baseline.
  - ANR rate: halt if > 0.47% of daily sessions (Play Vitals "bad behaviour" limit).
  - Core-journey conversion (checkout / sign-in / etc.): halt if regresses > 5% relative.
  - Startup time P95: halt if > 10% worse than previous release baseline.
- **Halt action:** pause rollout immediately; do **not** increase percentage while investigating.

### Phase 4 — Staged ramp (5% → 25% → 50%)

- **Hold time at each step:** minimum 24 h; longer if vitals data is thin.
- **Same halt criteria as Phase 3.**
- At 25%, segment by Android version, OEM, and network type; regressions on specific segments are just as serious as aggregate regressions.

### Phase 5 — Full rollout (100%)

- Monitor for a further 48 h with the same dashboard set.
- **Confirm:** crash-free and ANR rates stable; startup P95 stable; no anomalous support-ticket spike.

### Hotfix path

1. **Immediately:** pause or halt the staged rollout in Play Console before doing anything else.
2. If a kill switch covers the regressed behaviour, toggle it off and confirm metrics stabilise.
3. Cherry-pick the fix to the release branch; re-run Phase 0 gates.
4. Submit hotfix as a new version; restart staged rollout from 1%, not from where it was paused.
5. Post a blameless post-mortem within 48 h if the bug reached ≥ 5% rollout.

---

## Designing X: three worked walkthroughs

### Designing a feature — notifications inbox

*Follows the process from [Designing a feature](#designing-a-feature) above.*

**Step 1 — Problem:** 18% of inbox sessions fail with a network error. Goal: show stale content within 200 ms on any connectivity.

**Step 2 — Constraints identified before code:** minSdk 26, offline-first, PII must not appear in logs, encrypted at rest preferred, accessibility unread state visible to TalkBack.

**Step 3 — Architecture decision:** `NotificationRepository` owns Room DAO + Retrofit remote source. ViewModel exposes a sealed `InboxUiState`. Background sync via `WorkManager` with network constraint and `KEEP` policy. See the completed design doc above for full detail.

**Step 4 — Shippable increments, each behind flag `notifications_inbox_v2`:**
1. DAO + repository + WorkManager sync (no UI, confirmed by integration test).
2. Read-only inbox screen rendering from cache (screenshot test + manual).
3. Optimistic mark-read with undo snackbar.
4. Full flag rollout.

**Step 5 — Telemetry confirms goals:** `inbox_opened{offline=true}` events show stale content delivered in < 150 ms p50 after flag reaches 25%.

---

### Designing an app from scratch — travel companion app

**Step 1 — Product framing:** users plan and execute international trips; success = itinerary viewed offline, no content loss on process death.

**Step 2 — Non-functional requirements first (not UI):**
- minSdk 26; offline required for trips in progress; startup < 800 ms cold.
- Privacy: no PII in logs; trip data local-only unless user opts into cloud backup.
- Accessibility: full TalkBack support; RTL (Arabic/Hebrew destination content).
- Form factors: phone + 7" tablet (adaptive layout).

**Step 3 — Domain model and API contract:** `Trip`, `Day`, `Activity`, `Place` with stable UUIDs; API owned by a separate team; contract tests written before any screen work.

**Step 4 — Tech-stack ADR:** Compose + Material 3 (new app, no legacy View), Hilt, Room + DataStore, OkHttp + Retrofit, WorkManager for offline sync, Macrobenchmark for startup gate.

**Step 5 — Walking skeleton:** `TripListScreen` → `TripListViewModel` → `TripRepository` → Room DAO. One end-to-end test passes before any other screen exists. Crash/ANR reporting active from day one.

**Step 6 — Release plan:** internal track for first two sprints; staged rollout from canary when core journeys are tested.

---

### Designing a library/SDK — device analytics library

**Step 1 — Audience and constraints:** public SDK; consumed by Kotlin and Java apps; minSdk 21; must not require any permission; must not increase app startup by > 50 ms.

**Step 2 — API design first, implementation second:**
```kotlin
// README call site written before any class exists
val analytics = DeviceAnalytics.create(context.applicationContext)
analytics.record(DeviceEvent.ScreenView("ProductDetail"))
```

**Step 3 — Binary-compatibility policy:** `@RequiresOptIn` experimental marker for all 1.x APIs; stable policy activates at 1.0. `binary-compatibility-validator` gates every PR. `data class` avoided in public API; factory-style value objects used instead.

**Step 4 — Shipped lint rule:** `WrongContextDetector` (see the [Custom lint rule](#shipping-a-custom-lint-rule-with-your-library) section above) packaged via `lintPublish` to block Activity context at consumer call sites.

**Step 5 — Publication and support model:** Central Portal publishing on every tag; sources + Dokka Javadoc; semantic versioning with clear breaking-change policy; CHANGELOG maintained; demo app in the repo; minified sample app as CI gate.

---

## Team conventions

**In one line:** conventions are an API for contributors; write them down and enforce mechanically.

| File | Practice to copy |
|---|---|
| `D:\Repos\nowinandroid\AGENTS.md` | Project summary, architecture, modules, commands, tests, CI. |
| `D:\Repos\Android\.github\copilot-instructions.md` | Workflow rules and documentation precedence. |
| `D:\Repos\backpack-android\.github\copilot-instructions.md` | Accessibility, API, tokens, tests, docs, demo app. |
| `D:\Repos\nowinandroid\build-logic\convention\` | Convention plugins for SDK/lint/devices/features. |
| `D:\Repos\nowinandroid\gradle\libs.versions.toml` | Central version/plugin catalog. |

- [ ] **Module/package naming:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Resource prefixes:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Version catalog discipline:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Branch/trunk strategy:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Conventional commits:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **PR templates:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **CODEOWNERS:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Feature flag lifecycle:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Tech-debt register:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Onboarding docs:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **AGENTS/copilot-instructions file:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Dependency update cadence:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Release roles:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Security review triggers:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Accessibility DOD:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Localisation DOD:** documented, owned, and enforced by tooling or CODEOWNERS.

### Convention plugin worked example

Convention plugins are the Android-idiomatic answer to copy-pasted Gradle configuration. Here is a minimal but complete `AndroidLibraryConventionPlugin` modelled on Now in Android's `build-logic`:

```kotlin
// build-logic/convention/src/main/kotlin/AndroidLibraryConventionPlugin.kt
import com.android.build.gradle.LibraryExtension
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure

class AndroidLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) {
        with(target) {
            with(pluginManager) {
                apply("com.android.library")
                apply("org.jetbrains.kotlin.android")
                apply("org.jetbrains.kotlinx.binary-compatibility-validator")
            }

            extensions.configure<LibraryExtension> {
                compileSdk = 37
                defaultConfig {
                    minSdk = 21
                    // Resource prefix prevents resource name collisions between modules
                    resourcePrefix = path.split(":").drop(1)
                        .joinToString("_") { it.replace("-", "_") } + "_"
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
                    htmlReport = true
                }
            }
        }
    }
}
```

```kotlin
// build-logic/convention/build.gradle.kts — register the plugin
gradlePlugin {
    plugins {
        register("androidLibrary") {
            id = "myapp.android.library"
            implementationClass = "AndroidLibraryConventionPlugin"
        }
    }
}
```

Any library module then just applies one line:
```kotlin
// :core:network/build.gradle.kts
plugins { alias(libs.plugins.myapp.android.library) }
```

All SDK levels, lint config, resource prefix policy, and ABI gating are enforced automatically without each module repeating them. To change the `compileSdk` across all 40 modules, you change one line in `AndroidLibraryConventionPlugin`.

### Feature-flag lifecycle

Feature flags are not set-and-forget. They are temporary instruments; a flag that lives permanently doubles the testing surface and reasoning complexity of every code path it guards.

| Lifecycle stage | Owner | Gate |
|---|---|---|
| Created | Feature engineer | Flag name follows naming convention; default value documented; expiry date set in tracking ticket |
| Development | Feature engineer | All code paths behind flag; rollout plan written before PR is merged |
| Alpha/canary | Feature engineer + PM | Flag enabled for ≤ 5%; telemetry confirming user behaviour is wired |
| Full rollout | PM + engineer | Flag stable at 100% for ≥ 2 weeks with no regressions |
| **Cleanup** | Feature engineer | Old code path removed; flag deleted from remote config; tests updated; tracking ticket closed |
| Kill switch | Platform/infra | Permanent; documented; tested in runbook; reviewed quarterly |

**Cleanup is the most skipped step.** To enforce it:
1. Set a `flag_expiry` field in your feature flag system.
2. Add a lint rule or CI check that fails if code references a flag older than the expiry date.
3. Make flag cleanup a sprint commitment, not a "nice to have".
4. Treat an uncleaned flag as a bug: open a ticket with `P2` severity.

```kotlin
// Example: flag usage should reference a constant, not a string literal,
// so the lint rule can grep for flag names and compare against an expiry registry.
object FeatureFlags {
    const val NOTIFICATIONS_INBOX_V2 = "notifications_inbox_v2"  // expires: 2025-12
    const val OFFLINE_MAPS           = "offline_maps"             // expires: 2026-03
}
```

---

## Quality gates and release process

**In one line:** pre-merge gates protect main; pre-release gates protect users; post-release gates protect trust.

| Gate | Pre-merge | Pre-release |
|---|---|---|
| Format/static | Always | Re-run. |
| Unit tests | Changed modules | Full suite. |
| Instrumented | Risk-based | Critical journeys. |
| Screenshots | Changed UI | Full visual contract. |
| API check | Every library PR | Release baseline. |
| Security/privacy | Triggered | Checklist. |
| Performance | Risk-based | Startup/frame/size baseline. |
| Play pre-launch | Usually no | Yes. |

| Google Core App Quality pillar | Actionable gate |
|---|---|
| Value | Core journeys work, offline/error states clear. |
| Delight | Fast startup, smooth UI, adaptive layouts. |
| Premium devices | Large screens/foldables/high refresh/hardware. |
| Safety | Permissions minimal, data transparent, crashes/ANRs below thresholds. |

### Quality gates in depth

**Pre-merge gates** protect `main` and must complete in under 5 minutes to avoid creating a context-switch bottleneck. The cost of a slow pre-merge gate is developers batching commits or circumventing CI.

Minimum pre-merge gate set:
1. Lint (all modules, `checkReleaseBuilds = true`)
2. Unit tests for changed modules (`./gradlew testReleaseUnitTest --rerun-tasks` on affected modules only via Gradle task graph)
3. API check for library modules
4. Screenshot diff for any composable in the changed set

**Pre-release gates** can take 20–40 minutes because they run once per release candidate, not per commit.

Additional pre-release checks:
- Full instrumented test matrix (API 28, 31, 34 minimum; add OEM if you have known OEM bugs)
- Macrobenchmark startup regression against the previous release baseline
- Play pre-launch report on an actual device (Firebase Test Lab or equivalent)
- Minified consumer app build

**Post-release gates (monitoring)** are automated dashboards rather than blocking checks:
- Firebase Crashlytics / Play Vitals: crash-free sessions %, ANR rate %; alert threshold 0.5% above baseline.
- Startup P50/P95: alert if > 10% regression.
- Core-journey conversion funnel: alert if > 5% regression.
- Weekly technical-debt review: new LeakCanary findings, new lint suppressions, new `TODO(JIRA-*)` comments.

The `## Android Vitals halt thresholds` are absolute limits; your custom alert thresholds should be tighter to catch regressions before you reach the Play "bad behaviour" limit.

| Stage | Percentage | Observation | Halt criteria |
|---|---|---|---|
| Internal | team | 1-2 days | Any blocker/data loss. |
| Closed | testers | 2-3 days | Crash/ANR/support blocker. |
| Canary | 1% | 24h | Crash-free/vitals/KPI regression. |
| Ramp | 5→25→50% | 24h each | Threshold breach. |
| Full | 100% | ongoing | Hotfix if severe. |

**Android Vitals halt thresholds (Play Console "bad behaviour" limits):** crash rate >1.09% of daily sessions, ANR rate >0.47% of daily sessions. Also watch startup-time regressions and excessive wake-locks. Halt criteria must be agreed in writing before rollout begins — not decided reactively. Hotfix process: revert flag or halt rollout first, then fix, then re-stage from Canary.

```mermaid
flowchart LR
    Merge-->Nightly-->Internal-->Prelaunch-->Canary[1%]-->Ramp[5/25/50]-->Full[100]
    Canary-->Halt[Halt + hotfix]
    Ramp-->Halt
    Full-->Monitor
```

---

## Accessibility and localisation as process

**In one line:** accessibility and localisation fail when treated as end-of-sprint tasks.

| Process point | Accessibility | Localisation |
|---|---|---|
| Framing | Assistive-tech users and success paths | Supported locales/legal copy. |
| Design | Contrast (≥4.5:1 text, ≥3:1 UI), 48 dp touch targets, focus order, semantics | Expansion, plurals, RTL. |
| Implementation | Semantics/View labels/Switch Access | Resources/format APIs/no concatenation. |
| Testing | TalkBack, Switch Access, font scale 200%, automated checks | Pseudolocale `en-XA` (stretched LTR), `ar-XB` (RTL), long text, RTL layouts. |
| Release | A11y bugs triaged as quality bugs | Translation complete. |

### Accessibility audit workflow

Running TalkBack once before release is not an audit. A structured audit covers:

1. **Focus traversal:** Navigate the entire screen with TalkBack swiping left/right. Every interactive element must receive focus in a logical reading order. Elements that should be skipped (decorative icons, containers) must not receive focus.
2. **Role announcements:** Long-press each interactive element and verify TalkBack announces the correct role ("button", "checkbox", "switch") and state ("checked", "expanded").
3. **Custom actions:** Swipe-to-dismiss, pull-to-refresh, and drag-to-reorder are unreachable by default; they must be exposed via `CustomAction` semantics or replicated as a secondary interactive element.
4. **Switch Access scan:** Enable Switch Access with two-switch scanning. Every interactive element must be highlighted; no element must be trapped (unreachable to advance past).
5. **Large text (200%):** Enable font scale 200% in Accessibility settings. Text must not clip, truncate unexpectedly, or overlap other elements.
6. **Contrast:** Use the Accessibility Scanner or the Compose accessibility testing utilities to verify contrast ratio for every text/icon/UI element pair.

File findings as bugs with the same P-level as visual bugs of comparable severity.

### Localisation audit workflow

1. **Pseudolocale en-XA:** build with `adb shell setprop persist.sys.locale en-XA`. All strings should be visible as accented expanded versions. Any truncated text is a layout bug.
2. **Pseudolocale ar-XB:** switch to RTL mode. Verify that all layouts mirror correctly: leading icons are on the right, chevrons point left, progress indicators fill right-to-left.
3. **Long strings:** request a "worst case" translation set from the localization team before the final UI handoff. German and Finnish typically produce 30–40% longer strings than English; Finnish URLs and compound words do not break on spaces.
4. **Plural forms:** test with quantities 0, 1, 2, and 11 (Arabic has six plural forms; Russian has four). Verify the correct plural form appears.
5. **Dynamic RTL content:** if the app displays user-generated content that may be Arabic, Hebrew, or other BiDi scripts, verify that RTL runs are rendered with `Bidi.REORDERING_DEFAULT` and that LTR UI chrome does not interfere.

---

### Technical communication: writing that moves work forward

The best engineers at senior and staff level write clearly. Ambiguous writing defers decisions; clear writing compresses them.

| Document type | Purpose | Success signal |
|---|---|---|
| Design doc | Align on approach before writing code | Reviewer can reproduce the decision without asking questions |
| ADR | Record why; enable future change | Team cites it two years later to understand a constraint |
| Post-mortem | Identify systemic fix; not blame | Action items closed; the class of bug did not recur |
| Runbook | Enable anyone to operate the system | On-call engineer who never saw the feature can execute it |
| PR description | Inform reviewer; reduce back-and-forth | Reviewer approves without asking "why does this change do X?" |
| CHANGELOG entry | Inform users | User can decide whether to upgrade without reading the diff |

**Anti-patterns to avoid:**
- Writing a design doc that is just code: "We will add a `NotificationViewModel` that calls `notificationRepository.getAll()`". This describes implementation, not design decisions or trade-offs.
- Writing a post-mortem that names an individual as the root cause: root causes are always systemic (missing gate, unclear contract, insufficient testing) not personal.
- PR descriptions that just say "fixes the thing": reviewers must read the full diff without context; approval becomes slow or rubber-stamp.

Pair writing and code: the best PR descriptions are written before the code is submitted, as a commitment of intent that reviewers can verify. The best design docs are written before implementation begins, not after.

---

## Common organisational anti-patterns

**In one line:** process debt becomes technical debt, then product risk.

| Anti-pattern | Symptom | Countermeasure |
|---|---|---|
| We will fix performance later | Budgets missing | Set budgets in design doc. |
| No dependency graph owner | Random transitives/cycles | CODEOWNERS + convention owner. |
| Snowflake build config | Modules differ | Convention plugins. |
| Tests after deadline | Untestable design | Test strategy in design. |
| Flaky tests tolerated | CI loses trust | Owner + deadline. |
| Flags never cleaned | Permanent complexity | Expiry + cleanup. |
| Monolith `:app` | Slow/unclear ownership | Feature/core modules. |
| Architecture astronautics | Too many abstractions | Walking skeleton. |
| Design system as screenshots | No governance | Standards + lint + snapshots. |
| Release hero culture | One person can ship | Runbooks + rehearsals. |
| Accessibility as QA task | A11y bugs found late in cycle | A11y in definition of done and design review. |
| Localisation handoff at feature-complete | Strings locked, no time for review | Translation slots planned alongside dev; pseudolocale CI gate from day one. |
| "The API is stable because it compiles" | No ABI gate in CI | `binary-compatibility-validator` on every PR. |
| ADRs exist but nobody reads them | Decisions relitigated | ADR index in README; link ADRs from PR descriptions that reference them. |
| Convention plugins too abstract | Teams work around them | Expose explicit extension points; do not over-DSL. |
| Review comments as design feedback | Designs happen in PRs | Require design doc for cross-team or risky features before a PR is opened. |
| Tech-debt register exists but is never scheduled | Debt only grows | One debt item per sprint minimum; gated by severity and proximity to affected code. |
| "Good enough for now" caching | No cache invalidation strategy | Caching policy (TTL, eviction, conflict resolution) documented before shipping. |

---

## Library release runbook

**Scope:** a library or SDK release from a stable API baseline to a published, immutable Maven Central artefact. Differs from an app runbook in that there is no staged rollout percentage — once published, the version is globally available.

### Phase 0 — Pre-release gates (all blocking)

| Check | Command | Pass condition |
|---|---|---|
| API baseline | `./gradlew apiCheck` | No `-` lines on non-experimental symbols |
| Lint | `./gradlew lintRelease` | Zero errors |
| Unit tests | `./gradlew testReleaseUnitTest` | Zero failures |
| Screenshot baselines | Roborazzi CI | Zero unexplained diffs |
| Minified consumer smoke | Separate consumer project, release build | No `ClassNotFoundException` or R8 crash |
| POM metadata review | `generatePomFile*` task output | `name`, `description`, `url`, `license`, `developer`, `scm` all present |
| CHANGELOG drafted | CHANGELOG.md | Covers all user-visible changes since last release |
| Migration guide | docs/ | Present if any API was deprecated or changed |
| Signature key available | CI env vars | `SIGNING_KEY` and `SIGNING_PASSWORD` set in GitHub Secrets |
| Namespace verified | Central Portal account | Group ID listed under verified namespaces |

### Phase 1 — Publish to staging

```bash
# Tag the release
git tag v1.2.0
git push origin v1.2.0
```

CI runs `publishAndReleaseToMavenCentral`. Monitor the deployment at <https://central.sonatype.com/publishing/deployments>.

**Expected transition:** PENDING → VALIDATING → VALIDATED → PUBLISHING → PUBLISHED.

If status is FAILED, inspect the error. Common causes:
- Missing POM field (`<url>` or `<license>` absent).
- PGP key not uploaded to a public keyserver.
- Artifact checksum mismatch (usually from a partial upload; drop and re-upload).
- Group ID not matching a verified namespace.

### Phase 2 — Post-publication verification

1. Wait 10–20 minutes after PUBLISHED status.
2. Resolve from `mavenCentral()` in a fresh consumer project (no `mavenLocal()`):
   ```kotlin
   // consumer build.gradle.kts
   repositories { mavenCentral() }
   dependencies { implementation("com.example:device-analytics-android:1.2.0") }
   ```
3. Confirm sources and Javadoc jars are navigable in the IDE.
4. Confirm the `binary-compatibility-validator` `.api` file reflects the published ABI.

### Phase 3 — GitHub release

Create a GitHub release from the tag with:
- The CHANGELOG section for this version.
- The `.aar` artifact attached.
- A link to the Maven Central page.

### Rollback / hotfix

Maven Central coordinates are immutable; you cannot retract a published version. If a critical bug is found:
1. File `1.2.1` immediately; prepare and ship the fix using this same runbook.
2. Add a deprecation notice to the `1.2.0` POM if consumers can detect it programmatically.
3. Announce through the same channels used for the original release.
4. Document the incident in a post-mortem linked from the CHANGELOG.

---

## Senior-engineer self-audit checklist

Use this quarterly to identify growth areas. Items marked 🔴 are blockers for staff-level impact.

### Technical depth
- [ ] 🔴 Can explain from memory how `kotlinx.coroutines` structured cancellation propagates across a `SupervisorJob` boundary, including `CancellationException` handling.
- [ ] 🔴 Can read a `binary-compatibility-validator` `.api` diff and identify every breaking change type without looking up documentation.
- [ ] 🟠 Can write a correct `Room` migration with a foreign-key constraint change and test it with `MigrationTestHelper`.
- [ ] 🟠 Has debugged an ANR in production using a Perfetto trace and a Vitals report, not just a stack trace.
- [ ] 🟢 Has shipped a baseline profile and measured the startup improvement with `Macrobenchmark` before and after.

### Process and design
- [ ] 🔴 Has written a technical design doc that changed the implementation approach after review.
- [ ] 🔴 Has owned a staged rollout, halted it based on a Vitals regression, and shipped a hotfix.
- [ ] 🟠 Has written an ADR that was cited in a future decision or code review.
- [ ] 🟠 Has turned a repeated code-review comment into a lint rule, convention plugin, or automated gate.
- [ ] 🟢 Has run an accessibility pass (TalkBack + Switch Access) on a shipped feature and filed findings.

### Leadership and communication
- [ ] 🔴 Has facilitated a design review that productively questioned the alternatives section, not just the proposed design.
- [ ] 🟠 Has written a blameless post-mortem that identified a systemic fix rather than attributing the incident to individual error.
- [ ] 🟠 Has mentored someone through their first release, first incident response, or first library publication.
- [ ] 🟢 Has proposed and tracked a quality metric (crash rate, ANR rate, startup P95, test coverage of critical path) over at least two releases.

---

## A 30/60/90 self-improvement plan

**In one line:** improve by building one observable habit per month: measure, design, then lead.

### Days 1–30 · Measure and understand

- **Day 1:** Profile the app's cold-start trace in Perfetto on a mid-range device. Identify the three slowest spans and record their names and durations.
- **Day 3:** Run `./gradlew lintRelease` and read every warning, not just errors. File a ticket for any finding you can't immediately explain.
- **Day 5:** Read the module dependency graph (use `./gradlew :app:dependencies` or the Gradle build scan). Identify any circular dependency or unexpected transitive.
- **Day 7:** Read chapter 09 (Architecture). Apply the data-flow diagram to one existing feature and note where UI depends on data directly.
- **Day 10:** Enable `StrictMode.ThreadPolicy.detectAll()` in debug. Run the core user journey and count violations.
- **Day 12:** Attach LeakCanary. Navigate through the main five screens. Investigate any leak LeakCanary reports.
- **Day 14:** Open Play Vitals for the last 28 days. Record crash-free rate, ANR rate, and startup P50/P95 as your current baseline.
- **Day 16:** Read chapter 17 (Testing). Count untested `ViewModel` methods in one feature; estimate the risk of each.
- **Day 18:** Run a minified release build and exercise the most reflection-heavy feature (serialization, DI, navigation). Log any `ClassNotFoundException`.
- **Day 21:** Read chapter 04 (Compose). Use the Layout Inspector to count recompositions on the most complex screen; identify one unnecessary recomposition.
- **Day 24:** Review one past production incident. Trace the root cause to a specific chapter concept in this guide.
- **Day 28:** Read the chapter 14 memory section. Use Android Profiler to take a heap snapshot after a five-minute interactive session. Identify the three largest retained object sets.
- **Day 30:** Write one evidence-backed improvement to the codebase. Write it as a short doc: current state → desired state → one concrete first step.

### Days 31–60 · Design and systematise

- **Day 31:** Convert the most repeated code-review comment you give into a custom lint rule or a convention plugin.
- **Day 33:** Write an ADR for a decision that was made verbally in the last three months and was later questioned. Format per [ADR-0042 above](#completed-adr-example).
- **Day 35:** Write a technical design doc for an upcoming feature before implementation starts. Review it with at least one person outside your team.
- **Day 38:** Read chapter 03 (Coroutines). Audit dispatcher injection in one feature: are dispatchers injected or hardcoded? Write a fix if needed.
- **Day 40:** Audit one feature's Room migrations with `MigrationTestHelper`. If there is no test, write one.
- **Day 43:** Read chapter 18 (Security). Run the OWASP Mobile Top 10 list against one feature and document the results.
- **Day 45:** Write a process-death test for one ViewModel that stores form or navigation state. Verify it passes with `"Don't keep activities"` on.
- **Day 48:** Read chapter 24 (Library Design). Review a dependency your team publishes or consumes against the `.api` file and POM metadata quality criteria.
- **Day 50:** Add `Trace.beginSection`/`endSection` annotations to the three slowest startup spans you identified on Day 1. Record the before/after Perfetto trace.
- **Day 52:** Read chapter 05 (Compose UI). Run TalkBack on the most user-critical screen. Write a ticket for every element that is unlabelled or unreachable.
- **Day 55:** Establish one new CI gate from the list in the quality-gates section. Write the pipeline step and confirm it fails on a known regression.
- **Day 58:** Write a CHANGELOG for the last month's changes. Identify one change that was not documented for users.
- **Day 60:** Write a "walking skeleton" for a feature that has been blocked by design uncertainty: the thinnest vertical slice that proves the seams work.

### Days 61–90 · Lead and multiply

- **Day 61:** Run a design review for a feature currently in development. Facilitate it using the design-doc template; ensure alternatives are documented.
- **Day 63:** Present the ANR/crash baseline (from Day 14) to the team. Propose one measurable quality target for the next quarter with a specific numeric threshold.
- **Day 65:** Lead one accessibility pass on a released feature. Produce a written list of findings and assign owners.
- **Day 67:** Run a dependency audit: `./gradlew dependencies --configuration releaseRuntimeClasspath | grep -E "(FAILED|conflict)"`. Resolve one conflict.
- **Day 70:** Write or update the project `AGENTS.md` / `copilot-instructions.md` to document a convention that is currently only tribal knowledge.
- **Day 72:** Conduct a release retro after the next production release. Document one process improvement that would have caught the last incident sooner.
- **Day 74:** Read chapter 16 (Gradle). Migrate one module's ad-hoc build config into a convention plugin.
- **Day 77:** Run a performance budget review: compare current startup/frame/size baselines to the targets from the design doc. Update the CI gate if targets changed.
- **Day 80:** Mentor one team member through writing their first lint rule or ADR. Pair-review it together.
- **Day 83:** Propose and schedule one cross-functional review (security, accessibility, or data contract) that is currently only done informally.
- **Day 85:** Write a blameless post-mortem for a bug that reached production in the last quarter. Publish it internally.
- **Day 88:** Write a quarterly retrospective on this 90-day plan. For each day-range, record: what you learned, what you changed, and what you still don't understand.
- **Day 90:** Present one architectural improvement or quality initiative to engineering leadership with data, before/after evidence, and a proposal for sustaining it.

| Source | Why durable |
|---|---|
| Android Developers Blog | Platform/library source. |
| AndroidX release notes | Compatibility and channel signal. |
| Jake Wharton | Kotlin/Gradle/API design. |
| Chris Banes | Compose/UI/performance. |
| Zach Klippenstein | Compose/runtime/state. |
| Romain Guy | Rendering/performance. |
| Ian Lake | Lifecycle/Navigation. |
| Manuel Vivo | Architecture/coroutines. |
| ProAndroidDev | Practitioner articles; verify. |
| Now in Android series | Google sample evolution. |
| Android Weekly | Ecosystem signal. |
| Kotlin Weekly | Language/library evolution. |

---

## Copy-pasteable process templates

```markdown
# Feature kickoff: <name>
- User/job:
- Success metric:
- Non-functional constraints:
- API/data contract owner:
- Architecture/module impact:
- Telemetry/privacy:
- Accessibility/localisation:
- Rollout flag/kill switch:
- Tests required:
- Open risks:
```

```markdown
# Release readiness: <version>
## Build identity
- Version name/code:
- Git SHA/tag:
- Release branch:
## Gates
- [ ] Unit tests passed
- [ ] Instrumented tests passed
- [ ] Lint/static analysis passed
- [ ] API check passed
- [ ] Screenshot tests passed
- [ ] Macrobenchmark/startup reviewed
- [ ] R8/minified smoke passed
- [ ] Play pre-launch report reviewed
- [ ] Privacy/security review completed if needed
## Rollout
- Initial percentage:
- Halt criteria:
- Owner on call:
- Kill switches verified:
- Hotfix process ready:
## Monitoring
- Crash dashboard:
- ANR dashboard:
- Vitals:
- KPI dashboard:
- Support channel:
```

### Domain definition-of-done matrix

| Domain | DOD item | Required evidence |
|---|---|---|
| Architecture | No business logic in UI layer | Unit test covering ViewModel/use-case boundary; no Activity/Fragment dependency in domain module. |
| Coroutines | No GlobalScope usage | `apiCheck`/grep; code review. |
| Compose | No state defined below the lowest common owner | Layout Inspector recomposition count baseline; state hoisting reviewed in PR. |
| Performance | Startup budget preserved | Macrobenchmark trace; baseline profile included. |
| Memory | No LeakCanary findings | LeakCanary report in CI (debug build); reviewed before merge. |
| Security | No PII in logs | Security/privacy checklist signed off; log search in staging. |
| Background work | WorkManager tasks tagged with unique name | Grep for `enqueue(OneTimeWorkRequest)` without explicit name; `ExistingWorkPolicy` specified. |
| Networking | No main-thread network calls | StrictMode `detectNetwork()` enabled in debug; no `runBlocking` in data layer. |
| Accessibility | All interactive elements labelled | TalkBack manual pass; automated `AccessibilityChecks` run in CI. |
| Localisation | All user-visible strings extracted | No hardcoded strings in diff; pseudolocale build passes layout review. |
| Testing | Risky path has a test | Test in PR covering new/changed behaviour; Flow tests use Turbine. |
| Process death | Critical state survives process kill | Test with `SavedStateHandle`; verified with "Don't keep activities" setting. |
| R8/release | Minified build passes smoke test | Separate consumer project built in release mode; no `ClassNotFoundException`. |
| Release | Staged rollout gate | Rollout plan, halt criteria, on-call, and kill-switch documented before merge. |
| Library API | `.api` diff reviewed and approved | No unexplained `-` lines on stable symbols; `apiCheck` passes in CI. |

### Staff-engineer review prompts
- **Prompt (coroutines):** Show me the `CoroutineScope` used here. Who cancels it? Can a `CancellationException` be swallowed anywhere in this call path?
- **Prompt (Compose):** Which state is read inside this composable? What is the minimum set of reads that could trigger recomposition? Is any of that state owned by the wrong layer?
- **Prompt (architecture):** Draw the data-flow from user action to persistence. Does anything cross a module boundary it should not cross? Where is the single source of truth?
- **Prompt (DI/scoping):** What scope is the dependency bound to? Can it outlive the component that needs it? Can it be garbage-collected when the feature is gone?
- **Prompt (data/persistence):** Is this data read once or observed as a Flow? What happens to in-flight writes if the process is killed? Is the migration tested?
- **Prompt (networking):** Is the error path as well-specified as the happy path? Which thread is the response dispatched on? Is PII redacted before any logging?
- **Prompt (background work):** What happens if this work is enqueued twice? What is the retry and backoff policy? Does the Worker accept primitives only?
- **Prompt (performance):** Is this code on the critical rendering path? How many allocations happen per frame? Is there a Macrobenchmark or Perfetto trace to show the baseline?
- **Prompt (memory):** What holds a reference to this object? Can it outlive the screen? Would LeakCanary report a retained path here?
- **Prompt (security):** Is this input validated at the trust boundary? Could an attacker supply a crafted string, URI, or bundle here? Is any credential or PII in scope?
- **Prompt (auth):** What happens if the token expires mid-request? What happens if refresh fails? What happens if this is called concurrently from two threads?
- **Prompt (testing):** What is the riskiest path that is not covered by a test here? Would this test catch a process-death regression?
- **Prompt (build/R8):** Does this class or annotation pattern require a `-keep` rule? Was a minified build verified with a real consumer?
- **Prompt (release/rollout):** Is this change behind a feature flag? What are the explicit halt criteria for the rollout? Is the kill switch tested live?
- **Prompt (observability):** Is there a Crashlytics/ANR event tied to this path? Is the feature flag ID attached to traces and crash keys?
- **Prompt (accessibility):** Can a Switch Access user complete this action without long-press or gesture? Does TalkBack announce the correct role and state?
- **Prompt (localisation):** Is every user-visible string from `strings.xml`? Are plural forms correct for the locales you support? Is the layout tested in RTL?
- **Prompt (library API):** Does the `.api` diff contain any `-` lines on non-experimental symbols? Is there a `consumerProguardFiles` rule, a `lintPublish` check, and a screenshot baseline for new components?
---

## 🏗️ Precise definitions and process internals

**In one line:** engineering process is a control system: define contracts, add feedback loops, and make failures observable before they reach users.

### Precise definitions teams often use loosely

| Term | Precise definition | Informal gloss | Common misuse |
|---|---|---|---|
| **Cold stream** | A producer that starts work separately for each collector/subscriber. In Kotlin `Flow`, code inside `flow {}` typically runs per collection. | "Nothing happens until collected." | Calling any `Flow` cold even after `shareIn`/`stateIn`. |
| **Hot stream** | A producer that exists independently of any one collector and may emit even while nobody is collecting. `StateFlow` and `SharedFlow` are hot. | "It is already running/stateful." | Assuming hot streams replay everything; replay is configured separately. |
| **Structured concurrency** | Child work is owned by a parent scope; lifetime, cancellation, and failure propagation are bounded by that scope. | "No orphan coroutines." | Launching in `GlobalScope` and calling it structured because it uses coroutines. |
| **Backpressure** | A system's defined response when producers generate work faster than consumers can process it: suspend, buffer, drop, conflate, or fail. | "What happens when downstream is slower." | Saying UI click debouncing is the same as full stream backpressure. |
| **Idempotence** | Retrying the same effective operation yields the same externally visible state or an equivalent result by contract. | "Safe retry." | Calling duplicate network POSTs idempotent without idempotency keys. |
| **Thread-safe** | Correct under concurrent access according to stated invariants and memory visibility. | "Concurrent access is OK." | Confusing with atomic or reentrant. |
| **Reentrant** | Safe to enter again before a previous invocation completes, often through callbacks. | "Can be called while already running." | Assuming thread-safe locks imply reentrant API semantics. |
| **Atomic** | Observers cannot see intermediate state; the operation appears indivisible. | "All-or-nothing step." | Treating a series of synchronized calls as one atomic transaction. |
| **Stable (Compose)** | The Compose compiler/runtime can assume reads are predictable: same inputs produce same observable results and changes are notified. | "Recomposition can skip safely." | Equating stable with immutable. |
| **Immutable** | State cannot change after construction through any visible or hidden mutable reference. | "Cannot change." | Marking a class immutable while it holds a mutable list. |
| **Memory leak** | Objects remain reachable longer than intended due to an unintended reference path. | "GC cannot collect it." | Calling every high allocation rate a leak. |
| **Retention** | Object is intentionally or accidentally kept alive for some period. | "It is still referenced." | Treating all retention as a leak. |
| **Churn** | High allocation/free rate causing GC pressure without necessarily retaining objects. | "Too many short-lived objects." | Diagnosing churn with leak tools only. |
| **Configuration change** | Android destroys and recreates the Activity when device configuration (rotation, locale, font size, display size) changes; the ViewModel survives if using `viewModels()`. | "The screen was rotated." | Assuming the ViewModel is the only state that survives; `SavedStateHandle` is needed for non-ViewModel state. |
| **Process death** | Android kills the entire application process to reclaim memory; all in-memory state is lost; only `SavedStateHandle`, `DataStore`, and `Room` survive. | "The app was killed in the background." | Assuming the ViewModel survives process death; it does not. |
| **ANR** | Android reports Application Not Responding when the main thread or broadcast/service execution misses platform time limits. | "The OS declared us unresponsive." | Calling any slow frame an ANR. |
| **Jank** | Missed frame deadlines causing uneven visual motion. | "Dropped/late frames." | Calling a five-second main-thread stall merely jank. |
| **Frozen frame** | A frame taking very long, commonly hundreds of milliseconds, visible as a freeze. | "A big visual stall." | Confusing with process-wide ANR. |
| **AOT/JIT/interpreted** | AOT compiles ahead of execution, JIT compiles hot code at runtime, interpreted executes bytecode without native compilation. | "When code becomes machine code." | Assuming release Android code is purely AOT or purely interpreted. |
| **Blocking vs suspending** | Blocking occupies a thread while waiting; suspending parks a coroutine continuation and frees the thread. | "Thread wait vs coroutine wait." | Calling any asynchronous API non-blocking when it blocks an internal thread pool. |

### How a design doc works internally as a feedback loop

1. A problem statement narrows the observable failure or opportunity, preventing solution-first architecture.
2. Goals/non-goals define a boundary, which reviewers can compare against proposed modules and APIs.
3. Constraints encode the five Android forces: process death, frame deadlines, memory, sandbox, fragmentation.
4. The proposed design names owned components: screen/state holder, repository, data source, worker, navigation key, feature flag, and telemetry event.
5. Alternatives make the decision falsifiable: reviewers can see what was rejected and why.
6. Risks become work items with owners and dates, not vague concerns.
7. Rollout and telemetry close the loop: production data confirms or rejects the design assumptions.

This is effectively a control loop. The design doc is the model, CI/review are pre-merge sensors, staged rollout is the actuator, and crash/vitals/support dashboards are production sensors. A team without these feedback paths relies on memory and heroics.

### Walking skeleton: concrete end-to-end path

When you build the first vertical slice, the goal is not feature completeness; it is validating the seams. A button in Compose emits an event to a ViewModel/state holder. The ViewModel calls a use case or repository through an interface. The repository calls a fake or real network data source, writes normalized data to Room/DataStore, and exposes state as `Flow`/`StateFlow`. The UI collects lifecycle-aware state, renders loading/success/error, and telemetry records the journey. CI runs unit tests for transformations, integration tests for persistence/network boundaries, UI tests for state rendering, and release/minified smoke if R8 is involved.

### Release pipeline internals

A healthy release pipeline is a set of gates with different failure scopes. Pre-merge checks optimize for fast feedback and protecting `main`. Pre-release checks optimize for confidence across variants, devices, minification, Play policy, pre-launch reports, screenshots, and performance baselines. Staged rollout changes only the exposure percentage while dashboards watch crash-free sessions, ANRs, vitals, startup, and product KPIs. Halt criteria must be numeric or operationally explicit; otherwise the rollout decision becomes politics.

### Convention plugin anti-patterns

Convention plugins reduce boilerplate but introduce their own failure modes:

| Anti-pattern | Symptom | Fix |
|---|---|---|
| One plugin does everything | Modules that need only half the config get all of it | Split into composable plugins: `android.library`, `android.library.compose`, `android.library.publish` |
| Plugin configuration is not tested | Plugin breaks silently on AGP/Kotlin upgrade | Write `ProjectBuilder` or Gradle integration tests for the plugin |
| No extension point | A module with a legitimate difference hacks around the plugin | Add a `ProjectExtension` interface so modules can opt-out of specific behaviors |
| Plugin version is not part of the version catalog | Plugin update is forgotten | Register plugin version in `libs.versions.toml` under `[plugins]` |

### Incident response for Android engineers

Most Android engineers are not on an on-call rotation for infrastructure, but they are first responders when a mobile release triggers a crash or ANR spike.

**First five minutes:**
1. Open Play Console → Android Vitals and set the time range to "Last 7 days, daily". Confirm the spike started after the release.
2. Look at the crash/ANR cluster with the highest session percentage. Read the stack trace.
3. Check which rollout percentage is currently active. If > 5%, pause the rollout immediately.
4. Post in the incident channel: version, percentage, crash rate, stack trace, and whether rollout is paused.

**Next 30 minutes:**
5. Determine if a kill switch can mitigate. Toggle it and watch vitals in the next 15 minutes.
6. If the crash is in a code path changed in this release, identify the specific commit.
7. Reproduce locally in a release build. Run `./gradlew :app:assembleRelease` and test on a real device.
8. If the crash involves R8 obfuscation, deobfuscate the stack trace using the mapping file from the release build artefact.

**Next 2 hours:**
9. Prepare a hotfix. The fix must be minimal and surgical — no feature work in a hotfix.
10. Run the full Phase 0 pre-release gate on the hotfix build.
11. Create a hotfix release starting at 0.5% rollout; treat it as a fresh canary.
12. Write a blameless post-mortem within 48 hours, even if the incident was brief.

**What prevents similar incidents:**
- Pre-launch report catches R8-related crashes before production.
- Minified consumer smoke in CI catches `ClassNotFoundException` before release.
- A kill switch on every significant new code path reduces MTTR from hours to minutes.
- The explicit halt criteria agreed before rollout begins means the pause decision is procedural, not political.

---

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Technical design doc | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | The template fixes required sections while each feature fills in concrete details. | Template = doc outline, hook implementations = feature-specific goals/design/tests; reviewers depend on the template contract. |
| ADR | [Memento](../android-design-patterns/05-behavioral-patterns.md#memento) 🟡 | It captures decision context at a point in time so future teams can restore rationale. | Memento = ADR file, Originator = team decision state, Caretaker = repository/history. |
| Feature flag rollout | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Runtime config selects old/new behavior without changing callers. | Context = feature entry point, Strategy = enabled/disabled implementation, Owner = flag service/config. |
| Kill switch | [Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | A remote operational instruction triggers a bounded mitigation action. | Command = disable capability, Receiver = app/server feature, Invoker = remote config/ops console. |
| Repository in app architecture | [Facade](../android-design-patterns/04-structural-patterns.md#facade) 🟡 | It exposes a simpler data API over network, database, cache, and sync internals. | Facade = repository, Subsystems = DAO/network/DataStore/worker, Client = ViewModel/use case. |
| UDF state rendering | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | UI observes state changes from a stream, but lifecycle-aware collection and coroutine cancellation make it richer than classic GoF Observer. | Subject = `StateFlow`/state holder, Observer = composable collector, Notification = emitted state. |
| Convention Gradle plugins | [Facade](../android-design-patterns/04-structural-patterns.md#facade) + [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | A plugin hides repeated Gradle wiring and applies a standard build template to modules. | Facade = plugin ID, Subsystems = AGP/Kotlin/lint/test options, Concrete module = plugin consumer. |
| CODEOWNERS review routing | [Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Review responsibility is routed through matching ownership rules; several owners may be required. | Handler = matching owner rule, Request = changed file, Coordinator = repository host. |
| PR checklist | [Checklist is not a GoF pattern](../android-design-patterns/02-solid-principles.md) 🔴 | It is a process artifact, not an object collaboration pattern, though it supports Single Responsibility and Open/Closed process design. | Participants are humans/tools, not runtime objects. |
| `AGENTS.md` / `copilot-instructions.md` | [Interpreter](../android-design-patterns/05-behavioral-patterns.md#interpreter) 🟡 | The file encodes project rules that tools/agents interpret into behavior. | Grammar/rules = instructions, Interpreter = agent/tool, Context = repository task. |

```mermaid
flowchart LR
    Doc[Design doc template] --> Review[Design review]
    Review --> ADR[ADR memento]
    ADR --> Conventions[Team conventions]
    Conventions --> CI[Automated gates]
    CI --> Rollout[Strategy: staged rollout]
    Rollout --> Observability[Observer-like dashboards]
    Observability --> ADR
```

The wiring direction matters: conventions and ADRs live in the repository, CI consumes them, rollout systems act on release decisions, and observability feeds new decisions back into docs. The process is deliberately cyclic because Android production behavior is only partially knowable before release.

---

## 🎤 Senior-level questions

**Q:** Why should non-functional requirements be defined before UI design?  
**A:** Android architecture is constrained by process death, frame deadlines, memory pressure, security, and fragmentation. Offline behavior, startup budget, supported form factors, privacy, and accessibility determine data ownership, module boundaries, caching, telemetry, and test strategy. If you design screens first, you often discover too late that the API contract cannot support pagination, retry, or offline state. The mechanism is architectural coupling: UI states become promises that backend, storage, and release systems must satisfy. The caveat is that prototypes can be visual first, but production design needs constraints before commitment.

**Q:** Why is a walking skeleton better than building all screens first?  
**A:** A walking skeleton validates the seams: UI event, ViewModel/state holder, repository, network, database, telemetry, tests, and release build. It reveals bad assumptions about dependency direction, serialization, migrations, threading, and R8 while the feature is still cheap to change. Building all screens first optimizes visible progress but defers integration risk. The trade-off is that the first slice feels slower because it builds infrastructure. The caveat is to keep the skeleton thin; it is not permission to over-engineer a framework.

**Q:** A feature works in QA but fails after process death in production. Diagnose the design gap.  
**A:** The likely gap is state ownership. The UI or ViewModel may hold transient state that should have been persisted in SavedStateHandle, DataStore, Room, or server state. Android may kill the process after backgrounding, then recreate the Activity with only saved instance state and persistent storage available. Reproduce with "Don't keep activities," process-kill tests, or `adb shell am kill`, then audit what state is reconstructible. The caveat is that not every transient UI detail deserves persistence; persist only state required for correctness or user trust.

**Q:** Why is UDF described as Observer-like but not merely GoF Observer?  
**A:** In UDF, UI observes state streams and sends events upward, which resembles Subject/Observer. But Android implementations add lifecycle-aware collection, coroutine cancellation, replay/state semantics, and often immutable state reduction. `StateFlow` is hot and always has a current value; a cold `Flow` starts work per collector. The trade-off is predictability and testability at the cost of boilerplate and careful state modelling. The caveat is that blindly wrapping everything in streams can hide one-shot events and backpressure issues.

**Q:** A rollout at 25% shows ANRs rising but crash-free sessions stable. What do you do?  
**A:** Halt or pause the rollout if ANRs exceed the agreed threshold, even if crashes are stable. ANRs indicate responsiveness failures, often main-thread blocking, broadcast/service timeouts, lock contention, or binder stalls. Use Play Vitals, traces, logs, and release diffs to correlate the spike with code paths; inspect startup, WorkManager, database migrations, and network-on-main risks. A kill switch may mitigate the feature while a hotfix is prepared. The caveat is to compare against baseline and device segmentation because low-end devices may reveal regressions first.

**Q:** Why are ADRs useful even when the team remembers the decision today?  
**A:** Team memory is not durable across hiring, incidents, migrations, and reorganizations. An ADR captures context, alternatives, trade-offs, and review date at the time of decision. It prevents future engineers from interpreting the final code as if it were the only possible design. The mechanism is documentation as a memento stored with the repository. The caveat is ADRs must be short and maintained; stale ADRs should be superseded, not worshipped.

**Q:** A team has many flaky tests and developers ignore CI. Diagnose the organizational failure.  
**A:** CI has lost authority because it no longer provides a reliable signal. Flaky tests create learned helplessness: developers rerun instead of diagnosing, and real failures hide in noise. The fix is process ownership: quarantine with an owner and deadline, track flake rate, remove or rewrite tests that cannot be stabilized, and keep main protected by trustworthy gates. The trade-off is short-term velocity loss to restore long-term delivery confidence. The caveat is not to delete coverage blindly; preserve the behavior at a more reliable layer when possible.

**Q:** Why should accessibility and localisation be definition-of-done criteria rather than QA tasks?  
**A:** They affect design, data models, copy, layout, semantics, and testing from the start. TalkBack labels, focus order, touch targets, plural rules, text expansion, RTL, and pseudolocale behavior cannot be bolted on cheaply after UI is complete. The mechanism is that layouts and state machines encode assumptions about text length, direction, and interaction modality. The trade-off is earlier design effort for fewer late rewrites and better quality. The caveat is to scope supported locales and assistive-tech testing realistically, then make that scope explicit.

**Q:** A feature flag fixed an incident, but six months later the codebase is full of stale branches. What went wrong?  
**A:** The flag lifecycle lacked ownership and expiry. Feature flags are runtime Strategy selection, but each branch doubles testing and reasoning paths while it remains. After rollout or experiment failure, the team must remove the old path, delete config, update tests, and close telemetry. The mechanism is technical debt from permanent conditional behavior. The caveat is that true operational kill switches may remain, but they should be few, documented, and exercised.

**Q:** Why centralize Gradle conventions instead of letting every module configure itself?  
**A:** Android builds have many cross-cutting constraints: SDK levels, lint, Java/Kotlin options, desugaring, resource prefixes, test devices, Compose setup, and dependency scopes. Convention plugins act as a facade/template over AGP and Kotlin Gradle Plugin APIs, reducing drift and making upgrades tractable. Now in Android's `build-logic\convention` is a concrete example of encoding module policy as code. The trade-off is learning Gradle plugin code and keeping build logic tested. The caveat is not to hide legitimate module differences; expose explicit extension points.

**Q:** A team consistently ships features that work in testing but fail in production. What systemic gaps does this indicate?  
**A:** The testing environment does not model production. Common root causes: tests run against debug builds (R8 not active), against a single emulator API level (not the user API distribution), without network variability, with "Don't keep activities" off, and on wi-fi-only devices. A second root cause is that test environments do not exercise the staging-to-production config delta: feature flags, A/B test allocations, remote config values, and certificate chains differ. The fix is to run at least a smoke test of the release build variant, gate on a pre-launch report, and run a small canary before 5% to catch configuration-sensitive bugs early.

**Q:** Why is a "walking skeleton" better than building each layer completely before moving to the next?  
**A:** A walking skeleton validates the seams: UI event, ViewModel/state holder, repository, network, database, telemetry, tests, and release build. It reveals bad assumptions about dependency direction, serialization, migrations, threading, and R8 while the feature is still cheap to change. Building all screens first optimizes visible progress but defers integration risk. The trade-off is that the first slice feels slower because it builds infrastructure. The caveat is to keep the skeleton thin; it is not permission to over-engineer a framework.

**Q:** A library consumer reports that a type from a transitive dependency of your library disappeared from their compile classpath. Diagnose and fix.  
**A:** You moved a dependency that appears in your public signatures from `api` to `implementation`. Gradle's `api` configuration exposes a dependency on the consumer's compile classpath; `implementation` hides it. If any of your public function parameters, return types, or thrown exceptions are types from that dependency, consumers need it on their compile path. The fix is either to restore `api` or to remove the third-party type from your public API surface through your own abstraction wrapper. Run `./gradlew :library:dependencies --configuration releaseApiElements` to see what the consumer's compiler actually receives.

**Q:** You are asked to estimate the effort to introduce a new Screen on a mature Compose app. What factors drive the estimate?  
**A:** Beyond the UI itself: (1) **navigation integration** — typed Nav3 key or Nav2 route, deep-link support, back-stack state restoration; (2) **ViewModel and state modelling** — SavedStateHandle for process death, UiState sealed class, error/loading/empty states; (3) **data layer** — new API endpoints, migrations, caching policy, offline behavior; (4) **permission flows** — request, denial, rationale, settings redirect; (5) **telemetry** — event taxonomy, redaction, feature-flag instrumentation; (6) **testing** — unit tests for ViewModel, screenshot for each state, integration for the data path, process-death test; (7) **accessibility** — semantics, touch targets, focus order; (8) **localisation** — strings, plurals, RTL. Teams that omit factors 5–8 from estimates then scramble to add them in "polish" sprints, which is where schedule slippage originates.

**Q:** Your CI is failing intermittently on screenshot tests even when no UI code changed. What are the likely causes and how do you stabilise?  
**A:** Screenshot flakiness usually comes from rendering environment variation. Root causes: (1) Roborazzi/Paparazzi run against a JVM renderer whose font metrics differ by JDK version — pin the JDK in CI; (2) system font or density changes between CI image updates — use a fixed emulator image or Robolectric SDK; (3) animations not disabled — call `ComposeTestRule.mainClock.advanceTimeByFrame()` or `testCoroutineScheduler.advanceUntilIdle()` before capture; (4) dark mode detection is non-deterministic — force `UiModeManager.MODE_NIGHT_YES/NO` in the test config explicitly; (5) flaky diffs caused by anti-aliasing at screen edges — use a pixel-exact comparison only in the centre; tolerate edge noise. The fix is a frozen CI environment (pinned JDK + pinned Robolectric SDK level + explicit rendering mode) rather than increasing the tolerance threshold, which hides real regressions.

**Q:** What is the internal mechanism that makes `StateFlow` behave differently from a cold `Flow` in the context of Android lifecycle-aware collection?  
**A:** `StateFlow` is always hot and has a current value; it starts running when created, not when collected. `repeatOnLifecycle(STARTED)` creates a new collection on each `STARTED` transition and cancels on `STOPPED`. Because `StateFlow` replays its current value to each new collector, the UI always receives the latest state on resume. A cold `flow { }` block, by contrast, re-executes its producer on each new collection. The practical implication is that `repeatOnLifecycle` + `StateFlow` is safe for configuration changes: the ViewModel's `StateFlow` is not recreated (ViewModel survives config change), the UI resubscribes and immediately receives the current state. The caveat is that `SharedFlow` with `replay=0` drops events between STOPPED and STARTED — use `replay=1` or `StateFlow` for state, and a one-shot event mechanism (channel or `repeatOnLifecycle` with careful flow setup) for navigation events.

**Q:** When and why should you prefer `@Binds` over `@Provides` in Hilt modules?  
**A:** `@Binds` is an abstract function that tells Dagger/Hilt "when someone asks for `Interface`, give them `ConcreteClass`". It generates zero additional bytecode because the binding is resolved purely at code-generation time. `@Provides` is a concrete function that the DI framework calls at runtime to produce the value; it generates a full provider class. Use `@Provides` only when you need to call a constructor that Hilt cannot see (third-party class, initialization logic, factory pattern). Every `interface → impl` binding is simpler and leaner as `@Binds`. The caveat is that `@Binds` requires the module to be abstract (which precludes putting non-abstract `@Provides` methods in the same module unless you separate them).

**Q:** A Room DAO query returns stale data even though the underlying table was just updated. Diagnose it.  
**A:** The most likely cause is that the query was written as `suspend fun` returning a `List<Entity>` rather than `fun` returning `Flow<List<Entity>>`. A `suspend` DAO query is a one-shot snapshot: it captures a single database state at the instant of the call and does not respond to subsequent writes. `Flow<List<Entity>>` from Room is a cold stream that Room automatically re-emits whenever any relevant table changes. A second cause is transaction isolation: a write and a read in different coroutines may observe different snapshot states if the write was not committed before the read was dispatched. Wrap both in `withTransaction` to ensure the read sees the write.

---

## ✅ Best practices checklist

- [ ] 🔴 Define product goals, users, success metrics, and constraints before architecture.
- [ ] 🔴 Write non-functional requirements first: minSdk, offline, startup, size, privacy, accessibility, form factors, localisation.
- [ ] 🔴 Design backend/data contracts before UI.
- [ ] 🟢 Build a walking skeleton vertical slice before broad UI implementation.
- [ ] 🟢 Install crash/ANR reporting, analytics taxonomy, performance baselines, and feature flags from day one.
- [ ] 🔴 Require a technical design doc for risky or cross-team features.
- [ ] 🟢 Use ADRs for durable architecture/build/security/data/release decisions.
- [ ] 🟢 Split work into shippable increments behind flags with kill switches.
- [ ] 🔴 Make accessibility and localisation part of definition-of-done.
- [ ] 🟢 Centralize build conventions in convention plugins and dependency versions in `libs.versions.toml`.
- [ ] 🟢 Maintain PR templates, CODEOWNERS, and an `AGENTS.md`/`copilot-instructions.md`-style convention file.
- [ ] 🔴 Automate mechanical checks: format, lint, tests, API checks, screenshot tests, dependency checks.
- [ ] 🟢 Keep human review focused on design, lifecycle, leaks, threading, process death, security, accessibility, and release risk.
- [ ] 🔴 Treat flaky tests as production debt with owner and deadline.
- [ ] 🔴 Use staged rollouts with explicit halt criteria and monitored vitals.
- [ ] 🟢 Rehearse hotfix and rollback paths before you need them.
- [ ] 🔴 Clean up feature flags after rollout or failed experiments.
- [ ] 🟠 Modularize for ownership, dependency direction, testability, and build time — not aesthetics.
- [ ] 🔴 Keep a tech-debt register and pay down debt deliberately.
- [ ] 🟢 Use durable sources: official Android docs, AndroidX release notes, Kotlin docs, and high-signal practitioners.

**Next:** [26 · Cheatsheet & Interview Bank →](26-cheatsheet-and-interview.md)

