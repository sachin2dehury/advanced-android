# 10 · Dependency Injection at Scale

> Dependency injection means that a class receives the objects it needs and does not create them. That one habit makes a class testable. Everything else in this chapter, including the tools, is about who does the creating, how long each object lives, and when you find out that you connected something wrongly.

You need Kotlin classes and interfaces ([01](01-kotlin-language-deep-dive.md)), `ViewModel` ([07](07-lifecycle-viewmodel-navigation.md)) and the repository from [chapter 09](09-architecture-and-modularization.md), whose reading app continues here. You do not need Dagger or Hilt, or any idea of what an annotation processor is.

1. **Start here:** [wiring by hand until it hurts, then letting a tool do it](#-beginner-mental-model--60-second-intuition).
2. **Everyday use:** [DI vs Service Locator](#di-vs-service-locator-vs-manual-construction) · [AppContainer](#manual-di-with-an-appcontainer) · [Bindings](#bindings) · [Scopes](#scopes) · [Hilt's components](#hilts-component-hierarchy) · [Qualifiers, Provider, Lazy](#provider-lazy-and-qualifiers) · [Dispatchers, Context, time](#cross-cutting-concerns) · [Assisted injection](#assisted-injection) · [Entry points, ViewModels, Workers](#hilt-entry-points--integrations) · [Reading errors](#reading-dagger-errors) · [Testing](#testing-di) · [Exercises](#exercises)
3. **How it works, and large apps:** [Dagger's graph](#daggers-compile-time-graph) · [Hilt's bytecode transform](#hilts-bytecode-transform) · [Multibindings](#multibindings) · [Many modules](#multi-module-hilt-at-scale) · [What it costs](#dis-cost)
4. **Choosing:** [Koin](#koin) · [Other tools](#other-di-options) · [Decision & migration](#decision--migration)

For looking things up later: [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do parts 1 and 2, skipping "How it works internally". When a build fails with a page of Dagger output, go to [Reading errors](#reading-dagger-errors). Part 3 is for when you wonder what the tool does, or your app grows. Part 4 is for when you may choose the tool yourself.

Checked in December 2026 with Dagger and Hilt 2.61, `androidx.hilt` 1.4.0, KSP 2.3.16 and Koin 4.2.2. The generated code and the error messages in the opening and in "Reading errors" were produced by real builds and then shortened.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### A class that makes its own parts

In chapter 09 the reading app got a repository. The simplest way for a ViewModel to have one is to create it:

```kotlin
class FeedViewModel {
    private val repository = ArticlesRepository(ServerApi(HttpClient(Session())), SavedArticles())
    fun onSave(id: String) = repository.save(id)
}
```

(To keep the examples short enough to run as a plain Kotlin program, these ViewModels do not extend Android's `ViewModel`, and `SavedArticles` keeps the ticks in memory where the real app has a database.)

Now write a test that calls `onSave("1")` and checks that the article was saved. You cannot. The class built its own repository and keeps it private, so the test has no way to look inside. If the ViewModel also loaded articles, the test would call the real server.

So ask for the repository instead:

```kotlin
class FeedViewModel(private val repository: ArticlesRepository) {
    fun onSave(id: String) = repository.save(id)
}
```

A test passes in a repository with a made-up API, and it needs no library to do so. The things a class needs are its **dependencies**, and handing them in from outside is **dependency injection (DI)**. Through the constructor, as here, it is called constructor injection. You have now seen the whole idea. The rest of the chapter answers the question it raises: who builds the parts?

### Step 1: build them by hand

Somebody has to call the constructors. Here is the app, with its parts:

```kotlin
data class Article(val id: String, val title: String)

class Session { val token = "abc" }                       // who is signed in

class HttpClient(private val session: Session) {          // imagine this comes from a library
    fun get(path: String) = "GET $path with token ${session.token}"
}

interface ArticlesApi { fun download(): List<Article> }

class ServerApi(private val http: HttpClient) : ArticlesApi {
    override fun download(): List<Article> {
        println(http.get("/articles"))
        return listOf(Article("1", "Hello"), Article("2", "World"))
    }
}

class SavedArticles { val ids = mutableSetOf<String>() }

class ArticlesRepository(private val api: ArticlesApi, private val saved: SavedArticles) {
    fun articles() = api.download()
    fun save(id: String) { saved.ids += id }
    fun savedIds(): Set<String> = saved.ids
}

class SavedViewModel(private val repository: ArticlesRepository) {
    fun ids() = repository.savedIds()
}
```

```kotlin
fun main() {
    val feed = FeedViewModel(ArticlesRepository(ServerApi(HttpClient(Session())), SavedArticles()))
    val saved = SavedViewModel(ArticlesRepository(ServerApi(HttpClient(Session())), SavedArticles()))

    feed.onSave("1")
    println(saved.ids())      // prints []
}
```

It prints an empty set. The user saved an article and the Saved screen does not show it. Count the calls to `SavedArticles()`: there are two, so there are two lists of ticks.

This is the first real lesson. Building objects also decides **which of them are shared**. A `Session` or a database must exist once. These two screens should each have a ViewModel of their own. Nothing in the constructors says so.

### Step 2: put the building in one place

Move all the construction into one class that keeps the shared objects:

```kotlin
class AppContainer {
    private val session = Session()
    private val http = HttpClient(session)
    private val api: ArticlesApi = ServerApi(http)
    private val saved = SavedArticles()                    // one, shared

    private fun repository() = ArticlesRepository(api, saved)
    fun feedViewModel() = FeedViewModel(repository())      // a new one for each caller
    fun savedViewModel() = SavedViewModel(repository())
}

fun main() {
    val container = AppContainer()
    container.feedViewModel().onSave("1")
    println(container.savedViewModel().ids())              // prints [1]
}
```

Such a class is called a **container**. A `val` in it means "one, shared". A function means "a new one each time". Notice that no other class changed.

In an Android app you create it in your `Application` class, which exists once per process. For an app of this size, that is a finished solution. You could stop here, and many good apps do.

### Step 3: where it begins to hurt

Now let the app grow to eighty classes and eight feature modules. Three things happen.

**One new need means edits everywhere.** `ServerApi` should also log errors, so it needs a `Logger`. You add the parameter, and then the container, and the containers of the tests, and every other place that builds one. The compiler finds them for you, but you still make the edits.

**You keep the order in your head.** `http` needs `session`, so its line has to come after. Swap the first two lines in the container and Kotlin complains; with eighty lines you spend time on this.

**One file knows everything.** Every team edits the container for every new screen.

Look at the lines of the container again. `HttpClient(session)` says nothing new: the constructor already states that an `HttpClient` needs a `Session`. A program could write these lines, if you told it the few things that constructors do not say.

### Step 4: tell a tool what it cannot guess

**Dagger** is such a program. It runs during the build, reads your classes and writes the container as ordinary code. It is started by **KSP**, a part of the build that lets tools read your Kotlin code and generate more. You add small marks, called annotations.

To follow along in a plain Kotlin project, use this build file, and start the Kotlin file with `import dagger.*` and `import javax.inject.*`:

```kotlin
plugins {
    application
    id("org.jetbrains.kotlin.jvm") version "2.5.0"
    id("com.google.devtools.ksp") version "2.3.16"
}
repositories { mavenCentral() }
application { mainClass = "MainKt" }
dependencies {
    implementation("com.google.dagger:dagger:2.61")
    ksp("com.google.dagger:dagger-compiler:2.61")
}
```

*"You may build this yourself."* The constructor lists the needs:

```kotlin
class ServerApi @Inject constructor(private val http: HttpClient) : ArticlesApi { /* … */ }
class ArticlesRepository @Inject constructor(
    private val api: ArticlesApi, private val saved: SavedArticles,
) { /* … */ }
class FeedViewModel @Inject constructor(private val repository: ArticlesRepository) { /* … */ }
class SavedViewModel @Inject constructor(private val repository: ArticlesRepository) { /* … */ }
```

*"Keep one and share it."*

```kotlin
@Singleton class Session @Inject constructor() { val token = "abc" }
@Singleton class SavedArticles @Inject constructor() { val ids = mutableSetOf<String>() }
```

*"This class is not mine, so here is how to build it."* You cannot put `@Inject` into a library's `HttpClient`, so you write a function:

```kotlin
@Module
object NetworkModule {
    @Provides @Singleton
    fun httpClient(session: Session): HttpClient = HttpClient(session)
}
```

*"When someone asks for the interface, use this class."* An interface has no constructor:

```kotlin
@Module
interface DataModule {
    @Binds fun api(impl: ServerApi): ArticlesApi
}
```

(A Dagger *module* is a list of such instructions. It has nothing to do with the Gradle modules of chapter 09.)

*"This is what I want to be able to ask for."*

```kotlin
@Singleton
@Component(modules = [NetworkModule::class, DataModule::class])
interface AppComponent {
    fun feedViewModel(): FeedViewModel
    fun savedViewModel(): SavedViewModel
}

fun main() {
    val component = DaggerAppComponent.create()            // the class Dagger wrote
    component.feedViewModel().onSave("1")
    println(component.savedViewModel().ids())              // prints [1]
}
```

### Step 5: read what it wrote

There is no magic in the result, and you should see that once. After a build, the folder `build/generated/ksp` contains `DaggerAppComponent.java`. This is its heart, with nothing changed but the comments:

```java
ServerApi serverApi() {
  return new ServerApi(httpClientProvider.get());
}

ArticlesRepository articlesRepository() {
  return new ArticlesRepository(serverApi(), savedArticlesProvider.get());
}

private void initialize() {
  // the shared ones, in the right order
  this.sessionProvider = DoubleCheck.provider(Session_Factory.create());
  this.httpClientProvider = DoubleCheck.provider(NetworkModule_HttpClientFactory.create(sessionProvider));
  this.savedArticlesProvider = DoubleCheck.provider(SavedArticles_Factory.create());
}

public FeedViewModel feedViewModel() {
  return new FeedViewModel(articlesRepository());
}
```

Hold it beside your `AppContainer`. It is the same class. `new` is how Java calls a constructor. A **provider** is an object with a `get()` function that hands over the thing. `DoubleCheck` is a wrapper that creates the thing the first time and returns the same one afterwards, even if two threads ask at once. That is all `@Singleton` does.

The `Logger` from step 3 is now one edit: add the parameter to `ServerApi` and build. Dagger rewrites the rest, provided it knows how to make a `Logger`.

### Step 6: forget something

Delete the `@Binds` line and build:

```text
e: [ksp] Main.kt:52: [Dagger/MissingBinding] ArticlesApi cannot be provided without an
         @Provides-annotated method.

    ArticlesApi is injected at
        [AppComponent] ArticlesRepository(api, …)
    ArticlesRepository is injected at
        [AppComponent] FeedViewModel(repository)
    FeedViewModel is requested at
        [AppComponent] AppComponent.feedViewModel()
```

Read the first line for *what* is missing: Dagger does not know how to get an `ArticlesApi`. Read downwards for *who wanted it*: the parameter `api` of `ArticlesRepository`, which `FeedViewModel` needs, which you asked for in `AppComponent`. The fix belongs to the first line: say which class to use.

The build stopped. Without this check, the app would have started and crashed when somebody opened the feed. That is the main thing you buy.

### Step 7: Android builds some objects itself

One problem remains. You never write `MainActivity(repository)`. Android creates your Activities, and it knows nothing about your container. So each Activity must fetch what it needs, at the right moment, and there must be containers that live as long as the app, a screen or a ViewModel.

**Hilt** is a layer on top of Dagger that does this part. It brings ready-made components for Android's lifetimes, so you no longer write `AppComponent`:

```kotlin
@HiltAndroidApp
class ReadingApp : Application()

@Module
@InstallIn(SingletonComponent::class)                      // "for the whole app"
interface DataModule {
    @Binds fun api(impl: ServerApi): ArticlesApi
}
// NetworkModule gets the same @InstallIn line. AppComponent is deleted.

@HiltViewModel
class FeedViewModel @Inject constructor(
    private val repository: ArticlesRepository,
) : ViewModel() { /* … */ }

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    private val viewModel: FeedViewModel by viewModels()   // created by Hilt, with its repository
}
```

`ReadingApp` must be named in the manifest: `<application android:name=".ReadingApp" …>`.

The setup is two plugins and two libraries:

```kotlin
// app/build.gradle.kts (versions belong in the root build file or the version catalog)
plugins {
    id("com.google.devtools.ksp")
    id("com.google.dagger.hilt.android")
}
dependencies {
    implementation("com.google.dagger:hilt-android:2.61")
    ksp("com.google.dagger:hilt-compiler:2.61")
}
```

> **If the build fails with "Provided Metadata instance has version 2.5.0, while maximum supported version is 2.4.0":** Hilt 2.61 came out before it could read classes from Kotlin 2.5. Adding `ksp("org.jetbrains.kotlin:kotlin-metadata-jvm:2.5.0")` fixed it in our test project; staying on Kotlin 2.4 also works. Remove the line when a newer Hilt no longer needs it. The Hilt plugin also requires AGP 9 or newer since version 2.59.

### What you have, and when not to use it

| You wrote by hand | The tool's word for it | More |
|---|---|---|
| A constructor parameter | `@Inject constructor` | [Bindings](#bindings) |
| `HttpClient(session)` in the container | `@Provides` in a module | [Bindings](#bindings) |
| `val api: ArticlesApi = ServerApi(http)` | `@Binds` | [Bindings](#bindings) |
| `private val saved` in the container | a scope, such as `@Singleton` | [Scopes](#scopes) |
| `AppContainer` | a component | [Hilt's components](#hilts-component-hierarchy) |

The tool costs build time, new words and error messages like the one above. For a small app with fifteen shared objects, the container from step 2 is easier to understand and builds faster. Google's guidance accepts either for a simple app, and recommends Hilt once you have several screens with ViewModels, or WorkManager. A library that you publish should use neither: let its users call a constructor.

Whichever you choose, the classes look the same. That is worth remembering, because it means that the choice can be changed.

---

## DI vs Service Locator vs manual construction

### 1 · In one line
✅ A class can create its parts, fetch them from a common store, or be given them. Only the last tells the reader, the test and the compiler what the class needs.

### 2 · The problem it solves
The opening moved from *creating* to *being given*. There is a tempting third way in between. Put everything into one global object and let each class help itself:

```kotlin
class FeedViewModel {
    private val repository = Registry.get<ArticlesRepository>()
}
```

Such a store is a **service locator**. It removes the wiring at once, and it hides the needs. `FeedViewModel()` looks as if it needs nothing. Create it in a test, or before `Registry` has been filled, and it crashes. If only the "Export" screen uses some class, the crash waits until somebody opens "Export".

Android went through all of these. Early apps used static singletons such as `ApiClient.getInstance(context)`, so a test got the real network or an exception. Then came libraries such as RoboGuice that looked for constructors while the app was running (*reflection*), which slowed the start and reported mistakes only when a screen opened. Dagger 1 (2012) moved part of the work into the build, and Dagger 2 (2015) all of it.

### 3 · Example

```kotlin
// 🔴 Service locator hidden inside domain code.
// Compiles. Fails while running, on one screen.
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

### 4 · Why it was designed this way

Android's constraint set is unusual: cold start is user-visible, the framework — not you — constructs Activities, Services and Workers, and objects have wildly different lifetimes (process, retained-across-rotation, per-Activity, per-request). Compile-time DI won on Android because a wiring error found by CI is free and one found by a user is a crash-rate regression. The cost — build time and generated code — is paid by machines, once per build.

### 5 · 🏗️ How it works internally

- **Manual construction** — ordinary Kotlin. The compiler checks the call, there is no framework. Failure mode: a constructor change ripples through every intermediate layer that has to pass the new argument down.
- **Dagger/Hilt** — a program that runs during the build (an *annotation processor*) works out who needs whom, checks that nothing is missing and nothing goes in a circle, and writes plain Java. Nothing is looked up while the app runs: `component.repo()` is a field read and a constructor call.
- **Service locator (including Koin's `get()`)** — definitions live in a runtime map keyed by type + qualifier. `get<Repo>()` hashes the key, runs the definition lambda, and recurses into nested `get()` calls. A missing key throws when the lambda runs.

The consequence table is the whole reason to care:

| Consequence | Manual | Dagger/Hilt | Service locator / Koin |
|---|---|---|---|
| Wiring error surfaces | Kotlin compile error | KSP error with a full dependency path | Exception at first resolution |
| Test seam | Constructor | Constructor + module replacement | Module override, or a global you must reset |
| Build cost | None | Code generation, plus Hilt's collecting step | Almost none; some with Koin's compiler plugin |
| Startup cost | Only what you construct | Provider field init, then lazy | `startKoin` builds the registry; `single` bodies run on first request |
| Refactor safety | Compiler-enforced but noisy | Compiler-enforced and centralised | Silent until that screen opens |
| Can you see what a class needs? | Yes | Yes, in the constructor | Not where a class calls `get()` or `by inject()` itself |

### 6 · ⚠️ Caveats & gotchas

- "We use Hilt" says nothing about whether you inject dependencies. `@Inject lateinit var` fields plus `EntryPointAccessors` sprinkled through domain classes is a service locator that happens to be generated by Dagger.
- A locator moves errors from build time to run time *unevenly*: the common path runs on every launch, so the failure lands on the rare screen, in the rare locale, for the rare user.
- Constructor injection is not free of hazards — a constructor that starts a coroutine or touches disk makes graph construction do I/O. Constructors should store what they are given and do nothing else.
- Manual construction hides a second cost: every intermediate class that exists only to pass a dependency down is a class you must edit on every signature change, and a merge conflict for another team.

### 7 · 🧠 Misconceptions

- **"DI requires a framework."** No — DI is the constructor parameter. Frameworks automate *transitive* wiring; nothing else about the pattern needs codegen.
- **"Service locator is always an anti-pattern."** At the *edges* — `ContentProvider`, a `View` inflated by the system, a legacy module you cannot change — a locator is the only option. Hilt has a checked version of one, called `@EntryPoint`, for just these cases.
- **"Compile-time DI proves the app is correct."** It proves that every need can be met and that there is no circle. (The set of objects and their needs is called the *graph*.) It cannot prove you bound the *right* implementation, scoped it correctly, or that `RealPaymentsApi` points at production.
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
✅ One container class, created by your `Application`, plus constructor injection everywhere else, is complete dependency injection. It becomes a burden only when many things must be passed through many layers.

### 2 · The problem it solves
You have the `AppContainer` from step 2 of the opening and want to use it in a real app. There is one obstacle. Android creates your Activities, so you cannot hand the container to their constructor.

The answer is a single lookup. The `Application` object exists before any Activity, and every Activity can reach it: `(application as NewsApp).container`. That is a service locator, used once, at the edge, where nothing else works. From there on, everything goes through constructors again.

With a network service, a database, a few repositories and ten ViewModels, this is the whole job.

### 3 · Example

```kotlin
class AppContainer(private val app: Application) {

    private val database: AppDatabase by lazy {
        Room.databaseBuilder<AppDatabase>(app, "articles.db")
            .setDriver(BundledSQLiteDriver())      // required by Room 3, chapter 11
            .build()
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

Now watch it grow. The server wants a session token with every call. `SessionStore` is needed at the bottom, and the container is at the top:

```kotlin
// 🔴 Three classes now take a SessionStore. Only the last one uses it.
class SyncScheduler(context: Context, session: SessionStore) {
    private val repository = ArticleRepositoryFactory(context, session).create()   // passes it on
}
class ArticleRepositoryFactory(private val context: Context, private val session: SessionStore) {
    fun create() = OfflineFirstArticleRepository(ArticleDatabase.open(context), articleApi(session))   // passes it on
}
fun articleApi(session: SessionStore): ArticleApi =
    Retrofit.Builder()
        .baseUrl("https://api.example.internal/")
        .client(OkHttpClient.Builder().addInterceptor(TokenInterceptor(session)).build())   // uses it
        .build()
        .create(ArticleApi::class.java)
```

This is called *plumbing*: parameters that a class receives only to hand them on. Part of the cure costs nothing. Let `SyncScheduler` take a finished `ArticleRepository`, and let the container build everything, side by side and not one inside the other. Then a new need is one edit in the container.

What remains is the container itself. Feature flags, analytics and a clock each add lines to it, and with eight feature modules every team is editing that one file.

### 4 · Why it was designed this way

Android itself creates your Activities, Fragments, Services and Workers. Giving these classes one lookup, and building everything else in the normal way, keeps the exception small and easy to see. The place where all the concrete classes are put together is called the **composition root**; here it is the container.

### 5 · 🏗️ How it works internally

There is nothing internal; it is Kotlin. The mechanisms are:

- `by lazy {}` on container properties, so process-scoped objects are created on first use rather than in `Application.onCreate()`. By default it is safe when two threads ask at once, just as Dagger's `DoubleCheck` is.
- `viewModelFactory { initializer { … } }`. Android creates ViewModels too, so that they survive a rotation. A *factory* is where you tell it how.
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

### 6 · ⚠️ Caveats & gotchas

- Storing an `Activity`, `Fragment`, `View` or their `Context` in `AppContainer` leaks it for the life of the process. The container must only ever see `Application`.
- `by lazy` is per-property, not per-process. If a second container appears — a test, or a second process declared with `android:process`, you get two instances. With two Room objects for one file, a change made through one does not refresh the queries of the other.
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

- Manual dependency injection — <https://developer.android.com/training/dependency-injection/manual>
- Creational patterns in the sibling guide — <https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md>

---

## Bindings

### 1 · In one line
✅ A binding is one instruction of the form "to get X, do this". There are four kinds, and which one you need depends on whether you own the class, whether it is an interface, and whether the object already exists.

### 2 · The problem it solves
Dagger can call a constructor marked `@Inject`. Three things in the opening did not fit that:

- `ArticlesApi` is an interface. It has no constructor.
- `HttpClient` came from a library. You cannot write `@Inject` into someone else's class, and real ones such as `OkHttpClient` or a Room database are made with builders.
- Some objects exist before Dagger starts, such as the `Application` that Android made, or a setting from the build.

Each has its own instruction:

| You have | You write |
|---|---|
| A class of your own | `@Inject constructor` |
| An interface and the class to use for it | `@Binds` |
| A class you cannot change, or one that needs code to build | `@Provides` |
| An object that already exists | `@BindsInstance` |

When Dagger looks for an instruction it goes by the type, plus a label if there is one (the *qualifier*, explained [later](#provider-lazy-and-qualifiers)). The two together are the **key**. For one key there must be exactly one instruction.

### 3 · Example

In plain Dagger you list the modules in a `@Component`. In Hilt you write `@InstallIn(…)` on the module instead. The modules below work with Hilt once you add that line. Both can supply the `Application`: Hilt does it by itself, plain Dagger through the component at the end.

```kotlin
// 🔴 Three avoidable mistakes in four lines.
@Module
class NetworkModule {                                     // 1. a class: the component must keep an instance
    @Provides fun repository(impl: OfflineFirstRepo): ArticleRepository = impl  // 2. only returns its argument
    @Provides fun baseUrl(): String = "https://api.example.internal/"           // 3. the key is "String": who else wants one?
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
    fun okHttp(app: Application): OkHttpClient =
        OkHttpClient.Builder()
            .cache(Cache(File(app.cacheDir, "http"), 20L * 1024 * 1024))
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

### 4 · Why it was designed this way

You could do without `@Binds` by writing `@Provides fun repo(impl: RealRepo): Repo = impl`. That works. But it is a function that must be generated for, called and checked, only to return what it was given. With `@Binds` there is no body, so Dagger can see during the build that `Repo` simply *means* `RealRepo`, and use that class directly.

### 5 · 🏗️ How it works internally

| Declaration | What the processor does | Generated artefacts |
|---|---|---|
| `@Inject constructor` | Creates a binding for the class key | `Foo_Factory` |
| `@Binds` (abstract) | Records `Interface → Impl` as an alias; resolution follows it | **none** — the alias is erased |
| `@Provides` (concrete) | Creates a binding backed by a call to the module method | `Module_MethodFactory`, plus a module instance unless the method is static |
| `@BindsInstance` on a component-factory parameter | Binds a value supplied at component creation | an `InstanceFactory.create(value)` field |
| `@Component` | Emits the graph | `DaggerFooComponent` |
| `@Subcomponent` | Emits a child graph that can see the parent's bindings | `FooSubcomponentImpl`, nested in the parent |

Here is the difference in real output, for `ArticlesApi` in the opening example:

```java
// @Provides fun api(impl: ServerApi): ArticlesApi = impl
// → an extra class, DataModule_ApiFactory, and an extra call with a null check:
ArticlesApi articlesApi() {
  return DataModule_ApiFactory.api(serverApi());
}

// @Binds fun api(impl: ServerApi): ArticlesApi
// → nothing. The component writes serverApi() wherever an ArticlesApi is needed.
```

It is one class and one call per interface. That hardly matters while the app runs; it is less code to generate and compile, and `@Binds` says what you mean.

Since Dagger 2.60 a `@Binds` function may also have *no* parameter. It then declares an `@Inject` class as bound in this module. This is new, so expect to meet the one-parameter form nearly everywhere.

### 6 · ⚠️ Caveats & gotchas

- **`@Binds` methods must be abstract, have at most one parameter, and that parameter must be a kind of the return type.** A `@Binds` with a body, or in an `object`, is a build error, explained in [Reading Dagger errors](#reading-dagger-errors).
- **Do not mix abstract `@Binds` with non-static `@Provides` in one module.** Simple rule: `interface` module for `@Binds`, `object` module for `@Provides`, or put `@Provides` in a `companion object`.
- **Unqualified `String`, `Boolean` and `Long` bindings are graph-wide collisions waiting to happen.** Bind `HttpUrl`, `Duration` or a value class instead; two features binding an unqualified `String` is a duplicate-binding build failure at best and the wrong value at worst.
- **A `@Provides` function must not return null** unless its return type is nullable. Dagger checks the result and throws otherwise. This matters mostly for functions that return something from Java.
- **`@BindsInstance` binds the instance under the declared *type*, not its supertypes.** Binding `Application` does not make `Context` available; Hilt offers `@ApplicationContext` for that.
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
| `@Binds` | No generated code; says what it means | Only in an interface or abstract class; no logic |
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
- `rg -nU "@Module[^{]{0,200}\n\s*(internal )?class \w+" --type kotlin` finds modules written as a `class`. If their `@Provides` functions are not in a `companion object`, the component must keep an instance.
- APK Analyzer on a release build: search the dex for `_Factory` to see what survived R8.

### 11 · 📚 References

- Dagger users guide — modules, components, `@Binds`, `@BindsInstance` — <https://dagger.dev/dev-guide/>
- Hilt modules on Android — <https://developer.android.com/training/dependency-injection/hilt-android>

---

## Scopes

### 1 · In one line
✅ A scope answers one question: when two classes ask for the same thing, do they get the same object? `@Singleton`, `@ActivityScoped` and the others say yes, for as long as one particular component lives.

### 2 · The problem it solves
Take the opening example and delete `@Singleton` from `SavedArticles`. It still builds. Run it and it prints `[]` again: the feed and the Saved screen each got their own list. Dagger did what it does by default, which is to create a new object for every request.

So a missing scope is not an error. It is a silent bug, and it appears whenever an object holds something that others must see: a cache, the signed-in session, an open connection.

The opposite mistake is just as quiet. If you mark everything `@Singleton`, nothing is ever released, and the contents of the shopping basket are still there after the user has left the checkout.

### 3 · Example

```kotlin
// 🔴 Two mistakes. Written by hand, both would compile and leak.
// Hilt refuses both: the app-wide component has no Activity to offer (MissingBinding),
// and it may not hold an @ActivityScoped object (IncompatiblyScopedBindings).

@Singleton
class CheckoutTracker @Inject constructor(
    private val activity: Activity,   // app-scoped object holding an Activity
) { /* leaks the Activity for the life of the process */ }

@Singleton
class SessionCache @Inject constructor(
    private val draft: CheckoutDraft, // suppose CheckoutDraft is @ActivityScoped
)
```

```kotlin
// 🟢 Scope only what must be shared, at the shortest lifetime that works.

// Shared state that two screens must agree on -> scoped. If checkout is an Activity of
// its own, the retained-Activity lifetime fits: it survives rotation and goes when the Activity is finished.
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

Whether two requests give the same object can be tested, so there is no need to argue about it. With the component from the opening, plus one more function `fun savedArticles(): SavedArticles`:

```kotlin
@Test fun `saved articles are shared within one component`() {
    val component = DaggerAppComponent.create()
    assertSame(component.savedArticles(), component.savedArticles())

    val other = DaggerAppComponent.create()
    assertNotSame(component.savedArticles(), other.savedArticles())   // two components, two "singletons"
}
```

**In an app with a single Activity, think again.** There, `@ActivityRetainedScoped` lasts nearly as long as the app: leaving the checkout does not end it, and the old basket is still there on the next visit. Then keep the draft in a ViewModel that belongs to the checkout *flow*, so that it goes when the user leaves the flow ([chapter 07](07-lifecycle-viewmodel-navigation.md)), or in the database.

### 4 · Why it was designed this way

Dagger creates a new object by default because most objects are small, hold nothing and are cheap to make again. Keeping one costs memory, so you have to ask for it. And once you have asked, Dagger can check something you would easily miss: that an object with a long life never holds one with a shorter life. That mistake is how an Activity stays in memory after it has been closed, which is called a **leak**.

### 5 · 🏗️ How it works internally

1. A `@Scope`-annotated annotation is metadata; it has no behaviour of its own.
2. During validation, Dagger requires that a scoped binding is installed in a component carrying the same scope annotation. `@ActivityScoped` in a `SingletonComponent` module is a build error.
3. For each scoped binding, the generated component wraps the code that creates it: `DoubleCheck.provider(Foo_Factory.create(…))`. That wrapper is a **field of the component instance**, so the cache dies with the component.
4. Validation walks dependencies: a binding scoped to a component may only depend on bindings visible in that component or its ancestors. Since ancestors outlive descendants, this rule is exactly "never hold a reference to something shorter-lived than you".

```mermaid
flowchart LR
  C1["Component instance A"] --> D1["DoubleCheck field"] --> I1["Repository instance A"]
  C2["Component instance B"] --> D2["DoubleCheck field"] --> I2["Repository instance B"]
```

Two component instances ⇒ two "singletons". That is not a bug; it is the definition. It is also why Hilt can give every test a fresh `@Singleton`: it creates a new component for each.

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
- **"`@Reusable` is a scope like the others."** It belongs to no component. It says that Dagger *may* keep an object and hand it out again, and may also create several. It suits something without state that is slow to create. Never use it for shared state.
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
| Draft shared by the screens of one Activity | ✅ `@ActivityRetainedScoped`; in a single-Activity app, a ViewModel for the flow | A `@Singleton` cleared manually — that is a leak with extra steps |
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

## Hilt's component hierarchy

### 1 · In one line
✅ Hilt has a ready-made container for each lifetime Android has: the app, an Activity, a ViewModel, a Fragment, a View, a Service. You say which one an instruction belongs to with `@InstallIn`.

### 2 · The problem it solves
A basket should survive a rotation and be empty the next time the user shops. `@Singleton` is too long. "New each time" is too short. You need a container that lives exactly as long as that visit.

With plain Dagger you would write a component for the app, one for each Activity and one for each Fragment, and create and drop them at the right lifecycle calls. Everybody wrote the same code, and many got the part about rotation wrong.

Hilt supplies the set. The question that remains is the interesting one: *how long should this object live?*

### 3 · Example

```kotlin
// 🔴 Three times the wrong lifetime. None of this builds.
@Module
@InstallIn(SingletonComponent::class)
object BadModule {
    @Provides @ActivityScoped                        // wrong scope for this component: build error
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
        Room.databaseBuilder<AppDatabase>(context, "articles.db")
            .setDriver(BundledSQLiteDriver())
            .build()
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

### 4 · Why it was designed this way

The components form a tree that follows Android's own lifetimes. `ActivityRetainedComponent` exists because `ViewModel`s survive configuration changes while `Activity` instances do not — it belongs to the Activity as the *user* sees it, however often the object behind it is replaced. `ViewModelComponent` is a child of the retained component rather than of `ActivityComponent` for exactly that reason: a ViewModel must not be able to reach an `Activity`.

### 5 · 🏗️ How it works internally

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
| `ActivityRetainedComponent` | `@ActivityRetainedScoped` | the first `Activity#onCreate()` | the last `Activity#onDestroy()`; it **survives configuration changes** | `ActivityRetainedLifecycle` |
| `ViewModelComponent` | `@ViewModelScoped` | `ViewModel` created | `ViewModel` destroyed | `SavedStateHandle`, `ViewModelLifecycle` |
| `ActivityComponent` | `@ActivityScoped` | `Activity#onCreate()` | `Activity#onDestroy()` | `Activity`, `FragmentActivity`, `@ActivityContext Context` |
| `FragmentComponent` | `@FragmentScoped` | `Fragment#onAttach()` | `Fragment#onDestroy()` | `Fragment` |
| `ViewComponent` | `@ViewScoped` | `View#super()` | `View` destroyed | `View` |
| `ViewWithFragmentComponent` | `@ViewScoped` | `View#super()` | `View` destroyed | `View` (and `Fragment`, from its parent) |
| `ServiceComponent` | `@ServiceScoped` | `Service#onCreate()` | `Service#onDestroy()` | `Service` |

The visibility rule follows from the tree: a binding in a child may depend on anything in an ancestor; nothing may depend on a descendant. So a `@Singleton` repository cannot take an `Activity`, and a `@ViewModelScoped` object cannot take a `Fragment` — the compiler enforces it.

> `ActivityRetainedComponent` is created at `Activity#onCreate()` and destroyed at `Activity#onDestroy()` as Dagger's table states, with the crucial qualifier that it is *retained across configuration changes* — it is backed by the same retained-instance mechanism as `ViewModel`, so a rotation does not recreate it.

### 6 · ⚠️ Caveats & gotchas

- **`@ActivityRetainedScoped` is the one people forget.** State that must survive rotation and end with the *Activity* belongs there; `@Singleton` in its place gives you "the old basket is still there".
- **A new `Activity` instance means a new `ActivityComponent`** — but the *same* `ActivityRetainedComponent` across a configuration change. Objects in the two components have visibly different behaviour after a rotation.
- **Every Fragment instance gets its own `FragmentComponent`.** `@FragmentScoped` does not mean "shared by all fragments".
- **`ViewWithFragmentComponent` requires `@WithFragmentBindings` on the `@AndroidEntryPoint` View**; without it, a custom View inside a Fragment gets `ViewComponent` and cannot see `Fragment` bindings.
- **`ServiceComponent` is a direct child of `SingletonComponent`.** A Service cannot see Activity or ViewModel bindings — relevant for foreground services that "just need the same object the screen uses". That object belongs in `SingletonComponent`.
- **Custom components are possible (`@DefineComponent`) but rarely worth it.** They cannot be inserted arbitrarily into the tree and they lose the automatic lifecycle management that is Hilt's entire value.

### 7 · 🧠 Misconceptions

- **"`ViewModelComponent` is a child of `ActivityComponent`."** It is a child of `ActivityRetainedComponent`. If it were a child of `ActivityComponent`, a ViewModel could depend on an `Activity` — the exact leak ViewModels exist to prevent.
- **"`ActivityRetainedComponent` and `ViewModelComponent` are the same thing."** The retained component is shared by *all* ViewModels of that Activity; each ViewModel gets its own `ViewModelComponent`. Sharing state between two ViewModels of one screen is `@ActivityRetainedScoped`, not `@ViewModelScoped`.
- **"`@Singleton` means it exists for the app."** It exists for the `SingletonComponent` instance. In Hilt tests a new one is created for every test function.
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
| State of a flow that has its own Activity | `ActivityRetainedComponent`; in a single-Activity app use a ViewModel scoped to the flow | `SingletonComponent` cleared by hand |
| One ViewModel's paging/scroll cache | `ViewModelComponent` | `ActivityRetainedComponent` |
| Snackbar host, dialog manager, `Activity`-context objects | `ActivityComponent` | Anything above it |
| Fragment-specific presenter | `FragmentComponent` | `ActivityComponent`, which outlives the Fragment |
| Foreground-service state | `ServiceComponent` | `ActivityComponent` — not an ancestor |
| A lifetime Android does not have | 🟠 `@DefineComponent`, reluctantly | Inventing a scope with no component |

### 10 · 🔍 How to observe it

- Read the generated tree: `app/build/generated/hilt/component_sources/debug/…/App_HiltComponents.java` (named after your `Application` class) has one nested class per component.
- Log identity across a rotation: inject the same `@ActivityRetainedScoped` object in two ViewModels and print `System.identityHashCode(it)` — identical before and after rotation, different after finishing the Activity.
- LeakCanary after rotation: a retained `Activity` almost always means a binding scoped above `ActivityComponent` captured it.
- `adb shell dumpsys meminfo <package>` before and after repeatedly entering/leaving a flow shows whether component-scoped objects are actually being released.

### 11 · 📚 References

- Hilt component hierarchy, lifetimes and default bindings — <https://dagger.dev/hilt/components>
- Dependency injection with Hilt (Android guide) — <https://developer.android.com/training/dependency-injection/hilt-android>

---

## Provider, Lazy, and qualifiers

### 1 · In one line
✅ Three small additions to a constructor parameter: a label when the type is not enough (`@IoDispatcher`), `Provider<T>` for "give me one whenever I ask", and `Lazy<T>` for "make it the first time I need it, then keep it".

### 2 · The problem it solves
**Two things of one type.** A repository needs the coroutine dispatcher for disk and network work, and a report needs the one for calculations. Both have the type `CoroutineDispatcher`. Dagger goes by type, so it cannot tell them apart. You need a label, which is called a **qualifier**.

**Something expensive you may not need.** An export screen has a PDF engine that takes 40 ms to build. Most visitors never press Export, yet the engine is built with the screen, because injected objects are created together with the class that asks for them.

**A new one each time.** Every export should write its own trace, so one `RequestTracer` given to the constructor is not enough.

### 3 · Example

```kotlin
// 🔴 Everything eager and everything ambiguous.
class ReportExporter @Inject constructor(
    private val pdfEngine: PdfEngine,            // 40 ms to construct, used on one button press
    private val dispatcher: CoroutineDispatcher, // which one? For disk work, or for calculations?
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
// Breaking a circle. When the server says 401 ("token expired"), this OkHttp interceptor
// needs the API to get a new token, and the API needs a client with this interceptor.
// Provider asks for the API only when it is used, after everything has been built.
class AuthInterceptor @Inject constructor(
    private val refreshApi: Provider<TokenRefreshApi>,  // resolved at call time, not build time
    private val tokens: TokenStore,
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request().withToken(tokens.current()))
        if (response.code != 401) return response
        response.close()                            // or OkHttp refuses the second proceed()
        val fresh = runBlocking { refreshApi.get().refresh(tokens.refreshToken()) }
        tokens.update(fresh)
        return chain.proceed(chain.request().withToken(fresh.accessToken))
    }
}
```

> 🟠 This builds, and it is not yet safe. The refresh call goes through the same interceptor, so a refused refresh would try to refresh again; and ten calls that get a 401 together would refresh ten times. [Cross-cutting concerns](#cross-cutting-concerns) shows a version without the circle, and [chapter 23](23-authentication-and-identity.md) the whole subject.

### 4 · Why it was designed this way

Dagger could delay everything, but creating a small object at once is simpler and cheaper, and delaying hides circles. So you ask for the delay, and it is *visible in the constructor*: a reviewer can see that `Lazy<MlModel>` means "not on the startup path". Qualifiers are annotations rather than strings because the compiler knows an annotation. Rename it, and the IDE changes every use; misspell it, and the build fails.

### 5 · 🏗️ How it works internally

- `Provider<T>` — the generated factory keeps the provider field and passes it through untouched. `get()` runs the binding: unscoped ⇒ a new instance every call; scoped ⇒ the same instance every call, because the provider *is* the `DoubleCheck`.
- `Lazy<T>` — Dagger wraps the provider in `DoubleCheck.lazy(provider)`. Because that wrapper is created **per injection site**, two classes injecting `Lazy<Foo>` of an unscoped binding get two different `Foo`s, each memoised locally. `DoubleCheck` implements both `Provider` and `Lazy`, which is why a scoped binding's `Lazy` and `Provider` behave identically.
- Qualifier — the annotation becomes part of the binding key. `@IoDispatcher CoroutineDispatcher` and `CoroutineDispatcher` are different nodes with no relationship whatsoever.

| Request | Unscoped binding | `@Singleton` binding |
|---|---|---|
| `Foo` | New instance, constructed with the consumer | The shared instance, constructed on first request anywhere |
| `Provider<Foo>` | New instance on **every** `get()` | Same instance on every `get()` |
| `Lazy<Foo>` | One instance per **injection site**, on first `get()` | The shared instance |

### 6 · ⚠️ Caveats & gotchas

- **`dagger.Lazy` is not `kotlin.Lazy`.** Import the wrong one and you get a confusing missing-binding error; `dagger.Lazy` has `get()`, `kotlin.Lazy` has `value`.
- **`Lazy` moves cost, it does not remove it.** Deferring a 300 ms initialiser out of startup and into the first tap converts a startup regression into an interaction-jank regression, which Play Vitals also measures.
- **`Provider` can hide a design problem.** If two classes genuinely own each other, deferring the edge makes the build pass and leaves the cycle in your design. Break ownership instead — usually by extracting the shared state into a third object.
- **`@Named("io")` and `@IoDispatcher` are equally valid keys, but only one survives a refactor.** A typo in `@Named` is a missing-binding error at build time, or, if the misspelt name also exists, the wrong object.
- **A qualifier must survive compilation.** Use `@Retention(AnnotationRetention.BINARY)` or `RUNTIME`. With `SOURCE`, other Gradle modules see the compiled class without the label.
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
| `@Named("…")` | No annotation class to declare | Names are plain text: no rename, easy to misspell |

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

## Cross-cutting concerns

### 1 · In one line
✅ Four things are often written into the middle of a class and should be passed in: the dispatcher, the `Context`, the clock and the feature flags.

### 2 · The problem it solves
A test fails on the first of March and at no other time. The code asks for `LocalDate.now()`, so its answer depends on the day the test runs. Nobody can make it be 28 February on request.

The same applies to three more:

- `Dispatchers.IO` written in a repository. The test cannot control that thread, so it waits a little and hopes.
- A `Context` that turned out to be an Activity, kept by an object that lives as long as the app. The closed Activity stays in memory.
- Two classes that need each other. One of them has to be created first, and neither can be.

They cut across the whole app, which is why they are called cross-cutting. Each is a decision about wiring that has been hidden inside a class.

### 3 · Example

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
        val today = LocalDate.now(clock)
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
    val dao = FakeReportDao()
    val repository = ReportRepository(
        context = tempContext,                  // a stand-in whose cacheDir is a temp folder
        io = StandardTestDispatcher(testScheduler),
        clock = clock,                          // 00:30 UTC == 19:30 previous day in NY
        featureFlags = FakeFeatureFlags(newExport = true),
        dao = dao,
    )

    repository.exportDaily()

    assertEquals(LocalDate.of(2026, 2, 28), dao.lastQueriedDate)   // the bug this catches
}
```

The last of the four, two classes that need each other, is best solved by looking at who needs what. The interceptor needs a token. Refreshing needs an HTTP client, but *not* the one with the interceptor:

```kotlin
// 🟢 No circle: the refresh API is built on a client without AuthInterceptor.
@Singleton
class TokenStore @Inject constructor(private val refreshApi: TokenRefreshApi) {
    @Volatile var token: String = ""
        private set

    // Called on OkHttp's worker threads, where blocking is allowed.
    // Returns null if the server refuses: the user has to sign in again.
    @Synchronized fun renew(failed: String): String? {
        if (token != failed) return token              // someone else renewed it while we waited
        val fresh = try {
            runBlocking { refreshApi.refresh() }.accessToken
        } catch (e: HttpException) {                   // Retrofit's error for a 4xx or 5xx answer
            if (e.code() == 400 || e.code() == 401) return null
            throw IOException("Token refresh failed", e)   // a server fault: try again later
        }
        token = fresh
        return fresh
    }
}

class AuthInterceptor @Inject constructor(private val tokens: TokenStore) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val used = tokens.token
        val response = chain.proceed(chain.request().withToken(used))
        if (response.code != 401) return response

        val fresh = try {
            tokens.renew(used)
        } catch (e: IOException) {
            response.close()
            throw e
        }
        if (fresh == null) return response            // refused: the caller sees the 401
        response.close()                              // before the second proceed()
        return chain.proceed(chain.request().withToken(fresh))
    }
}
```

The two `catch` blocks matter. OkHttp expects an interceptor to fail only with an `IOException`. Retrofit's `HttpException` is not one, and left alone it would crash the app the first time a refresh is refused.

This sample is about the circle, not about sign-in. For a real app use OkHttp's `Authenticator`, send the token only to your own server, and end the session only when the server answers `invalid_grant`, as [chapter 12](12-networking-serialization-images.md#authentication--token-refresh) shows.

If ten calls get a 401 together, all ten call `renew`. `@Synchronized` lets one in at a time. The first refreshes. The other nine find that the token is no longer the one that failed, and use the new one. A lock without that comparison would only make ten refreshes happen one after another.

### 4 · Why it was designed this way

`Dispatchers.IO` is a global object. Android's guidance is to pass dispatchers in, so that a test can use one whose time it controls. Hilt ships `@ApplicationContext` and `@ActivityContext` as distinct qualifiers for the same reason: `Context` is one type with two radically different lifetimes, so the type cannot protect you, and a label can.

### 5 · 🏗️ How it works internally

- **Dispatchers** — a `CoroutineDispatcher` binding is an ordinary graph node; tests replace it with `StandardTestDispatcher`/`UnconfinedTestDispatcher` from `kotlinx-coroutines-test`, which makes `runTest` control virtual time. This works only if nothing calls `Dispatchers.IO` directly.
- **Contexts** — Hilt binds `Application` under `@ApplicationContext` in `SingletonComponent` and the `Activity` under `@ActivityContext` in `ActivityComponent`. Because scope validation forbids a `@Singleton` binding depending on an `ActivityComponent` binding, using the wrong qualifier in a long-lived object is a *compile* error rather than a leak — the qualifier turns a memory bug into a build failure.
- **Time** — `Clock` (`java.time`) and `TimeSource` (`kotlin.time`) are injectable objects with test implementations: `Clock.fixed(…)`, `Clock.offset(…)`, and `TestTimeSource` which you advance manually.
- **Cycles** — Dagger detects them during graph validation. `Provider`/`Lazy` breaks the compile-time cycle by deferring one edge; ownership redesign breaks the actual cycle.

### 6 · ⚠️ Caveats & gotchas

- **Injecting a dispatcher does not help if the class also calls `Dispatchers.Main` internally**, e.g. via `viewModelScope` assumptions. Keep threading decisions at one level.
- **`@ApplicationContext` is still a `Context`.** It cannot inflate themed views, show dialogs, or provide correct configuration-dependent resources. Using it for UI work is the mirror-image mistake of leaking an `Activity`.
- **`Clock` belongs to `java.time`, which phones have since API 26.** If you support older ones, turn on core library desugaring, which packs these classes into your app; otherwise use `kotlin.time.Clock`, which is part of Kotlin. (`TimeSource` is for measuring how long something took. It cannot tell you the date.)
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

## Assisted injection

### 1 · In one line
✅ Some objects need parts that Dagger can supply *and* a value that only the caller knows. Assisted injection generates a small factory that takes the value and adds the parts.

### 2 · The problem it solves
The user taps article 42. The detail screen's ViewModel needs a repository, which Dagger knows, and the id `42`, which only the tap knows.

You could store "the current article id" in the graph, but it changes with every tap, and two open details would fight over it. You could write a factory by hand:

```kotlin
class DetailViewModelFactory @Inject constructor(private val repository: ArticleRepository) {
    fun create(articleId: ArticleId) = DetailViewModel(repository, articleId)
}
```

This is correct, and has to be edited each time the ViewModel gets another dependency. With assisted injection, you mark the caller's values with `@Assisted`, describe the `create` function in an interface, and Dagger writes the class.

### 3 · Example

The ViewModel case. `SavedStateHandle` is the small map that survives process death; the id is the assisted value:

```kotlin
data class DetailUiState(val article: Article? = null, val isExpanded: Boolean = false)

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
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), DetailUiState())

    fun toggle() { savedStateHandle[KEY_EXPANDED] = !isExpanded.value }

    @AssistedFactory
    interface Factory {
        fun create(articleId: ArticleId): DetailViewModel
    }

    private companion object { const val KEY_EXPANDED = "expanded" }
}
```

```kotlin
// In Compose. hiltViewModel is in androidx.hilt:hilt-lifecycle-viewmodel-compose (1.4.0),
// package androidx.hilt.lifecycle.viewmodel.compose. Older code imports it from
// androidx.hilt.navigation.compose, where it used to be.
@Composable
fun DetailRoute(articleId: ArticleId) {
    val viewModel = hiltViewModel<DetailViewModel, DetailViewModel.Factory>(
        key = articleId.value,     // another id gets another ViewModel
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
        try {
            repository.sync()
            Result.success()
        } catch (e: IOException) {      // not runCatching: it would also swallow cancellation
            Result.retry()
        }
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
    fun print() { /* … */ }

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

### 4 · Why it was designed this way

Dagger's constraint is that a binding key must be resolvable at compile time, and `articleId` is not. Rather than weaken that guarantee, assisted injection *keeps* it: the assisted parameters are excluded from the graph, the factory interface becomes the binding, and the compiler still checks the non-assisted parameters. That is why `@AssistedInject` types cannot be injected directly and cannot be scoped — both would imply the runtime arguments are graph state.

### 5 · 🏗️ How it works internally

1. `@AssistedInject` marks a constructor whose `@Assisted` parameters are excluded from graph resolution.
2. `@AssistedFactory` marks an interface with exactly one abstract method returning the `@AssistedInject` type, taking all `@Assisted` parameters.
3. The processor generates `DetailViewModel_Factory` (holding `Provider`s for the graph parameters) plus an implementation of the factory interface that calls `factory.get(articleId)`.
4. The **factory interface** is what gets a binding. Injecting `DetailViewModel` directly is a compile error; you inject the factory, as `CheckoutController` does with `ReceiptPrinter.Factory`. The factory of a `@HiltViewModel` is an exception: Hilt does not let you inject it, and hands it to the `creationCallback` of `hiltViewModel` or `viewModels`.
5. Same-typed assisted parameters must be disambiguated with `@Assisted("name")` on both the constructor and the factory method — otherwise the build fails, because Dagger matches them by type.

### 6 · ⚠️ Caveats & gotchas

- **`@AssistedInject` types cannot be scoped.** Dagger rejects it, and the reason is semantic: caching an object built from caller arguments would return the wrong object for different arguments.
- **Assisted parameters are matched by type and name, not by position.** The documentation tells you to keep the same order, which is kind to readers; in a test with Dagger 2.61, a factory with two differently typed parameters swapped also worked. Two parameters of the *same* type must have names, `@Assisted("order")`, on both sides. Without them the build fails with "constructor has duplicate @Assisted type".
- **Do not use assisted injection for things `SavedStateHandle` should carry.** Navigation arguments that must survive process death belong in `SavedStateHandle`; an assisted value is gone with the process. (In the Compose example the screen passes the id again, because the navigation library restored it, so nothing is lost.)
- **Under `@HiltWorker`, only `@Singleton` and unscoped bindings are injectable** — the Worker is created by WorkManager outside any Activity/Fragment lifetime, so narrower scopes have no component to come from.
- **`@AssistedFactory` interfaces must have exactly one abstract method.** A `create()` overload set is a compile error; make two factories, or one method with a sealed parameter.
- **Assisted arguments are strong references.** A factory captured in a long-lived object keeps the graph dependencies alive; construct the object at the point of use.

### 7 · 🧠 Misconceptions

- **"Assisted injection is for dependencies you forgot to bind."** It is for values that *cannot* be graph values — IDs, user input, framework-supplied parameters. A missing binding should be fixed by adding the binding.
- **"`@Assisted` and `SavedStateHandle` do the same thing."** `SavedStateHandle` is persistent, process-death-surviving, key-value state provided by the `ViewModelComponent`. `@Assisted` is a plain constructor argument that exists only in memory.
- **"You must choose between them."** The common shape uses both, as in the example above: the assisted argument identifies the entity; the handle carries restorable UI state.
- **"Hilt ViewModels cannot take runtime arguments."** They can, with `@HiltViewModel(assistedFactory = …)`, and `hiltViewModel` has accepted such a factory since `androidx.hilt` 1.2 (2024). Older code passes everything through `SavedStateHandle`.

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

## Hilt entry points & integrations

### 1 · In one line
✅ Hilt has a special arrangement for ViewModels and background Workers, and a general one, `@EntryPoint`, for classes that neither you nor Hilt creates. The arrangement for Workers has three parts, and forgetting one fails only when the app is running.

### 2 · The problem it solves
Your background sync worked in every test. On a phone it never runs, and the log says "Could not instantiate SyncWorker".

WorkManager, the library for background jobs, creates Workers itself, just as Android creates Activities. It calls a constructor with two parameters, a `Context` and `WorkerParameters`. Yours has a third, the repository, so WorkManager needs to be told to ask Hilt instead. If you leave that out, everything compiles.

Other classes are created at odd moments too: a `ContentProvider` before `Application.onCreate()`, a start-up initialiser, an object from an old module you may not change. For these, Hilt offers a door into the graph with a list of what may be taken through it.

### 3 · Example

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

Workers need two more libraries than ViewModels do. They come from AndroidX and have their own version:

```kotlin
dependencies {
    implementation("androidx.work:work-runtime:2.12.0")
    implementation("androidx.hilt:hilt-work:1.4.0")
    ksp("androidx.hilt:hilt-compiler:1.4.0")       // besides com.google.dagger:hilt-compiler
}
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
        try {
            repository.sync()
            Result.success()
        } catch (e: IOException) {
            Result.retry()
        }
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

// Hilt has no @AndroidEntryPoint for ContentProvider. Fetch what you need on first use,
// because onCreate() of a provider runs before Application.onCreate().
class ThumbnailProvider : ContentProvider() {
    private val imageLoader: ImageLoader by lazy {
        EntryPointAccessors
            .fromApplication(checkNotNull(context), ImageLoaderEntryPoint::class.java)
            .imageLoader()
    }

    override fun openFile(uri: Uri, mode: String): ParcelFileDescriptor? =
        imageLoader.openThumbnail(uri, mode)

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

### 4 · Why it was designed this way

An entry point is a service locator, because nothing else works when you do not control the construction. But it is a checked one: the interface declares exactly what may be pulled out, it is installed in a specific component so the lifetime is explicit, and a missing binding is still a compile error. Nothing stops you from using it inside your own classes, so that part is up to you.

### 5 · 🏗️ How it works internally

- `@EntryPoint interface Foo` + `@InstallIn(SingletonComponent::class)` makes the processor add `Foo`'s methods to the generated component interface.
- `EntryPointAccessors.fromApplication(context, Foo::class.java)` casts the `Application` to `GeneratedComponentManager`, obtains the `SingletonComponent`, and casts it to `Foo`. Siblings: `fromActivity`, `fromFragment`, `fromView` — each reaching the corresponding component.
- `@HiltViewModel` generates a module that adds the ViewModel to a map in `ViewModelComponent`, which `HiltViewModelFactory` reads. That uses [multibindings](#multibindings), written for you. `SavedStateHandle` is a default binding of `ViewModelComponent`, sourced from the ViewModel creation extras.
- `@HiltWorker` generates a `@Binds @IntoMap @StringKey("com.example.SyncWorker")` entry mapping the worker class name to its `@AssistedFactory`. `HiltWorkerFactory` looks the worker up by class name at runtime and calls the assisted factory. WorkManager only consults that factory if your `Configuration` supplies it.

### 6 · ⚠️ Caveats & gotchas

- **Do not use an entry point in a provider's `onCreate()`.** It runs before `Application.onCreate()`. In the real app Hilt creates its component on demand, so the call itself succeeds, but nothing that your `Application.onCreate()` sets up is ready. In Hilt tests it fails, because the test component does not exist yet; `@EarlyEntryPoint` is for that case.
- **`@HiltWorker` supports only `@Singleton` and unscoped bindings.** WorkManager creates workers outside any Activity lifetime, so there is no narrower component available.
- **Removing `androidx.startup`'s provider entirely breaks other libraries that use App Startup.** Merge and remove only the `androidx.work.WorkManagerInitializer` meta-data node unless you are certain nothing else uses it.
- **`Configuration.Provider` changed shape.** WorkManager 2.9 and later expose a `workManagerConfiguration` property in Kotlin; older code overrides `getWorkManagerConfiguration()`. Google's own sample pages still show the older form in places — follow your dependency version, not the snippet.
- **An entry point installed in the wrong component fails at runtime with a `ClassCastException`**, not a compile error: `fromApplication` with an `@InstallIn(ActivityComponent::class)` entry point cannot work, because the application's component is not that interface.
- **`@HiltViewModel` classes must be obtained through the ViewModel APIs** (`by viewModels()`, `hiltViewModel()`). Constructing one directly bypasses the factory and gives you an unmanaged instance with no `SavedStateHandle`.
- **Entry points are invisible to "find usages" on the binding.** A binding used only through an entry point looks unused; do not delete it on that evidence.

### 7 · 🧠 Misconceptions

- **"`@EntryPoint` is a code smell."** It is the documented mechanism for classes outside Hilt's control. The smell is using it *inside* code you do control.
- **"`@HiltViewModel` needs `@Inject` on the class."** It needs `@Inject` on the **constructor**; the annotation on the class is `@HiltViewModel`, and both are required. (With assisted values the constructor has `@AssistedInject`.)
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

- Using `@EarlyEntryPoint` in tests — <https://dagger.dev/hilt/early-entry-point>
- Hilt in other Jetpack libraries — `@HiltViewModel`, `@HiltWorker`, Compose/Navigation — <https://developer.android.com/training/dependency-injection/hilt-jetpack>
- WorkManager custom configuration and on-demand initialization (the manifest `tools:node="remove"` recipe) — <https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration>
- Dagger assisted injection (used by `@HiltWorker`) — <https://dagger.dev/dev-guide/assisted-injection>

---

## Reading Dagger errors

### 1 · In one line
✅ Read the first line for what is wrong, then downwards for who asked. The code in brackets, such as `[Dagger/MissingBinding]`, tells you which of a few kinds of mistake it is.

### 2 · The problem it solves
You add one parameter to a class and the build answers with forty lines, full of names you never wrote. It is easy to conclude that Dagger is unreadable, and to change things at random until it stops.

The message is long because it contains the whole path from your Activity to the missing part. That is what you need, and it has a fixed layout. The four most common messages below come from the opening example, broken on purpose and built with Dagger 2.61.

First, find the message. With plain Dagger it comes from the KSP task and starts with `e: [ksp]`. **With Hilt, errors about the graph come from a later task, `hiltJavaCompileDebug`,** and start with `error: [Dagger/…]`. They point at a line in a generated file such as `App_HiltComponents.java`. Ignore that file and read the text.

### 3 · Why it was designed this way

Dagger tags each error class (`[Dagger/MissingBinding]`, `[Dagger/DuplicateBindings]`, `[Dagger/IncompatiblyScopedBindings]`, `[Dagger/DependencyCycle]`) so the failure mode is identifiable before you read the body, and prints the *request chain* rather than only the failing node, because the same missing key is often needed in several places, and the path shows which one Dagger was working on.

### 4 · 🏗️ How it works internally

Dagger starts from what you ask for in a component and looks up each need in turn. A key without an instruction is a missing binding, a key with two is a duplicate, and a path that returns to a key it is still working on is a cycle. The lines it prints are the path it had taken when it failed. [Dagger's graph](#daggers-compile-time-graph) follows the whole process.

---

**Error 1: `[Dagger/MissingBinding]`, nobody told Dagger how to get this.** By far the most frequent.

```text
[Dagger/MissingBinding] ArticlesApi cannot be provided without an @Provides-annotated method.

    ArticlesApi is injected at
        [AppComponent] ArticlesRepository(api, …)
    ArticlesRepository is injected at
        [AppComponent] FeedViewModel(repository)
    FeedViewModel is requested at
        [AppComponent] AppComponent.feedViewModel()
The following other entry points also depend on it:
    AppComponent.savedViewModel()
```

*Line 1* names the missing key. The wording is a hint. "Without an `@Provides`-annotated method" means the type is an interface or cannot be constructed. For an ordinary class it says "without an **`@Inject` constructor** or an `@Provides`-annotated method".

*The next lines* go from the need to the place where it started. `ArticlesRepository(api, …)` tells you the class *and the parameter*. The name in square brackets is the component in which Dagger was looking.

**To fix it**, go by what the key is. Your own class: add `@Inject constructor`. An interface: add `@Binds`. A library's class: add `@Provides`.

If you are sure that the instruction exists, one of these is true:

- The label differs. `@IoDispatcher CoroutineDispatcher` and `CoroutineDispatcher` are different keys. Dagger often adds a note: "A similar binding is provided in the following other components".
- It is installed in the wrong place. With Hilt the path shows the component, for example `[…NewsApp_HiltComponents.SingletonC]` for the app-wide one or `ActivityC` for an Activity. An app-wide class cannot use something from `ActivityComponent`. Asking for an `Activity` in a `@Singleton` class gives exactly this error, with a note that `Activity` "is provided in the following other components".
- Its Gradle module is not among the dependencies of the app.

---

**Error 2: `[Dagger/DuplicateBindings]`, there are two answers.**

```text
[Dagger/DuplicateBindings] ArticlesApi is bound multiple times:
        @Binds ArticlesApi DataModule.api(ServerApi)
        @Provides ArticlesApi DebugModule.fakeApi()
```

Both instructions are listed, so you can go straight to them. Usually each was written for a reason: one for the real app, one for debugging. **To fix it**, decide what you meant:

- Both are needed: give one a qualifier.
- One is for tests: mark that module `@TestInstallIn(…, replaces = [DataModule::class])`.
- One is for debug builds: put it in the `debug` source folder, and the real one in `release`.

Deleting the one a colleague added is not a fix.

---

**Error 3: `[Dagger/IncompatiblyScopedBindings]`, this object would outlive its part.**

```text
[Dagger/IncompatiblyScopedBindings] …NewsApp_HiltComponents.SingletonC scoped with @Singleton …
    may not reference bindings with different scopes:
      @ActivityScoped class CheckoutDraft
      CheckoutDraft is injected at
          […SingletonC] SessionCache(draft)
```

An app-wide object asks for one that belongs to a single Activity. It would keep it after the Activity is gone. You get the same message, with only the first two lines, if a module installed in `SingletonComponent` contains an `@ActivityScoped` function.

**To fix it**, decide how long the object should really live. If the draft belongs to the Activity, then so does whatever holds it. If it belongs to the app, change its scope. Removing the scope annotation makes the message go away and gives every user of the draft a copy of its own.

---

**Error 4: `[Dagger/DependencyCycle]`, each needs the other first.**

```text
[Dagger/DependencyCycle] Found a dependency cycle:
    ArticlesRepository is injected at
        [AppComponent] ServerApi(repository)
    ServerApi is injected at
        [AppComponent] DataModule.api(impl)
    ArticlesApi is injected at
        [AppComponent] ArticlesRepository(api, …)
    ArticlesRepository is injected at
        [AppComponent] ServerApi(repository)
    ...

The cycle is requested via:
    …
```

The first and last entry are the same class. That is the circle. **To fix it**, in order of preference:

1. Give one of them something smaller. The usual real case is a token refresher that needs an HTTP client, whose interceptor needs the refresher. Give the refresher a client of its own *without* that interceptor. It is also more correct, since a refresh must not trigger another refresh.
2. Move what they share into a third class that both use.
3. Ask for one of them later, with `Provider<T>` or `Lazy<T>`. Dagger accepts this, and the circle in your design remains.

---

**Error 5: messages about `@Binds`.** These have no code in brackets and point to your own line:

| Message | What you did |
|---|---|
| `@Binds methods may have at most one parameter` | Tried to put building work into it. Use `@Provides` |
| `@Binds methods' parameter type must be assignable to the return type` | The class does not implement the interface; perhaps you forgot `: ArticlesApi` |
| `@Binds methods must be abstract` | Gave it a body, or put it in an `object`. Use an `interface` |
| `A @Module may not contain both non-static and abstract binding methods` | Mixed `@Binds` and ordinary `@Provides` in one class. Use two modules, or put `@Provides` in a `companion object` |

After any of these you will also see "DataModule has errors" and "Unresolved reference 'DaggerAppComponent'". They are consequences. Fix the first message and build again.

### 5 · Example

```kotlin
// 🔴 Compiles in isolation; fails the graph with MissingBinding, because
// @InstallIn puts this binding in a component the requester cannot see.
@Module
@InstallIn(ActivityComponent::class)          // visible only to Activities and below
object AnalyticsModule {
    @Provides fun tracker(): AnalyticsTracker = FirebaseAnalyticsTracker()
}

@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted ctx: Context,
    @Assisted params: WorkerParameters,
    private val tracker: AnalyticsTracker,    // Workers use SingletonComponent
) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result { tracker.track("sync"); return Result.success() }
}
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
- **The IDE may show only "Compilation failed".** Open the full text of the build output, or run the task in a terminal.
- **A missing binding after adding a Gradle module is usually a classpath problem, not a graph problem.** Hilt's plugin looks through `implementation` dependencies as well, so it is enough that `:app` reaches the module somehow. Check with `./gradlew :app:dependencies`.
- **KAPT and KSP disagree about types generated by the other.** If a binding depends on a type generated by a KAPT-only processor, Dagger KSP may report it missing. Keep a module's processors on one backend.

### 7 · 🧠 Misconceptions

- **"The cause is at the bottom."** For a missing binding, the cause is the *first* line, and the last one is where the request came from. For a cycle, the whole path matters.
- **"Adding `@Inject` to the interface will fix it."** You cannot construct an interface. Put `@Inject` on the constructor of the class that implements it, *and* connect the two with `@Binds`; or build it in a `@Provides` function.
- **"A duplicate binding means someone made a mistake."** Often both bindings are intentional and the mistake is the missing qualifier or the missing `replaces =` in a test module.
- **"Dagger errors are unreadable."** They are long, and they are mechanical. Every one of the five above is fixable from the message alone once you know which line is the cause.

### 8 · ✅❌ Pros & cons

| Aspect | Reality |
|---|---|
| Error content | ✅ Full request chain with parameter names — strictly more than any runtime DI failure gives you |
| Error timing | ✅ Build, not runtime, so it never reaches a user |
| Signal-to-noise | ❌ One root cause can print pages; multi-module builds print generated component names |
| Learning it | 🟠 A handful of kinds cover nearly everything |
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

- For Hilt, `./gradlew :app:hiltJavaCompileDebug 2>&1 | Select-String -Pattern "Dagger/" -Context 0,12` (PowerShell) prints each error with its path. For plain Dagger use `:app:kspDebugKotlin`.
- When a binding "should" exist, search generated sources: `rg -l "ArticleApi" app/build/generated/ksp/` shows whether the processor ever saw a factory for it.
- `./gradlew :app:dependencies --configuration debugCompileClasspath` confirms the module carrying the binding is actually on the compile classpath.

### 11 · 📚 References

- Dagger users guide — <https://dagger.dev/dev-guide/>
- Dagger KSP, and the KAPT→KSP migration note — <https://dagger.dev/dev-guide/ksp>

---

## Testing DI

### 1 · In one line
✅ Most tests need no Hilt: create the class and pass in fakes. Use Hilt in a test only when the wiring of real screens is part of what you test, and then replace the parts that touch the outside world.

### 2 · The problem it solves
You want to know whether the feed shows an article. For the ViewModel, that is simple: `FeedViewModel(FakeRepository())`. No tool is involved, and this is the reason for doing dependency injection at all.

But you cannot create `MainActivity` that way. Android creates it, and Hilt fills it with the real repository, which calls the real server. For a test that opens the actual screen, you need the app's graph with one part exchanged.

### 3 · Example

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

// build.gradle.kts:
//   testInstrumentationRunner = "com.example.HiltTestRunner"
//   androidTestImplementation("com.google.dagger:hilt-android-testing:2.61")
//   kspAndroidTest("com.google.dagger:hilt-compiler:2.61")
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
    // @Singleton matters: the test fills this object, and the Activity must get the same one.
    @Binds @Singleton fun articleRepository(fake: FakeArticleRepository): ArticleRepository
}

class FakeArticleRepository @Inject constructor() : ArticleRepository { /* a list you can seed */ }

@HiltAndroidTest
@UninstallModules(TimeModule::class)      // or Clock would have two bindings
class FeedScreenTest {

    // The Hilt rule must come first: it makes the test's components available,
    // and the Activity asks for them as soon as it starts.
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)
    @get:Rule(order = 1) val composeRule = createAndroidComposeRule<MainActivity>()

    // A binding for this class only. Give it its value here and not in @Before:
    // the Activity is launched earlier and may already ask for it.
    @BindValue
    val clock: Clock = Clock.fixed(Instant.parse("2026-08-02T09:00:00Z"), ZoneOffset.UTC)

    @Inject lateinit var repository: ArticleRepository

    @Before fun setUp() {
        hiltRule.inject()
        (repository as FakeArticleRepository).seed(listOf(article("Compose internals")))
    }

    // Tests that run on a device: names with spaces need minSdk 30, so use a plain one.
    @Test fun feedRendersSeededArticles() {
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

    @BindValue lateinit var clock: Clock
    @Before fun setUp() { clock = Clock.systemUTC() }                  // too late as well
    // The Activity rule starts MainActivity before @Before runs. If anything there needs
    // the clock, it is not set yet.
}
```

```kotlin
// One-off replacement for a single test class, when a shared @TestInstallIn
// module would be wrong for everyone else.
@HiltAndroidTest
@UninstallModules(NetworkModule::class)
class OfflineBehaviourTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)

    @BindValue val api: ArticleApi = AlwaysFailingArticleApi()
    // …
}
```

### 4 · Why it was designed this way

**Every test function gets new components**, so a `@Singleton` changed by one test is fresh in the next. We checked this with two tests in one class: the object was a different one each time, and empty. It follows from the rule that a scope is per component. Injection is explicit (`hiltRule.inject()`) rather than automatic, because a test must be able to configure `@BindValue` fields before injection happens.

### 5 · 🏗️ How it works internally

1. `@HiltAndroidTest` generates a test component and an `@EntryPoint`-style injector for the test class.
2. `HiltTestApplication` implements the component manager interfaces; an `AndroidJUnitRunner` subclass installs it instead of your real `Application`, because the real one is `@HiltAndroidApp` and would build the production graph.
3. `HiltAndroidRule` makes a new component available for each test. Its `inject()` fills the `@Inject` fields of the test class itself; the Activity is injected when it starts. A `@BindValue` field is read whenever something asks for that type, so it must have its value before the first request. With an Activity rule that request comes early, before `@Before` runs.
4. `@UninstallModules(X::class)` removes a production module from *this test's* component. `@TestInstallIn(components = …, replaces = [X::class])` does the same for all tests that see the test module. That is the better default, because tests using `@UninstallModules`, `@BindValue` or modules of their own need a component generated for them, while all others share one.

### 6 · ⚠️ Caveats & gotchas

- **Rule order is not a style preference.** `HiltAndroidRule` must run before any rule that launches an Android component. Hilt's own documentation has a section on rule ordering precisely because this is the most common setup failure.
- **You will see `@BindValue @JvmField` in older code.** With Hilt 2.61 a plain `@BindValue val` works. What still matters is *when* it gets its value.
- **A custom runner is mandatory for instrumentation tests.** Without it the real `@HiltAndroidApp` application runs and the test component is never installed.
- **`@UninstallModules` forces a separate component for that test class**, which slows the build. Prefer `@TestInstallIn` for fakes shared across many tests.
- **Robolectric and instrumentation set the test application differently** — `@Config(application = HiltTestApplication::class)` for Robolectric, the runner for instrumentation. Copying one recipe into the other environment silently does nothing.
- **Tests with their own bindings cost build time**, one generated component per class. The others share a default component.
- **Statics and files are not reset.** New components give you new injected objects. A Kotlin `object`, a database file or DataStore keeps what the previous test wrote.

### 7 · 🧠 Misconceptions

- **"Using Hilt means testing with Hilt."** The opposite: DI's main benefit is that most classes become constructible with fakes in a plain JVM test. Reach for `@HiltAndroidTest` only when the Android graph is what you are testing.
- **"`@BindValue` and `@TestInstallIn` are interchangeable."** `@BindValue` binds an *instance from this test class*; `@TestInstallIn` replaces a *module* for every test that sees it. Different granularity, different cost.
- **"Mock everything at the DI boundary."** Fakes that implement the real interface with real (simplified) behaviour catch contract violations that mocks configured to return canned values cannot. Swap at module boundaries, but with fakes.
- **"Hilt tests are unit tests."** They are integration tests running on a device or Robolectric, with the cost that implies. Budget them.

### 8 · ✅❌ Pros & cons

| Approach | ✅ | ❌ |
|---|---|---|
| Constructor + fakes (JVM) | Milliseconds; no Android; no graph; trivially debuggable | Cannot test entry points, navigation or real UI |
| `@BindValue` | The replacement stands next to the assertions | Must have its value early; one more generated component |
| `@TestInstallIn` | One fake shared by the whole suite; no per-test boilerplate | Global — a fake that is wrong for one test is wrong everywhere |
| `@UninstallModules` | Precise per-class removal | Forces an extra generated component; slows the suite |
| Full Hilt UI test | Exercises the real wiring end to end | Slowest, and most easily disturbed |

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

## Exercises

Write your answers down before opening the solutions. The first four use the reading app from the opening.

**1. Shared or not?** For each object, say whether it should be shared, and for how long: (a) the Room database; (b) a class that turns a date into "3 days ago"; (c) the signed-in session; (d) the items in a checkout that spans three screens of one Activity; (e) the `OkHttpClient`.

**2. Which instruction?** `@Inject constructor`, `@Binds`, `@Provides` or `@BindsInstance`: (a) `Retrofit`; (b) your `OfflineRepository`, wanted as `ArticlesRepository`; (c) a `Clock`; (d) your `DateFormatter`; (e) in plain Dagger, the `Application`.

**3. Read the error.** What is wrong, and what is the fix?

```text
[Dagger/MissingBinding] @IoDispatcher kotlinx.coroutines.CoroutineDispatcher cannot be
    provided without an @Provides-annotated method.
    @IoDispatcher CoroutineDispatcher is injected at
        [App_HiltComponents.SingletonC] ReportRepository(io, …)
```

The project contains `@Provides fun io(): CoroutineDispatcher = Dispatchers.IO` in a module installed in `SingletonComponent`.

**4. It builds, and it is wrong.** Somebody removed `@Singleton` from `SavedArticles`. What does the user notice? Why did Dagger not complain? Write a test that would have caught it.

**5. Find the leak.** `@Singleton class Tracker @Inject constructor(@ApplicationContext c: Context)` has a method `fun watch(listener: ScreenListener)` that adds to a list. `MainActivity` passes itself. LeakCanary, a tool that reports objects that should be gone, shows the Activity held by `Tracker`. Hilt accepted all of this. Why, and what do you change?

**6. Do you need a tool?** (a) An app with two screens, one server and one table. (b) A map-drawing library that other companies use. (c) An app with fourteen Gradle modules and three teams. (d) Shared code for Android and iOS.

**7. Build it.** Type in the example from step 1 of the opening and make it print `[]`, then `[1]` with the container, then `[1]` with Dagger. Open `DaggerAppComponent.java` and find the line that creates `ServerApi`. Then cause errors 1, 2 and 4 on purpose.

<details>
<summary>Answers</summary>

**1.** (a) Shared for the whole app: two of them for one file would not notice each other's changes. (b) Not shared; it holds nothing. (c) Shared for the whole app. (d) Shared for as long as the user keeps that Activity, including rotation: `@ActivityRetainedScoped`. If the draft must survive process death, it belongs in the database. (e) Shared for the whole app, because it keeps open connections and a cache for reuse.

**2.** (a) `@Provides`; it is not yours and comes from a builder. (b) `@Inject constructor` on the class *and* `@Binds` for the interface. (c) `@Provides`, for example `Clock.systemDefaultZone()`. (d) `@Inject constructor`. (e) `@BindsInstance`; Android has already created it.

**3.** The key that is wanted has the label `@IoDispatcher`. The one provided has none, so they are different keys. Add `@IoDispatcher` to the `@Provides` function. Removing it from the parameter would build too, and lose the meaning.

**4.** An article saved in the feed does not appear on the Saved screen. For Dagger, creating a new object for each request is normal, so nothing is wrong. The test: save through one ViewModel and read through the other, both from the same component. Testing each ViewModel alone would not find it.

**5.** Hilt checks what is *injected*. The Activity was handed over in an ordinary call, and Hilt never sees those. Either remove the listener in `onStop`, or let `Tracker` offer a `Flow` that screens collect while they are visible, so that it holds no screen at all.

**6.** (a) No; a container of about twenty lines. (b) No, and do not force one on your users; offer a constructor or a factory function. (c) Yes, Hilt, because features can contribute without all teams editing one file. (d) Hilt does not run on iOS. Use constructors and a hand-written container, or Koin, kotlin-inject or Metro.

**7.** The line is `return new ServerApi(httpClientProvider.get());`. For error 1 remove `@Binds`. For error 2 add a module with `@Provides fun fake(): ArticlesApi = …` and list it. For error 4 give `ServerApi` a parameter of type `ArticlesRepository`.

</details>

---

## Dagger's compile-time graph

**This is where part 3 begins: how the tools work, and what changes in a large app.** You can use Hilt well for a long time without it.

### 1 · In one line
✅ During the build, Dagger draws a map of who needs whom, checks that it is complete and has no circles, and writes the code that creates everything in the right order. While the app runs, that code is all there is.

### 2 · The problem it solves
In the opening you read `DaggerAppComponent`. How did Dagger get there, and what else did it write? You need to know when a build is slow, when you step through generated code in a debugger, or when someone claims that "DI makes the app slow".

Libraries before Dagger did this work while the app was running. They searched for constructors with reflection, which cost time at every start, and reported mistakes as crashes. Dagger's aim is to write the code a careful engineer would have written by hand.

### 3 · Example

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

To read the generated code for this class, build and open `app/build/generated/ksp/debug/java/<package>/SyncScheduler_Factory.java`. With Hilt, the components themselves are in another folder: `app/build/generated/hilt/component_sources/debug/`.

### 4 · Why it was designed this way

There were two reasons. The user waits for every millisecond before the first picture, so nothing should be searched for at start. And **R8**, the tool that removes unused code from a release build, can only judge code that is called in the ordinary way; a constructor found by reflection has to be protected with special rules. Generated code calls constructors directly. The price is a longer build, which machines pay and users do not.

### 5 · 🏗️ How it works internally

The processor runs inside KSP (in older projects inside KAPT, which first turned Kotlin into Java stubs). It works in steps:

1. **Collect** — every `@Inject` constructor, `@Provides`/`@Binds` method, `@Component`/`@Subcomponent`, qualifier and scope annotation on the compile classpath.
2. **Key** — reduce each to a *binding key* = fully-qualified type + optional qualifier. `@IoDispatcher CoroutineDispatcher` and `CoroutineDispatcher` are two different nodes.
3. **Resolve** — starting from component entry points (provision methods, `inject(activity)` members-injection methods), walk each dependency edge and look the key up. Unresolvable ⇒ `[Dagger/MissingBinding]`. Two bindings for one key ⇒ `[Dagger/DuplicateBindings]`.
4. **Validate** — the graph must be acyclic (a cycle is legal only if some edge is deferred through `Provider`/`Lazy`), and a scoped binding may not depend on a shorter-lived scope.
5. **Order** — sort the objects so that each comes after the ones it needs (a *topological sort*). `initialize()` follows that order.
6. **Emit** — one `*_Factory` per injectable constructor, one `*_MembersInjector` per class with `@Inject` fields, one `Dagger*Component` per `@Component`, plus a factory class per `@Provides` method.

Here is a slightly larger example than the opening, with an analytics class that is shared and needs an `Application`:

```kotlin
interface AnalyticsLogger { fun log(event: AnalyticsEvent) }

@Singleton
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

What Dagger generates, 🟡 shortened and with comments added:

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
    // @Binds left no trace: the interface leads straight to the implementation.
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
    Object result = instance;            // 1st read: usually finished here
    if (result == UNINITIALIZED) {
      result = getSynchronized();
    }
    return (T) result;
  }

  private synchronized Object getSynchronized() {   // one thread at a time
    Object result = instance;            // 2nd read, inside the lock
    if (result == UNINITIALIZED) {
      result = provider.get();
      instance = reentrantCheck(instance, result);  // store it; throws if creating it
                                                    // recursively produced another one
      provider = null;                   // the factory is no longer needed
    }
    return result;
  }
}
```

**Why two checks?** Taking a lock at every access would make each use a little slower, forever. So the first check is done without one. It can be fooled: two threads may both see "not created yet". The second check, inside the lock, settles it. This technique is called **double-checked locking**.

**Why `volatile`?** Without it, another thread could see the reference before the object's fields had been written, and use a half-built object. Writing to a `volatile` field guarantees that everything written before it is visible to a thread that reads it. (Early Java got this wrong, and it is a famous bug.)

After the first time, access costs one read and one comparison. So the price of making something a singleton is memory and not speed.

#### Step-by-Step Dry Run: `DoubleCheck.provider()` Across Two Concurrent Threads

The main thread and a background thread ask for the same `@Singleton` at the same moment.

| Step | Main thread | Background thread | `instance` |
|---|---|---|---|
| 1 | Reads: not created | Reads: not created | `UNINITIALIZED` |
| 2 | Takes the lock, reads again: not created | Waits for the lock | `UNINITIALIZED` |
| 3 | Calls `provider.get()`, stores the object, lets go of the lock | Waits | the object |
| 4 | Uses it | Gets the lock, reads again: **created**. Returns it | the object |
| Later | Reads: created. No lock | Reads: created. No lock | the object |

The constructor ran once. Notice what the background thread did in step 4: without the second check, it would have built another one.

**With Hilt the code looks a little different.** Hilt's Gradle plugin turns on `fastInit`, which aims at a quick start. In place of one factory object per binding, each component has a single class, `SwitchingProvider`, with a numbered `switch`: number 0 creates this, number 1 creates that. Fewer classes have to be loaded when the component is created. `DoubleCheck` works as before.

### 6 · ⚠️ Caveats & gotchas

- **Dagger sees the compile classpath, not your architecture.** A binding declared in a module no component includes simply does not exist; the error is a missing binding, never "unused module".
- **`@Inject` does not *install* anything.** It makes a type constructible if something asks for it. Nothing asks ⇒ nothing is generated into the component.
- **Stale generated sources are a real failure mode.** After changing processor or Kotlin versions, incremental KSP can resolve against a previous round's output; a `clean` is occasionally genuinely required.
- **Each component has its own graph.** Two `@Component`s that both include `PlatformModule` hold two independent copies of every scoped binding in it.
- **A library with `@Inject` constructors should run the Dagger processor itself.** If it did not, Dagger writes the missing `*_Factory` in *your* module, which costs build time and works only for classes that your module may use. For `@AssistedInject` it is an error since Dagger 2.61.
- **Members injection order.** `*_MembersInjector` populates fields *after* the object is constructed, so `@Inject lateinit var` fields are unusable in an Activity's constructor or field initialisers — only from `onCreate()` after `super.onCreate()`.

### 7 · 🧠 Misconceptions

- **"Dagger uses reflection."** Dagger 2 does not. The only reflection in a typical Hilt app is `Class` literals used as multibinding map keys, plus whatever Retrofit/Room/kotlinx-serialization do.
- **"The generated component is a big type→object map."** It is a class with fields and functions. Getting something is a function call, with no search.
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

- Read the real thing: `Dagger*.java`, in the KSP output for plain Dagger and in `app/build/generated/hilt/component_sources/` for Hilt. Every scoped binding is a `DoubleCheck.provider(…)` line in `initialize()`.
- Count what you generate: `(Get-ChildItem -Recurse app\build\generated\ksp -Filter *_Factory.java).Count`.
- Measure the processor: `./gradlew :app:assembleDebug --scan` and look for KSP tasks on the critical path.
- In Android Studio, *Find Usages* on a `@Provides` method jumps to generated call sites — the fastest way to see which component installed it.

### 11 · 📚 References

- Dagger users guide, including the "full stack with generated code" rationale — <https://dagger.dev/dev-guide/>
- Dagger KSP setup — <https://dagger.dev/dev-guide/ksp>
- Migrate from KAPT to KSP — <https://developer.android.com/build/migrate-to-ksp>

---

## Hilt's bytecode transform

### 1 · In one line
✅ Your source says `class MainActivity : ComponentActivity()`. In the finished app, `MainActivity` extends a class called `Hilt_MainActivity`, which Hilt generated and which fills in your `@Inject` fields. A Gradle plugin makes the swap after compilation.

### 2 · The problem it solves
You write `@Inject lateinit var analytics` in an Activity and never assign it. When `onCreate` runs, it has a value. Who put it there?

Somebody has to do it after Android has created the object and before your code uses the field. With plain Dagger you wrote that line in every Activity, and in the right place. Hilt generates a class that does it. But a class only runs if it is part of the inheritance chain, and *you* decided what your Activity extends.

Without the plugin you would write `class MainActivity : Hilt_MainActivity()`, naming a class that does not exist until the first successful build. So the editor shows errors in a new project, and a generated name becomes part of your code.

### 3 · Example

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
    implementation("com.google.dagger:hilt-android:2.61")
    ksp("com.google.dagger:hilt-compiler:2.61")
}
```

### 4 · Why it was designed this way

The plugin changes the *compiled* class and leaves your source alone. In exchange you depend on a build plugin, and what runs is not quite what you wrote. Google judged that a strange name in every Activity would annoy people daily, while a missing plugin is one clear error.

### 5 · 🏗️ How it works internally

For an `@AndroidEntryPoint class MainActivity : ComponentActivity()`:

1. The Hilt processor generates `Hilt_MainActivity extends ComponentActivity`. Its constructor registers a listener that Android's `ComponentActivity` calls at the beginning of its `onCreate`. The listener gets the `ActivityComponent` (from the retained component, which comes from the `Application`) and injects your fields, once.
2. It also generates `MainActivity_GeneratedInjector`, an `@EntryPoint`-style interface installed in `ActivityComponent`, which is how the component knows how to inject this class.
3. The Gradle plugin's ASM transform (ASM is a library for editing compiled classes) rewrites `MainActivity`'s superclass from `ComponentActivity` to `Hilt_MainActivity`, and rewrites `super.…()` call sites accordingly.
4. `@HiltAndroidApp` does the same for `Application`, and additionally triggers generation of the root: `App_HiltComponents` (all component interfaces) and `Hilt_App`, which creates `SingletonComponent` lazily on first access and injects the `Application` in `onCreate()`.

```text
Source you write                Runtime hierarchy after the transform
────────────────────            ──────────────────────────────────────
MainActivity                    MainActivity
  : ComponentActivity             : Hilt_MainActivity        (generated)
                                    : ComponentActivity

Lifecycle:
  your onCreate() starts               // fields not set yet
    → super.onCreate()                  // Hilt_MainActivity, then ComponentActivity
        → "context available" listener
            → inject()                  // @Inject fields set
    → the rest of your onCreate()       // fields ready
```

### 6 · ⚠️ Caveats & gotchas

- **A module with `@AndroidEntryPoint` classes but without the plugin does not build.** The message is: "Expected @AndroidEntryPoint to have a value. Did you forget to apply the Gradle Plugin? (com.google.dagger.hilt.android)". Apply the plugin in *that* module; do not follow the hint about a value.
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
| If it is set up wrongly | 🟠 A clear message, if you read to its end | ✅ Obvious missing-class error |

### 9 · 🎯 When to use / avoid

| Situation | Do | Not |
|---|---|---|
| Any Android module with `@AndroidEntryPoint` | Apply `com.google.dagger.hilt.android` | Rely on `:app`'s plugin |
| Pure Kotlin/JVM module with only `@Module`s | `implementation("com.google.dagger:hilt-core:…")` for `@InstallIn`, plus KSP with `hilt-compiler` | Applying the Android plugin or `hilt-android` |
| Custom `View` needing Fragment bindings | `@AndroidEntryPoint` + `@WithFragmentBindings` | Injecting the Fragment manually |
| Class Android creates that Hilt does not support | `@EntryPoint` + `EntryPointAccessors` | Faking an `@AndroidEntryPoint` |
| You need to see injected fields in the constructor | ❌ Impossible — redesign | Moving logic into a lifecycle callback is the fix |

### 10 · 🔍 How to observe it

- Prove the rewrite at runtime: `Log.d("Hilt", javaClass.superclass.name)` in `onCreate` prints `…Hilt_MainActivity`, not `androidx.activity.ComponentActivity`.
- Read `app/build/generated/ksp/debug/java/**/Hilt_MainActivity.java` — the injection call site is a handful of lines.
- Inspect the transformed class: APK Analyzer → `classes.dex` → your Activity → the superclass shown is the generated one.
- Remove the plugin once on purpose and read the error, so that you recognise it later.

### 11 · 📚 References

- Dependency injection with Hilt — plugin setup, `@HiltAndroidApp`, `@AndroidEntryPoint` — <https://developer.android.com/training/dependency-injection/hilt-android>
- Hilt components — <https://dagger.dev/hilt/components>

---

## Multibindings

### 1 · In one line
✅ Several modules can each add an element to one `Set` or `Map`, and whoever needs the collection receives all of them. So a feature can register itself, and nobody keeps a central list.

### 2 · The problem it solves
When the user signs out, several features must clean up: the profile clears its cache, the checkout empties its basket, downloads stop. The obvious code is a function in `:app` that calls each one. It has to know every feature, every team edits it, and the feature somebody forgets keeps the last user's data.

Turn it round. Each feature says, "here is something to run on sign-out". The sign-out code receives the whole set and runs it.

With ordinary bindings that is impossible, because two instructions for one key are an error. A **multibinding** is the exception: `@IntoSet` means "add this to the collection".

### 3 · Example

**Use case 1: a map that creates ViewModels.** With Hilt you do not need this, because `@HiltViewModel` does it for you. It is shown because it is how that works, and because plain Dagger projects contain it. Use it only in a project without Hilt, and with ViewModels that have a plain `@Inject` constructor: Hilt refuses to inject a `@HiltViewModel` class in any other way than its own.

```kotlin
@MapKey
@Retention(AnnotationRetention.RUNTIME)
annotation class ViewModelKey(val value: KClass<out ViewModel>)

// Each feature module contributes its own ViewModels. :app never edits.
@Module                                   // listed in your @Component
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

**Use case 2: features that register themselves.** `:feature:profile` and `:feature:checkout` must appear in the app's navigation and in its logout cleanup, without any feature depending on another:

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

    // Every hook gets its turn, even if another one fails.
    suspend fun runLogoutHooks() {
        for (hook in logoutHooks) {
            try {
                hook.onLogout()
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                Log.e("Logout", "${hook::class.simpleName} failed", e)
            }
        }
    }
}
```

The Gradle dependency arrows now all point at `:core:navigation`. Neither feature can reach the other, and `:app` does not enumerate features — which is the modularisation property described in [09 · Architecture & Modularization](09-architecture-and-modularization.md).

### 4 · Why it was designed this way

The collection is assembled by the *graph*, not by a class, so contribution is possible from any module on the compile classpath without the consumer knowing the contributors. This is the idea of a plug-in system, checked during the build: a duplicate map key is a build error, and a contributed element whose dependencies are missing is a build error, whereas a hand-rolled `ServiceLoader` registry would fail at runtime.

### 5 · 🏗️ How it works internally

- `@IntoSet` — the processor collects every contribution to the key `Set<T>` and generates a `SetFactory` that builds an immutable set from the individual providers. `@ElementsIntoSet` contributes a whole `Set<T>` at once. Elements that are `equals` appear once, without an error.
- `@IntoMap` + a `@MapKey` annotation — the processor generates a `MapFactory` (or `MapProviderFactory`) whose entries are the annotation values. **The same key twice is a build error** (`[Dagger/MapKeys] The same map key is bound more than once`), unlike an equal element in a set. Since 2.61 this is also checked between a component and its children.
- Injecting `Map<K, Provider<V>>` instead of `Map<K, V>` means the values are *not* constructed until you call `get()` on the one you need — essential for a ViewModel factory, where constructing all ViewModels to build the map would be absurd.
- A trap for Kotlin users: in a constructor parameter, Kotlin turns `Set<Foo>` into what Java calls `Set<? extends Foo>`, "a set of some kind of Foo". For Dagger that is a different key. Writing `Set<@JvmSuppressWildcards Foo>` prevents it.

### 6 · ⚠️ Caveats & gotchas

- **Forget `@JvmSuppressWildcards` and you get a baffling error**: `java.util.Set<? extends FeatureEntry> cannot be provided…`, although you did contribute to it. Newer versions add a hint that mentions `@JvmSuppressWildcards`.
- **An empty multibinding is only available if something declares it.** If no module contributes and none declares `@Multibinds`, `Set<FeatureEntry>` is a missing binding rather than an empty set. Declare `@Multibinds fun entries(): Set<FeatureEntry>` in a module to guarantee the empty case compiles.
- **Set order is unspecified.** If your plugins must run in order, contribute to a `Map<Int, T>` and sort by key, or give the elements an explicit priority field — never rely on iteration order.
- **Every contributed element is a class R8 can no longer see as unused**, because the set factory references it. Contributing a feature keeps its whole implementation graph alive in the APK.
- **Contributions are eager to *construct* when you inject `Set<T>`** — the entire set is built at injection time. Inject `Provider<Set<T>>` or `Lazy<Set<T>>` to put that off. `Set<Provider<T>>` is not supported; if you want to create elements one by one, use a `Map<K, Provider<T>>`.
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

- Log the registry at startup in debug builds: `entries.forEach { Log.d("Features", it::class.java.name) }`. With plain Dagger, a module you forgot to list contributes nothing, and nothing tells you. With Hilt, the same happens if `:app` does not depend on the feature.
- Read the generated `SetFactory.builder(n, m)` call in the component — `n` is the exact number of contributions Dagger found.
- Assert it in a test: inject the `Set<FeatureEntry>` and compare its size with the number you expect. This catches a feature that stopped contributing after a module refactor.
- `./gradlew :app:dependencies --configuration debugRuntimeClasspath` proves which feature modules are actually on the classpath.

### 11 · 📚 References

- Dagger multibindings, including the `@JvmSuppressWildcards` requirement — <https://dagger.dev/dev-guide/multibindings>
- Modularisation strategy — [09 · Architecture & Modularization](09-architecture-and-modularization.md)

---

## Multi-module Hilt at scale

### 1 · In one line
✅ In an app of many Gradle modules, each module declares its own bindings with `@InstallIn`, and Hilt collects them when it builds `:app`. Nobody keeps a list. The collecting costs time in every build.

### 2 · The problem it solves
With plain Dagger, the component names its modules: `@Component(modules = [Network, Data, Feed, Profile, …])`. In an app with thirty Gradle modules that line is edited by every team and has to see everything.

With Hilt, a module says where it belongs, and that is all. A new feature needs one line in the build file of `:app`, so that it is part of the app, and no other change there.

### 3 · Example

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
3. `settings.gradle.kts` — `include(":feature:settings")`, as for any new module.
4. Nothing else. No component edit, no module list, no `:app` source change — the `@IntoSet` contribution puts the feature into navigation.

### 4 · Why it was designed this way

You gain independence for the features and pay with build time. The app-wide component can be written only when all modules are known, so that step waits for all of them, and a changed binding anywhere makes it run again. Hilt therefore does it in tasks of its own, so that `:app`'s *Kotlin* code need not be compiled again each time.

### 5 · 🏗️ How it works internally

1. Processing a module annotated `@InstallIn(SingletonComponent::class)` emits a small metadata class into a well-known package (`hilt_aggregated_deps`), recording "this module belongs in this component".
2. The same happens for `@EntryPoint`s, `@AndroidEntryPoint` generated injectors and `@HiltViewModel`/`@HiltWorker` contributions.
3. For the module with `@HiltAndroidApp`, the plugin's task `hiltAggregateDepsDebug` collects all of that metadata and writes `App_HiltComponents`.
4. `hiltJavaCompileDebug` then runs Dagger on it and compiles the real components. This is where errors about the graph appear. The arrangement is called the aggregating task and is on by default.

```mermaid
flowchart BT
  N[":core:network<br/>@InstallIn(SingletonComponent)"] --> AGG["aggregated metadata<br/>on the compile classpath"]
  D[":core:database<br/>@InstallIn(SingletonComponent)"] --> AGG
  F1[":feature:feed<br/>@HiltViewModel + @IntoSet"] --> AGG
  F2[":feature:profile<br/>@HiltViewModel + @IntoSet"] --> AGG
  AGG --> ROOT[":app<br/>@HiltAndroidApp → generates the components"]
```

### 6 · ⚠️ Caveats & gotchas

- **`:app`'s Hilt task is on the critical path of every build.** In a large app the aggregation + root generation step is often the single longest task after the last Kotlin compilation. Measure it with a build scan before optimising anything else in DI.
- **`internal` modules are the right default.** A `@Module` marked `internal` is still aggregated but cannot be referenced by other Gradle modules, which prevents a feature from accidentally coupling to another feature's bindings. The exception is a module that tests elsewhere must replace: `@TestInstallIn(replaces = [DataBindings::class])` has to name it, so either make it public or keep the test module in the same Gradle module.
- **Bindings must be visible to the component that needs them.** A module `@InstallIn(SingletonComponent::class)` in a module `:app` does not depend on is simply not there — the classic "it works in my feature's test but not in the app" failure.
- **`api` vs `implementation` matters for annotations and contracts.** The interface a feature contributes to must be on the consumer's compile classpath; keep contract interfaces in a small `:core:*` module exposed with `api`.
- **Two features binding the same unqualified key is a build failure that neither team can fix alone.** Keep shared keys typed and qualified, and own them in `:core`.
- **Test builds collect too.** Tests share one generated component by default. Each test class with `@BindValue`, `@UninstallModules` or modules of its own gets another, and many of these make test builds slow.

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
| Test build time | 🟠 One shared component, plus one for each test class with its own bindings |
| Discoverability | ❌ "Where does this binding come from?" requires a graph search, not a file jump |
| Correctness | ✅ Cross-module wiring errors are still compile errors |

### 9 · 🎯 When to use / avoid

| Situation | Approach | Instead of |
|---|---|---|
| 10+ modules, several teams | Hilt with `@InstallIn` next to implementations | A hand-maintained component in `:app` |
| Feature must appear in navigation/registries | `@IntoSet` contribution from the feature | `:app` importing the feature's concrete types |
| Pure Kotlin `:domain` module | No Hilt; plain constructors | Adding the Hilt plugin to a module with no Android classes |
| KMP `:shared` module | Koin / kotlin-inject / Metro | Hilt (JVM+Android only) |
| Build time dominated by `:app` Hilt tasks | Check that nobody turned `enableAggregatingTask` off; reduce modules that contribute to the root; consider fewer Hilt-processed modules | Removing DI entirely |
| Two features need the same object | Bind it once in `:core:*` | Duplicating the binding in both features |

### 10 · 🔍 How to observe it

- `./gradlew :app:assembleDebug --scan` → *Timeline* → look for `kspDebugKotlin`, `hiltAggregateDepsDebug` and `hiltJavaCompileDebug`. Together they are what DI costs in your build.
- Compare incremental costs: touch a binding in `:core:network`, rebuild, and record which tasks re-ran. Then do the same for a comment in a feature ViewModel.
- `rg -n "@InstallIn" --type kotlin -c` per module shows where bindings actually live versus where you think they live.
- `ls app/build/generated/ksp/debug/java/hilt_aggregated_deps/` lists the aggregated metadata classes — one per contributing module element.

### 11 · 📚 References

- Hilt components and `@InstallIn` — <https://dagger.dev/hilt/components>
- Hilt setup, plugin and dependencies — <https://developer.android.com/training/dependency-injection/hilt-android>
- Modularisation guidance — [09 · Architecture & Modularization](09-architecture-and-modularization.md) and [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## DI's cost

### 1 · In one line
✅ The generated container costs almost nothing at start. What costs is what your providers build, and when. The rest of the bill is build time.

### 2 · The problem it solves
The release that introduced Hilt starts 180 ms slower. The team blames Hilt.

A recording of the start shows something else. `Application` now has the line `@Inject lateinit var analytics: AnalyticsSdk`. Before, that SDK was created on a background thread after the first screen. Now it is created while Android waits for the `Application`.

That is the typical story. Injection makes creating an object invisible: a parameter in a constructor looks the same whether it stands for a date formatter or for loading a 30 MB model.

### 3 · Example

```kotlin
// 🔴 Everything on the critical path. The graph is blamed; the providers are guilty.
@HiltAndroidApp
class NewsApp : Application() {
    @Inject lateinit var database: AppDatabase      // creates Room's classes; opens on first query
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
    @Inject lateinit var crashReporter: CrashReporter   // must be first, so not lazy
    @Inject @ApplicationScope lateinit var appScope: CoroutineScope

    override fun onCreate() {
        trace("NewsApp.onCreate") {
            super.onCreate()
            // Crash reporting genuinely must be first — everything else waits.
            crashReporter.install()
        }
        // Prepare the expensive objects in the background. This starts right away and
        // competes for the processor; to wait for the first frame, start it from the first
        // screen instead. Check that an SDK may be started on a background thread.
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
    Room.databaseBuilder<AppDatabase>(context, "articles.db")
        .setDriver(BundledSQLiteDriver())
        .build()
```

**Build-time cost — KAPT vs KSP.** KAPT generates Java *stubs* for every Kotlin source file before any annotation processor runs; stub generation frequently dominates and scales with total source size, not with the number of annotations. KSP reads Kotlin declarations directly, skips stubs, and supports incremental processing. Dagger has supported KSP since 2.48 (2023), and Google's Hilt instructions use it. KAPT is in maintenance.

```kotlin
// build.gradle.kts — KSP, not KAPT.
plugins {
    id("com.google.devtools.ksp")
    id("com.google.dagger.hilt.android")
}
dependencies {
    implementation("com.google.dagger:hilt-android:2.61")
    ksp("com.google.dagger:hilt-compiler:2.61")
}
```

**R8.** Dagger and Hilt ship their own consumer rules and generate code that references constructors directly, so no broad keep rule is needed. The reflection-era rule

```proguard
# 🔴 Legacy: from the days when libraries found @Inject constructors by reflection.
# Dagger never looks for them by name.
-keepclasseswithmembernames class * { @javax.inject.Inject <init>(...); }
```

does nothing useful with Dagger. Because of `names` in the option, R8 may still remove unused classes, but it may not rename the ones it keeps. The variant without it, `-keepclasseswithmembers`, is worse: it keeps every injectable class, used or not. See [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) for the AGP 9.x `optimization {}` DSL and `analyzeReleaseR8Config`.

### 4 · Why it was designed this way

Dagger's design deliberately front-loads cost to build time so runtime is cheap: generated field reads and constructor calls, no reflection, no scanning. Scoped instances are created *lazily*, so a well-built graph adds very little to `Application.onCreate` — the component object plus its provider fields. The pathology is architectural: eager singletons and SDK initialisation dragged onto the startup path.

### 5 · 🏗️ How it works internally

| Cost | What actually happens | Typical magnitude |
|---|---|---|
| Creating the component | A handful of small objects; Hilt's `fastInit` mode keeps the number of classes low | 🟡 Usually far below the cost of the objects themselves; measure yours |
| Class loading | Each generated `*_Factory` is a class the runtime must load when first touched | Small per class, real in aggregate on cold start |
| What is created early | Analytics and crash SDKs, a loaded model, a database if something queries it | 🟡 **From a few to hundreds of ms. This is where the time goes** |
| KSP processing | One processing round per module with bindings | Seconds per clean build, module-dependent |
| Hilt aggregation | Root component generation, dependent on every contributing module | Often the longest single task in `:app` |
| Dex/method refs | ~1 factory class per injectable type + the Dagger runtime | Matters near the 64K method-ref limit **before** R8 |

The startup rule that follows: **the graph is cheap, the objects are not.** Deferring with `Lazy`/`Provider` moves the object cost; it does not remove it, and moving it to the first tap converts a startup metric into a jank metric.

### 6 · ⚠️ Caveats & gotchas

- **Measure a *cold* start, on a real mid-tier device, on a release build.** Debug builds have different class-loading behaviour and no R8; a warm start measures nothing about DI.
- **`Lazy` can turn a startup regression into a jank regression.** Deferring a 200 ms initialiser to the first tap moves it into the frame budget, where 8.3–16.7 ms is the whole allowance.
- **`@Singleton` retains for the process.** A DI-driven memory regression usually looks like "steady-state RSS grew" rather than "startup got slower".
- **Test builds can pay more.** Each test class with its own bindings has a component generated for it. Hundreds of them make CI slow; `@TestInstallIn` avoids that.
- **Do not mix KAPT and KSP for interdependent processors.** If Dagger (KSP) must resolve a type generated by a KAPT-only processor, it cannot see it, and you get a missing-binding error that looks like a graph bug.
- **Class count is not method count is not size.** Measure the one you care about with APK Analyzer rather than reasoning from binding counts.

### 7 · 🧠 Misconceptions

- **"Dagger slows down app startup."** Creating the component is cheap. Creating expensive objects early is not, and that would cost the same without DI; you would only see it more easily.
- **"Koin is faster at startup because it has no codegen."** Codegen affects *build* time. At runtime Koin builds a registry and runs `single` lambdas; Dagger reads fields. In most apps the difference is small beside the time that SDKs take to start.
- **"Fewer bindings means a faster app."** Fewer *eagerly requested expensive* bindings means a faster app. A thousand unused bindings cost build time and dex size, not runtime.
- **"R8 needs keep rules for DI."** Dagger's generated code is direct and shrinkable. Old `@Inject` keep rules only stand in R8's way.

### 8 · ✅❌ Pros & cons

| Cost centre | Hilt/Dagger | Koin | Manual |
|---|---|---|---|
| Cold start (the tool itself) | ✅ Small | ✅ Small; the registry is built at start | ✅ None |
| Cold start (your objects) | 🟠 Identical — it is your providers | 🟠 Identical | 🟠 Identical |
| Build time | ❌ KSP + aggregation | ✅ Almost none; some with the compiler plugin | ✅ None |
| Dex/class count | ❌ ~1 factory per injectable type | ✅ Minimal | ✅ None |
| R8 friendliness | ✅ Direct references; consumer rules provided | 🟠 Reflection-free but registry-driven; keep rules for reflected types | ✅ Best |
| Test build time | 🟠 Extra component for each test class with its own bindings | ✅ Cheap | ✅ Cheapest |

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
- `analyzeReleaseR8Config` (AGP 9.3 and newer) to see which keep rules are actually in effect.

### 11 · 📚 References

- Dagger KSP (setup and requirements) — <https://dagger.dev/dev-guide/ksp>
- Migrate from KAPT to KSP — <https://developer.android.com/build/migrate-to-ksp>
- Hilt setup with KSP — <https://developer.android.com/training/dependency-injection/hilt-android>
- Build, shrinking and startup — [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md), [14 · Performance & Memory](14-performance-and-memory.md)

---

## Koin

**Part 4: choosing a tool.** Read it when the choice is yours, or when you join a project that chose differently.

### 1 · In one line
🟠 Koin is a container that you describe in Kotlin and that looks things up while the app runs. It needs no code generation and works on every Kotlin platform. A mistake can wait until somebody opens the screen, unless you add a check.

### 2 · The problem it solves
You are writing code that an Android and an iPhone app will share. Hilt and Dagger produce Java classes, and there is no Java on an iPhone.

Or your app is small, builds are slow, and you would like the wiring to be a file you can read.

In Koin, that file looks much like the container from the opening:

```kotlin
val appModule = module {
    single { Session() }                                    // one, shared
    single { HttpClient(get()) }
    single { SavedArticles() }
    single<ArticlesApi> { ServerApi(get()) }                // get() = "whatever this needs"
    factory { ArticlesRepository(get(), get()) }            // a new one each time
}
```

No tool runs during the build. The question is what happens when a line is missing.

### 3 · Example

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
    single<CoroutineDispatcher> { Dispatchers.IO }          // the repository asks for one
    single<AnalyticsTracker> { LogcatAnalyticsTracker() }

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
// Without the compiler plugin, this test is what stands between you and a crash.
class KoinConfigurationTest {
    @Test fun `every constructor parameter has a definition`() {
        val whole = module { includes(dataModule, featureModule) }
        whole.androidVerify()      // koin-android-test; knows Context, SavedStateHandle, …
    }
}
```

Check the modules *together*. `featureModule.verify()` alone would fail, because its `ArticleRepository` is defined in `dataModule`.

### 4 · Why it was designed this way

Koin optimises for the opposite end of the trade-off from Dagger: **iteration speed and readability over compile-time proof**. A definition is `single { ArticleRepository(get(), get()) }` — no annotations, no processor, no generated sources to read, and the module file reads like documentation. Since things are looked up while the app runs, that is also when a missing one is noticed.

Koin has been closing this gap. First came a test that checks the modules (`checkModules()`, now deprecated, then `verify()`). Today there is the **Koin Compiler Plugin**, which checks the whole graph during the build, including calls to `get()`, and reports a missing definition with file and line. Its documentation says a project it covers no longer needs a `verify()` test. The older KSP processor for Koin annotations is deprecated in its favour. (Checked December 2026: Koin 4.2.2, plugin 1.2.4.)

### 5 · 🏗️ How it works internally

1. `module { … }` builds a list of *definitions*, each carrying a type, an optional qualifier, a kind (`single`/`factory`/`scoped`) and a creation lambda.
2. `startKoin { modules(…) }` creates the `Koin` instance and indexes definitions by key (type + qualifier) in an instance registry.
3. `get<T>()` looks the key up and runs the lambda. Nested `get()` calls resolve recursively — so a missing transitive dependency throws when the *outer* lambda executes.
4. Kind determines caching: `single` memoises one instance in the root scope, `factory` creates every time, `scoped` memoises within a `Scope` object you create and close.
5. Android integrations layer on top: `androidContext()` binds `Context`, `viewModel { }` bridges into `ViewModelProvider.Factory`, `koinViewModel()`/`koinInject()` are the Compose entry points.

Compared with Dagger, resolution cost is a hash lookup plus a lambda call rather than a field read plus a constructor call — visible in a small benchmark and seldom in an app.

### 6 · ⚠️ Caveats & gotchas

- **`by inject()` inside a class is a service locator**, with all the consequences from the first section. Reserve it for Android classes you do not construct; use constructors everywhere else.
- **`verify()` reads constructors and nothing else.** It does not look at qualifiers, or at `get()` calls inside a definition's braces. Values passed with `parametersOf` have to be declared for it. It runs on the JVM only.
- **`startKoin` runs on the main thread in `Application.onCreate()`.** Building the registry is cheap, but every `single { }` body that does real work will run on first request — often during the first frame.
- **Calling `startKoin` twice throws.** Tests must use `stopKoin()` between cases or Koin's test rules; a stray `startKoin` in a test base class is a common flake.
- **Duplicate definitions are a runtime override, not an error, by default.** Two modules defining the same type silently resolve to whichever was loaded last unless you call `allowOverride(false)` in `startKoin`.
- **Qualifiers are string- or type-based** (`named("io")`). Without the compiler plugin, a typo is noticed only when the definition is needed.
- **Koin's API has moved across major versions** (Koin 3 → 4, annotations, the compiler plugin). Pin versions and read the migration notes rather than copying a blog snippet.

### 7 · 🧠 Misconceptions

- **"Koin is a service locator, therefore bad."** Koin is a *container* that can be used as either. Written with constructor injection and `singleOf(::Type)`, the dependency graph is as explicit as Dagger's; written with `by inject()` everywhere, it is a global.
- **"Koin has no compile-time checking at all."** With the compiler plugin it has, and most of what is said against Koin was written before it existed. It cannot check modules that are chosen by an `if` while the app runs; it then says that it skipped the check.
- **"Koin is slower at runtime."** Resolution is a map lookup and a lambda call. For a graph of a few hundred definitions this is not what makes an app slow; what the `single` lambdas *do* is.
- **"Koin cannot scope."** It has `scoped` definitions with explicit `Scope` objects, plus Android scope helpers. The difference is that lifetimes are managed by you at runtime rather than proven by a compiler.

### 8 · ✅❌ Pros & cons

| Axis | Koin |
|---|---|
| Build time | ✅ None by itself; a little with the compiler plugin |
| When you learn of a mistake | ❌ At run time by default; ✅ in the build with the compiler plugin |
| Readability | ✅ A module file reads like a wiring diagram; nothing generated to read |
| KMP | ✅ First-class across targets |
| Startup | 🟠 Registry construction is cheap; eager `single` bodies are not |
| Refactor safety | 🟠 As good as the check you run |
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
- Koin `verify()` — <https://insert-koin.io/docs/reference/koin-test/verify>
- Koin Compiler Plugin, what it checks — <https://insert-koin.io/docs/reference/koin-compiler/compile-safety>

---

## Other DI options

### 1 · In one line
🟠 Besides Hilt and Koin you may meet kotlin-inject and Metro, which both check at build time and work on all Kotlin platforms; Anvil and Toothpick, in older code; and plain functions, which are enough more often than people admit.

### 2 · The problem it solves
Two wishes are not met by Hilt or by Koin alone. One is Dagger's certainty in code shared with iOS. The other is less ceremony: Dagger was designed for Java, and in Kotlin much of it could be shorter.

You will also inherit projects. If a build file mentions Anvil, you should know what it was for and why it has to go.

### 3 · Example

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

```kotlin
// 🟢 The same graph in Metro. Its Gradle plugin, dev.zacsweers.metro, is all the setup there is.
@Inject class ArticleApiClient(private val http: HttpClient)
@Inject class ArticleRepository(private val api: ArticleApiClient)

@DependencyGraph
interface SharedGraph {
    val repository: ArticleRepository

    @Provides fun httpClient(): HttpClient = HttpClient()
}

val repository = createGraph<SharedGraph>().repository
```

> 🟡 kotlin-inject's exact annotation placement and generated `create()` entry point vary by version — check its README for the version you depend on before copying this shape.

### 4 · Why it was designed this way

The tools differ in where they do their work. **KSP** is a separate step that reads your declarations and writes source files; Dagger and kotlin-inject use it. A **compiler plugin** works inside the Kotlin compiler while it compiles, so there is no extra step and no source files to read. That is faster, and it ties the tool to the compiler's inner parts. When Kotlin 2.0 replaced the old compiler front end (K1) with a new one (K2), Anvil stopped working with it.

### 5 · 🏗️ How it works internally

| Tool | Mechanism | Targets | Status (December 2026) |
|---|---|---|---|
| **Dagger / Hilt** ✅ | KSP (KAPT legacy) → generated Java | JVM, Android | The standard for Android |
| **Koin** 🟠 | Lookup at run time; optional compiler plugin that checks the graph | KMP | Widely used; 4.2.2 |
| **kotlin-inject** ✅ | KSP → generated Kotlin; `@Component` abstract class, `Component::class.create()` | KMP | 0.9.0; `kotlin-inject-anvil` adds Anvil-style contribution |
| **Metro** 🟠 | Kotlin compiler plugin, no KSP step | JVM, Android, JS, Wasm, Native | 1.6.1, past its 1.0 and moving quickly; combines ideas of Dagger, Anvil and kotlin-inject, and can read their annotations during a migration |
| **Anvil** 🔵 | Kotlin compiler plugin merging Dagger modules/components | JVM, Android | **Deprecated** — K1 only; development ends when K2 becomes a requirement |
| **Toothpick** 🔵 | Reflection-free runtime graph with generated factories | JVM, Android | Legacy; rarely chosen for new work |
| **Factory functions** ✅ | None — `fun createX(…) = X(…)` | Everything | Always available |

### 6 · ⚠️ Caveats & gotchas

- **Compiler plugins are coupled to compiler internals.** Anvil's deprecation is the cautionary tale: a plugin that generates via K1 APIs does not survive K2. Metro is made for K2 and each release names the Kotlin versions it supports. A new Kotlin release may have to wait for it.
- **"KMP-capable" is not the same as "Android-integrated".** kotlin-inject and Metro give you a graph; neither gives you `SingletonComponent`/`ActivityRetainedComponent`/`ViewModelComponent` with Android lifetimes attached. You build that yourself.
- **Two DI frameworks in one app is a maintenance tax**, but it is a legitimate architecture: Hilt on the Android side, kotlin-inject/Koin in `:shared`, bridged by a single `@Provides` that pulls the shared component's exposed types into the Android graph.
- **Migration cost is dominated by entry points and tests**, not by bindings. Constructor-injected classes port unchanged; Android entry points, ViewModel factories and test infrastructure are the work.
- **Think about who maintains it.** DI touches every class of the app. Ask what you would do if the project stopped, and how many people you can hire who know it.

### 7 · 🧠 Misconceptions

- **"Anvil is the way to speed up Dagger builds."** It was, for K1-era Dagger with KAPT. It is deprecated and K1-only now; Dagger's KSP path plus Hilt aggregation covers most of what it offered.
- **"kotlin-inject is 'Dagger for KMP'."** It is a compile-time DI library with a Kotlin-first API. The Android component hierarchy — the thing most Android teams actually rely on — is Hilt's, and it does not come along.
- **"A compiler plugin is always faster than KSP."** It avoids a separate processing round, which usually helps. It also runs inside compilation, so a bug there breaks compilation rather than a processing task.
- **"Plain factory functions do not scale."** They scale poorly for *deep transitive graphs*. For libraries, KMP leaf modules and small tools they are the correct choice, and they impose zero constraints on consumers.

### 8 · ✅❌ Pros & cons

| Option | ✅ | ❌ |
|---|---|---|
| kotlin-inject | Compile-time safety on KMP; idiomatic Kotlin API | No Android component hierarchy; smaller ecosystem than Dagger |
| Metro 🟠 | No KSP step; KMP; features can contribute bindings | Tied to compiler versions; smaller community than Dagger or Koin |
| Anvil 🔵 | Removed Dagger module/component boilerplate at scale | Deprecated, K1 only — do not start new work on it |
| Toothpick 🔵 | Simple runtime model | Legacy; little reason to choose it today |
| Factory functions | Zero deps, zero build cost, works everywhere | No scoping, no contribution mechanism, O(depth) plumbing |

### 9 · 🎯 When to use / avoid

| Situation | Choose | Not |
|---|---|---|
| Android app, standard lifetimes | Hilt | Something nobody on the team knows |
| KMP shared module needing compile-time safety | kotlin-inject or Metro | Hilt |
| KMP shared module, runtime DI acceptable | Koin | Hilt |
| Published library | Factory functions / constructors | Any framework |
| Existing Anvil codebase | Plan migration (Dagger KSP + Hilt, or kotlin-inject-anvil / Metro) | Adding more Anvil |
| Curious about Metro | Try it in one small module first, including ViewModels and tests | Moving the whole app at once |

### 10 · 🔍 How to observe it

- Read the project's own status before adopting: `github.com/square/anvil` states the deprecation in its README header; `github.com/ZacSweers/metro` states its supported Kotlin range in a badge. Both take ten seconds to check and settle most arguments.
- Measure before switching for build speed: record `./gradlew :app:assembleDebug --scan` timings before and after on the same machine and the same daemon state.
- Check Kotlin compatibility explicitly — for a compiler plugin, the supported Kotlin version range is a hard constraint on your whole build.
- Prototype the *entry points*, not the bindings: bindings always port; ViewModel/Worker/test integration is where the cost is.

### 11 · 📚 References

- kotlin-inject — <https://github.com/evant/kotlin-inject>
- Metro — <https://github.com/ZacSweers/metro>
- Anvil (deprecation notice in the README) — <https://github.com/square/anvil>
- KMP considerations — [22 · KMP & Beyond](22-kmp-and-beyond.md)

---

## Decision & migration

### 1 · In one line
🟠 Choose by four questions: when do you want to learn of a mistake, how long may a build take, which platforms do you need, and how many people work on it. Change tools only for a problem you have measured.

### 2 · The problem it solves
A new lead joins and says, "Everybody uses Hilt, we should move." The app uses Koin and has 400 classes. Moving means touching constructors, modules, every screen's entry point and most tests, for weeks, and at the end the user sees the same app.

It may still be right. If missing definitions have crashed the app three times this year, it probably is, or else a check in the build is. You can only tell if you know which problem you want to be rid of.

### 3 · Example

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
        (application as NewsApp).component.inject(this)   // by hand, and easy to forget
        super.onCreate(savedInstanceState)
    }
}
```

```kotlin
// After, step by step:
// 1. Add the Hilt plugin and ksp(hilt-compiler); annotate Application.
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
    @Binds @Singleton fun articleRepository(impl: OfflineFirstArticleRepository): ArticleRepository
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

### 4 · Why it was designed this way

No tool wins everywhere, because each pays with something else. Hilt pays with build time for certainty. Koin pays with later discovery of mistakes for quick builds and all platforms. Doing it by hand pays with edits for having nothing to learn. The table compares them; how much each row weighs is for you to say.

### 5 · 🏗️ How it works internally

| Axis | Hilt | Plain Dagger | Koin | Manual |
|---|---|---|---|---|
| Error timing | ✅ Compile time, with dependency path | ✅ Compile time | ❌ Runtime (✅ compile time with the compiler plugin) | ✅ Compile time |
| Build time cost | ❌ KSP + aggregation | ❌ KSP | ✅ Almost none; some with the plugin | ✅ None |
| Android lifetimes | ✅ Standard component tree | ❌ You build it | 🟠 Integrations, managed by you | ❌ You build it |
| KMP | ❌ JVM/Android only | ❌ JVM only | ✅ First-class | ✅ Trivially |
| Learning curve | 🟠 Moderate; Dagger concepts still apply | ❌ Steep | ✅ Shallow | ✅ None |
| Refactor safety | ✅ Broken wiring fails the build | ✅ Same | 🟠 Only as good as your verification | ✅ Compiler-enforced, but noisy |
| Runtime cost | ✅ Field read + constructor | ✅ Same | 🟠 Map lookup + lambda | ✅ Direct call |
| Cross-module contribution | ✅ `@InstallIn` + multibindings | 🟠 Manual module lists | 🟠 Module lists | ❌ None |
| Test infrastructure | ✅ First-class | 🟠 Hand-built | ✅ Module override | ✅ Constructors |
| Ecosystem/hiring | ✅ Google-maintained, ubiquitous on Android | ✅ Google-maintained | ✅ Large community | ✅ n/a |

**Reading it:** the only axes where Hilt loses are build time, KMP, and learning curve. If none of those is your top-three problem, Hilt is the default for an Android app. If KMP is a requirement, Hilt is disqualified for the shared module regardless of everything else.

### 6 · ⚠️ Caveats & gotchas

- **Big-bang DI migrations fail.** They touch every constructor and every test, so the branch cannot be kept green. Migrate one entry point or one feature slice per PR, with both mechanisms coexisting.
- **Do not migrate and refactor in the same commit.** "While I was moving this to Hilt I also fixed the scope" makes the diff unreviewable and the regression unbisectable.
- **Behaviour changes hide in scope translation.** A Koin `single` is per-`Koin`-instance; `@Singleton` is per-`SingletonComponent`. A Koin `factory` is a new instance per resolution; an unscoped Dagger binding is a new instance per *request*, including per `Provider.get()`. Check everything that holds state.
- **Tests are usually more work than production code.** Budget for the test-infrastructure rewrite explicitly, or it becomes the reason the migration stalls half-finished.
- **A half-finished migration is worse than either end state** — two mechanisms, two mental models, two failure modes. Set a deadline and a rollback plan.
- **Measure before and after**: cold start, build time (clean and incremental), and crash rate. Without numbers the migration cannot be judged, only defended.

### 7 · 🧠 Misconceptions

- **"Hilt is always the right choice."** Not for KMP shared modules, not for published libraries, and not always for a small single-module app where the whole graph is fifteen objects.
- **"Migrating to Hilt will speed up the app."** It will not measurably change runtime performance. It changes *error timing* and *lifetime correctness*. Sell it on that.
- **"You must pick one framework for the whole repo."** Hilt on Android plus Koin or kotlin-inject in `:shared` is a normal, working arrangement.
- **"Koin means you will ship DI crashes."** Much less so with its checks switched on. Know their limits: `verify()` does not see qualifiers or `get()` calls inside a definition, and neither check covers modules chosen while the app runs. Test those by hand.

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

## Precise definitions

For looking things up. Everything here was introduced in the sections above.

Three terms are often used as if they meant the same:

**Dependency injection**: A class receives its collaborators from outside — via constructor, field, or method — instead of constructing or locating them. *Test:* Can you read the constructor and know everything the class needs?

**Service locator**: A registry object that a consumer *queries* by key for a dependency. *Test:* Does the class reach out to something to get a dependency? Then it is a locator, whatever the library calls itself.

**Dependency inversion (DIP)**: A SOLID *design* principle: high-level policy and low-level detail both depend on an abstraction owned by the high-level module. *Test:* Which module owns the interface? If `:domain` declares `ArticleRepository` and `:data` implements it, you have inversion.

They are orthogonal. You can inject a concrete class (DI, no inversion). You can depend on an interface you fetch from a global (inversion, no DI). Dagger and Koin give you DI mechanics; only your module layout gives you inversion.

**Binding key**: Type **plus qualifier** — `@IoDispatcher CoroutineDispatcher` is a different key from `CoroutineDispatcher`. *Often misused:* Forgetting the qualifier is part of the key when reading an error.

**Component**: A runtime object that owns providers and scoped caches for one region of the graph. *Often misused:* Treating it as a process-global static.

**Scope**: A *cache policy*: at most one instance per component **instance**. *Often misused:* Reading `@Singleton` as "one per process, forever".

**Lifetime**: How long the component instance holding that cache actually lives. *Often misused:* Conflating scope (the annotation) with lifetime (the runtime fact).

**Qualifier**: An annotation that disambiguates two bindings of the same type. *Often misused:* Using `@Named("io")` for policy that deserves a typed annotation.

**`Provider<T>`**: An object with `get()` returning a `T` on demand. Whether it memoises depends on the underlying binding's scope, not on `Provider`. *Often misused:* Assuming `Provider` caches.

**`Lazy<T>`**: A deferred dependency that memoises the first value **for that injection site**. *Often misused:* Assuming `Lazy` is shared between two classes.

**Member injection**: Populating `@Inject` fields of an already-constructed object — Activities, Services, Views the framework created. *Often misused:* Using it where a constructor would work.

**Composition root**: The one place that knows concrete types and wires them: `Application`, a `@Component`, a Koin `module {}`. *Often misused:* Letting every class touch the root.

**Eager vs lazy**: Whether an instance is created during graph construction or on first request. Dagger creates scoped instances lazily; the *contents* of a provider decide the real cost. *Often misused:* Blaming "DI" for a slow start caused by a model or an SDK that is loaded inside a provider.

**Assisted injection**: Generated factory where some constructor parameters come from the graph and the rest are passed by the caller at runtime. *Often misused:* Binding a route ID globally to avoid writing a factory.

---

## 🧩 Design patterns in play

This section is for readers who know the classic design patterns or are asked about them. DI tools are made mostly of patterns for creating objects. (🟡 marks a loose fit.)

**Constructor injection** · **Dependency Inversion (SOLID)** ✅ — *not* a GoF pattern

The consumer declares an abstraction it needs; something else decides the implementation. This is a principle, not a GoF pattern, and calling it "the DI pattern" muddles both.

Roles: High-level = use case/ViewModel · abstraction = interface owned by the consumer's module · low-level = repository/API impl · composition root wires them; arrows point from both sides at the abstraction.

**`@Component` / `Dagger*Component`** · **Abstract Factory** ✅

Declares a family of related products (repositories, use cases, ViewModels) with consistent bindings and lifetimes; the concrete factory is generated.

Roles: AbstractFactory = the `@Component` interface · ConcreteFactory = `DaggerAppComponent` · Products = injected types · Client = entry points. Owns: the component owns the providers; consumers never own it.

**`Foo_Factory`** · **Factory Method** 🟡

Encapsulates creation of exactly one product — but the "method" is generated and never overridden by a subclass, so the GoF inheritance mechanism is absent.

Roles: Creator = `Foo_Factory` · Product = `Foo` · Collaborators = `Provider` fields · Owner = the component.

**`Provider<T>`** · **Factory** 🟡 (not the GoF *Factory Method*)

`get()` produces or retrieves on demand; whether it allocates depends on the binding's scope.

Roles: Factory = `Provider<T>` · Product = `T` · Client = the injected class · Owner = component or registry.

**`Lazy<T>` / `DoubleCheck`** · **Proxy (virtual proxy)** 🟡

Stands in for a not-yet-created object and materialises it on first access — the classic virtual-proxy role, though there is no shared interface with the subject.

Roles: Proxy = `DoubleCheck` · RealSubject = the dependency · Client = injected class · Also implements **double-checked locking** as an idiom.

**Scoped binding** · **Singleton** 🟡 — "**not** the GoF Singleton"

One instance shared per component instance, enforced by the component's field, *not* by a private constructor and a static accessor. The GoF Singleton controls its own instantiation; a scoped binding does not.

Roles: Instance = the scoped object · Owner = component instance · Access = memoising provider · Caveat = a second component means a second instance.

**Koin's `Koin` context** · **Service Locator** ✅

A registry consumers query by key. This is the canonical implementation, not an approximation.

Roles: Locator = `Koin` instance · Registry = module definitions · Client = `get()`/`by inject()` · Dependency arrow points client → locator, which is why it is used at edges only.

**`@IntoSet` / `@IntoMap`** · **Registry / plugin architecture** 🟡 (an architectural idiom, not GoF)

Independent modules contribute implementations into a collection assembled by the framework and consumed by a host that knows none of them.

Roles: Registry = generated `SetFactory`/`MapFactory` · Plugins = contributed bindings · Host = router/factory/registry consumer · Wiring = compile-time aggregation.

**`@AssistedFactory`** · **Abstract Factory** 🟡 / **Builder-free partial application**

Combines graph-owned dependencies with caller-supplied arguments behind one interface; the implementation is generated.

Roles: Factory interface = `@AssistedFactory` · Assisted args = ID/`WorkerParameters` · Graph deps = providers · Product = the `@AssistedInject` type.

**Hilt `@EntryPoint`** · **Adapter** 🟡

Adapts the generated component to an interface a non-Hilt class can consume.

Roles: Target = the `@EntryPoint` interface · Adaptee = generated component · Client = `ContentProvider`/initialiser/legacy class · Caveat: it is a locator by nature — keep it at edges.

**`@Module` with `@Provides` for `Retrofit`/`OkHttp`** · **Builder** 🟡 (the *product* uses Builder; the module does not)

The module method calls a real `*.Builder` — the Builder pattern belongs to Retrofit/OkHttp, not to Dagger. Calling `@Provides` "the Builder pattern" is wrong.

Roles: Builder = `Retrofit.Builder` · Director-ish = the `@Provides` method · Product = `Retrofit` · Owner = the component.

**Interceptor lists assembled by multibindings** · **Chain of Responsibility** ✅ (in OkHttp, not in Dagger)

The pattern lives in OkHttp's interceptor chain; DI only supplies the list — and note that set order is unspecified, so an ordered chain needs an explicit list.

Roles: Handlers = interceptors · Chain = `Interceptor.Chain` · DI role = assembling participants only.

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

Such questions seldom ask for annotations. They ask what code is generated, which component holds an object, and when a mistake becomes visible.

1. **Why did Dagger 2 choose compile-time code generation over runtime reflection, and what did that cost?**
   - **Core thesis:** Generate the exact code a careful engineer would write by hand so runtime resolution is plain field reads and constructor calls.
   - **Why it matters on Android:** No classpath scanning, no reflective instantiation on the cold-start path, R8 can shrink and inline normally because every reference is direct, and wiring errors fail the build with a full dependency path.
   - **Trade-off paid:** Every build pays for a KSP annotation-processing round per module, generated factory classes, and (under Hilt) an aggregation step on `:app`'s critical path.

2. **A scope annotation is just an annotation. What actually makes `@Singleton` produce one instance?**
   - **Core thesis:** The component instance owns the cache via `DoubleCheck.provider(…)`.
   - **Mechanism:** During validation Dagger checks that the scope annotation on the binding matches the component it is installed in; then in the generated component the binding's factory is wrapped in `DoubleCheck.provider(…)` and stored in a **field of that component instance**. `DoubleCheck.get()` uses double-checked locking over a `volatile` field: the first call constructs under a lock and publishes; subsequent calls take one volatile read. Because "one instance" is scoped to the component object's lifetime, two component instances yield two instances — which is why each Hilt test function gets a clean graph.

3. **Why is `ViewModelComponent` a child of `ActivityRetainedComponent` rather than of `ActivityComponent`?**
   - **Core thesis:** ViewModels survive configuration changes and Activities do not, so the component hierarchy must forbid `ViewModel → Activity` edges at compile time.
   - **Mechanism:** If `ViewModelComponent` were a child of `ActivityComponent`, a ViewModel could legally depend on `Activity` bindings, and Dagger's scope rules would permit holding an Activity reference across a rotation — the exact leak ViewModels exist to prevent. Parenting it to `ActivityRetainedComponent` makes that dependency unrepresentable in the graph.

4. **Production bug: after rotating a screen a few times, LeakCanary reports a retained `Activity` with `DaggerSingletonComponent` in the path. Diagnose and fix.**
   - **Diagnosis:** Something app-scoped captured an Activity-lifetime object: a `@Provides` function that passes an Activity off as a plain `Context`, an Activity handed to a `@Singleton` in an ordinary call, a listener registered on a `@Singleton` and never removed, or a `@Singleton` holding a `View`/`Fragment`.
   - **Fix:** Read the LeakCanary path to find the retaining field, then match lifetimes: if the object is genuinely per-screen, move it to `ActivityComponent` (nothing above it may hold an Activity); if it is app-wide, require `@ApplicationContext` and expose a `Flow` instead of retaining a callback. Dagger rejects `@ActivityScoped`-into-`@Singleton` at compile time, so a runtime leak is almost always an unqualified `Context` or a manual listener registration.

5. **Production bug: cold start regressed 180 ms in the release that adopted Hilt. Is Hilt responsible?**
   - **Diagnosis:** Almost certainly not directly. Measure first with Macrobenchmark (`StartupTimingMetric`, `StartupMode.COLD`, release build, mid-tier device) and a Perfetto trace around `Application.onCreate`. Creating the component only makes a few small objects; what shows up in the trace is the *contents*, such as an analytics SDK or a model being loaded, pulled onto the startup path because `@Inject lateinit var` fields on `Application` are populated inside `super.onCreate()`.
   - **Fix:** Inject `Lazy<T>` or `Provider<T>` for anything not needed before the first frame, warm it in a background coroutine afterwards, and verify you did not simply shift the cost into the first frame's draw budget.

6. **Walk through `[Dagger/MissingBinding]` for `@IoDispatcher CoroutineDispatcher`, given that `CoroutineDispatcher` is bound.**
   - **Diagnosis:** A binding key is **type plus qualifier**, so `@IoDispatcher CoroutineDispatcher` and `CoroutineDispatcher` are distinct keys; an unqualified binding never satisfies a qualified request.
   - **Triage steps:** Read the first line for the exact missing key and qualifier, then read the path downwards to see which entry point needed it and which component was being built (`…SingletonC`, `…ViewModelC`). Common causes: `SOURCE` retention on the qualifier annotation (invisible across compiled modules), a `@Module` installed in a component that is not an ancestor of the requester, or a missing Gradle module dependency on `:app`'s classpath.

7. **When is `Provider<T>` the right answer, and when is it hiding a design bug?**
   - **Right use:** Deferring an expensive dependency off a hot path, or obtaining a fresh instance per operation from an unscoped binding. It does not let an object reach into a shorter-lived component.
   - **Hiding a bug:** Using `Provider<T>` merely to silence `[Dagger/DependencyCycle]`. A cycle means two objects claim ownership of each other; deferring one edge makes the build pass while leaving the coupled design intact. Extract the shared state into a third object both depend on (for example, a `TokenStore` shared by `AuthInterceptor` and `TokenAuthenticator`, with refresh calls routed over a base `OkHttpClient`).

8. **Why is `@Binds` preferable to a pass-through `@Provides`, concretely?**
   - **Generated code difference:** `@Provides fun repo(impl: RealRepo): Repo = impl` generates a `Module_RepoFactory` class and costs a function call and a null check per request; if the module is a `class`, the component must also keep an instance of it. `@Binds` is an abstract compile-time alias: the interface key resolves straight to the implementation's provider and **generates zero runtime classes**.

9. **You have `Set<FeatureEntry>` contributed by eight feature modules. What does that cost, and what breaks?**
   - **Cost:** Every contributed class is reachable from the generated `SetFactory` (preventing R8 removal), injecting `Set<T>` eagerly constructs all elements at injection time (inject `Provider<Set<T>>` or `Lazy<Set<T>>` to delay that), and each module participates in Hilt aggregation.
   - **Common pitfalls:** Forgetting `@JvmSuppressWildcards` (Kotlin generates `Set<? extends T>`, a different key; the build fails with a missing binding), relying on `Set` iteration order (use `Map<Int, T>` when order matters), or forgetting to add the feature module to `:app`'s dependencies.

10. **How does `@HiltWorker` actually get its dependencies, and why does it fail on device but compile fine?**
    - **Mechanism:** `@HiltWorker` generates an `@AssistedFactory` for the worker (`Context` and `WorkerParameters` from WorkManager, remaining deps from Hilt) and binds it into a multibound map consumed by `HiltWorkerFactory`.
    - **Why it fails at runtime:** WorkManager only uses `HiltWorkerFactory` if `Application` implements `Configuration.Provider` **and** the default `androidx.work.WorkManagerInitializer` node is removed from `InitializationProvider` in `AndroidManifest.xml`. Miss either step and WorkManager falls back to reflection on a 2-arg constructor that does not exist.

11. **Your Koin app crashes only when a rarely used screen opens. What happened and what is the systemic fix?**
    - **Diagnosis:** Koin resolves keys at runtime, so a missing definition, typoed qualifier, unloaded module, or mismatched `parametersOf` call throws only when that screen's lambda executes.
    - **Systemic fix:** Use Koin's compiler plugin, or run `verify()` on the complete set of modules in CI, so that a missing definition fails the build, and enforce constructor injection so `by inject()` does not hide dependencies inside domain/data classes.

12. **Why can mixing KAPT and KSP break a Dagger build, and how do you fix it?**
    - **Mechanism:** KSP analyses Kotlin symbols directly and runs before KAPT's Java stub generation, so a KSP processor cannot resolve types generated later by a KAPT processor. If an `@Inject` constructor references a KAPT-generated type, Dagger's KSP processor fails with an unresolved symbol that looks like a missing binding.
    - **Fix:** Migrate the remaining processor in that module to KSP (Dagger and Hilt support KSP natively via `ksp(...)`).

13. **What actually breaks if the Hilt Gradle plugin is missing from a feature module?**
    - **What you see:** the build fails with "Expected @AndroidEntryPoint to have a value. Did you forget to apply the Gradle Plugin?".
    - **Mechanism:** the plugin does two things. It changes `MyFragment`'s superclass from `Fragment` to the generated `Hilt_MyFragment`, and it tells Hilt's processor that it will do so. Without that message, the processor insists that you name the base class in the annotation and extend `Hilt_MyFragment` yourself. The check exists because otherwise the app would build, injection would never run, and every `@Inject lateinit var` would crash on first use.

14. **How would you decide between Hilt and Koin for a new product with an iOS target?**
    - **Split by boundary:** Dagger and Hilt are JVM/Android-only and cannot compile in KMP `commonMain`, so `:shared` requires Koin, `kotlin-inject`, or Metro. The Android `:app` module can either use Hilt (bridging `:shared` exposures via `@Provides`) for compile-time Android lifecycle safety, or use Koin throughout, with its compiler plugin switched on.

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
- [ ] 🔴 Do not keep the state of a flow in a `@Singleton` and clear it by hand. Use `@ActivityRetainedScoped` if the flow has its own Activity, and a ViewModel scoped to the flow if the app has one Activity.
- [ ] 🔴 Apply the Hilt Gradle plugin in **every** Android module containing `@AndroidEntryPoint` classes, not just `:app`.
- [ ] 🔴 For `@HiltWorker`, verify all three parts: the annotation, `Application : Configuration.Provider` supplying `HiltWorkerFactory`, and removal of `androidx.work.WorkManagerInitializer` from the manifest's `InitializationProvider`.
- [ ] 🔴 In Hilt tests, give `HiltAndroidRule` `order = 0`, and give `@BindValue` properties their value where they are declared.
- [ ] 🔴 Use Dagger **KSP**, not KAPT, and keep a module's interdependent processors on one backend.
- [ ] 🔴 Do not add `-keepclasseswithmembernames class * { @javax.inject.Inject <init>(...); }` — it is left over from reflection-based libraries and only stops R8 from renaming classes.
- [ ] 🔴 Read a Dagger error from its first line (the missing/duplicate key, including qualifier) and fix the graph at the ownership boundary, not at the nearest file that compiles.
- [ ] 🔴 Write `Set<@JvmSuppressWildcards T>` where you inject a multibound collection.
- [ ] 🔴 If objects must share state, give them a scope and a test. A missing scope builds without a warning.
- [ ] 🟠 Keep bindings next to the implementation they bind, in the owning module; keep `:app` to the entry point and app-level overrides.
- [ ] 🟠 Mark `@Module`s `internal` so features cannot couple to each other's bindings, except those that tests in other modules must replace.
- [ ] 🟠 Use `@IntoSet`/`@IntoMap` for cross-module contribution instead of letting `:app` enumerate features — and use a `Map<Int, T>` when order matters.
- [ ] 🟠 Use `Lazy`/`Provider` for expensive objects off the first-frame path, then warm them deliberately in a background coroutine — and re-measure so startup cost has not simply become jank.
- [ ] 🟠 Break dependency cycles by redesigning ownership; use `Provider` to defer an edge only after that has been considered and rejected.
- [ ] 🟠 On Koin, use the compiler plugin, or run `verify()` on all modules together in CI, and treat any `by inject()` outside an Android entry point as a review finding.
- [ ] 🟠 Write most tests with constructors and fakes; reach for `@HiltAndroidTest` only when the Android graph itself is under test, and prefer `@TestInstallIn` over per-class `@UninstallModules`.
- [ ] 🟠 Before any DI migration, record cold start, clean and incremental build times, and DI-attributable crash rate — then migrate one feature slice per PR and re-measure.

---

## Where you are now

You can hand a class what it needs, build the parts by hand, and say when that stops being pleasant. You know that a scope decides who shares an object and for how long, you can find the two useful lines in a Dagger error, and you have seen that the generated container is ordinary code.

If you stopped at the exercises, come back to part 3 when a build is slow, or when you want several features to register themselves, and to part 4 when the choice of tool is yours.

The reading app still keeps its data in a pretend database. [Chapter 11](11-data-and-persistence.md) replaces it with a real one, and it is the next step on the route in the [README](README.md). [Chapter 12](12-networking-serialization-images.md) does the same for the server, and [chapter 17](17-testing.md) returns to testing with fakes.

**Previous:** [← 09 · App Architecture & Modularization](09-architecture-and-modularization.md) · **Index:** [README](README.md) · **Next:** [11 · Data & Persistence →](11-data-and-persistence.md)
