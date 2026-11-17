# 10 · Dependency Injection at Scale

> DI is not a clever way to create objects. It is a way to make **ownership, lifetime, error timing, test seams and startup cost** explicit enough that a hundred-module app can still be changed safely. Every DI decision is really a decision about *when* you find out you were wrong — at compile time, at process start, or on the one screen QA never opens.

**In this chapter:** [Beginner mental model](#-beginner-mental-model--60-second-intuition) · [Precise definitions](#precise-definitions) · [DI vs Service Locator vs manual construction](#di-vs-service-locator-vs-manual-construction) · [Manual DI with an AppContainer](#manual-di-with-an-appcontainer) · [Dagger's compile-time graph](#daggers-compile-time-graph) · [Bindings](#bindings) · [Scopes](#scopes) · [Provider, Lazy, and qualifiers](#provider-lazy-and-qualifiers) · [Multibindings](#multibindings) · [Assisted injection](#assisted-injection) · [Reading Dagger errors](#reading-dagger-errors) · [Hilt's component hierarchy](#hilts-component-hierarchy) · [Hilt's bytecode transform](#hilts-bytecode-transform) · [Hilt entry points & integrations](#hilt-entry-points--integrations) · [Multi-module Hilt at scale](#multi-module-hilt-at-scale) · [Koin](#koin) · [Other DI options](#other-di-options) · [Cross-cutting concerns](#cross-cutting-concerns) · [DI's cost](#dis-cost) · [Testing DI](#testing-di) · [Decision & migration](#decision--migration) · [🧩 Design patterns in play](#-design-patterns-in-play) · [🎤 Senior-level questions](#-senior-level-questions) · [✅ Best practices checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine a surgeon walking into an operating theatre.
> - **Hardcoded construction (`val scalpel = Scalpel()`)**: The surgeon brings a backyard furnace into the operating room and smelts their own scalpel right before the incision. You cannot swap the scalpel for a training laser during a simulation.
> - **Service Locator (`ServiceRegistry.get<Scalpel>()`)**: The surgeon reaches blindly into a supply cabinet mid-surgery. Everything looks fine until the rare operation where someone forgot to restock Drawer #4 — and you only discover it while the patient is open on the table (runtime crash).
> - **Compile-Time Dependency Injection (Dagger / Hilt)**: Before the hospital even opens its doors, a robotic scrub nurse (the compiler) verifies the surgical tray against the checklist for every procedure in the building. If a single clamp is missing or mismatched, the building inspection fails (compile error) before a patient ever enters.

If you are new to Dependency Injection on Android, orient yourself with these four core questions before reading the internals:

| Question a beginner asks | Plain-English answer | The tool / annotation that expresses it |
|---|---|---|
| **"How does a class ask for what it needs?"** | Put the dependencies in the constructor parameters. Never reach out to a global singleton inside the class body. | `@Inject constructor(...)` |
| **"How does the compiler know which implementation to pass for an interface?"** | You write a one-line wiring rule in a Module that aliases the interface to the concrete class. | `@Binds` (for interfaces) or `@Provides` (for builder-created objects like `OkHttpClient`) |
| **"How long does the created object stay alive?"** | By default, a brand-new instance is created every time someone asks. Adding a scope caches one instance inside a specific lifecycle container (Component). | `@Singleton` (app lifetime), `@ActivityRetainedScoped` (survives rotation), `@ViewModelScoped` (one ViewModel) |
| **"How do Android classes like `Activity` get dependencies if the OS calls their zero-arg constructor?"** | Hilt rewrites the compiled bytecode of your Activity to extend a generated base class that populates `@Inject lateinit var` fields inside `super.onCreate()`. | `@HiltAndroidApp`, `@AndroidEntryPoint`, `@HiltViewModel` |

---

## Precise definitions

Three terms get used as synonyms in code review and are three different things.

| Term | Precise definition | The distinguishing test |
|---|---|---|
| **Dependency injection** | A class receives its collaborators from outside — via constructor, field, or method — instead of constructing or locating them. | Can you read the constructor and know everything the class needs? |
| **Service locator** | A registry object that a consumer *queries* by key for a dependency. | Does the class reach out to something to get a dependency? Then it is a locator, whatever the library calls itself. |
| **Dependency inversion (DIP)** | A SOLID *design* principle: high-level policy and low-level detail both depend on an abstraction owned by the high-level module. | Which module owns the interface? If `:domain` declares `ArticleRepository` and `:data` implements it, you have inversion. |

They are orthogonal. You can inject a concrete class (DI, no inversion). You can depend on an interface you fetch from a global (inversion, no DI). Dagger and Koin give you DI mechanics; only your module layout gives you inversion.

| Term | Precise definition | Common misuse |
|---|---|---|
| **Binding key** | Type **plus qualifier** — `@IoDispatcher CoroutineDispatcher` is a different key from `CoroutineDispatcher`. | Forgetting the qualifier is part of the key when reading an error. |
| **Component** | A runtime object that owns providers and scoped caches for one region of the graph. | Treating it as a process-global static. |
| **Scope** | A *cache policy*: at most one instance per component **instance**. | Reading `@Singleton` as "one per process, forever". |
| **Lifetime** | How long the component instance holding that cache actually lives. | Conflating scope (the annotation) with lifetime (the runtime fact). |
| **Qualifier** | An annotation that disambiguates two bindings of the same type. | Using `@Named("io")` for policy that deserves a typed annotation. |
| **`Provider<T>`** | An object with `get()` returning a `T` on demand. Whether it memoises depends on the underlying binding's scope, not on `Provider`. | Assuming `Provider` caches. |
| **`Lazy<T>`** | A deferred dependency that memoises the first value **for that injection site**. | Assuming `Lazy` is shared between two classes. |
| **Member injection** | Populating `@Inject` fields of an already-constructed object — Activities, Services, Views the framework created. | Using it where a constructor would work. |
| **Composition root** | The one place that knows concrete types and wires them: `Application`, a `@Component`, a Koin `module {}`. | Letting every class touch the root. |
| **Eager vs lazy** | Whether an instance is created during graph construction or on first request. Dagger creates scoped instances lazily; the *contents* of a provider decide the real cost. | Blaming "DI" for a slow start caused by `Room.databaseBuilder(…).build()` inside a provider. |
| **Assisted injection** | Generated factory where some constructor parameters come from the graph and the rest are passed by the caller at runtime. | Binding a route ID globally to avoid writing a factory. |

---

## DI vs Service Locator vs manual construction

### 1 · In one line

✅ All three deliver collaborators; they differ in **who asks**, and therefore in when a wiring mistake becomes visible — compile time (Dagger), first lookup (locator/Koin), or never, because it compiled and silently used the wrong thing.

### 2 · The problem it solves

Pre-Dagger Android had two dominant styles, both painful. Static singletons (`ApiClient.getInstance(context)`) made every class a hidden consumer of process state: a unit test either got the real network stack or an exception from an uninitialised static, so teams wrote instrumentation tests for logic that had nothing to do with Android. Reflection DI (Guice, RoboGuice) fixed the constructor problem and paid for it at runtime — annotation scanning and reflective construction on the startup path, plus provisioning exceptions that only appeared once the screen opened. Dagger 1 (2012) moved part of the graph to compile time; Dagger 2 (2015) moved all of it and deleted reflection entirely.

### 3 · Why it was designed this way

Android's constraint set is unusual: cold start is user-visible, the framework — not you — constructs Activities, Services and Workers, and objects have wildly different lifetimes (process, retained-across-rotation, per-Activity, per-request). Compile-time DI won on Android because a wiring error found by CI is free and one found by a user is a crash-rate regression. The cost — build time and generated code — is paid by machines, once per build.

### 4 · 🏗️ How it works internally

- **Manual construction** — ordinary Kotlin. The compiler checks the call, there is no framework. Failure mode: a constructor change ripples through every intermediate layer that has to pass the new argument down.
- **Dagger/Hilt** — an annotation processor builds a graph of *binding keys* at compile time, proves it complete and acyclic, then emits plain Java factories. There is no runtime resolution: `component.repo()` is a field read plus a constructor call.
- **Service locator (including Koin's `get()`)** — definitions live in a runtime map keyed by type + qualifier. `get<Repo>()` hashes the key, runs the definition lambda, and recurses into nested `get()` calls. A missing key throws when the lambda runs.

The consequence table is the whole reason to care:

| Consequence | Manual | Dagger/Hilt | Service locator / Koin |
|---|---|---|---|
| Wiring error surfaces | Kotlin compile error | KSP error with a full dependency path | Exception at first resolution |
| Test seam | Constructor | Constructor + module replacement | Module override, or a global you must reset |
| Build cost | None | KSP round + Hilt aggregation | ≈none (classic DSL); a KSP round with Koin annotations |
| Startup cost | Only what you construct | Provider field init, then lazy | `startKoin` builds the registry; `single` bodies run on first request |
| Refactor safety | Compiler-enforced but noisy | Compiler-enforced and centralised | Silent until that screen opens |
| Dependency visibility | Total | Total, via constructors | Zero wherever `by inject()` is used inside a class |

### 5 · Example

```kotlin
// 🔴 Service locator hidden inside domain code.
// Compiles. Fails at runtime, inside a coroutine, on one screen.
object ServiceRegistry {
    lateinit var api: ArticleApi           // set in Application.onCreate — probably
}

class PublishArticle {
    private val api = ServiceRegistry.api  // UninitializedPropertyAccessException if init order changes
    suspend operator fun invoke(draft: Draft) = api.publish(draft)
}
// A unit test cannot construct this class without booting the whole registry.
```

```kotlin
// 🟢 Constructor injection: the signature IS the dependency list.
class PublishArticle(
    private val api: ArticleApi,
    private val clock: Clock,
) {
    suspend operator fun invoke(draft: Draft): ArticleId =
        api.publish(draft.copy(createdAt = clock.instant()))
}

// Test: no framework, no Robolectric, no graph.
@Test fun `stamps creation time from the injected clock`() = runTest {
    val api = RecordingArticleApi()
    val fixed = Clock.fixed(Instant.parse("2026-08-02T10:00:00Z"), ZoneOffset.UTC)

    PublishArticle(api, fixed).invoke(Draft(title = "Hello"))

    assertEquals(Instant.parse("2026-08-02T10:00:00Z"), api.lastDraft.createdAt)
}
```

The `🟢` version is DI whether or not a framework is present. That is the point: a framework only automates wiring you could have written by hand.

### 6 · ⚠️ Caveats & gotchas

- "We use Hilt" says nothing about whether you inject dependencies. `@Inject lateinit var` fields plus `EntryPointAccessors` sprinkled through domain classes is a service locator that happens to be generated by Dagger.
- A locator moves errors from build time to run time *unevenly*: the common path runs on every launch, so the failure lands on the rare screen, in the rare locale, for the rare user.
- Constructor injection is not free of hazards — a constructor that starts a coroutine or touches disk makes graph construction do I/O. Constructors should assign fields and nothing else.
- Manual construction hides a second cost: every intermediate class that exists only to pass a dependency down is a class you must edit on every signature change, and a merge conflict for another team.

### 7 · 🧠 Misconceptions

- **"DI requires a framework."** No — DI is the constructor parameter. Frameworks automate *transitive* wiring; nothing else about the pattern needs codegen.
- **"Service locator is always an anti-pattern."** At the *edges* — `ContentProvider`, a `View` inflated by the system, a legacy module you cannot change — a locator is the only option. Hilt names it `@EntryPoint` precisely so it stays at the edge.
- **"Compile-time DI proves the app is correct."** It proves the graph is complete and acyclic. It cannot prove you bound the *right* implementation, scoped it correctly, or that `RealPaymentsApi` points at production.
- **"Injecting an interface means you applied dependency inversion."** Only if the consumer's module owns the interface. An interface declared in `:data` and consumed by `:domain` still points the dependency arrow the wrong way.

### 8 · ✅❌ Pros & cons

| Approach | ✅ Real benefit | ❌ Real cost |
|---|---|---|
| Manual construction | Zero build overhead, zero indirection, fully steppable in a debugger | Transitive plumbing grows with depth × features; a new parameter edits N files |
| Compile-time DI (Dagger/Hilt) | Missing/duplicate/cyclic bindings fail the build; runtime is plain constructor calls | KSP round + Hilt aggregation on the build critical path; generated classes; new vocabulary |
| Service locator / runtime DI | Fastest setup, no codegen, easy KMP story | Failures at first resolution; hidden dependencies unless constructor injection is enforced by review |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Pure value or data class | Construct it inline | Adding a binding for `LocalDate` |
| Leaf utility with 0–1 collaborators | Top-level factory function | A module plus a component method |
| App with ~15 shared objects, one team | `AppContainer` (manual DI) | Adopting Hilt for five bindings |
| Many modules, many teams, Android lifetimes everywhere | Hilt | Hand-rolled Dagger components |
| Framework-created object you cannot construct | Member injection or `@EntryPoint` | A global `object` registry |
| KMP shared code | Koin, kotlin-inject or Metro | Dagger/Hilt (JVM/Android only) |

### 10 · 🔍 How to observe it

- Grep for the locator smell instead of arguing about it: `rg "by inject\(\)|EntryPointAccessors|getInstance\(" --type kotlin app/src/main`. Every hit inside a domain or data class is a hidden dependency.
- Read the constructor list of your five most-changed classes. More than ~6 parameters means more than one responsibility — DI made a design problem visible, it did not create it.
- Delete the framework in a unit test: if a class cannot be constructed in a plain JVM test, it is not injected, whatever annotations it carries.

### 11 · 📚 References

- Dagger users guide — <https://dagger.dev/dev-guide/>
- Dependency injection with Hilt — <https://developer.android.com/training/dependency-injection/hilt-android>
- SOLID / dependency inversion in the sibling guide — <https://github.com/sachin2dehury/android-design-patterns/blob/main/02-solid-principles.md>

---

## Manual DI with an AppContainer

### 1 · In one line

✅ A hand-written `AppContainer` owned by `Application`, plus constructor injection everywhere else, is a complete and correct DI implementation — it fails only when transitive plumbing and per-feature factories start dominating every diff.

### 2 · The problem it solves

Before Hilt, the official Android guidance for small apps was exactly this: a container holding process-lifetime dependencies, with factories for shorter-lived ones. It solves the singleton problem — there is one owner and it is `Application` — without paying for annotation processing. For an app with a Retrofit service, a Room database, a few repositories and ten ViewModels, that is genuinely the whole job.

### 3 · Why it was designed this way

The hard constraint is that **Android constructs your Activities, Fragments, Services and Workers**, so you cannot pass anything in. Manual DI works around it by giving those classes exactly one lookup — `(application as NewsApp).container` — and constructing everything else normally. That single lookup is a deliberate, visible service-locator call at the composition root, which is the one place a locator belongs.

### 4 · 🏗️ How it works internally

There is nothing internal; it is Kotlin. The mechanisms are:

- `by lazy {}` on container properties, so process-scoped objects are created on first use rather than in `Application.onCreate()`. The default `LazyThreadSafetyMode.SYNCHRONIZED` performs double-checked locking equivalent to Dagger's `DoubleCheck`.
- `ViewModelProvider.Factory` (or `viewModelFactory { initializer { … } }`) to bridge into the ViewModel API, which owns creation.
- Feature sub-containers (`CheckoutContainer`) created and released by the owning Activity — manual scoping, and therefore manual leak risk.

```mermaid
flowchart TD
  App["Application: process lifetime"] --> Container["AppContainer"]
  Container --> Db["RoomDatabase (by lazy)"]
  Container --> Api["Retrofit service (by lazy)"]
  Container --> Repo["ArticleRepository (by lazy)"]
  Activity["Activity: created by the framework"] --> Container
  Activity --> Factory["ViewModel factory"]
  Factory --> VM["ArticleViewModel"]
  Repo --> VM
```

### 5 · Example

```kotlin
class AppContainer(private val app: Application) {

    private val database: AppDatabase by lazy {
        Room.databaseBuilder(app, AppDatabase::class.java, "articles.db").build()
    }

    private val retrofit: Retrofit by lazy {
        Retrofit.Builder()
            .baseUrl("https://api.example.internal/")
            .client(OkHttpClient.Builder().build())
            .build()
    }

    val articleRepository: ArticleRepository by lazy {
        OfflineFirstArticleRepository(
            dao = database.articleDao(),
            api = retrofit.create(ArticleApi::class.java),
            io = Dispatchers.IO,   // chosen here, never read inside the repository
        )
    }
}

class NewsApp : Application() {
    val container: AppContainer by lazy { AppContainer(this) }
}

// The single, deliberate lookup — at the composition root, not in domain code.
class ArticleListActivity : ComponentActivity() {
    private val viewModel: ArticleViewModel by viewModels {
        viewModelFactory {
            initializer { ArticleViewModel((application as NewsApp).container.articleRepository) }
        }
    }
}
```

Now watch it break. Add "every network call needs the current session token", four layers deep:

```kotlin
// 🔴 What growth actually looks like: SessionStore is threaded through
// classes that do not use it, only to reach the ones that do.
class AppContainer(app: Application) {
    private val sessionStore = SessionStore(app)

    val syncScheduler = SyncScheduler(
        repository = OfflineFirstArticleRepository(
            dao = database.articleDao(),
            api = ArticleApi(retrofit, sessionStore),   // +1
            sessionStore = sessionStore,                // +2 — evict cache on logout
            io = Dispatchers.IO,
        ),
        sessionStore = sessionStore,                    // +3 — cancel work on logout
    )
}
```

Every new cross-cutting dependency — session, feature flags, analytics, a `Clock` — costs one edit per intermediate node. Across eight feature modules that is dozens of mechanical edits per change.

### 6 · ⚠️ Caveats & gotchas

- Storing an `Activity`, `Fragment`, `View` or their `Context` in `AppContainer` leaks it for the life of the process. The container must only ever see `Application`.
- `by lazy` is per-property, not per-process. If a second container appears — a test, or a second process declared with `android:process` — you get two instances and two Room connections, with no annotation to blame.
- `(application as NewsApp).container` throws `ClassCastException` under a test `Application`. Expose the container through an interface the test application also implements.
- Manual feature scopes have no framework watching them. Nothing errors if a `CheckoutContainer` is accidentally parked in the `AppContainer` and outlives checkout.

### 7 · 🧠 Misconceptions

- **"Manual DI does not scale."** It scales fine in *breadth* — a hundred independent leaf objects cost nothing. It fails in *depth*: cost is proportional to how far a dependency must travel through classes that do not use it.
- **"It is what you do before you are good enough for Dagger."** Google's guidance recommends manual DI for small apps, and plenty of KMP code ships hand-written component classes. It is a valid end state.
- **"`by lazy` is the same as `@Singleton`."** Same memoisation mechanism; but scope is per-component-instance and is *validated by the compiler* against the rest of the graph, while `by lazy` is validated by nobody.

### 8 · ✅❌ Pros & cons

| Axis | Manual `AppContainer` |
|---|---|
| Build time | ✅ Zero — no KSP round, no aggregation, no generated sources |
| Startup | ✅ Exactly what you wrote; `by lazy` defers cost to first use |
| Binary size | ✅ No `*_Factory` classes and no DI runtime on the classpath |
| Debuggability | ✅ Step straight into the real constructor |
| Refactor cost | ❌ O(depth) edits per new cross-cutting dependency |
| Cross-module contribution | ❌ No mechanism — `:app` must know every feature's concrete types |
| Runtime parameters | ❌ Every case needs a hand-written factory interface |
| Test replacement | 🟠 Easy per class; awkward for "replace this binding everywhere" |

### 9 · 🎯 When to use / avoid

| Situation | Use manual DI | Use instead |
|---|---|---|
| Single-module app, one team | ✅ Yes | — |
| Small KMP shared graph | ✅ Yes, or kotlin-inject | Dagger (unsupported off-JVM) |
| A library you publish | ✅ Yes — never force a DI framework on consumers | Any framework; see [24 · Library Design & Publishing](24-library-design-and-publishing.md) |
| 10+ Gradle modules across teams | ❌ | Hilt |
| Features must contribute bindings without `:app` knowing them | ❌ | Hilt + multibindings |
| Many objects need runtime arguments | 🟠 Works, but factory boilerplate grows fast | Assisted injection |

### 10 · 🔍 How to observe it

- Count plumbing: `rg -n "sessionStore|analytics|clock" --type kotlin -l` and check how many of those files actually *call* the dependency. Ones that only pass it along are the plumbing tax.
- Wrap container creation in `trace("AppContainer") { … }` (`androidx.tracing`) and look at it in Perfetto. More than a few milliseconds means a `by lazy` block is doing I/O eagerly.
- LeakCanary: a leaked Activity whose retention path passes through your container is a container holding the wrong `Context`.

### 11 · 📚 References

- Dependency injection on Android, including manual DI — <https://developer.android.com/training/dependency-injection/hilt-android>
- Creational patterns in the sibling guide — <https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md>

---

## Dagger's compile-time graph

### 1 · In one line

✅ Dagger's processor builds a **directed acyclic graph of binding keys**, proves it complete and acyclic at compile time, and emits plain Java — `Dagger*Component` (the graph), `*_Factory` (one per injectable constructor), `*_MembersInjector` (field injection) and `DoubleCheck` (scoping) — so at runtime there is no resolution step, only constructor calls.

### 2 · The problem it solves

Reflection DI paid three taxes Android could not afford: classpath scanning at startup, reflective `Constructor.newInstance` for every object, and errors that arrived as runtime exceptions pointing at the framework rather than at your wiring mistake. Dagger 2's stated thesis is to *generate the code a careful engineer would have written by hand*, so the graph is traceable in a debugger and nearly free at runtime.

### 3 · Why it was designed this way

Two constraints forced it. **Cold start** — every millisecond before the first frame is user-visible, so the runtime must be field reads, not reflection. **Shrinking** — reflection-based DI needs broad keep rules that defeat R8; generated code references constructors directly, so R8 shrinks and inlines normally. The price is build time, and that price is paid deliberately.

### 4 · 🏗️ How it works internally

The processor (KSP2 today; javac/KAPT historically) runs in phases:

1. **Collect** — every `@Inject` constructor, `@Provides`/`@Binds` method, `@Component`/`@Subcomponent`, qualifier and scope annotation on the compile classpath.
2. **Key** — reduce each to a *binding key* = fully-qualified type + optional qualifier. `@IoDispatcher CoroutineDispatcher` and `CoroutineDispatcher` are two different nodes.
3. **Resolve** — starting from component entry points (provision methods, `inject(activity)` members-injection methods), walk each dependency edge and look the key up. Unresolvable ⇒ `[Dagger/MissingBinding]`. Two bindings for one key ⇒ `[Dagger/DuplicateBindings]`.
4. **Validate** — the graph must be acyclic (a cycle is legal only if some edge is deferred through `Provider`/`Lazy`), and a scoped binding may not depend on a shorter-lived scope.
5. **Order** — topologically sort so provider fields can be initialised in dependency order inside `initialize()`.
6. **Emit** — one `*_Factory` per injectable constructor, one `*_MembersInjector` per class with `@Inject` fields, one `Dagger*Component` per `@Component`, plus a factory class per `@Provides` method.

Source for a concrete case:

```kotlin
interface AnalyticsLogger { fun log(event: AnalyticsEvent) }

class FirebaseAnalyticsLogger @Inject constructor(
    private val app: Application,
    private val clock: Clock,
) : AnalyticsLogger { /* … */ }

@Module
interface AnalyticsModule {
    @Binds fun bindLogger(impl: FirebaseAnalyticsLogger): AnalyticsLogger
}

@Singleton
@Component(modules = [AnalyticsModule::class, PlatformModule::class])
interface AppComponent {
    fun analyticsLogger(): AnalyticsLogger

    @Component.Factory
    interface Factory {
        fun create(@BindsInstance app: Application): AppComponent
    }
}
```

Generated — 🟡 the shape is accurate; exact formatting varies by Dagger version and by `fastInit` mode:

```java
// FirebaseAnalyticsLogger_Factory.java — one per @Inject constructor.
public final class FirebaseAnalyticsLogger_Factory
    implements Factory<FirebaseAnalyticsLogger> {

  private final Provider<Application> appProvider;
  private final Provider<Clock> clockProvider;

  // Note: the factory holds Providers, not instances. That is what keeps the
  // graph lazy — nothing is constructed until get() is called.
  private FirebaseAnalyticsLogger_Factory(
      Provider<Application> appProvider, Provider<Clock> clockProvider) {
    this.appProvider = appProvider;
    this.clockProvider = clockProvider;
  }

  public static FirebaseAnalyticsLogger_Factory create(
      Provider<Application> appProvider, Provider<Clock> clockProvider) {
    return new FirebaseAnalyticsLogger_Factory(appProvider, clockProvider);
  }

  @Override public FirebaseAnalyticsLogger get() {
    // Exactly the constructor call a human would have written.
    return new FirebaseAnalyticsLogger(appProvider.get(), clockProvider.get());
  }
}
```

```java
// DaggerAppComponent.java — the graph itself: fields, not a map.
public final class DaggerAppComponent implements AppComponent {

  private Provider<Clock> clockProvider;
  private Provider<FirebaseAnalyticsLogger> firebaseAnalyticsLoggerProvider;

  private DaggerAppComponent(Application app) { initialize(app); }

  private void initialize(Application app) {
    // @BindsInstance: the value handed to the factory becomes a binding.
    Provider<Application> appProvider = InstanceFactory.create(app);
    // @Singleton on the Clock provider => wrapped in DoubleCheck.
    this.clockProvider = DoubleCheck.provider(PlatformModule_ClockFactory.create());
    this.firebaseAnalyticsLoggerProvider =
        DoubleCheck.provider(
            FirebaseAnalyticsLogger_Factory.create(appProvider, clockProvider));
  }

  @Override public AnalyticsLogger analyticsLogger() {
    // @Binds generated NOTHING here: the interface key resolves directly to
    // the implementation's provider. Zero indirection at runtime.
    return firebaseAnalyticsLoggerProvider.get();
  }
}
```

```java
// DoubleCheck — how a scope is actually implemented.
// Shape follows dagger.internal.DoubleCheck in google/dagger.
public final class DoubleCheck<T> implements Provider<T>, Lazy<T> {
  private static final Object UNINITIALIZED = new Object();

  private volatile Provider<T> provider;
  private volatile Object instance = UNINITIALIZED;

  @Override public T get() {
    Object result = instance;            // 1st volatile read — the fast path
    if (result == UNINITIALIZED) {
      synchronized (this) {              // slow path: one thread constructs
        result = instance;               // 2nd read, inside the lock
        if (result == UNINITIALIZED) {
          result = provider.get();
          instance = result;             // volatile write publishes safely
          provider = null;               // drop the factory so it can be collected
        }
      }
    }
    return (T) result;
  }
}
```

That is textbook **double-checked locking**, and it is correct only because `instance` is `volatile`: the volatile write is a release and the volatile read an acquire, so any thread that sees a non-`UNINITIALIZED` reference is guaranteed to see the fully-constructed object rather than a partially-initialised one. Without `volatile` the JMM permits the reference to be published before the constructor's writes complete — the classic broken DCL from Java 1.4. Steady-state cost of a scoped access is one volatile read plus one branch, which is why over-scoping is a *memory* decision, not a speed one.

> 🌍 **Real-world analogy:** `DoubleCheck<T>` is like an office coffee machine with an "EMPTY" sticky note (`UNINITIALIZED`) on the pot. The first two coworkers who arrive at 8:00 AM both see the note and walk up to brew; the first one in locks the kitchen door (`synchronized (this)`), brews the pot, replaces the sticky note with the full pot (`instance = result`), and throws away the coffee filter packet (`provider = null`). The second coworker enters once the lock opens, sees the pot is already full, and pours a cup without brewing a second batch. Everyone arriving after 8:01 AM glances at the pot from the hallway (single `volatile` read) and pours immediately without ever touching the lock.

#### Step-by-Step Dry Run: `DoubleCheck.provider()` Across Two Concurrent Threads

Suppose `firebaseAnalyticsLoggerProvider` is `@Singleton`-scoped inside `DaggerAppComponent`, and two threads request `analyticsLogger()` at the exact same millisecond during cold start:

| Step | Thread | Operation Executed | `this.instance` State | `this.provider` State | Monitor Lock (`this`) | Why this transition is safe |
|---|---|---|---|---|---|---|
| **0 (Init)** | `main` (`onCreate`) | `DoubleCheck.provider(Factory)` | `UNINITIALIZED` | `FirebaseAnalyticsLogger_Factory` | Free | Component creation only allocates the lightweight wrapper; zero work runs yet. |
| **1** | `Thread-Main` | `Object result = instance;` (1st volatile read) | `UNINITIALIZED` | `Factory` | Free | Sees sentinel `UNINITIALIZED`; must enter slow path. |
| **2** | `Thread-IO` | `Object result = instance;` (1st volatile read) | `UNINITIALIZED` | `Factory` | Free | Races with `Thread-Main`; also sees `UNINITIALIZED`. |
| **3** | `Thread-Main` | Enters `synchronized (this)` & re-reads `instance` | `UNINITIALIZED` | `Factory` | **Held by `Thread-Main`** (`Thread-IO` blocks) | Second read inside lock confirms no other thread beat us into the critical section. |
| **4** | `Thread-Main` | Calls `provider.get()`, writes `instance = result; provider = null;` | `Logger@4a9f` | `null` (eligible for GC) | **Released by `Thread-Main`** | `volatile` store establishes a happens-before edge: all constructor field writes inside `Logger@4a9f` flush before the reference becomes visible. |
| **5** | `Thread-IO` | Acquires `synchronized (this)` & re-reads `result = instance;` | `Logger@4a9f` | `null` | **Held & released by `Thread-IO`** | Sees `result != UNINITIALIZED` on the inner check! Skips `provider.get()` and returns `Logger@4a9f`. |
| **6 (Steady)** | Any thread | `Object result = instance;` (1st volatile read) | `Logger@4a9f` | `null` | Never touched | Fast path: 1 `volatile` acquire read + 1 branch (`!= UNINITIALIZED`). Zero lock contention for the rest of the process lifetime. |

> 🟡 In `fastInit` mode — used on Android to cut class count — Dagger emits one nested `SwitchingProvider` per component with an integer `switch` over binding IDs instead of a provider class per binding. `DoubleCheck` semantics are unchanged. Check `dagger.fastInit` in your compiler args before quoting a default.

### 5 · Example

```kotlin
// 🔴 Hidden construction: not injectable, not testable, and Dagger cannot help.
class SyncScheduler {
    private val api = RetrofitArticleApi()   // constructs the world
    private val clock = Clock.systemUTC()
}

// 🟢 Every edge is a graph edge; Dagger owns the transitive wiring.
class SyncScheduler @Inject constructor(
    private val api: ArticleApi,
    private val clock: Clock,
    private val workManager: WorkManager,
) {
    fun scheduleDailySync() {
        val request = PeriodicWorkRequestBuilder<SyncWorker>(24, TimeUnit.HOURS).build()
        workManager.enqueueUniquePeriodicWork(
            "daily-sync", ExistingPeriodicWorkPolicy.KEEP, request,
        )
    }
}
```

To read the generated code for this class: build, then open `app/build/generated/ksp/debug/java/<package>/SyncScheduler_Factory.java`. There is no mystery left after you have read one.

### 6 · ⚠️ Caveats & gotchas

- **Dagger sees the compile classpath, not your architecture.** A binding declared in a module no component includes simply does not exist; the error is a missing binding, never "unused module".
- **`@Inject` does not *install* anything.** It makes a type constructible if something asks for it. Nothing asks ⇒ nothing is generated into the component.
- **Stale generated sources are a real failure mode.** After changing processor or Kotlin versions, incremental KSP can resolve against a previous round's output; a `clean` is occasionally genuinely required.
- **The graph is per-component-*type*, not per-app.** Two `@Component`s that both include `PlatformModule` hold two independent copies of every scoped binding in it.
- **`@Inject` inside a precompiled AAR only works if that AAR was built with the Dagger processor.** Otherwise you need an explicit `@Provides` on your side.
- **Members injection order.** `*_MembersInjector` populates fields *after* the object is constructed, so `@Inject lateinit var` fields are unusable in an Activity's constructor or field initialisers — only from `onCreate()` after `super.onCreate()`.

### 7 · 🧠 Misconceptions

- **"Dagger uses reflection."** Dagger 2 does not. The only reflection in a typical Hilt app is `Class` literals used as multibinding map keys, plus whatever Retrofit/Room/kotlinx-serialization do.
- **"The generated component is a big type→object map."** It is a set of **fields** initialised in topological order. Lookup is a field read, not a hash lookup — that is the entire performance argument.
- **"`DoubleCheck` makes a binding thread-safe."** It makes *creation* thread-safe and exactly-once. The object it creates is as thread-safe as you wrote it.
- **"Adding one binding recompiles the whole app."** It reprocesses the component-owning module. Under Hilt, aggregation means `:app` reprocesses — a real build-time topic, covered in [Multi-module Hilt at scale](#multi-module-hilt-at-scale).

### 8 · ✅❌ Pros & cons

| Axis | Cost / benefit |
|---|---|
| Runtime | ✅ Field read + constructor call; no reflection, no scanning |
| Scoped access | ✅ One volatile read + branch after first construction |
| Error timing | ✅ Build failure with a full dependency path |
| Build time | ❌ A KSP round over every module with bindings; Hilt adds aggregation |
| Method/class count | ❌ ≈1 factory class per injectable type; relevant against the 64K dex method-ref limit in huge apps before R8 |
| Debuggability | 🟠 Excellent once you read generated sources; opaque until you do |
| Dynamic bindings | ❌ Cannot express "bind whichever implementation the server config chose" without a branching `@Provides` |

### 9 · 🎯 When to use / avoid

| Need | Plain Dagger | Use instead |
|---|---|---|
| Android app with standard lifetimes | 🟠 Works, but you re-invent components | **Hilt** |
| Non-Android JVM service, or a component hierarchy Hilt does not model | ✅ Plain Dagger | — |
| Binding chosen from a runtime config value | 🟠 Branching `@Provides`, or a multibound `Map` | Runtime DI |
| KMP shared code | ❌ JVM/Android only | kotlin-inject, Metro, Koin |
| Build time is the top complaint and the graph is small | ❌ | Manual DI or Koin |

### 10 · 🔍 How to observe it

- Read the real thing: open `app/build/generated/ksp/debug/java/**/Dagger*.java`. Every scoped binding is a `DoubleCheck.provider(…)` line in `initialize()`.
- Count what you generate: `(Get-ChildItem -Recurse app\build\generated\ksp -Filter *_Factory.java).Count`.
- Measure the processor: `./gradlew :app:assembleDebug --scan` and look for KSP tasks on the critical path.
- In Android Studio, *Find Usages* on a `@Provides` method jumps to generated call sites — the fastest way to see which component installed it.

### 11 · 📚 References

- Dagger users guide, including the "full stack with generated code" rationale — <https://dagger.dev/dev-guide/>
- Dagger KSP setup — <https://dagger.dev/dev-guide/ksp>
- Migrate from KAPT to KSP — <https://developer.android.com/build/migrate-to-ksp>

---

## Bindings

### 1 · In one line

✅ A binding answers "given this key, how do I get an instance": `@Inject` constructor (a class you own), `@Binds` (interface → implementation — an abstract alias that generates *no* runtime code), `@Provides` (construction needs executable logic), `@BindsInstance` (a value that existed before the graph).

### 2 · The problem it solves

Dagger can construct any class you annotate, but three categories defeat it: interfaces (no constructor to call), third-party types (`Retrofit`, `OkHttpClient`, `RoomDatabase` — built with builders whose constructors you cannot annotate), and values known only at runtime (the `Application` instance, a base URL from a build flavour). Each binding kind exists for exactly one of those.

### 3 · Why it was designed this way

`@Binds` exists because the pass-through provider — `@Provides fun repo(impl: RealRepo): Repo = impl` — is pure overhead: a generated factory class, possibly a module instance, and a call whose only job is to return its argument. Declaring the alias *abstractly* lets the processor collapse it during graph construction, so the interface key resolves straight to the implementation's provider and the component contains no evidence the alias existed.

### 4 · 🏗️ How it works internally

| Declaration | What the processor does | Generated artefacts |
|---|---|---|
| `@Inject constructor` | Creates a binding for the class key | `Foo_Factory` |
| `@Binds` (abstract) | Records `Interface → Impl` as an alias; resolution follows it | **none** — the alias is erased |
| `@Provides` (concrete) | Creates a binding backed by a call to the module method | `Module_MethodFactory`, plus a module instance unless the method is static |
| `@BindsInstance` on a component-factory parameter | Binds a value supplied at component creation | an `InstanceFactory.create(value)` field |
| `@Component` | Emits the graph | `DaggerFooComponent` |
| `@Subcomponent` | Emits a child graph that can see the parent's bindings | `FooSubcomponentImpl`, nested in the parent |

The `@Binds`-vs-`@Provides` difference in generated output, for identical behaviour:

```java
// @Provides fun repo(impl: RealRepo): Repo = impl   -->   a whole extra class:
public final class RepoModule_RepoFactory implements Factory<Repo> {
  private final Provider<RealRepo> implProvider;
  @Override public Repo get() {
    return Preconditions.checkNotNullFromProvides(
        RepoModule.INSTANCE.repo(implProvider.get()));
  }
}
// component field: this.repoProvider = RepoModule_RepoFactory.create(realRepoProvider);

// @Binds fun repo(impl: RealRepo): Repo   -->   nothing at all. The component
// simply uses realRepoProvider wherever Repo was requested.
```

One class, one allocation and one virtual call removed per interface — small individually, multiplied by every interface in a large graph, and paid at exactly the wrong time.

### 5 · Example

```kotlin
// 🔴 Three avoidable mistakes in four lines.
@Module
class NetworkModule {                                     // 1. class module => instance held by the component
    @Provides fun repository(impl: OfflineFirstRepo): ArticleRepository = impl  // 2. pass-through @Provides
    @Provides fun baseUrl(): String = "https://api.example.internal/"           // 3. unqualified String key
}
```

```kotlin
// 🟢 Each binding kind used for its purpose.

// Interfaces: an abstract module, so @Binds is legal and free.
@Module
interface RepositoryBindings {
    @Binds fun articleRepository(impl: OfflineFirstArticleRepository): ArticleRepository
    @Binds fun syncScheduler(impl: WorkManagerSyncScheduler): SyncScheduler
}

// Third-party builders: an object module, so @Provides methods are static and
// no module instance is allocated in the component.
@Module
object NetworkModule {

    @Provides @Singleton
    fun okHttp(@ApplicationContext context: Context): OkHttpClient =
        OkHttpClient.Builder()
            .cache(Cache(File(context.cacheDir, "http"), 20L * 1024 * 1024))
            .build()

    @Provides @Singleton
    fun retrofit(client: OkHttpClient, @BaseUrl baseUrl: HttpUrl): Retrofit =
        Retrofit.Builder().baseUrl(baseUrl).client(client).build()

    // A qualified value type — HttpUrl, not String, so the key cannot collide.
    @Provides @BaseUrl
    fun baseUrl(): HttpUrl = BuildConfig.API_BASE_URL.toHttpUrl()

    @Provides
    fun articleApi(retrofit: Retrofit): ArticleApi = retrofit.create(ArticleApi::class.java)
}

@Qualifier @Retention(AnnotationRetention.BINARY) annotation class BaseUrl
```

```kotlin
// Values that exist before the graph: @Component.Factory + @BindsInstance.
@Singleton
@Component(modules = [RepositoryBindings::class, NetworkModule::class])
interface AppComponent {
    fun syncScheduler(): SyncScheduler

    @Component.Factory
    interface Factory {
        fun create(
            @BindsInstance application: Application,
            @BindsInstance @IsDebug isDebug: Boolean,
        ): AppComponent
    }
}

// In Application.onCreate():
val component = DaggerAppComponent.factory().create(this, BuildConfig.DEBUG)
```

`@Component.Factory` replaced `@Component.Builder` for this case precisely because a single method with all parameters lets the *compiler* catch a forgotten `@BindsInstance`, whereas a builder could be called with one setter missed and fail at runtime.

### 6 · ⚠️ Caveats & gotchas

- **`@Binds` methods must be abstract, take exactly one parameter, and that parameter must be assignable to the return type.** A `@Binds` with a body, or in a `class` module, is a compile error whose message is easy to misread — decoded in [Reading Dagger errors](#reading-dagger-errors).
- **Do not mix abstract `@Binds` with non-static `@Provides` in one module.** Simple rule: `interface` module for `@Binds`, `object` module for `@Provides`, or put `@Provides` in a `companion object`.
- **Unqualified `String`, `Boolean` and `Long` bindings are graph-wide collisions waiting to happen.** Bind `HttpUrl`, `Duration` or a value class instead; two features binding an unqualified `String` is a duplicate-binding build failure at best and the wrong value at worst.
- **`@Provides` methods must not return null** unless the binding is declared nullable — Dagger inserts `checkNotNullFromProvides` and throws otherwise.
- **`@BindsInstance` binds the instance under the declared *type*, not its supertypes.** Binding `Application` does not make `Context` available; Hilt papers over this with `@ApplicationContext`.
- **Subcomponents see the parent's bindings, never the reverse.** That asymmetry is the whole point of a hierarchy — and the reason a `@Singleton` binding cannot depend on an `@ActivityScoped` one.

### 7 · 🧠 Misconceptions

- **"`@Binds` is shorthand for `@Provides`."** Different mechanisms: `@Provides` produces a provider that *runs code*; `@Binds` produces an alias the processor *resolves away*. The generated component differs.
- **"Modules hold state."** A module is a declaration site. A `class` module with fields forces the component to keep the module instance and almost always means the value should have been `@BindsInstance` or a qualified binding.
- **"Adding a module adds all its bindings to the app."** It makes them *available*. Unreached bindings are never instantiated, and R8 strips factories nothing references.
- **"`@Provides` is bad practice."** It is mandatory for anything you did not write. The real rule is narrower: never use `@Provides` where `@Binds` would do.

### 8 · ✅❌ Pros & cons

| Binding kind | ✅ | ❌ |
|---|---|---|
| `@Inject` constructor | Zero declaration; refactor-safe; the constructor is the documentation | Only for classes you own and compile with the processor |
| `@Binds` | No generated class, no allocation, no call; states intent | Abstract module only; exactly one parameter; no logic |
| `@Provides` | Arbitrary construction logic; the only option for third-party types | A factory class per method; a module instance unless static |
| `@BindsInstance` | Compile-checked injection of pre-graph values | Only at component creation; over-use turns the factory into a parameter bag |
| `@Subcomponent` | Child scope sees the entire parent graph | Manual lifecycle management — the problem Hilt exists to solve |

### 9 · 🎯 When to use / avoid

| You need to bind | Use | Not |
|---|---|---|
| A class you wrote | `@Inject constructor` | `@Provides` returning `Foo(…)` |
| An interface to your implementation | `@Binds` in an `interface` module | Pass-through `@Provides` |
| `Retrofit`, `OkHttpClient`, `RoomDatabase` | `@Provides` in an `object` module | `@Inject` — you cannot annotate their constructors |
| `Application`, a build flag, a launch argument | `@BindsInstance` on `@Component.Factory` | A `lateinit var` inside a module |
| One of N implementations chosen at build time | Flavour-specific module + `@Binds` | A runtime `if` inside `@Provides` |
| One of N chosen at runtime | `@Provides` reading a flag, or a multibound `Map` | Two `@Binds` for one key — that is a duplicate binding |

### 10 · 🔍 How to observe it

- Prove the `@Binds` claim in your own build: convert one pass-through `@Provides` to `@Binds`, rebuild, and diff `app/build/generated/ksp/` — a `*_Factory` class disappears.
- `rg -n "@Provides fun \w+\(impl: \w+\)" --type kotlin` finds pass-through providers that should be `@Binds`.
- `rg -n "@Provides" --type kotlin -B2 | rg -v "object|companion|@JvmStatic"` surfaces non-static providers that force module instances.
- APK Analyzer on a release build: search the dex for `_Factory` to see what survived R8.

### 11 · 📚 References

- Dagger users guide — modules, components, `@Binds`, `@BindsInstance` — <https://dagger.dev/dev-guide/>
- Hilt modules on Android — <https://developer.android.com/training/dependency-injection/hilt-android>

---

## Scopes

### 1 · In one line

✅ A scope annotation is not magic and is not global: `@Singleton`, `@ActivityScoped` and any `@Scope` annotation you invent all mean exactly **"at most one instance per instance of the component this binding lives in"**, implemented by wrapping the provider in `DoubleCheck`.

### 2 · The problem it solves

Some objects must be shared for *correctness*, not speed: an in-memory cache that two screens must agree on, a WebSocket connection, a `MutableStateFlow` holding session state. Without scoping, every injection point gets a fresh instance and the shared state silently splits into N copies. Scoping is the graph's way to say "these consumers must observe the same object", and to have the compiler check that the object lives at least as long as its consumers.

### 3 · Why it was designed this way

Dagger could have made everything a singleton by default (like a naive locator) — instead it defaults to **unscoped**, because caching is a memory decision and most objects are cheap, stateless and better recreated. Making scope opt-in and *checked* means the compiler can reject the dangerous direction: a longer-lived binding depending on a shorter-lived one, which is precisely how Activities leak.

### 4 · 🏗️ How it works internally

1. A `@Scope`-annotated annotation is metadata; it has no behaviour of its own.
2. During validation, Dagger requires that a scoped binding is installed in a component carrying the same scope annotation. `@ActivityScoped` in a `SingletonComponent` module is a build error.
3. For each scoped binding, the generated component wraps the factory: `DoubleCheck.provider(Foo_Factory.create(…))`. That wrapper is a **field of the component instance**, so the cache dies with the component.
4. Validation walks dependencies: a binding scoped to a component may only depend on bindings visible in that component or its ancestors. Since ancestors outlive descendants, this rule is exactly "never hold a reference to something shorter-lived than you".

```mermaid
flowchart LR
  C1["Component instance A"] --> D1["DoubleCheck field"] --> I1["Repository instance A"]
  C2["Component instance B"] --> D2["DoubleCheck field"] --> I2["Repository instance B"]
```

Two component instances ⇒ two "singletons". That is not a bug; it is the definition. It is also why every Hilt test class gets its own graph and why `@Singleton` state does not leak between tests.

### 5 · Example

```kotlin
// 🔴 Two separate mistakes that both compile in a manual setup and both
// fail loudly under Dagger — which is the point of scope validation.

@Singleton
class CheckoutTracker @Inject constructor(
    private val activity: Activity,   // app-scoped object holding an Activity
) { /* leaks the Activity for the life of the process */ }

@Singleton
class SessionCache @Inject constructor(
    private val draft: CheckoutDraft, // @ActivityScoped dependency of a @Singleton
)
```

```kotlin
// 🟢 Scope only what must be shared, at the shortest lifetime that works.

// Shared state that two screens must agree on -> scoped, and the scope is
// the retained-Activity lifetime, so it survives rotation but dies with the task.
@ActivityRetainedScoped
class CheckoutDraft @Inject constructor() {
    private val _lines = MutableStateFlow<List<CartLine>>(emptyList())
    val lines: StateFlow<List<CartLine>> = _lines.asStateFlow()
    fun add(line: CartLine) { _lines.update { it + line } }
}

// Stateless mapper -> unscoped. Constructing it is cheaper than caching it.
class CartLineFormatter @Inject constructor(private val locale: Locale)

// A custom scope for a flow that spans several screens but not the app.
@Scope @Retention(AnnotationRetention.RUNTIME) annotation class OnboardingScope
```

```kotlin
// Diagnostic: prove instance identity in a test rather than arguing about it.
@Test fun `draft is shared across ViewModels in the same Activity`() {
    val a = component.checkoutDraft()
    val b = component.checkoutDraft()
    assertSame(a, b)                       // same component instance -> same object

    val other = DaggerAppComponent.factory().create(app).checkoutDraft()
    assertNotSame(a, other)                // different component -> different "singleton"
}
```

### 6 · ⚠️ Caveats & gotchas

- **Scoping is retention.** An `@Singleton` object is never collected while the process lives. Scoping a 30 MB bitmap cache is a decision, not a detail.
- **A scoped binding whose constructor is expensive still costs nothing until first request** — Dagger constructs scoped instances lazily. The startup problem is caused by *requesting* it during `onCreate()`, not by scoping it.
- **`@Singleton` in `@InstallIn(ActivityComponent::class)` is a build error**; the scope annotation must match the component. Copy-pasting a module between components and forgetting to change the scope is the most common version of this.
- **Custom scopes need a component to live in.** Under Hilt you cannot invent `@OnboardingScope` and use it without defining a custom component (`@DefineComponent`) — otherwise there is no component instance to own the cache.
- **`@AssistedInject` types cannot be scoped**, by design: they take caller-supplied arguments, so "one instance" is meaningless.
- **Scoping does not create thread safety.** Two threads calling `get()` race only on *construction*; concurrent use of the shared object is your problem.

### 7 · 🧠 Misconceptions

- **"`@Singleton` means one per process."** It means one per `SingletonComponent` *instance*. In production there is normally one — but tests, multi-process apps (`android:process`) and any code that builds a second component get more than one.
- **"`@FragmentScoped` means all fragments share it."** Every Fragment instance gets its own `FragmentComponent`, so every Fragment gets its own instance. The Dagger docs call this out explicitly as a common misconception.
- **"Scoping makes it faster."** After the first construction, scoping saves one constructor call and costs one volatile read. If the object is a data holder, the win is zero and the retained memory is real. Scope for *identity*, not speed — unless you measured.
- **"Unscoped means a new instance per class."** It means a new instance per **request**. A class that injects `Provider<Foo>` and calls `get()` five times gets five unscoped instances.

### 8 · ✅❌ Pros & cons

| Axis | Scoped binding | Unscoped binding |
|---|---|---|
| Memory | ❌ Retained for the component's whole lifetime | ✅ Collected when the consumer is |
| Allocation | ✅ One construction | 🟠 One per request (usually trivial) |
| Access cost | 🟠 Volatile read + branch | ✅ Direct factory call |
| Shared state | ✅ The only way to guarantee identity | ❌ Impossible |
| Leak risk | ❌ High if the lifetime is wrong | ✅ Structurally low |
| Compile-time safety | ✅ Scope mismatches are build errors | ✅ Nothing to get wrong |

### 9 · 🎯 When to use / avoid

| Object | Scope it? | Use instead |
|---|---|---|
| `RoomDatabase`, `OkHttpClient` | ✅ `@Singleton` — connection pools and caches are the shared resource | — |
| Repository holding an in-memory cache | ✅ `@Singleton` | Unscoped, if it is a stateless facade over Room |
| Stateless mapper / formatter / use case | ❌ Leave unscoped | — |
| Per-screen draft state surviving rotation | ✅ `@ActivityRetainedScoped` | A `@Singleton` cleared manually — that is a leak with extra steps |
| State that must die with the ViewModel | ✅ `@ViewModelScoped` | `@Singleton` plus `onCleared()` bookkeeping |
| Anything holding `Activity`/`Fragment`/`View` | ❌ Never above `ActivityComponent` | Pass it as a parameter, or use `@ActivityContext` |
| An object you want "for performance" | 🟠 Measure first | Unscoped until a benchmark says otherwise |

### 10 · 🔍 How to observe it

- `assertSame` / `assertNotSame` on two graph requests, as above — identity is a testable property, not a belief.
- LeakCanary reports the retention path. If it passes through `DaggerSingletonComponent` fields, a scope is too wide.
- Android Studio Memory Profiler → heap dump → filter for your class → *References*: a scoped instance is referenced by a `DoubleCheck` field of the component.
- Read `initialize()` in the generated component: every `DoubleCheck.provider(…)` is a scoped binding, and the list is short enough to review.

### 11 · 📚 References

- Hilt components, scopes and lifetimes (including the `@FragmentScoped` warning) — <https://dagger.dev/hilt/components>
- Dagger users guide — scopes — <https://dagger.dev/dev-guide/>

---

## Provider, Lazy, and qualifiers

### 1 · In one line

✅ Ask for the shape you need: `T` (construct now), `Provider<T>` (construct on each `get()`, subject to the binding's scope), `Lazy<T>` (construct on first `get()`, memoised **for this injection site**) — and use `@Qualifier` when the type alone does not identify the binding.

### 2 · The problem it solves

Direct injection constructs the whole transitive sub-graph at the moment the consumer is built. That is wrong in three situations: the dependency is expensive and rarely used (an ML model, a `WorkManager` instance, a crypto `KeyStore`), the consumer needs a *fresh* instance per operation (a request-scoped tracer), or the graph has a legitimate cycle that must be broken by deferring one edge. Qualifiers solve an unrelated but equally common problem: `CoroutineDispatcher` appears four times in a graph with four different meanings, and the type system cannot tell them apart.

### 3 · Why it was designed this way

Dagger could have made everything lazy — Guice-style — but eager construction is faster and simpler when the dependency is cheap, and deferral hides cycles. So deferral is opt-in and *visible in the constructor signature*: a reviewer can see that `Lazy<MlModel>` means "not on the startup path". Qualifiers are annotations rather than strings because an annotation is a compile-time symbol: rename it and the build tells you every use site.

### 4 · 🏗️ How it works internally

- `Provider<T>` — the generated factory keeps the provider field and passes it through untouched. `get()` runs the binding: unscoped ⇒ a new instance every call; scoped ⇒ the same instance every call, because the provider *is* the `DoubleCheck`.
- `Lazy<T>` — Dagger wraps the provider in `DoubleCheck.lazy(provider)`. Because that wrapper is created **per injection site**, two classes injecting `Lazy<Foo>` of an unscoped binding get two different `Foo`s, each memoised locally. `DoubleCheck` implements both `Provider` and `Lazy`, which is why a scoped binding's `Lazy` and `Provider` behave identically.
- Qualifier — the annotation becomes part of the binding key. `@IoDispatcher CoroutineDispatcher` and `CoroutineDispatcher` are different nodes with no relationship whatsoever.

| Request | Unscoped binding | `@Singleton` binding |
|---|---|---|
| `Foo` | New instance, constructed with the consumer | The shared instance, constructed on first request anywhere |
| `Provider<Foo>` | New instance on **every** `get()` | Same instance on every `get()` |
| `Lazy<Foo>` | One instance per **injection site**, on first `get()` | The shared instance |

### 5 · Example

```kotlin
// 🔴 Everything eager and everything ambiguous.
class ReportExporter @Inject constructor(
    private val pdfEngine: PdfEngine,            // 40 ms to construct, used on one button press
    private val dispatcher: CoroutineDispatcher, // which one? IO? Main? whatever was bound last
) {
    suspend fun export(report: Report) = withContext(dispatcher) { pdfEngine.render(report) }
}
```

```kotlin
// 🟢 Deferred where it matters, unambiguous where it counts.
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class IoDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class DefaultDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class ApplicationScope

@Module
@InstallIn(SingletonComponent::class)
object DispatchersModule {
    @Provides @IoDispatcher fun io(): CoroutineDispatcher = Dispatchers.IO
    @Provides @DefaultDispatcher fun default(): CoroutineDispatcher = Dispatchers.Default

    @Provides @Singleton @ApplicationScope
    fun appScope(@DefaultDispatcher dispatcher: CoroutineDispatcher): CoroutineScope =
        CoroutineScope(SupervisorJob() + dispatcher)
}

class ReportExporter @Inject constructor(
    private val pdfEngine: dagger.Lazy<PdfEngine>,   // not built until the first export
    @IoDispatcher private val io: CoroutineDispatcher,
    private val tracer: Provider<RequestTracer>,     // a fresh tracer per export
) {
    suspend fun export(report: Report): File = withContext(io) {
        val trace = tracer.get()                     // unscoped binding => new instance
        trace.begin("export")
        try { pdfEngine.get().render(report) }       // constructed once, on first export
        finally { trace.end() }
    }
}
```

```kotlin
// Breaking a cycle: AuthInterceptor needs the API to refresh a token,
// and the API needs the interceptor. Provider defers one edge.
class AuthInterceptor @Inject constructor(
    private val refreshApi: Provider<TokenRefreshApi>,  // resolved at call time, not build time
    private val tokens: TokenStore,
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request().withToken(tokens.current()))
        if (response.code != 401) return response
        val fresh = runBlocking { refreshApi.get().refresh(tokens.refreshToken()) }
        tokens.update(fresh)
        return chain.proceed(chain.request().withToken(fresh.accessToken))
    }
}
```

> 🟠 That `Provider` breaks the *compile-time* cycle. It does not make concurrent 401s safe — see [Cross-cutting concerns](#cross-cutting-concerns) and [23 · Authentication & Identity](23-authentication-and-identity.md).

### 6 · ⚠️ Caveats & gotchas

- **`dagger.Lazy` is not `kotlin.Lazy`.** Import the wrong one and you get a confusing missing-binding error; `dagger.Lazy` has `get()`, `kotlin.Lazy` has `value`.
- **`Lazy` moves cost, it does not remove it.** Deferring a 300 ms initialiser out of startup and into the first tap converts a startup regression into an interaction-jank regression, which Play Vitals also measures.
- **`Provider` can hide a design problem.** If two classes genuinely own each other, deferring the edge makes the build pass and leaves the cycle in your design. Break ownership instead — usually by extracting the shared state into a third object.
- **`@Named("io")` and `@IoDispatcher` are equally valid keys, but only one survives a refactor.** A typo in a `@Named` string is a missing-binding error at build time if you are lucky and a *different valid binding* if you are not.
- **Qualifiers must be retained.** `@Retention(AnnotationRetention.BINARY)` (or `RUNTIME`) is required; `SOURCE` retention makes the qualifier invisible to the processor in downstream modules.
- **Injecting `Provider<T>` of a `@Singleton` and expecting fresh instances is a classic mistake.** The scope wins; `Provider` only controls *when* you ask.

### 7 · 🧠 Misconceptions

- **"`Provider` memoises."** It does not. Memoisation comes from the binding's scope, or from `Lazy`.
- **"`Lazy` gives every consumer the same instance."** Only if the binding is scoped. For an unscoped binding, `Lazy` memoises *per injection site* — two classes, two instances.
- **"Qualifiers are only for primitives."** They are for any type with more than one meaning: `CoroutineDispatcher`, `CoroutineScope`, `OkHttpClient` (authenticated vs anonymous), `Retrofit` (two backends), `DataStore<Preferences>` (settings vs cache).
- **"Using `Provider` makes construction lazy for the whole subtree."** It defers only that edge. Everything the deferred object needs is still built when `get()` runs — on whatever thread called `get()`.

### 8 · ✅❌ Pros & cons

| Shape | ✅ | ❌ |
|---|---|---|
| `T` | Simplest; no wrapper allocation; visible dependency | Whole sub-graph constructed with the consumer |
| `Provider<T>` | Defers; supports per-operation instances; breaks cycles | No memoisation; can hide cycles and repeated expensive work |
| `Lazy<T>` | Defers *and* memoises per site; ideal for expensive optional work | One extra `DoubleCheck` allocation per site; can move jank to first use |
| `@Qualifier` | Compile-time-checked disambiguation; renames are safe | One annotation class per policy; slight ceremony |
| `@Named("…")` | No annotation class to declare | Typos are silent or produce confusing errors; no IDE rename |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Cheap dependency needed immediately | `T` | `Lazy<T>` for "performance" |
| Expensive, used on one rare path | `Lazy<T>` | Eager `T` |
| A fresh instance per operation | `Provider<T>` on an unscoped binding | A scoped binding you `copy()` |
| Genuine construction cycle | `Provider<T>` on one edge | Two `lateinit var`s wired after construction |
| Two dispatchers, two clients, two DataStores | `@Qualifier` annotations | Distinct wrapper types created only to fool the graph |
| Values from build config | `@Qualifier` + `@Provides` | Unqualified `String`/`Boolean` |
| Simple test double swap | Constructor parameter | `Provider` indirection |

### 10 · 🔍 How to observe it

- Grep the graph's ambiguity risk: `rg -n "CoroutineDispatcher|CoroutineScope|OkHttpClient" --type kotlin | rg -v "@\w+Dispatcher|@ApplicationScope"` — anything unqualified is a future duplicate binding.
- Put a breakpoint in the expensive constructor and check the stack: if the frames come from `Application.onCreate`, the `Lazy` you added is being resolved eagerly by something else.
- Trace it: `trace("PdfEngine.init") { … }` inside the constructor, then check whether the section lands before or after first frame in Perfetto.
- Read the generated component: `DoubleCheck.lazy(…)` appears at the injection site, `DoubleCheck.provider(…)` at the binding — the two are visibly different in the output.

### 11 · 📚 References

- Dagger users guide — `Provider`, `Lazy`, qualifiers — <https://dagger.dev/dev-guide/>
- Coroutine dispatchers and injection — see [03 · Coroutines & Flow](03-coroutines-and-flow.md) and [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)

---

## Multibindings

### 1 · In one line

✅ `@IntoSet` and `@IntoMap` let independent modules contribute elements into a `Set<T>` or `Map<K, V>` that a central consumer injects — turning "the app must know all features" into "features register themselves", with the graph doing the collecting.

### 2 · The problem it solves

Two concrete Android problems. **(1)** A single `ViewModelProvider.Factory` must be able to construct every ViewModel in the app; the naive implementation is a giant `when (modelClass)` in `:app` that every feature must edit — a merge-conflict magnet and a module-dependency magnet. **(2)** A navigation host, a deep-link router, an app-startup initialiser list or a settings screen must enumerate contributions from every feature module; without multibindings, `:app` (or worse, a feature) needs a compile dependency on every other feature, which is exactly the graph shape modularisation was meant to eliminate.

### 3 · Why it was designed this way

The collection is assembled by the *graph*, not by a class, so contribution is possible from any module on the compile classpath without the consumer knowing the contributors. It is the plugin/registry idea implemented with compile-time checking: a duplicate map key is a build error, and a contributed element whose dependencies are missing is a build error, whereas a hand-rolled `ServiceLoader` registry would fail at runtime.

### 4 · 🏗️ How it works internally

- `@IntoSet` — the processor collects every contribution to the key `Set<T>` and generates a `SetFactory` that builds an immutable set from the individual providers. `@ElementsIntoSet` contributes a whole `Set<T>` at once. Duplicate elements follow `java.util.Set` semantics — first wins, no error.
- `@IntoMap` + a `@MapKey` annotation — the processor generates a `MapFactory` (or `MapProviderFactory`) whose entries are the annotation values. **Duplicate keys are a compile error**, unlike duplicate set elements.
- Injecting `Map<K, Provider<V>>` instead of `Map<K, V>` means the values are *not* constructed until you call `get()` on the one you need — essential for a ViewModel factory, where constructing all ViewModels to build the map would be absurd.
- Kotlin generics caveat: Kotlin compiles `Set<Foo>` to `Set<? extends Foo>` in Java, which is a different key from `Set<Foo>`. Dagger's own docs prescribe `@JvmSuppressWildcards` at the injection site.

### 5 · Example

**Use case 1 — the ViewModel factory map** (the classic, still useful in plain Dagger; Hilt automates it with `@HiltViewModel`):

```kotlin
@MapKey
@Retention(AnnotationRetention.RUNTIME)
annotation class ViewModelKey(val value: KClass<out ViewModel>)

// Each feature module contributes its own ViewModels. :app never edits.
@Module
@InstallIn(ActivityRetainedComponent::class)
interface FeedViewModelModule {
    @Binds @IntoMap @ViewModelKey(FeedViewModel::class)
    fun feedViewModel(viewModel: FeedViewModel): ViewModel
}

class AppViewModelFactory @Inject constructor(
    // Provider<ViewModel>, not ViewModel: only the requested one is constructed.
    private val creators: Map<Class<out ViewModel>, @JvmSuppressWildcards Provider<ViewModel>>,
) : ViewModelProvider.Factory {

    override fun <T : ViewModel> create(modelClass: Class<T>, extras: CreationExtras): T {
        val creator = creators[modelClass]
            ?: creators.entries.firstOrNull { (key, _) -> modelClass.isAssignableFrom(key) }?.value
            ?: throw IllegalArgumentException("No binding for $modelClass — missing @IntoMap?")
        @Suppress("UNCHECKED_CAST")
        return creator.get() as T
    }
}
```

**Use case 2 — cross-module feature contribution.** `:feature:profile` and `:feature:checkout` must appear in the app's navigation and in its logout cleanup, without any feature depending on another:

```kotlin
// :core:navigation — owns the contract. Both features depend on this, not on each other.
interface FeatureEntry {
    fun register(builder: NavGraphBuilder)
}

interface LogoutHook {
    suspend fun onLogout()
}
```

```kotlin
// :feature:profile — contributes upward. Knows nothing about :app or :feature:checkout.
class ProfileFeatureEntry @Inject constructor() : FeatureEntry {
    override fun register(builder: NavGraphBuilder) { /* destinations */ }
}

class ProfileLogoutHook @Inject constructor(
    private val cache: ProfileCache,
) : LogoutHook {
    override suspend fun onLogout() = cache.clear()
}

@Module
@InstallIn(SingletonComponent::class)
interface ProfileContributions {
    @Binds @IntoSet fun entry(impl: ProfileFeatureEntry): FeatureEntry
    @Binds @IntoSet fun logoutHook(impl: ProfileLogoutHook): LogoutHook
}
```

```kotlin
// :core:navigation or :app — consumes the whole set, still with zero knowledge
// of which features exist. Adding :feature:settings requires no edit here.
class FeatureRegistry @Inject constructor(
    private val entries: Set<@JvmSuppressWildcards FeatureEntry>,
    private val logoutHooks: Set<@JvmSuppressWildcards LogoutHook>,
) {
    fun installAll(builder: NavGraphBuilder) = entries.forEach { it.register(builder) }

    suspend fun runLogoutHooks() = coroutineScope {
        logoutHooks.map { async { it.onLogout() } }.awaitAll()
    }
}
```

The Gradle dependency arrows now all point at `:core:navigation`. Neither feature can reach the other, and `:app` does not enumerate features — which is the modularisation property described in [09 · Architecture & Modularization](09-architecture-and-modularization.md).

### 6 · ⚠️ Caveats & gotchas

- **Forget `@JvmSuppressWildcards` and you get a baffling error**: `Set<? extends FeatureEntry> cannot be provided…`. Kotlin's variance translation produced a different key than the one Dagger bound.
- **An empty multibinding is only available if something declares it.** If no module contributes and none declares `@Multibinds`, `Set<FeatureEntry>` is a missing binding rather than an empty set. Declare `@Multibinds fun entries(): Set<FeatureEntry>` in a module to guarantee the empty case compiles.
- **Set order is unspecified.** If your plugins must run in order, contribute to a `Map<Int, T>` and sort by key, or give the elements an explicit priority field — never rely on iteration order.
- **Every contributed element is a class R8 can no longer see as unused**, because the set factory references it. Contributing a feature keeps its whole implementation graph alive in the APK.
- **Contributions are eager to *construct* when you inject `Set<T>`** — the entire set is built at injection time. Inject `Set<Provider<T>>` or `Lazy<Set<T>>` if construction is expensive.
- **Duplicate map keys fail the build; duplicate set elements do not.** A feature accidentally contributing twice to a set silently gets deduplicated by `equals`, or silently runs twice if instances differ.

### 7 · 🧠 Misconceptions

- **"Multibindings are a Hilt feature."** They are core Dagger. Hilt only makes them convenient across Gradle modules by aggregating `@InstallIn` modules.
- **"A ViewModel map is needed with Hilt."** It is not — `@HiltViewModel` generates the equivalent. The map is still the right tool for *non*-ViewModel registries: initialisers, logout hooks, deep-link handlers, workers, feature toggles.
- **"`@IntoMap` needs a `String` key."** Any `@MapKey` annotation works: `@ClassKey`, `@StringKey`, `@IntKey` ship with Dagger, and a custom `@MapKey` with a `KClass` or enum value is usually better because typos become compile errors.
- **"This is just a `ServiceLoader`."** `ServiceLoader` resolves at runtime from `META-INF/services`, cannot inject dependencies into the contributed instances, and fails at runtime. Multibindings resolve at compile time with full DI on each element.

### 8 · ✅❌ Pros & cons

| Axis | Multibindings |
|---|---|
| Module coupling | ✅ Contributors depend only on the contract module; consumers know no contributors |
| Error timing | ✅ Duplicate map keys and missing element dependencies fail the build |
| Merge conflicts | ✅ Adding a feature touches only that feature's module |
| Build time | ❌ Every contributing module's bindings must be aggregated into the root component |
| APK size | ❌ Contributed classes are reachable, so R8 keeps them and their transitive graph |
| Construction cost | 🟠 `Set<T>` constructs all elements; `Map<K, Provider<V>>` constructs none |
| Discoverability | ❌ "Find Usages" on the implementation shows only the `@Binds`; the wiring is invisible in source |

### 9 · 🎯 When to use / avoid

| Need | Use | Instead of |
|---|---|---|
| Feature modules contributing navigation destinations | `@IntoSet` of a contract interface | `:app` depending on every feature |
| Cross-cutting hooks (logout, cache clear, app startup) | `@IntoSet` | A hand-maintained list in `:app` |
| Key → handler dispatch (deep links, push types, workers) | `@IntoMap` with a typed `@MapKey` | `when (type)` in a god object |
| ViewModel construction under Hilt | `@HiltViewModel` | A hand-rolled map factory |
| Two or three implementations you own, in one module | Direct injection of each | A registry that hides the wiring |
| Ordered pipeline (interceptors) | Explicit ordered list in a `@Provides` | `@IntoSet` — order is unspecified |

### 10 · 🔍 How to observe it

- Log the registry at startup in debug builds: `entries.forEach { Log.d("Features", it::class.java.name) }`. A feature module that is on the runtime classpath but not the compile classpath silently contributes nothing.
- Read the generated `SetFactory.builder(n, m)` call in the component — `n` is the exact number of contributions Dagger found.
- Assert it in a test: `assertEquals(EXPECTED_FEATURES, registry.entries.size)` catches a feature that stopped contributing after a module refactor.
- `./gradlew :app:dependencies --configuration debugRuntimeClasspath` proves which feature modules are actually on the classpath.

### 11 · 📚 References

- Dagger multibindings, including the `@JvmSuppressWildcards` requirement — <https://dagger.dev/dev-guide/multibindings>
- Modularisation strategy — [09 · Architecture & Modularization](09-architecture-and-modularization.md)

---

## Assisted injection

### 1 · In one line

✅ `@AssistedInject` + `@AssistedFactory` generate the factory you would otherwise hand-write for objects that need **both** graph dependencies and caller-supplied runtime arguments — an article ID, a `WorkerParameters`, a `SavedStateHandle`-adjacent value the graph cannot know.

### 2 · The problem it solves

A `DetailViewModel` needs an `ArticleRepository` (graph) and an `articleId` (runtime, from navigation). Before assisted injection the choices were all bad: bind the ID as a graph value (wrong — it changes per screen and forces a scope), pass the repository into a factory you write by hand (boilerplate that must be updated on every constructor change), or inject the whole graph into the ViewModel and construct dependencies inside it (destroys testability). `WorkManager` is the same shape: it hands you `Context` and `WorkerParameters` at runtime; everything else must come from the graph.

### 3 · Why it was designed this way

Dagger's constraint is that a binding key must be resolvable at compile time, and `articleId` is not. Rather than weaken that guarantee, assisted injection *keeps* it: the assisted parameters are excluded from the graph, the factory interface becomes the binding, and the compiler still checks the non-assisted parameters. That is why `@AssistedInject` types cannot be injected directly and cannot be scoped — both would imply the runtime arguments are graph state.

### 4 · 🏗️ How it works internally

1. `@AssistedInject` marks a constructor whose `@Assisted` parameters are excluded from graph resolution.
2. `@AssistedFactory` marks an interface with exactly one abstract method returning the `@AssistedInject` type, taking all `@Assisted` parameters **in the same order**.
3. The processor generates `DetailViewModel_Factory` (holding `Provider`s for the graph parameters) plus an implementation of the factory interface that calls `factory.get(articleId)`.
4. The **factory interface** is what gets a binding. Injecting `DetailViewModel` directly is a compile error; injecting `DetailViewModel.Factory` works.
5. Same-typed assisted parameters must be disambiguated with `@Assisted("name")` on both the constructor and the factory method — otherwise the processor cannot map them positionally with confidence.

### 5 · Example

The ViewModel case, with `SavedStateHandle` for state Android can restore *and* an assisted argument for the runtime value:

```kotlin
@HiltViewModel(assistedFactory = DetailViewModel.Factory::class)
class DetailViewModel @AssistedInject constructor(
    private val repository: ArticleRepository,      // from the graph
    private val savedStateHandle: SavedStateHandle, // from ViewModelComponent
    @Assisted private val articleId: ArticleId,     // from the caller, at runtime
) : ViewModel() {

    // SavedStateHandle survives process death; the assisted arg does not.
    private val isExpanded = savedStateHandle.getStateFlow(KEY_EXPANDED, false)

    val uiState: StateFlow<DetailUiState> =
        combine(repository.article(articleId), isExpanded, ::DetailUiState)
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), DetailUiState.Loading)

    fun toggle() = savedStateHandle.set(KEY_EXPANDED, !isExpanded.value)

    @AssistedFactory
    interface Factory {
        fun create(articleId: ArticleId): DetailViewModel
    }

    private companion object { const val KEY_EXPANDED = "expanded" }
}
```

```kotlin
// Compose call site. 🟡 Verify the exact hiltViewModel overload against the
// androidx.hilt:hilt-lifecycle-viewmodel-compose version you depend on.
@Composable
fun DetailRoute(articleId: ArticleId) {
    val viewModel = hiltViewModel<DetailViewModel, DetailViewModel.Factory>(
        creationCallback = { factory -> factory.create(articleId) },
    )
    DetailScreen(state = viewModel.uiState.collectAsStateWithLifecycle().value)
}
```

The Worker case, where the runtime arguments come from WorkManager rather than from you:

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,              // supplied by WorkManager
    @Assisted params: WorkerParameters,         // supplied by WorkManager
    private val repository: ArticleRepository,  // supplied by the graph
    @IoDispatcher private val io: CoroutineDispatcher,
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result = withContext(io) {
        runCatching { repository.sync() }
            .fold(onSuccess = { Result.success() }, onFailure = { Result.retry() })
    }
}
```

Plain Dagger, no Hilt — the manual equivalent, to show what is generated:

```kotlin
class ReceiptPrinter @AssistedInject constructor(
    private val formatter: CurrencyFormatter,
    @Assisted("order") private val orderId: OrderId,
    @Assisted("copy") private val copyNumber: Int,   // named: two assisted params could collide
) {
    @AssistedFactory
    interface Factory {
        fun create(
            @Assisted("order") orderId: OrderId,
            @Assisted("copy") copyNumber: Int,
        ): ReceiptPrinter
    }
}

class CheckoutController @Inject constructor(
    private val printerFactory: ReceiptPrinter.Factory,  // the factory is the binding
) {
    fun printReceipt(orderId: OrderId) = printerFactory.create(orderId, copyNumber = 1).print()
}
```

### 6 · ⚠️ Caveats & gotchas

- **`@AssistedInject` types cannot be scoped.** Dagger rejects it, and the reason is semantic: caching an object built from caller arguments would return the wrong object for different arguments.
- **Parameter order matters.** The factory method's assisted parameters must match the constructor's assisted parameters in order and type; adding one to the constructor without updating the factory is a compile error (good), but reordering two same-typed parameters is silently wrong unless they are `@Assisted("named")`.
- **Do not use assisted injection for things `SavedStateHandle` should carry.** Navigation arguments that must survive process death belong in `SavedStateHandle`; an assisted constructor argument is gone after the process is killed and the ViewModel is recreated.
- **Under `@HiltWorker`, only `@Singleton` and unscoped bindings are injectable** — the Worker is created by WorkManager outside any Activity/Fragment lifetime, so narrower scopes have no component to come from.
- **`@AssistedFactory` interfaces must have exactly one abstract method.** A `create()` overload set is a compile error; make two factories, or one method with a sealed parameter.
- **Assisted arguments are strong references.** A factory captured in a long-lived object keeps the graph dependencies alive; construct the object at the point of use.

### 7 · 🧠 Misconceptions

- **"Assisted injection is for dependencies you forgot to bind."** It is for values that *cannot* be graph values — IDs, user input, framework-supplied parameters. A missing binding should be fixed by adding the binding.
- **"`@Assisted` and `SavedStateHandle` do the same thing."** `SavedStateHandle` is persistent, process-death-surviving, key-value state provided by the `ViewModelComponent`. `@Assisted` is a plain constructor argument that exists only in memory.
- **"You must choose between them."** The common shape uses both, as in the example above: the assisted argument identifies the entity; the handle carries restorable UI state.
- **"Hilt ViewModels cannot take runtime arguments."** They can, via `@HiltViewModel(assistedFactory = …)` — a comparatively recent addition; before it, teams passed arguments through `SavedStateHandle` or wrote custom factories.

### 8 · ✅❌ Pros & cons

| Axis | Assisted injection | Hand-written factory |
|---|---|---|
| Boilerplate | ✅ One interface; the implementation is generated | ❌ One class per type, updated on every constructor change |
| Refactor safety | ✅ Constructor changes fail the build at the factory | ❌ Silent drift until someone reads it |
| Scoping | ❌ Not allowed (by design) | 🟠 Possible, and usually a bug |
| Generated code | ❌ One extra factory implementation class per type | ✅ None |
| Compose/Navigation integration | 🟠 Needs the right `hiltViewModel` overload or an entry point | 🟠 Needs a custom `ViewModelProvider.Factory` |
| Readability at the call site | ✅ `factory.create(orderId)` reads like a constructor | ✅ Identical |

### 9 · 🎯 When to use / avoid

| Situation | Use | Instead of |
|---|---|---|
| ViewModel needs a navigation-supplied ID | `SavedStateHandle` if it must survive process death; assisted if it is a live object | Binding the ID in a module |
| Worker needs graph dependencies | `@HiltWorker` + `@AssistedInject` | `WorkerFactory` written by hand |
| Object needs a `Fragment`/`View` reference | Assisted parameter | Injecting a `Fragment` into an app-scoped object |
| Every instance takes the same arguments | ❌ Not assisted | Plain `@Inject` with a bound dependency |
| The "argument" is a config value | ❌ Not assisted | `@Qualifier` + `@Provides` |
| Many different runtime shapes | 🟠 Consider a sealed parameter type | Five overloaded factory methods (illegal anyway) |

### 10 · 🔍 How to observe it

- Read `DetailViewModel_Factory.java` in `build/generated/ksp/`: the graph parameters are `Provider` fields, the assisted ones are method parameters of `get(…)`. The split is explicit in the generated signature.
- Unit-test the factory contract without Android: `DetailViewModel.Factory` is an interface, so a fake implementation returning a stub ViewModel proves the call site works.
- For Workers, `TestListenableWorkerBuilder<SyncWorker>(context).setWorkerFactory(hiltWorkerFactory).build()` proves the Hilt factory is actually wired.
- If injection fails at runtime for a Worker, check the manifest first — see [Hilt entry points & integrations](#hilt-entry-points--integrations).

### 11 · 📚 References

- Dagger assisted injection — <https://dagger.dev/dev-guide/assisted-injection>
- Hilt + ViewModel/WorkManager integrations, including assisted ViewModel factories — <https://developer.android.com/training/dependency-injection/hilt-jetpack>

---

## Reading Dagger errors

### 1 · In one line

✅ A Dagger error is a **proof obligation the compiler could not discharge**: read the tag in brackets, jump to the last line (the key it could not satisfy), then read upward to see who asked for it.

### 2 · The problem it solves

The compile-time guarantee is only useful if the failure is actionable. Dagger's errors are verbose because they print the full dependency path — which is exactly the information you need, and exactly what a runtime `NoSuchElementException` from a service locator cannot give you. The skill is knowing which line to read first.

### 3 · Why it was designed this way

Dagger tags each error class (`[Dagger/MissingBinding]`, `[Dagger/DuplicateBindings]`, `[Dagger/IncompatiblyScopedBindings]`, `[Dagger/DependencyCycle]`) so the failure mode is identifiable before you read the body, and prints the *request chain* rather than only the failing node, because in a large graph the same missing key is usually requested from several places and the chain tells you which component boundary is wrong.

### 4 · 🏗️ How it works internally

Errors map one-to-one onto the validation phases described in [Dagger's compile-time graph](#daggers-compile-time-graph): resolution failure ⇒ missing binding; key collision ⇒ duplicate; scope-compatibility check ⇒ incompatibly scoped; cycle detection ⇒ dependency cycle; declaration validation ⇒ `@Binds` signature errors. The printed chain is the resolution stack at the moment the phase failed, unwound from the entry point.

---

**Error 1 — `[Dagger/MissingBinding]`.** The most common by a wide margin.

```text
error: [Dagger/MissingBinding] com.example.data.ArticleApi cannot be provided
       without an @Provides-annotated method.

    com.example.data.ArticleApi is injected at
        com.example.data.OfflineFirstArticleRepository(api, …)
    com.example.data.ArticleRepository is injected at
        com.example.feed.FeedViewModel(repository, …)
    com.example.feed.FeedViewModel is injected at
        com.example.feed.FeedViewModel_HiltModules.BindsModule.binds(vm)
```

| Line | What it tells you |
|---|---|
| Line 1 | **The root cause**: key `ArticleApi` has no binding. Note the phrase "without an `@Provides`-annotated method" — Dagger is saying it found no `@Inject` constructor either. |
| "is injected at `OfflineFirstArticleRepository(api, …)`" | The immediate consumer, and the *parameter name* — `api` — so you can find it instantly. |
| Each line upward | One more step toward the entry point. |
| Last line | The entry point: a Hilt ViewModel binding, so this graph is `ViewModelComponent` and its ancestors. |

**Cause:** `ArticleApi` is a Retrofit interface — no constructor to inject. **Fix:** add `@Provides fun articleApi(retrofit: Retrofit): ArticleApi = retrofit.create(ArticleApi::class.java)` to a module installed in `SingletonComponent` (an ancestor of `ViewModelComponent`, so it is visible). If the binding already exists, the real cause is one of: the module is `@InstallIn`ed in a component that is *not* an ancestor of the requesting one, the qualifier does not match, or the module lives in a Gradle module that `:app` does not depend on.

---

**Error 2 — `[Dagger/DuplicateBindings]`.**

```text
error: [Dagger/DuplicateBindings] com.example.data.ArticleRepository is bound
       multiple times:
    @Binds com.example.data.ArticleRepository
        com.example.data.RepositoryModule.bindRepository(OfflineFirstArticleRepository)
    @Provides com.example.data.ArticleRepository
        com.example.debug.DebugRepositoryModule.fakeRepository()
```

**Cause:** two modules bind the same key into the same component — typically a debug/flavour module installed alongside the production one, or two teams binding an unqualified common type. **Fix (pick one):** qualify one of them (`@DebugOnly`); make the debug module a `@TestInstallIn(replaces = [RepositoryModule::class])` for tests; or move the debug binding into a `debug` source set so the two never compile together. Never "fix" it by deleting the binding a colleague needed.

---

**Error 3 — `[Dagger/IncompatiblyScopedBindings]`.**

```text
error: [Dagger/IncompatiblyScopedBindings] @Singleton component
       com.example.App_HiltComponents.SingletonC may not reference bindings
       with different scopes:
    @dagger.hilt.android.scopes.ActivityScoped
        com.example.checkout.CheckoutDraft
```

**Cause:** a module installed in `SingletonComponent` declares an `@ActivityScoped` binding, or a `@Singleton` class depends on an Activity-scoped one. The rule is one-directional — long-lived may not reference short-lived — because that reference is the definition of a leak. **Fix:** decide which lifetime is correct. If the object really is per-Activity, move the module to `@InstallIn(ActivityComponent::class)` and make its consumers Activity-scoped too. If it really is app-wide, remove the `@ActivityScoped` annotation and any `Activity` dependency it has.

---

**Error 4 — `[Dagger/DependencyCycle]`.**

```text
error: [Dagger/DependencyCycle] Found a dependency cycle:
    com.example.auth.TokenRefresher is injected at
        com.example.net.AuthInterceptor(refresher)
    com.example.net.AuthInterceptor is injected at
        com.example.net.NetworkModule.okHttp(…, interceptor)
    okhttp3.OkHttpClient is injected at
        com.example.auth.TokenRefresher(client)
    …
```

**Cause:** A needs B needs A. Here the refresher needs an HTTP client and the client needs the refresher's interceptor. **Fix, in order of preference:** (1) break the ownership — give `TokenRefresher` a separate, interceptor-free `OkHttpClient` (this is also correct behaviour: refresh calls must not recurse through the auth interceptor); (2) defer one edge with `Provider<T>` or `Lazy<T>`, which Dagger accepts as breaking the cycle; (3) extract the shared state into a third object both depend on. Option 2 alone leaves the cycle in your design.

---

**Error 5 — `@Binds` signature error.**

```text
error: @Binds methods must have only one parameter whose type is assignable
       to the return type
    @Binds abstract fun repository(
        impl: OfflineFirstArticleRepository, cache: MemoryCache): ArticleRepository
```

**Cause:** almost always an attempt to put *logic* in a `@Binds` method — extra parameters, or a return type the parameter does not implement (a forgotten `: ArticleRepository` on the implementation class). Related messages: "@Binds methods must be abstract" (you gave it a body, or the module is a `class`), and "@Module … has non-static, non-abstract method" (mixing `@Binds` with instance `@Provides`). **Fix:** if you need logic, it is a `@Provides` in an `object` module. If you do not, make the method abstract, single-parameter, and check that the parameter type actually implements the return type.

### 5 · Example

```kotlin
// 🔴 Compiles in isolation; fails the graph with MissingBinding, because
// @InstallIn puts this binding in a component the requester cannot see.
@Module
@InstallIn(ActivityComponent::class)          // visible only to Activities and below
object AnalyticsModule {
    @Provides fun tracker(): AnalyticsTracker = FirebaseAnalyticsTracker()
}

class SyncWorker @AssistedInject constructor(
    @Assisted ctx: Context,
    @Assisted params: WorkerParameters,
    private val tracker: AnalyticsTracker,    // Workers live in SingletonComponent
) : CoroutineWorker(ctx, params)
```

```kotlin
// 🟢 Install at the lifetime that covers every consumer. Descendants can always
// see ancestors' bindings; the reverse is never true.
@Module
@InstallIn(SingletonComponent::class)
object AnalyticsModule {
    @Provides @Singleton fun tracker(): AnalyticsTracker = FirebaseAnalyticsTracker()
}
```

### 6 · ⚠️ Caveats & gotchas

- **The first error is the only one worth reading.** One missing key can produce dozens of downstream errors; fix the top one and rebuild.
- **Qualifiers are printed but easy to skim past.** `@IoDispatcher CoroutineDispatcher cannot be provided` means the qualified key is missing — an unqualified binding does not satisfy it.
- **Under Hilt, the failing component name is generated** (`App_HiltComponents.SingletonC`, `…ViewModelC`). That suffix tells you which lifetime the request came from, which is usually the fastest way to spot a wrong `@InstallIn`.
- **`kotlinc` may report the KSP failure without the Dagger message body in some Gradle configurations.** Re-run with `--info`, or look in `build/reports/`, before concluding the error is unhelpful.
- **A missing binding after adding a Gradle module is usually a classpath problem, not a graph problem.** `implementation` hides the module's bindings from `:app`'s aggregation in some setups; check with `./gradlew :app:dependencies`.
- **KAPT and KSP disagree about types generated by the other.** If a binding depends on a type generated by a KAPT-only processor, Dagger KSP may report it missing. Keep a module's processors on one backend.

### 7 · 🧠 Misconceptions

- **"The error is at the bottom."** In the `MissingBinding` format the *root cause is the first line*; the chain below it is context. In `DependencyCycle` the whole chain matters.
- **"Adding `@Inject` to the interface will fix it."** You cannot construct an interface. The fix is `@Binds`, `@Provides`, or an `@Inject` constructor on the concrete class.
- **"A duplicate binding means someone made a mistake."** Often both bindings are intentional and the mistake is the missing qualifier or the missing `replaces =` in a test module.
- **"Dagger errors are unreadable."** They are long, and they are mechanical. Every one of the five above is fixable from the message alone once you know which line is the cause.

### 8 · ✅❌ Pros & cons

| Aspect | Reality |
|---|---|
| Error content | ✅ Full request chain with parameter names — strictly more than any runtime DI failure gives you |
| Error timing | ✅ Build, not runtime, so it never reaches a user |
| Signal-to-noise | ❌ One root cause can print pages; multi-module builds print generated component names |
| Learnability | 🟠 Five error shapes cover the overwhelming majority; after that it is pattern matching |
| IDE support | 🟠 Android Studio navigates Dagger bindings; the gutter icons help, generated names still leak into messages |
| Cost of the guarantee | ❌ You pay for it on every build, including the ones with no DI changes |

### 9 · 🎯 When to use / avoid

| Symptom | Do this | Not this |
|---|---|---|
| `MissingBinding` on your own class | Add `@Inject constructor` | `@Provides` returning `Foo()` |
| `MissingBinding` on an interface | `@Binds` in a module installed at the right lifetime | Making the class concrete |
| `MissingBinding` on a third-party type | `@Provides` in an `object` module | Wrapping it in a class you can annotate, just to avoid a module |
| `DuplicateBindings` in tests | `@TestInstallIn(replaces = …)` or `@UninstallModules` | Deleting the production binding |
| `IncompatiblyScopedBindings` | Move the binding to the correct component | Removing the scope annotation to make it compile |
| `DependencyCycle` | Redesign ownership | `Provider` as a first resort |
| Error mentions a generated `Hilt_*`/`*_HiltComponents` name | Read it as "which lifetime asked" | Searching your source for that class |

### 10 · 🔍 How to observe it

- `./gradlew :app:kspDebugKotlin --info 2>&1 | Select-String -Pattern "Dagger/" -Context 0,12` prints each tagged error with its chain.
- Add `-PkspVerbose=true`-style processor logging only when stuck; the default output is usually complete.
- When a binding "should" exist, search generated sources: `rg -l "ArticleApi" app/build/generated/ksp/` shows whether the processor ever saw a factory for it.
- `./gradlew :app:dependencies --configuration debugCompileClasspath` confirms the module carrying the binding is actually on the compile classpath.

### 11 · 📚 References

- Dagger users guide — <https://dagger.dev/dev-guide/>
- Dagger KSP, and the KAPT→KSP migration note — <https://dagger.dev/dev-guide/ksp>

---

## Hilt's component hierarchy

### 1 · In one line

✅ Hilt replaces hand-written components with a fixed tree — `SingletonComponent` → `ActivityRetainedComponent` → (`ViewModelComponent` | `ActivityComponent` → `FragmentComponent` → `ViewWithFragmentComponent`, plus `ViewComponent`), with `ServiceComponent` as a second child of the root — each with a matching scope and an Android lifetime it is created and destroyed with.

### 2 · The problem it solves

Every plain-Dagger Android app wrote the same components: an app component, an Activity subcomponent, a Fragment subcomponent, plus the plumbing to create and destroy them at the right lifecycle callbacks and to survive configuration changes. It was mechanical, subtly wrong in most apps (retained scope was frequently missing or leaked), and made every codebase's DI setup different. Hilt standardises the tree so the interesting question becomes "which lifetime does this object belong to", not "how do I build a component".

### 3 · Why it was designed this way

The tree mirrors *Android's* object lifetimes, not an abstract DI hierarchy. `ActivityRetainedComponent` exists because `ViewModel`s survive configuration changes while `Activity` instances do not — it is the graph's representation of the retained-instance concept. `ViewModelComponent` is a child of the retained component rather than of `ActivityComponent` for exactly that reason: a ViewModel must not be able to reach an `Activity`.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TD
  S["SingletonComponent · @Singleton<br/>Application.onCreate → process death"]
  AR["ActivityRetainedComponent · @ActivityRetainedScoped<br/>survives configuration change"]
  SV["ServiceComponent · @ServiceScoped<br/>Service.onCreate → onDestroy"]
  VM["ViewModelComponent · @ViewModelScoped<br/>ViewModel created → cleared"]
  A["ActivityComponent · @ActivityScoped<br/>Activity.onCreate → onDestroy"]
  F["FragmentComponent · @FragmentScoped<br/>Fragment.onAttach → onDestroy"]
  V["ViewComponent · @ViewScoped"]
  VWF["ViewWithFragmentComponent · @ViewScoped<br/>needs @WithFragmentBindings"]
  S --> AR
  S --> SV
  AR --> VM
  AR --> A
  A --> F
  A --> V
  F --> VWF
```

| Component | Scope | Created at | Destroyed at | Default bindings it adds |
|---|---|---|---|---|
| `SingletonComponent` | `@Singleton` | `Application#onCreate()` | process destroyed | `Application`, `@ApplicationContext Context` |
| `ActivityRetainedComponent` | `@ActivityRetainedScoped` | `Activity#onCreate()` | `Activity#onDestroy()` — but **survives configuration changes** | `Application` |
| `ViewModelComponent` | `@ViewModelScoped` | `ViewModel` created | `ViewModel` destroyed | `SavedStateHandle` |
| `ActivityComponent` | `@ActivityScoped` | `Activity#onCreate()` | `Activity#onDestroy()` | `Activity`, `@ActivityContext Context` |
| `FragmentComponent` | `@FragmentScoped` | `Fragment#onAttach()` | `Fragment#onDestroy()` | `Fragment` |
| `ViewComponent` | `@ViewScoped` | `View#super()` | `View` destroyed | `View` |
| `ViewWithFragmentComponent` | `@ViewScoped` | `View#super()` | `View` destroyed | `View`, `Fragment` |
| `ServiceComponent` | `@ServiceScoped` | `Service#onCreate()` | `Service#onDestroy()` | `Service` |

The visibility rule follows from the tree: a binding in a child may depend on anything in an ancestor; nothing may depend on a descendant. So a `@Singleton` repository cannot take an `Activity`, and a `@ViewModelScoped` object cannot take a `Fragment` — the compiler enforces it.

> `ActivityRetainedComponent` is created at `Activity#onCreate()` and destroyed at `Activity#onDestroy()` as Dagger's table states, with the crucial qualifier that it is *retained across configuration changes* — it is backed by the same retained-instance mechanism as `ViewModel`, so a rotation does not recreate it.

### 5 · Example

```kotlin
// 🔴 Wrong lifetime three times over.
@Module
@InstallIn(SingletonComponent::class)
object BadModule {
    @Provides @ActivityScoped                        // scope ≠ component: build error
    fun formatter(@ActivityContext ctx: Context) = Formatter(ctx)  // and it would leak
}

@Singleton
class NavigationTracker @Inject constructor(
    private val activity: Activity,                  // app-scoped object holding an Activity
)
```

```kotlin
// 🟢 Each object at the lifetime its state actually has.

// Process-wide: no Android lifecycle references at all.
@Module
@InstallIn(SingletonComponent::class)
object DataModule {
    @Provides @Singleton
    fun database(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "articles.db").build()
}

// Shared by every ViewModel of one Activity task, surviving rotation:
// the checkout basket the user is filling in.
@ActivityRetainedScoped
class CheckoutSession @Inject constructor()

// Per-ViewModel state: dies when the ViewModel is cleared.
@ViewModelScoped
class FeedPagingCache @Inject constructor()

// Per-Activity, and legitimately holds an Activity Context.
@Module
@InstallIn(ActivityComponent::class)
object ActivityModule {
    @Provides @ActivityScoped
    fun snackbarHost(@ActivityContext context: Context): SnackbarHost = SnackbarHost(context)
}
```

### 6 · ⚠️ Caveats & gotchas

- **`@ActivityRetainedScoped` is the one people forget.** State that must survive rotation but die with the screen has no other correct home; using `@Singleton` instead is the single most common source of "stale state after leaving and re-entering a flow".
- **A new `Activity` instance means a new `ActivityComponent`** — but the *same* `ActivityRetainedComponent` across a configuration change. Objects in the two components have visibly different behaviour after a rotation.
- **Every Fragment instance gets its own `FragmentComponent`.** `@FragmentScoped` does not mean "shared by all fragments".
- **`ViewWithFragmentComponent` requires `@WithFragmentBindings` on the `@AndroidEntryPoint` View**; without it, a custom View inside a Fragment gets `ViewComponent` and cannot see `Fragment` bindings.
- **`ServiceComponent` is a direct child of `SingletonComponent`.** A Service cannot see Activity or ViewModel bindings — relevant for foreground services that "just need the same object the screen uses". That object belongs in `SingletonComponent`.
- **Custom components are possible (`@DefineComponent`) but rarely worth it.** They cannot be inserted arbitrarily into the tree and they lose the automatic lifecycle management that is Hilt's entire value.

### 7 · 🧠 Misconceptions

- **"`ViewModelComponent` is a child of `ActivityComponent`."** It is a child of `ActivityRetainedComponent`. If it were a child of `ActivityComponent`, a ViewModel could depend on an `Activity` — the exact leak ViewModels exist to prevent.
- **"`ActivityRetainedComponent` and `ViewModelComponent` are the same thing."** The retained component is shared by *all* ViewModels of that Activity; each ViewModel gets its own `ViewModelComponent`. Sharing state between two ViewModels of one screen is `@ActivityRetainedScoped`, not `@ViewModelScoped`.
- **"`@Singleton` means it exists for the app."** It exists for the `SingletonComponent` instance. In an instrumented test suite each test creates one, which is what makes Hilt tests isolated.
- **"Hilt hides Dagger."** It generates Dagger components. Every Dagger concept — keys, scopes, multibindings, subcomponents — applies unchanged; you just do not write the component classes.

### 8 · ✅❌ Pros & cons

| Axis | Hilt's fixed hierarchy |
|---|---|
| Correctness | ✅ Retained scope, ViewModel isolation and context qualifiers are right by construction |
| Consistency | ✅ Every Hilt codebase has the same shape; onboarding cost drops sharply |
| Flexibility | ❌ You cannot restructure the tree; custom components attach only at defined points |
| Non-Android graphs | ❌ Pure-JVM or KMP modules get nothing from it |
| Build time | ❌ Aggregation across modules; see [Multi-module Hilt at scale](#multi-module-hilt-at-scale) |
| Memory discipline | 🟠 Makes the right thing easy, but `@Singleton` is still one keystroke away |

### 9 · 🎯 When to use / avoid

| State you are placing | Component | Not |
|---|---|---|
| Database, HTTP client, settings store | `SingletonComponent` | Activity-scoped, recreated per screen |
| Multi-step flow state surviving rotation | `ActivityRetainedComponent` | `SingletonComponent` cleared by hand |
| One ViewModel's paging/scroll cache | `ViewModelComponent` | `ActivityRetainedComponent` |
| Snackbar host, dialog manager, `Activity`-context objects | `ActivityComponent` | Anything above it |
| Fragment-specific presenter | `FragmentComponent` | `ActivityComponent`, which outlives the Fragment |
| Foreground-service state | `ServiceComponent` | `ActivityComponent` — not an ancestor |
| A lifetime Android does not have | 🟠 `@DefineComponent`, reluctantly | Inventing a scope with no component |

### 10 · 🔍 How to observe it

- Read the generated tree: `app/build/generated/ksp/debug/java/**/App_HiltComponents.java` contains one nested interface per component, and the nesting *is* the hierarchy.
- Log identity across a rotation: inject the same `@ActivityRetainedScoped` object in two ViewModels and print `System.identityHashCode(it)` — identical before and after rotation, different after finishing the Activity.
- LeakCanary after rotation: a retained `Activity` almost always means a binding scoped above `ActivityComponent` captured it.
- `adb shell dumpsys meminfo <package>` before and after repeatedly entering/leaving a flow shows whether component-scoped objects are actually being released.

### 11 · 📚 References

- Hilt component hierarchy, lifetimes and default bindings — <https://dagger.dev/hilt/components>
- Dependency injection with Hilt (Android guide) — <https://developer.android.com/training/dependency-injection/hilt-android>

---

## Hilt's bytecode transform

### 1 · In one line

✅ `@AndroidEntryPoint` generates a `Hilt_MainActivity` superclass containing the injection logic, and the **Hilt Gradle plugin rewrites your compiled class to extend it** — which is why your source can still say `class MainActivity : ComponentActivity()` while the runtime hierarchy is `MainActivity → Hilt_MainActivity → ComponentActivity`.

### 2 · The problem it solves

Member injection into Android classes has to happen at a precise moment: after the framework constructs the object, before your code uses the injected fields — `Activity#onCreate` after `super.onCreate()`, `Fragment#onAttach`, `Service#onCreate`, `View`'s constructor chain. Plain Dagger made you write that plumbing by hand in every entry point (`(application as MyApp).component.inject(this)`), and get the ordering right in every one. Hilt generates it. But generated code can only run if it is in the inheritance chain, and *you* wrote the class declaration — so early Hilt required you to type `: Hilt_MainActivity()` in source, which broke IDE completion before the first successful build and made the generated name part of your API.

### 3 · Why it was designed this way

The Gradle plugin performs the transformation on compiled bytecode, so source stays clean and refactorable while the generated superclass still executes. The trade-off is honest: a build-plugin dependency, and a class hierarchy at runtime that does not match the source. Google chose that because the alternative — an unreadable `Hilt_` prefix in every Android class declaration — hurt every day, while the plugin hurts only when it is missing.

### 4 · 🏗️ How it works internally

For an `@AndroidEntryPoint class MainActivity : ComponentActivity()`:

1. The Hilt processor generates `Hilt_MainActivity extends ComponentActivity`. It holds a `ActivityComponentManager`, overrides the relevant lifecycle callback, obtains the `ActivityComponent` from the parent (`ActivityRetainedComponent`, itself obtained from the `Application`), and calls the generated `MainActivity_MembersInjector` — guarded so it runs exactly once.
2. It also generates `MainActivity_GeneratedInjector`, an `@EntryPoint`-style interface installed in `ActivityComponent`, which is how the component knows how to inject this class.
3. The Gradle plugin's ASM transform rewrites `MainActivity`'s compiled superclass reference from `ComponentActivity` to `Hilt_MainActivity`, and rewrites `super.…()` call sites accordingly.
4. `@HiltAndroidApp` does the same for `Application`, and additionally triggers generation of the root: `App_HiltComponents` (all component interfaces) and `Hilt_App`, which creates `SingletonComponent` lazily on first access and injects the `Application` in `onCreate()`.

```text
Source you write                Runtime hierarchy after the transform
────────────────────            ──────────────────────────────────────
MainActivity                    MainActivity
  : ComponentActivity             : Hilt_MainActivity        (generated)
                                    : ComponentActivity

Lifecycle:
  Activity#onCreate()
    → Hilt_MainActivity.onCreate()
        → componentManager().generatedComponent()   // build/obtain ActivityComponent
        → MainActivity_MembersInjector.injectMembers(this)   // @Inject fields set
    → your onCreate() body runs with fields populated
```

### 5 · Example

```kotlin
// 🔴 Fields used before injection has happened.
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var analytics: AnalyticsTracker

    // Field initialisers and the constructor run BEFORE the generated
    // superclass injects. This throws UninitializedPropertyAccessException.
    private val sessionId = analytics.newSessionId()

    override fun onCreate(savedInstanceState: Bundle?) {
        analytics.screenView("main")   // also too early: super.onCreate() not called yet
        super.onCreate(savedInstanceState)
    }
}
```

```kotlin
// 🟢 Injection happens inside super.onCreate(); use fields only after it.
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var analytics: AnalyticsTracker

    private val viewModel: FeedViewModel by viewModels()   // Hilt's factory is used automatically

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)     // <- generated Hilt superclass injects here
        analytics.screenView("main")
        setContent { FeedRoute(viewModel) }
    }
}

@HiltAndroidApp
class NewsApp : Application() {
    @Inject lateinit var initializers: Set<@JvmSuppressWildcards AppInitializer>

    override fun onCreate() {
        super.onCreate()                       // SingletonComponent built, fields injected
        initializers.forEach { it.initialize() }
    }
}
```

```kotlin
// build.gradle.kts — the transform is the plugin's job, so the plugin is not optional.
plugins {
    id("com.google.devtools.ksp")
    id("com.google.dagger.hilt.android")
}

dependencies {
    implementation("com.google.dagger:hilt-android:2.57.1")
    ksp("com.google.dagger:hilt-android-compiler:2.57.1")
}
```

### 6 · ⚠️ Caveats & gotchas

- **Missing plugin in a module that has `@AndroidEntryPoint` classes** produces errors that name a generated class — "cannot find symbol `Hilt_MainActivity`" or a complaint that the class does not extend the expected base. The fix is always "apply the Hilt Gradle plugin in *that* module", never "write the generated name in source".
- **The plugin must be applied to every Android module with entry points**, not just `:app`. A `:feature:*` module with `@AndroidEntryPoint` Fragments needs it too.
- **The transform runs on your bytecode**, so other bytecode-rewriting plugins (coverage, tracing, some obfuscators) can interact with it. When a stack trace shows a `Hilt_*` frame you did not write, that is expected, not corruption.
- **Constructor and field initialisers run before injection.** Any use of an `@Inject lateinit var` outside a lifecycle callback is a crash waiting for a slow device.
- **`@AndroidEntryPoint` requires the *enclosing* entry point to be annotated too.** An `@AndroidEntryPoint` Fragment inside a non-annotated Activity fails at runtime, because the Fragment's component comes from the Activity's.
- **The plugin's `enableAggregatingTask` and related options change task wiring**; if a CI build behaves differently from a local one, compare the Hilt plugin configuration first.

### 7 · 🧠 Misconceptions

- **"Hilt uses runtime reflection to inject Activities."** It does not. The lookup is `generatedComponent()` on a manager object, and the injection is a generated `injectMembers` call — plain method calls.
- **"The bytecode transform is what makes Hilt work."** The *processor* makes Hilt work; the transform is a developer-experience feature that removes `: Hilt_MainActivity()` from your source. Hilt still functions if you extend the generated class manually — that is exactly what it did before the plugin.
- **"`@AndroidEntryPoint` creates a component per Activity class."** It creates a component per Activity *instance*, from the parent `ActivityRetainedComponent`.
- **"`@HiltAndroidApp` builds the whole graph in `onCreate`."** It builds the component *object*; scoped bindings are still constructed lazily on first request. What costs time at startup is whatever your `Application.onCreate` then asks for.

### 8 · ✅❌ Pros & cons

| Axis | With the Gradle plugin | Without it (manual superclass) |
|---|---|---|
| Source cleanliness | ✅ Normal Android base classes | ❌ `: Hilt_MainActivity()` everywhere |
| IDE experience | ✅ Completion works before first successful build | ❌ Red source until generation succeeds |
| Refactoring | ✅ Rename/move works normally | ❌ Generated names are part of your source |
| Build pipeline | ❌ An extra bytecode transform per module | ✅ One less moving part |
| Debuggability | 🟠 Stack traces contain `Hilt_*` frames | 🟠 Same frames, but you wrote them |
| Failure mode when misconfigured | ❌ Errors mention classes you never wrote | ✅ Obvious missing-class error |

### 9 · 🎯 When to use / avoid

| Situation | Do | Not |
|---|---|---|
| Any Android module with `@AndroidEntryPoint` | Apply `com.google.dagger.hilt.android` | Rely on `:app`'s plugin |
| Pure Kotlin/JVM module with only `@Module`s | Only the KSP `hilt-compiler` dependency is needed | Applying the Android plugin |
| Custom `View` needing Fragment bindings | `@AndroidEntryPoint` + `@WithFragmentBindings` | Injecting the Fragment manually |
| Class Android creates that Hilt does not support | `@EntryPoint` + `EntryPointAccessors` | Faking an `@AndroidEntryPoint` |
| You need to see injected fields in the constructor | ❌ Impossible — redesign | Moving logic into a lifecycle callback is the fix |

### 10 · 🔍 How to observe it

- Prove the rewrite at runtime: `Log.d("Hilt", javaClass.superclass.name)` in `onCreate` prints `…Hilt_MainActivity`, not `androidx.activity.ComponentActivity`.
- Read `app/build/generated/ksp/debug/java/**/Hilt_MainActivity.java` — the injection call site is a handful of lines.
- Inspect the transformed class: APK Analyzer → `classes.dex` → your Activity → the superclass shown is the generated one.
- Remove the plugin in a scratch branch and read the error once; recognising it later saves an hour.

### 11 · 📚 References

- Dependency injection with Hilt — plugin setup, `@HiltAndroidApp`, `@AndroidEntryPoint` — <https://developer.android.com/training/dependency-injection/hilt-android>
- Hilt components — <https://dagger.dev/hilt/components>

---

## Hilt entry points & integrations

### 1 · In one line

✅ `@EntryPoint` + `EntryPointAccessors` is the sanctioned escape hatch for classes Hilt cannot inject (`ContentProvider`s, `androidx.startup` initialisers, legacy code); `@HiltViewModel` and `@HiltWorker` are the Jetpack integrations — and `@HiltWorker` only works if the `Application` provides the factory **and** the manifest's default WorkManager initialiser is removed.

### 2 · The problem it solves

Some objects are constructed by the platform before, or outside, anything Hilt controls: a `ContentProvider` runs before `Application.onCreate()`, an `androidx.startup.Initializer` runs inside `InitializationProvider`, a `BroadcastReceiver` registered in the manifest may be instantiated in a fresh process, and third-party SDK callbacks hand you objects you never construct. Without an escape hatch, teams reintroduce a global singleton and lose everything DI gave them. `@EntryPoint` gives them a typed, component-scoped, compile-checked door instead.

### 3 · Why it was designed this way

An entry point is deliberately shaped like a service locator, because that is the only thing that works when you cannot control construction — but it is a *typed* locator: the interface declares exactly what may be pulled out, it is installed in a specific component so the lifetime is explicit, and a missing binding is still a compile error. The restriction is social, not technical: keep entry points at the edges.

### 4 · 🏗️ How it works internally

- `@EntryPoint interface Foo` + `@InstallIn(SingletonComponent::class)` makes the processor add `Foo`'s methods to the generated component interface.
- `EntryPointAccessors.fromApplication(context, Foo::class.java)` casts the `Application` to `GeneratedComponentManager`, obtains the `SingletonComponent`, and casts it to `Foo`. Siblings: `fromActivity`, `fromFragment`, `fromView` — each reaching the corresponding component.
- `@HiltViewModel` generates a `@Binds @IntoMap @StringKey("…")` contribution into `ViewModelComponent`'s map, which `HiltViewModelFactory` reads. That is the multibinding pattern from [Multibindings](#multibindings), generated for you. `SavedStateHandle` is a default binding of `ViewModelComponent`, sourced from the ViewModel creation extras.
- `@HiltWorker` generates a `@Binds @IntoMap @StringKey("com.example.SyncWorker")` entry mapping the worker class name to its `@AssistedFactory`. `HiltWorkerFactory` looks the worker up by class name at runtime and calls the assisted factory. WorkManager only consults that factory if your `Configuration` supplies it.

### 5 · Example

```kotlin
// 🔴 The common WorkManager failure: @HiltWorker with the default initializer
// still in the manifest. WorkManager initializes itself with its default
// factory before your Configuration is ever consulted, then throws when it
// cannot construct a worker whose constructor has extra parameters.
@HiltWorker
class SyncWorker @AssistedInject constructor(/* … */) : CoroutineWorker(ctx, params)
// Symptom: "Could not instantiate com.example.SyncWorker" / WorkerFactory
// returned null, on a device, only for scheduled work.
```

```kotlin
// 🟢 All three pieces. Miss any one and workers fail at runtime, not at build.

// 1. The worker, with runtime args assisted and graph deps injected.
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val repository: ArticleRepository,
) : CoroutineWorker(appContext, params) {
    override suspend fun doWork(): Result =
        runCatching { repository.sync() }
            .fold(onSuccess = { Result.success() }, onFailure = { Result.retry() })
}

// 2. The Application supplies Hilt's WorkerFactory.
//    WorkManager 2.9+ exposes this as a Kotlin property; older versions
//    override fun getWorkManagerConfiguration().
@HiltAndroidApp
class NewsApp : Application(), Configuration.Provider {
    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .setMinimumLoggingLevel(if (BuildConfig.DEBUG) Log.DEBUG else Log.INFO)
            .build()
}
```

```xml
<!-- 3. Remove WorkManager's default initializer so on-demand initialization
     uses YOUR Configuration. Keep androidx.startup itself if other libraries
     use it: merge the provider and remove only the WorkManager node. -->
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

```kotlin
// @EntryPoint: for a class the platform constructs and Hilt does not manage.
@EntryPoint
@InstallIn(SingletonComponent::class)
interface ImageLoaderEntryPoint {
    fun imageLoader(): ImageLoader
}

// A ContentProvider runs before Application.onCreate(), so it cannot use
// @AndroidEntryPoint — the graph may not exist yet. Resolve lazily, on use.
class ThumbnailProvider : ContentProvider() {
    private val imageLoader: ImageLoader by lazy {
        EntryPointAccessors
            .fromApplication(requireContext(), ImageLoaderEntryPoint::class.java)
            .imageLoader()
    }

    override fun openFile(uri: Uri, mode: String): ParcelFileDescriptor? =
        imageLoader.openThumbnail(uri, mode)

    private fun requireContext(): Context = checkNotNull(context)
    // … remaining ContentProvider overrides
}
```

```kotlin
// @HiltViewModel + SavedStateHandle: the everyday integration.
@HiltViewModel
class FeedViewModel @Inject constructor(
    private val repository: ArticleRepository,
    savedStateHandle: SavedStateHandle,   // default binding of ViewModelComponent
) : ViewModel() {
    private val filter = savedStateHandle.getStateFlow(KEY_FILTER, Filter.All)

    val uiState = filter
        .flatMapLatest { repository.articles(it) }
        .map(FeedUiState::Content)
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), FeedUiState.Loading)

    private companion object { const val KEY_FILTER = "filter" }
}
```

### 6 · ⚠️ Caveats & gotchas

- **`EntryPointAccessors.fromApplication` requires the graph to exist.** Calling it from a `ContentProvider#onCreate` — which runs *before* `Application#onCreate` — is the classic ordering bug. Resolve lazily at first use, as above.
- **`@HiltWorker` supports only `@Singleton` and unscoped bindings.** WorkManager creates workers outside any Activity lifetime, so there is no narrower component available.
- **Removing `androidx.startup`'s provider entirely breaks other libraries that use App Startup.** Merge and remove only the `androidx.work.WorkManagerInitializer` meta-data node unless you are certain nothing else uses it.
- **`Configuration.Provider` changed shape.** WorkManager 2.9 and later expose a `workManagerConfiguration` property in Kotlin; older code overrides `getWorkManagerConfiguration()`. Google's own sample pages still show the older form in places — follow your dependency version, not the snippet.
- **An entry point installed in the wrong component fails at runtime with a `ClassCastException`**, not a compile error: `fromApplication` with an `@InstallIn(ActivityComponent::class)` entry point cannot work, because the application's component is not that interface.
- **`@HiltViewModel` classes must be obtained through the ViewModel APIs** (`by viewModels()`, `hiltViewModel()`). Constructing one directly bypasses the factory and gives you an unmanaged instance with no `SavedStateHandle`.
- **Entry points are invisible to "find usages" on the binding.** A binding used only through an entry point looks unused; do not delete it on that evidence.

### 7 · 🧠 Misconceptions

- **"`@EntryPoint` is a code smell."** It is the documented mechanism for classes outside Hilt's control. The smell is using it *inside* code you do control.
- **"`@HiltViewModel` needs `@Inject` on the class."** It needs `@Inject` on the **constructor**; the annotation on the class is `@HiltViewModel`, and both are required.
- **"`SavedStateHandle` is a Hilt feature."** It is an AndroidX ViewModel feature. Hilt merely makes it an injectable default binding in `ViewModelComponent`.
- **"If `HiltWorkerFactory` is injected, workers will be injected."** Only if WorkManager actually uses your `Configuration` — which requires removing the default initialiser. This is the single most common Hilt+WorkManager bug.
- **"Entry points bypass scoping."** They respect it exactly: `fromActivity` reaches `ActivityComponent`, so an `@ActivityScoped` binding pulled through it is the same instance the Activity's own injections get.

### 8 · ✅❌ Pros & cons

| Mechanism | ✅ | ❌ |
|---|---|---|
| `@EntryPoint` | Typed, component-scoped, compile-checked access from unmanaged classes | It *is* a locator; easy to abuse; wrong component = runtime `ClassCastException` |
| `@HiltViewModel` | Removes the ViewModel factory boilerplate entirely; `SavedStateHandle` for free | Ties the ViewModel to Hilt; direct construction in tests loses the handle unless you pass one |
| `@HiltWorker` | Full DI in Workers with assisted framework parameters | Three-part setup (annotation + `Configuration.Provider` + manifest) with runtime-only failure |
| Compose `hiltViewModel()` | Scopes the ViewModel to the navigation entry automatically | Needs the `androidx.hilt` Compose artifact; assisted overloads vary by version |

### 9 · 🎯 When to use / avoid

| Class | Use | Not |
|---|---|---|
| Activity, Fragment, View, Service, BroadcastReceiver | `@AndroidEntryPoint` | `@EntryPoint` |
| `ContentProvider` | `@EntryPoint`, resolved lazily | `@AndroidEntryPoint` (unsupported; runs too early) |
| `androidx.startup.Initializer` | `@EntryPoint` | A static holder populated in `Application` |
| `ViewModel` | `@HiltViewModel` (+ assisted factory for runtime args) | A hand-written map factory |
| `ListenableWorker` | `@HiltWorker` + factory + manifest edit | `Worker` reading a global |
| A repository in your own code | Constructor injection | `@EntryPoint` — this is the abuse case |
| Java/legacy module you cannot annotate | `@EntryPoint` at the boundary | Rewriting it just to inject it |

### 10 · 🔍 How to observe it

- Verify the WorkManager wiring on-device: `adb shell dumpsys jobscheduler | Select-String <package>` shows scheduled work; a worker that never runs and logs "Could not instantiate" is the manifest/factory bug.
- Confirm your `Configuration` is used: put a log line in the `workManagerConfiguration` getter. If it never prints, WorkManager initialised itself first.
- Merged manifest check: Android Studio → `AndroidManifest.xml` → *Merged Manifest* tab → confirm `androidx.work.WorkManagerInitializer` is absent.
- Count entry points as a health metric: `rg -c "EntryPointAccessors" --type kotlin` — a number that grows means DI is leaking into code you control.

### 11 · 📚 References

- Hilt in other Jetpack libraries — `@HiltViewModel`, `@HiltWorker`, Compose/Navigation — <https://developer.android.com/training/dependency-injection/hilt-jetpack>
- WorkManager custom configuration and on-demand initialization (the manifest `tools:node="remove"` recipe) — <https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration>
- Dagger assisted injection (used by `@HiltWorker`) — <https://dagger.dev/dev-guide/assisted-injection>

---

## Multi-module Hilt at scale

### 1 · In one line

✅ Hilt's cross-module magic is **aggregation**: every `@InstallIn` module in every Gradle module emits metadata that the root component task collects — which is what lets a feature contribute bindings without `:app` knowing it exists, and what puts `:app`'s Hilt task on the build's critical path.

### 2 · The problem it solves

In plain Dagger, a component must list its modules, so `:app` needs a compile dependency on every module that contributes bindings — the exact coupling modularisation exists to remove, and a guaranteed merge conflict on one file. Hilt inverts it: modules declare *where they install themselves*, and the root discovers them.

### 3 · Why it was designed this way

The trade-off is explicit and worth stating in a design review: you buy decoupled contribution with a build-time cost. Because the root component cannot be generated until every contributing module has been processed, `:app`'s Hilt task depends on all of them, and a binding change anywhere invalidates it. Hilt mitigates this with a separate aggregating task so that adding a binding in a leaf module does not force `:app`'s *Kotlin* compilation to rerun from scratch.

### 4 · 🏗️ How it works internally

1. Processing a module annotated `@InstallIn(SingletonComponent::class)` emits a small metadata class into a well-known package (`hilt_aggregated_deps`), recording "this module belongs in this component".
2. The same happens for `@EntryPoint`s, `@AndroidEntryPoint` generated injectors and `@HiltViewModel`/`@HiltWorker` contributions.
3. In the module carrying `@HiltAndroidApp`, the processor scans the compile classpath for all of that metadata and generates `App_HiltComponents` plus the real Dagger components with every discovered module installed.
4. `enableAggregatingTask` moves step 3 into a dedicated Gradle task that consumes only the aggregated metadata, so a leaf-module binding change re-runs the aggregation and component generation but not the whole of `:app`'s Kotlin compilation.

```mermaid
flowchart BT
  N[":core:network<br/>@InstallIn(SingletonComponent)"] --> AGG["aggregated metadata<br/>on the compile classpath"]
  D[":core:database<br/>@InstallIn(SingletonComponent)"] --> AGG
  F1[":feature:feed<br/>@HiltViewModel + @IntoSet"] --> AGG
  F2[":feature:profile<br/>@HiltViewModel + @IntoSet"] --> AGG
  AGG --> ROOT[":app<br/>@HiltAndroidApp → generates the components"]
```

### 5 · Example

Where bindings live in a typical multi-module app:

| Gradle module | Bindings that belong there | Component | Why |
|---|---|---|---|
| `:core:network` | `OkHttpClient`, `Retrofit`, auth interceptor, API interfaces | `SingletonComponent` | Connection pool and cache are process-wide resources |
| `:core:database` | `RoomDatabase`, DAOs | `SingletonComponent` | One database connection per process |
| `:core:datastore` | `DataStore<Preferences>`, settings | `SingletonComponent` | Single writer per file is a hard requirement |
| `:core:data` | Repository `@Binds`, sync scheduler | `SingletonComponent` | Single source of truth |
| `:core:common` | Dispatcher qualifiers, `Clock`, app `CoroutineScope` | `SingletonComponent` | Cross-cutting policy, one definition |
| `:feature:*` | Feature ViewModels (`@HiltViewModel`), feature-only use cases, `@IntoSet` contributions | `ViewModelComponent` / `SingletonComponent` | Owned and changed by the feature team |
| `:app` | `@HiltAndroidApp`, app-level overrides, `WorkerFactory` wiring | root | The composition root, and nothing else |

```kotlin
// :core:common — one definition of cross-cutting policy, visible everywhere.
@Module
@InstallIn(SingletonComponent::class)
object CoroutinesModule {
    @Provides @IoDispatcher fun io(): CoroutineDispatcher = Dispatchers.IO
    @Provides @DefaultDispatcher fun default(): CoroutineDispatcher = Dispatchers.Default

    @Provides @Singleton @ApplicationScope
    fun applicationScope(@DefaultDispatcher d: CoroutineDispatcher): CoroutineScope =
        CoroutineScope(SupervisorJob() + d)
}
```

```kotlin
// :core:data — the interface lives in :core:data (or :domain), the
// implementation is internal. Consumers depend on the abstraction only.
@Module
@InstallIn(SingletonComponent::class)
internal interface DataBindings {
    @Binds fun articleRepository(impl: OfflineFirstArticleRepository): ArticleRepository
}
```

```kotlin
// :feature:feed — adding this module to the app requires ZERO edits in :app
// beyond the Gradle dependency: the ViewModel binding and the FeatureEntry
// contribution are discovered by aggregation.
@HiltViewModel
class FeedViewModel @Inject constructor(
    private val repository: ArticleRepository,
    savedStateHandle: SavedStateHandle,
) : ViewModel()

@Module
@InstallIn(SingletonComponent::class)
internal interface FeedContributions {
    @Binds @IntoSet fun entry(impl: FeedFeatureEntry): FeatureEntry
}
```

What actually changes when you add `:feature:settings`:

1. `settings/build.gradle.kts` — apply the Hilt plugin and the KSP compiler.
2. `:app/build.gradle.kts` — one `implementation(project(":feature:settings"))` line, needed only so the module is on the runtime/compile classpath.
3. Nothing else. No component edit, no module list, no `:app` source change — the `@IntoSet` contribution puts the feature into navigation.

### 6 · ⚠️ Caveats & gotchas

- **`:app`'s Hilt task is on the critical path of every build.** In a large app the aggregation + root generation step is often the single longest task after the last Kotlin compilation. Measure it with a build scan before optimising anything else in DI.
- **`internal` modules are the right default.** A `@Module` marked `internal` is still aggregated but cannot be referenced by other Gradle modules, which prevents a feature from accidentally coupling to another feature's bindings.
- **Bindings must be visible to the component that needs them.** A module `@InstallIn(SingletonComponent::class)` in a module `:app` does not depend on is simply not there — the classic "it works in my feature's test but not in the app" failure.
- **`api` vs `implementation` matters for annotations and contracts.** The interface a feature contributes to must be on the consumer's compile classpath; keep contract interfaces in a small `:core:*` module exposed with `api`.
- **Two features binding the same unqualified key is a build failure that neither team can fix alone.** Keep shared keys typed and qualified, and own them in `:core`.
- **Test builds aggregate too.** Every `@HiltAndroidTest` class generates its own component; a large instrumentation suite multiplies Hilt processing, which is why Hilt test builds are noticeably slower.

### 7 · 🧠 Misconceptions

- **"Hilt makes modules independent."** It removes *compile-time* coupling to concrete types. Everything still ends up in one process with one root component; a badly layered graph is still badly layered.
- **"Aggregation is free."** It is the price of decoupled contribution. The `:app` Hilt task growing with module count is expected behaviour, not a misconfiguration.
- **"Modules should live in `:app`."** Bindings belong next to the implementation they bind, in the module that owns it. `:app` should contain the entry point and little else.
- **"`@InstallIn` decides which Gradle module a binding is in."** It decides which *Hilt component* — the Gradle module is decided by where the file lives. Confusing the two is why people put everything in `:app`.

### 8 · ✅❌ Pros & cons

| Axis | Multi-module Hilt |
|---|---|
| Coupling | ✅ Features contribute without `:app` (or each other) knowing |
| Team scaling | ✅ Feature teams own their bindings; no shared component file to conflict on |
| Build time | ❌ Aggregation + root generation on `:app`'s critical path, growing with module count |
| Incrementality | 🟠 `enableAggregatingTask` limits the blast radius of a binding change |
| Test build time | ❌ One generated component per `@HiltAndroidTest` class |
| Discoverability | ❌ "Where does this binding come from?" requires a graph search, not a file jump |
| Correctness | ✅ Cross-module wiring errors are still compile errors |

### 9 · 🎯 When to use / avoid

| Situation | Approach | Instead of |
|---|---|---|
| 10+ modules, several teams | Hilt with `@InstallIn` next to implementations | A hand-maintained component in `:app` |
| Feature must appear in navigation/registries | `@IntoSet` contribution from the feature | `:app` importing the feature's concrete types |
| Pure Kotlin `:domain` module | No Hilt; plain constructors | Adding the Hilt plugin to a module with no Android classes |
| KMP `:shared` module | Koin / kotlin-inject / Metro | Hilt (JVM+Android only) |
| Build time dominated by `:app` Hilt tasks | Verify `enableAggregatingTask`; reduce modules that contribute to the root; consider fewer Hilt-processed modules | Removing DI entirely |
| Two features need the same object | Bind it once in `:core:*` | Duplicating the binding in both features |

### 10 · 🔍 How to observe it

- `./gradlew :app:assembleDebug --scan` → *Timeline* → look for `:app:kspDebugKotlin` and the Hilt aggregating task; that is your DI build cost, quantified.
- Compare incremental costs: touch a binding in `:core:network`, rebuild, and record which tasks re-ran. Then do the same for a comment in a feature ViewModel.
- `rg -n "@InstallIn" --type kotlin -c` per module shows where bindings actually live versus where you think they live.
- `ls app/build/generated/ksp/debug/java/hilt_aggregated_deps/` lists the aggregated metadata classes — one per contributing module element.

### 11 · 📚 References

- Hilt components and `@InstallIn` — <https://dagger.dev/hilt/components>
- Hilt setup, plugin and dependencies — <https://developer.android.com/training/dependency-injection/hilt-android>
- Modularisation guidance — [09 · Architecture & Modularization](09-architecture-and-modularization.md) and [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## Koin

### 1 · In one line

🟠 Koin resolves dependencies **at runtime** from a registry built by a Kotlin DSL — no codegen, no build-time cost, excellent KMP support, readable modules — at the price that a missing or mistyped definition is a crash on the screen that needs it, unless you add verification.

### 2 · The problem it solves

Dagger's guarantees cost build time and a learning curve that a small team, a KMP codebase or a fast-iterating product may not want to pay. Koin's proposition is that a DI *container* does not need a compiler: definitions are lambdas in a `module {}` block, the container is a map, and setup is one `startKoin` call. On Kotlin Multiplatform this is decisive — Dagger and Hilt do not run outside JVM/Android at all.

### 3 · Why it was designed this way

Koin optimises for the opposite end of the trade-off from Dagger: **iteration speed and readability over compile-time proof**. A definition is `single { ArticleRepository(get(), get()) }` — no annotations, no processor, no generated sources to read, and the module file reads like documentation. The design consequence is unavoidable: since resolution happens at runtime, so does failure. Koin's answer has evolved from `checkModules()`/`verify()` tests, to Koin Annotations with KSP, to a compiler plugin that performs compile-time validation — steadily buying back the guarantee, at the cost of the build time it was avoiding.

### 4 · 🏗️ How it works internally

1. `module { … }` builds a list of *definitions*, each carrying a type, an optional qualifier, a kind (`single`/`factory`/`scoped`) and a creation lambda.
2. `startKoin { modules(…) }` creates the `Koin` instance and indexes definitions by key (type + qualifier) in an instance registry.
3. `get<T>()` looks the key up and runs the lambda. Nested `get()` calls resolve recursively — so a missing transitive dependency throws when the *outer* lambda executes.
4. Kind determines caching: `single` memoises one instance in the root scope, `factory` creates every time, `scoped` memoises within a `Scope` object you create and close.
5. Android integrations layer on top: `androidContext()` binds `Context`, `viewModel { }` bridges into `ViewModelProvider.Factory`, `koinViewModel()`/`koinInject()` are the Compose entry points.

Compared with Dagger, resolution cost is a hash lookup plus a lambda call rather than a field read plus a constructor call — measurable in a microbenchmark, rarely measurable in an app, and mostly paid once per `single`.

### 5 · Example

```kotlin
// 🔴 Two habits that turn Koin into a service locator and defer every error.
class ArticleSyncer : KoinComponent {
    private val repository: ArticleRepository by inject()   // hidden dependency
    private val api: ArticleApi by inject()                 // untestable without startKoin
}
```

```kotlin
// 🟢 Constructor injection everywhere; Koin only at the composition root.
class ArticleSyncer(
    private val repository: ArticleRepository,
    private val api: ArticleApi,
)

val dataModule = module {
    single { AppDatabase.build(androidContext()) }
    single { get<AppDatabase>().articleDao() }

    single<ArticleApi> {
        Retrofit.Builder()
            .baseUrl("https://api.example.internal/")
            .client(get())
            .build()
            .create(ArticleApi::class.java)
    }
    single { OkHttpClient.Builder().build() }

    // singleOf/factoryOf reference the constructor directly: fewer get() calls
    // to keep in sync when a constructor changes.
    singleOf(::OfflineFirstArticleRepository) bind ArticleRepository::class
    factoryOf(::ArticleSyncer)
}

val featureModule = module {
    viewModel { FeedViewModel(repository = get(), savedStateHandle = get()) }

    // A scope tied to an object you open and close explicitly.
    scope<CheckoutActivity> {
        scoped { CheckoutSession() }
    }
}

class NewsApp : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@NewsApp)
            androidLogger(if (BuildConfig.DEBUG) Level.ERROR else Level.NONE)
            modules(dataModule, featureModule)
        }
    }
}
```

```kotlin
// Compose call sites.
@Composable
fun FeedRoute() {
    val viewModel: FeedViewModel = koinViewModel()
    val analytics: AnalyticsTracker = koinInject()
    FeedScreen(viewModel.uiState.collectAsStateWithLifecycle().value, analytics::track)
}
```

```kotlin
// The mitigation, and it is not optional in a real app: a JVM test that
// fails the build when a definition is missing. verify() checks every
// definition's constructor against the configuration.
class KoinConfigurationTest {
    @Test fun `every definition can be resolved`() {
        dataModule.verify()
        featureModule.verify()
    }
}
```

### 6 · ⚠️ Caveats & gotchas

- **`by inject()` inside a class is a service locator**, with all the consequences from the first section. Reserve it for Android classes you do not construct; use constructors everywhere else.
- **`verify()` is JVM-only and checks constructor resolvability.** It is a strong smoke test, not a proof: it cannot see a definition that is only registered on a code path you did not exercise, and injected parameters (`parametersOf`) need explicit declaration.
- **`startKoin` runs on the main thread in `Application.onCreate()`.** Building the registry is cheap, but every `single { }` body that does real work will run on first request — often during the first frame.
- **Calling `startKoin` twice throws.** Tests must use `stopKoin()` between cases or Koin's test rules; a stray `startKoin` in a test base class is a common flake.
- **Duplicate definitions are a runtime override, not an error, by default.** Two modules defining the same type silently resolve to whichever was loaded last unless you enable strict checks.
- **Qualifiers are string- or type-based** (`named("io")`). A typo produces a runtime "no definition found" rather than a compile error.
- **Koin's API has moved across major versions** (Koin 3 → 4, annotations, the compiler plugin). Pin versions and read the migration notes rather than copying a blog snippet.

### 7 · 🧠 Misconceptions

- **"Koin is a service locator, therefore bad."** Koin is a *container* that can be used as either. Written with constructor injection and `singleOf(::Type)`, the dependency graph is as explicit as Dagger's; written with `by inject()` everywhere, it is a global.
- **"Koin has no compile-time checking at all."** Koin Annotations (KSP) and the Koin compiler plugin add compile-time validation — at which point you are paying a build cost again, deliberately, for a subset of Dagger's guarantee.
- **"Koin is slower at runtime."** Resolution is a map lookup and a lambda call. For a graph of a few hundred definitions this is not what makes an app slow; what the `single` lambdas *do* is.
- **"Koin cannot scope."** It has `scoped` definitions with explicit `Scope` objects, plus Android scope helpers. The difference is that lifetimes are managed by you at runtime rather than proven by a compiler.

### 8 · ✅❌ Pros & cons

| Axis | Koin |
|---|---|
| Build time | ✅ Classic DSL adds none; annotations/compiler plugin add a KSP round |
| Error timing | ❌ Runtime, unless `verify()`/annotations/compiler plugin are used |
| Readability | ✅ A module file reads like a wiring diagram; nothing generated to read |
| KMP | ✅ First-class across targets |
| Startup | 🟠 Registry construction is cheap; eager `single` bodies are not |
| Refactor safety | ❌ `get()` calls are typed but definitions are not checked against consumers |
| Android integration | ✅ ViewModel, Compose, Navigation, WorkManager integrations exist |
| Test story | ✅ Module overrides are trivial | 
| Discipline required | ❌ High — nothing stops `by inject()` spreading |

### 9 · 🎯 When to use / avoid

| Situation | Koin | Instead |
|---|---|---|
| KMP shared module | ✅ Strong fit | Hilt cannot run there |
| Small/medium app, fast iteration, build time is the pain | ✅ | Hilt |
| Large Android app, many teams, strict refactor safety | 🟠 Only with compiler-plugin/annotation verification in CI | Hilt |
| Team already fluent in Dagger | 🟠 Little to gain | Hilt |
| Prototype or internal tool | ✅ Lowest ceremony | — |
| Safety-critical graph where a missing binding is a crash you cannot ship | ❌ | Compile-time DI |
| You will not add verification to CI | ❌ | Hilt, or accept the risk explicitly |

### 10 · 🔍 How to observe it

- Run `Module.verify()` (or the compiler plugin) in CI — this is the difference between "Koin is fine" and "Koin is a liability".
- `androidLogger(Level.DEBUG)` in debug builds prints every definition creation, which is the fastest way to see what `startKoin` actually built and in what order.
- Trace `startKoin`: `trace("startKoin") { startKoin { … } }` and check the Perfetto section against your startup budget.
- Grep the discipline metric: `rg -c "by inject\(\)|KoinComponent" --type kotlin` — should be near zero outside Android entry points.

### 11 · 📚 References

- Koin modules and definitions — <https://insert-koin.io/docs/reference/koin-core/modules>
- Koin `verify()` and the compile-time-safety compiler plugin — <https://insert-koin.io/docs/reference/koin-test/verify>

---

## Other DI options

### 1 · In one line

🟠 Beyond Hilt and Koin: **kotlin-inject** (KSP, KMP, Kotlin-native API), **Metro** 🧪 (Kotlin compiler plugin, KMP, Dagger+Anvil+kotlin-inject ideas in one), **Anvil** 🔵 (deprecated — K1 only), **Toothpick** 🔵, and plain factory functions, which remain correct more often than anyone admits.

### 2 · The problem it solves

Two gaps. **KMP**: Dagger and Hilt are JVM/Android-only, so a shared module targeting iOS/JS/Native cannot use them. **Ceremony**: Dagger's Java heritage shows in its API — modules, components, `@Binds`, `Provider` — and Kotlin-native designs express the same graph with constructors, properties and top-level functions. Anvil solved a third, historical gap (module/component boilerplate in huge Dagger codebases) before Dagger's own KSP support and Hilt's aggregation made it less necessary.

### 3 · Why it was designed this way

Each option picks a different code-generation backend, and the backend determines everything else. KSP sees Kotlin declarations and runs as a separate compilation step (kotlin-inject, Koin Annotations, Dagger today). A **Kotlin compiler plugin** (Anvil, Metro) generates during compilation via FIR/IR, avoiding a separate processing round entirely — faster, but coupled to compiler internals, which is precisely why Anvil could not survive the K1→K2 transition.

### 4 · 🏗️ How it works internally

| Tool | Mechanism | Targets | Status (Aug 2026) |
|---|---|---|---|
| **Dagger / Hilt** ✅ | KSP (KAPT legacy) → generated Java | JVM, Android | The standard for Android |
| **Koin** 🟠 | Runtime registry; optional KSP annotations + compiler plugin | KMP | Widely used |
| **kotlin-inject** ✅ | KSP → generated Kotlin; `@Component` abstract class, `Component::class.create()` | KMP | Actively developed; `kotlin-inject-anvil` adds Anvil-style contribution |
| **Metro** 🧪 | Kotlin compiler plugin (FIR/IR) — no KAPT or KSP round | JVM, Android, JS, Wasm, Native | Young; combines Dagger's runtime shape, Anvil's aggregation and kotlin-inject's API |
| **Anvil** 🔵 | Kotlin compiler plugin merging Dagger modules/components | JVM, Android | **Deprecated** — K1 only; development ends when K2 becomes a requirement |
| **Toothpick** 🔵 | Reflection-free runtime graph with generated factories | JVM, Android | Legacy; rarely chosen for new work |
| **Factory functions** ✅ | None — `fun createX(…) = X(…)` | Everything | Always available |

### 5 · Example

```kotlin
// 🔴 Adopting a DI framework for a graph that does not need one.
@Component
abstract class FormatterComponent {
    abstract val formatter: InvoiceFormatter
    @Provides fun clock(): Clock = Clock.systemUTC()
    @Provides fun locale(): Locale = Locale.getDefault()
}
```

```kotlin
// 🟢 Two collaborators, no lifetime question, no test seam problem:
// a function is the whole answer, in any module, on any platform.
fun createInvoiceFormatter(
    clock: Clock = Clock.systemUTC(),
    locale: Locale = Locale.getDefault(),
): InvoiceFormatter = InvoiceFormatter(clock, locale)
```

```kotlin
// 🟢 kotlin-inject shape, for a KMP :shared module where Hilt cannot go.
// The component is an abstract class; the processor generates create().
@Inject class ArticleApiClient(private val http: HttpClient)
@Inject class ArticleRepository(private val api: ArticleApiClient)

@Component
abstract class SharedComponent {
    abstract val repository: ArticleRepository

    @Provides
    protected fun httpClient(): HttpClient = HttpClient()
}

// Usage, on every platform:
val component = SharedComponent::class.create()
val repository = component.repository
```

> 🟡 kotlin-inject's exact annotation placement and generated `create()` entry point vary by version — check its README for the version you depend on before copying this shape.

### 6 · ⚠️ Caveats & gotchas

- **Compiler plugins are coupled to compiler internals.** Anvil's deprecation is the cautionary tale: a plugin that generates via K1 APIs does not survive K2. Metro is designed for K2, but the same class of risk applies to any compiler-plugin dependency — check its supported Kotlin range before adopting.
- **"KMP-capable" is not the same as "Android-integrated".** kotlin-inject and Metro give you a graph; neither gives you `SingletonComponent`/`ActivityRetainedComponent`/`ViewModelComponent` with Android lifetimes attached. You build that yourself.
- **Two DI frameworks in one app is a maintenance tax**, but it is a legitimate architecture: Hilt on the Android side, kotlin-inject/Koin in `:shared`, bridged by a single `@Provides` that pulls the shared component's exposed types into the Android graph.
- **Migration cost is dominated by entry points and tests**, not by bindings. Constructor-injected classes port unchanged; Android entry points, ViewModel factories and test infrastructure are the work.
- **Do not adopt an experimental DI framework for a product you must ship and staff.** DI sits under every class in the app; a stalled dependency is a rewrite, not a swap.

### 7 · 🧠 Misconceptions

- **"Anvil is the way to speed up Dagger builds."** It was, for K1-era Dagger with KAPT. It is deprecated and K1-only now; Dagger's KSP path plus Hilt aggregation covers most of what it offered.
- **"kotlin-inject is 'Dagger for KMP'."** It is a compile-time DI library with a Kotlin-first API. The Android component hierarchy — the thing most Android teams actually rely on — is Hilt's, and it does not come along.
- **"A compiler plugin is always faster than KSP."** It avoids a separate processing round, which usually helps. It also runs inside compilation, so a bug there breaks compilation rather than a processing task.
- **"Plain factory functions do not scale."** They scale poorly for *deep transitive graphs*. For libraries, KMP leaf modules and small tools they are the correct choice, and they impose zero constraints on consumers.

### 8 · ✅❌ Pros & cons

| Option | ✅ | ❌ |
|---|---|---|
| kotlin-inject | Compile-time safety on KMP; idiomatic Kotlin API | No Android component hierarchy; smaller ecosystem than Dagger |
| Metro 🧪 | No KSP/KAPT round; KMP; Anvil-style contribution built in | Young; compiler-plugin coupling; small community |
| Anvil 🔵 | Removed Dagger module/component boilerplate at scale | Deprecated, K1 only — do not start new work on it |
| Toothpick 🔵 | Simple runtime model | Legacy; little reason to choose it today |
| Factory functions | Zero deps, zero build cost, works everywhere | No scoping, no contribution mechanism, O(depth) plumbing |

### 9 · 🎯 When to use / avoid

| Situation | Choose | Not |
|---|---|---|
| Android app, standard lifetimes | Hilt | An experimental framework |
| KMP shared module needing compile-time safety | kotlin-inject | Hilt |
| KMP shared module, runtime DI acceptable | Koin | Hilt |
| Published library | Factory functions / constructors | Any framework |
| Existing Anvil codebase | Plan migration (Dagger KSP + Hilt, or kotlin-inject-anvil / Metro) | Adding more Anvil |
| Curious about Metro | 🧪 Prototype in a non-critical module | Migrating a shipping app |

### 10 · 🔍 How to observe it

- Read the project's own status before adopting: `github.com/square/anvil` states the deprecation in its README header; `github.com/ZacSweers/metro` states its supported Kotlin range in a badge. Both take ten seconds to check and settle most arguments.
- Measure before switching for build speed: record `./gradlew :app:assembleDebug --scan` timings before and after on the same machine and the same daemon state.
- Check Kotlin compatibility explicitly — for a compiler plugin, the supported Kotlin version range is a hard constraint on your whole build.
- Prototype the *entry points*, not the bindings: bindings always port; ViewModel/Worker/test integration is where the cost is.

### 11 · 📚 References

- kotlin-inject — <https://github.com/evant/kotlin-inject>
- Metro 🧪 — <https://github.com/ZacSweers/metro>
- Anvil (deprecation notice in the README) — <https://github.com/square/anvil>
- KMP considerations — [22 · KMP & Beyond](22-kmp-and-beyond.md)

---

## Cross-cutting concerns

### 1 · In one line

✅ DI is where the app's invisible policies become explicit and testable: which `CoroutineDispatcher` a repository uses, which `Context` an object may hold, where "now" comes from, and how a dependency cycle is broken.

### 2 · The problem it solves

Four hardcoded things account for a large share of flaky tests and leaks in Android codebases: `Dispatchers.IO` written inside a repository (the test cannot control it, so the test sleeps and then flakes), `System.currentTimeMillis()` inside business logic (the test cannot make it midnight, or the last day of February), an `Activity` `Context` captured by something long-lived (a leak that only reproduces after rotation), and two classes that need each other (a cycle nobody notices until the graph is compiled). All four are wiring decisions masquerading as implementation details.

### 3 · Why it was designed this way

The Android guidance to inject dispatchers exists precisely because `Dispatchers.IO` is a *global* — hardcoding it makes the class untestable without real concurrency, and prevents the caller from imposing a different threading policy. Hilt ships `@ApplicationContext` and `@ActivityContext` as distinct qualifiers for the same reason: `Context` is one type with two radically different lifetimes, so the type system cannot protect you but a qualifier can.

### 4 · 🏗️ How it works internally

- **Dispatchers** — a `CoroutineDispatcher` binding is an ordinary graph node; tests replace it with `StandardTestDispatcher`/`UnconfinedTestDispatcher` from `kotlinx-coroutines-test`, which makes `runTest` control virtual time. This works only if nothing calls `Dispatchers.IO` directly.
- **Contexts** — Hilt binds `Application` under `@ApplicationContext` in `SingletonComponent` and the `Activity` under `@ActivityContext` in `ActivityComponent`. Because scope validation forbids a `@Singleton` binding depending on an `ActivityComponent` binding, using the wrong qualifier in a long-lived object is a *compile* error rather than a leak — the qualifier turns a memory bug into a build failure.
- **Time** — `Clock` (`java.time`) and `TimeSource` (`kotlin.time`) are injectable objects with test implementations: `Clock.fixed(…)`, `Clock.offset(…)`, and `TestTimeSource` which you advance manually.
- **Cycles** — Dagger detects them during graph validation. `Provider`/`Lazy` breaks the compile-time cycle by deferring one edge; ownership redesign breaks the actual cycle.

### 5 · Example

```kotlin
// 🔴 Four hardcoded policies, four missing test seams, one leak.
@Singleton
class ReportRepository @Inject constructor(
    private val context: Context,          // which Context? If Activity: leaked for the process
    private val dao: ReportDao,
) {
    suspend fun exportDaily(): File = withContext(Dispatchers.IO) {   // untestable threading
        val today = LocalDate.now()                                   // untestable date boundary
        val enabled = FeatureFlags.NEW_EXPORT                          // static global
        dao.reportsFor(today).writeTo(File(context.cacheDir, "daily.csv"), enabled)
    }
}
```

```kotlin
// 🟢 Every policy injected; every one replaceable in a plain JVM test.
@Singleton
class ReportRepository @Inject constructor(
    @ApplicationContext private val context: Context,   // compile-checked lifetime
    @IoDispatcher private val io: CoroutineDispatcher,
    private val clock: Clock,
    private val featureFlags: FeatureFlags,             // an interface, not an object
    private val dao: ReportDao,
) {
    suspend fun exportDaily(): File = withContext(io) {
        val today = LocalDate.ofInstant(clock.instant(), clock.zone)
        dao.reportsFor(today)
            .writeTo(File(context.cacheDir, "daily.csv"), featureFlags.newExportEnabled())
    }
}

@Module
@InstallIn(SingletonComponent::class)
object TimeModule {
    @Provides @Singleton fun clock(): Clock = Clock.systemDefaultZone()
}
```

```kotlin
// The payoff: a deterministic test of a date-boundary bug, with no sleeping,
// no Robolectric, and no real I/O thread.
@Test fun `daily export uses the local date at the configured zone`() = runTest {
    val clock = Clock.fixed(Instant.parse("2026-03-01T00:30:00Z"), ZoneId.of("America/New_York"))
    val repository = ReportRepository(
        context = tempContext,
        io = StandardTestDispatcher(testScheduler),
        clock = clock,                          // 00:30 UTC == 19:30 previous day in NY
        featureFlags = FakeFeatureFlags(newExport = true),
        dao = FakeReportDao(),
    )

    repository.exportDaily()

    assertEquals(LocalDate.of(2026, 2, 28), dao.lastQueriedDate)   // the bug this catches
}
```

```kotlin
// Breaking a real cycle by redesigning ownership rather than deferring an edge.
// 🔴 SessionManager -> ApiClient -> AuthInterceptor -> SessionManager
// 🟢 Extract the shared state; both depend on it, neither on the other.
@Singleton
class TokenStore @Inject constructor(private val dataStore: DataStore<Preferences>) {
    private val mutex = Mutex()
    suspend fun current(): AccessToken = /* … */
    suspend fun refreshOnce(refresh: suspend () -> AccessToken): AccessToken =
        mutex.withLock { /* single-flight refresh: concurrent 401s collapse into one call */ }
}
```

### 6 · ⚠️ Caveats & gotchas

- **Injecting a dispatcher does not help if the class also calls `Dispatchers.Main` internally**, e.g. via `viewModelScope` assumptions. Keep threading decisions at one level.
- **`@ApplicationContext` is still a `Context`.** It cannot inflate themed views, show dialogs, or provide correct configuration-dependent resources. Using it for UI work is the mirror-image mistake of leaking an `Activity`.
- **`Clock` is `java.time`, available on all supported API levels via desugaring or API 26+.** Confirm core library desugaring is enabled if you support API < 26; otherwise use `kotlin.time.TimeSource` or your own abstraction.
- **`Provider` breaks a compile-time cycle without fixing a design cycle.** After adding it, ask which of the two classes actually owns the state — usually neither, and it belongs in a third.
- **Injecting a `CoroutineScope` is powerful and dangerous.** An `@ApplicationScope CoroutineScope` with a `SupervisorJob` is right for fire-and-forget work that must outlive a screen; using it for work that should be cancelled with the screen leaks coroutines.
- **Feature flags injected as `Boolean` are a duplicate-binding hazard** and cannot change at runtime. Inject a flag *reader* interface returning values or `Flow`s.

### 7 · 🧠 Misconceptions

- **"Injecting `Dispatchers.IO` is pointless because it is a singleton anyway."** The point is *substitutability* in tests, not instance count. `runTest` + a test dispatcher removes real concurrency from the test, which is where flakiness comes from.
- **"`@ApplicationContext` prevents all leaks."** It prevents *Activity* leaks. An app-scoped object holding a growing list of listeners still leaks — DI does not manage your data structures.
- **"A cycle means the design is wrong."** Sometimes it means the *graph* is wrong: two collaborators that both need shared state, which should be a third object. Genuine mutual recursion between services is rare.
- **"Injecting `Clock` is over-engineering."** It costs one constructor parameter and buys deterministic tests of every date-boundary, expiry and timeout bug — the class of bug that otherwise reproduces once a month in one timezone.

### 8 · ✅❌ Pros & cons

| Injected policy | ✅ | ❌ |
|---|---|---|
| `CoroutineDispatcher` | Deterministic tests; caller controls threading | One qualifier annotation per dispatcher; one more parameter |
| `@ApplicationContext` / `@ActivityContext` | Wrong lifetime becomes a compile error | Two qualifiers to remember; app context cannot do UI |
| `Clock` / `TimeSource` | Date/expiry logic becomes testable | Every time-reading class gains a parameter |
| Feature-flag reader | Flags become observable and fakeable | Indirection over a `Boolean` |
| `@ApplicationScope CoroutineScope` | Work that must outlive a screen has an owner | Easy to abuse into uncancellable work |

### 9 · 🎯 When to use / avoid

| Concern | Inject | Do not |
|---|---|---|
| Background threading in repositories/use cases | `@IoDispatcher`/`@DefaultDispatcher CoroutineDispatcher` | Hardcode `Dispatchers.IO` |
| Main-thread work in a ViewModel | Nothing — use `viewModelScope` | Inject `Dispatchers.Main` for its own sake |
| `Context` in app-scoped objects | `@ApplicationContext` | Unqualified `Context` |
| `Context` for dialogs, inflation, themed resources | `@ActivityContext`, at `ActivityComponent` or below | `@ApplicationContext` |
| Current time / elapsed time | `Clock` / `TimeSource` | `System.currentTimeMillis()` in business logic |
| Randomness, UUIDs | A seedable abstraction | `Random.nextInt()`/`UUID.randomUUID()` inline |
| A true dependency cycle | Redesign; `Provider` as a last resort | `lateinit var` wiring after construction |

### 10 · 🔍 How to observe it

- Lint the hardcodes: `rg -n "Dispatchers\.(IO|Default)" --type kotlin -g '!**/di/**' -g '!**/test/**'` should return almost nothing outside DI modules.
- `rg -n "System.currentTimeMillis|LocalDate.now\(\)|Instant.now\(\)" --type kotlin -g '!**/test/**'` finds untestable time reads.
- LeakCanary plus a rotation loop (`adb shell settings put system accelerometer_rotation 0` and toggling `user_rotation`) reliably surfaces context-qualifier mistakes.
- A test that runs the whole suite with `Dispatchers.setMain(StandardTestDispatcher())` will hang or flake on any class that escaped to a real dispatcher.

### 11 · 📚 References

- Hilt `@ApplicationContext` / `@ActivityContext` and predefined bindings — <https://dagger.dev/hilt/components>
- Hilt on Android — <https://developer.android.com/training/dependency-injection/hilt-android>
- Coroutine testing and dispatcher injection — [03 · Coroutines & Flow](03-coroutines-and-flow.md), [17 · Testing](17-testing.md)

---

## DI's cost

### 1 · In one line

✅ DI costs you in four measurable places — **cold start** (component construction plus whatever it eagerly builds), **class/method count** (one factory per injectable type, before R8), **build time** (a KSP round plus Hilt aggregation), and **R8 configuration** — and three of the four are dominated by what your providers *do*, not by DI itself.

### 2 · The problem it solves

DI makes it trivially easy to hide expensive initialisation. `@Provides @Singleton fun database(...) = Room.databaseBuilder(...).build()` looks free; requesting it from `Application.onCreate()` opens a SQLite connection on the critical path. Before frameworks, that cost was visible at the call site; afterwards it is one `@Inject` parameter away. Making the cost measurable again is the job.

### 3 · Why it was designed this way

Dagger's design deliberately front-loads cost to build time so runtime is cheap: generated field reads and constructor calls, no reflection, no scanning. Scoped instances are created *lazily*, so a well-built graph adds very little to `Application.onCreate` — the component object plus its provider fields. The pathology is architectural: eager singletons and SDK initialisation dragged onto the startup path.

### 4 · 🏗️ How it works internally

| Cost | What actually happens | Typical magnitude |
|---|---|---|
| Component construction | `initialize()` allocates one provider object per binding (fewer in `fastInit` mode, which uses a shared `SwitchingProvider`) | Sub-millisecond for hundreds of bindings |
| Class loading | Each generated `*_Factory` is a class the runtime must load when first touched | Small per class, real in aggregate on cold start |
| Eager singleton contents | `Room.databaseBuilder().build()`, `OkHttpClient()`, analytics/crash SDK init | **Tens to hundreds of ms — this is the actual cold-start cost** |
| KSP processing | One processing round per module with bindings | Seconds per clean build, module-dependent |
| Hilt aggregation | Root component generation, dependent on every contributing module | Often the longest single task in `:app` |
| Dex/method refs | ~1 factory class per injectable type + the Dagger runtime | Matters near the 64K method-ref limit **before** R8 |

The startup rule that follows: **the graph is cheap, the objects are not.** Deferring with `Lazy`/`Provider` moves the object cost; it does not remove it, and moving it to the first tap converts a startup metric into a jank metric.

### 5 · Example

```kotlin
// 🔴 Everything on the critical path. The graph is blamed; the providers are guilty.
@HiltAndroidApp
class NewsApp : Application() {
    @Inject lateinit var database: AppDatabase      // opens SQLite
    @Inject lateinit var analytics: AnalyticsSdk    // network + disk
    @Inject lateinit var recommender: MlRecommender // loads a model

    override fun onCreate() {
        super.onCreate()          // field injection => all three constructed here
        analytics.start()
        recommender.warmUp()
    }
}
```

```kotlin
// 🟢 Nothing constructed until something needs it; the one thing that must be
// early is explicitly early, and everything else is deferred and traced.
@HiltAndroidApp
class NewsApp : Application() {
    // Lazy: the wrapper is created now, the object on first get().
    @Inject lateinit var analytics: dagger.Lazy<AnalyticsSdk>
    @Inject lateinit var recommender: Provider<MlRecommender>
    @Inject @ApplicationScope lateinit var appScope: CoroutineScope

    override fun onCreate() {
        trace("NewsApp.onCreate") {
            super.onCreate()
            // Crash reporting genuinely must be first — everything else waits.
            crashReporter.install()
        }
        // Warm the expensive objects off the critical path, after first frame.
        appScope.launch {
            withContext(Dispatchers.Default) {
                trace("warmup") { analytics.get().start(); recommender.get().warmUp() }
            }
        }
    }
}
```

```kotlin
// Providers should build, not do work. This one is cheap to call:
// Room opens the database file on first query, not at build().
@Provides @Singleton
fun database(@ApplicationContext context: Context): AppDatabase =
    Room.databaseBuilder(context, AppDatabase::class.java, "articles.db")
        .fallbackToDestructiveMigrationOnDowngrade(dropAllTables = true)
        .build()
```

**Build-time cost — KAPT vs KSP.** KAPT generates Java *stubs* for every Kotlin source file before any annotation processor runs; stub generation frequently dominates and scales with total source size, not with the number of annotations. KSP reads Kotlin declarations directly, skips stubs, and supports incremental processing. Dagger's KSP processor has been the standard path since **2.50 (late 2023)**, and Google's current Hilt setup instructions use `ksp(…)` for the Hilt compiler.

```kotlin
// build.gradle.kts — KSP, not KAPT.
plugins {
    id("com.google.devtools.ksp")
    id("com.google.dagger.hilt.android")
}
dependencies {
    implementation("com.google.dagger:hilt-android:2.57.1")
    ksp("com.google.dagger:hilt-android-compiler:2.57.1")
}
```

**R8.** Dagger and Hilt ship their own consumer rules and generate code that references constructors directly, so no broad keep rule is needed. The reflection-era rule

```proguard
# 🔴 Legacy: needed by reflection-based DI (Guice/RoboGuice). With Dagger it
# only defeats shrinking — it keeps every @Inject-annotated member alive.
-keepclasseswithmembernames class * { @javax.inject.Inject <init>(...); }
```

is unnecessary with Dagger 2 and actively harmful: it prevents R8 from removing injectable classes that nothing reaches. See [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) for the AGP 9.x `optimization {}` DSL and `analyzeReleaseR8Config`.

### 6 · ⚠️ Caveats & gotchas

- **Measure a *cold* start, on a real mid-tier device, on a release build.** Debug builds have different class-loading behaviour and no R8; a warm start measures nothing about DI.
- **`Lazy` can turn a startup regression into a jank regression.** Deferring a 200 ms initialiser to the first tap moves it into the frame budget, where 8.3–16.6 ms is the whole allowance.
- **`@Singleton` retains for the process.** A DI-driven memory regression usually looks like "steady-state RSS grew" rather than "startup got slower".
- **Test builds pay much more.** Every `@HiltAndroidTest` class generates a component; a suite of hundreds multiplies Hilt processing and is often the real reason CI is slow.
- **Do not mix KAPT and KSP for interdependent processors.** If Dagger (KSP) must resolve a type generated by a KAPT-only processor, it cannot see it, and you get a missing-binding error that looks like a graph bug.
- **Class count is not method count is not size.** Measure the one you care about with APK Analyzer rather than reasoning from binding counts.

### 7 · 🧠 Misconceptions

- **"Dagger slows down app startup."** Component construction is sub-millisecond for realistic graphs. What costs is eager construction of expensive objects — which you would have paid without DI, just more visibly.
- **"Koin is faster at startup because it has no codegen."** Codegen affects *build* time. At runtime Koin builds a registry and runs `single` lambdas; Dagger reads fields. If anything the runtime comparison favours Dagger, and both are dwarfed by SDK initialisation.
- **"Fewer bindings means a faster app."** Fewer *eagerly requested expensive* bindings means a faster app. A thousand unused bindings cost build time and dex size, not runtime.
- **"R8 needs keep rules for DI."** Dagger's generated code is direct and shrinkable. Adding the legacy `@Inject`-keep rule makes your APK bigger for no benefit.

### 8 · ✅❌ Pros & cons

| Cost centre | Hilt/Dagger | Koin | Manual |
|---|---|---|---|
| Cold start (framework itself) | ✅ Provider field init, sub-ms | ✅ Registry build, sub-ms to low ms | ✅ None |
| Cold start (your objects) | 🟠 Identical — it is your providers | 🟠 Identical | 🟠 Identical |
| Build time | ❌ KSP + aggregation | ✅ ~none classic; ❌ KSP with annotations | ✅ None |
| Dex/class count | ❌ ~1 factory per injectable type | ✅ Minimal | ✅ None |
| R8 friendliness | ✅ Direct references; consumer rules provided | 🟠 Reflection-free but registry-driven; keep rules for reflected types | ✅ Best |
| Test build time | ❌ One component per Hilt test class | ✅ Cheap | ✅ Cheapest |

### 9 · 🎯 When to use / avoid

| Symptom | Do | Not |
|---|---|---|
| Cold start regressed after adding a feature | Trace `Application.onCreate` in Perfetto; find the constructor | Assume the DI framework |
| An expensive object used on one rare screen | `Lazy<T>`, then warm it off the critical path | Eager injection "for simplicity" |
| First tap after launch janks | Move warm-up into a background coroutine after first frame | Revert to eager startup init |
| Build times growing with module count | Check Hilt aggregation in a build scan; verify KSP not KAPT | Delete DI |
| Approaching the 64K method-ref limit pre-R8 | Confirm R8 is on for the measured build | Remove bindings blindly |
| Instrumented test suite is slow | Prefer JVM tests with constructor fakes | More `@HiltAndroidTest` classes |

### 10 · 🔍 How to observe it

- Macrobenchmark `StartupTimingMetric` with `CompilationMode.None()` and `StartupMode.COLD`, on a release build — the only number worth arguing about.
- Perfetto: wrap `Application.onCreate` and suspicious constructors in `trace("…") { }` and look at where the time actually goes.
- `./gradlew :app:assembleDebug --scan` for KSP and Hilt task durations; compare a clean build against an incremental one after touching a single binding.
- APK Analyzer on the release APK: class count and method references, before and after a DI change.
- `analyzeReleaseR8Config` (AGP 9.x) to see which keep rules are actually in effect.

### 11 · 📚 References

- Dagger KSP (setup and requirements) — <https://dagger.dev/dev-guide/ksp>
- Migrate from KAPT to KSP — <https://developer.android.com/build/migrate-to-ksp>
- Hilt setup with KSP — <https://developer.android.com/training/dependency-injection/hilt-android>
- Build, shrinking and startup — [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md), [14 · Performance & Memory](14-performance-and-memory.md)

---

## Testing DI

### 1 · In one line

✅ Most tests should need no DI at all — construct the class with fakes. When you do need the graph, `@HiltAndroidTest` + `HiltTestApplication` + a custom runner gives each test its own component, and `@BindValue`/`@TestInstallIn`/`@UninstallModules` replace bindings; `HiltAndroidRule` must have the lowest rule order so injection happens before the Activity launches.

### 2 · The problem it solves

Before Hilt's test support, replacing a production binding in an instrumentation test meant building a parallel test component, a test `Application`, and a mechanism to choose between them — per test variant. Teams either gave up and tested against production dependencies (slow, flaky, network-dependent) or built elaborate bespoke infrastructure. Hilt makes per-test graphs a first-class, annotation-driven feature.

### 3 · Why it was designed this way

Each test class gets **its own component instance**, which is why `@Singleton` state does not leak between tests — a direct consequence of the "scope = per component instance" rule. Injection is explicit (`hiltRule.inject()`) rather than automatic, because a test must be able to configure `@BindValue` fields before injection happens.

### 4 · 🏗️ How it works internally

1. `@HiltAndroidTest` generates a test component and an `@EntryPoint`-style injector for the test class.
2. `HiltTestApplication` implements the component manager interfaces; an `AndroidJUnitRunner` subclass installs it instead of your real `Application`, because the real one is `@HiltAndroidApp` and would build the production graph.
3. `HiltAndroidRule.inject()` builds the component and injects the test's `@Inject` fields. `@BindValue` fields are read *by the component* at build time, so they must be assigned before `inject()` runs — hence the rule ordering requirement.
4. `@UninstallModules(X::class)` removes a production module from *this test's* component. `@TestInstallIn(components = …, replaces = [X::class])` does the same globally for all tests that see the test module, which is the better default for a shared fake.

### 5 · Example

```kotlin
// 🟢 Level 1: no DI framework at all. This should be ~90% of your tests.
@Test fun `sync marks articles read after a successful fetch`() = runTest {
    val repository = OfflineFirstArticleRepository(
        dao = FakeArticleDao(),
        api = FakeArticleApi(returns = listOf(article("a1"))),
        io = StandardTestDispatcher(testScheduler),
    )

    repository.sync()

    assertEquals(listOf("a1"), repository.cachedIds())
}
```

```kotlin
// Level 2: the graph is genuinely under test — Activity launch, navigation,
// real Compose UI, fake data layer.

// runner: build.gradle.kts -> testInstrumentationRunner = "com.example.HiltTestRunner"
class HiltTestRunner : AndroidJUnitRunner() {
    override fun newApplication(cl: ClassLoader?, name: String?, context: Context?): Application =
        super.newApplication(cl, HiltTestApplication::class.java.name, context)
}

// A shared fake for every test: installed once, replaces the production module.
@Module
@TestInstallIn(
    components = [SingletonComponent::class],
    replaces = [DataBindings::class],
)
interface TestDataBindings {
    @Binds fun articleRepository(fake: FakeArticleRepository): ArticleRepository
}

@HiltAndroidTest
class FeedScreenTest {

    // order = 0 is mandatory: injection must complete before the Activity
    // is created, because the Activity's own injection pulls from this graph.
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)
    @get:Rule(order = 1) val composeRule = createAndroidComposeRule<MainActivity>()

    // A per-test binding. Assigned at construction => visible when the
    // component is built by hiltRule.inject().
    @BindValue @JvmField
    val clock: Clock = Clock.fixed(Instant.parse("2026-08-02T09:00:00Z"), ZoneOffset.UTC)

    @Inject lateinit var repository: ArticleRepository

    @Before fun setUp() {
        hiltRule.inject()
        (repository as FakeArticleRepository).seed(listOf(article("Compose internals")))
    }

    @Test fun `feed renders seeded articles`() {
        composeRule.onNodeWithText("Compose internals").assertIsDisplayed()
    }
}
```

```kotlin
// 🔴 The two failures that cost an afternoon each.

@HiltAndroidTest
class BrokenTest {
    @get:Rule(order = 1) val hiltRule = HiltAndroidRule(this)          // too late
    @get:Rule(order = 0) val composeRule = createAndroidComposeRule<MainActivity>()
    // Activity launches first, is injected from a component that does not exist yet
    // -> IllegalStateException about the test component / missing injection.

    @BindValue lateinit var clock: Clock                               // not @JvmField
    // Kotlin generates a private field + accessors; Hilt needs the field,
    // and assigning it in @Before is already after component construction.
}
```

```kotlin
// One-off replacement for a single test class, when a shared @TestInstallIn
// module would be wrong for everyone else.
@HiltAndroidTest
@UninstallModules(NetworkModule::class)
class OfflineBehaviourTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)

    @BindValue @JvmField val api: ArticleApi = AlwaysFailingArticleApi()
    // …
}
```

### 6 · ⚠️ Caveats & gotchas

- **Rule order is not a style preference.** `HiltAndroidRule` must run before any rule that launches an Android component. Hilt's own documentation has a section on rule ordering precisely because this is the most common setup failure.
- **`@BindValue` in Kotlin needs `@JvmField`** (or a non-private field) so the generated component can read it, and it must be initialised at construction time.
- **A custom runner is mandatory for instrumentation tests.** Without it the real `@HiltAndroidApp` application runs and the test component is never installed.
- **`@UninstallModules` forces a separate component for that test class**, which slows the build. Prefer `@TestInstallIn` for fakes shared across many tests.
- **Robolectric and instrumentation set the test application differently** — `@Config(application = HiltTestApplication::class)` for Robolectric, the runner for instrumentation. Copying one recipe into the other environment silently does nothing.
- **Each `@HiltAndroidTest` class costs a generated component.** A large suite pays for this in build time; it is a genuine argument for pushing logic into JVM-testable classes.
- **`@Singleton` state does not leak between test classes but does leak between tests in one class**, because the component is per class. Reset fakes in `@Before`.

### 7 · 🧠 Misconceptions

- **"Using Hilt means testing with Hilt."** The opposite: DI's main benefit is that most classes become constructible with fakes in a plain JVM test. Reach for `@HiltAndroidTest` only when the Android graph is what you are testing.
- **"`@BindValue` and `@TestInstallIn` are interchangeable."** `@BindValue` binds an *instance from this test class*; `@TestInstallIn` replaces a *module* for every test that sees it. Different granularity, different cost.
- **"Mock everything at the DI boundary."** Fakes that implement the real interface with real (simplified) behaviour catch contract violations that mocks configured to return canned values cannot. Swap at module boundaries, but with fakes.
- **"Hilt tests are unit tests."** They are integration tests running on a device or Robolectric, with the cost that implies. Budget them.

### 8 · ✅❌ Pros & cons

| Approach | ✅ | ❌ |
|---|---|---|
| Constructor + fakes (JVM) | Milliseconds; no Android; no graph; trivially debuggable | Cannot test entry points, navigation or real UI |
| `@BindValue` | Per-test instance, defined next to the assertions | Must be `@JvmField` and assigned early; per-class scope |
| `@TestInstallIn` | One fake shared by the whole suite; no per-test boilerplate | Global — a fake that is wrong for one test is wrong everywhere |
| `@UninstallModules` | Precise per-class removal | Forces an extra generated component; slows the suite |
| Full Hilt UI test | Exercises the real wiring end to end | Slowest; flakiest; one component generated per test class |

### 9 · 🎯 When to use / avoid

| Test target | Use | Not |
|---|---|---|
| Use case, mapper, repository logic | Constructor + fakes, JVM | `@HiltAndroidTest` |
| ViewModel | Constructor + fakes + `TestDispatcher` | Hilt + Activity launch |
| Compose screen with real navigation | `@HiltAndroidTest` + `createAndroidComposeRule` | Constructing the Activity by hand |
| One test needs a fixed clock | `@BindValue` | Editing the production module |
| Whole suite needs a fake API | `@TestInstallIn(replaces = …)` | `@UninstallModules` in every class |
| Worker with injected dependencies | `TestListenableWorkerBuilder` + `HiltWorkerFactory` | Constructing the Worker directly |
| Verifying the graph itself compiles | The build already did it | A test that resolves every binding |

### 10 · 🔍 How to observe it

- Assert the fake is in play rather than assuming: `assertTrue(repository is FakeArticleRepository)` after `inject()` catches a `@TestInstallIn` that did not apply.
- A rule-order bug shows as an exception naming the test component or a null injected field — check `@get:Rule(order = …)` first, always.
- Count the cost: compare `./gradlew :app:testDebugUnitTest` and `connectedDebugAndroidTest` durations; if the second dominates, logic is in the wrong place.
- `rg -c "@HiltAndroidTest" --type kotlin` versus the total test count is a decent proxy for how testable your architecture actually is.

### 11 · 📚 References

- Hilt testing — setup, rule order, `@BindValue`, `@UninstallModules`, `@TestInstallIn` — <https://dagger.dev/hilt/testing>
- Hilt on Android (test dependencies and runner) — <https://developer.android.com/training/dependency-injection/hilt-android>
- Testing strategy — [17 · Testing](17-testing.md)

---

## Decision & migration

### 1 · In one line

🟠 Choose by **error timing, build cost, platform reach and team size** — Hilt for Android apps of any real size, Koin for KMP or iteration speed with verification in CI, manual DI for small or published code — and migrate only when a measured problem, not a preference, justifies touching every constructor in the app.

### 2 · The problem it solves

DI choice is one of the few decisions that is genuinely expensive to reverse: it appears in every constructor, every test, every module's build file. Teams therefore either agonise over it or migrate on fashion. Both are avoidable with an explicit scoring of what the app actually needs.

### 3 · Why it was designed this way

There is no winner because the options optimise different axes. Dagger/Hilt buys compile-time proof with build time. Koin buys build speed and KMP reach with runtime failure. Manual DI buys total simplicity with O(depth) plumbing. A scoring table is the honest way to present it, and the weights are yours.

### 4 · 🏗️ How it works internally

| Axis | Hilt | Plain Dagger | Koin | Manual |
|---|---|---|---|---|
| Error timing | ✅ Compile time, with dependency path | ✅ Compile time | ❌ Runtime (🟠 compile-time with the compiler plugin / annotations) | ✅ Compile time |
| Build time cost | ❌ KSP + aggregation | ❌ KSP | ✅ ~none classic; ❌ KSP with annotations | ✅ None |
| Android lifetimes | ✅ Standard component tree | ❌ You build it | 🟠 Integrations, managed by you | ❌ You build it |
| KMP | ❌ JVM/Android only | ❌ JVM only | ✅ First-class | ✅ Trivially |
| Learning curve | 🟠 Moderate; Dagger concepts still apply | ❌ Steep | ✅ Shallow | ✅ None |
| Refactor safety | ✅ Broken wiring fails the build | ✅ Same | 🟠 Only as good as your verification | ✅ Compiler-enforced, but noisy |
| Runtime cost | ✅ Field read + constructor | ✅ Same | 🟠 Map lookup + lambda | ✅ Direct call |
| Cross-module contribution | ✅ `@InstallIn` + multibindings | 🟠 Manual module lists | 🟠 Module lists | ❌ None |
| Test infrastructure | ✅ First-class | 🟠 Hand-built | ✅ Module override | ✅ Constructors |
| Ecosystem/hiring | ✅ Google-maintained, ubiquitous on Android | ✅ Google-maintained | ✅ Large community | ✅ n/a |

**Reading it:** the only axes where Hilt loses are build time, KMP, and learning curve. If none of those is your top-three problem, Hilt is the default for an Android app. If KMP is a requirement, Hilt is disqualified for the shared module regardless of everything else.

### 5 · Example

**Dagger → Hilt.** The bindings port unchanged; the work is entry points and components.

```kotlin
// Before: hand-written component and manual injection at every entry point.
@Singleton
@Component(modules = [NetworkModule::class, DataModule::class])
interface AppComponent {
    fun inject(activity: MainActivity)
    @Component.Factory interface Factory { fun create(@BindsInstance app: Application): AppComponent }
}

class MainActivity : AppCompatActivity() {
    @Inject lateinit var repository: ArticleRepository
    override fun onCreate(savedInstanceState: Bundle?) {
        (application as NewsApp).component.inject(this)   // manual, easy to forget
        super.onCreate(savedInstanceState)
    }
}
```

```kotlin
// After, step by step:
// 1. Add the Hilt plugin + ksp(hilt-android-compiler); annotate Application.
// 2. Add @InstallIn to each existing module — usually the ONLY module edit.
// 3. Replace manual inject() calls with @AndroidEntryPoint, one entry point at a time.
// 4. Delete the hand-written component when the last inject() call is gone.

@Module
@InstallIn(SingletonComponent::class)          // <- step 2, that is the whole change
object NetworkModule { /* unchanged */ }

@HiltAndroidApp
class NewsApp : Application()

@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    @Inject lateinit var repository: ArticleRepository
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)     // injection happens inside super
    }
}
```

**Koin → Hilt.** Order matters, and the first step is the one teams skip.

```kotlin
// Step 1 — remove hidden lookup FIRST, while still on Koin. This is the
// migration; the rest is mechanical. Every `by inject()` becomes a parameter.
// 🔴 before
class ArticleSyncer : KoinComponent {
    private val repository: ArticleRepository by inject()
}
// 🟢 after (still Koin — the module now supplies it)
class ArticleSyncer(private val repository: ArticleRepository)
```

```kotlin
// Step 2 — translate definitions mechanically:
//   single<T> { Impl(get()) }   ->  @Binds (interface) or @Provides (built object) + @Singleton
//   factory  { Impl(get()) }    ->  @Inject constructor, unscoped
//   scoped   { … }              ->  the matching Hilt component + scope
//   viewModel{ … }              ->  @HiltViewModel + @Inject constructor
@Module
@InstallIn(SingletonComponent::class)
internal interface DataBindings {
    @Binds fun articleRepository(impl: OfflineFirstArticleRepository): ArticleRepository
}

// Step 3 — run both containers during the transition. Hilt owns migrated
// bindings; Koin keeps the rest until its module list is empty. Then delete
// startKoin and the Koin dependencies.
```

**Should you migrate at all?** Usually not. Migrate when you can point at a measured problem:

| Signal | Migrate? | Cheaper alternative |
|---|---|---|
| Runtime DI crashes reached production more than once | ✅ Koin → Hilt is justified | Add `verify()`/compiler plugin to CI first, and re-measure |
| Build times dominated by KAPT | ❌ Not a DI problem | Migrate KAPT → KSP; keep the framework |
| Manual DI plumbing dominates every PR | ✅ Manual → Hilt | — |
| The team finds Dagger errors hard | ❌ | Two hours reading [Reading Dagger errors](#reading-dagger-errors) |
| A new KMP shared module is planned | 🟠 Partial | Koin/kotlin-inject in `:shared`, Hilt stays on Android |
| Anvil is in the codebase | ✅ Plan it — Anvil is deprecated and K1-only | Dagger KSP + Hilt aggregation covers most of it |
| "Hilt is the standard" | ❌ Not a reason on its own | Score the axes above against your real constraints |

### 6 · ⚠️ Caveats & gotchas

- **Big-bang DI migrations fail.** They touch every constructor and every test, so the branch cannot be kept green. Migrate one entry point or one feature slice per PR, with both mechanisms coexisting.
- **Do not migrate and refactor in the same commit.** "While I was moving this to Hilt I also fixed the scope" makes the diff unreviewable and the regression unbisectable.
- **Behaviour changes hide in scope translation.** A Koin `single` is per-`Koin`-instance; `@Singleton` is per-`SingletonComponent`. A Koin `factory` is a new instance per resolution; an unscoped Dagger binding is a new instance per *request*, including per `Provider.get()`. Audit anything stateful.
- **Tests are usually more work than production code.** Budget for the test-infrastructure rewrite explicitly, or it becomes the reason the migration stalls half-finished.
- **A half-finished migration is worse than either end state** — two mechanisms, two mental models, two failure modes. Set a deadline and a rollback plan.
- **Measure before and after**: cold start, build time (clean and incremental), and crash rate. Without numbers the migration cannot be judged, only defended.

### 7 · 🧠 Misconceptions

- **"Hilt is always the right choice."** Not for KMP shared modules, not for published libraries, and not always for a small single-module app where the whole graph is fifteen objects.
- **"Migrating to Hilt will speed up the app."** It will not measurably change runtime performance. It changes *error timing* and *lifetime correctness*. Sell it on that.
- **"You must pick one framework for the whole repo."** Hilt on Android plus Koin or kotlin-inject in `:shared` is a normal, working arrangement.
- **"Koin means you will ship DI crashes."** Only without verification. Koin's compiler plugin and `verify()` exist precisely to close that gap; the failure is skipping them, not choosing Koin.

### 8 · ✅❌ Pros & cons

| Migration | ✅ Gain | ❌ Cost |
|---|---|---|
| Manual → Hilt | Plumbing disappears; cross-module contribution becomes possible | Build time; new vocabulary; every entry point touched |
| Dagger → Hilt | Delete hand-written components; standard lifetimes; test support | Aggregation build cost; custom components may not map |
| Koin → Hilt | Wiring errors move to build time | Every `by inject()` must go; KSP round appears; tests rewritten |
| Hilt → Koin | Build time drops; KMP becomes possible | Compile-time proof lost unless verification is added and enforced |
| Anything → Anvil 🔵 | — | Deprecated, K1-only: do not |
| No migration | Zero risk; effort goes to product | The original problem, whatever it was, remains |

### 9 · 🎯 When to use / avoid

| Context | Choose | Avoid |
|---|---|---|
| New Android app, multi-module, team > 3 | Hilt | Plain Dagger |
| New Android app, single module, tiny graph | Manual DI | Any framework |
| KMP-first product | Koin or kotlin-inject in `:shared` | Hilt in shared code |
| Published library or SDK | Constructors + factory functions | Forcing a framework on consumers |
| Legacy Dagger app that works | Stay; add Hilt only for new entry points | A rewrite with no measured problem |
| Koin app with DI crashes in production | Add verification; then consider Hilt | Migrating before measuring |
| Anvil codebase | Plan a migration path now | Deepening the Anvil dependency |

### 10 · 🔍 How to observe it

- Score the axis table above with your team, weighting each axis 0–3 for *your* app. The result is usually unanimous and takes twenty minutes.
- Before/after evidence for any migration: Macrobenchmark cold start, `--scan` build times (clean and incremental), and DI-attributable crash rate from [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md).
- Track migration progress mechanically: `rg -c "by inject\(\)" --type kotlin` or the count of remaining `component.inject(this)` call sites — a number that must reach zero.
- Time-box a spike: migrate exactly one feature module and one test class, then extrapolate. If a single slice takes a week, the full migration is not a quarter.

### 11 · 📚 References

- Hilt on Android — <https://developer.android.com/training/dependency-injection/hilt-android>
- Dagger users guide — <https://dagger.dev/dev-guide/>
- Koin modules and definitions — <https://insert-koin.io/docs/reference/koin-core/modules>
- Anvil deprecation notice — <https://github.com/square/anvil>

---

## 🧩 Design patterns in play

DI frameworks are almost entirely creational patterns plus lifetime-aware graph ownership. The label matters less than the participant mapping and the direction of the dependency arrows.

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| Constructor injection | **Dependency Inversion (SOLID)** ✅ — *not* a GoF pattern | The consumer declares an abstraction it needs; something else decides the implementation. This is a principle, not a GoF pattern, and calling it "the DI pattern" muddles both. | High-level = use case/ViewModel · abstraction = interface owned by the consumer's module · low-level = repository/API impl · composition root wires them; arrows point from both sides at the abstraction. |
| `@Component` / `Dagger*Component` | **Abstract Factory** ✅ | Declares a family of related products (repositories, use cases, ViewModels) with consistent bindings and lifetimes; the concrete factory is generated. | AbstractFactory = the `@Component` interface · ConcreteFactory = `DaggerAppComponent` · Products = injected types · Client = entry points. Owns: the component owns the providers; consumers never own it. |
| `Foo_Factory` | **Factory Method** 🟡 | Encapsulates creation of exactly one product — but the "method" is generated and never overridden by a subclass, so the GoF inheritance mechanism is absent. | Creator = `Foo_Factory` · Product = `Foo` · Collaborators = `Provider` fields · Owner = the component. |
| `Provider<T>` | **Factory** 🟡 (not the GoF *Factory Method*) | `get()` produces or retrieves on demand; whether it allocates depends on the binding's scope. | Factory = `Provider<T>` · Product = `T` · Client = the injected class · Owner = component or registry. |
| `Lazy<T>` / `DoubleCheck` | **Proxy (virtual proxy)** 🟡 | Stands in for a not-yet-created object and materialises it on first access — the classic virtual-proxy role, though there is no shared interface with the subject. | Proxy = `DoubleCheck` · RealSubject = the dependency · Client = injected class · Also implements **double-checked locking** as an idiom. |
| Scoped binding | **Singleton** 🟡 — "**not** the GoF Singleton" | One instance shared per component instance, enforced by the component's field, *not* by a private constructor and a static accessor. The GoF Singleton controls its own instantiation; a scoped binding does not. | Instance = the scoped object · Owner = component instance · Access = memoising provider · Caveat = a second component means a second instance. |
| Koin's `Koin` context | **Service Locator** ✅ | A registry consumers query by key. This is the canonical implementation, not an approximation. | Locator = `Koin` instance · Registry = module definitions · Client = `get()`/`by inject()` · Dependency arrow points client → locator, which is why it is used at edges only. |
| `@IntoSet` / `@IntoMap` | **Registry / plugin architecture** 🟡 (an architectural idiom, not GoF) | Independent modules contribute implementations into a collection assembled by the framework and consumed by a host that knows none of them. | Registry = generated `SetFactory`/`MapFactory` · Plugins = contributed bindings · Host = router/factory/registry consumer · Wiring = compile-time aggregation. |
| `@AssistedFactory` | **Abstract Factory** 🟡 / **Builder-free partial application** | Combines graph-owned dependencies with caller-supplied arguments behind one interface; the implementation is generated. | Factory interface = `@AssistedFactory` · Assisted args = ID/`WorkerParameters` · Graph deps = providers · Product = the `@AssistedInject` type. |
| Hilt `@EntryPoint` | **Adapter** 🟡 | Adapts the generated component to an interface a non-Hilt class can consume. | Target = the `@EntryPoint` interface · Adaptee = generated component · Client = `ContentProvider`/initialiser/legacy class · Caveat: it is a locator by nature — keep it at edges. |
| `@Module` with `@Provides` for `Retrofit`/`OkHttp` | **Builder** 🟡 (the *product* uses Builder; the module does not) | The module method calls a real `*.Builder` — the Builder pattern belongs to Retrofit/OkHttp, not to Dagger. Calling `@Provides` "the Builder pattern" is wrong. | Builder = `Retrofit.Builder` · Director-ish = the `@Provides` method · Product = `Retrofit` · Owner = the component. |
| Interceptor lists assembled by multibindings | **Chain of Responsibility** ✅ (in OkHttp, not in Dagger) | The pattern lives in OkHttp's interceptor chain; DI only supplies the list — and note that set order is unspecified, so an ordered chain needs an explicit list. | Handlers = interceptors · Chain = `Interceptor.Chain` · DI role = assembling participants only. |

```mermaid
flowchart TD
  Component["@Component / Dagger*Component<br/>Abstract Factory"] --> Provider["Provider&lt;T&gt;<br/>Factory"]
  Provider --> Factory["Generated *_Factory<br/>Factory Method 🟡"]
  Factory --> Product["Injected object"]
  Lazyw["Lazy&lt;T&gt; / DoubleCheck<br/>Virtual Proxy 🟡"] --> Provider
  Registry["Set/Map multibinding<br/>Registry 🟡"] --> Product
  Koin["Koin context<br/>Service Locator ✅"] --> Definition["module definition"]
  Definition --> Product
```

Cross-references in the sibling guide: [creational patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) · [structural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) · [SOLID principles](https://github.com/sachin2dehury/android-design-patterns/blob/main/02-solid-principles.md).

---

## 🎤 Senior-level questions

> 💡 **Interview & Architecture Review Framing:** Senior DI questions rarely ask for annotation syntax; they test whether you understand **what code is generated**, **which component owns the reference**, and **when a failure surfaces** (compile time, process start, or screen navigation).

1. **Why did Dagger 2 choose compile-time code generation over runtime reflection, and what did that cost?**
   - **Core thesis:** Generate the exact code a careful engineer would write by hand so runtime resolution is plain field reads and constructor calls.
   - **Why it matters on Android:** No classpath scanning, no reflective instantiation on the cold-start path, R8 can shrink and inline normally because every reference is direct, and wiring errors fail the build with a full dependency path.
   - **Trade-off paid:** Every build pays for a KSP annotation-processing round per module, generated factory classes, and (under Hilt) an aggregation step on `:app`'s critical path.

2. **A scope annotation is just an annotation. What actually makes `@Singleton` produce one instance?**
   - **Core thesis:** The component instance owns the cache via `DoubleCheck.provider(…)`.
   - **Mechanism:** During validation Dagger checks that the scope annotation on the binding matches the component it is installed in; then in the generated component the binding's factory is wrapped in `DoubleCheck.provider(…)` and stored in a **field of that component instance**. `DoubleCheck.get()` uses double-checked locking over a `volatile` field: the first call constructs under a lock and publishes; subsequent calls take one volatile read. Because "one instance" is scoped to the component object's lifetime, two component instances yield two instances — which is why each Hilt test gets a clean graph.

3. **Why is `ViewModelComponent` a child of `ActivityRetainedComponent` rather than of `ActivityComponent`?**
   - **Core thesis:** ViewModels survive configuration changes and Activities do not, so the component hierarchy must forbid `ViewModel → Activity` edges at compile time.
   - **Mechanism:** If `ViewModelComponent` were a child of `ActivityComponent`, a ViewModel could legally depend on `Activity` bindings, and Dagger's scope rules would permit holding an Activity reference across a rotation — the exact leak ViewModels exist to prevent. Parenting it to `ActivityRetainedComponent` makes that dependency unrepresentable in the graph.

4. **Production bug: after rotating a screen a few times, LeakCanary reports a retained `Activity` with `DaggerSingletonComponent` in the path. Diagnose and fix.**
   - **Diagnosis:** Something app-scoped captured an Activity-lifetime object: an unqualified `Context` bound to the Activity, an `@ActivityContext` injected into a `@Singleton`, a listener registered on a `@Singleton` and never removed, or a `@Singleton` holding a `View`/`Fragment`.
   - **Fix:** Read the LeakCanary path to find the retaining field, then match lifetimes: if the object is genuinely per-screen, move it to `ActivityComponent` or `ActivityRetainedComponent`; if it is app-wide, require `@ApplicationContext` and expose a `Flow` instead of retaining a callback. Dagger rejects `@ActivityScoped`-into-`@Singleton` at compile time, so a runtime leak is almost always an unqualified `Context` or a manual listener registration.

5. **Production bug: cold start regressed 180 ms in the release that adopted Hilt. Is Hilt responsible?**
   - **Diagnosis:** Almost certainly not directly. Measure first with Macrobenchmark (`StartupTimingMetric`, `StartupMode.COLD`, release build, mid-tier device) and a Perfetto trace around `Application.onCreate`. Component construction only allocates provider objects and is sub-millisecond; what shows up in the trace is the *contents* — `Room.databaseBuilder().build()`, an analytics SDK, or a model load — pulled onto the startup path because `@Inject lateinit var` fields on `Application` are populated inside `super.onCreate()`.
   - **Fix:** Inject `Lazy<T>` or `Provider<T>` for anything not needed before the first frame, warm it in a background coroutine afterwards, and verify you did not simply shift the cost into the first frame's draw budget.

6. **Walk through `[Dagger/MissingBinding]` for `@IoDispatcher CoroutineDispatcher`, given that `CoroutineDispatcher` is bound.**
   - **Diagnosis:** A binding key is **type plus qualifier**, so `@IoDispatcher CoroutineDispatcher` and `CoroutineDispatcher` are distinct keys; an unqualified binding never satisfies a qualified request.
   - **Triage steps:** Read the first line for the exact missing key and qualifier, then read the dependency chain upward to see which entry point needed it and which component was being built (`…SingletonC`, `…ViewModelC`). Common causes: `SOURCE` retention on the qualifier annotation (invisible across compiled modules), a `@Module` installed in a component that is not an ancestor of the requester, or a missing Gradle module dependency on `:app`'s classpath.

7. **When is `Provider<T>` the right answer, and when is it hiding a design bug?**
   - **Right use:** Deferring an expensive dependency off a hot path, obtaining a fresh instance per operation from an unscoped binding, or legally crossing into a shorter-lived scope.
   - **Hiding a bug:** Using `Provider<T>` merely to silence `[Dagger/DependencyCycle]`. A cycle means two objects claim ownership of each other; deferring one edge makes the build pass while leaving the coupled design intact. Extract the shared state into a third object both depend on (for example, a `TokenStore` shared by `AuthInterceptor` and `TokenAuthenticator`, with refresh calls routed over a base `OkHttpClient`).

8. **Why is `@Binds` preferable to a pass-through `@Provides`, concretely?**
   - **Generated code difference:** `@Provides fun repo(impl: RealRepo): Repo = impl` generates a `Module_RepoFactory` class, may force the component to hold a module instance, and costs a method call plus null check per request. `@Binds` is an abstract compile-time alias: the interface key resolves straight to the implementation's provider and **generates zero runtime classes**.

9. **You have `Set<FeatureEntry>` contributed by eight feature modules. What does that cost, and what breaks?**
   - **Cost:** Every contributed class is reachable from the generated `SetFactory` (preventing R8 removal), injecting `Set<T>` eagerly constructs all elements at injection time (inject `Set<Provider<T>>` if construction is heavy), and each module participates in Hilt aggregation.
   - **Common pitfalls:** Forgetting `@JvmSuppressWildcards` (Kotlin generates `Set<? extends T>`, a different binding key), relying on `Set` iteration order (use `Map<Int, T>` when order matters), or forgetting to add the feature module to `:app`'s dependencies.

10. **How does `@HiltWorker` actually get its dependencies, and why does it fail on device but compile fine?**
    - **Mechanism:** `@HiltWorker` generates an `@AssistedFactory` for the worker (`Context` and `WorkerParameters` from WorkManager, remaining deps from Hilt) and binds it into a multibound map consumed by `HiltWorkerFactory`.
    - **Why it fails at runtime:** WorkManager only uses `HiltWorkerFactory` if `Application` implements `Configuration.Provider` **and** the default `androidx.work.WorkManagerInitializer` node is removed from `InitializationProvider` in `AndroidManifest.xml`. Miss either step and WorkManager falls back to reflection on a 2-arg constructor that does not exist.

11. **Your Koin app crashes only when a rarely used screen opens. What happened and what is the systemic fix?**
    - **Diagnosis:** Koin resolves keys at runtime, so a missing definition, typoed qualifier, unloaded module, or mismatched `parametersOf` call throws only when that screen's lambda executes.
    - **Systemic fix:** Run `Module.verify()` (or Koin's compiler plugin / KSP annotations) in CI to fail the build on missing definitions, and enforce constructor injection so `by inject()` does not hide dependencies inside domain/data classes.

12. **Why can mixing KAPT and KSP break a Dagger build, and how do you fix it?**
    - **Mechanism:** KSP analyses Kotlin symbols directly and runs before KAPT's Java stub generation, so a KSP processor cannot resolve types generated later by a KAPT processor. If an `@Inject` constructor references a KAPT-generated type, Dagger's KSP processor fails with an unresolved symbol that looks like a missing binding.
    - **Fix:** Migrate the remaining processor in that module to KSP (Dagger and Hilt support KSP natively via `ksp(...)`).

13. **What actually breaks if the Hilt Gradle plugin is missing from a feature module?**
    - **Mechanism:** KSP still generates `Hilt_MyFragment` and the members injector, but without `com.google.dagger.hilt.android` applied in that module, the ASM bytecode transform never rewrites `MyFragment`'s superclass from `Fragment` to `Hilt_MyFragment`. Injection never runs, leaving `@Inject lateinit var` fields uninitialised at runtime.

14. **How would you decide between Hilt and Koin for a new product with an iOS target?**
    - **Split by boundary:** Dagger and Hilt are JVM/Android-only and cannot compile in KMP `commonMain`, so `:shared` requires Koin, `kotlin-inject`, or Metro. The Android `:app` module can either use Hilt (bridging `:shared` exposures via `@Provides`) for compile-time Android lifecycle safety, or use Koin end-to-end with `verify()` enforced in CI.

15. **When is the correct answer "do not use a DI framework"?**
    - **Three clear cases:** (1) Any published library or SDK — never force a DI framework on consumers when constructors and factory functions suffice; (2) a single-module app with ~15 objects where a 40-line `AppContainer` is simpler than build plugins; and (3) pure stateless utilities or domain models with no lifecycle or transitive wiring pain.

---

## ✅ Best practices checklist

- [ ] 🔴 Use **constructor injection** for every class you construct; reserve member injection for Android classes the framework creates.
- [ ] 🔴 Keep service-locator lookups (`by inject()`, `EntryPointAccessors`, container reads) at composition roots and framework edges — never in domain, data or UI-state code.
- [ ] 🔴 Prefer `@Binds` in an `interface` module over a pass-through `@Provides`; use `@Provides` in an `object` module only when construction needs executable code.
- [ ] 🔴 Never bind unqualified `String`, `Boolean`, `Int` or `Long`. Bind a value class, `HttpUrl`, `Duration`, or add a `@Qualifier`.
- [ ] 🔴 Give qualifier annotations `BINARY` or `RUNTIME` retention; `SOURCE` retention makes them invisible to the processor in other modules.
- [ ] 🔴 Inject `CoroutineDispatcher` behind `@IoDispatcher`/`@DefaultDispatcher` instead of calling `Dispatchers.IO`/`Dispatchers.Default` inside repositories and use cases.
- [ ] 🔴 Inject `Clock`/`TimeSource` rather than calling `System.currentTimeMillis()`, `Instant.now()` or `LocalDate.now()` in business logic.
- [ ] 🔴 Use `@ApplicationContext` for anything at `SingletonComponent`; never let an app-scoped object hold an `Activity`, `Fragment` or `View`.
- [ ] 🔴 Scope for **identity**, not for speed: scope a binding when consumers must observe the same instance, and choose the shortest lifetime that satisfies that.
- [ ] 🔴 Use `@ActivityRetainedScoped` for flow state that must survive rotation and die with the screen — not `@Singleton` plus manual clearing.
- [ ] 🔴 Apply the Hilt Gradle plugin in **every** Android module containing `@AndroidEntryPoint` classes, not just `:app`.
- [ ] 🔴 For `@HiltWorker`, verify all three parts: the annotation, `Application : Configuration.Provider` supplying `HiltWorkerFactory`, and removal of `androidx.work.WorkManagerInitializer` from the manifest's `InitializationProvider`.
- [ ] 🔴 In Hilt tests, give `HiltAndroidRule` `order = 0` and mark `@BindValue` properties `@JvmField`, assigned at construction.
- [ ] 🔴 Use Dagger **KSP**, not KAPT, and keep a module's interdependent processors on one backend.
- [ ] 🔴 Do not add `-keepclasseswithmembernames class * { @javax.inject.Inject <init>(...); }` — it is a reflection-era rule that only blocks shrinking.
- [ ] 🔴 Read a Dagger error from its first line (the missing/duplicate key, including qualifier) and fix the graph at the ownership boundary, not at the nearest file that compiles.
- [ ] 🔴 Annotate multibound collection injection sites with `@JvmSuppressWildcards`.
- [ ] 🟠 Keep bindings next to the implementation they bind, in the owning module; keep `:app` to the entry point and app-level overrides.
- [ ] 🟠 Mark cross-module `@Module`s `internal` so features cannot couple to each other's bindings.
- [ ] 🟠 Use `@IntoSet`/`@IntoMap` for cross-module contribution instead of letting `:app` enumerate features — and use a `Map<Int, T>` when order matters.
- [ ] 🟠 Use `Lazy`/`Provider` for expensive objects off the first-frame path, then warm them deliberately in a background coroutine — and re-measure so startup cost has not simply become jank.
- [ ] 🟠 Break dependency cycles by redesigning ownership; use `Provider` to defer an edge only after that has been considered and rejected.
- [ ] 🟠 On Koin, run `Module.verify()` or the compiler plugin in CI, and treat any `by inject()` outside an Android entry point as a review finding.
- [ ] 🟠 Write most tests with constructors and fakes; reach for `@HiltAndroidTest` only when the Android graph itself is under test, and prefer `@TestInstallIn` over per-class `@UninstallModules`.
- [ ] 🟠 Before any DI migration, record cold start, clean and incremental build times, and DI-attributable crash rate — then migrate one feature slice per PR and re-measure.

---

**Previous:** [← 09 · App Architecture & Modularization](09-architecture-and-modularization.md) · **Index:** [README](README.md) · **Next:** [11 · Data & Persistence →](11-data-and-persistence.md)
