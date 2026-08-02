# 09 · App Architecture & Modularization

> Architecture is not a diagram you draw after the code works. On Android it is the mechanism that keeps state reconstructible after process death, keeps work off the frame deadline, and keeps a large team from turning one app into one accidental singleton.

**In this chapter:** [Architecture north star](#architecture-north-star) · [Google's recommended architecture](#googles-recommended-architecture) · [UI state modelling](#ui-state-modelling) · [State holders](#state-holders) · [Events](#events) · [MVVM vs MVI in practice](#mvvm-vs-mvi-in-practice) · [Repository pattern at scale](#repository-pattern-at-scale) · [Domain layer and use cases](#domain-layer-and-use-cases) · [Data mapping](#data-mapping) · [Dependency direction and enforcement](#dependency-direction-and-enforcement) · [Modularization](#modularization) · [Dynamic feature modules / Play Feature Delivery](#dynamic-feature-modules--play-feature-delivery) · [Testing architecture](#testing-architecture) · [Anti-patterns](#anti-patterns)

---

## Architecture north star

**In one line:** 🟢 Android architecture makes UI a disposable projection of durable state.

| Five force | Architectural consequence | Failure when ignored |
|---|---|---|
| Memory pressure | Bound lifetimes; avoid ambient caches | Return from background shows duplicated/missing state |
| Frame deadline | Render immutable prepared snapshots | Mapping/network work blocks a frame |
| Process lifecycle | Reconstruct from disk + saved args | Process kill loses checkout/search |
| Security sandbox | Explicit dependencies and contracts | Context/permissions leak inward |
| Fragmentation | Hide platform branches at edges | SDK checks scattered through features |

```mermaid
flowchart LR
  User[User input] --> Event[Event / intent]
  Event --> VM[State holder]
  VM --> Domain[Domain optional]
  Domain --> Repo[Repository / SSoT owner]
  Repo --> Local[(Room/DataStore)]
  Repo --> Network[Network refresh]
  Local --> Repo --> VM --> State[Immutable UiState] --> UI[Compose/View] --> User
```

| Beginner question | Advanced question |
|---|---|
| What is MVVM? | Which lifetime owns this state? |
| Should we use Clean? | Which dependency edge causes recompilation? |
| Should repositories exist? | Who owns conflicts/offline/refresh? |
| Should screens have ViewModels? | Does state outlive a Composable call site? |
| How do features navigate? | Can they do so without cycles? |

---

## Google's recommended architecture

**In one line:** ✅ UI layer → optional domain → data layer, with UDF, immutable state, and a single source of truth.

### The problem it solves

Activities and Composables are OS-controlled entry points; storing business state in them loses data on rotation, process death, and multi-window changes.

### Why it was designed this way

The rule exists because the process can die, the main thread has an 8-16 ms frame budget, and persistent models survive longer than UI objects.

### 🏗️ How it works internally

Repositories expose immutable streams; state holders combine them into hot StateFlow snapshots; events travel back to the owner; Room/DataStore often act as readable SSoT.

### Example

```kotlin
// 🔴 Wrong
class BadActivity: Activity(){ var profile: Profile? = null /* lost on kill */ }
```

```kotlin
// 🟢 Right
class ProfileViewModel(private val repo: ProfileRepository): ViewModel(){
  val uiState = repo.profileStream().map(::ProfileUiState)
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ProfileUiState.Loading)
  fun refresh() = viewModelScope.launch { repo.refresh() }
}
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Google's recommended architecture** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- SSoT is per data type, not one database table for the whole app.
- UDF is compatible with MVVM; it does not require an MVI framework.
- Drive UI from immutable state so recomposition and recreation are repeatable.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Android architecture: <https://developer.android.com/topic/architecture>
- Recommendations: <https://developer.android.com/topic/architecture/recommendations>

---

## UI state modelling

**In one line:** 🟠 Choose data class, sealed hierarchy, wrappers, or multiple flows based on which states must be impossible.

### The problem it solves

Boolean soup creates states nobody designed: loading plus error plus empty plus stale content.

### Why it was designed this way

Kotlin types can encode mutually exclusive phases; Android rendering wants one coherent snapshot per frame.

### 🏗️ How it works internally

A data class is a product type; sealed classes are sum types; wrappers model repeated LCE; multiple flows need combining to avoid inconsistent snapshots.

### Example

```kotlin
// 🔴 Wrong
data class UiState(val loading:Boolean,val items:List<Item>,val error:String?)
```

```kotlin
// 🟢 Right
sealed interface SearchUiState{ data object Loading:SearchUiState; data class Content(val items:List<Item>, val refresh:RefreshStatus):SearchUiState; data class Failed(val message:String):SearchUiState }
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **UI state modelling** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- First load, empty success, refresh over stale content, refresh failure, and first-load failure are separate UX states.
- `Result<T>` rarely contains enough metadata for long-lived UI because stale content and retry state matter.
- Multiple flows are fine for independent widgets but risky when a screen needs an atomic snapshot.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- UI state docs: <https://developer.android.com/topic/architecture/ui-layer/stateholders>
- Kotlin sealed classes: <https://kotlinlang.org/docs/sealed-classes.html>

---

## State holders

**In one line:** ✅ Own state at exactly the lifetime where it is meaningful.

### The problem it solves

Without holders, business rules leak into Composables; with wrong holders, state dies too early or lives too long.

### Why it was designed this way

ViewModel matches screen/back-stack business state; plain/remembered holders match UI logic; process death still needs persistence.

### 🏗️ How it works internally

`stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)` keeps a latest value and avoids restarting upstream across brief lifecycle gaps; see [03](03-coroutines-and-flow.md).

### Example

```kotlin
// 🔴 Wrong
@Composable fun Screen(repo: Repo){ val s by repo.flow.collectAsState(emptyList()) }
```

```kotlin
// 🟢 Right
class FeedViewModel(repo: Repo): ViewModel(){ val uiState = repo.feed().stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), FeedUiState.Loading) }
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **State holders** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- A ViewModel survives configuration change, not process death.
- Plain remembered holders are correct for reusable UI logic.
- `SavedStateHandle` is for small reconstructive values, not caches/images.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- State holders: <https://developer.android.com/topic/architecture/ui-layer/stateholders>
- ViewModel: <https://developer.android.com/topic/libraries/architecture/viewmodel>

---

## Events

**In one line:** 🟠 One-off events are lifecycle trade-offs; choose Channel, SharedFlow, or state deliberately.

### The problem it solves

Snackbars and navigation can repeat after rotation or disappear when no collector is active.

### Why it was designed this way

Events are shaped by lifecycle: some may be dropped, some must be durable, some are derived from state.

### 🏗️ How it works internally

Channel queues one consumer; SharedFlow broadcasts with replay/buffer knobs; events-as-state stores a token and clears on acknowledgement.

### Example

```kotlin
// 🔴 Wrong
data class LoginState(val navigateHome:Boolean) // repeats after rotation
```

```kotlin
// 🟢 Right
sealed interface LoginEffect{ data object NavigateHome:LoginEffect; data class Snackbar(val msg:String):LoginEffect }
private val effects = Channel<LoginEffect>(Channel.BUFFERED)
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Events** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- Snackbar loss may be acceptable; payment success loss is not.
- `SharedFlow(replay=1)` can replay stale navigation unless keyed/reset.
- Derived navigation from auth/session state can be more robust than event navigation.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- StateFlow/SharedFlow: <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>
- Compose side effects: <https://developer.android.com/develop/ui/compose/side-effects>

---

## MVVM vs MVI in practice

**In one line:** 🟠 MVVM and MVI differ most in how strictly they centralize transitions.

### The problem it solves

Scattered mutations hide ordering bugs; strict reducers make transitions replayable but add boilerplate.

### Why it was designed this way

MVI pays ceremony for determinism; MVVM with StateFlow can still be UDF when disciplined.

### 🏗️ How it works internally

Reducers are pure functions; side effects feed results back. Orbit, Mobius, MVIKotlin, Circuit, and Molecule encode different store/presenter/runtime choices.

### Example

```kotlin
// 🔴 Wrong
state = state.copy(loading=true); state = state.copy(error=e.message)
```

```kotlin
// 🟢 Right
fun reduce(s: FeedState, a: FeedAction)=when(a){ is Loaded -> s.copy(items=a.items, loading=false); is Failed -> s.copy(error=a.msg, loading=false) }
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **MVVM vs MVI in practice** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- You probably do not need an MVI framework unless reducers/effects already solve real debugging pain.
- Circuit is a Compose-first screen/presenter model; Molecule uses the Compose runtime to produce Flow/StateFlow.
- Time-travel only works when reducers are pure and effects are isolated.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Orbit: <https://orbit-mvi.org/>
- Mobius: <https://github.com/spotify/mobius>
- MVIKotlin: <https://arkivanov.github.io/MVIKotlin/>
- Circuit: <https://slackhq.github.io/circuit/>
- Molecule: <https://github.com/cashapp/molecule>

---

## Repository pattern at scale

**In one line:** ✅ A repository owns data policy; it is not a Retrofit wrapper.

### The problem it solves

At scale someone must own cache invalidation, conflict resolution, offline reads, optimistic writes, sync and telemetry.

### Why it was designed this way

Offline-first follows process lifecycle and network unreliability: UI reads local data; network refreshes local SSoT.

### 🏗️ How it works internally

Modern Flow repositories expose Room/DataStore streams and refresh separately; `NetworkBoundResource` is 🔵 historical but useful as a mental model.

### Example

```kotlin
// 🔴 Wrong
class Repo(val api:Api){ suspend fun items()=api.items() }
```

```kotlin
// 🟢 Right
class OfflineRepo(val dao:Dao,val api:Api){ fun items()=dao.observe().map{it.map(Entity::asModel)}; suspend fun refresh(){ dao.upsert(api.items().map(Dto::asEntity)) } }
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Repository pattern at scale** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- Pull, push, delta tokens, and WorkManager queues are sync strategies with different failure modes.
- Optimistic updates need pending state, rollback, or reconciliation UI.
- Cache freshness is product policy, not a timestamp sprinkled everywhere.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Offline-first: <https://developer.android.com/topic/architecture/data-layer/offline-first>
- Room: <https://developer.android.com/training/data-storage/room>
- Cross-link: [11 · Data & Persistence](11-data-and-persistence.md)

---

## Domain layer and use cases

**In one line:** 🟠 Use cases earn their keep when they name reusable business operations; pass-through use cases are 🔺 ceremony.

### The problem it solves

Teams copy Clean diagrams and create one class per repository method, increasing files without adding policy.

### Why it was designed this way

The optional domain layer protects reusable business rules from UI/data details and keeps pure Kotlin tests fast.

### 🏗️ How it works internally

Good use cases compose repositories, validate input, and expose Flow/suspend domain results; `operator fun invoke` is ergonomic but not mandatory.

### Example

```kotlin
// 🔴 Wrong
class GetUserUseCase(val repo:Repo){ operator fun invoke(id:Id)=repo.user(id) }
```

```kotlin
// 🟢 Right
class CanStartCheckoutUseCase(val cart:CartRepo,val account:AccountRepo){ operator fun invoke(id:CartId)=combine(cart.cart(id),account.status(),::evaluate) }
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Domain layer and use cases** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- Use cases should name product operations like `CanStartCheckout`, not generic `UserUseCase`.
- Threading responsibility must be documented: use case main-safe or repository main-safe.
- Do not create one interface per use case unless variation exists.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Domain layer: <https://developer.android.com/topic/architecture/domain-layer>

---

## Data mapping

**In one line:** ✅ DTO ↔ domain ↔ UI models are often right because contracts evolve independently.

### The problem it solves

Server contracts, database schemas, and presentation needs change at different speeds.

### Why it was designed this way

Mapping absorbs fragmentation and backend/schema changes without leaking `@SerialName`, Room annotations, or formatted text across layers.

### 🏗️ How it works internally

Keep network/local models internal; map at boundaries; avoid reflective generic mappers in hot paths.

### Example

```kotlin
// 🔴 Wrong
@Composable fun UserCard(dto: NetworkUser){ Text(dto.user_name ?: "") }
```

```kotlin
// 🟢 Right
internal fun NetworkUser.asEntity()=UserEntity(id=id, name=name.orEmpty())
fun UserEntity.asExternalModel()=User(id=UserId(id), displayName=name)
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Data mapping** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- Three models are overkill only when contracts truly evolve together.
- DTO and entity types should usually be `internal` to data modules.
- Mapping allocation matters in hot paths; page and map at boundaries.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Offline-first model guidance: <https://developer.android.com/topic/architecture/data-layer/offline-first>
- Room entities: <https://developer.android.com/training/data-storage/room/defining-data>

---

## Dependency direction and enforcement

**In one line:** ✅ Architecture is real only when the build or CI rejects illegal edges.

### The problem it solves

Folders and diagrams decay under delivery pressure.

### Why it was designed this way

Gradle dependencies, Kotlin `internal`, custom lint, Konsist, and ArchUnit-style tests turn architecture into a mechanical rule.

### 🏗️ How it works internally

`api` exposes ABI to consumers; `implementation` hides it and reduces compile classpaths. ABI changes trigger broader recompilation.

### Example

```kotlin
// 🔴 Wrong
dependencies { implementation(project(":feature:profile")) } // feature cycle risk
```

```kotlin
// 🟢 Right
dependencies { implementation(project(":core:navigation-api")) } // shared contract, app wires implementations
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Dependency direction and enforcement** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- Use `implementation` by default; every `api` is an architecture decision.
- Kotlin `internal` is module-scoped; huge modules make it weak.
- Custom lint catches issues earlier; architecture tests are easier to start.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Modularization: <https://developer.android.com/topic/modularization>
- Gradle Java Library: <https://docs.gradle.org/current/userguide/java_library_plugin.html>
- Konsist: <https://github.com/LemonAppDev/konsist>

---

## Modularization

**In one line:** ✅ Modularization is a build, ownership, and delivery tool, not folder organization.

### The problem it solves

Monoliths slow builds, reviews, ownership, feature isolation, and optional delivery.

### Why it was designed this way

Gradle can compile/cache/test modules independently; teams can own APIs; Play can deliver feature splits.

### 🏗️ How it works internally

A multi-module app is a DAG; too many modules add configuration tax; convention plugins live in `build-logic` (details in [16](16-gradle-build-r8-delivery.md)).

### Example

```kotlin
// 🔴 Wrong
// :feature:checkout -> :feature:profile -> :feature:checkout
```

```kotlin
// 🟢 Right
// :app -> :feature:* ; :feature:* -> :core:* ; :build-logic provides convention plugins
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Modularization** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- NowInAndroid-style `app`, `feature:*`, `core:*`, `build-logic` is a strong default.
- Modularization costs include Gradle configuration, navigation indirection, DI plumbing, duplicated abstractions, and refactoring friction.
- Measure with `--scan`, `--profile`, dependency graph tools, and gradle-doctor.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Android modularization: <https://developer.android.com/topic/modularization>
- Now in Android: <https://github.com/android/nowinandroid>
- Cross-link: [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md)

---

## Dynamic feature modules / Play Feature Delivery

**In one line:** 🟠 Dynamic features reduce initial download for specific apps but add runtime and testing complexity.

### The problem it solves

Large rare features inflate initial install and conversion cost.

### Why it was designed this way

App Bundles and Play delivery serve split APKs conditionally/on-demand while keeping base install smaller.

### 🏗️ How it works internally

Dynamic modules use `com.android.dynamic-feature`, depend on base app, and may be installed via `SplitInstallManager`; code/resources may not exist until delivered.

### Example

```kotlin
// 🔴 Wrong
Class.forName("com.example.ar.ArActivity") // assumes installed
```

```kotlin
// 🟢 Right
SplitInstallRequest.newBuilder().addModule("ar_try_on").build() // observe session, handle failure
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Dynamic feature modules / Play Feature Delivery** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- Install-time, on-demand, conditional, and fast-follow delivery solve different product problems.
- Testing, Context/resource splitting, and SplitCompat are the real-world pain.
- Verdict: use when install-size win justifies operational tax; otherwise use normal modules plus R8/resource shrinking.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Play Feature Delivery: <https://developer.android.com/guide/playcore/feature-delivery>
- App Bundles: <https://developer.android.com/guide/app-bundle>

---

## Testing architecture

**In one line:** ✅ Each layer should be testable with realistic fakes at its boundary.

### The problem it solves

Mocks of every call couple tests to implementation and miss behavior.

### Why it was designed this way

Fakes model contracts; module boundaries define replacement points; Hilt/manual DI swap dependencies.

### 🏗️ How it works internally

UI tests render UiState; ViewModel tests assert Flow emissions/effects; repositories use fake network plus real/in-memory storage where useful.

### Example

```kotlin
// 🔴 Wrong
verify(repo).bookmark(id)
```

```kotlin
// 🟢 Right
val repo=TestBookmarksRepository(); vm.onBookmarkClick(id); assertThat(vm.uiState.value.bookmarked).isTrue()
```

### ⚠️ Caveats & gotchas

- Measure the trade-off on a low-end release build, not only on an emulator.
- The right boundary changes when process death, offline mode, ownership, or build time becomes the dominant force.
- Avoid generic abstractions that hide product language, lifecycle semantics, cache policy, or conflict policy.
- Document the failure mode you choose; Android will eventually exercise it.

### 🧠 Misconceptions

- Everyone believes **Testing architecture** is mainly about naming; actually it is about ownership, lifetime, dependency direction, and observable behavior.
- More layers do not automatically mean better architecture; each layer must prevent a concrete failure.
- A framework can enforce only the rules it models; it cannot replace design review.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Makes ownership explicit | Adds ceremony when applied blindly |
| Improves test seams | Can hide simple code |
| Scales across teams/modules | Requires mechanical enforcement |
| Improves observability | Needs conventions |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| State crosses lifetimes | Tiny prototype | Plain Kotlin |
| Multiple modules touch it | Boundary changes daily | One package |
| Process death/offline matters | Local visual state only | `remember` or plain holder |
| Build/test ownership matters | One caller and no policy | Inline it |

### Topic-specific advanced notes

- Google samples favor fakes/test doubles over mocks because behavior tests are less brittle.
- Run architecture tests for forbidden imports and module cycles.
- Use screenshot tests for loading/empty/error/content/adaptive state regressions.

### 🔍 How to observe it

- Kill the process with `adb shell am kill <package>` and relaunch from Recents.
- Use Gradle Build Scan or `--profile` when modules/build time are affected.
- Add debug logs around state transitions, constructors, subscriptions, and sync operation IDs.
- Write table-driven tests for the state/error/lifetime matrix.

### 📚 References

- Testing: <https://developer.android.com/training/testing>
- Now in Android testing: <https://github.com/android/nowinandroid>
- Cross-link: [17 · Testing](17-testing.md)

---

## Anti-patterns

**In one line:** 🔴 Architecture anti-patterns are lifetime, ownership, or dependency-direction bugs disguised as convenience.

| Anti-pattern | Why it fails | Replace with |
|---|---|---|
| God ViewModel | Too many reasons to change | State holder + use cases + repositories |
| Business logic in Composables/Activities | Lifecycle/recomposition makes behavior hard to test | ViewModel/domain/data |
| Context in domain | Android lifetime leaks inward | Pass values/abstractions |
| Repositories returning Android types | Data/domain need Android runtime | Domain models/Flow/suspend |
| One-impl interfaces everywhere | DI/file churn with no substitution | Concrete injection |
| EventBus 🔴 | Hidden producers and lifecycle leaks | Explicit events/effects/flows |
| Ambient singleton state | Dies on process death, pollutes tests | Repository + persistent SSoT |
| Public MutableStateFlow | Anyone mutates state | private mutable + public StateFlow |
| feature→feature dependency | Cycles and ownership coupling | App wiring/navigation contracts |
| core:common junk drawer | New monolith | Small owned core modules |

---

## Module graph and build-speed reference

```mermaid
flowchart TD
  app[:app] --> f1[:feature:for-you]
  app --> f2[:feature:bookmarks]
  app --> f3[:feature:settings]
  f1 --> data[:core:data]
  f2 --> data
  f3 --> data
  f1 --> ui[:core:ui]
  data --> db[:core:database]
  data --> net[:core:network]
  ui --> design[:core:designsystem]
  build[:build-logic] -. convention plugins .-> app
  build -. convention plugins .-> f1
```

| Configuration | Exposes dependency to consumers? | Use for | Build effect |
|---|---|---|---|
| implementation | No | Default | smaller compile classpath |
| api | Yes | public signatures only | broader ABI recompilation |
| compileOnly | Compile only | provided annotations/APIs | not packaged |
| runtimeOnly | Runtime only | engines/backends | not compile-visible |

---

## Architecture review bank

| # | Review question | Good evidence |
|---|---|---|
| 1 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 2 | What survives process death? | Test, trace, module graph, or code owner documented |
| 3 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 4 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 5 | What is an event vs state? | Test, trace, module graph, or code owner documented |
| 6 | Where is conflict policy? | Test, trace, module graph, or code owner documented |
| 7 | Which module owns API? | Test, trace, module graph, or code owner documented |
| 8 | Can feature navigate without cycle? | Test, trace, module graph, or code owner documented |
| 9 | What recompiles on ABI change? | Test, trace, module graph, or code owner documented |
| 10 | What fake proves behavior? | Test, trace, module graph, or code owner documented |
| 11 | Where are DTOs hidden? | Test, trace, module graph, or code owner documented |
| 12 | How is offline observed? | Test, trace, module graph, or code owner documented |
| 13 | What build scan improved? | Test, trace, module graph, or code owner documented |
| 14 | What did you choose not to modularize? | Test, trace, module graph, or code owner documented |
| 15 | What anti-pattern search is in CI? | Test, trace, module graph, or code owner documented |
| 16 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 17 | What survives process death? | Test, trace, module graph, or code owner documented |
| 18 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 19 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 20 | What is an event vs state? | Test, trace, module graph, or code owner documented |
| 21 | Where is conflict policy? | Test, trace, module graph, or code owner documented |
| 22 | Which module owns API? | Test, trace, module graph, or code owner documented |
| 23 | Can feature navigate without cycle? | Test, trace, module graph, or code owner documented |
| 24 | What recompiles on ABI change? | Test, trace, module graph, or code owner documented |
| 25 | What fake proves behavior? | Test, trace, module graph, or code owner documented |
| 26 | Where are DTOs hidden? | Test, trace, module graph, or code owner documented |
| 27 | How is offline observed? | Test, trace, module graph, or code owner documented |
| 28 | What build scan improved? | Test, trace, module graph, or code owner documented |
| 29 | What did you choose not to modularize? | Test, trace, module graph, or code owner documented |
| 30 | What anti-pattern search is in CI? | Test, trace, module graph, or code owner documented |
| 31 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 32 | What survives process death? | Test, trace, module graph, or code owner documented |
| 33 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 34 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 35 | What is an event vs state? | Test, trace, module graph, or code owner documented |
| 36 | Where is conflict policy? | Test, trace, module graph, or code owner documented |
| 37 | Which module owns API? | Test, trace, module graph, or code owner documented |
| 38 | Can feature navigate without cycle? | Test, trace, module graph, or code owner documented |
| 39 | What recompiles on ABI change? | Test, trace, module graph, or code owner documented |
| 40 | What fake proves behavior? | Test, trace, module graph, or code owner documented |
| 41 | Where are DTOs hidden? | Test, trace, module graph, or code owner documented |
| 42 | How is offline observed? | Test, trace, module graph, or code owner documented |
| 43 | What build scan improved? | Test, trace, module graph, or code owner documented |
| 44 | What did you choose not to modularize? | Test, trace, module graph, or code owner documented |
| 45 | What anti-pattern search is in CI? | Test, trace, module graph, or code owner documented |
| 46 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 47 | What survives process death? | Test, trace, module graph, or code owner documented |
| 48 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 49 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 50 | What is an event vs state? | Test, trace, module graph, or code owner documented |
| 51 | Where is conflict policy? | Test, trace, module graph, or code owner documented |
| 52 | Which module owns API? | Test, trace, module graph, or code owner documented |
| 53 | Can feature navigate without cycle? | Test, trace, module graph, or code owner documented |
| 54 | What recompiles on ABI change? | Test, trace, module graph, or code owner documented |
| 55 | What fake proves behavior? | Test, trace, module graph, or code owner documented |
| 56 | Where are DTOs hidden? | Test, trace, module graph, or code owner documented |
| 57 | How is offline observed? | Test, trace, module graph, or code owner documented |
| 58 | What build scan improved? | Test, trace, module graph, or code owner documented |
| 59 | What did you choose not to modularize? | Test, trace, module graph, or code owner documented |
| 60 | What anti-pattern search is in CI? | Test, trace, module graph, or code owner documented |
| 61 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 62 | What survives process death? | Test, trace, module graph, or code owner documented |
| 63 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 64 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 65 | What is an event vs state? | Test, trace, module graph, or code owner documented |
| 66 | Where is conflict policy? | Test, trace, module graph, or code owner documented |
| 67 | Which module owns API? | Test, trace, module graph, or code owner documented |
| 68 | Can feature navigate without cycle? | Test, trace, module graph, or code owner documented |
| 69 | What recompiles on ABI change? | Test, trace, module graph, or code owner documented |
| 70 | What fake proves behavior? | Test, trace, module graph, or code owner documented |
| 71 | Where are DTOs hidden? | Test, trace, module graph, or code owner documented |
| 72 | How is offline observed? | Test, trace, module graph, or code owner documented |
| 73 | What build scan improved? | Test, trace, module graph, or code owner documented |
| 74 | What did you choose not to modularize? | Test, trace, module graph, or code owner documented |
| 75 | What anti-pattern search is in CI? | Test, trace, module graph, or code owner documented |
| 76 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 77 | What survives process death? | Test, trace, module graph, or code owner documented |
| 78 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 79 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 80 | What is an event vs state? | Test, trace, module graph, or code owner documented |
| 81 | Where is conflict policy? | Test, trace, module graph, or code owner documented |
| 82 | Which module owns API? | Test, trace, module graph, or code owner documented |
| 83 | Can feature navigate without cycle? | Test, trace, module graph, or code owner documented |
| 84 | What recompiles on ABI change? | Test, trace, module graph, or code owner documented |
| 85 | What fake proves behavior? | Test, trace, module graph, or code owner documented |
| 86 | Where are DTOs hidden? | Test, trace, module graph, or code owner documented |
| 87 | How is offline observed? | Test, trace, module graph, or code owner documented |
| 88 | What build scan improved? | Test, trace, module graph, or code owner documented |
| 89 | What did you choose not to modularize? | Test, trace, module graph, or code owner documented |
| 90 | What anti-pattern search is in CI? | Test, trace, module graph, or code owner documented |
| 91 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 92 | What survives process death? | Test, trace, module graph, or code owner documented |
| 93 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 94 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 95 | What is an event vs state? | Test, trace, module graph, or code owner documented |
| 96 | Where is conflict policy? | Test, trace, module graph, or code owner documented |
| 97 | Which module owns API? | Test, trace, module graph, or code owner documented |
| 98 | Can feature navigate without cycle? | Test, trace, module graph, or code owner documented |
| 99 | What recompiles on ABI change? | Test, trace, module graph, or code owner documented |
| 100 | What fake proves behavior? | Test, trace, module graph, or code owner documented |
| 101 | Where are DTOs hidden? | Test, trace, module graph, or code owner documented |
| 102 | How is offline observed? | Test, trace, module graph, or code owner documented |
| 103 | What build scan improved? | Test, trace, module graph, or code owner documented |
| 104 | What did you choose not to modularize? | Test, trace, module graph, or code owner documented |
| 105 | What anti-pattern search is in CI? | Test, trace, module graph, or code owner documented |
| 106 | Who owns writes? | Test, trace, module graph, or code owner documented |
| 107 | What survives process death? | Test, trace, module graph, or code owner documented |
| 108 | Can stale content render while refreshing? | Test, trace, module graph, or code owner documented |
| 109 | What is impossible by type? | Test, trace, module graph, or code owner documented |
| 110 | What is an event vs state? | Test, trace, module graph, or code owner documented |
---

## Architecture quick-reference appendix

| # | Signal | Action | Tool |
|---|---|---|---|
| 1 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 2 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 3 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 4 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 5 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 6 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 7 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 8 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 9 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 10 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 11 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 12 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 13 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 14 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 15 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 16 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 17 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 18 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 19 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 20 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 21 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 22 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 23 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 24 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 25 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 26 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 27 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 28 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 29 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 30 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 31 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 32 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 33 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 34 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 35 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 36 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 37 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 38 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 39 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 40 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 41 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 42 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 43 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 44 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 45 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 46 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 47 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 48 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 49 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 50 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 51 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 52 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 53 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 54 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 55 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 56 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 57 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 58 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 59 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 60 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 61 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 62 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 63 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 64 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 65 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 66 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 67 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 68 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 69 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 70 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 71 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 72 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 73 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 74 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 75 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 76 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 77 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 78 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 79 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 80 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 81 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 82 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 83 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 84 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 85 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 86 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 87 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 88 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 89 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 90 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 91 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 92 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 93 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 94 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 95 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 96 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 97 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 98 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 99 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 100 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 101 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 102 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 103 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 104 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 105 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 106 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 107 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 108 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 109 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 110 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 111 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 112 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 113 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 114 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 115 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 116 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 117 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 118 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 119 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 120 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 121 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 122 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 123 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 124 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 125 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 126 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 127 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 128 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 129 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 130 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 131 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 132 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 133 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 134 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 135 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 136 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 137 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 138 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 139 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 140 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 141 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 142 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 143 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 144 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 145 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 146 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 147 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 148 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 149 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 150 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 151 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 152 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 153 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 154 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 155 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 156 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 157 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 158 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 159 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 160 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 161 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 162 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 163 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 164 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 165 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 166 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 167 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 168 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 169 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 170 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 171 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 172 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 173 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 174 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 175 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 176 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 177 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 178 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 179 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 180 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 181 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 182 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 183 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 184 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 185 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 186 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 187 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 188 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 189 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 190 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 191 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 192 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 193 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 194 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 195 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 196 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 197 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 198 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 199 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 200 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 201 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 202 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 203 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 204 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 205 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 206 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 207 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 208 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 209 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 210 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 211 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 212 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 213 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 214 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 215 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 216 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 217 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 218 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 219 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 220 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 221 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 222 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 223 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 224 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 225 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 226 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 227 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 228 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 229 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 230 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 231 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 232 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 233 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 234 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 235 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 236 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 237 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 238 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 239 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 240 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 241 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 242 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 243 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 244 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 245 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 246 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 247 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 248 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 249 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 250 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 251 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 252 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 253 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 254 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 255 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 256 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 257 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 258 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 259 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 260 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 261 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 262 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 263 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 264 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 265 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 266 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 267 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 268 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 269 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 270 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 271 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 272 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 273 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 274 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 275 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 276 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 277 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 278 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 279 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 280 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 281 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 282 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 283 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 284 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 285 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 286 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 287 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 288 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 289 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 290 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 291 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 292 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 293 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 294 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 295 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 296 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 297 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 298 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 299 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 300 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 301 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 302 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 303 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 304 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 305 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 306 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 307 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 308 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 309 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 310 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 311 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 312 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 313 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 314 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 315 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 316 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 317 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 318 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 319 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 320 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 321 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 322 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 323 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 324 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 325 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 326 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 327 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 328 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 329 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 330 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 331 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 332 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 333 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 334 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 335 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 336 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 337 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 338 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 339 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 340 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 341 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 342 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 343 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 344 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 345 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 346 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 347 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 348 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 349 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 350 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 351 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 352 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 353 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 354 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 355 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 356 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 357 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 358 | startup cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 359 | processor cost | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 360 | process death | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 361 | frame deadline | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 362 | module ABI | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 363 | offline conflict | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 364 | event replay | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 365 | state modelling | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 366 | scope mismatch | Verify the chosen boundary and document the trade-off | Test / trace / build scan |
| 367 | context leak | Verify the chosen boundary and document the trade-off | Test / trace / build scan |

---

**Previous:** [08 · The Classic View System & RecyclerView →](08-view-system-and-recyclerview.md)


---

---

## Worked vertical slice: bookmarks feature

**In one line:** ✅ A vertical slice proves architecture by showing exactly what crosses each boundary and what each boundary buys you.

### Feature goal

A feed item can be bookmarked while offline. The UI should update immediately, persist across process death, sync later, and roll back only when the server rejects the change authoritatively.

```mermaid
sequenceDiagram
    participant UI as ArticleCard Composable
    participant VM as FeedViewModel
    participant UC as ToggleBookmarkUseCase
    participant Repo as ArticlesRepository
    participant DB as Room ArticleDao
    participant Work as WorkManager SyncWorker
    participant API as ArticlesApi
    UI->>VM: onBookmarkClick(articleId)
    VM->>UC: invoke(articleId)
    UC->>Repo: toggleBookmark(articleId)
    Repo->>DB: transaction: optimistic local write + pending op
    DB-->>Repo: invalidation
    Repo-->>VM: Flow emits new Article
    VM-->>UI: UiState(bookmarked=true, sync=pending)
    Repo->>Work: enqueue bookmark sync
    Work->>API: PATCH bookmark
    API-->>Work: success / conflict / auth error
    Work->>DB: mark synced or rollback / conflict state
```

### Boundary-by-boundary code

```kotlin
@Composable
fun ArticleCard(
    article: ArticleUiModel,
    onBookmarkClick: (ArticleId) -> Unit,
) {
    IconToggleButton(
        checked = article.isBookmarked,
        onCheckedChange = { onBookmarkClick(article.id) },
    ) {
        Icon(
            imageVector = if (article.isBookmarked) Icons.Filled.Bookmark else Icons.Outlined.BookmarkBorder,
            contentDescription = "Bookmark",
        )
    }
}
```

**Boundary gain:** the Composable knows only render state and a callback. It does not know Room, WorkManager, auth, retry, or conflict policy.

```kotlin
data class FeedUiState(
    val articles: List<ArticleUiModel> = emptyList(),
    val refresh: RefreshStatus = RefreshStatus.Idle,
    val snackbar: String? = null,
)

class FeedViewModel(
    observeFeed: ObserveFeedUseCase,
    private val toggleBookmark: ToggleBookmarkUseCase,
) : ViewModel() {
    val uiState: StateFlow<FeedUiState> = observeFeed()
        .map { articles -> FeedUiState(articles = articles.map(Article::asUiModel)) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), FeedUiState(refresh = RefreshStatus.Loading))

    fun onBookmarkClick(id: ArticleId) = viewModelScope.launch {
        toggleBookmark(id)
    }
}
```

**Boundary gain:** the ViewModel owns screen state production and coroutine lifetime, but delegates business policy. It can be tested with fake use cases and virtual time.

```kotlin
class ToggleBookmarkUseCase(
    private val repository: ArticlesRepository,
) {
    suspend operator fun invoke(id: ArticleId) {
        repository.toggleBookmark(id)
    }
}
```

**Boundary gain:** this use case is thin today, but earns its keep if multiple screens, widgets, or workers share the same bookmark policy. If only one ViewModel ever calls it, inline it and avoid ceremony.

```kotlin
class OfflineFirstArticlesRepository(
    private val dao: ArticleDao,
    private val syncDao: SyncOperationDao,
    private val workManager: WorkManager,
    private val clock: Clock,
) : ArticlesRepository {
    override fun observeFeed(): Flow<List<Article>> = dao.observeFeed()
        .map { rows -> rows.map(ArticleEntity::asExternalModel) }

    override suspend fun toggleBookmark(id: ArticleId) {
        dao.withTransaction {
            val current = dao.getBookmarkState(id.value)
            val next = !current.isBookmarked
            dao.setBookmarked(
                id = id.value,
                bookmarked = next,
                syncState = SyncState.Pending,
                updatedAt = clock.now(),
            )
            syncDao.upsert(
                SyncOperationEntity.bookmark(
                    id = id.value,
                    desiredState = next,
                    idempotencyKey = "bookmark-${id.value}-${clock.now().toEpochMilliseconds()}",
                ),
            )
        }
        workManager.enqueueUniqueWork(
            "sync-bookmarks",
            ExistingWorkPolicy.KEEP,
            OneTimeWorkRequestBuilder<BookmarkSyncWorker>().build(),
        )
    }
}
```

**Boundary gain:** the repository makes the optimistic update atomic with the pending sync record. The UI updates from Room invalidation, not from a guessed in-memory flag.

### Same screen, three UI-state models

```kotlin
// Option A: one immutable data class.
data class SearchUiState(
    val query: String = "",
    val results: List<ArticleUiModel> = emptyList(),
    val refresh: RefreshStatus = RefreshStatus.Idle,
    val firstLoad: FirstLoadStatus = FirstLoadStatus.Loading,
)
```

| Avoids | Still risks | Best when |
|---|---|---|
| Partial updates when emitted as one object | Orthogonal flags can still combine badly | Screen has content plus independent controls |
| Stale data disappearing during refresh | `firstLoad` and `refresh` meanings can blur | Product wants content + refresh indicators |

```kotlin
// Option B: sealed hierarchy.
sealed interface SearchUiState {
    data object FirstLoading : SearchUiState
    data class Empty(val query: String) : SearchUiState
    data class Content(val query: String, val results: List<ArticleUiModel>, val refresh: RefreshStatus) : SearchUiState
    data class Failed(val query: String, val message: String) : SearchUiState
}
```

| Avoids | Still risks | Best when |
|---|---|---|
| Impossible states like loading + first-load error + content | Variant explosion | Phases are mutually exclusive |
| Ambiguous empty/error/loading rendering | Duplication of common fields | Interview-clear LCE modelling |

```kotlin
// Option C: multiple flows. Useful only when widgets are truly independent.
val query: StateFlow<String>
val results: StateFlow<List<ArticleUiModel>>
val refresh: StateFlow<RefreshStatus>
val selectedFilter: StateFlow<FeedFilter>
```

| Avoids | Still risks | Best when |
|---|---|---|
| Re-emitting a giant state for independent widgets | UI can observe inconsistent combinations between emissions | Independent panels with no atomic screen invariant |
| Boilerplate `copy` calls | Harder screenshot/state tests | Performance-sensitive independent controls |

### Events debate: loss matrix

```kotlin
// Channel: good for one collector and ephemeral effects.
private val _effects = Channel<FeedEffect>(Channel.BUFFERED)
val effects = _effects.receiveAsFlow()
```

```kotlin
// SharedFlow: useful for broadcast-style effects, but replay must be intentional.
private val _effects = MutableSharedFlow<FeedEffect>(extraBufferCapacity = 1, replay = 0)
val effects = _effects.asSharedFlow()
```

```kotlin
// Consumable state: durable enough to survive recreation, but must be acknowledged.
data class FeedUiState(val pendingSnackbar: ConsumableMessage? = null)
```

| Scenario | Channel | SharedFlow(replay=0) | SharedFlow(replay=1) | Consumable state |
|---|---|---|---|---|
| Config change during effect | Buffered event may survive if not consumed | Usually lost | Replayed, maybe duplicated | Survives until acknowledged |
| No active collector | Buffered until capacity, then suspend/drop by policy | Lost | Latest retained | Retained as state |
| Multiple collectors | One receives from Channel flow | All active collectors receive | All active and late collectors may receive | All see state unless acknowledgement is centralized |
| Process death | Lost | Lost | Lost | Lost unless persisted/saved |
| Navigation after payment | Risky unless idempotent | Risky | Duplicate risk | Better as durable transaction/session state |

### Flow-based offline sync without `RemoteMediator`

```kotlin
class FeedRefreshPolicy(private val clock: Clock) {
    fun shouldRefresh(lastSyncedAt: Instant?, force: Boolean): Boolean {
        if (force) return true
        if (lastSyncedAt == null) return true
        return clock.now() - lastSyncedAt > 30.minutes
    }
}

