# 10 · Dependency Injection at Scale

> Dependency injection is not magic object creation. It is a way to make ownership, lifetime, configuration, test seams, and startup cost explicit enough that a large Android app can still be changed safely.

**In this chapter:** [DI mental model](#di-mental-model) · [DI vs Service Locator vs manual construction](#di-vs-service-locator-vs-manual-construction) · [Manual DI](#manual-di) · [Dagger 2 internals](#dagger-2-internals) · [Dagger bindings and generated code](#dagger-bindings-and-generated-code) · [Scopes](#scopes) · [Providers qualifiers multibindings assisted injection](#providers-qualifiers-multibindings-assisted-injection) · [Dagger errors and build cost](#dagger-errors-and-build-cost) · [Hilt](#hilt) · [Koin](#koin) · [Other options](#other-options) · [Cross-cutting concerns](#cross-cutting-concerns) · [Cost and performance](#cost-and-performance) · [Migration playbooks](#migration-playbooks)

---

## DI mental model

**In one line:** ✅ DI turns construction into an explicit graph so behavior code can stay behavior code.

| Concern | Without DI discipline | With DI done well |
|---|---|---|
| Testability | Real network/db hidden inside classes | Constructor fakes |
| Error timing | First runtime lookup | Compile/verification failure |
| Startup | Hidden eager singletons | Lazy/provider policy |
| Build time | No processors but hand wiring | Generated/runtime graph trade-off |
| Ownership | Globals | Scopes/components |
| Android lifetime | Context leaks | qualified contexts |

```mermaid
flowchart LR
  App[Application/composition root] --> Graph[Object graph]
  Graph --> VM[ViewModels]
  Graph --> Repo[Repositories]
  Graph --> Worker[Workers]
  Repo --> Api[Network API]
  Repo --> Db[Room]
  VM --> UseCase[Use cases]
```

---

## DI vs Service Locator vs manual construction

**In one line:** ✅ DI passes dependencies in; service locators are queried; manual construction wires directly.

### The problem it solves

The consequence at scale is dependency visibility, testability, error timing, and startup control.

### Why it was designed this way

Android lifetimes make hidden lookup risky: Activity, ViewModel, repository, and worker objects need different owners.

### 🏗️ How it works internally

Dagger resolves compile-time binding keys; Koin resolves runtime definitions; manual DI is ordinary Kotlin references.

### Example

```kotlin
// 🔴 Wrong
object Services{ lateinit var api:Api }; class UseCase{ val api=Services.api }
```

```kotlin
// 🟢 Right
class UseCase(private val api:Api, private val clock:Clock)
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **DI vs Service Locator vs manual construction** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Service locator can be acceptable at app/plugin edges but not buried in domain code.
- Manual construction is genuinely fine until transitive plumbing dominates.
- DI affects testability, startup cost, build time, and error timing.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Dagger guide: <https://dagger.dev/dev-guide/>
- Android DI: <https://developer.android.com/training/dependency-injection>

---

## Manual DI

**In one line:** ✅ Manual DI is the baseline: an AppContainer builds objects and factories.

### The problem it solves

Small apps do not need generated graphs; plumbing breaks as features and runtime parameters grow.

### Why it was designed this way

It has zero processor cost and mirrors process lifetime when owned by Application.

### 🏗️ How it works internally

The container owns process-scoped objects; factories create shorter-lived ViewModels/presenters/workers.

### Example

```kotlin
// 🔴 Wrong
class VM:ViewModel(){ val repo=Repo(Api()) }
```

```kotlin
// 🟢 Right
class AppContainer(app:Application){ val repo by lazy{ Repo(Db.create(app), Api.create()) }; fun vmFactory()=viewModelFactory{ initializer{ VM(repo) } } }
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Manual DI** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Do not let every class reach into the container; only composition roots should.
- Activity context must never be stored in an Application-scoped container.
- Manual factories multiply quickly with many features and assisted/runtime parameters.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Manual DI: <https://developer.android.com/training/dependency-injection/manual>

---

## Dagger 2 internals

**In one line:** ✅ Dagger builds a directed acyclic graph at compile time and generates factories.

### The problem it solves

Reflection DI shifted failures to runtime; Dagger pays build cost to make graph errors compile-time.

### Why it was designed this way

Cold start and frame deadline prefer generated method calls over reflection/classpath scanning.

### 🏗️ How it works internally

The processor reads `@Inject`, modules, components, qualifiers, scopes, multibindings; emits `DaggerXComponent`, `*_Factory`, `*_MembersInjector`.

### Example

```kotlin
// 🔴 Wrong
class Tracker{ val client=RealClient() }
```

```kotlin
// 🟢 Right
class Tracker @Inject constructor(val client:Client, val clock:Clock)
@Component interface AppComponent{ fun tracker():Tracker }
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Dagger 2 internals** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- The graph key is type plus qualifier.
- Dagger 2 does not use runtime reflection scanning.
- Compile-time errors are the feature, not a side effect.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Dagger guide: <https://dagger.dev/dev-guide/>
- Dagger KSP: <https://dagger.dev/dev-guide/ksp.html>

---

## Dagger bindings and generated code

**In one line:** ✅ Prefer constructor injection and `@Binds`; use `@Provides` only when construction needs code.

### The problem it solves

Dagger needs binding rules for interfaces, third-party objects, builders, and runtime config.

### Why it was designed this way

`@Binds` is an abstract alias and cheaper/clearer than a `@Provides` function that only returns its parameter.

### 🏗️ How it works internally

Components hold Providers; factories call constructors/provider methods; component factories accept `@BindsInstance` runtime graph values.

### Example

```kotlin
// 🔴 Wrong
@Provides fun repo(impl:RealRepo):Repo=impl
```

```kotlin
// 🟢 Right
@Module interface M{ @Binds fun repo(impl:RealRepo):Repo }
@Component.Factory interface F{ fun create(@BindsInstance app:Application):C }
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Dagger bindings and generated code** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- `@Inject` constructor is the default for classes you own.
- `@Provides` belongs around third-party builders or values needing logic.
- Field injection is mainly for framework-created Android classes.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Dagger users guide: <https://dagger.dev/dev-guide/>

---

## Scopes

**In one line:** ✅ A scope means one instance per component instance, not one global forever.

### The problem it solves

Misreading `@Singleton` causes leaks, stale state, and test pollution.

### Why it was designed this way

Scopes cache only when identity/lifetime correctness requires it; memory pressure argues for restraint.

### 🏗️ How it works internally

Scoped providers are memoized, conceptually like DoubleCheck; unscoped bindings are recreated per request.

### Example

```kotlin
// 🔴 Wrong
@Singleton class ActivityFormatter @Inject constructor(val activity:Activity)
```

```kotlin
// 🟢 Right
@Scope annotation class CheckoutScope
@CheckoutScope class CheckoutDraft @Inject constructor()
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Scopes** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- `@Singleton` in Dagger/Hilt means one per SingletonComponent instance.
- Scope for correctness first; performance second and only after measurement.
- Never app-scope objects holding Activity, Fragment, or View.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Hilt components: <https://dagger.dev/hilt/components.html>

---

## Providers qualifiers multibindings assisted injection

**In one line:** ✅ Ask for the right shape: direct, Provider, Lazy, qualified, multibound, or assisted.

### The problem it solves

Real graphs need deferred creation, same-type variants, feature contributions, and runtime parameters.

### Why it was designed this way

Provider defers; Lazy defers and memoizes per site; qualifiers disambiguate; multibindings decouple modules; assisted factories handle runtime args.

### 🏗️ How it works internally

Dagger generates collection factories for sets/maps and assisted factory implementations for graph+runtime dependencies.

### Example

```kotlin
// 🔴 Wrong
class Repo @Inject constructor(val dispatcher:CoroutineDispatcher)
```

```kotlin
// 🟢 Right
@Qualifier annotation class IoDispatcher
class Repo @Inject constructor(@IoDispatcher val dispatcher:CoroutineDispatcher, val plugins:Set<@JvmSuppressWildcards Plugin>)
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Providers qualifiers multibindings assisted injection** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Use custom qualifiers over stringly `@Named` for important app policy.
- Multibindings are killer for ViewModel factories, plugin registries, worker factories, and navigation contributions.
- Assisted injection is for runtime parameters like IDs, not for dependencies you forgot to bind.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Multibindings: <https://dagger.dev/dev-guide/multibindings.html>
- Assisted injection: <https://dagger.dev/dev-guide/assisted-injection.html>

---

## Dagger errors and build cost

**In one line:** ✅ Dagger errors are graph proofs; read the dependency path bottom-up.

### The problem it solves

Missing bindings and scope errors are intimidating until treated as a path to the missing key.

### Why it was designed this way

Compile-time failures shift bugs left; Dagger KSP (KSP2) has been stable since late 2023 (2.50+) and is the standard Kotlin processor path; KAPT is the legacy path.

### 🏗️ How it works internally

Hilt aggregation lets bindings across modules be visible; `enableAggregatingTask` improves incrementality over old experimental aggregation.

### Example

```kotlin
// 🔴 Wrong
interface Api; class Repo @Inject constructor(api:Api) // missing binding
```

```kotlin
// 🟢 Right
@Module @InstallIn(SingletonComponent::class) interface B{ @Binds fun api(impl:RetrofitApi):Api }
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Dagger errors and build cost** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- KSP processors cannot resolve types generated only by KAPT processors when Dagger needs to inspect them.
- Use `hilt { enableAggregatingTask = true }` where documented.
- Options like `dagger.fastInit` and experimental error messages must be verified against current Dagger docs and measured.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Dagger KSP: <https://dagger.dev/dev-guide/ksp.html>
- Hilt Gradle setup: <https://dagger.dev/hilt/gradle-setup.html>
- Migrate to KSP: <https://developer.android.com/build/migrate-to-ksp>

---

## Hilt

**In one line:** ✅ Hilt is Dagger plus Android's standard component hierarchy and generated entry-point boilerplate.

### The problem it solves

Plain Dagger required every Android app to reinvent Activity/Fragment/ViewModel/Worker/test wiring.

### Why it was designed this way

Hilt maps graph lifetimes to Android lifetimes and the Gradle plugin performs bytecode transformation/superclass replacement for easier entry points.

### 🏗️ How it works internally

`@HiltAndroidApp`, `@AndroidEntryPoint`, `@InstallIn`, `@HiltViewModel`, `@EntryPoint`, and `@HiltWorker` generate/attach the Dagger graph. The Hilt Gradle plugin rewrites `@AndroidEntryPoint`-annotated classes at compile time to extend a generated `Hilt_*` superclass that performs field injection and wires Android lifecycle hooks.

### Example

```kotlin
// 🔴 Wrong
class Worker(...){ val repo=Global.repo }
```

```kotlin
// 🟢 Right
@HiltViewModel class VM @Inject constructor(repo:Repo, savedStateHandle:SavedStateHandle):ViewModel()
@HiltWorker class W @AssistedInject constructor(@Assisted ctx:Context,@Assisted p:WorkerParameters, repo:Repo):CoroutineWorker(ctx,p)
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Hilt** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Testing uses `@HiltAndroidTest`, `HiltTestApplication`, `@UninstallModules`, `@BindValue`, and `HiltAndroidRule` before launching Activities.
- Multi-module Hilt modules should live near their implementation but install into the lifetime they need.
- `@EntryPoint` is an escape hatch for non-Hilt classes, not a general service locator.
- `@HiltWorker` requires the `Application` to implement `Configuration.Provider` and remove the default WorkManager initializer from the manifest so WorkManager picks up the Hilt-provided `WorkerFactory`.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Hilt: <https://dagger.dev/hilt/>
- Hilt components: <https://dagger.dev/hilt/components.html>
- Hilt testing: <https://dagger.dev/hilt/testing.html>

---

## Koin

**In one line:** 🟠 Koin is runtime DI/service-locator-ish Kotlin DSL: fast setup/builds, later failures unless verified.

### The problem it solves

Teams may prioritize readable setup, low codegen, KMP, or iteration speed over compile-time graph proof.

### Why it was designed this way

Definitions live in a runtime registry; classic DSL avoids annotation processing; annotations/KSP narrow the safety gap.

### 🏗️ How it works internally

`single`, `factory`, `scoped`, `viewModel`, `koinInject()`, `koinViewModel()`, and `verify()`/compiler checks manage resolution.

### Example

```kotlin
// 🔴 Wrong
class UseCase{ val repo:Repo by inject() }
```

```kotlin
// 🟢 Right
val m = module { single<Repo>{ RealRepo(get()) }; factory{ UseCase(get()) }; viewModel{ VM(get()) } }
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Koin** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Prefer constructor injection for app classes even when Koin creates them.
- Run `verify()` or annotation compiler checks in CI.
- Koin Compose offers `koinInject()`, `koinViewModel()`, and Navigation 3 integration packages.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Koin docs: <https://insert-koin.io/docs/>
- Koin Compose: <https://insert-koin.io/docs/reference/koin-compose/compose/>
- Koin verify: <https://insert-koin.io/docs/reference/koin-test/verify/>

---

## Other options

**In one line:** 🟠 The ecosystem includes kotlin-inject, kotlin-inject-anvil, Anvil, Metro, Toothpick, and factory functions.

### The problem it solves

Teams may need KMP compile-time DI, contribution merging, legacy support, or no framework.

### Why it was designed this way

Kotlin 2/KSP2 makes KAPT legacy; official Square Anvil says deprecated/K1-only; verify newer tools before betting product architecture.

### 🏗️ How it works internally

Most options either generate factories at compile time or keep runtime registries; choose based on error timing, KMP, Android integration, and maintenance.

### Example

```kotlin
// 🔴 Wrong
plugins { id("trendy.di") } // no compatibility check
```

```kotlin
// 🟢 Right
fun createFormatter(clock:Clock, locale:Locale)=InvoiceFormatter(clock, locale)
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Other options** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- kotlin-inject is KSP/KMP-friendly but does not give Hilt's Android hierarchy.
- Official Square Anvil is legacy/maintenance for K1; Anvil-KSP forks are migration bets.
- Plain factory functions remain the best choice for small leaf graphs.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- kotlin-inject: <https://github.com/evant/kotlin-inject>
- Square Anvil: <https://github.com/square/anvil>
- Metro: <https://github.com/ZacSweers/metro>

---

## Cross-cutting concerns

**In one line:** ✅ DI is where dispatchers, contexts, clocks, flags, and cycle policy become explicit.

### The problem it solves

Hardcoded `Dispatchers.IO`, `System.currentTimeMillis`, wrong Context, and static flags make tests flaky and leaks likely.

### Why it was designed this way

Qualifiers make same-type policy visible; Android context lifetimes must match graph scopes.

### 🏗️ How it works internally

Inject dispatchers, Clock/TimeSource, feature-flag readers, and `@ApplicationContext`/`@ActivityContext`; use Provider only as a deliberate deferred edge.

### Example

```kotlin
// 🔴 Wrong
withContext(Dispatchers.IO){ }; val t=System.currentTimeMillis()
```

```kotlin
// 🟢 Right
class Exporter @Inject constructor(@IoDispatcher val io:CoroutineDispatcher, val clock:Clock, @ApplicationContext val app:Context)
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Cross-cutting concerns** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Wrong context qualifier is a leak risk, not style.
- Feature flags should be observable and testable, not ambient static booleans.
- Provider can defer circular-ish edges, but true cycles usually need ownership redesign.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Coroutine best practices: <https://developer.android.com/kotlin/coroutines/coroutines-best-practices>
- Hilt Android: <https://developer.android.com/training/dependency-injection/hilt-android>

---

## Cost and performance

**In one line:** ✅ DI cost is cold-start work, generated/runtime lookup code, class loading, and build processing.

### The problem it solves

Frameworks make eager singletons and startup SDK initialization easy to hide.

### Why it was designed this way

Dagger/Hilt provider calls are cheap; provider contents may be expensive. Koin starts a registry. KAPT/KSP affect build time.

### 🏗️ How it works internally

Components store providers; scoped instances are often lazy until requested; Lazy/Provider can move work after first frame but may cause interaction jank.

### Example

```kotlin
// 🔴 Wrong
override fun onCreate(){ component.analytics().start(); component.ml().load() }
```

```kotlin
// 🟢 Right
class VM @Inject constructor(val analytics:Lazy<Analytics>, val model:Provider<Model>)
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Cost and performance** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Generated-class count matters less than code on the startup path, but both are measurable.
- Prefer Lazy/Provider for expensive non-first-frame objects, then warm deliberately.
- R8 keep rules should be minimal; broad rules increase APK/method cost.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- App startup: <https://developer.android.com/topic/performance/appstartup>
- Macrobenchmark: <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- Cross-link: [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md)

---

## Migration playbooks

**In one line:** 🟠 Migrate DI only when graph correctness, testability, startup, or build metrics improve.

### The problem it solves

DI migrations touch constructors, modules, tests, entry points, and build logic; big-bang migrations fail noisily.

### Why it was designed this way

Move feature slices; keep constructor injection stable; adapt old graph behind narrow interfaces; measure before/after.

### 🏗️ How it works internally

Dagger→Hilt maps components/modules to Hilt components. Koin→Hilt replaces runtime DSL with `@Inject`/`@Binds`/`@Provides` and removes hidden lookup.

### Example

```kotlin
// 🔴 Wrong
// big bang: rewrite all modules at once
```

```kotlin
// 🟢 Right
class LegacyPaymentsAdapter @Inject constructor(val legacy:LegacyLocator):PaymentsGateway { override suspend fun pay(r:Req)=legacy.gateway().pay(r) }
```

### ⚠️ Caveats & gotchas

- Measure startup, generated code, and build tasks; intuition is often wrong.
- Scope annotations are lifetime contracts, not decorations.
- Avoid hidden lookup in domain/business classes; prefer constructor injection.
- Keep runtime parameters explicit with factories or assisted injection.

### 🧠 Misconceptions

- Everyone believes **Migration playbooks** is mainly about object creation; actually it is about lifetime, error timing, test seams, and startup cost.
- DI does not require a framework; constructor injection is the core idea.
- Generated DI does not remove architecture decisions; it makes graph mistakes louder.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Dependencies are explicit | More setup and vocabulary |
| Tests can replace collaborators | Build/runtime overhead varies |
| Lifetimes can be reviewed | Wrong scopes leak memory |
| Errors can move earlier | Generated/runtime graph debugging needed |

### 🎯 When to use / when to avoid

| Use when | Avoid when | Use something else instead |
|---|---|---|
| Class has collaborators | Object is a pure value | Direct construction |
| Tests need fakes | No variation/test seam exists | Plain constructor |
| Lifetime matters | Tiny leaf graph | Factory function |
| Modules contribute bindings | Graph is small/manual | AppContainer |

### Topic-specific advanced notes

- Dagger → Hilt: migrate one entry point/module slice at a time.
- Koin → Hilt: remove hidden lookup first; then convert bindings.
- Sometimes the correct answer is not migrating; isolate the legacy graph and improve tests.

### 🔍 How to observe it

- Inspect generated sources such as `Dagger*Component`, `*_Factory`, and Hilt classes.
- Run Gradle Build Scan to see KSP/KAPT/Hilt aggregation cost.
- Use Perfetto or Macrobenchmark for Application `onCreate` and first frame.
- Use LeakCanary for context/scope leaks and unit tests for graph overrides.

### 📚 References

- Hilt migration: <https://dagger.dev/hilt/migration-guide.html>
- Koin docs: <https://insert-koin.io/docs/>

---

## Hilt component hierarchy

```mermaid
flowchart TD
  Singleton[SingletonComponent\n@Singleton\nApplication process]
  ActivityRetained[ActivityRetainedComponent\n@ActivityRetainedScoped]
  Activity[ActivityComponent\n@ActivityScoped]
  ViewModel[ViewModelComponent\n@ViewModelScoped]
  Fragment[FragmentComponent\n@FragmentScoped]
  View[ViewComponent\n@ViewScoped]
  ViewWithFragment[ViewWithFragmentComponent\n@ViewScoped]
  Service[ServiceComponent\n@ServiceScoped]
  Singleton --> ActivityRetained
  Singleton --> Service
  ActivityRetained --> Activity
  ActivityRetained --> ViewModel
  Activity --> Fragment
  Activity --> View
  Fragment --> ViewWithFragment
```

| Component | Scope | Created | Destroyed | Default bindings |
|---|---|---|---|---|
| SingletonComponent | @Singleton | Application#onCreate | process death | Application |
| ActivityRetainedComponent | @ActivityRetainedScoped | Activity onCreate | final onDestroy | ActivityRetainedLifecycle |
| ViewModelComponent | @ViewModelScoped | ViewModel created | ViewModel cleared | SavedStateHandle |
| ActivityComponent | @ActivityScoped | Activity onCreate | Activity onDestroy | Activity |
| FragmentComponent | @FragmentScoped | Fragment onAttach | Fragment onDestroy | Fragment |
| ViewComponent | @ViewScoped | View super | View destroyed | View |
| ServiceComponent | @ServiceScoped | Service onCreate | Service onDestroy | Service |

---

## Dagger generated-code sketch

```java
// 🟡 Approximate conceptual generated code.
final class Tracker_Factory implements Provider<Tracker> {
  private final Provider<Client> clientProvider;
  private final Provider<Clock> clockProvider;
  public Tracker get() { return new Tracker(clientProvider.get(), clockProvider.get()); }
}
final class DaggerAppComponent implements AppComponent {
  private Provider<Client> clientProvider;
  private Provider<Tracker> trackerProvider;
  public Tracker tracker() { return trackerProvider.get(); }
}
```

---

## Dagger / Hilt / Koin decision table

| Axis | Dagger/Hilt | Koin | Manual / factories |
|---|---|---|---|
| Error timing | Compile time | Runtime/verify; annotations improve | Compile through constructors only |
| Build time | Processor/codegen cost | Classic DSL low; annotations add KSP | Lowest |
| Android integration | Hilt standard hierarchy | Good integrations | You write factories |
| KMP | Limited Android/JVM fit | Strong fit | Excellent for small shared code |
| Team size | Large strict teams | Small/medium or KMP-heavy teams | Small graphs |
| Startup | Generated providers; watch eager work | Runtime registry; watch eager singles | Whatever you build |

---

## DI review bank

| # | Review question | Good evidence |
|---|---|---|
| 1 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 2 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 3 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 4 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 5 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
| 6 | Is Clock fakeable? | Test, generated source, trace, or build scan documented |
| 7 | Is Provider hiding a cycle? | Test, generated source, trace, or build scan documented |
| 8 | Does Koin verify this? | Test, generated source, trace, or build scan documented |
| 9 | Does Dagger error path make sense? | Test, generated source, trace, or build scan documented |
| 10 | What starts before first frame? | Test, generated source, trace, or build scan documented |
| 11 | What does R8 keep? | Test, generated source, trace, or build scan documented |
| 12 | Can tests replace it? | Test, generated source, trace, or build scan documented |
| 13 | Is KSP/KAPT mixed safely? | Test, generated source, trace, or build scan documented |
| 14 | Can feature contribute without cycle? | Test, generated source, trace, or build scan documented |
| 15 | Should this remain manual? | Test, generated source, trace, or build scan documented |
| 16 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 17 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 18 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 19 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 20 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
| 21 | Is Clock fakeable? | Test, generated source, trace, or build scan documented |
| 22 | Is Provider hiding a cycle? | Test, generated source, trace, or build scan documented |
| 23 | Does Koin verify this? | Test, generated source, trace, or build scan documented |
| 24 | Does Dagger error path make sense? | Test, generated source, trace, or build scan documented |
| 25 | What starts before first frame? | Test, generated source, trace, or build scan documented |
| 26 | What does R8 keep? | Test, generated source, trace, or build scan documented |
| 27 | Can tests replace it? | Test, generated source, trace, or build scan documented |
| 28 | Is KSP/KAPT mixed safely? | Test, generated source, trace, or build scan documented |
| 29 | Can feature contribute without cycle? | Test, generated source, trace, or build scan documented |
| 30 | Should this remain manual? | Test, generated source, trace, or build scan documented |
| 31 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 32 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 33 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 34 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 35 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
| 36 | Is Clock fakeable? | Test, generated source, trace, or build scan documented |
| 37 | Is Provider hiding a cycle? | Test, generated source, trace, or build scan documented |
| 38 | Does Koin verify this? | Test, generated source, trace, or build scan documented |
| 39 | Does Dagger error path make sense? | Test, generated source, trace, or build scan documented |
| 40 | What starts before first frame? | Test, generated source, trace, or build scan documented |
| 41 | What does R8 keep? | Test, generated source, trace, or build scan documented |
| 42 | Can tests replace it? | Test, generated source, trace, or build scan documented |
| 43 | Is KSP/KAPT mixed safely? | Test, generated source, trace, or build scan documented |
| 44 | Can feature contribute without cycle? | Test, generated source, trace, or build scan documented |
| 45 | Should this remain manual? | Test, generated source, trace, or build scan documented |
| 46 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 47 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 48 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 49 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 50 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
| 51 | Is Clock fakeable? | Test, generated source, trace, or build scan documented |
| 52 | Is Provider hiding a cycle? | Test, generated source, trace, or build scan documented |
| 53 | Does Koin verify this? | Test, generated source, trace, or build scan documented |
| 54 | Does Dagger error path make sense? | Test, generated source, trace, or build scan documented |
| 55 | What starts before first frame? | Test, generated source, trace, or build scan documented |
| 56 | What does R8 keep? | Test, generated source, trace, or build scan documented |
| 57 | Can tests replace it? | Test, generated source, trace, or build scan documented |
| 58 | Is KSP/KAPT mixed safely? | Test, generated source, trace, or build scan documented |
| 59 | Can feature contribute without cycle? | Test, generated source, trace, or build scan documented |
| 60 | Should this remain manual? | Test, generated source, trace, or build scan documented |
| 61 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 62 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 63 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 64 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 65 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
| 66 | Is Clock fakeable? | Test, generated source, trace, or build scan documented |
| 67 | Is Provider hiding a cycle? | Test, generated source, trace, or build scan documented |
| 68 | Does Koin verify this? | Test, generated source, trace, or build scan documented |
| 69 | Does Dagger error path make sense? | Test, generated source, trace, or build scan documented |
| 70 | What starts before first frame? | Test, generated source, trace, or build scan documented |
| 71 | What does R8 keep? | Test, generated source, trace, or build scan documented |
| 72 | Can tests replace it? | Test, generated source, trace, or build scan documented |
| 73 | Is KSP/KAPT mixed safely? | Test, generated source, trace, or build scan documented |
| 74 | Can feature contribute without cycle? | Test, generated source, trace, or build scan documented |
| 75 | Should this remain manual? | Test, generated source, trace, or build scan documented |
| 76 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 77 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 78 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 79 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 80 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
| 81 | Is Clock fakeable? | Test, generated source, trace, or build scan documented |
| 82 | Is Provider hiding a cycle? | Test, generated source, trace, or build scan documented |
| 83 | Does Koin verify this? | Test, generated source, trace, or build scan documented |
| 84 | Does Dagger error path make sense? | Test, generated source, trace, or build scan documented |
| 85 | What starts before first frame? | Test, generated source, trace, or build scan documented |
| 86 | What does R8 keep? | Test, generated source, trace, or build scan documented |
| 87 | Can tests replace it? | Test, generated source, trace, or build scan documented |
| 88 | Is KSP/KAPT mixed safely? | Test, generated source, trace, or build scan documented |
| 89 | Can feature contribute without cycle? | Test, generated source, trace, or build scan documented |
| 90 | Should this remain manual? | Test, generated source, trace, or build scan documented |
| 91 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 92 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 93 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 94 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 95 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
| 96 | Is Clock fakeable? | Test, generated source, trace, or build scan documented |
| 97 | Is Provider hiding a cycle? | Test, generated source, trace, or build scan documented |
| 98 | Does Koin verify this? | Test, generated source, trace, or build scan documented |
| 99 | Does Dagger error path make sense? | Test, generated source, trace, or build scan documented |
| 100 | What starts before first frame? | Test, generated source, trace, or build scan documented |
| 101 | What does R8 keep? | Test, generated source, trace, or build scan documented |
| 102 | Can tests replace it? | Test, generated source, trace, or build scan documented |
| 103 | Is KSP/KAPT mixed safely? | Test, generated source, trace, or build scan documented |
| 104 | Can feature contribute without cycle? | Test, generated source, trace, or build scan documented |
| 105 | Should this remain manual? | Test, generated source, trace, or build scan documented |
| 106 | Who constructs this class? | Test, generated source, trace, or build scan documented |
| 107 | Which component owns it? | Test, generated source, trace, or build scan documented |
| 108 | Why is it scoped? | Test, generated source, trace, or build scan documented |
| 109 | Which Context is injected? | Test, generated source, trace, or build scan documented |
| 110 | Are dispatchers qualified? | Test, generated source, trace, or build scan documented |
---

## DI quick-reference appendix

| # | Signal | Action | Tool |
|---|---|---|---|
| 1 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 2 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 3 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 4 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 5 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 6 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 7 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 8 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 9 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 10 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 11 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 12 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 13 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 14 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 15 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 16 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 17 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 18 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 19 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 20 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 21 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 22 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 23 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 24 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 25 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 26 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 27 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 28 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 29 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 30 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 31 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 32 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 33 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 34 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 35 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 36 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 37 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 38 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 39 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 40 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 41 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 42 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 43 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 44 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 45 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 46 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 47 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 48 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 49 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 50 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 51 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 52 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 53 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 54 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 55 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 56 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 57 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 58 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 59 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 60 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 61 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 62 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 63 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 64 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 65 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 66 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 67 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 68 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 69 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 70 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 71 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 72 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 73 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 74 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 75 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 76 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 77 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 78 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 79 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 80 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 81 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 82 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 83 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 84 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 85 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 86 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 87 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 88 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 89 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 90 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 91 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 92 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 93 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 94 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 95 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 96 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 97 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 98 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 99 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 100 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 101 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 102 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 103 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 104 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 105 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 106 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 107 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 108 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 109 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 110 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 111 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 112 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 113 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 114 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 115 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 116 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 117 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 118 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 119 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 120 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 121 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 122 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 123 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 124 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 125 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 126 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 127 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 128 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 129 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 130 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 131 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 132 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 133 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 134 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 135 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 136 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 137 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 138 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 139 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 140 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 141 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 142 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 143 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 144 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 145 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 146 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 147 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 148 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 149 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 150 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 151 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 152 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 153 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 154 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 155 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 156 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 157 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 158 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 159 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 160 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 161 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 162 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 163 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 164 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 165 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 166 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 167 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 168 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 169 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 170 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 171 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 172 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 173 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 174 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 175 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 176 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 177 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 178 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 179 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 180 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 181 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 182 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 183 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 184 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 185 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 186 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 187 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 188 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 189 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 190 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 191 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 192 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 193 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 194 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 195 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 196 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 197 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 198 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 199 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 200 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 201 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 202 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 203 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 204 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 205 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 206 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 207 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 208 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 209 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 210 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 211 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 212 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 213 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 214 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 215 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 216 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 217 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 218 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 219 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 220 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 221 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 222 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 223 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 224 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 225 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 226 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 227 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 228 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 229 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 230 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 231 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 232 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 233 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 234 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 235 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 236 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 237 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 238 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 239 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 240 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 241 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 242 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 243 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 244 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 245 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 246 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 247 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 248 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 249 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 250 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 251 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 252 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 253 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 254 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 255 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 256 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 257 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 258 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 259 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 260 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 261 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 262 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 263 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 264 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 265 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 266 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 267 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 268 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 269 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 270 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 271 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 272 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 273 | dispatcher hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 274 | clock hardcode | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 275 | provider cycle | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 276 | startup eager work | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 277 | KSP/KAPT trap | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 278 | Koin runtime failure | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 279 | R8 keep broad | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 280 | missing binding | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 281 | scope mismatch | Verify graph boundary and document the trade-off | Test / trace / build scan |
| 282 | context leak | Verify graph boundary and document the trade-off | Test / trace / build scan |

---

**Previous:** [09 · App Architecture & Modularization →](09-architecture-and-modularization.md)


---

---

## Generated graph deep dive

**In one line:** ✅ Dagger is easiest to reason about when you picture the generated provider fields and factory calls.

### Source graph

```kotlin
interface AnalyticsClient {
    fun track(event: AnalyticsEvent)
}

class RealAnalyticsClient @Inject constructor(
    private val endpoint: AnalyticsEndpoint,
    @IoDispatcher private val dispatcher: CoroutineDispatcher,
) : AnalyticsClient

class AnalyticsTracker @Inject constructor(
    private val client: AnalyticsClient,
    private val clock: Clock,
)

@Module
interface AnalyticsModule {
    @Binds
    fun bindAnalyticsClient(impl: RealAnalyticsClient): AnalyticsClient
}

@Singleton
@Component(modules = [AnalyticsModule::class, PlatformModule::class])
interface AppComponent {
    fun analyticsTracker(): AnalyticsTracker
    fun inject(activity: MainActivity)

    @Component.Factory
    interface Factory {
        fun create(@BindsInstance application: Application): AppComponent
    }
}
```

### Conceptual generated factories

```java
// 🟡 Approximate: real generated code varies by Dagger version/backend.
public final class RealAnalyticsClient_Factory implements Provider<RealAnalyticsClient> {
  private final Provider<AnalyticsEndpoint> endpointProvider;
  private final Provider<CoroutineDispatcher> dispatcherProvider;

  @Override public RealAnalyticsClient get() {
    return new RealAnalyticsClient(endpointProvider.get(), dispatcherProvider.get());
  }
}

public final class AnalyticsTracker_Factory implements Provider<AnalyticsTracker> {
  private final Provider<AnalyticsClient> clientProvider;
  private final Provider<Clock> clockProvider;

  @Override public AnalyticsTracker get() {
    return new AnalyticsTracker(clientProvider.get(), clockProvider.get());
  }
}
```

### Conceptual generated component

```java
public final class DaggerAppComponent implements AppComponent {
  private final Application application;
  private Provider<CoroutineDispatcher> ioDispatcherProvider;
  private Provider<AnalyticsEndpoint> endpointProvider;
  private Provider<RealAnalyticsClient> realClientProvider;
  private Provider<AnalyticsClient> analyticsClientProvider;
  private Provider<Clock> clockProvider;
  private Provider<AnalyticsTracker> trackerProvider;

  private DaggerAppComponent(Application application) {
    this.application = application;
    initialize(application);
  }

  private void initialize(Application application) {
    ioDispatcherProvider = PlatformModule_IoDispatcherFactory.create();
    endpointProvider = PlatformModule_EndpointFactory.create(application);
    realClientProvider = RealAnalyticsClient_Factory.create(endpointProvider, ioDispatcherProvider);
    analyticsClientProvider = realClientProvider; // @Binds alias shape
    clockProvider = DoubleCheck.provider(PlatformModule_ClockFactory.create());
    trackerProvider = AnalyticsTracker_Factory.create(analyticsClientProvider, clockProvider);
  }

  @Override public AnalyticsTracker analyticsTracker() {
    return trackerProvider.get();
  }
}
```

### Conceptual members injector

```java
public final class MainActivity_MembersInjector implements MembersInjector<MainActivity> {
  private final Provider<AnalyticsTracker> trackerProvider;

  @Override public void injectMembers(MainActivity instance) {
    instance.analyticsTracker = trackerProvider.get();
  }
}
```

### Conceptual `DoubleCheck`

```java
public final class DoubleCheck<T> implements Provider<T>, Lazy<T> {
  private static final Object UNINITIALIZED = new Object();
  private volatile Provider<T> provider;
  private volatile Object instance = UNINITIALIZED;

  @Override public T get() {
    Object result = instance;
    if (result == UNINITIALIZED) {
      synchronized (this) {
        result = instance;
        if (result == UNINITIALIZED) {
          result = provider.get();
          instance = result;
          provider = null;
        }
      }
    }
    return (T) result;
  }
}
```

### Resolving one binding, step by step

| Step | Direct injection | `Provider<T>` | `Lazy<T>` |
|---|---|---|---|
| Constructor parameter | `AnalyticsClient client` | `Provider<AnalyticsClient> clientProvider` | `Lazy<AnalyticsClient> lazyClient` |
| Factory field | Provider is stored in generated factory | Provider is passed through to object | Provider is wrapped as `DoubleCheck.lazy(...)`-like shape |
| Object construction | `clientProvider.get()` happens while constructing object | No client instance required at object construction | No client instance required at object construction |
| First use | Already has instance | Calls `get()`; unscoped binding may create each time | Calls `get()` once per Lazy site, then memoizes |
| Good for | Required cheap dependency | Deferring or multiple scoped lookups | Deferring expensive one-time dependency |
| Caveat | Eager along object path | Can hide cycles/repeated work | Can move cost to first interaction |

### Scope validation algorithm, conceptually

1. Dagger builds a binding graph from component entry points and transitive dependencies.
2. Every binding gets a key and optional scope.
3. A scoped binding must be installed in or reachable from a component with a compatible scope.
4. A shorter-lived component may depend on longer-lived ancestor bindings.
5. A longer-lived component must not capture shorter-lived scoped bindings, because that would retain objects beyond their lifecycle.
6. Cycles are rejected unless the cycle is broken through a supported deferred edge such as `Provider` in a way Dagger can represent.

---

## Dagger errors: what they actually mean

| Error shape | Meaning | Typical cause | Fix |
|---|---|---|---|
| `X cannot be provided without an @Inject constructor or @Provides-annotated method` | No binding exists for key `X` | Interface/third-party type missing `@Binds`/`@Provides`, wrong qualifier, wrong component | Add exact binding in visible module/component |
| `Duplicate bindings for X` | Two bindings produce same key | Test module plus prod module, two `@Provides`, missing qualifier | Qualify, remove, replace with `@UninstallModules`/`@TestInstallIn` |
| `Scoped binding may not reference bindings with different scopes` | Lifetime mismatch | App-scoped object depends on Activity/Fragment-scoped object | Move binding to narrower component or pass value instead |
| `Found a dependency cycle` | Constructor/provider path loops back | A owns B and B owns A | Redesign ownership; use events or a narrower Provider only when truly deferred |
| `@Binds methods must have only one parameter whose type is assignable to the return type` | Alias declaration is invalid | Trying to run logic in `@Binds`, wrong implementation type | Use correct impl parameter or switch to `@Provides` |

### Error-reading workflow

1. Ignore the wall of generated type names at first.
2. Find the first requested app type near the top: Activity, ViewModel, Worker, component method.
3. Follow the indented dependency chain until the missing/duplicate key appears.
4. Include qualifier and component in the diagnosis; `@IoDispatcher CoroutineDispatcher` is not the same key as plain `CoroutineDispatcher`.
5. Fix the graph at the ownership boundary, not at the nearest file that compiles.

---

## Multibindings and assisted injection at scale

### ViewModel factory map

```kotlin
@MapKey
annotation class ViewModelKey(val value: KClass<out ViewModel>)

@Module
interface FeedViewModelModule {
    @Binds
    @IntoMap
    @ViewModelKey(FeedViewModel::class)
    fun bindFeedViewModel(factory: FeedViewModel.AssistedFactory): AssistedViewModelFactory<out ViewModel>
}

class AppViewModelFactory @Inject constructor(
    private val factories: Map<Class<out ViewModel>, @JvmSuppressWildcards AssistedViewModelFactory<out ViewModel>>,
) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>, extras: CreationExtras): T {
        val factory = factories[modelClass] ?: error("No ViewModel factory for $modelClass")
        @Suppress("UNCHECKED_CAST")
        return factory.create(extras) as T
    }
}
```

### Cross-module plugin registry

```kotlin
interface FeatureEntry {
    val route: NavKey
    fun register(builder: NavGraphBuilder)
}

@Module
interface ProfileFeatureEntryModule {
    @Binds
    @IntoSet
    fun bindProfileEntry(entry: ProfileFeatureEntry): FeatureEntry
}

class AppNavigator @Inject constructor(
    private val entries: Set<@JvmSuppressWildcards FeatureEntry>,
) {
    fun installAll(builder: NavGraphBuilder) {
        entries.forEach { it.register(builder) }
    }
}
```

This avoids `:feature:checkout -> :feature:profile`. Each feature contributes upward into a set; `:app` or a core navigation host consumes the set.

### Assisted ViewModel with runtime argument

```kotlin
class DetailViewModel @AssistedInject constructor(
    private val repository: ArticleRepository,
    savedStateHandle: SavedStateHandle,
    @Assisted private val articleId: ArticleId,
) : ViewModel() {
    val uiState = repository.article(articleId)
        .map(::DetailUiState)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), DetailUiState.Loading)

    @AssistedFactory
    interface Factory {
        fun create(articleId: ArticleId): DetailViewModel
    }
}
```

Use `SavedStateHandle` for navigation state that Android can reconstruct, and assisted params for runtime objects that are not graph-wide dependencies. Do not bind a route ID as a singleton just to make DI happy.

---

## Hilt, modules, cold start, and tests in large apps

### What the Hilt plugin changes

| Without Hilt Gradle plugin | With Hilt Gradle plugin |
|---|---|
| You may need to extend generated `Hilt_MainActivity`/generated bases directly | Your class extends normal `ComponentActivity`; plugin rewrites/generated superclass plumbing |
| IDE completion sees generated superclass names | Source stays closer to ordinary Android code |
| Missing plugin can produce errors like expected generated base / missing `@HiltAndroidApp` value | Plugin configures processor args and bytecode transform |

Internally, the source-level class you write is not the whole inheritance story. Hilt generates a superclass such as `Hilt_MainActivity` that performs the injection check, obtains the correct generated component, and injects fields before your subclass uses them. The Gradle plugin then rewrites the compiled class hierarchy so your `@AndroidEntryPoint class MainActivity : ComponentActivity()` effectively participates in that generated `Hilt_*` chain without forcing you to write `: Hilt_MainActivity()` in source. If the plugin is missing, the annotation processor and bytecode transform disagree: generated classes may exist, but Android entry points are not wired into the lifecycle correctly, producing confusing compile errors or runtime injection failures.

```text
Source you write:
MainActivity : ComponentActivity

Generated / transformed shape:
MainActivity : Hilt_MainActivity : ComponentActivity

Lifecycle:
Activity#onCreate()
  -> generated Hilt superclass checks component manager
  -> injects @Inject fields once
  -> calls into your Activity lifecycle code
```

For WorkManager, `@HiltWorker` is only half the wiring. The `Application` must provide a Hilt-aware `WorkerFactory` through `Configuration.Provider`, and the default WorkManager manifest initializer must be removed when you take over configuration. Otherwise WorkManager can instantiate workers with its default factory before Hilt has a chance to provide graph dependencies.

```kotlin
@HiltAndroidApp
class AdvancedAndroidApp : Application(), Configuration.Provider {
    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .build()
}
```

### Multi-module Hilt placement

| Module | Bindings that belong there | Why |
|---|---|---|
| `:core:network` | OkHttp, Retrofit, API interfaces, auth interceptors | Network ownership and shared clients |
| `:core:database` | Room database, DAOs, migrations | Storage ownership |
| `:core:data` | Repository bindings and sync collaborators | SSoT policy |
| `:feature:*` | Feature ViewModels, feature-only use cases, destination contributions | Feature ownership |
| `:app` | Application entry point, app-only overrides, graph root | Composition root |

Hilt aggregation lets modules contribute bindings across Gradle boundaries. That convenience has build-time cost: aggregation tasks and generated roots must be considered in Build Scan critical paths. `enableAggregatingTask = true` is the documented modern lever to improve incrementality.

### Profiling DI cold start

```kotlin
class App : Application() {
    override fun onCreate() {
        trace("App.diGraph") {
            super.onCreate()
            // Avoid calling expensive graph objects here unless first frame needs them.
        }
    }
}
```

| Cost | How to see it | Mitigation |
|---|---|---|
| Component construction | Perfetto trace around Application `onCreate` | Keep graph creation cheap; avoid requesting eager objects |
| Eager singleton contents | Constructor logs / trace sections | Use `Lazy`/`Provider`; warm after first frame |
| Generated class loading | Startup trace / APK Analyzer | Keep graph modular; remove unused bindings with R8 |
| KSP processing / KAPT legacy processing | Gradle Build Scan | Prefer Dagger KSP (KSP2) and KSP-compatible processors; avoid adding legacy KAPT processors |

### Hilt testing patterns

```kotlin
@HiltAndroidTest
@UninstallModules(RepositoryBindings::class)
class FeedScreenTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)
    @get:Rule(order = 1) val composeRule = createAndroidComposeRule<MainActivity>()

    @BindValue
    @JvmField
    val repository: ArticlesRepository = FakeArticlesRepository()

    @Before fun inject() {
        hiltRule.inject()
    }
}
```

```kotlin
@Module
@TestInstallIn(
    components = [SingletonComponent::class],
    replaces = [RepositoryBindings::class],
)
interface TestRepositoryBindings {
    @Binds fun bindArticlesRepository(fake: FakeArticlesRepository): ArticlesRepository
}
```

| Testing tool | Use when | Caveat |
|---|---|---|
| `@BindValue` | One-off fake value in a test class | Rule injection must happen before Activity launch |
| `@UninstallModules` | Replace production module for a test | Can be noisy across many tests |
| `@TestInstallIn` | Shared test replacement module | Keep fake API realistic |
| Constructor fakes | ViewModel/unit tests | Prefer this before Android/Hilt tests |

### Koin vs Hilt evidence table

| Axis | Hilt/Dagger score | Koin score | Senior recommendation |
|---|---|---|---|
| Error timing | Strong compile-time graph errors | Runtime unless verified/annotations | Hilt for high-risk large graphs |
| Build time | Processor and aggregation cost | Classic DSL usually lighter | Koin/manual when iteration dominates |
| KMP | Android/JVM-centered | Stronger KMP fit | Koin/kotlin-inject for shared KMP graphs |
| Learning curve | Higher upfront | Lower upfront | Match team experience and onboarding budget |
| Refactor safety | Strong because graph breaks at compile time | Medium; improve with verification | Hilt for many teams/modules |
| Runtime cost | Generated provider calls; watch eager contents | Runtime registry lookup; watch `startKoin` | Measure cold start either way |
| Android integrations | First-class ViewModel/Worker/testing | Good Compose/Android integrations | Hilt when standard Android lifetimes dominate |

## 🔬 Precise definitions and internal walkthroughs

**In one line:** ✅ DI expertise is the ability to name the graph primitive, its lifetime, and the exact moment the object is created.

### Definitions people use loosely

| Term | Precise definition | Informal gloss | Common misuse |
|---|---|---|---|
| **Dependency injection** | A caller receives collaborators from outside rather than constructing or locating them itself | Pass dependencies in | Calling a global locator "DI" |
| **Service locator** | A registry object that consumers query for dependencies | Ask dependencies out | Hiding requirements from constructors |
| **Binding key** | Type plus qualifier used to identify a dependency in a graph | Address of a dependency | Forgetting qualifier is part of the key |
| **Component** | Runtime graph instance that owns providers and scoped caches | Object graph boundary | Treating it as a static global |
| **Scope** | Cache policy tied to one component instance | Lifetime sharing | Thinking `@Singleton` means universal singleton |
| **Provider** | Object with `get()` that returns a dependency on demand | Deferred factory | Assuming it memoizes |
| **Lazy** | Deferred dependency that memoizes the first value for that injection site | Use later, once | Assuming it is globally shared |
| **Assisted injection** | Factory generation where some params come from graph and some from caller at runtime | DI plus runtime args | Binding route IDs globally |
| **Thread-safe** | Correct when accessed concurrently by multiple threads | Safe shared object | Assuming business operation is atomic |
| **Reentrant** | Safe to call again before an earlier call completes | Safe nested call | Confusing with thread-safe |
| **Atomic** | Observers never see a partial operation | All-or-nothing | Updating two scoped objects separately |
| **AOT** | Code compiled before execution | Ahead-of-time | Assuming all Android code is AOT only |
| **JIT** | Runtime compiler optimizes hot code paths | Learns while running | Ignoring cold-start interpreted paths |
| **Interpreted** | Bytecode executed without compiled native optimization | Slow first path | Benchmarking only warmed code |
| **Blocking** | Occupies a thread until completion | Thread parked | Doing provider IO on main |
| **Suspending** | Coroutine parks continuation without blocking the thread | Logical wait | Assuming provider construction can be suspendable in Dagger |

### End-to-end: Dagger object request

1. The compiler sees `@Inject constructor` on `AnalyticsTracker` and creates a binding key for `AnalyticsTracker`.
2. It resolves constructor parameters such as `AnalyticsClient` and `Clock` by key, including qualifiers.
3. It generates `AnalyticsTracker_Factory` with `Provider<AnalyticsClient>` and `Provider<Clock>` fields.
4. The generated component stores provider fields and initializes them in dependency order.
5. When app code calls `component.analyticsTracker()` or a dependent factory requests it, the component calls `analyticsTrackerProvider.get()`.
6. The factory calls `clientProvider.get()` and `clockProvider.get()`, then invokes the real constructor.
7. If the binding is scoped, Dagger wraps the provider in a memoizing provider (conceptually `DoubleCheck`) so later calls reuse the same instance per component.
8. Missing keys, duplicates, cycles, or scope mismatches are compile-time errors because the binding graph cannot be proven valid.

### End-to-end: Hilt Android entry point

1. `@HiltAndroidApp` marks the `Application` and causes Hilt to generate root component plumbing.
2. The Hilt Gradle plugin configures processors and performs bytecode transformation so your class can extend the normal Android base class while generated `Hilt_*` superclass plumbing is still used.
3. `@InstallIn(SingletonComponent::class)` modules become part of the root graph visible to descendants.
4. `@AndroidEntryPoint` on an Activity/Fragment hooks generated injection into the Android lifecycle before injected fields are used.
5. `@HiltViewModel` registers a ViewModel binding; the Hilt ViewModel factory creates it and supplies `SavedStateHandle` from the `ViewModelComponent` default bindings.
6. `@HiltWorker` uses assisted injection because WorkManager supplies `Context` and `WorkerParameters` at runtime while Hilt supplies graph dependencies.
7. Tests swap graph pieces with `@UninstallModules`, `@BindValue`, and `HiltAndroidRule.inject()` before launching Android components.

### End-to-end: Koin resolution

1. `startKoin` loads module definitions into a runtime registry.
2. `single<T> { ... }` records a definition that memoizes one value in its Koin scope; `factory<T> { ... }` records a definition that creates each time.
3. `get<T>()`, `by inject<T>()`, `koinInject<T>()`, or `koinViewModel<T>()` asks the current Koin context for a type/qualifier/parameter tuple.
4. Koin walks definitions, resolves nested `get()` calls, constructs the object, and stores it if the definition is scoped/single.
5. If a definition is missing or parameters do not match, failure occurs at runtime unless `verify()` or annotation/compiler checks caught it earlier.
6. This is why Koin is often faster to iterate with but demands CI verification discipline in larger apps.

### Internal failure diagnostics

| Symptom | Mechanism to inspect | Likely root cause | Fix |
|---|---|---|---|
| Activity leak after rotation | LeakCanary retained graph | Activity context in singleton | Use `@ApplicationContext` or narrower scope |
| Slow first frame | Perfetto Application `onCreate` | Eager singleton/provider work | Defer with Lazy/Provider or App Startup policy |
| Dagger missing binding | Error dependency path | Missing key or wrong qualifier/component | Bind the exact key in visible component |
| Koin screen crash | Runtime definition lookup | Module not loaded or wrong parameters | Add `verify()`/annotations and load module earlier |
| KSP migration failure | Processor generated type visibility | Dagger KSP needs KAPT-generated type | Migrate dependent processor to KSP or keep coherent KAPT path |

---

## 🧩 Design patterns in play

**In one line:** ✅ DI frameworks are mostly creational patterns plus lifetime-aware graph ownership; the participant mapping matters more than the label.

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Constructor injection | [Dependency Inversion](../android-design-patterns/02-solid-principles.md#dependency-inversion-principle-dip) ✅ | High-level classes depend on abstractions passed from outside rather than constructing concrete details. | High-level = use case/ViewModel; abstraction = interface/value type; low-level = repository/API implementation; composition root wires direction. |
| Dagger component | [Abstract Factory](../android-design-patterns/03-creational-patterns.md#abstract-factory) ✅ | Component exposes methods that create a family of related graph objects with consistent bindings/scopes. | Abstract factory = component interface; concrete factory = `DaggerXComponent`; products = repositories/use cases; client = app/entry point. |
| Dagger `*_Factory` | [Factory Method](../android-design-patterns/03-creational-patterns.md#factory-method) 🟡 | Generated factory encapsulates construction of one product, though the method is generated rather than overridden by subclasses. | Creator = generated factory; product = injected class; dependencies = provider fields; owner = component. |
| `Provider<T>` | [Factory](../android-design-patterns/03-creational-patterns.md#factory-method) 🟡 | `get()` creates or delegates dependency retrieval on demand. It is not necessarily memoized. | Factory = `Provider<T>`; product = `T`; client = injected class; owner = component/registry. |
| `Lazy<T>` | [Proxy](../android-design-patterns/04-structural-patterns.md#proxy) 🟡 | Lazy stands in for a dependency until first use, then caches per injection site. | Proxy = `Lazy<T>`; real subject = dependency instance; client = injected class; owner = provider/component. |
| Scoped binding | [Singleton](../android-design-patterns/03-creational-patterns.md#singleton) 🟡 | One instance is reused, but only per component instance, not globally. | Singleton-like instance = scoped object; scope owner = component; access = scoped provider; caveat = component recreation creates a new instance. |
| Koin global context | [Service Locator](../android-design-patterns/03-creational-patterns.md#service-locator) ✅ | Consumers or integrations can query a registry for dependencies by key. | Locator = Koin context; registry entries = module definitions; client = `get()`/delegate; dependency direction is client → locator. |
| Multibindings | [Plugin / Registry](../android-design-patterns/06-architectural-patterns.md#plugin-architecture) 🟡 | Independent modules contribute implementations into a set/map consumed by a central owner. | Registry = generated set/map; plugin = contributed binding; host = app/router/factory; wiring = DI aggregation. |
| Assisted factory | [Abstract Factory](../android-design-patterns/03-creational-patterns.md#abstract-factory) 🟡 | Factory combines graph-owned dependencies with caller-owned runtime parameters. | Factory = `@AssistedFactory`; assisted args = route/ID/Worker params; graph deps = injected providers; product = presenter/worker-like object. |
| Hilt `@EntryPoint` | [Adapter](../android-design-patterns/04-structural-patterns.md#adapter) 🟡 | It adapts non-Hilt-created classes to a Hilt graph access interface. | Target = entry point interface; adaptee = generated component; client = ContentProvider/initializer/legacy class; caveat = can become service locator. |
| `@Module` with `@Provides` | [Builder](../android-design-patterns/03-creational-patterns.md#builder) 🟡 | Provider methods assemble third-party objects with configuration, but it is not GoF Builder unless construction is stepwise. | Builder-ish participant = module method; product = Retrofit/Room/OkHttp; inputs = bound config; owner = component. |

```mermaid
flowchart TD
  Component[Dagger/Hilt Component\nAbstract Factory] --> Provider[Provider<T>\nFactory]
  Provider --> Factory[Generated *_Factory]
  Factory --> Product[Injected object]
  Lazy[Lazy<T> Proxy] --> Provider
  Koin[Koin Context\nService Locator] --> Definition[module definition]
  Definition --> Product
  Multibinding[Set/Map registry] --> Plugin[Feature contribution]
```

---

## 🎤 Senior-level questions

1. **Why was Dagger 2 designed around generated code instead of runtime reflection?**  
   Dagger's design shifts graph validation and object factory generation to compile time. That avoids classpath scanning and reflection during cold start, which matters on Android's first-frame path. The generated `DaggerXComponent` and `*_Factory` classes are close to hand-written factories, so runtime work is mostly provider calls and constructors. The caveat is build-time cost and generated-source complexity, especially in large multimodule graphs.

2. **Why does a Dagger/Hilt scope mean "per component instance" rather than "global singleton"?**  
   A scope is a cache policy owned by a component instance. `@Singleton` in Hilt means one value inside the `SingletonComponent` for the current app process; if that component is rebuilt in a test or after process death, the instance is different. Internally Dagger wraps scoped providers in memoizing providers such as `DoubleCheck`-style logic. The caveat is memory: scoping a binding retains it for the component lifetime, so overscoping leaks or stale state can appear.

3. **Production bug: after rotation, LeakCanary reports an Activity retained by a singleton. Diagnose it.**  
   The graph likely injected an Activity, Fragment, View, or unqualified `Context` into an app-scoped object. Since `SingletonComponent` lives for the process, any strong reference to an Activity prevents that Activity from being collected after rotation. Check qualifiers: app-scoped objects should use `@ApplicationContext` or pure values, not `@ActivityContext`. Fix the scope or split the dependency so Activity-specific collaborators live in `ActivityComponent`/`FragmentComponent`.

4. **Production bug: cold start regressed after adding DI. How do you determine whether DI is actually responsible?**  
   Use Perfetto or Macrobenchmark to inspect Application `onCreate`, class loading, and first-frame timing. Dagger/Hilt provider calls are usually cheap; the provider contents may eagerly initialize analytics, Room, ML, or network clients. Inspect generated graph entry points and constructors called during startup. Use `Lazy`/`Provider` or App Startup to defer non-critical work, but verify you did not move jank to the first user interaction.

5. **How do you read `Foo cannot be provided without an @Inject constructor or @Provides-annotated method`?**  
   Treat the error as a graph path. Start at the component or entry point requesting a type, follow each dependency line, and identify the exact missing binding key, including qualifier. Do not add random `@Inject` annotations to interfaces or third-party classes. The correct fix is usually an `@Inject` constructor on a class you own, an `@Binds` alias, or an `@Provides` method installed in a visible component.

6. **Why is `@Binds` cheaper and clearer than a pass-through `@Provides`?**  
   `@Binds` is an abstract binding declaration: it tells Dagger that `RealRepo` satisfies `Repo`. There is no executable provider method whose body must be called to return the parameter. It also communicates that the binding is an alias, not construction policy. The caveat is that `@Binds` works only when the parameter is assignable to the return type and the method is abstract.

7. **Production bug: a Koin app crashes only when opening a rare screen. Diagnose it.**  
   Classic Koin definitions are resolved at runtime, so the rare screen may be the first lookup for a missing binding, wrong qualifier, unloaded module, or missing runtime parameter. Reproduce with that navigation path and run Koin `verify()` or annotation/compiler checks in CI. Prefer constructor injection for the screen's classes so dependencies are visible. The fix may be loading the feature module, adding a definition, correcting parameters, or switching critical graph areas to compile-time DI.

8. **Why can mixing KSP and KAPT break Dagger/Hilt migration?**  
   KSP processors cannot resolve types generated by Javac/KAPT processors in the way Dagger may need while inspecting constructors or modules. If an `@Inject` constructor depends on a class generated by a KAPT-only processor, Dagger KSP can fail to resolve it. Migrate related processors coherently to KSP, or keep that part on a coherent KAPT path until dependencies support KSP. This is a build-graph visibility problem, not a Kotlin syntax problem.

9. **When should you use `Provider<T>` instead of direct injection or `Lazy<T>`?**  
   Use `Provider<T>` when you need deferred access and possibly multiple retrievals/instances according to the binding's scope. Use `Lazy<T>` when you want the first value memoized at that injection site. Direct injection is best when construction is cheap and needed immediately. The caveat is that Provider can hide dependency cycles; if two objects conceptually own each other, redesign the ownership first.

10. **How does Hilt create a ViewModel with `SavedStateHandle`?**  
   `@HiltViewModel` contributes a binding into Hilt's ViewModel machinery. The Hilt ViewModel factory is used by the AndroidX ViewModel APIs and creates the ViewModel from `ViewModelComponent`. `SavedStateHandle` is a default binding in that component, sourced from the ViewModel creation extras/saved-state machinery. The caveat is that you must obtain the ViewModel through the proper Hilt/AndroidX APIs; manually constructing it bypasses the graph.

11. **Should a team migrate from Koin to Hilt?**  
   Not automatically. If runtime DI failures escape CI, Android integrations are complex, and the team values compile-time graph proof, Hilt may be worth it. If the app is KMP-heavy, Koin verification is strong, and build iteration is the bottleneck, staying on Koin may be rational. A senior migration plan measures build/startup impact, removes hidden lookup first, and migrates feature slices rather than rewriting the graph at once.

12. **How do DI choices interact with authentication/token refresh?**  
   Token stores, OkHttp `Authenticator`, interceptors, and account/session managers often live in app-scoped graphs, but they must avoid leaking Activity context and must be thread-safe under concurrent 401 responses. Use qualifiers and providers carefully so refresh code can access only the dependencies it needs and does not create cycles with API clients. Token storage and biometric/session UX belong in [23 · Authentication & Identity](23-authentication-and-identity.md). The DI caveat is idempotence: multiple requests can trigger refresh simultaneously, so the injected session manager must coordinate atomically.

## ✅ Best practices checklist

- [ ] **Hard rule:** Prefer constructor injection for app classes; reserve field injection for Android/framework-created classes you cannot construct.
- [ ] **Hard rule:** Do not hide dependencies behind service locators, `by inject()`, or globals inside domain/business classes.
- [ ] **Hard rule:** Inject `CoroutineDispatcher` with explicit qualifiers instead of hardcoding `Dispatchers.IO`, `Default`, or `Main` in repositories/use cases.
- [ ] **Hard rule:** Inject `Clock`/`TimeSource` instead of calling `System.currentTimeMillis()` or platform time APIs in business logic.
- [ ] **Hard rule:** Qualify Android contexts and match lifetime: use `@ApplicationContext` for singletons and never retain Activity/View context in app scope.
- [ ] **Hard rule:** Treat scopes as "one instance per component instance"; never assume `@Singleton` means a process-independent global.
- [ ] **Hard rule:** Scope bindings only for correctness or measured performance; leave stateless cheap objects unscoped.
- [ ] **Hard rule:** Prefer `@Binds` for interface-to-implementation aliases; use `@Provides` only when construction needs executable code.
- [ ] **Hard rule:** Use custom qualifiers for important same-type bindings; avoid stringly `@Named` for core app policy.
- [ ] **Hard rule:** Use assisted injection or explicit factories for runtime parameters such as IDs, routes, and Worker parameters.
- [ ] **Hard rule:** Use multibindings for cross-module registries and feature contributions instead of making features depend on each other.
- [ ] **Hard rule:** Read Dagger/Hilt errors from the requested binding path to the missing/duplicate key; do not patch annotations randomly.
- [ ] **Hard rule:** Do not mix KSP and KAPT processors when Dagger/Hilt must inspect types generated by the other backend; migrate processors coherently.
- [ ] **Judgement call:** Use manual DI/AppContainer for small graphs until transitive plumbing, testing, or contribution needs justify a framework.
- [ ] **Judgement call:** Choose Hilt when standard Android lifetimes, ViewModel/Worker integration, and compile-time graph validation matter.
- [ ] **Judgement call:** Choose Koin when KMP, setup speed, or build iteration matters, but run `verify()` or annotation/compiler checks in CI.
- [ ] **Judgement call:** Use `Lazy`/`Provider` to defer expensive work, but measure whether the cost merely moved from startup to interaction jank.
- [ ] **Hard rule:** Benchmark DI changes on cold start and inspect generated-class/build-task impact before claiming performance improvement.
- [ ] **Hard rule:** Keep DI migration incremental: one feature slice, one entry point, and one testable graph boundary at a time.

**Next:** [11 · Data & Persistence →](11-data-and-persistence.md)