class RefreshFeedUseCase(
    private val repository: ArticlesRepository,
    private val policy: FeedRefreshPolicy,
) {
    suspend operator fun invoke(force: Boolean) {
        val metadata = repository.syncMetadata()
        if (policy.shouldRefresh(metadata.lastFeedSync, force)) {
            repository.refreshFeed()
        }
    }
}
```

| Conflict strategy | Mechanics | Use when | Caveat |
|---|---|---|---|
| Last-write-wins | Highest timestamp/version replaces old value | Low-value preferences | Clock skew and lost edits |
| Server-authoritative | Server response always decides final state | Payments, permissions, inventory | UI must explain rejected optimistic updates |
| Version vector | Each actor/device tracks version; conflicts become explicit | Collaborative/offline editing | More storage, protocol, and UX complexity |
| Merge-by-field | Independent fields merge, conflicting fields prompt/choose | Profile/settings forms | Requires product-specific merge rules |

### Gradle ABI rebuild example

```kotlin
// :core:network public API leak
api(project(":core:network"))
public data class FeedUiModel(val dto: NetworkArticleDto)
```

A change to `NetworkArticleDto` is now a public ABI change for the module exposing `FeedUiModel`. Downstream feature modules must recompile because their compile classpath changed.

```kotlin
// Boundary-preserving version
implementation(project(":core:network"))
public data class FeedUiModel(val id: ArticleId, val title: String)
internal fun NetworkArticleDto.asFeedUiModel(): FeedUiModel = FeedUiModel(id = ArticleId(id), title = title)
```

Now `NetworkArticleDto` can change without becoming feature ABI. The data module recompiles; consumers avoid a wide rebuild unless `FeedUiModel` changes.

### Cross-feature navigation solutions

| Solution | How it is wired | Dependency direction | Best fit |
|---|---|---|---|
| Core navigation contracts | `:core:navigation` owns route keys/interfaces | Features depend on core; app wires implementations | Simple apps with stable routes |
| DI multibindings | Each feature contributes `DestinationFactory` into a map | Feature contributes upward; app consumes registry | Plugin-like feature sets |
| Shared key module | `:feature:profile:api` exposes Nav3 keys; implementation stays hidden | Callers depend on API-only module | Large apps needing feature-owned contracts |

### Mechanical enforcement example

```kotlin
// Konsist-style architecture test: domain must remain Android-free.
@Test
fun domainDoesNotDependOnAndroid() {
    Konsist.scopeFromProject()
        .files
        .filter { it.path.contains("/domain/") }
        .assertFalse { file ->
            file.imports.any { it.name.startsWith("android.") || it.name.startsWith("androidx.compose.") }
        }
}
```

### Monolith-to-modules migration playbook

| Step | Move | Validation |
|---|---|---|
| 1 | Add `build-logic` convention plugins while still monolithic | No behavior change; build scripts shrink |
| 2 | Extract `:core:model` and `:core:common` only for stable pure Kotlin types | No Android dependencies leak inward |
| 3 | Extract `:core:database` and `:core:network` behind internal DTO/entity models | Room/API tests still pass |
| 4 | Extract `:core:data` repositories as SSoT owners | ViewModels still observe same flows |
| 5 | Extract one low-risk `:feature:*` with app-level navigation wiring | Module graph remains acyclic |
| 6 | Add architecture tests for forbidden imports and feature cycles | CI rejects regression |
| 7 | Repeat feature-by-feature; delete old app package only after ownership stabilizes | Build scan improves or rationale documented |

## 🔬 Precise definitions and internal walkthroughs

**In one line:** ✅ Senior architecture work starts by defining the word being argued about, then tracing the runtime path that proves the definition.

### Definitions people use loosely

| Term | Precise definition | Informal gloss | Common misuse |
|---|---|---|---|
| **Cold Flow** | A `Flow` whose upstream block starts separately for each collector | Recipe | Treating it like stored state |
| **Hot Flow** | A stream that exists independently of a particular collector, such as `StateFlow` or `SharedFlow` | Running broadcaster | Assuming late collectors receive all history |
| **Backpressure** | A producer/consumer coordination problem where producer speed exceeds consumer capacity | Too much data too fast | Believing every Flow operator buffers safely |
| **Idempotence** | Repeating an operation has the same externally visible result as doing it once | Safe retry | Retrying payments/bookmarks without request IDs |
| **Binary compatibility** | Already-compiled consumers can link against the changed artifact | Old APK/module still loads | Confusing with source compatibility |
| **Source compatibility** | Consumer source still compiles after the change | Recompile succeeds | Ignoring binary callers in published/internal APIs |
| **Stable ABI** | Public signatures and inline-visible constants/types remain compatible | Downstream modules need not recompile broadly | Exposing DTO/entity types through `api` |
| **Thread-safe** | Correct under concurrent access by multiple threads | Safe to share | Assuming it is also atomic at business-operation level |
| **Reentrant** | Can be safely called again before an earlier call finishes | Safe nested call | Confusing with thread-safe |
| **Atomic** | Observers cannot see a partial operation | All-or-nothing | Updating multiple flows separately |
| **Stable (Compose)** | Compose can assume reads are predictable for skip/recompose decisions | Change tracking contract | Equating with immutable |
| **Immutable** | Object state cannot change after construction through any reference | Cannot mutate | Using a `val MutableList` |
| **Memory leak** | Object remains strongly reachable after its intended lifetime | Should be collectible but is retained | Calling every large cache a leak |
| **Retention** | Object intentionally remains reachable longer | Deliberate holding | Ignoring whether lifetime is correct |
| **Churn** | Excess allocation/collection turnover | GC pressure | Mistaking for leak |
| **ANR** | Main thread or broadcast/service path fails platform responsiveness timeout | OS dialog / trace | Calling every slow frame an ANR |
| **Jank** | A frame misses its deadline | Visible stutter | Treating it like a crash |
| **Frozen frame** | A very long frame, often hundreds of ms | UI appears stuck | Ignoring because no ANR occurred |
| **Blocking** | Occupies a thread until completion | Thread cannot do other work | Using inside main/UI path |
| **Suspending** | Coroutine parks continuation without blocking the thread | Logical wait | Assuming underlying work is automatically non-blocking |

### End-to-end: Room SSoT → repository → ViewModel → Compose

1. A network refresh completes in a repository and writes entities inside a Room transaction.
2. Room commits the transaction, then its `InvalidationTracker` marks affected tables invalid.
3. A DAO `Flow` query is re-executed on Room's query executor and emits new entity rows.
4. The repository maps entities to external domain models. This is a boundary allocation, not per-frame drawing work.
5. The ViewModel combines repository flows, maps to immutable `UiState`, and stores the latest snapshot in `StateFlow` via `stateIn`.
6. `SharingStarted.WhileSubscribed(5_000)` keeps upstream active through short lifecycle gaps, then cancels collection to save CPU/battery.
7. Compose collects with `collectAsStateWithLifecycle`; lifecycle stops collection below the active state and restarts it when active again.
8. Compose reads the latest state during composition. If state objects are stable/immutable enough, recomposition can skip unaffected branches.

### End-to-end: feature navigation without feature cycles

1. `:core:navigation-api` defines a stable route key, for example `ProfileRoute(userId)`.
2. `:feature:profile` owns the implementation that renders that key and contributes it via app wiring or DI multibinding.
3. `:feature:checkout` emits `ProfileRoute(userId)` or calls a contract, but never imports profile implementation classes.
4. `:app` is the composition root that installs all feature destinations into the navigation graph.
5. The dependency direction is therefore `feature → core contract`, while runtime wiring flows through `app`.
6. A profile implementation change no longer forces checkout to compile unless the shared contract ABI changes.

### Internal failure diagnostics

| Symptom | Mechanism to inspect | Likely root cause | Fix |
|---|---|---|---|
| Refresh spinner restarts on rotation | `Flow.onStart` logs around `stateIn` | Sharing timeout too small or collection in Composable | Move to ViewModel and tune `WhileSubscribed` |
| Content disappears on refresh failure | UiState transition log | Loading state replaced content instead of modelling stale data | Use `Content(refresh = Failed(...))` |
| Small feature edit recompiles many modules | Gradle compile classpath / Build Scan | `api` leaked dependency ABI | Change to `implementation` or hide public type |
| Navigation module cycle | Module graph | Feature imported another feature implementation | Move keys/contracts to core or app wiring |
| Process death loses draft | `adb shell am kill` | Draft lived only in ViewModel/singleton | Persist draft or save minimal reconstruction key |

---

## 🧩 Design patterns in play

**In one line:** ✅ Android architecture is a composition of patterns; the useful part is naming the participants and dependency direction, not reciting the pattern label.

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| UDF screen loop | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 + [Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | UI observes immutable state; user actions are commands/events sent back to the owner. It is Observer-like, but lifecycle-aware collection means observers appear/disappear. | Subject = `StateFlow<UiState>` owned by ViewModel; Observer = Composable collector; Command = click/event function; dependency points UI → holder API, state flows holder → UI. |
| ViewModel state holder | [Facade](../android-design-patterns/04-structural-patterns.md#facade) 🟡 + [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | It hides repositories/use cases behind one screen API and exposes observable state. It is not a persistence owner. | Facade = `ProfileViewModel`; subsystems = repositories/use cases; observers = UI collectors; owner = `ViewModelStoreOwner`. |
| Repository | [Facade](../android-design-patterns/04-structural-patterns.md#facade) ✅ + [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | It presents one product data API while choosing local/network/sync/cache strategies internally. | Facade = repository interface/class; strategies = local data source, network data source, sync policy; clients = use cases/ViewModels. |
| Offline-first Room SSoT | [Mediator](../android-design-patterns/05-behavioral-patterns.md#mediator) 🟡 | Repository coordinates DAO, API, sync queue, conflict policy so they do not all talk to UI directly. | Mediator = repository; colleagues = DAO/API/WorkManager queue; observers = ViewModel flows. |
| Use case / interactor | [Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | A named operation object encapsulates a business action and its dependencies; `operator fun invoke` executes it. | Command = `SubmitOrderUseCase`; receiver = repositories/services; invoker = ViewModel/Worker; result = domain model/Flow. |
| DTO/entity/domain mapping | [Adapter](../android-design-patterns/04-structural-patterns.md#adapter) 🟡 | Mapping adapts one representation contract to another. It is not usually a GoF Adapter object; extension functions are often enough. | Adaptee = DTO/entity; target = domain/UI model; adapter = mapper function; client = repository/state holder. |
| MVI reducer | [State](../android-design-patterns/05-behavioral-patterns.md#state) 🟡 + [Reducer](../android-design-patterns/06-architectural-patterns.md#mvi) ✅ | Next state depends on current state plus action; side effects feed results back. | Context = store/ViewModel; State = `UiState`; transition = `reduce`; input = action/result; effect handler owns IO. |
| Navigation contracts | [Dependency Inversion](../android-design-patterns/02-solid-principles.md#dependency-inversion-principle-dip) ✅ | Features depend on stable route abstractions, not each other's implementations. | High-level feature = caller; abstraction = route key/contract; low-level feature = destination implementation; app wires both. |
| Gradle convention plugin | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | Shared build setup defines the skeleton; modules supply parameters. | Template = convention plugin; hooks = extension values; clients = Android library/app modules. |
| `RecyclerView.Adapter` naming contrast | **Not** GoF Adapter 🔴 | Despite the name, it is closer to data source + factory for ViewHolders than structural Adapter. | Factory-ish participant = `onCreateViewHolder`; binder = `onBindViewHolder`; product = `ViewHolder`; owner = `RecyclerView`. |

```mermaid
flowchart LR
  UI[Composable Observer] -->|event command| VM[ViewModel Facade]
  VM -->|invoke| UC[UseCase Command]
  UC --> Repo[Repository Facade/Mediator]
  Repo --> DAO[DAO]
  Repo --> API[Network API]
  DAO -->|Flow emission| Repo -->|StateFlow| VM -->|UiState| UI
```

---

## 🎤 Senior-level questions

1. **Why does Google's architecture put the data layer below an optional domain layer instead of letting ViewModels call Retrofit directly?**  
   The data layer owns business data policy: source of truth, freshness, conflicts, offline reads, and sync. A ViewModel calling Retrofit couples a screen lifetime to network availability and loses the ability to render from Room/DataStore after process death. The optional domain layer is for reusable business operations, not for mandatory ceremony. The caveat is that a tiny online-only screen may not need a use case, but it still benefits from a repository boundary if policy can grow.

2. **Why was `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)` designed as the canonical screen pattern?**  
   Repository flows are often cold: each collector starts upstream work. `stateIn` converts them into a hot `StateFlow` with a latest value that Compose can read synchronously. `WhileSubscribed(5_000)` keeps the upstream alive across short lifecycle gaps such as rotation, avoiding unnecessary Room query/network restart churn. The caveat is that the timeout is policy: location, sensors, or expensive upstreams may need a different value.

3. **Production bug: after rotation, a snackbar appears twice. Diagnose it.**  
   The likely cause is modelling a one-off effect as durable state, such as `UiState(showSnackbar = true)`, and not clearing it atomically after handling. Rotation recreates the collector and re-reads the same true value. Use a `Channel`, carefully configured `SharedFlow`, or an event token with acknowledgement depending on whether loss or replay is acceptable. Test by emitting the effect, rotating, and asserting it is not handled twice.

4. **Production bug: a small change in `:core:network` recompiles many feature modules. What do you inspect?**  
   Inspect Gradle compile classpaths and `api` dependencies. If a module exposes Retrofit DTOs or network types through an `api` dependency or public signature, those types become ABI for consumers. Change dependencies to `implementation`, hide DTOs with `internal`, and expose stable domain models. The caveat is that true public API modules may legitimately need `api`; those should be rare and reviewed.

5. **When is a sealed UI state better than one immutable data class?**  
   Use a sealed hierarchy when phases are mutually exclusive and invalid combinations are dangerous: first loading, permission denied, failed, empty, and content. A data class is better when fields are mostly orthogonal, such as filters, selected tab, and refresh status. The internal difference is sum type versus product type: sealed classes restrict possible variants, while a data class allows every property combination. The caveat is variant explosion; nested value objects often beat a giant sealed tree.

6. **Why is Room-as-SSoT better than network-as-SSoT for offline-first screens?**  
   Room persists across process death and exposes invalidation-driven `Flow`s, so UI can render immediately and react when sync writes land. Network is slow, unreliable, and unavailable during tunnels, airplane mode, and captive portals. The repository updates local storage from network, then Room's `InvalidationTracker` causes DAO flows to emit. The caveat is conflict resolution: Room being readable SSoT does not decide server truth for writes.

7. **Production bug: users lose an in-progress checkout after returning from Recents. What architecture question do you ask first?**  
   Ask which state was durable and which was only retained. ViewModel state survives configuration change but not process death; singletons also die with the process. Persist the draft or enough reconstruction keys in Room/DataStore/SavedStateHandle depending on size and sensitivity. Verify with `adb shell am kill <package>` rather than only rotating the device.

8. **Why can modularization make builds slower instead of faster?**  
   Every Gradle module adds configuration and dependency-management overhead. If the graph is a long chain or everything leaks through `api`, Gradle cannot parallelize much and ABI changes cascade. Modularization speeds builds only when modules are cohesive, dependency edges are shallow, and public ABI is stable. Measure with Build Scan critical path and configuration time before declaring victory.

9. **How do you let `:feature:checkout` navigate to profile without depending on `:feature:profile`?**  
   Put stable route keys or navigation contracts in a shared core module, or have features contribute destinations via DI multibindings that the app module collects. Checkout emits `ProfileRoute(userId)`; profile owns rendering that key; app wires both into the graph. The dependency direction stays feature → contract, not feature → feature implementation. With Nav3, shared serializable keys make this cleaner, but contract stability becomes important.

10. **Why are fakes often better than mocks at architecture boundaries?**  
   Fakes implement the same boundary contract and produce behavior, such as Flow emissions after a bookmark write. Mocks often assert implementation calls and break when internals change without changing behavior. Google's samples, including Now in Android, lean toward fakes/test doubles for this reason. The caveat is fake drift: important failure modes such as sync errors and conflicts must be modelled or covered by integration tests.

11. **When is `NetworkBoundResource` still useful, and why is it tagged historical?**  
   It is useful as a mental model for query-local, fetch-remote, save-local, observe-local. It is historical because modern Kotlin Flow repositories often separate observation from refresh and model loading/error/stale content more explicitly. The underlying mechanics still matter: local invalidation drives UI, not the network response object. Avoid copying a generic wrapper if it cannot express your product's freshness or conflict policy.

12. **What is the difference between binary compatibility and source compatibility in module APIs?**  
   Source compatibility means consumers can recompile after your change. Binary compatibility means already-compiled consumers can still link and run. Android app modules mostly feel this as incremental build invalidation, while published AARs also care about external binary consumers. If your architecture chapter touches stable public modules that may become libraries, cross-check [24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md).

## ✅ Best practices checklist

- [ ] **Hard rule:** Drive screens from immutable `UiState`; never expose `MutableStateFlow` or mutable collections to UI callers.
- [ ] **Hard rule:** Keep Activities, Fragments, and Composables as rendering/interaction edges, not owners of business data.
- [ ] **Hard rule:** Make one class or layer the single source of truth for each data type; do not allow competing writers.
- [ ] **Hard rule:** Read offline-capable app data from local storage first; treat network as refresh/sync unless the feature is explicitly online-only.
- [ ] **Hard rule:** Keep `Context`, `Resources`, navigation controllers, Retrofit DTOs, and Room entities out of the domain layer.
- [ ] **Hard rule:** Use `implementation` by default; use `api` only when a dependency type is deliberately part of a module's public ABI.
- [ ] **Hard rule:** Prevent feature-to-feature dependency cycles; route through app wiring, navigation contracts, or DI multibindings.
- [ ] **Hard rule:** Keep DTOs and entities `internal` to data modules when possible; expose stable domain/external models instead.
- [ ] **Hard rule:** Model first load, empty success, refresh over stale content, refresh failure, and first-load failure as distinct UI states.
- [ ] **Hard rule:** Convert cold repository flows to screen `StateFlow` with `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)` unless measurement justifies a different policy.
- [ ] **Judgement call:** Add a domain/use-case layer only when it names reusable business policy or reduces ViewModel complexity.
- [ ] **Judgement call:** Prefer a single immutable data-class `UiState` for mostly orthogonal fields; prefer sealed state when phases are mutually exclusive.
- [ ] **Judgement call:** Use Channel/SharedFlow for ephemeral effects only after deciding whether loss, replay, or duplication is the acceptable failure mode.
- [ ] **Judgement call:** Choose MVI/reducers when transition replay/debugging matters; avoid frameworks for simple screens with disciplined StateFlow MVVM.
- [ ] **Judgement call:** Modularize around ownership, build-time evidence, reuse, or delivery needs; do not split modules only to mirror folders.
- [ ] **Judgement call:** Use dynamic feature modules only when install-size or conditional-delivery value exceeds testing, navigation, DI, and SplitCompat tax.
- [ ] **Hard rule:** Enforce architecture mechanically with Gradle boundaries, `internal`, custom lint, Konsist/ArchUnit-style tests, or CI module-graph checks.
- [ ] **Hard rule:** Test ViewModels with fakes and state/effect assertions; avoid mocks that only verify repository method calls.
- [ ] **Hard rule:** Verify architecture changes with process-death, airplane-mode, rotation, and Gradle build-impact checks before calling them complete.

**Next:** [10 · Dependency Injection at Scale →](10-dependency-injection.md)


