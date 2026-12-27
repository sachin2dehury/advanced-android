# 09 · App Architecture & Modularization

> Architecture is deciding which code owns each piece of data, how long that owner lives, and which parts of the app may know about which others. You notice it when the user rotates the phone, when Android stops your process, when a second screen needs the same data, and when a small edit takes minutes to build.

You need Kotlin and coroutines (chapters [01](01-kotlin-language-deep-dive.md) and [03](03-coroutines-and-flow.md)), the lifecycle and `ViewModel` ([07](07-lifecycle-viewmodel-navigation.md)) and basic Compose state ([04](04-compose-internals-and-state.md)). You do not need Room, Gradle or dependency injection; what this chapter uses of them is explained as it comes up.

1. **Start here:** [one overloaded Activity, split step by step](#-beginner-mental-model--60-second-intuition).
2. **Layers:** [Recommended architecture](#googles-recommended-architecture) · [UI state](#ui-state-modelling) · [State holders](#state-holders) · [One-off events](#one-off-events) · [Repository](#the-repository-pattern-at-scale) · [Domain layer](#the-domain-layer-and-use-cases) · [Data mapping](#data-mapping) · [Testing](#testing-architecture) · [Exercises](#exercises)
3. **Modules:** [Why modularize](#why-modularize) · [`api` vs `implementation`](#api-vs-implementation) · [Enforcing direction](#dependency-direction-and-layering-rules) · [Topologies](#module-topologies) · [Navigation between features](#cross-feature-navigation-without-cycles) · [Convention plugins](#convention-plugins-and-build-logic) · [Measuring](#measuring-modularizations-effect) · [Migrating a monolith](#migration-playbook-monolith-to-modules) · [Dynamic features](#dynamic-feature-modules-and-play-feature-delivery)
4. **Judgement:** [MVVM vs MVI](#mvvm-vs-mvi-at-scale) · [Anti-patterns](#architecture-anti-patterns) · [North star](#architecture-north-star)

For looking things up later: [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1, then part 2 up to the exercises, skipping "How it works internally". That is enough to structure a real app in one module, which is where most apps should begin. Read part 3 when builds are slow or several teams share the code, and part 4 when you have to choose between designs.

Checked in December 2026 with the versions in [chapter 00](00-introduction.md#version-baseline-for-this-guide). The build results in this chapter come from small projects built with Gradle 9.9.4 and Kotlin 2.5.0; run the same edits on your own project before relying on them. The companion guide's [architectural patterns chapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md) draws MVC, MVP, MVVM and MVI side by side, if you want that picture. It is not needed here.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The app: one screen that does everything

You are building a reading app. It downloads a list of articles, and each row has a checkbox for "save for later". Here is the whole thing:

```kotlin
@Serializable
data class Article(val id: String, val title: String, val saved: Boolean = false)

class ArticlesActivity : ComponentActivity() {
    private var articles by mutableStateOf(emptyList<Article>())

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        lifecycleScope.launch {
            val json = withContext(Dispatchers.IO) {
                URL("https://example.com/articles.json").readText()
            }
            articles = Json.decodeFromString<List<Article>>(json)
        }

        setContent {
            LazyColumn {
                items(articles, key = { it.id }) { article ->
                    Row {
                        Checkbox(article.saved, onCheckedChange = { checked ->
                            articles = articles.map {
                                if (it.id == article.id) it.copy(saved = checked) else it
                            }
                        })
                        Text(article.title)
                    }
                }
            }
        }
    }
}
```

(`https://example.com/articles.json` stands for your server. `Json.decodeFromString` turns its text answer into Kotlin objects; [chapter 12](12-networking-serialization-images.md) covers that.)

It is about 30 lines, it works, and for a demo it is fine. Splitting it would only be worth the trouble if something went wrong, so let us make things go wrong. Each step below starts from a fault you can see, adds one boundary to fix it, and says what that boundary costs.

### Step 1: a rotation loses the ticks

Tick two articles and rotate the phone. The list goes blank, downloads again, and both ticks are gone.

Rotation destroys the Activity and creates a new one, and `articles` was a field of the old one. So the list has to live in something that outlasts a rotation. That is what a `ViewModel` is for:

```kotlin
class FeedViewModel : ViewModel() {
    private val _articles = MutableStateFlow(emptyList<Article>())
    val articles: StateFlow<List<Article>> = _articles.asStateFlow()

    init {
        viewModelScope.launch {
            val json = withContext(Dispatchers.IO) {
                URL("https://example.com/articles.json").readText()
            }
            _articles.value = Json.decodeFromString<List<Article>>(json)
        }
    }

    fun onSavedChange(id: String, saved: Boolean) {
        _articles.update { list -> list.map { if (it.id == id) it.copy(saved = saved) else it } }
    }
}

class ArticlesActivity : ComponentActivity() {
    private val viewModel: FeedViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            val articles by viewModel.articles.collectAsStateWithLifecycle()
            FeedScreen(articles, onSavedChange = viewModel::onSavedChange)
        }
    }
}
```

`FeedScreen` is the `LazyColumn` from before, moved into a composable that receives the list and a function to call.

Look at the two directions. The list goes **down** from the ViewModel to the screen. The tick goes **up** as a function call. The screen receives a list and a function to call. It cannot change the list itself; only the ViewModel holds the flow that can be written to. This arrangement is called **unidirectional data flow (UDF)**. Its use is practical: when a tick is wrong, there is one function in which it can have gone wrong.

*What you bought:* the ticks survive rotation, and you can preview or test the screen by handing it a list. *What it cost:* one more class. For a screen that keeps no data, such as an "About" page, there is nothing to buy, so leave the ViewModel out.

### Step 2: two screens disagree

Now add a second screen, "Saved", with its own ViewModel written the same way. Tick an article in the feed and open Saved. It is empty. Each ViewModel downloaded its own copy, and the tick exists only in the first.

Two copies of one fact will sooner or later differ. So move the list into one object that both ViewModels use, and let only that object change it:

```kotlin
interface ArticlesRepository {
    val articles: Flow<List<Article>>
    suspend fun refresh()
    suspend fun setSaved(id: String, saved: Boolean)
}

class InMemoryArticlesRepository : ArticlesRepository {
    private val _articles = MutableStateFlow(emptyList<Article>())
    override val articles: Flow<List<Article>> = _articles

    override suspend fun refresh() { /* the download code, moved here */ }
    override suspend fun setSaved(id: String, saved: Boolean) { /* the update code, moved here */ }
}

class FeedViewModel(private val repository: ArticlesRepository) : ViewModel() {
    val articles: StateFlow<List<Article>> = repository.articles
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    init { viewModelScope.launch { repository.refresh() } }

    fun onSavedChange(id: String, saved: Boolean) {
        viewModelScope.launch { repository.setSaved(id, saved) }
    }
}

class SavedViewModel(repository: ArticlesRepository) : ViewModel() {
    val articles: StateFlow<List<Article>> = repository.articles
        .map { all -> all.filter { it.saved } }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}
```

(`stateIn` turns the repository's flow into a `StateFlow` that always has a current value for the screen. [State holders](#state-holders) explains its arguments.)

A class like this is called a **repository**. It is the one place that decides where data comes from and how it changes. The rule that one owner does all the writing for a piece of data is called having a **single source of truth**.

The interface lists what a repository can do without saying how. That lets a test hand over a stand-in, and lets step 3 replace the inside without touching a ViewModel. The ViewModels no longer have an empty constructor, so `by viewModels()` alone cannot create them; it needs a *factory* that passes the repository in.

*What you bought:* the screens agree, the download code exists once, and a ViewModel can be tested without a server. *What it cost:* an interface, a class, and a question: who creates the repository, and how do both ViewModels get the *same* one? [Chapter 10](10-dependency-injection.md) answers it, including the factory.

### Step 3: the ticks vanish overnight

The user ticks an article, takes a phone call, and returns an hour later. Android stopped the app's process in the meantime, so the repository in memory is gone and so are the ticks. In a tunnel it is worse. The download throws an `IOException`, nothing catches it, and the app crashes.

Memory is the wrong home for something the user wants to keep. Put it in a database file on the phone. **Room** is the Android library for that; chapter 11 teaches it, and here you only need three facts. A class marked `@Entity` describes a table. An interface marked `@Dao` holds the queries, and Room writes the code for them. A query that returns a `Flow` runs again by itself whenever a table it reads has changed.

```kotlin
@Entity(tableName = "articles")
internal data class ArticleRow(@PrimaryKey val id: String, val title: String)

@Entity(tableName = "saved")
internal data class SavedRow(@PrimaryKey val articleId: String)

@Dao
internal interface ArticleDao {
    @Query("SELECT id, title, id IN (SELECT articleId FROM saved) AS saved FROM articles")
    fun observeAll(): Flow<List<ArticleWithSaved>>

    @Upsert suspend fun putArticles(rows: List<ArticleRow>)
    @Upsert suspend fun putSaved(row: SavedRow)
    @Query("DELETE FROM saved WHERE articleId = :id") suspend fun deleteSaved(id: String)
}

internal class RoomArticlesRepository(
    private val dao: ArticleDao,
    private val api: ArticlesApi,
) : ArticlesRepository {
    override val articles: Flow<List<Article>> =
        dao.observeAll().map { rows -> rows.map { Article(it.id, it.title, it.saved) } }

    override suspend fun refresh() {
        dao.putArticles(api.download().map { ArticleRow(it.id, it.title) })
    }

    override suspend fun setSaved(id: String, saved: Boolean) {
        if (saved) dao.putSaved(SavedRow(id)) else dao.deleteSaved(id)
    }
}
```

`ArticleWithSaved` is a plain class with the three selected columns, and `ArticlesApi` contains the download. (`internal` means "visible only inside this module"; it matters in step 5.) The saved ids have a table of their own so that a refresh, which rewrites article rows, cannot wipe out a tick.

Follow a tick now. The screen calls the ViewModel, which calls `setSaved`, which writes one row. The write changes the `saved` table, so `observeAll()` runs again, and *both* screens receive the new list. Nobody told them to refresh.

Follow a download too. The server's answer goes into the database and **not** to the screen. The screen always shows what the database holds, so it looks the same with a network, without one, or after the process was stopped. An app that reads this way is called **offline-first**.

One fault is left: `refresh()` still throws when there is no network, and an exception that nobody catches inside `viewModelScope.launch` ends the app. The ViewModel has to expect it:

```kotlin
init {
    viewModelScope.launch {
        try {
            repository.refresh()
        } catch (e: IOException) {
            // No connection. The stored list is still on screen; tell the user it may be old.
        }
    }
}
```

*What you bought:* ticks that survive, and an app that opens in a tunnel. *What it cost:* a table design that you must now change carefully in later versions, and three classes for "article": the server's shape, the table's shape and the one your screens use. For data that nobody minds downloading again, such as a live price, stay with step 2.

You now have the two **layers** that most apps need:

```mermaid
flowchart TD
    subgraph UI["UI layer: what the user sees"]
        S["Screens"]
        VM["ViewModels"]
    end
    subgraph Data["Data layer: what is true"]
        R["ArticlesRepository"]
        DB[("Database")]
        API["Server API"]
    end
    S -- "tick" --> VM
    VM -- "articles" --> S
    VM -- "setSaved" --> R
    R -- "articles" --> VM
    R <--> DB
    R <--> API
```

One rule holds the picture together: the UI layer knows about the data layer, and never the reverse. The repository must not mention a screen. If it does, no other screen can use it and it cannot be tested alone.

### Step 4: a boundary that is not worth having

You may have read that there should be a third layer between the two, made of **use cases**, each a class that performs one action:

```kotlin
class SetSavedUseCase(private val repository: ArticlesRepository) {
    suspend operator fun invoke(id: String, saved: Boolean) = repository.setSaved(id, saved)
}
```

(`operator fun invoke` lets you call the object as if it were a function: `setSaved(id, true)`.)

What fault does this fix? None. It passes the call on. You have one more file to open when tracing a tick, and nothing in return.

Now suppose the rule becomes "a free account may save ten articles", and it applies on the feed, on the article page and in a home-screen widget. Written three times, it will be changed in two. *That* rule deserves a class of its own. The same boundary is worthless in the first case and valuable in the second, and the fault it prevents is what tells them apart. Keep asking for that fault.

### Step 5: folders do not stop anyone

Six people now work on the app. The code is in tidy packages, `ui` and `data`. Under deadline pressure somebody calls the download directly from a composable. It compiles, the review misses it, and that screen shows ticks that no other screen has.

A package is only a folder, and Kotlin lets any file in a module use any public or `internal` declaration in it. A **module** is different. It is a part of the project with its own `build.gradle.kts`, compiled on its own, which can see only the modules it lists. **Gradle** is the tool that builds the app from them. Split the project like this:

```text
:core:data        ArticlesRepository, the Room version of it, the database, the download code
:feature:feed     FeedViewModel, FeedScreen
:feature:saved    SavedViewModel, SavedScreen
:app              the Activity; creates the repository and shows the features
```

```kotlin
// feature/feed/build.gradle.kts
dependencies {
    implementation(project(":core:data"))     // "this module may use :core:data"
}
```

`RoomArticlesRepository` is `internal`, so `:app` cannot create it directly. `:core:data` offers one public function for that:

```kotlin
fun createArticlesRepository(context: Context): ArticlesRepository {
    val db = Room.databaseBuilder<ArticleDatabase>(context.applicationContext, "articles.db")
        .setDriver(BundledSQLiteDriver())     // the SQLite engine to use; Room 3 requires this line
        .build()
    return RoomArticlesRepository(db.articles(), ArticlesApi())
}
```

If the feed module now tries to use the database or the server's class, the build stops:

```text
Unresolved reference 'room'.
Cannot access 'data class ArticleDto : Any': it is internal in file.
```

The first message appears because the feed module never listed Room. The second appears because `ArticleDto` is `internal` to `:core:data`. The rule no longer depends on anyone remembering it.

Modules also change what is compiled. After a small edit Gradle recompiles only the modules that could be affected. In this four-module project:

| Edit | Modules that compile again |
|---|---|
| Text in `FeedScreen` | `:feature:feed` |
| The body of a function in `RoomArticlesRepository` | `:core:data` |
| A new parameter on a public repository function | all four |

The second row is the interesting one. The features use the repository, yet they were not recompiled, because nothing they can see had changed. [Why modularize](#why-modularize) explains how Gradle knows that, and where it surprises people.

*What you bought:* a boundary the compiler enforces, smaller rebuilds, and folders that one team can own. *What it cost:* four build files instead of one, a slower *first* build, and more steps for every change that crosses modules. Two people with an app that builds in twenty seconds should not pay that.

### Step 6: features that need each other

The Saved screen should open an article in the feed's reader, and the feed should link to Saved. List each module in the other's build file and Gradle refuses:

```text
Circular dependency between the following tasks:
:feature:feed:compileDebugKotlin
+--- :feature:saved:compileDebugKotlin
     \--- :feature:feed:compileDebugKotlin (*)
```

(Shortened; the real message lists a few more tasks.) To compile either module, Gradle would need the other one first.

Neither feature needs the other's *screen*. It needs a way to say "open article 42". So put that small promise, for instance `data class ArticleKey(val id: String)`, in a module both can see, and let `:app` connect it to the real screen. With two features, a single shared module of such keys is enough. Giving every feature its own second module for its keys is worth it with dozens of features and several teams, and is clutter before that. [Navigation between features](#cross-feature-navigation-without-cycles) compares the choices.

### What each boundary buys

| Boundary | The fault that asks for it | Leave it out when |
|---|---|---|
| ViewModel | State lost on rotation; a screen you cannot test | The screen keeps no state |
| Repository | Two screens disagree; download code copied | One screen sends one request and forgets it |
| Database as the source of truth | Data lost with the process; nothing to show offline | Losing it costs the user nothing |
| Use case | One rule needed in several places | It would only pass a call on |
| Module | Slow rebuilds; rules broken by accident; several teams | A small team and quick builds |
| Contract module for navigation | Features need each other | Features never link |

If you remember one thing, make it the middle column. A boundary is an answer to a fault. Where the fault is missing, the boundary is only extra files.

---

## Google's recommended architecture

The walk through one app gave you the shape. The next sections take each part in turn, beginning with the rules for the whole.

### 1 · In one line
✅ A UI layer that shows state, a data layer that owns the facts, and between them, only when you need it, a domain layer for shared rules. State flows down, events flow up, and each piece of data has one owner.

### 2 · The problem it solves
The opening of this chapter arrived at two layers by fixing faults. This section looks at the most expensive of those faults more closely, because it is the one developers do not see on their own phones.

A user fills in a six-field checkout form. The values are fields of `CheckoutActivity`. Then:

1. The phone rings, and the app goes to the background.
2. Android needs memory and stops the process. It does **not** call `onDestroy()`; there is no last call at all.
3. The user comes back from Recents. Android creates a new process and a new `CheckoutActivity`, and hands it the small `Bundle` saved earlier by `onSaveInstanceState()`.
4. The developer had saved only a scroll position. The form is empty.

Putting the whole order in the `Bundle` is not the answer. It travels to the system through Binder, whose buffer is about 1 MB for the entire process, so a cart full of items or an image can crash the app. A bundle can hold the *id* of a draft. The draft itself has to be on disk.

The system creates and destroys Activities, Fragments, Services and the composables inside them on its own schedule: on rotation, when a window is resized, and when `targetSdk 36` ignores your orientation lock on large screens. The recommended architecture starts from that. Treat the screen as disposable, and keep the facts somewhere it can read them again.

### 3 · Example

```kotlin
// 🔴 Wrong: the state belongs to an object that the system may destroy.
class CheckoutActivity : ComponentActivity() {
    private var cart: Cart? = null          // gone after process death
    private var promoCode: String? = null   // gone after process death

    fun onApplyPromo(code: String) {
        promoCode = code
        cart = cart?.withPromo(code)        // recomputed on the main thread
        render()
    }
}
```

```kotlin
// 🟢 Right: the screen draws, the ViewModel outlives a rotation, the data layer saves.
// @HiltViewModel and @Inject say "someone else passes these in"; chapter 10 explains them.
@HiltViewModel
class CheckoutViewModel @Inject constructor(
    private val cartRepository: CartRepository,   // owns the cart; writes to Room
    savedState: SavedStateHandle,                 // a small map the system keeps for you
) : ViewModel() {

    private val cartId: CartId = CartId(checkNotNull(savedState["cartId"]))

    val uiState: StateFlow<CheckoutUiState> =
        cartRepository.observeCart(cartId)                  // cold Flow from Room
            .map(CheckoutUiState::from)                     // mapping happens upstream of the frame
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5_000),
                initialValue = CheckoutUiState.Loading,
            )

    // Event travels up; state comes back down. Nothing returns a value to the caller.
    fun onApplyPromo(code: PromoCode) = viewModelScope.launch {
        cartRepository.applyPromo(cartId, code)             // writes to SSoT; Flow re-emits
    }
}
```

Test it in your head. The process is stopped after the user applied a promo code. On return, `SavedStateHandle` still has `cartId`, because the system kept that small value. `observeCart(cartId)` reads the cart from Room, and the promo code is in it, because `applyPromo` wrote it there. The old ViewModel is gone and nothing depended on it.

`WhileSubscribed(5_000)` keeps the query running for five seconds after the last screen stops watching. [State holders](#state-holders) explains why.

### 4 · Why it was designed this way
Each rule answers one property of the platform.

**There is no goodbye.** Since no callback is promised before a process dies, safety cannot come from a clean-up function. It has to come from *where the data already is*. So the data layer owns saving, and the UI may vanish at any time.

**One thread draws.** Work done while drawing delays the frame. So the layers above prepare a finished, read-only object, usually called `UiState`, and the screen only reads its fields.

**Two writers eventually disagree.** So each piece of data has one owner.

Unidirectional data flow follows from the first two. If only the owner can change the state, you can answer both "what must I save?" and "what will be redrawn?" by reading one class.

> 🟠 Google calls these recommendations, not requirements, and gives each a priority. A data layer, a UI layer, repositories and unidirectional flow are "strongly recommended"; it suggests a repository even when there is only one data source. A domain layer is "recommended in big apps". The number of modules and the names are yours to choose. (Checked December 2026.)

### 5 · 🏗️ How it works internally
Walk one datum end-to-end — a bookmark toggle in an offline-first news app:

1. **Composable** calls `onBookmarkClick(id)`. It captures nothing but the id; it holds no repository reference.
2. **ViewModel** launches on `viewModelScope`, a `CoroutineScope` cancelled in `onCleared()`. The scope's lifetime is the `ViewModelStoreOwner`, which survives configuration change because `ViewModelStore` is retained by `ComponentActivity` across recreation (handed over by a mechanism described in chapter 07) — but **not** across process death.
3. **Repository** performs the local write inside a Room `@Transaction`. This is the SSoT write.
4. Room keeps a component called `InvalidationTracker`, which notes the tables that a transaction changed once it commits.
5. Every query `Flow` that reads one of those tables runs again and emits. This is why the UI updates without anyone telling it to.
6. Repository maps entities → domain models. One allocation per row, before the screen sees them, **not** during composition. This runs in the collector's coroutine, so for a ViewModel that is the main thread, unless you add `flowOn(Dispatchers.Default)` for a long list.
7. ViewModel's `stateIn` publishes the new immutable `UiState` into a `StateFlow`, which keeps only the newest value (it *conflates*) and ignores a value equal to the current one.
8. `collectAsStateWithLifecycle` writes into a Compose `MutableState`, so the composables that read it run again.

The unidirectional claim is now checkable: there is no path from step 8 back to step 3 except through step 1.

### 6 · ⚠️ Caveats & gotchas
- **`ViewModel` is not persistence.** It survives configuration change only. `onCleared()` is *not* called on process death, so it cannot be your only cleanup point. Verify with `adb shell am kill <package>`, never with rotation alone.
- **A domain layer is optional.** Adding it because a diagram had one produces a file per repository method and no behaviour.
- **`SavedStateHandle` writes go through the same `Bundle` → Binder path.** Storing a large list there converts a data-loss bug into a `TransactionTooLargeException` crash.
- **Two-way binding breaks the one-way rule quietly.** A `TextField` that writes straight into a repository-backed value does it, and so does `android:text="@={vm.name}"` in an older XML layout that uses Data Binding. The compiler does not object.
- **"Immutable state" means the object graph, not the reference.** `data class UiState(val items: MutableList<Item>)` is a `val` holding a mutable object; Compose is not told when the list changes, so the screen does not.

### 7 · 🧠 Misconceptions
- **"Google's architecture requires Clean Architecture."** It does not. It requires a dependency *direction* (UI → domain → data) and layer responsibilities. Clean Architecture is a stricter scheme, with its own names for the rings around the business rules.
- **"UDF requires MVI."** No — UDF is the constraint; MVI is one enforcement mechanism. A `StateFlow`-based ViewModel with a single `_state.update { }` mutation point is fully UDF.
- **"SSoT means one database for the whole app."** It means one owner per datum. Search query in `SavedStateHandle`, session in DataStore, articles in Room, and in-flight scroll offset in `rememberLazyListState` are four correct sources of truth coexisting.
- **"The ViewModel is the source of truth."** The ViewModel is a *cache of derived state* scoped to a screen. If it is the only place a value exists, that value dies with the process.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Correctness | State survives process kill by construction | Requires a real persistence layer even for small features |
| Frame time | Render path reads pre-computed fields; zero mapping in composition | One extra allocation per row per emission at the mapping boundary |
| Memory | Bounded scopes; no ambient statics | `stateIn` retains the latest snapshot per screen for the ViewModel's lifetime |
| Build time | Layer split enables module split, which enables parallel compilation | Nothing, until you modularize — layering alone costs no build time |
| Testability | Constructor-injected deps are trivially fakeable | Only true if deps are *constructor* params, not service-locator lookups |
| Team scale | Ownership follows layer/module boundaries | Cross-layer features need coordination on the contract |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Any app that ships to Play and can be backgrounded | A single-screen internal tool with no durable state | One Composable + `rememberSaveable` |
| Data is read on more than one screen | One-shot form that posts and finishes | `suspend fun` called from a ViewModel, no repository |
| Offline reads or sync are product requirements | Strictly online, fail-fast kiosk app | Network call in a state holder, error state in UI |
| More than one engineer owns the feature | Prototype whose boundaries change weekly | Single package, refactor later |

### 10 · 🔍 How to observe it
- **Process death:** `adb shell am kill <package>` while the app is backgrounded, then reopen it from Recents. Rotation tests a different path.
- **Provoke it while you work:** Developer options → *Background process limit* → *No background processes* makes Android stop your app soon after you leave it. *Don't keep activities* is a different test: it destroys the Activity and keeps the process, so your ViewModels go and your singletons stay. Turn both off afterwards.
- **See the invalidation path:** log in `Flow.onEach` inside the repository, and after the write. The new list should arrive *after* the write transaction commits, not before. In Room 2.x, `RoomDatabase.Builder.setQueryCallback(...)` also logs each query.
- **Confirm nothing maps during composition:** Compose Layout Inspector's recomposition counts, or a `Trace.beginSection("map")` around the mapper; it must never appear inside a recomposition in a Perfetto trace, the recording tool from [chapter 14](14-performance-and-memory.md).

### 11 · 📚 References
- Guide to app architecture: <https://developer.android.com/topic/architecture>
- Architecture recommendations (with priority tiers): <https://developer.android.com/topic/architecture/recommendations>
- UI layer: <https://developer.android.com/topic/architecture/ui-layer>
- Data layer: <https://developer.android.com/topic/architecture/data-layer>
- Now in Android sample: <https://github.com/android/nowinandroid>

---

## UI state modelling

### 1 · In one line
🟠 The type you choose for a screen's state decides which nonsense states can exist. Pick it by asking which one you want the compiler to forbid.

### 2 · The problem it solves
A search screen needs a spinner, a list and an error message, so you write:

```kotlin
data class SearchUiState(
    val isLoading: Boolean,
    val results: List<Article>,
    val error: String?,
)
```

Look only at whether each field is "on" or "off". That gives 2 × 2 × 2 = 8 combinations. The designer drew four: loading, results, nothing found, failed. The other four are bugs waiting for a day with a bad network. With `isLoading = true` and an `error`, the spinner turns on top of an error message. With everything off, the screen is blank and says nothing. Nobody tests those states, because nobody named them.

A second fault appears when the user pulls to refresh. If "loading" *replaces* the list, the article he was reading disappears and comes back a second later.

Both are faults in the type, before any logic runs.

### 3 · Example — the same search screen, three ways

```kotlin
// Option A — one immutable data class. Orthogonal fields, atomic snapshot.
data class SearchUiState(
    val query: String = "",
    val results: List<ArticleUiModel> = emptyList(),
    val firstLoad: FirstLoad = FirstLoad.InProgress,   // sum type for the phase
    val refresh: Refresh = Refresh.Idle,               // sum type for the overlay
) {
    enum class FirstLoad { InProgress, Done, Failed }
    sealed interface Refresh {
        data object Idle : Refresh
        data object Running : Refresh
        data class Failed(val reason: String) : Refresh
    }
}
```
**Prevents:** stale content vanishing on refresh — `results` is independent of `refresh`, so the list stays rendered while `Refresh.Running` drives a small indicator.
**Still allows:** `firstLoad = Failed` together with a non-empty `results`, which is nonsense. The fields are independent of each other (*orthogonal*), so any mix can be built.

```kotlin
// Option B — sealed hierarchy. Mutually exclusive phases.
sealed interface SearchUiState {
    val query: String

    data class FirstLoading(override val query: String) : SearchUiState
    data class Empty(override val query: String) : SearchUiState
    data class Failed(override val query: String, val reason: String) : SearchUiState
    data class Content(
        override val query: String,
        val results: List<ArticleUiModel>,
        val refresh: Refresh,                   // refreshing only makes sense inside Content
    ) : SearchUiState

    sealed interface Refresh { /* Idle, Running, Failed(reason), as in option A */ }
}
```
**Prevents:** impossible states — you cannot construct "first-load failed **and** has results", and `refresh` literally does not exist outside `Content`.
**Still allows:** variant explosion. Add "offline" and "permission denied", and six variants repeat the same `query`; for shared values such as the query, a `data class` around the sealed part repeats less.

```kotlin
// Option C — multiple flows. Independent widgets only.
class SearchViewModel(...) : ViewModel() {
    val query: StateFlow<String> = ...
    val results: StateFlow<List<ArticleUiModel>> = ...
    val filters: StateFlow<FilterUiState> = ...
}
```
**Prevents:** re-emitting a large state object when only a filter chip changed — each collector recomposes only for its own flow.
**Still allows — and this is the bug that ships:** a frame where `query = "kotlin"` has already updated but `results` still holds the previous query's rows. The user sees results attributed to the wrong query. If the screen has *any* invariant tying two flows together, Option C is wrong.

| Failure | Option A (data class) | Option B (sealed) | Option C (multiple flows) |
|---|---|---|---|
| Partial state (`loading` + `error` together) | Possible unless phases are sum types | **Impossible** | Possible |
| Impossible state (`Failed` with results) | Possible | **Impossible** | Possible |
| Stale data vanishes during refresh | **Prevented** (refresh is a separate field) | Prevented only if `refresh` lives inside `Content` | Prevented |
| Mismatched snapshot across widgets | **Prevented** (one object) | **Prevented** | **Not prevented** |
| Adding a phase forces every render site to update | Only where a `when` covers the phase type without `else` | **Yes** (exhaustive `when`) | No |

> 🟢 **The practical answer for most screens:** Option A *with sum types for the phases* — a `data class` at the top so content survives refresh, sealed types for anything mutually exclusive. It keeps the list on screen during a refresh and allows far fewer nonsense states than three booleans. It does not forbid all of them: `firstLoad = Failed` with a full list can still be built. If that worries you, put the list *inside* the "loaded" phase, as option B does.

### 4 · Why it was designed this way
Kotlin offers two ways to combine things, and they count differently.

A `data class` holds this **and** that **and** that, so the number of possible states is the *product* of its fields. (Type theory calls it a product type.) A new field is cheap to add, and each yes-or-no field doubles the number of combinations.

A `sealed interface` is this **or** that **or** that, so the number of states is the *sum* of its variants (a sum type). A combination you did not list cannot be built. And since `when` over a sealed type has to cover every variant, adding one gives a compile error at each place that draws the screen, until you decide what it looks like there.

A third point concerns timing. Two separate `StateFlow`s can be read in the same frame when only one of them has been updated. The screen then shows a filter that does not match its results. One object cannot be half updated.

### 5 · 🏗️ How it works internally
`StateFlow` conflates and **deduplicates by `equals`**. This is why the container shape matters mechanically, not just aesthetically:

- One `data class`: any changed field makes a new instance that is not `equals` to the old, so there is one emission, and every composable that reads the state object runs again. Composables below it whose own parameters did not change can still be skipped. A `List` parameter deserves care: the Compose compiler treats `kotlin.collections.List` as **unstable**, because the object behind it might be mutable. With strong skipping, on by default since Kotlin 2.0.20, an unstable parameter is compared by identity (`===`), so passing the *same* list object still skips, while an equal new list does not. `ImmutableList` from kotlinx-collections-immutable is compared by `equals`. Reach for it when a profiler shows a problem.

- Multiple flows: each has its own conflation, so **you never have one consistent picture of the screen**. `combine` gives you one, at the price of a new object for each upstream emission; and when two sources change together it can still emit once in between.
- Sealed hierarchy: switching variant changes the runtime class, so `equals` differs; within a variant, normal `data class` rules apply.

### 6 · ⚠️ Caveats & gotchas
- **`Result<T>` is almost always wrong for long-lived UI state.** It has exactly two cases and no room for "stale content + retry-able error", "partial page failure", or "offline but showing cache". Use a domain-specific sealed type.
- **A nullable error next to a non-null list is a trap.** `data class(val items: List<X>, val error: String?)` permits "loaded successfully, also here is an error".
- **Sealed hierarchies leak into tests as `as` casts.** `(state as Content).results` in a hundred tests means one variant rename breaks them all; expose `state.contentOrNull()` helpers.
- **`data object` (Kotlin 1.9+) not `object`** for state singletons — `object` prints `SearchUiState$Loading@4f2b` in assertion failures and logs; `data object` prints `Loading`.
- **Compose stability across modules:** a class compiled in a module without the Compose compiler plugin is treated as unstable, so it too is compared by identity. Keep UI models in a module that applies the plugin, or list the class in a stability configuration file ([chapter 04](04-compose-internals-and-state.md)).

### 7 · 🧠 Misconceptions
- **"Sealed states are over-engineering for a simple screen."** The cost is ~6 lines. The benefit is that adding a state next quarter produces compile errors at every render site instead of an untested `else`.
- **"The `UiState` should mirror the layout."** It should mirror the **state machine**. Layout is a rendering concern; if the layout changes, the state class should not.
- **"One `UiState` per screen means one giant class."** Nest. `data class ProfileUiState(val header: HeaderUiState, val posts: PostsUiState)` is one atomic snapshot with independent sub-states, and Compose skipping works per sub-object.
- **"`StateFlow` deduplication means I get free performance."** It deduplicates by `equals`. A state holding a `List` compares element-by-element on every emission — trivial for 20 rows; for 5,000, measure it.

### 8 · ✅❌ Pros & cons

| Dimension | `data class` | Sealed hierarchy | Multiple flows |
|---|---|---|---|
| Illegal states | Product space grows exponentially | Sum space; illegal states unrepresentable | Worst — no shared invariant at all |
| Atomic frame | ✅ guaranteed | ✅ guaranteed | ❌ requires `combine` |
| Adding a case | Silent; no compile pressure | ✅ Compile error at every `when` | Silent |
| Recomposition cost | One emission invalidates all readers (mitigated by strong skipping) | Same | ✅ Finest-grained |
| Boilerplate | `copy()` per update | Variant classes + shared field duplication | Least per-flow, most wiring |
| Test surface | One object to assert | Casts or helpers needed | N assertions, N timing races |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Fields are orthogonal (filters, tab, refresh) → `data class` | Phases are mutually exclusive | Sealed hierarchy |
| Phases are mutually exclusive (loading/empty/error/content) → sealed | Fields are mostly independent | `data class` with nested sum types |
| Panels are genuinely independent and perf-sensitive → multiple flows | Any cross-widget invariant exists | One state object, or `combine` |
| The screen has one async source | Five sources with different cadences | Nested sub-states inside one snapshot |

### 10 · 🔍 How to observe it
- **Count the illegal states:** multiply the cardinalities of every field. If the product exceeds the number of states your designer drew, the excess is your untested surface.
- **Log every transition:** `uiState.onEach { Log.d("state", it::class.simpleName + " " + it) }.launchIn(viewModelScope)` — a state machine that emits `Loading` after `Content` on every refresh is the "content vanishes" bug, visible in one log.
- **Screenshot-test each named state** (Paparazzi/Roborazzi are community projects, not official) — a state you cannot render in isolation is a state you cannot reason about.
- **Compose Layout Inspector recomposition counts** show whether one big state object is actually costing you anything before you split it into flows.

### 11 · 📚 References
- UI state and state production: <https://developer.android.com/topic/architecture/ui-layer/state-production>
- UI layer overview: <https://developer.android.com/topic/architecture/ui-layer>
- Kotlin sealed classes and interfaces: <https://kotlinlang.org/docs/sealed-classes.html>
- Cross-link: [04 · Compose Internals & State](04-compose-internals-and-state.md) for stability and skipping

---

## State holders

### 1 · In one line
✅ Keep each value in the place with the shortest life that is still long enough: `remember` for a passing detail of the UI, a small class of your own for UI behaviour you reuse, a `ViewModel` for what the whole screen depends on.

### 2 · The problem it solves
There are two ways to get this wrong, and they are opposites.

**Too short.** The user filters a list to "Unread", opens an article and presses Back. The filter is gone, because it lived in `remember`, and the list left the screen while the article was open.

**Too long.** To be safe, somebody puts everything in the ViewModel: the filter, whether a menu is open, which row is highlighted. After a year it has a hundred fields. A menu left open last time is open again on return.

A **state holder** is whatever object owns a value and the code that changes it. The question for each value is when it should die. A menu's open flag should die with the menu. A filter should outlive a visit to another screen. A draft should outlive the process.

(Before `ViewModel` arrived in 2017, surviving a rotation meant `onRetainNonConfigurationInstance()`, or an invisible `Fragment` with `setRetainInstance(true)`. Both made it easy to keep a reference to the dead Activity, which then could not be freed.)

### 3 · Example

```kotlin
// 🔴 Wrong: three values, each with the wrong lifetime.
@Composable
fun FeedScreen(repository: FeedRepository) {
    // 1. observeFeed() returns a NEW Flow each time this function runs, so collection
    //    restarts on every recomposition. And collectAsState keeps collecting while
    //    the app is in the background.
    val items by repository.observeFeed().collectAsState(emptyList())

    // 2. Business state in `remember`: lost when the destination leaves the back stack.
    var appliedFilter by remember { mutableStateOf(Filter.None) }

    // 3. A ViewModel-worthy operation launched from the composition scope.
    val scope = rememberCoroutineScope()
    Button(onClick = { scope.launch { repository.refresh() } }) { Text("Refresh") }
}
```

```kotlin
// 🟢 Right — three lifetimes, each explicit.

// (a) Screen-scoped business state → ViewModel.
@HiltViewModel
class FeedViewModel @Inject constructor(
    private val repository: FeedRepository,
    private val savedState: SavedStateHandle,
) : ViewModel() {

    private val filter = savedState.getStateFlow(KEY_FILTER, Filter.None)   // survives process death

    val uiState: StateFlow<FeedUiState> =
        filter.flatMapLatest(repository::observeFeed)
            .map<List<Article>, FeedUiState>(FeedUiState::Content)  // name the general type,
            .onStart { emit(FeedUiState.Loading) }                  // or this line will not compile
            .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), FeedUiState.Loading)

    fun onFilterChange(next: Filter) { savedState[KEY_FILTER] = next }
    fun onRefresh() = viewModelScope.launch { repository.refresh() }   // real code: catch IOException

    private companion object { const val KEY_FILTER = "filter" }
}

// (b) UI behaviour you want to reuse → a plain class, remembered.
@Stable
class FeedListState(private val listState: LazyListState) {
    val showScrollToTop: Boolean get() = listState.firstVisibleItemIndex > 5
    suspend fun scrollToTop() = listState.animateScrollToItem(0)
}

@Composable
fun rememberFeedListState(listState: LazyListState = rememberLazyListState()) =
    remember(listState) { FeedListState(listState) }

// (c) Trivial, screen-local, disposable → plain remember.
@Composable
fun FeedScreen(viewModel: FeedViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()   // NOT collectAsState
    var menuExpanded by remember { mutableStateOf(false) }
    // …
}
```

(`Filter` is an `enum`, which a `Bundle` can hold.)

**The decision rule:** does this value need to be correct after the Composable leaves composition? If no → `remember`. If yes, but it is pure UI logic → keep the plain holder in an owner that stays, or save its small state with `rememberSaveable` and a `Saver`. If it involves business rules, coroutines outliving the composition, or must be restored after process death → `ViewModel` (+ `SavedStateHandle`).

### 4 · Why it was designed this way
A `ViewModel` does not watch the lifecycle itself. It sits in a container called a `ViewModelStore`, and whoever *owns* the container decides when it is emptied. Such an owner is a `ViewModelStoreOwner`:

- `ComponentActivity` retains its `ViewModelStore` across configuration change via the non-configuration-instance mechanism, then clears it in `onDestroy()` only when `isChangingConfigurations` is false.
- An entry on the navigation back stack can be an owner too: `NavBackStackEntry` in Navigation 2, and in Navigation 3 the entry, once you add the ViewModel decorator from chapter 07. A ViewModel scoped to it dies when that destination is popped.
- Since Lifecycle 2.11, `rememberViewModelStoreOwner()` can give one part of a screen, such as a pager page, a store of its own.

This is why `viewModelScope` cancellation is precise: it is tied to store clearing, not to `onStop`.

### 5 · 🏗️ How it works internally — `stateIn(WhileSubscribed(5_000))`
This one line turns up in nearly every ViewModel, so it is worth knowing what each part prevents.

A repository's `Flow` is usually **cold**: each collector starts the query afresh. `stateIn` runs it once and shares the newest value with everybody. The remaining question is when to stop. That is the job of the `SharingStarted` argument, and there are three policies:

- `Lazily` starts with the first collector and never stops, so the query keeps running while the app is in the background.
- `WhileSubscribed(0)` stops the moment nobody is collecting.
- `WhileSubscribed(5_000)` waits five seconds before it stops.

To see why the wait matters, follow a rotation. `collectAsStateWithLifecycle` collects only while the screen is at least *started*:

```text
old Activity stops      collectors 1 → 0
   … destroyed, created again, first composition …
new Activity starts     collectors 0 → 1
```

With no wait, the query is cancelled and started again in that gap. For Room that is a wasted query; for a flow that calls the network it is another request on every rotation. With five seconds, the gap passes unnoticed. If the user really leaves, the work stops soon after.

**Why five seconds?** 🟠 It is a convention and not a calculated number. It has to be longer than the slowest likely recreation of the screen (tens of milliseconds on a fast phone, hundreds or more on a slow one) and short enough not to waste battery. Google's recommendations and the Now in Android sample use `5_000`. For GPS or the camera you may want 0. For a query that is expensive to start, you may want more.

Inside, `SharingStarted` is an interface whose implementations turn the number of collectors into commands (`START`, `STOP`, `STOP_AND_RESET_REPLAY_CACHE`). It is an example of the Strategy pattern: one interface, several interchangeable policies.

There is a second argument, `replayExpirationMillis`: how long the last value is kept after the upstream has stopped. By default it is kept for ever, so a returning user sees the old list at once. With a finite time, the flow goes back to its `initialValue`.

### 6 · ⚠️ Caveats & gotchas
- **`collectAsState()` does not stop at `ON_STOP`.** It collects for as long as the Composable is in composition, so a backgrounded screen keeps its upstream alive. Use `collectAsStateWithLifecycle()` (`androidx.lifecycle:lifecycle-runtime-compose`) — otherwise `WhileSubscribed` never fires and the whole pattern is inert.
- **`SharingStarted.Eagerly` starts the upstream at ViewModel construction**, before anything is on screen, and never stops it. It is correct only for an upstream you deliberately want warm (e.g. a connectivity monitor in an app-scoped object).
- **`onCleared()` is not called on process death.** Anything requiring explicit release (a `MediaPlayer`, a native handle) also needs a lifecycle observer or an OS-level release path.
- **Do not cancel or replace `viewModelScope` yourself.** It is cancelled when the ViewModel is cleared. If a test needs control over it, use `Dispatchers.setMain`, or pass a scope to the `ViewModel(viewModelScope)` constructor that Lifecycle has had since 2.8. For background work, pass in a `CoroutineDispatcher`.
- **`SavedStateHandle` is `Bundle`-backed.** It goes through Binder on save. Keep it to IDs, query strings, enum ordinals, scroll indices — never a cart, never a bitmap, never a decoded list.
- **A ViewModel scoped to `NavBackStackEntry` is a different instance per destination.** Sharing state between two destinations by "just using `hiltViewModel()`" silently gives you two ViewModels. Share through the repository, or choose a common owner on purpose.

### 7 · 🧠 Misconceptions
- **"ViewModel survives process death."** It does not. It survives *configuration change*. This single misconception is responsible for most "our users lose their draft" bugs.
- **"Every screen needs a ViewModel."** A static settings screen rendering a `DataStore` flow with no business logic can collect through a plain state holder; the ViewModel adds a `ViewModelStore` entry and a DI binding for nothing. 
- **"`stateIn` makes the flow hot forever."** It makes it hot *while the sharing strategy says so*. `WhileSubscribed` is precisely the mechanism that keeps it from being forever.
- **"Plain state holders are for small apps."** Google's own guidance names them as a first-class category: a state holder is any class that owns UI-logic state; `ViewModel` is the subtype that also has a business-logic lifetime.

### 8 · ✅❌ Pros & cons

| Dimension | `remember` | Plain state holder | `ViewModel` |
|---|---|---|---|
| Lifetime | Composition | Composition (or hoisted) | `ViewModelStoreOwner` |
| Survives config change | Only with `rememberSaveable` | Only with a `Saver`, or hoisted | ✅ |
| Survives process death | `rememberSaveable` (small values) | Only with a `Saver` | Only via `SavedStateHandle` |
| Coroutine scope | `rememberCoroutineScope()` (dies with composition) | Caller-provided | `viewModelScope` |
| Memory | Slot-table entry | One object | `ViewModelStore` entry + retained flows |
| Testable without Compose | ❌ needs `createComposeRule` | ✅ plain JVM test | ✅ plain JVM test |
| DI-injectable | ❌ | Constructor, manually | ✅ via Hilt |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| `ViewModel` — state outlives the call site, needs DI, needs `SavedStateHandle` | A dropdown's expanded flag | `remember { mutableStateOf(false) }` |
| Plain holder — reusable UI logic across screens (scroll-to-top, form validation display) | Logic that touches repositories | `ViewModel` |
| `remember` — visual, disposable, screen-local | Anything a user would be annoyed to lose | `rememberSaveable` or `SavedStateHandle` |
| `rememberSaveable` — small value that must survive rotation but not sync | Large values, or objects a `Bundle` cannot hold | Persist in the data layer |

### 10 · 🔍 How to observe it
- **Prove `WhileSubscribed` works:** add `.onStart { Log.d("flow", "upstream START") }.onCompletion { Log.d("flow", "upstream STOP") }` above `stateIn`, then rotate. You should see **no** START/STOP pair. Background the app for >5 s and you should see STOP.
- **Prove the ViewModel is retained:** log in `init {}` and `onCleared()`. Rotate → neither fires. Press back → `onCleared()` fires. `adb shell am kill` → neither fires (that is the point).
- **Find leaked scopes:** LeakCanary flags a retained `ViewModel` whose `viewModelScope` is still running; a coroutine that outlives `onCleared` means you launched on the wrong scope.
- **Inspect the store:** `adb shell dumpsys activity <package>` shows the Activity/Fragment tree; combined with the `init`/`onCleared` logs it tells you which owner your ViewModel is actually scoped to.

### 11 · 📚 References
- State holders and UI state: <https://developer.android.com/topic/architecture/ui-layer/stateholders>
- ViewModel overview: <https://developer.android.com/topic/libraries/architecture/viewmodel>
- Saved state module for ViewModel: <https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate>
- StateFlow and SharedFlow: <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>
- Cross-link: [03 · Coroutines & Flow](03-coroutines-and-flow.md) for `SharingStarted`, `shareIn`/`stateIn` internals · [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md)

---

## One-off events

### 1 · In one line
🟠 Some things should happen once: show a message, open a screen. Android gives you no way to deliver such an event that is never lost and never repeated, so decide first which of the two your user can bear.

### 2 · The problem it solves
The user pays. The ViewModel should now open the receipt screen, once.

Try it as state: `UiState(openReceipt = true)`. The receipt opens. The user presses Back, the old screen reads the same `true`, and the receipt opens again.

Try it as a message sent to whoever is listening. The user rotates the phone while the payment is being processed. For a moment the old screen has stopped listening and the new one has not started. The message goes out in that moment and nobody hears it. The money is gone and the receipt never appears.

So the first version **repeats** and the second **loses**. Every technique in this section chooses between those faults, or pays extra to avoid both.

Older code shows earlier attempts. `SingleLiveEvent`, a widely copied class from Google's 2017 samples, delivered to one observer only and broke with two. An `Event<T>` wrapper with a `hasBeenHandled` flag replaced it, and that is the acknowledged state shown below as (C).

### 3 · Example — all three, on the same screen

```kotlin
sealed interface CheckoutEffect {
    data class Snackbar(val message: String) : CheckoutEffect
    data class NavigateToReceipt(val orderId: OrderId) : CheckoutEffect
}

// (A) Channel: a queue for one screen. Waits for the next collector.
private val _effects = Channel<CheckoutEffect>(Channel.BUFFERED)
val effects: Flow<CheckoutEffect> = _effects.receiveAsFlow()
fun onPaid(orderId: OrderId) = viewModelScope.launch {
    _effects.send(CheckoutEffect.NavigateToReceipt(orderId))   // suspends if 64 unread
}

// (B) SharedFlow: a broadcast. Nobody listening means nobody hears it.
private val _effects = MutableSharedFlow<CheckoutEffect>(replay = 0, extraBufferCapacity = 1)
val effects: SharedFlow<CheckoutEffect> = _effects.asSharedFlow()
fun onPaid(orderId: OrderId) {
    val accepted = _effects.tryEmit(CheckoutEffect.NavigateToReceipt(orderId))
    // accepted == false: a slow collector had no room.
    // accepted == true:  NOT proof of delivery. With no collector it is true, and the event is gone.
}

// (C) Part of the state, until the screen says it is done.
data class CheckoutUiState(
    val order: OrderUiModel? = null,
    val pendingEffect: PendingEffect? = null,
)
data class PendingEffect(val id: Long, val effect: CheckoutEffect)

fun onPaid(orderId: OrderId) {
    val event = PendingEffect(nextId(), CheckoutEffect.NavigateToReceipt(orderId))
    _state.update { it.copy(pendingEffect = event) }      // id made outside: this block may run twice
}
fun onEffectHandled(id: Long) = _state.update {
    if (it.pendingEffect?.id == id) it.copy(pendingEffect = null) else it
}
```

Collecting (A) or (B) correctly on the UI side:

```kotlin
@Composable
fun CheckoutRoute(viewModel: CheckoutViewModel = hiltViewModel(), navigate: (OrderId) -> Unit) {
    val lifecycleOwner = LocalLifecycleOwner.current
    LaunchedEffect(viewModel, lifecycleOwner) {              // keys are stable objects, not `true`
        lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.effects.collect { effect ->
                when (effect) {
                    is CheckoutEffect.NavigateToReceipt -> navigate(effect.orderId)
                    is CheckoutEffect.Snackbar -> snackbarHostState.showSnackbar(effect.message)
                }
            }
        }
    }
}
```

Here is what happens to each in the situations that matter:

| Scenario | `Channel(BUFFERED)` | `SharedFlow(replay=0)` | `SharedFlow(replay=1)` | Consumable state |
|---|---|---|---|---|
| **Rotation** (a short gap with no collector) | 🟠 Buffered for the new collector; can be dropped if the old one was cancelled mid-delivery | ❌ **Lost** | 🟠 Re-delivered — **duplicate navigation** | ✅ Survives; cleared on ack |
| **App in the background** | 🟠 As above; after 64 waiting items the sender waits | ❌ Lost | 🟠 Only the newest survives | ✅ Survives |
| **Multiple collectors** (phone + tablet pane, or a test also collecting) | ❌ **Split** — each element to one collector only | ✅ All receive | ✅ All receive, incl. late ones | ✅ All read the same state |
| **Process death** | ❌ Lost | ❌ Lost | ❌ Lost | ❌ Lost — unless the token is in `SavedStateHandle`/DataStore |
| **Producer emits before any collector exists** | ✅ Buffered | ❌ Lost | ✅ Retained | ✅ Retained |
| **Same effect fired twice by a retry** | Delivered twice | Delivered twice | Listeners get both, newcomers the last | ✅ Avoidable, if the id comes from the order and not from a counter |

🟠 **Which should you use?** Google's position has become firm. Its recommendations now say, at the strongest priority, "Do not send events from the ViewModel to the UI": turn the event into state at once, because state can be read again after a rotation and cannot be missed. For navigation that means the screen reacts to a fact, such as `state.paidOrderId != null`.

Many teams still use a `Channel` for a passing message, because the acknowledgement for a snackbar is more code than the snackbar is worth. That is a trade you can defend if you can say what is lost. A workable rule:

- If losing it costs money, data or the user's way forward, it is state. Save it.
- If losing it means the user misses "Copied", a `Channel` will do.

### 4 · Why it was designed this way
The trouble comes from the lifecycle and not from the library. Between "stopped" and "started" nobody is listening. A sender in that gap can keep the message (it may be stale when it is read), drop it (it is lost), or write it into state and wait for someone to say "done" (more code). There is no fourth choice.

Two coroutine tools match the first two. A **`Channel`** is a queue: each item is taken by one receiver. A **`SharedFlow`** is a broadcast: everyone listening hears it, and by default those who are not listening miss it. They are different things, so neither replaces the other.

### 5 · 🏗️ How it works internally
- **`Channel(BUFFERED)`** holds 64 items by default. `receiveAsFlow()` lets you collect it, and each item goes to exactly one collector: two collectors share the items out between them. When the buffer is full, `send` waits, so a sender that runs wild becomes visible. There is a small hole in "kept until somebody reads it". If an item has been handed to a collector that is cancelled before it gets to run, the item is dropped. This is documented behaviour, called the prompt cancellation guarantee, and it is easy to reproduce in a test. So a `Channel` *usually* survives a rotation; it does not promise to.
- **`MutableSharedFlow(replay, extraBufferCapacity, onBufferOverflow)`** gives every active collector every item. `emit` waits for slow collectors. `tryEmit` never waits, and its Boolean is widely misread. `false` means a *slow collector* left no room. With **no collector at all**, it returns `true` and the item vanishes (unless `replay` keeps it). So checking the result does not protect you in the rotation gap. `replay = 1` keeps the last item for late arrivals, which is precisely how the receipt opens twice.

- **Consumable state** puts the event in `UiState` with an id. The UI acts on it and then calls back, for example `onSnackbarShown(id)`, and the ViewModel clears it. Until then it stays, so it can happen twice if the app stops between acting and calling back, but it waits there as long as the state exists. The example has room for *one* event; a second one sent before the first is acknowledged replaces it, so keep a list if each matters. It is also the only variant that can survive process death, if you save it.

### 6 · ⚠️ Caveats & gotchas
- **`tryEmit` can fail in two silent ways.** With a collector and no buffer it returns `false` and drops the item. With no collector it returns `true` and drops the item.
- **`Channel` + two collectors is a data-loss bug, not an error.** A `LaunchedEffect` that re-launches while the old one is still cancelling can transiently produce two collectors and swallow an event.
- **`LaunchedEffect(true)` hides a mistake.** It keeps collecting from the first ViewModel even if the composable is later given another. Use the objects the effect depends on as keys (`viewModel`, `lifecycleOwner`).
- **`Channel.UNLIMITED` hides runaway producers.** Memory grows without bound and the double-tap bug that sends 400 navigation events is invisible until an OOM. `BUFFERED` suspends the producer and surfaces it.
- **Snackbars are not navigation.** Applying the same mechanism to both means you pick one failure mode for two problems with opposite requirements.
- **Effects collected outside `repeatOnLifecycle(STARTED)`** can fire a `navigate()` while the destination is not resumed, producing `IllegalStateException` or a lost transaction in Fragment-based navigation.

### 7 · 🧠 Misconceptions
- **"`SharedFlow` is the modern replacement for `Channel` for events."** They solve different problems. `SharedFlow` broadcasts; `Channel` hands off. If exactly one consumer must get exactly one delivery, `SharedFlow` is the wrong shape.
- **"`replay = 1` fixes the lifecycle gap."** It converts loss into duplication. On rotation the new collector immediately receives the already-handled event.
- **"Events can't be state."** They can — with an acknowledgement protocol. That is what `Event<T>` wrappers, `SingleLiveEvent`, and consumable state all are. The complexity does not disappear; it moves into the ack.
- **"A `Channel` guarantees delivery."** It promises order, and *at most* one delivery. An item can be lost to a cancelled collector, and everything in it is lost with the process.

### 8 · ✅❌ Pros & cons

| Dimension | `Channel` | `SharedFlow` | Consumable state |
|---|---|---|---|
| Delivery semantics | At-most-once, ordered, one consumer | Broadcast, best-effort or replayed | At-least-once with ack |
| Lifecycle gap | 🟠 Usually buffered | ❌ Lost (or 🟠 duplicated with replay) | ✅ Survives |
| Process death | ❌ | ❌ | ✅ **if** token is persisted |
| Multiple collectors | ❌ Splits the stream | ✅ | ✅ |
| Back-pressure signal | ✅ `send` suspends | 🟠 `tryEmit` returns `false` | n/a |
| Complexity | Low | Low | Highest — ack plumbing in every effect |
| Testability | Turbine on `receiveAsFlow()` | Turbine, but must collect before emitting | Plain state assertions ✅ |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| `Channel` — one UI consumer, effect should normally survive rotation, and a rare loss is acceptable | Two panes/collectors observe the same effects | `SharedFlow` |
| `SharedFlow(replay=0)` — analytics/telemetry fan-out where loss is acceptable | Navigation that must not be missed | `Channel` or state |
| `SharedFlow(replay=1)` — a "latest banner" that is *idempotent to re-show* | Anything that navigates or charges money | Consumable/persisted state |
| Consumable state — payment success, order placed, irreversible actions | A toast | `Channel` |
| **Derive from state** — "logged out → go to login" | Ephemeral feedback with no durable cause | An effect channel |

### 10 · 🔍 How to observe it
- **Turbine test for the rotation duplicate:** collect `effects`, cancel the collector, re-collect, assert `expectNoEvents()`. A `replay = 1` flow fails this immediately.
- **Catch an event nobody hears:** in debug builds, log `_effects.subscriptionCount.value` when you send. Zero means the event is about to be lost, whatever `tryEmit` returns.
- **Log with correlation ids:** every effect carries an `id`; log at emit and at handle. Two "handle" lines for one "emit" line is the duplicate-navigation bug, visible in logcat without a debugger.
- **Manual repro:** trigger the effect, then immediately `adb shell input keyevent KEYCODE_APP_SWITCH`, wait 6 s, return. That exercises both the collector gap and the `WhileSubscribed` timeout at once.

### 11 · 📚 References
- UI events guidance: <https://developer.android.com/topic/architecture/ui-layer/events>
- StateFlow and SharedFlow on Android: <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>
- Compose side-effects (`LaunchedEffect`, `repeatOnLifecycle` usage): <https://developer.android.com/develop/ui/compose/side-effects>
- Cross-link: [03 · Coroutines & Flow](03-coroutines-and-flow.md) for `Channel` capacity and buffer overflow semantics

---

## The repository pattern at scale

### 1 · In one line
✅ A repository decides how fresh data must be, what to show offline, and what happens when a change is refused. A class that only calls the server and returns the answer is a network client with a misleading name.

### 2 · The problem it solves
In the opening, the repository saved ticks on the phone only. Now the ticks must also reach the server, so that they appear on the user's tablet. Four questions arrive at once:

1. **Freshness.** The stored list is forty minutes old. Is that good enough to show, and who decides?
2. **Offline reading.** What appears on a train without a signal?
3. **Conflicts.** The user bookmarked an article on the phone while the tablet removed the same bookmark. Which one counts?
4. **Retrying.** Sending failed. Someone has to try again later, and it cannot be `viewModelScope`, which ends with the screen.

These are decisions about the product. If each screen answers them for itself, a mistake corrected on one screen remains on five others. The repository is where they are answered once.

### 3 · Example — offline-first bookmark with optimistic update and rollback

```kotlin
// 🔴 Wrong — a Retrofit wrapper pretending to be a repository.
class ArticlesRepository(private val api: ArticlesApi) {
    suspend fun getArticles(): List<Article> = api.articles()   // no offline, no observation,
    suspend fun bookmark(id: String) = api.bookmark(id)         // no optimism, no retry
}
```

```kotlin
// 🟢 Right: Room is the source of truth, and the wish to tell the server is stored too.
class OfflineFirstArticlesRepository(
    private val db: NewsDatabase,
    private val sync: SyncScheduler,           // "please run the sync soon"
    private val newKey: () -> String,          // a fresh random id, e.g. UUID
) : ArticlesRepository {
    private val articleDao = db.articleDao()
    private val outboxDao = db.outboxDao()

    // Reading never touches the network.
    override fun observeArticles(): Flow<List<Article>> =
        articleDao.observeArticles().map { rows -> rows.map(ArticleEntity::asDomainModel) }

    // Writing: change the article AND note what to tell the server, or do neither.
    override suspend fun setBookmarked(id: ArticleId, bookmarked: Boolean) {
        db.withWriteTransaction {                  // Room 2.x: withTransaction
            val waiting = outboxDao.find(id.value)
            // If a change is already waiting, keep ITS old value: the last one the server confirmed.
            val previous = waiting?.previous ?: articleDao.isBookmarked(id.value)
            articleDao.setBookmarked(id.value, bookmarked, SyncState.PENDING)
            outboxDao.upsert(OutboxEntry(id.value, desired = bookmarked, previous, newKey()))
        }
        sync.requestSync()
    }

    // The background worker calls this after sending `sent`.
    suspend fun onServerReply(sent: OutboxEntry, outcome: SyncOutcome) = db.withWriteTransaction {
        val current = outboxDao.find(sent.articleId)
        if (current?.idempotencyKey != sent.idempotencyKey) {
            // The user tapped again while we were sending. Do not touch the newer wish,
            // but if the server accepted the old one, that is now the value to fall back to.
            if (outcome == SyncOutcome.Accepted && current != null) {
                outboxDao.upsert(current.copy(previous = sent.desired))
            }
            return@withWriteTransaction
        }
        when (outcome) {
            SyncOutcome.Accepted -> articleDao.setSyncState(sent.articleId, SyncState.SYNCED)
            SyncOutcome.Rejected ->
                articleDao.setBookmarked(sent.articleId, sent.previous, SyncState.FAILED)
            SyncOutcome.Retryable -> return@withWriteTransaction     // keep the entry and try later
        }
        outboxDao.delete(sent.articleId)
    }
}
```

```kotlin
// The scheduler hides WorkManager, so tests can pass one that does nothing.
fun interface SyncScheduler { fun requestSync() }

class WorkManagerSyncScheduler(private val workManager: WorkManager) : SyncScheduler {
    override fun requestSync() {
        val request = OneTimeWorkRequestBuilder<OutboxWorker>()
            .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
            .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
            .build()
        // Not KEEP: a request that arrives while the worker is finishing would be ignored,
        // and its entry would wait until the next tap.
        workManager.enqueueUniqueWork("outbox", ExistingWorkPolicy.APPEND_OR_REPLACE, request)
    }
}
```

**WorkManager** is the AndroidX library for jobs that must run even if the app is closed meanwhile ([chapter 13](13-concurrency-and-background-work.md)). `OutboxWorker` reads the waiting entries, sends each one, calls `onServerReply`, and returns `Result.retry()` if any was `Retryable`.

The table of waiting changes is called an **outbox**: letters written, not yet posted. Changing the screen before the server has agreed is called an **optimistic update**.

The `idempotencyKey` protects against a reply that gets lost. If the server saved the change and the phone never heard, the worker sends the same change again. With the same key, the server can recognise the repeat and not apply it twice. (An operation is *idempotent* when doing it twice has the same effect as doing it once. "Set bookmarked to true" is idempotent already; "add one to the counter" and "charge 500 rupees" are not.) The key helps only if the server checks it.

#### Step-by-Step Dry Run: Offline-First Optimistic Write, Sync & Server-Reject Rollback

The user bookmarks article `a42` in a tunnel.

| Moment | `articles` row | `outbox` | On screen |
|---|---|---|---|
| Before | `false`, `SYNCED` | empty | Hollow icon |
| Tap | `true`, `PENDING` | `desired=true, previous=false` | Filled, with a small "waiting" mark |
| Signal returns, server says yes | `true`, `SYNCED` | empty | Filled |
| *or* server says no | `false`, `FAILED` | empty | Hollow again, with a message |

What if the process is stopped straight after the tap? Both rows were written in one transaction, so either both are on disk or neither is. The *job* may be missing, though. It is handed to WorkManager after the transaction, and the process can die in between. So the app also calls `requestSync()` when it starts, and perhaps once a day: if the outbox is not empty, there is work. Once WorkManager has the job, it keeps it in a database of its own.

What if it is stopped in the middle of sending? The outbox entry remains, and the worker sends it again with the same key.

What if the server saved the change, the reply was lost, and the user has tapped again meanwhile? Then the entry's old value is out of date, and a refusal would restore the wrong one. For a bookmark, the next refresh from the server puts it right. (That refresh must leave rows marked `PENDING` alone, or it undoes a tap the server has not heard of.) For orders or payments, keep every request until it is answered, and do not replace one with another.

What if the server refuses after the app has been restarted? The old value is in the outbox entry and not in a ViewModel, so it can still be restored.

**When two devices disagree,** you need a rule, and it is better to choose it than to discover it:

| Strategy | Mechanics | Right for | What it costs you |
|---|---|---|---|
| **Last-write-wins** | Compare `updatedAt`; newest replaces | Preferences, read/unread flags, theme | Silent lost edits; wrong under clock skew — use *server* timestamps, never device ones |
| **Server-authoritative** | Server response always overwrites local | Payments, inventory, entitlements, permissions | The UI must be able to explain a rejected optimistic update to the user |
| **Version / vector** | Each write carries the version it was based on; server rejects stale writes (HTTP 409) | Collaborative documents, offline editing | Storage + protocol + a real merge UI |
| **Field-level merge** | Non-overlapping fields merge; overlapping ones prompt | Profiles, settings forms | Merge rules are product-specific and untestable in general |

### 4 · Why it was designed this way
The obvious design asks the network first and falls back to stored data when that fails. Offline-first turns this round:

```text
screen  ←  Room  ←  network      (the network writes into Room; the screen never waits for it)
```

The process can die, so the lasting copy must be on disk. The signal can fail, so the first frame must not depend on it. And Room reruns a query when its tables change, so the screen need not ask "anything new?".

The consequence people miss is that **the server's answer never goes to the screen.** It goes into Room, and the screen sees what Room holds. That is why the app looks the same after a restart as before it.

If the network were asked first, the first frame would wait for it, sometimes until a 30-second timeout, before showing data that was on the phone all along.

### 5 · 🏗️ How it works internally
🔵 In older code you may meet **`NetworkBoundResource`**, a base class from Google's 2017 architecture guide. It carried out these steps: `loadFromDb()` → `shouldFetch()` → `createCall()` → `saveCallResult()` → re-observe db. The idea is still right. The class itself caused trouble:

- Watching and refreshing were one call, so you could not refresh unless something was watching.
- `Resource.Loading/Success/Error` has one type for "the first load failed" and "a refresh failed, here is the old content", so each screen had to work out which it was.
- `shouldFetch` is one boolean where real freshness policy needs per-entity timestamps and force flags.

The modern shape separates the two concerns:

```text
observeX(): Flow<List<X>>     — pure Room query, never touches the network
suspend refreshX(force)       — network → Room, called from init / pull-to-refresh / WorkManager
```

An optimistic write is safe because **the local change and the outbox entry go into one Room transaction**. A transaction happens completely or not at all. If the process dies halfway, neither was written. Once it commits, the entry ensures that sending will be tried.

### 6 · ⚠️ Caveats & gotchas
- **`suspend fun getItems(): List<Item>` is not observable.** Every consumer must poll or re-fetch on resume. Return `Flow` for anything that can change.
- **A `Flow` from Room re-emits on *any* write to the queried tables**, including writes that do not change your rows. Add `.distinctUntilChanged()` after mapping, or make the query narrower.
- **Optimistic UI without a `pending` marker flickers.** The user sees their change, then the server value, then possibly a rollback. Model `SyncState` in the entity and render it (a dimmed icon, a subtle spinner).
- **Rollback must be durable.** Keeping the "previous" value in memory means process death during sync leaves the optimistic value permanently. Store it in the outbox row.
- **`WorkManager` `Data` is capped at ~10 KB** — pass the outbox row id, never the payload.
- **Repository-per-screen is an anti-pattern.** Two repositories writing the same table are two sources of truth. Repositories are per *data type*.
- **`withWriteTransaction` (`withTransaction` in Room 2.x) belongs to the database object**, not to a DAO, and it must wrap *both* writes. With two separate writes, a crash in between loses the wish to sync.
- **Room is main-safe.** Its `suspend` and `Flow` queries run on Room's own background threads, so you need no `withContext(Dispatchers.IO)` around them. Heavy mapping of a long list is your own CPU work, and that is worth moving with `flowOn`.

### 7 · 🧠 Misconceptions
- **"Offline-first means adding a cache."** It means inverting the read path. If any UI code path awaits the network before the first frame, it is not offline-first.
- **"The repository should expose the API's model."** The repository exists precisely so a backend rename does not reach the UI. DTOs stay `internal` to the data module.
- **"`NetworkBoundResource` is the recommended pattern."** It was a 2017 sample. 🔵 Its algorithm is still correct; its `LiveData`-based generic implementation is not what current guidance shows.
- **"Optimistic updates need a special library."** They need a transaction, a pending flag, and a durable rollback value. All three are plain Room.
- **"Room being the SSoT means the server isn't authoritative."** Room is the SSoT for **reads**. The server is usually authoritative for **writes**. These are different questions and conflating them produces the "why did my change come back" bug.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| First-frame latency | Renders from disk in ~ms, no radio wait | Requires a schema and migrations from day one |
| Correctness | One writer per datum; conflicts handled once | Conflict policy must actually be chosen, not defaulted |
| Battery/data | Refresh is scheduled, deduplicated, constraint-aware | WorkManager plumbing, backoff tuning, unique-work naming |
| Testability | Fake API + in-memory Room = real behaviour tests | Two test doubles instead of one mock |
| Memory | Paged reads stay bounded | An unpaged `Flow<List<T>>` of 10k rows allocates the whole list per emission |
| Complexity | Policy lives in one reviewable place | Real code: outbox table, sync worker, sync states, idempotency keys |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Data is read on >1 screen or survives the screen | A one-shot POST (feedback form, OTP verify) | `suspend fun` on an API interface, called from the ViewModel |
| Offline reads matter | Strictly-online realtime (live auction ticker) | A `Flow` from a WebSocket straight into the state holder |
| Writes must survive a killed process | Ephemeral search-as-you-type results | In-memory cache in the ViewModel |
| Multiple teams consume the same data | A single screen owns the data completely | Keep it in that feature module |

### 10 · 🔍 How to observe it
- **Airplane-mode test:** enable airplane mode, cold-start the app. Everything previously loaded must render. If a spinner appears, you are cache-fallback, not offline-first.
- **Room query logging:** in Room 2.x, `RoomDatabase.Builder.setQueryCallback({ sql, args -> Log.d("room", sql) }, executor)` shows whether a screen's refresh triggers one query or N. Room 3 has no such callback; count the emissions with `onEach` in the repository.
- **Force sync failure:** `adb shell cmd jobscheduler run -f <package> <jobId>` with the API stubbed to 409, and confirm the UI shows the rolled-back value and a `FAILED` sync state.
- **Kill during sync:** `adb shell am kill <package>` while the outbox worker is mid-flight; on relaunch the pending row must still be there and the work must re-enqueue.
- **`adb shell dumpsys jobscheduler | grep <package>`** to confirm the sync job is scheduled with the constraints you think it has.

### 11 · 📚 References
- Data layer: <https://developer.android.com/topic/architecture/data-layer>
- Offline-first guidance (including conflict resolution): <https://developer.android.com/topic/architecture/data-layer/offline-first>
- Now in Android data layer: <https://github.com/android/nowinandroid/blob/main/docs/ArchitectureLearningJourney.md>
- Cross-link: [11 · Data & Persistence](11-data-and-persistence.md) for Room internals · [13 · Concurrency & Background Work](13-concurrency-and-background-work.md) for WorkManager

---

## The domain layer and use cases

### 1 · In one line
🟠 A use case is a class that holds one business rule. It earns its place when the rule is needed in several places or combines several repositories. A class that only passes a call on does not.

### 2 · The problem it solves
"A user may start checkout if the cart is not empty, the account is verified, and no payment is already running." Today one ViewModel checks this. Next month the watch app needs it, and then a home-screen widget. The rule is copied twice. In spring the business adds a spending limit, and two of the three copies are updated.

There is a second reason. A ViewModel that combines five repositories to work out one answer is hard to read, and every test of it needs five stand-ins.

A **use case** (some teams say *interactor*) puts such a rule in one class. The place for these classes is the **domain layer**, between UI and data. "Domain" means the subject the app is about, here shopping. The layer is optional: Google recommends it for big apps, and for rules that several ViewModels share.

### 3 · Example

```kotlin
// 🔺 Rarely correct: it only passes the call on.
class GetUserUseCase @Inject constructor(private val repo: UserRepository) {
    operator fun invoke(id: UserId): Flow<User> = repo.observeUser(id)
}
```

```kotlin
// 🟢 Right: one rule, three sources, several callers.
class CanStartCheckoutUseCase @Inject constructor(
    private val cartRepository: CartRepository,
    private val accountRepository: AccountRepository,
    private val paymentRepository: PaymentRepository,
) {
    operator fun invoke(cartId: CartId): Flow<CheckoutEligibility> =
        combine(
            cartRepository.observeCart(cartId),
            accountRepository.observeAccount(),
            paymentRepository.observeInFlight(cartId),
        ) { cart, account, inFlight ->
            when {
                cart.lines.isEmpty()          -> CheckoutEligibility.Blocked(Reason.EmptyCart)
                !account.isVerified           -> CheckoutEligibility.Blocked(Reason.Unverified)
                inFlight != null              -> CheckoutEligibility.Blocked(Reason.PaymentInFlight)
                cart.total > account.limit    -> CheckoutEligibility.Blocked(Reason.OverLimit(account.limit))
                else                          -> CheckoutEligibility.Allowed
            }
        }.distinctUntilChanged()
}
```

`combine` runs the block again whenever any of the three sources emits, so the answer stays current. With an empty cart *and* an unverified account the result is `Blocked(EmptyCart)`, because the first matching line wins. If the order of those lines matters to the user, it is part of the rule and deserves a test. That test needs three small stand-in repositories and no phone.

```kotlin
// 🟢 Right — a use case that owns CPU work therefore owns its dispatcher.
class BuildAnnualReportUseCase @Inject constructor(
    private val transactions: TransactionRepository,
    @DefaultDispatcher private val default: CoroutineDispatcher,   // the label says which one; chapter 10
) {
    suspend operator fun invoke(year: Year): AnnualReport = withContext(default) {
        transactions.forYear(year).fold(AnnualReport.empty(), AnnualReport::accumulate)
    }
}
```

### 4 · Why it was designed this way
The layer is defined by what it may know. It may use the data layer. Only the UI layer uses it. And ideally it is **plain Kotlin**, with no `Context`, no `android.*` and no Compose.

Plain Kotlin pays off in three ways. The tests run on your computer in milliseconds, without a phone or an imitation of Android. The code can be shared with other platforms through Kotlin Multiplatform ([chapter 22](22-kmp-and-beyond.md)). And a rule cannot come to depend on a screen being alive.

There is one catch if you want the *build* to enforce this. A plain Kotlin module cannot depend on an Android library module, and `:core:data`, with Room inside, usually is one. [Enforcing direction](#dependency-direction-and-layering-rules) shows the way round it.

### 5 · 🏗️ How it works internally
There is no framework here — a use case is a class with a constructor and an `operator fun invoke`. What matters is three conventions:

- **`operator fun invoke`** makes call sites read like a function: `canStartCheckout(cartId)`. It is ergonomic, not required. Its cost: the class name no longer appears at the call site, so stack traces and "find usages" are slightly worse, and IDE navigation lands on `invoke` rather than a named method.
- **Naming is a product decision.** `CanStartCheckoutUseCase` states a rule. `UserUseCase` states nothing and will accumulate ten methods, becoming a second repository.
- **Say who leaves the main thread.** A function is **main-safe** if you may call it from the main thread without blocking it. If nobody states who is responsible, disk reads end up on the main thread. The common convention: **repositories are main-safe; use cases inherit that and add no dispatcher of their own** unless they do CPU work themselves.

### 6 · ⚠️ Caveats & gotchas
- **An interface for each use case is almost always unnecessary.** An interface lets you swap an implementation. In tests, use the real use case and swap the *repository* under it.
- **Use cases must not hold state.** A `var` in a use case that is `@Singleton`-scoped becomes shared mutable state across screens — one of the hardest bugs to find because nothing in the type says "shared".
- **`operator fun invoke` returning `Flow` hides the dispatcher.** `flowOn` must be applied where the expensive work is, and `flowOn` changes the thread only of the operators *above* it, never of the code that collects.
- **Do not put `Context` in the domain layer** to "just read a string resource". Return a typed reason (`Reason.OverLimit(limit)`) and let the UI layer resolve strings — this is also what makes the rule reusable on Wear and in tests.
- **A domain layer that only forwards** makes ViewModels *harder* to read, because tracing a value now requires two extra file hops.

### 7 · 🧠 Misconceptions
- **"Clean Architecture requires use cases for everything."** Google's guidance calls the domain layer optional and describes it as beneficial for complex or repeated business logic. One-to-one wrapping is explicitly not the goal.
- **"Use cases improve testability."** They improve testability *of logic they contain*. Wrapping a repository call moves the same test one file over.
- **"Use cases enforce the dependency rule."** The Gradle module boundary enforces it. A `domain` *package* inside `:app` enforces nothing — see [Dependency direction](#dependency-direction-and-layering-rules).
- **"The domain layer should define the repository interfaces."** That is a Clean-Architecture convention (dependency inversion at the data boundary), not Google's. Google's guidance has the domain layer depend on the data layer directly. Both work; pick one and be consistent, because mixing them produces two interface hierarchies for the same repository.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Reuse | One rule, N callers (phone/Wear/widget/worker) | Zero benefit at N = 1 |
| Test speed | Pure JVM, no Robolectric, no Android runtime | Only if you keep it Android-free |
| ViewModel size | Orchestration moves out; VM becomes state production only | Two extra hops when reading unfamiliar code |
| Build time | A pure-Kotlin `:core:domain` compiles fast and in parallel | Another module: configuration + DI wiring |
| KMP readiness | Pure Kotlin moves to `commonMain` unchanged | Requires discipline about `java.time`, `java.util` |
| DI | One `@Inject constructor`, no module needed | One binding per use case; hundreds of them add up in KSP time |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| The operation combines ≥2 repositories | Single repository read with no transformation | Call the repository from the ViewModel |
| The rule has ≥2 callers (screen + worker + widget) | One screen owns it entirely | A private function in the ViewModel |
| The rule has multiple named failure reasons | The only outcome is success or an exception | Repository returning a domain model |
| The logic is CPU-heavy and needs its own dispatcher | It is pure mapping | An extension function in the data module |
| You want it shared with a KMP target | The team has no KMP plans | Keep it in the feature module |

### 10 · 🔍 How to observe it
- **Count the forwarders:** list the use cases with `rg -l "class \w+UseCase" --glob '*.kt'` (`rg` is ripgrep, a fast text search) and open the short ones. A body that is one call to a repository is a candidate for deletion.
- **Prove purity mechanically:** an architecture test asserting no file under `domain` imports `android.` or `androidx.compose.` (see the Konsist example in [Dependency direction](#dependency-direction-and-layering-rules)).
- **Measure the test suite:** domain tests should run at JVM speed. If `:core:domain`'s test task pulls in Robolectric, purity has already leaked.
- **Watch DI processing time:** `./gradlew :app:kspDebugKotlin --scan` — a few hundred trivial use cases show up as measurable annotation-processing time.

### 11 · 📚 References
- Domain layer: <https://developer.android.com/topic/architecture/domain-layer>
- Architecture recommendations (domain layer "recommended in big apps"): <https://developer.android.com/topic/architecture/recommendations>
- Introductory treatment: [sibling guide · Use Case (Interactor)](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md#use-case-interactor)

---

## Data mapping

### 1 · In one line
✅ The server's shape, the table's shape and the screen's shape of one thing change for different reasons and at different times, so give each its own class once they start to differ.

### 2 · The problem it solves
One `User` class serves the server, the database and the screen. Then the server team splits the name into `first_name` and `last_name`, and both may be missing. The change reaches a table (which needs a migration), a composable and a dozen tests, none of which cared how the server sends a name.

The three uses also want different things:

- The server's answer may leave fields out, so almost every field must accept `null`.
- A table wants indexes and columns, and no nested objects.
- A screen wants "3 days ago", never `null` and never a timestamp.

A class that satisfies all three is nullable everywhere, and the screen fills up with `?: ""`.

The usual names are these. A **DTO** (data transfer object) has the server's shape. An **entity** has the table's. A **domain model** is what the app itself means by "user". A **UI model** is what one screen displays. Turning one into another is called **mapping**.

### 3 · Example

```kotlin
// 🔴 Wrong — one class, four responsibilities, nullable everywhere.
@Serializable
@Entity(tableName = "users")
data class User(
    @PrimaryKey @SerialName("id") val id: String,
    @SerialName("user_name") val userName: String? = null,
    @SerialName("avatar_url") val avatarUrl: String? = null,
    @SerialName("created_at") val createdAt: String? = null,   // ISO string, parsed in the UI
)

@Composable
fun UserCard(user: User) {
    Text(user.userName ?: "")                                   // wire nullability reached the UI
    Text(user.createdAt?.let(::formatDate) ?: "")               // parsing on the frame path
}
```

```kotlin
// 🟢 Right: one shape per owner. DTO, entity and mappers live together in :core:data.

// The server's shape. Only the id is certain.
@Serializable
internal data class NetworkUser(
    val id: String,
    @SerialName("user_name") val userName: String? = null,
    @SerialName("avatar_url") val avatarUrl: String? = null,
    @SerialName("created_at") val createdAt: Instant? = null,
)

// The table's shape. Room stores numbers and text, so an Instant needs a converter
// (a small @TypeConverter function, chapter 11).
@Entity(tableName = "users", indices = [Index("display_name")])
internal data class UserEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "display_name") val displayName: String,
    @ColumnInfo(name = "avatar_url") val avatarUrl: String?,
    @ColumnInfo(name = "created_at") val createdAt: Instant,
)

// "What do we call someone without a name?" is decided once, here.
internal fun NetworkUser.asEntity(fallbackName: String): UserEntity = UserEntity(
    id = id,
    displayName = userName?.takeIf(String::isNotBlank) ?: fallbackName,
    avatarUrl = avatarUrl,
    createdAt = createdAt ?: Instant.DISTANT_PAST,
)

// What the app means by a user. Public; plain Kotlin.
data class User(val id: UserId, val displayName: String, val avatar: AvatarUrl?, val joined: Instant)

internal fun UserEntity.asDomainModel(): User =
    User(UserId(id), displayName, avatarUrl?.let(::AvatarUrl), createdAt)

// :feature:profile. What this screen shows, already formatted.
@Immutable
data class UserUiModel(val id: UserId, val displayName: String, val avatar: AvatarUrl?, val joinedLabel: String)

fun User.asUiModel(formatter: DateFormatter): UserUiModel =
    UserUiModel(id, displayName, avatar, formatter.relative(joined))
```

Follow one user through it. The server sends `{"id":"7","user_name":"  "}`. The DTO holds two blank spaces as the name and `null` for the date. `asEntity("Reader")` sees a blank name and stores `Reader`. The screen receives `displayName = "Reader"` and never has to ask whether a name exists. (A missing date became `DISTANT_PAST` here so that sorting works; a screen should then show no date, not "100,000 years ago". A nullable `joined` would say that more honestly.)

**When this is too much:** if the DTO, the entity and the UI model would be *field-for-field identical* and you control the backend, two is fine (DTO ↔ domain, UI reads domain). A UI model with the same fields as the domain model is only paper. Split when you can *name a difference*: a formatted string, a resolved icon, a nullability decision, or an annotation that does not belong.

### 4 · Why it was designed this way
Each shape has a different owner, and changes when that owner decides:

| Model | Owner | Changes when | Shape requirement |
|---|---|---|---|
| **DTO** | The backend team | The API version changes | Tolerant: nullable fields, unknown-key tolerance, wire names |
| **Entity** | Your data team | The local schema changes (needs a migration) | Room-compatible, indexed, normalised |
| **Domain model** | Product logic | The business rule changes | Non-null, value classes, no framework annotations |
| **UI model** | The screen | The design changes | Pre-formatted strings, resolved colours/icons, Compose-stable |

Nullability is the clearest example: `NetworkUser.userName: String?` is honest about the wire. `User.displayName: String` is honest about the domain — the mapper is where the decision "what do we show for a user with no name" is made **once**.

### 5 · 🏗️ How it works internally
Mappers are ordinary extension functions; there is no framework and there should not be one.

- **Who can see the DTO?** There are two ways to hide it. Keep the server code, the table code and the repository in *one* module and mark DTO, entity and mapper `internal`; this is simple and what Google's modularization guide suggests. Or give the network and the database modules of their own. Then the DTO has to be public, because the repository in the next module must read it, and you hide it from the features by depending on it with `implementation`. An `internal` class cannot cross a module boundary, so you cannot have both.
- **Where mapping runs is a performance decision.** Mapping N rows allocates N objects. Do it once per emission, and for a long list on a background thread (`.map { }.flowOn(Dispatchers.Default)`), never inside a `LazyColumn` item lambda — that work would then be done while the user scrolls.
- **Reflection-based generic mappers (`ModelMapper`-style) are a real cost** on Android: reflection is slow, R8 cannot see through it (so you need keep rules, growing the APK), and errors move from compile time to runtime. Extension functions cost nothing at runtime and are checked by the compiler.

### 6 · ⚠️ Caveats & gotchas
- **A DTO in a public function defeats the purpose.** `fun feed(): Flow<List<NetworkArticle>>` ties every caller to the server's names, and makes them all compile again when the server adds a field ([`api` vs `implementation`](#api-vs-implementation)).
- **`internal` is *module*-scoped.** In a 200-file `:app` module it protects nothing. It becomes a real boundary only once the module is small (this is one of the underrated reasons to modularize).
- **Mapping in the UI layer defeats the purpose.** `articles.map { it.asUiModel() }` inside a Composable body re-allocates the whole list on every recomposition. Map in the ViewModel, above `stateIn`.
- **`Instant`/`LocalDate` in domain models:** `java.time` requires desugaring below API 26 and is not KMP-portable. `kotlin.time.Instant` is part of Kotlin itself. For dates and time zones on several platforms there is `kotlinx-datetime`; on Android it uses `java.time` underneath, so below API 26 it needs desugaring too.
- **Bidirectional mappers are usually a smell.** You rarely need `UiModel → DTO`; if you do, the write path should take a domain command, not a reversed UI model.
- **Do not test mappers exhaustively.** A mapper test that asserts field-by-field equality duplicates the mapper. Test the *decisions* (the fallback, the nullability collapse, the formatting).

### 7 · 🧠 Misconceptions
- **"Three models means three times the code."** It means three small data classes and two ~10-line functions. The alternative is `?:` fallbacks scattered across every screen.
- **"Value classes make mapping free."** `@JvmInline value class UserId(val value: String)` is unboxed while the compiler knows the exact type. Used as a generic argument or as an interface it is wrapped in an object: `List<UserId>` holds one per element.
- **"A mapping library saves time."** Reflection-based mappers cost runtime performance, R8 keep rules, and compile-time safety. Extension functions are checked by the compiler and free at runtime.
- **"The UI model must exist for every screen."** It must exist where the UI needs something the domain model should not carry — a formatted date, a resolved drawable, a computed accessibility label.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Change isolation | Backend rename stops at one function | Two extra files per entity |
| Nullability | Wire-nullability collapses once, at a named place | The fallback decision must actually be made |
| Build | Behind `implementation`, a DTO change does not reach the features | Needs the DTO in a module of its own |
| Frame time | UI reads pre-formatted fields | One allocation per row per emission upstream |
| Compose | UI models can be `@Immutable` and stable | Domain models with `List` fields may not be |
| KMP | Domain model moves to `commonMain` | Requires kotlinx-datetime instead of `java.time` |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Backend is owned by another team / versioned | You own both ends and shapes are identical | DTO ↔ domain only (two models) |
| The UI needs formatted or resolved values | The UI renders raw domain fields | Read the domain model directly in the UI |
| The module publishes a public API | It's a single-module app | Package boundaries, `internal` where possible |
| Room entity needs indices/normalisation the domain doesn't | The entity *is* the domain shape | One entity doubling as the domain model, documented |

### 10 · 🔍 How to observe it
- **Find leaks:** `rg "fun .*: .*(Dto|NetworkResponse|Entity)" --glob '*.kt' --glob '!**/internal/**'` — any public signature returning a DTO or entity is an ABI leak.
- **Confirm the boundary:** try to use the DTO in a feature module. The build should fail. If it compiles, you have found a leak.
- **Allocation cost:** Android Studio Memory Profiler, record an allocation trace while scrolling. Mapper allocations should appear on a background thread, never inside `Compose:recompose`.
- **Frame-path check:** Perfetto trace — search for your mapper's class in the main-thread slices. It should not appear.

### 11 · 📚 References
- Offline-first model guidance: <https://developer.android.com/topic/architecture/data-layer/offline-first>
- Data layer overview: <https://developer.android.com/topic/architecture/data-layer>
- Kotlin visibility modifiers (`internal` is module-scoped): <https://kotlinlang.org/docs/visibility-modifiers.html>
- Cross-link: [12 · Networking, Serialization & Images](12-networking-serialization-images.md) · [11 · Data & Persistence](11-data-and-persistence.md)

---

## Testing architecture

### 1 · In one line
✅ Test each layer where it meets the next, using small working stand-ins for what lies beneath it.

### 2 · The problem it solves
You want to check that ticking an article shows it as saved. If the ViewModel creates its own network client, the test needs a server. If it receives a repository, the test can hand it a different one. That place where you can swap something is called a **seam**, and the boundaries in this chapter create them.

What should you hand it? A **mock** is an object, usually made by a library, that records which functions were called. A test with a mock says "`setBookmarked` was called". It passes even if the screen shows the wrong thing, and it breaks when you rename the function.

A **fake** is a small working version. `FakeArticlesRepository` keeps articles in a list and really changes them. The test then says "after the tick, the state contains a saved article", which is what the user cares about. Google's recommendations put "prefer fakes to mocks" at their strongest priority.

> Frameworks, Robolectric, UI tests and CI are in [chapter 17](17-testing.md). This section is about what the *architecture* has to offer so that testing is easy.

### 3 · Example

```kotlin
// 🔴 Wrong — asserts an implementation call, proves nothing about behaviour.
@Test fun bookmarkClick_callsRepository() = runTest {
    val repo = mock<ArticlesRepository>()
    val viewModel = FeedViewModel(repo)
    viewModel.onBookmarkClick(ArticleId("1"))
    verify(repo).setBookmarked(ArticleId("1"), true)     // renaming the method breaks this
}                                                        // and the UI could still be wrong
```

```kotlin
// 🟢 Right — a fake that honours the contract, then assert the observable outcome.
class FakeArticlesRepository : ArticlesRepository {
    private val articles = MutableStateFlow(emptyList<Article>())

    override fun observeArticles(): Flow<List<Article>> = articles

    var failNextWrite = false        // lets a test ask "what if this fails?"

    override suspend fun setBookmarked(id: ArticleId, bookmarked: Boolean) {
        if (failNextWrite) { failNextWrite = false; throw IOException("fake failure") }
        articles.update { list -> list.map { if (it.id == id) it.copy(isBookmarked = bookmarked) else it } }
    }

    // For tests only; not part of the interface.
    fun seed(vararg items: Article) { articles.value = items.toList() }
}

class FeedViewModelTest {
    @get:Rule val dispatcherRule = MainDispatcherRule()      // Dispatchers.setMain(...)

    @Test fun `bookmarking an article updates ui state`() = runTest {
        val repository = FakeArticlesRepository().apply { seed(article(id = "1", bookmarked = false)) }
        val viewModel = FeedViewModel(repository)

        viewModel.uiState.test {                             // Turbine — starts collection,
            assertThat(awaitItem()).isEqualTo(FeedUiState.Loading)   // so WhileSubscribed starts
            assertThat((awaitItem() as FeedUiState.Content).articles.single().isBookmarked).isFalse()

            viewModel.onBookmarkClick(ArticleId("1"))

            assertThat((awaitItem() as FeedUiState.Content).articles.single().isBookmarked).isTrue()
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

```kotlin
// 🟢 Data layer: the real Room, kept in memory. This tests the queries and the re-emission.
@Test fun `a bookmark is saved and leaves an entry to send`() = runTest {
    val db = Room.inMemoryDatabaseBuilder<NewsDatabase>(context)
        .setDriver(AndroidSQLiteDriver())        // Room 3 needs a driver; Room 2.x can do without
        .build()
    db.articleDao().insert(ArticleEntity("1", "Hello", bookmarked = false, SyncState.SYNCED))
    val repository = OfflineFirstArticlesRepository(db, sync = { }, newKey = { "key-1" })

    repository.observeArticles().test {
        assertThat(awaitItem().single().isBookmarked).isFalse()
        repository.setBookmarked(ArticleId("1"), true)
        assertThat(awaitItem().single().isBookmarked).isTrue()   // the query ran again by itself
        cancelAndIgnoreRemainingEvents()
    }
    assertThat(db.outboxDao().find("1")!!.previous).isFalse()    // the value to fall back to
    db.close()
}
```

(`insert` is one more DAO function. `sync = { }` works because `SyncScheduler` is a `fun interface`.)

```kotlin
// 🟢 UI — the Composable is stateless, so every named state is one line to render.
@Test fun emptyState_showsCallToAction() {
    composeRule.setContent { FeedScreen(uiState = FeedUiState.Empty, onBookmarkClick = {}) }
    composeRule.onNodeWithText("Nothing saved yet").assertIsDisplayed()
}
```

### 4 · Why it was designed this way
A **fake** is a working implementation with a simplified backing store. It keeps the same promises as the real one: `setBookmarked(id, true)` followed by `observeArticles()` emits an article with `isBookmarked = true`. That single property is what lets a ViewModel test assert on `uiState` rather than on method calls.

Architecture provides the seams: constructor injection means every dependency is a parameter, and module boundaries mean a fake can live in `:core:data-test` and be swapped by DI without touching production code. Now in Android ships `:core:data-test`, `:core:datastore-test`, `:core:testing` and `:sync:sync-test` for exactly this.

### 5 · 🏗️ How it works internally — what each layer's test looks like

| Layer | Unit under test | Test doubles | Assertion shape | Runtime |
|---|---|---|---|---|
| **UI (Composable)** | One stateless Composable | None — pass `UiState` directly | Semantics tree / screenshot per named state | Compose test rule or Robolectric |
| **State holder** | `ViewModel` | Fake repositories/use cases + `TestDispatcher` | `Turbine` on `uiState`: assert the *sequence* of states | Pure JVM |
| **Domain** | Use case | Fake repositories | Returned domain value / `Flow` emissions | Pure JVM, fastest |
| **Data** | Repository | Fake API (or `MockWebServer`) + **in-memory Room** | Write, then assert the observing `Flow` emits | Robolectric / instrumented |
| **Module boundary** | The public contract | The real implementation on one side | Behaviour, not calls | Whatever the module needs |
| **Architecture rules** | The graph itself | None | Konsist/ArchUnit predicates | Pure JVM |

Two mechanics matter for state-holder tests:

- **`stateIn(WhileSubscribed)` produces nothing until collected.** A test that reads `viewModel.uiState.value` without collecting sees only the initial value forever. Either collect (Turbine's `test { }`) or start a collector on a `backgroundScope`.
- **`Dispatchers.setMain(StandardTestDispatcher())`** (a JUnit rule) is required because `viewModelScope` uses `Dispatchers.Main.immediate`.

### 6 · ⚠️ Caveats & gotchas
- **Fakes drift.** A fake that never fails cannot catch the "server rejected the optimistic write" path. Give fakes explicit failure switches (`failNextWrite`) and *test the failure*.
- **`stateIn(WhileSubscribed)` needs a collector in tests.** Reading `.value` without one gives you the initial value and a green test that proves nothing.
- **`runTest` + `Dispatchers.IO` inside the code under test breaks virtual time.** Inject dispatchers; a hard-coded `withContext(Dispatchers.IO)` makes tests real-time and flaky.
- **`MockWebServer` tests the HTTP layer, not the repository policy.** Use it for serialization and error mapping; use a fake API interface for repository behaviour.
- **Screenshot tests (Paparazzi, Roborazzi — community projects, not official Google tools)** are excellent for the state matrix but need a stable font/rendering environment or they fail across machines.
- **A shared `:core:testing` module can create a dependency cycle** if it depends on feature modules. Keep it depending only on `:core:*`.
- **Don't test the mapper field-by-field.** Test the *decisions* (fallbacks, nullability collapse), not the copy.

### 7 · 🧠 Misconceptions
- **"Fakes are less rigorous than mocks."** A fake tests more: it exercises the real contract including sequencing. A mock tests that a method was called.
- **"Mocks are always wrong."** They are appropriate for third-party interfaces you do not own and cannot reasonably fake (an analytics SDK, a payment SDK), and for asserting that a *side effect* happened where there is no observable state.
- **"In-memory Room isn't a real test."** It is the real SQLite engine and the real `InvalidationTracker`. It is a genuine integration test of the SSoT mechanism.
- **"100% ViewModel coverage means the screen works."** It means the state machine works. The UI can still render the wrong thing; that is what screenshot/semantics tests are for.
- **"Architecture tests are optional."** They are the cheapest test in the suite and the only one that prevents the architecture from silently decaying.

### 8 · ✅❌ Pros & cons

| Dimension | Fakes | Mocks |
|---|---|---|
| What is asserted | Observable behaviour | Interaction with a collaborator |
| Refactor resilience | ✅ Survives renames and restructuring | ❌ Breaks on signature changes |
| `Flow`-based APIs | ✅ Natural (`MutableStateFlow` backing) | 🟠 Every emission stubbed by hand |
| Setup cost | One class per contract, reused everywhere | Per-test stubbing |
| Failure paths | Explicit switches you must add | Trivially stubbed |
| Risk | 🟠 Drift from the real implementation | 🔴 Green tests over broken behaviour |
| Right for | Your own interfaces | Third-party SDKs, pure side effects |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Fake — you own the interface and it has behaviour | The dependency is a fire-and-forget side effect | A mock or a recording spy |
| Real in-memory Room — testing repository/SSoT behaviour | Testing a pure mapper | A plain unit test |
| `MockWebServer` — serialization, HTTP error mapping, retries | Testing repository policy | A fake API interface |
| Screenshot test — the named-state matrix | Logic assertions | ViewModel unit tests |
| Konsist/ArchUnit — layering and naming rules | Behaviour | Normal tests |

### 10 · 🔍 How to observe it
- **Turbine (`app.cash.turbine`)** for `Flow` assertions — `awaitItem()`/`expectNoEvents()` makes emission *sequences* assertable, which is the whole point of state-machine testing.
- **`./gradlew :feature:bookmarks:impl:testDebugUnitTest --tests '*ViewModelTest'`** — a state-holder suite should run in seconds; if it needs Robolectric, a boundary leaked.
- **Coverage per layer, not per project:** JaCoCo per module tells you whether the domain layer is actually covered or whether coverage is coming from generated code.
- **Mutation testing** (for example PIT) changes your code on purpose and checks that some test fails. If none does, your assertions are too weak, which is common with many mocks.

### 11 · 📚 References
- Testing fundamentals: <https://developer.android.com/training/testing/fundamentals>
- Now in Android architecture (test doubles and `*-test` modules): <https://github.com/android/nowinandroid/blob/main/docs/ArchitectureLearningJourney.md>
- Now in Android repository: <https://github.com/android/nowinandroid>
- Deep dive: [17 · Testing](17-testing.md)

---

## Exercises

Write your answers down before opening the solutions.

**1. Where does each value live?** For a chat screen, choose `remember`, `rememberSaveable`, a ViewModel, or the database: (a) the emoji panel is open; (b) a half-typed message; (c) the messages; (d) "sending…" next to a message; (e) the id of the conversation.

**2. Count the states.** A profile screen has `data class ProfileUiState(val loading: Boolean, val user: User?, val error: String?, val offline: Boolean)`. How many on/off combinations are there? The designer drew: first loading; profile; profile with an "offline" bar; first load failed. Write a type that allows only these four.

**3. Find the fault.** The user turns off a notification setting on the train. In the station the server rejects the change, and the app was restarted in between. The switch stays off although the server still sends notifications. The code kept the old value in a ViewModel field. Explain the sequence and give the smallest correct fix.

**4. Keep it or delete it?** For each class say whether it is worth having: (a) `GetUserUseCase`, which returns `repository.user(id)`; (b) `CanWithdrawUseCase`, which checks balance, daily limit and identity check, used on two screens and in a widget; (c) `ClockRepository`, which returns the current time; (d) a `UserUiModel` with the same fields as `User`.

**5. Lost or repeated?** "Payment received" must be shown once. The ViewModel uses `MutableSharedFlow<Effect>()` with no buffer, and calls `tryEmit`. The user rotates the phone at the wrong moment. What does `tryEmit` return, what does the user see, and what would you do?

**6. Build it.** Take the first `ArticlesActivity` in this chapter. Do steps 1 and 2, and write a `FakeArticlesRepository` for the interface in step 2 to test that a tick made through `FeedViewModel` appears in `SavedViewModel`. Then do step 3 and check it with `adb shell am kill`.

<details>
<summary>Answers</summary>

**1.** (a) `remember`; nobody minds if it closes. (b) `rememberSaveable` survives rotation and process death. If the draft must still be there next week, use the database. (c) The database. (d) The database, as a status on the message row, because the sending continues after the screen closes. (e) It arrives as a navigation argument, and `SavedStateHandle` keeps it through process death.

**2.** 2 × 2 × 2 × 2 = 16.

```kotlin
sealed interface ProfileUiState {
    data object Loading : ProfileUiState
    data class Failed(val reason: String) : ProfileUiState
    data class Content(val user: User, val offline: Boolean) : ProfileUiState
}
```

Loading, Failed, and Content with `offline` true or false: four. An error without a reason, or an offline bar without a profile, cannot be written.

**3.** The switch was changed on screen and in the database at once, before the server agreed. The old value existed only in memory and went with the process. When the refusal arrived, there was nothing to restore. Store the old value in the outbox entry, in the same transaction as the change, and let the worker restore it.

**4.** (a) Delete it; it only passes the call on. (b) Keep it: one rule, three callers, several reasons for refusal. (c) Delete it. The time is not stored data that you own; pass a `Clock` where it is needed. (d) Delete it until the screen needs something different, such as a formatted date.

**5.** It returns `true`, because with no collector there is nobody to be slow. The user sees nothing. Money is involved, so make it state: the order is stored as paid, and the screen shows "Payment received" for a paid order whose confirmation has not been shown yet, then records that it has.

**6.** The fake keeps a `MutableStateFlow` list and changes it in `setSaved`. The test puts one article in it, gives the *same* fake to both ViewModels, starts collecting `saved.articles`, calls `feed.onSavedChange("1", true)`, and expects one article. (Set a test dispatcher as Main first, as in [Testing](#testing-architecture).) If your two ViewModels each create a repository, the test fails, and that is the bug from step 2. After `am kill`, a version with steps 1 and 2 only comes back without ticks; with step 3 they are there.

</details>

---

## Why modularize

**This is where part 3 begins.** It is worth reading when your builds are slow, when several teams share the code, or when an interviewer asks. If none of that applies yet, go on to [chapter 10](10-dependency-injection.md) and come back.

### 1 · In one line
🟠 Modules let Gradle compile less and compile several things at once, and they give teams a boundary that holds. You pay with build files, a slower first build and more work for changes that cross them.

### 2 · The problem it solves
You change one line in a composable, press Run, and wait forty seconds. The app is one module with 4,000 files.

Kotlin does compile incrementally inside a module: it tries to recompile only the affected files. But the module is one compile task, and one task cannot be spread over your ten processor cores. Any task that comes after it has to wait.

Three other problems grow with the team:

- **Ownership.** A `CODEOWNERS` file can say which team reviews which folder. Nothing stops that folder's code from being used from anywhere.
- **Testing.** The tests for Settings cannot run without compiling Checkout.
- **Delivery.** Google Play can download a rarely used *module* later. It cannot do that with a package.

None of these is about clean code. You can write clean code in one module.

### 3 · Example — the same edit, three graph shapes

```text
Shape A — monolith
:app  (4,000 files)
Edit one Composable → one compile task for the whole module; no other module can compile beside it.

Shape B — deep chain (a common bad first attempt)
:app → :feature:checkout → :feature:cart → :core:data → :core:network
Edit :core:network's public API → up to 5 compile tasks, strictly one after another.

Shape C — wide graph (what you want)
:app ──┬─ :feature:foryou   ─┐
       ├─ :feature:search    ├─→ :core:data ─┬─→ :core:database
       ├─ :feature:bookmarks ┤               └─→ :core:network
       └─ :feature:settings ─┘        all four features depend on :core:data, not on each other
Edit :feature:search        → 1 module recompiles; the other 3 are UP-TO-DATE.
Edit a function BODY in :core:data  → only :core:data recompiles; the features are UP-TO-DATE.
Edit :core:data PUBLIC API  → :core:data + 4 features recompile, but the 4 run in PARALLEL.
```

```kotlin
// Making mechanism 3 work: show the features as little as possible.
// :core:data/build.gradle.kts
dependencies {
    api(projects.core.model)        // ✅ on purpose: features receive these classes from us
    implementation(projects.core.network)   // ✅ features must not see the server's classes
    implementation(projects.core.database)  // ✅ nor the tables
}
```

Now in Android's `settings.gradle.kts` shows the wide shape at production scale: `:app`, six `:feature:*` groups, five of them split into `:api`/`:impl`, 17 `:core:*` modules, plus `:sync:work`, `:lint`, `:benchmarks` and an included `build-logic` build.

### 4 · Why it was designed this way — the three build-time mechanisms
Modules save time in three separate ways, and each can be spoiled separately.

**1. Several at once.** Gradle can run the tasks of different modules at the same time if neither needs the other. This is off by default: set `org.gradle.parallel=true` in `gradle.properties`, or turn on the configuration cache, which also runs independent tasks in parallel. It is spoiled by a long chain. If `:app` needs `:a`, which needs `:b`, which needs `:c`, they can only go one after another.

**2. Only what changed.** A module whose inputs are the same is skipped. It is spoiled when the change is in a module that everyone uses.

**3. Only if the visible part changed.** This is the important one. Suppose `:core:data` was edited and recompiled. The feature that uses it needs to be compiled again only if something it can *see* has changed: a function's name, parameters or return type. The inside of a function is not visible to it. The visible part of a module is called its **ABI** (application binary interface). Gradle and the Kotlin plugin compare the ABI before and after, and skip the feature when it is the same. The task is then reported as `UP-TO-DATE`.

The third mechanism is what you feel every day. It is spoiled by letting low-level classes show through, which the next section, on `api` and `implementation`, is about.

### 5 · 🏗️ How it works internally
A **classpath** is the list of compiled code the compiler may look at. For each entry on it, the Kotlin Gradle plugin makes a *snapshot* of the declarations and Gradle compares the snapshots. If they and the module's own sources are unchanged, the task does not run. If something did change, the task runs, and Kotlin's incremental compiler may still find that only a few files, or none, need work.

What counts as "visible" holds some surprises. This is what happened in a small project (`:app` → `:feature:feed` and `:feature:saved` → `:core:data` → `:core:network`; Gradle 9.9.4, Kotlin 2.5.0) after each edit:

| Edit in `:core:data` | Did the features' compile task run? |
|---|---|
| The body of a function, public or private | No |
| A comment | No |
| The *value* of a default parameter, `10` → `11` | No; the value is filled in inside the called function |
| A new parameter, even with a default | Yes; the compiled function has a new signature |
| The value of a `const val` | Yes; it is copied into the code that uses it |
| The body of a public `inline` function | Yes, for the same reason |
| A new field in an `internal` class | Yes |
| A new `private` function | Yes |

The last two are not what most articles say. `internal` and `private` stop *people*. They still leave traces in the compiled class (an `internal` member is public in the bytecode, and Kotlin's metadata describes private ones), so the task runs. Its work is then usually small. What keeps a change out of the comparison altogether is a module the feature cannot see: adding a field to the server's class in `:core:network` ran the compile tasks of `:core:network` and `:core:data`, and no others.

Against these savings stands **configuration**, the phase in which Gradle reads all build files and works out what to do. Every module adds a `build.gradle.kts` to evaluate, a set of configurations to resolve, and variant objects to create. A build with 250 tiny modules can spend more time configuring than compiling — so big builds rely on the **configuration cache**, which stores the result of that phase and reuses it while the build files stay the same.

### 6 · ⚠️ Caveats & gotchas
- **Modularizing a monolith usually makes the *first* build slower.** More configuration, more tasks, more up-to-date checks. The win is in incremental builds; measure the incremental case, not `clean assembleDebug`.
- **A deep dependency chain gives you the costs and none of the parallelism.** Depth is the enemy. Aim for `:app → :feature:* → :core:*` (three levels), not seven.
- **Every module needs its own setup:** a build file and test libraries, and for Android modules a namespace, sometimes also dependency injection and rules for R8. Without convention plugins this multiplies boilerplate by module count — see [Convention plugins](#convention-plugins-and-build-logic).
- **Cross-module refactoring is genuinely harder.** "Move this class up a layer" becomes a multi-module change with a `settings.gradle.kts` edit; the IDE helps less.
- **The split uncovers hidden connections.** Code that quietly used something `internal` no longer compiles. Expect a wave of these.
- **Duplicated abstractions.** Two features that both need a `Money` type will each define one unless someone owns `:core:model`. This is the most common source of `:core:common` junk drawers.
- **Non-transitive R classes** (default since AGP 8) mean a module can no longer see another module's resources implicitly — good for build speed, but a migration cost on legacy code.

### 7 · 🧠 Misconceptions
- **"More modules = faster builds."** Only if the graph is wide and ABIs are narrow. 150 modules in a chain is slower than one module.
- **"Modularization is about clean code."** It is about compilation units, ownership units, and delivery units. Clean code is achievable in one module; parallel compilation is not.
- **"Feature modules must be dynamic feature modules."** No — a `com.android.library` feature module is the normal case. Dynamic delivery is a separate, much heavier decision.
- **"The build cache makes modularization unnecessary."** The remote build cache helps CI and fresh clones enormously, but a local edit still invalidates its own module; you still want that module to be small.
- **"You should modularize from day one."** You should modularize when you can name the pressure (build time, ownership, delivery). Splitting before boundaries are known produces modules you will merge back.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Incremental build | Only changed modules + ABI-affected consumers recompile | Clean builds get *slower* (more tasks, more overhead) |
| Parallelism | N independent modules on N cores | Zero benefit if the graph is a chain |
| Configuration time | — | Grows with every module; the configuration cache hides it until a build file changes |
| Ownership | `CODEOWNERS` per module; PRs route automatically | Cross-cutting changes need multiple approvals |
| Encapsulation | `internal` finally means something | A wave of visibility fixes during the split |
| Testing | Per-module test tasks; run only what changed | Test fixtures/fakes need their own shared module |
| Delivery | Prerequisite for Play Feature Delivery | Not free — see dynamic features |
| Refactoring | Boundaries are explicit | Moving code across modules is a bigger change |
| Binary size | Neutral (R8 sees everything at assembly) | Slight risk of duplicated utilities |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Incremental build times are measurably hurting the team | A 2-person app that builds in 20 s | Stay monolithic; revisit at pain |
| Multiple teams own different features | One team, one product area | Package structure + Konsist rules |
| You need Play Feature Delivery or an SDK artifact | No delivery requirement | Regular library modules |
| A `:core:*` layer is genuinely reused (design system, network) | The "shared" code is used once | Keep it where it is used |
| You want `internal` to be a real boundary | The module would still be huge | Split by feature first |

### 10 · 🔍 How to observe it
- **Baseline honestly:** `./gradlew --profile assembleDebug` gives a task-time HTML report; `./gradlew assembleDebug --scan` (Develocity Build Scan) gives the **critical path**, which is the number that matters for parallelism.
- **Measure the *incremental* case:** change a line in a feature module, rebuild, and compare. `clean` builds tell you almost nothing about daily developer experience.
- **Prove ABI avoidance works:** change a private function body in `:core:data`, rebuild, and confirm the feature modules report `UP-TO-DATE`. If they recompile, you have an `api` leak or an inline function.
- **Configuration time:** `./gradlew help --scan` isolates configuration from execution. If configuration is >20% of a typical build, you need convention plugins and the configuration cache.
- **`gradle-doctor`** flags common misconfigurations (an old annotation processor slowing everything, a slow build cache, wrong JVM settings).

### 11 · 📚 References
- Guide to Android app modularization: <https://developer.android.com/topic/modularization>
- Optimize your build speed: <https://developer.android.com/build/optimize-your-build>
- Gradle performance guide: <https://docs.gradle.org/current/userguide/performance.html>
- Now in Android modularization journey: <https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md>
- Cross-link: [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## `api` vs `implementation`

### 1 · In one line
🔴 **Default to `implementation`.** It means "I use this module and it is my own business". `api` means "and everyone who uses me may see it too". Each `api` widens what has to be compiled again after a change.

### 2 · The problem it solves
`:feature:feed` uses `:core:data`, and `:core:data` uses `:core:network`. May the feed use the classes of `:core:network`?

Before 2017 the answer was always yes. A feature could use a networking class because something four levels down happened to need it. Nobody had written that dependency down, so nobody could remove it. And a change at the bottom made everything above compile again, since Gradle had to assume that everyone might be using it.

The two words let you say which you mean:

```kotlin
// core/data/build.gradle.kts
dependencies {
    implementation(project(":core:network"))   // mine; my users do not see it
    api(project(":core:model"))                // my functions return these, so users must see them
}
```

Think of a restaurant. The supplier of the vegetables is `implementation`. The menu is `api`. If the supplier changes, the guests need not be told.

### 3 · Example — a worked ABI leak and its fix

A repository returns the server's class. That one signature forces the build file to say `api`.

```kotlin
// 🔴 The leak. :core:data exposes a network DTO through a public signature.
// core/data/build.gradle.kts
dependencies {
    api(projects.core.network)          // ← the leak: needed because of the signature below
}

// core/data/src/main/kotlin/.../ArticlesRepository.kt
interface ArticlesRepository {
    fun observeArticles(): Flow<List<NetworkArticle>>    // ← a DTO in a public signature
}
```

Now trace the consequence. `:core:network`'s `NetworkArticle` gains one field because the backend added `readingTimeMinutes`:

```text
NetworkArticle changes (ABI change)
  → :core:network's ABI hash changes
  → :core:data's compile classpath changes → :core:data recompiles
  → because of `api`, :core:network is ALSO on every feature's compile classpath
  → :feature:foryou:impl, :feature:bookmarks:impl, :feature:search:impl,
    :feature:topic:impl, :feature:interests:impl, :feature:settings:impl,
    :app  … all recompile.
Result: the server team adds a field, and the entire app compiles again.
```

```kotlin
// 🟢 The fix — two changes, and the leak closes.
// core/data/build.gradle.kts
dependencies {
    api(projects.core.model)                 // ✅ deliberate: Article IS this module's vocabulary
    implementation(projects.core.network)    // ✅ only this module sees the DTOs
    implementation(projects.core.database)
}

// core/network: public, because :core:data must read it. `implementation` above hides it
// from everybody else. (`internal` would hide it from :core:data as well.)
@Serializable
data class NetworkArticle(
    val id: String,
    val title: String,
    @SerialName("reading_time_minutes") val readingTimeMinutes: Int? = null,
)

// core/data — the public signature uses a :core:model type.
interface ArticlesRepository {
    fun observeArticles(): Flow<List<Article>>          // ← domain model, stable
}
internal fun NetworkArticle.asEntity(): ArticleEntity = /* … */
```

```text
NetworkArticle changes again
  → :core:network recompiles
  → :core:data recompiles (it depends on it via `implementation`)
  → what :core:data shows is unchanged (Article didn't change)
  → every :feature:* module: UP-TO-DATE. Nothing else compiles.
Result: two modules instead of nine.
```

(Counted: `:core:network`, `:core:data`, six features and `:app`. In the small test project above, the same switch from `api` to `implementation` changed the count from four to two.)

**A legitimate `api`, for contrast** — from Now in Android's feature-api convention plugin:

```kotlin
class AndroidFeatureApiConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        apply(plugin = "nowinandroid.android.library")
        apply(plugin = "org.jetbrains.kotlin.plugin.serialization")
        dependencies {
            "api"(project(":core:navigation"))   // ✅ correct: NavKey is a SUPERTYPE of the
        }                                        //    public keys this module declares.
    }
}
```

`BookmarksNavKey : NavKey` — a consumer that receives a `BookmarksNavKey` must be able to see `NavKey`. This is the second of the good reasons listed below. This is what a justified `api` looks like: one dependency, on a tiny module, with a written reason.

### 4 · Why it was designed this way
There are two lists of code, and the words affect only one. The **compile classpath** is what the compiler may look at. The **runtime classpath** is what ends up in the app and is there when it runs. A dependency declared with `implementation` is packaged and works at run time; it is just absent from the compile classpath of the modules above you. That gives you two things:

- They cannot use the class by accident, since for their compiler it does not exist.
- A change to it does not alter what they are compiled against, so they need not be compiled again.

There is a third word, `compileOnly`: visible to the compiler and **not packaged**. It is for things that will be there at run time anyway, such as platform stubs, or that are not needed then, such as certain annotations. If you are wrong, the build succeeds and the app crashes with `NoClassDefFoundError`.

### 5 · 🏗️ How it works internally
In Gradle these words are called *configurations*. An AAR is a compiled Android library, as an APK is a compiled app.

| Configuration | Can users of this module see it when compiling? | Is it there when the app runs? | Does a visible change in it reach them? |
|---|---|---|---|
| `api` | ✅ Yes (transitively) | ✅ Yes | ✅ Yes — **wide rebuild** |
| `implementation` | ❌ No | ✅ Yes | ❌ No |
| `compileOnly` | ❌ No; only this module can | ❌ Not because of this line | No |
| `runtimeOnly` | ❌ No | ✅ Yes | n/a |

(A library AAR does not contain its dependencies. It lists them, and the app that uses it brings them in.)

Your users' compiler needs a type in three situations, and these are the good reasons for `api`:

1. The type appears in a **public or protected signature** (parameter, return type, property type).
2. One of your public types **extends or implements** it (a *supertype*).
3. A **public `inline` function** uses it, because that code is copied into the caller.

Everything else — internal fields, private helpers, function bodies — is `implementation`.

### 6 · ⚠️ Caveats & gotchas
- **`api` in a convention plugin is invisible and multiplies.** One `api` in a plugin applied to 30 modules is 30 leaks. Review convention plugins as carefully as public APIs.
- **`compileOnly` failures are runtime failures.** Using `compileOnly` for something actually needed at runtime gives `NoClassDefFoundError` — often only on a code path QA does not hit.
- **A public `inline` function carries hidden dependencies.** Its body is copied into the caller, so it can bring a type along that the caller never declared. In a test with Kotlin 2.4 that compiled without complaint, which is why you should look for it yourself: keep such functions small, or declare the dependency `api`. (The error "public-API inline function cannot access non-public-API" is about something else: using your own `private` or `internal` members in one.)
- **A `const val` is copied into its users.** Changing the value makes them compile again.
- **Adding an optional parameter is a visible change.** Kotlin code that calls the function still compiles, but the compiled function has a new signature, so the callers are compiled again.
- **`api` on an AAR affects your published POM.** For a library, `api` dependencies become `compile`-scope in the POM and are forced on your users; `implementation` becomes `runtime`.
- **Non-transitive R classes** (AGP 8+ default) mean resources are *not* inherited via `api` either — a module must declare a dependency to use another's resources.

### 7 · 🧠 Misconceptions
- **"`api` is needed for transitive dependencies to work at runtime."** No. `implementation` dependencies are on the runtime classpath and are packaged. `api` only affects *compile* visibility.
- **"`implementation` makes the APK smaller."** It does not. Both are packaged; R8 decides what survives. `implementation` affects build time and coupling, not size.
- **"Changing a function body never recompiles consumers."** True, apart from public `inline` functions.
- **"If it compiles with `implementation`, the dependency is correctly declared."** Not necessarily — you may be getting the type from a *different* `api` dependency's transitive closure. `dependencies --configuration debugCompileClasspath` tells you the truth.
- **"`compileOnly` is for optional dependencies."** It is for dependencies *provided by the runtime*. "Optional" usually needs `compileOnly` **plus** a runtime check plus documented behaviour when absent.

### 8 · ✅❌ Pros & cons

| Dimension | `api` | `implementation` | `compileOnly` |
|---|---|---|---|
| Consumer compile classpath | Exposed transitively | Hidden | This module only |
| Incremental build | 🔴 ABI changes cascade | ✅ Cascade stops here | n/a |
| Enforcement | ❌ Consumers can import anything you expose | ✅ Type is unreachable | n/a |
| Packaged | ✅ | ✅ | ❌ |
| Published POM scope (AAR) | `compile` — forced on users | `runtime` | Not published |
| Correct use | Supertypes, public signatures, public inline functions | Everything else (the default) | Annotations, provided APIs |
| Failure mode when wrong | Slow builds, hidden coupling | Compile error (loud, cheap to fix) | 🔴 `NoClassDefFoundError` at runtime |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| `api` — the type is in your public signature or is a supertype of your public type | You "might need it later" | `implementation`; promote when the compiler demands it |
| `api` — a `:core:model` module whose types *are* the vocabulary | A `:core:network` module full of DTOs | `implementation` + map at the boundary |
| `implementation` — the default for everything | The compiler tells you consumers can't see a type | Reconsider the signature first, then `api` |
| `compileOnly` — annotation-only artifacts, provided APIs | Anything needed at runtime | `implementation` |
| `runtimeOnly` — a driver/backend chosen at runtime (e.g. a logging backend) | You reference the type | `implementation` |

### 10 · 🔍 How to observe it
- **List every `api` in the repo:** `rg -n "^\s*api\(" --glob '*.gradle.kts'`. Each one should have a comment that says why.
- **See what a module can actually import:** `./gradlew :feature:search:impl:dependencies --configuration debugCompileClasspath`. Anything unexpected in that tree is an `api` leak somewhere below.
- **Prove the fix:** build once, add a field to a DTO in `:core:network`, run `./gradlew :app:assembleDebug --console=plain`, and count non-`UP-TO-DATE` `compileDebugKotlin` tasks before and after switching `api` → `implementation`.
- **Build Scan timeline** (`--scan`) visualises which tasks ran and what the critical path was; a leak shows as a wide band of feature compiles after an edit in a core module.
- **`./gradlew :app:dependencyInsight --configuration debugCompileClasspath --dependency :core:network`** names the exact module that exposed it.

### 11 · 📚 References
- Gradle `java-library` plugin — `api` vs `implementation` semantics: <https://docs.gradle.org/current/userguide/java_library_plugin.html>
- Android dependency configurations: <https://developer.android.com/build/dependencies>
- Gradle performance / compile avoidance: <https://docs.gradle.org/current/userguide/performance.html>
- Now in Android's justified `api` usage: <https://github.com/android/nowinandroid/blob/main/build-logic/convention/src/main/kotlin/AndroidFeatureApiConventionPlugin.kt>

---

## Dependency direction and layering rules

### 1 · In one line
✅ A rule such as "screens never talk to the network" survives only if breaking it breaks the build.

### 2 · The problem it solves
Every older codebase has an architecture document that is no longer true. It goes wrong the same way each time: a deadline, a "temporary" import, a reviewer looking at the feature and not at the imports. Six months later the database code uses a composable, and nobody can say since when.

Folders do not help. `com.app.ui` and `com.app.data` in one module can use each other freely, because Kotlin has no "private to this package".

So the question is how a rule can defend itself. There are four ways, and they differ in how hard they are to ignore.

### 3 · Example — one rule, four ways

**The rule:** *the domain layer must not depend on Android.*

```kotlin
// (1) 🔒 Strongest: make it impossible. :core:domain is a plain Kotlin module.
// core/domain/build.gradle.kts
plugins { id("org.jetbrains.kotlin.jvm") }        // and NOT com.android.library
dependencies {
    api(project(":core:model"))                   // also a plain Kotlin module
}
// There is no Android on this module's classpath, so `import android.content.Context`
// is a compile error.
```

This raises a question the usual diagrams skip. The use cases need the repositories, but a plain Kotlin module *cannot* depend on `:core:data` if that is an Android library: Gradle stops with "Could not resolve project :core:data", because an Android library offers debug and release versions and a plain module cannot use either. The way out is to turn the arrow round. Declare the interface `ArticlesRepository` in `:core:domain` (or in `:core:model`), and let `:core:data` depend on *it* and provide the implementation. High-level rules then define what they need, and the storage code fulfils it. This is called **dependency inversion**.

It costs an interface and one more thing to connect. Google's own sample does not do it: in Now in Android, `:core:domain` is an Android library that depends on `:core:data`, and the purity of its code is a habit and not a guarantee. Choose inversion when you want fast plain tests of many rules, or plan to share them with other platforms.

```kotlin
// (2) An architecture test with Konsist. Useful before you split modules, and for rules
// that modules cannot express, such as naming.
class ArchitectureTest {

    @Test fun `domain layer has no android dependencies`() {
        Konsist.scopeFromProject()
            .files
            .filter { "/core/domain/" in it.path }
            .assertFalse { file ->
                file.imports.any {
                    it.name.startsWith("android.") || it.name.startsWith("androidx.compose.")
                }
            }
    }

    @Test fun `repositories never return Android types`() {
        Konsist.scopeFromProject()
            .interfaces()
            .withNameEndingWith("Repository")
            .functions()
            .assertFalse { fn ->
                fn.returnType?.name.orEmpty().let {
                    it.startsWith("Cursor") || it.startsWith("Uri") || it.startsWith("LiveData")
                }
            }
    }

    @Test fun `no feature module depends on another feature implementation`() {
        Konsist.scopeFromProject()
            .files
            .filter { "/feature/" in it.path && "/impl/" in it.path }
            .assertFalse { file ->
                val ownFeature = file.path.substringAfter("/feature/").substringBefore('/')
                file.imports.any { import ->
                    import.name.contains(".feature.") &&
                        import.name.contains(".impl.") &&
                        !import.name.contains(".feature.$ownFeature.")
                }
            }
    }
}
```

```kotlin
// (3) A lint rule for something no test can see — e.g. a public MutableStateFlow.
// :lint module, registered via IssueRegistry and applied with lintChecks(project(":lint")).
val PublicMutableStateFlowIssue: Issue = Issue.create(
    id = "PublicMutableStateFlow",
    briefDescription = "MutableStateFlow must not be exposed publicly",
    explanation = "Expose StateFlow via asStateFlow(); a public MutableStateFlow lets any caller write screen state.",
    category = Category.CORRECTNESS,
    priority = 8,
    severity = Severity.ERROR,          // set FATAL to fail release builds
    implementation = Implementation(MutableStateFlowDetector::class.java, Scope.JAVA_FILE_SCOPE),
)
```
(`MutableStateFlowDetector` is the class that walks the code and reports; it is not shown.)

> 🟡 *Not compiled here. The lint API changes between AGP versions, and Konsist is close to a 1.0 release that may rename things. Check both against the version you use.*

```kotlin
// (4) Weakest but quick: a text search in CI, until the real rule is written.
// rg -n "import android\." core/domain/src && exit 1
```

**Choosing:** if the rule can be expressed as "these two modules must not see each other", use Gradle. If it is "this *kind* of declaration is banned", use lint or Konsist. A rule that cannot fail a build is only a wish.

### 4 · Why it was designed this way
Compare them by *when* they complain:

| Mechanism | Fails at | Strength | Cost |
|---|---|---|---|
| Gradle module graph | Configuration/compile time | 🔒 Absolute — an undeclared dependency simply does not compile | Requires actually splitting modules |
| Kotlin `internal` | Compile time | Strong within a module boundary | Useless in a large module |
| Custom lint rule | When lint runs, in the editor or in CI | Strong; can stop a release build | Writing one is real work |
| Architecture test (Konsist, ArchUnit) | When tests run | Medium; a skipped test skips the rule | Cheapest to write |

**Lint** is Android's checker for suspicious code, and you can add your own checks. **Konsist** and **ArchUnit** are libraries for tests that look at the code itself: "no file in this folder imports that". **CI** is the server that builds and tests every change.

Module boundaries are strongest because nothing is being checked. For `:core:database` the name `Composable` does not exist.

### 5 · 🏗️ How it works internally
- **`implementation` vs `api`** decides what lands on a consumer's *compile* classpath. `implementation(project(":core:network"))` puts `:core:network` on the runtime classpath but **not** on consumers' compile classpaths, so a feature module physically cannot type the name `NetworkArticle`. This is the enforcement mechanism, not a convention. (Details in [`api` vs `implementation`](#api-vs-implementation).)
- **`internal`** members are compiled to `public` ones whose names get an unusual suffix (`foo$module_name`), so it is enforced by the *Kotlin compiler* using module metadata, not by the JVM. Java code in the same compilation can still see it, and reflection can always reach it.
- **Custom lint** works on a tree of the parsed code, called UAST, which is the same for Java and Kotlin; a `Detector` with `getApplicableUastTypes()` can flag an import or a call. Registered via an `IssueRegistry` in a separate `com.android.lint` module and consumed with `lintChecks(project(":lint"))`. Now in Android ships exactly this (`:lint` with `DesignSystemDetector` and `TestMethodNameDetector`).
- **Konsist/ArchUnit** parse sources (Konsist) or bytecode (ArchUnit) inside a JUnit test and assert structural predicates.

### 6 · ⚠️ Caveats & gotchas
- **`internal` does not cross the `test` source set boundary in the way people expect** — Kotlin treats a module's test compilation as a "friend", so tests *can* see `internal`. That is intended, but it means a test passing is not evidence that a boundary holds for production consumers.
- **`api` silently undoes Gradle enforcement.** One `api(project(":core:network"))` in a convention plugin puts network types on every feature's compile classpath — and nobody will notice, because everything still compiles.
- **Konsist/ArchUnit tests must actually run in CI.** A rule in `:app:test` that CI skips because it only runs `:app:testDebugUnitTest` on changed modules is a rule that does not exist.
- **Custom lint checks are version-fragile.** They compile against the lint API, which is not stable across AGP majors; budget for maintenance.
- **Enforcement without a documented rationale gets deleted.** Every rule needs a one-line comment saying which failure it prevents, or the next engineer will `@Suppress` it.
- **Java sources in a Kotlin module bypass `internal`** entirely (the mangled name is `public` on the JVM).

### 7 · 🧠 Misconceptions
- **"Package structure enforces layering."** Kotlin has no package-private. `com.app.data.internal.NetworkArticle` is importable from anywhere in the module.
- **"Clean Architecture's dependency rule requires interfaces in the domain layer."** That is one way to invert a dependency. Letting the domain depend on data, as Google's guidance does, works too. You then rely on discipline to keep Android out of it.
- **"ArchUnit is for Java only."** ArchUnit analyses bytecode, so it works on Kotlin — but Kotlin-specific concepts (`internal`, extension functions, `data class`) are clearer in Konsist, which parses Kotlin sources.
- **"If the module graph is acyclic, the architecture is fine."** Acyclic says nothing about *direction*. `:core:database → :feature:profile` is acyclic and catastrophic.

### 8 · ✅❌ Pros & cons

| Dimension | Gradle boundaries | `internal` | Custom lint | Konsist/ArchUnit |
|---|---|---|---|---|
| Enforcement strength | 🔒 Absolute | Strong in small modules | Strong (can be FATAL) | Medium (skippable) |
| Setup cost | High (module split) | Zero | High (UAST detector + tests) | Low (one test file) |
| Build-time cost | ✅ Negative (parallelism) | Zero | Adds a lint task | Adds a test task (seconds) |
| Feedback latency | Compile | Compile | Compile / CI | Test run |
| Expressiveness | Only "who may see whom" | Only "visible outside module" | Anything in the AST | Anything in the source structure |
| Maintenance | Low | Low | 🟠 Breaks on AGP upgrades | Low |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Gradle boundaries — the rule is "X must not see Y" | You have one module and cannot split yet | Konsist test on package paths |
| `internal` — hiding DTOs/entities inside a data module | The module has 300 files | Split the module first |
| Custom lint — banning an API or a declaration shape, repo-wide | The team has no lint ownership | Konsist test |
| Konsist/ArchUnit — naming, structure, import rules | The rule is expressible as a module boundary | Gradle |
| CI grep — 🔺 emergency stopgap only | Anything permanent | Any of the above |

### 10 · 🔍 How to observe it
- **See the real compile classpath:** `./gradlew :feature:search:impl:dependencies --configuration debugCompileClasspath` — anything listed here is something that module can import. Surprises here are `api` leaks.
- **Find who pulled a dependency in:** `./gradlew :app:dependencyInsight --configuration debugRuntimeClasspath --dependency okhttp`.
- **Confirm the module type:** if `:core:domain` has an `android { }` block, `android.jar` is on its classpath and rule (1) above is not in force.
- **Run the rules:** `./gradlew :app:testDebugUnitTest --tests "*ArchitectureTest" lintDebug` in CI (Konsist rules are ordinary tests), on every PR, on the whole project — not only on changed modules.

### 11 · 📚 References
- Gradle Java Library plugin (`api` vs `implementation` semantics): <https://docs.gradle.org/current/userguide/java_library_plugin.html>
- Android dependency configurations: <https://developer.android.com/build/dependencies>
- Custom lint checks: <https://developer.android.com/studio/write/lint>
- Konsist: <https://github.com/LemonAppDev/konsist>
- ArchUnit: <https://www.archunit.org/>
- Kotlin visibility modifiers: <https://kotlinlang.org/docs/visibility-modifiers.html>

---

## Module topologies

### 1 · In one line
🟠 Split by *feature* and keep shared code in small *core* modules. Give a feature a second, tiny module for its public promises only when other features depend on it.

### 2 · The problem it solves
You have decided to split. Where do you cut?

The first idea is nearly always to cut by layer: `:ui`, `:domain`, `:data`. It looks like the diagram in the documentation. Then someone adds "reading time" to the article card. The field goes into `:data`, the model into `:domain`, the text into `:ui`. One small change touched all three modules, all three were compiled in turn, and three teams were asked for a review. You paid for modules and got neither speed nor independence.

The second idea is to cut by feature: `:feed`, `:saved`, `:search`. Now a change to the feed stays in the feed. But each feature needs articles, colours and network code. Either each has its own copy, and they drift apart, or they begin to use each other, and you are back at step 6 of the opening.

So most production apps do both: features on top, and beneath them small shared modules, usually called *core*. The shape of the module graph is its **topology**.

### 3 · Example — the three topologies compared on one change

**Change:** add a "reading time" field shown on the article card in the For You feed.

```text
BY LAYER
:app → :ui → :domain → :data
Files touched: 3 modules (dto+entity+mapper in :data, model in :domain, card in :ui)
Modules recompiled: :data, :domain, :ui, :app  — the whole chain, serially.
PR reviewers: the data owner, the domain owner, the UI owner.

BY FEATURE (no core layer)
:app → :foryou, :bookmarks, :search
Files touched: 1 module — but :bookmarks and :search each have their own copy of ArticleCard.
Modules recompiled: 1. Bug fixed in 1 of 3 copies. Drift.

BY FEATURE + CORE
:app → :feature:foryou:impl → :core:data, :core:ui
Files touched: :core:network (dto), :core:database (entity), :core:model (field),
               :core:data (mapper), :core:ui (card)
Modules recompiled: those five + every module that can see :core:model
                    …but the feature modules recompile IN PARALLEL.
PR reviewers: :core owners + the feature owner. Ownership is explicit.
```

```kotlin
// The mechanism that keeps features acyclic — a feature's api module is almost empty.
// feature/bookmarks/api/src/main/kotlin/.../navigation/BookmarksNavKey.kt  (Now in Android)
@Serializable
object BookmarksNavKey : NavKey
```

```kotlin
// feature/bookmarks/impl — depends on ANOTHER feature's api module, never its impl.
dependencies {
    implementation(projects.core.data)
    implementation(projects.feature.bookmarks.api)
    implementation(projects.feature.topic.api)     // ← cross-feature navigation, no cycle
    testImplementation(projects.core.testing)
}
```

| Topology | Change locality | Parallelism | Duplication risk | Best for |
|---|---|---|---|---|
| **By layer** (`:ui`/`:domain`/`:data`) | ❌ Worst — every change is cross-module | ❌ Chain | Low | Libraries with genuinely layered consumers; small apps |
| **By feature** only | ✅ Best | ✅ Wide | 🔴 High — no shared home | Small apps, or apps with genuinely independent features |
| **Feature + core** | ✅ Good | ✅ Wide | Low | The default for production apps |
| **Feature `:api`/`:impl` + core** | ✅ Good, plus cross-feature isolation | ✅ Widest | Low | Large apps with many cross-feature links |

### 4 · Why it was designed this way
**Now in Android (NIA)** is Google's sample of a large app. It is split by feature with a shared core, and adds one idea: **each feature is two modules**.

```text
:feature:topic:api   — navigation keys and the minimum public contract. Tiny. Stable. Serializable.
:feature:topic:impl  — screens, ViewModels, DI. Depends on :core:*, and on OTHER features' :api only.
```

This works because `:feature:bookmarks:impl` can open a topic by depending on `:feature:topic:api`, which contains little more than a small class naming the destination (`NavKey` is Navigation 3's type for that). It never sees `:feature:topic:impl`. There is no cycle, and a change to the topic *screen* does not recompile bookmarks.

The `:core:*` layer is deliberately **many small modules**, not one `:core`, because everything would wait for a single one, and it would change every day.

### 5 · 🏗️ How it works internally — the real NIA graph

```mermaid
flowchart TD
  app[":app"]

  subgraph features["feature modules"]
    fyi[":feature:foryou:impl"]
    fyia[":feature:foryou:api"]
    bmi[":feature:bookmarks:impl"]
    tpi[":feature:topic:impl"]
    tpa[":feature:topic:api"]
  end

  subgraph cores["core modules"]
    data[":core:data"]
    domain[":core:domain"]
    model[":core:model"]
    storage[":core:database + :core:network"]
    ui[":core:ui + :core:designsystem"]
    nav[":core:navigation"]
  end

  app --> fyi & bmi & tpi
  app --> fyia & tpa
  bmi -->|"navigates to topics"| tpa
  fyi --> tpa
  fyi & bmi & tpi --> data & ui
  fyia & tpa -->|"api: NavKey is their ABI"| nav
  ui --> model
  data --> storage & model
  domain --> data & model
  bl["build-logic (included build)"] -. "convention plugins" .-> app & features & cores
```

Read from the repository in December 2026 (some of it is simplified in the picture):

- `settings.gradle.kts` includes `:app`, `:app-nia-catalog`, `:benchmarks`, 17 `:core:*` modules, six features, five of them as `:api`/`:impl` (`settings` has only `:impl`), `:lint`, `:sync:work`, `:sync:sync-test`, `:ui-test-hilt-manifest`, and `pluginManagement { includeBuild("build-logic") }`.
- `AndroidFeatureApiConventionPlugin` applies the library plugin + `kotlinx.serialization` and adds exactly one dependency: `"api"(project(":core:navigation"))`. That `api` is on purpose: the keys these modules declare implement `NavKey`, so whoever uses a key must be able to see `NavKey`.
- `AndroidFeatureImplConventionPlugin` applies Hilt and adds `implementation` dependencies on `:core:ui`, `:core:designsystem`, lifecycle-compose, and `androidx.navigation3.runtime`. Nothing is `api`.
- `feature/bookmarks/impl/build.gradle.kts` declares `implementation(projects.core.data)`, `implementation(projects.feature.bookmarks.api)` and `implementation(projects.feature.topic.api)` — cross-feature, `api` modules only, no cycle.
- `:core:data` lists `:core:database`, `:core:datastore` and `:core:network` as `api`. So in NIA the features *can* see tables and server classes. It is a sample, not a proof that every line is ideal; this guide recommends `implementation` there.

### 6 · ⚠️ Caveats & gotchas
- **`:core:common` becomes a junk drawer.** Everything lands there, everything depends on it, and it changes daily — putting it on the critical path of every build. Split by *capability* (`:core:datetime`, `:core:result`) and be willing to delete.
- **The `:api`/`:impl` split doubles the module count.** Only worth it when cross-feature navigation is common. It suits NIA because several of its features open each other's screens.
- **A feature `:api` module that grows beyond contracts defeats the purpose.** If `:feature:topic:api` gains a repository interface and models, it becomes a second implementation module and its ABI churns.
- **`:core:ui` vs `:core:designsystem` confusion.** NIA separates them: `designsystem` is theme/atoms with no app knowledge; `ui` has composite components that know about app models. Merging them makes the design system depend on `:core:model`.
- **`projects.core.data` instead of `project(":core:data")`** is a typed form that Gradle generates. It requires `enableFeaturePreview("TYPESAFE_PROJECT_ACCESSORS")`; they are nicer but generate accessors for every project, so very large builds see a configuration cost.
- **Do not mirror your architecture diagram in modules.** `:presentation`/`:domain`/`:data` per feature is 3N modules with 3N build files, and every feature change still touches three of them.

### 7 · 🧠 Misconceptions
- **"By-layer modules enforce Clean Architecture."** They enforce a direction, at the cost of making every change cross-module. The same direction is enforceable inside a feature module with `internal` + Konsist.
- **"NIA is over-engineered for my app."** Its *shape* (`app`/`feature`/`core` + convention plugins) is appropriate at 10 modules. Its *depth* (17 core modules, `:api`/`:impl` everywhere) is a function of its size. Copy the shape, not the count.
- **"Each feature needs its own data module."** Data is usually shared across features; that is why `:core:data` exists. A feature-private data module is right only when nothing else reads that data.
- **"Module count is a quality metric."** It is a cost. The metric is incremental build time and PR review scope.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Change locality | Feature edits stay in one module | Cross-cutting model changes touch `:core:model` and everything downstream |
| Parallelism | Sibling features compile concurrently | Requires `:core:*` to be stable, or everything rebuilds |
| Ownership | One `CODEOWNERS` line per module | `:core:*` needs an owning team or it rots |
| Reuse | `:core:designsystem` is used by all features | The temptation to put everything in core |
| Cross-feature links | `:api` modules make them acyclic | 2× module count for features |
| Onboarding | The graph documents the app | 40 modules is intimidating on day one |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Feature + core — most production apps | <5 screens | One module |
| `:api`/`:impl` per feature — many cross-feature links | Features never navigate to each other | Feature modules + one `:core:navigation` |
| By-layer — you publish a layered SDK | It's an app | Feature + core |
| Feature-private data module — data is truly feature-local | Two features read the same data | `:core:data` |
| A `:core:testing` module with shared fakes | Only one module has tests | `testFixtures` |

### 10 · 🔍 How to observe it
- **Generate the graph:** the `com.vanniktech.dependency.graph.generator` and `dev.iurysouza.modulegraph` Gradle plugins emit Graphviz/Mermaid graphs. NIA's `build-logic` includes a `Graph.kt` helper that produces its module diagrams.
- **Read the graph for depth, not size:** the longest path from `:app` to a leaf is your worst-case serial compile. Three is good; seven is a problem.
- **Find over-central modules:** any module with >70% of all modules depending on it is on everyone's critical path. Its ABI must be frozen or it must be split.
- **`./gradlew projects`** lists the tree; `./gradlew :app:dependencies --configuration debugCompileClasspath` shows the effective graph including transitive `api` leaks.

### 11 · 📚 References
- Android modularization patterns (by-layer vs by-feature): <https://developer.android.com/topic/modularization>
- Now in Android — modularization journey: <https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md>
- Now in Android — `settings.gradle.kts` (the real module list): <https://github.com/android/nowinandroid/blob/main/settings.gradle.kts>
- Now in Android — feature api convention plugin: <https://github.com/android/nowinandroid/blob/main/build-logic/convention/src/main/kotlin/AndroidFeatureApiConventionPlugin.kt>

---

## Cross-feature navigation without cycles

### 1 · In one line
✅ A feature must never depend on another feature's code. Let both know a small *key* that names the destination, and let `:app` connect the key to the screen.

### 2 · The problem it solves
A search result should open the item page. The obvious code is:

```kotlin
// :feature:search
onResultClick = { navigator.navigate(ItemDetailKey(it.id)) }   // but this class is in :feature:item
```

So `:feature:search` lists `:feature:item`. A month later the item page shows "related searches" and needs `:feature:search`. Now Gradle stops with "Circular dependency", as in step 6 of the opening.

The one-way version was already a mistake, although it compiled. The search team could no longer build or test without the item team's code, and each visible change to the item module made search compile again.

Look at what search really needs. It never touches the item *screen*. It needs to say "open item 42".

### 3 · Example — the cycle and all three fixes

```text
🔴 BEFORE — the rejected graph
:app
 ├─► :feature:search ──────► :feature:item
 └─► :feature:item   ──────► :feature:search      ✗ Gradle: circular dependency
```

**Fix 1 — a shared navigation contract module.** Simplest; right when routes are few and stable.

```kotlin
// :core:navigation  (no feature dependencies, ever)
@Serializable data class ItemDetailKey(val itemId: String) : NavKey
@Serializable data class SearchKey(val query: String = "") : NavKey

// :feature:search  →  implementation(projects.core.navigation)
onResultClick = { navigator.navigate(ItemDetailKey(it.id)) }

// :feature:item    →  implementation(projects.core.navigation)
fun EntryProviderScope<NavKey>.itemEntry(navigator: Navigator) {
    entry<ItemDetailKey> { key -> ItemDetailScreen(itemId = key.itemId, onBack = navigator::goBack) }
}
```
```text
🟢 AFTER (Fix 1)
:app ──► :feature:search ──┐
     └─► :feature:item ────┴──► :core:navigation      (acyclic; core knows no features)
```
**Cost:** `:core:navigation` accumulates every route in the app, so it changes whenever any feature adds a screen — and everyone can see it, so everyone compiles again. Fine with 8 features, painful with 40.

**Fix 2 — DI multibindings.** Right when features are plugin-like and `:app` must not enumerate them.

```kotlin
// :core:navigation — the contract is an interface, not a key list.
interface FeatureEntries { fun EntryProviderScope<NavKey>.register(navigator: Navigator) }

// :feature:item — contributes itself.
@Module @InstallIn(SingletonComponent::class)
abstract class ItemNavModule {
    @Binds @IntoSet abstract fun bind(impl: ItemFeatureEntries): FeatureEntries
}

// :app — assembles without naming any feature.
@Composable
fun NiaNavDisplay(entries: Set<@JvmSuppressWildcards FeatureEntries>, navigator: Navigator) {
    NavDisplay(
        backStack = navigator.state.backStack,
        entryProvider = entryProvider { entries.forEach { with(it) { register(navigator) } } },
    )
}
```
(`Navigator` in these examples is a small class of your own that holds the back stack; [chapter 07](07-lifecycle-viewmodel-navigation.md) builds one. `EntryProviderScope`, `entry` and `NavDisplay` come from Navigation 3.)

**Cost:** navigation becomes a runtime graph. If a feature forgets to add itself, the build succeeds, and opening its key throws `IllegalStateException: Unknown screen …`, which is what `entryProvider` does by default. The other two fixes have the same gap in a smaller form: `:app` can forget to call `itemEntry`. A test that opens every key closes it.

This fix answers only *who installs the screens*. The search feature still writes `ItemDetailKey(it.id)`, so the key itself must be in a module that both can see. Keep the keys as in fix 1 or fix 3, and add this on top.

**Fix 3 — a feature-owned `:api` module (Now in Android's approach).** Best for large apps.

```kotlin
// :feature:topic:api — the whole module, essentially.
@Serializable data class TopicNavKey(val topicId: String) : NavKey
fun Navigator.navigateToTopic(topicId: String) = navigate(TopicNavKey(topicId))

// :feature:bookmarks:impl/build.gradle.kts
dependencies {
    implementation(projects.core.data)
    implementation(projects.feature.bookmarks.api)
    implementation(projects.feature.topic.api)      // ← the ONLY cross-feature edge
}

// :feature:bookmarks:impl — uses the contract, never the screen.
fun EntryProviderScope<NavKey>.bookmarksEntry(navigator: Navigator) {
    entry<BookmarksNavKey> {
        BookmarksScreen(onTopicClick = navigator::navigateToTopic)
    }
}
```
```text
🟢 AFTER (Fix 3) — the Now in Android shape
:app ──► :feature:bookmarks:impl ──► :feature:topic:api ──► :core:navigation
     ├─► :feature:topic:impl ──────► :feature:topic:api
     └─► (app depends on every :impl to install their entries)

Editing :feature:topic:impl recompiles ONLY :feature:topic:impl and :app.
:feature:bookmarks:impl is UP-TO-DATE — it never saw the screen.
```

**Cost:** double the module count for features, and the `:api` module must stay disciplined — the moment a repository interface lands in it, it becomes a second implementation module.

### 4 · Why it was designed this way
"There is a destination called *item*, and it takes an id" is a **contract**: a promise without the code behind it. The screen, its ViewModel and its repositories are the **implementation**. Each solution below lets the caller depend on the contract only. They differ in where the contract lives and in who connects it.

`:app` is the **composition root**, the one place that knows every concrete part and puts them together. It depends on all features and none depends on it, so it can make the connection without a cycle.

### 5 · 🏗️ How it works internally
Three shapes, in increasing order of decoupling:

| Fix | Contract lives in | Resolution happens | Feature must know |
|---|---|---|---|
| **1. Core navigation contract** | `:core:navigation` (shared by all) | Compile time — the key type is directly referenced | The key type only |
| **2. Collected by dependency injection** | An interface in `:core:navigation`; each feature adds itself to a set ([chapter 10](10-dependency-injection.md#multibindings)) | At run time, from the set | The keys it opens, kept as in fix 1 or 3 |
| **3. Feature `:api` module** | `:feature:item:api` (owned by the item team) | Compile time — caller depends on the api module | That feature's api module |

Fix 3 is what Now in Android does. The team that owns the item page also owns its key, and there is still no way to reach the screen itself.

### 6 · ⚠️ Caveats & gotchas
- **A one-way feature dependency is still wrong**, even though Gradle accepts it. It couples release cadence, test scope, and rebuild scope.
- **`:core:navigation` becomes a bottleneck under Fix 1.** Every route addition changes its ABI and recompiles every feature. Per-feature `:api` modules, as in Now in Android, limit that to the features that use the key.
- **Multibindings hide missing registrations until runtime.** Mitigate with a startup assertion: `check(entries.size == expectedFeatureCount)` in debug builds.
- **Deep links must be owned somewhere.** With Fix 3 the `:api` module is the natural home for the URI pattern *and* the key, so they cannot drift.
- **Passing complex objects through routes is a mistake regardless of fix.** Pass an id; let the destination load. Route arguments end up in a `Bundle`/`SavedStateHandle` and hit Binder limits.
- **A "shared constants" module of raw route strings** (a naive Fix 3) degrades into a stringly-typed API with no compile-time argument checking. Use typed `@Serializable` keys.
- **Circular *runtime* navigation is fine** — search → item → related search → item. It is only the compile-time module edge that must be acyclic.

### 7 · 🧠 Misconceptions
- **"You need a navigation library to solve this."** You need dependency inversion. A `sealed interface Destination` in a shared module plus a `when` in `:app` solves it with no library.
- **"The app module having all features is a smell."** `:app` is the composition root; knowing every feature is its job. The smell is a *feature* knowing another feature.
- **"Nav3 removed this problem."** Nav3's `NavKey`s are serializable values, which makes contracts nicer, but a key defined in `:feature:item` is still a `:feature:item` type. The module discipline is unchanged.
- **"Multibindings are always better than a shared contract module."** They trade a compile-time error for a runtime absence. For an app with 8 features, Fix 1 or Fix 3 is simpler and safer.

### 8 · ✅❌ Pros & cons

| Dimension | Fix 1 · core contract | Fix 2 · multibindings | Fix 3 · feature `:api` |
|---|---|---|---|
| Is a key you use known to exist? | ✅ Checked by the compiler | ✅ Checked by the compiler | ✅ Checked by the compiler |
| Is its screen registered? | 🟠 Listed in `:app`, easy to see | ❌ Only known at run time | 🟠 Listed in `:app`, easy to see |
| Module count | +1 | +0, besides the home of the keys | +1 per feature |
| Contract ownership | Central team | Each feature | ✅ Each feature |
| Rebuild scope on route change | 🔴 All features | 🟠 That of fix 1 or 3, wherever the keys are | ✅ Consumers of that one `:api` |
| `:app` must enumerate features | Yes | ✅ No | Yes (to install entries) |
| Debuggability | ✅ Easiest | 🟠 Hardest | ✅ Easy |
| Best at | <10 features | Plugin/whitelabel architectures | Large multi-team apps |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| Fix 1 — small app, few stable routes, one team | Route churn recompiles everything | Fix 3 |
| Fix 2 — features are installed/enabled dynamically or per-brand | You value compile-time completeness | Fix 1 or 3 |
| Fix 3 — many features, multiple teams, frequent cross-links | 3 features that never link | Fix 1 |
| Direct feature→feature dependency | 🔴 Never in a multi-team codebase | Any of the above |

### 10 · 🔍 How to observe it
- **Detect the edge before it merges:** a Konsist test asserting no file under `feature/<x>/impl` imports `...feature.<y>.impl` (the third test in [Dependency direction](#dependency-direction-and-layering-rules)).
- **Look at the edges:** `./gradlew :feature:search:impl:dependencies` prints what a module uses. A cycle needs no search: every build fails with the task list from step 6 of the opening.
- **Prove the isolation:** change a line of code in a file in `:feature:topic:impl` and confirm `:feature:bookmarks:impl:compileDebugKotlin` reports `UP-TO-DATE`.
- **Runtime completeness check** (for Fix 2): log `entries.map { it::class.simpleName }` at startup in debug builds and compare against the expected feature list.

### 11 · 📚 References
- Encapsulating navigation (official guidance on hiding destinations behind contracts): <https://developer.android.com/guide/navigation/design/encapsulate>
- Modularization guidance: <https://developer.android.com/topic/modularization>
- Now in Android — feature `:api`/`:impl` split in `settings.gradle.kts`: <https://github.com/android/nowinandroid/blob/main/settings.gradle.kts>
- Now in Android — modularization journey: <https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md>

---

## Convention plugins and build-logic

### 1 · In one line
✅ A convention plugin is build configuration written once and applied by name, so that forty modules do not carry forty copies of it.

> The full treatment of plugins, version catalogs, caching and R8 is in [chapter 16](16-gradle-build-r8-delivery.md). This section covers what you need for modules.

### 2 · The problem it solves
Your four modules each have about sixty lines of the same settings: which Android version to compile against, the lowest version you support, the Java version, test libraries, Compose. At four modules you copy them. At forty, moving `compileSdk` from 36 to 37 is forty edits, and two of them get forgotten.

The old remedy was a `subprojects { … }` block in the top build file, which reached into every module. It makes each module's settings appear out of nowhere, and it stands in the way of newer Gradle features that treat modules separately.

A **convention plugin** is a small Kotlin class with those sixty lines in it. A module then says "I am one of these":

```kotlin
plugins { id("myapp.android.library") }
```

### 3 · Example

```kotlin
// build-logic/convention/src/main/kotlin/AndroidFeatureImplConventionPlugin.kt  (Now in Android, shortened)
class AndroidFeatureImplConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        apply(plugin = "nowinandroid.android.library")   // compose the base library convention
        apply(plugin = "nowinandroid.hilt")

        extensions.configure<LibraryExtension> {
            testOptions.animationsDisabled = true
            configureGradleManagedDevices(this)
        }

        dependencies {
            "implementation"(project(":core:ui"))
            "implementation"(project(":core:designsystem"))
            "implementation"(libs.findLibrary("androidx.lifecycle.runtimeCompose").get())
            "implementation"(libs.findLibrary("androidx.navigation3.runtime").get())
        }
    }
}
```

```kotlin
// What a feature module still has to say. Its own dependencies follow below this.
plugins {
    alias(libs.plugins.nowinandroid.android.feature.impl)
    alias(libs.plugins.nowinandroid.android.library.compose)
}
android { namespace = "com.google.samples.apps.nowinandroid.feature.bookmarks.impl" }
```

Note what this does for the architecture, not just the build: the `api`/`implementation` policy is now enforced in *one file*. Changing `"implementation"` to `"api"` there would leak types into 30 modules — which is exactly why convention plugins deserve API-level review.

### 4 · Why it was designed this way
The plugins live in a small Gradle project of their own, usually a folder named `build-logic`, which the main build includes with `includeBuild("build-logic")`. That is called an included or **composite build**. It is a normal project, so it can have its own dependencies and tests, and only modules that apply a plugin are affected by it.

It is not free of consequences. In a test (Gradle 9.9.4), editing a plugin in `build-logic` threw away the stored configuration cache, and Gradle configured the build again. The compile tasks stayed `UP-TO-DATE`, because their inputs had not changed.

Convention plugins are a **Template Method**: the plugin defines the skeleton (apply plugins, set SDK levels, add common dependencies) and the consuming module supplies the variable parts (namespace, extra dependencies).

### 5 · 🏗️ How it works internally
`pluginManagement { includeBuild("build-logic") }` in `settings.gradle.kts` substitutes the plugin coordinates declared by `build-logic`'s `gradlePlugin { plugins { … } }` block. Plugins are ordinary `Plugin<Project>` classes; `apply(plugin = "…")` composes them, so `nowinandroid.android.feature.impl` can apply `nowinandroid.android.library` and `nowinandroid.hilt` and then add its own dependencies.

### 6 · ⚠️ Caveats & gotchas
- **`build-logic` is a separate build with its own JDK/Kotlin settings.** A mismatch produces confusing "unsupported class file version" errors at configuration time.
- **A convention plugin is a public API for your build.** An `api` dependency added there silently leaks into every consumer (see [`api` vs `implementation`](#api-vs-implementation)).
- **Do not put variant-specific logic in a convention plugin** unless it is genuinely universal — module-specific escape hatches make the plugin a `when` over module names.
- **`buildSrc` is the older place for this code.** Gradle adds it to every module automatically, and its manual warns that a change there leads to all tasks running again. An included build is applied where you ask for it.
- **Version catalog access from a plugin** requires the `libs` extension lookup (`project.extensions.getByType<VersionCatalogsExtension>().named("libs")`); NIA wraps this in a `Project.libs` extension property.

### 7 · 🧠 Misconceptions
- **"Convention plugins speed up builds."** They mainly remove duplication and make policy enforceable. The build-speed win is indirect — they enable the configuration cache and project isolation by removing cross-project configuration.
- **"`buildSrc` and `build-logic` are the same."** They do the same job. `buildSrc` reaches every module whether it wants it or not; an included build reaches the modules that apply its plugins.
- **"Only large projects need them."** They start to pay once you have copied the same block a few times, often around five or six modules.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Duplication | One place per policy | An indirection when reading a module's build |
| Configuration cache | Compatible (unlike `subprojects {}`) | Requires avoiding cross-project access |
| Policy enforcement | `api`/`implementation` decided centrally | A mistake there affects every module |
| Onboarding | A new module is a few lines | You must learn the plugin names |
| Build time | Plugin build is cached and incremental | First build compiles `build-logic` |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| ≥5 modules with shared config | 1–2 modules | Plain build files |
| You need configuration-cache compatibility | — | — |
| Multiple module *kinds* (library, feature, app, jvm) | All modules are identical | One shared plugin |
| Publishing a build policy across repos | Single repo, few modules | `build-logic` in-repo |

### 10 · 🔍 How to observe it
- `./gradlew :feature:bookmarks:impl:dependencies --configuration debugCompileClasspath` reveals everything the convention plugin injected.
- `./gradlew help --scan` separates configuration time from execution time; convention plugins should keep configuration flat as module count grows.
- `./gradlew --configuration-cache assembleDebug` twice — the second run should report "Reusing configuration cache". If it does not, the report names the cause. (Reaching from one project into another is a separate matter: it stands in the way of *Isolated Projects*, a newer mode that configures projects in parallel.)

### 11 · 📚 References
- Now in Android `build-logic` (feature api plugin): <https://github.com/android/nowinandroid/blob/main/build-logic/convention/src/main/kotlin/AndroidFeatureApiConventionPlugin.kt>
- Gradle performance guide: <https://docs.gradle.org/current/userguide/performance.html>
- Deep dive: [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## Measuring modularization's effect

### 1 · In one line
✅ Judge a split by how long you wait after a normal edit. A build from scratch and the number of modules tell you almost nothing.

### 2 · The problem it solves
A team spends three months splitting its app. Somebody asks whether it helped, and runs `./gradlew clean assembleDebug` before and after. It got *slower*: more modules mean more tasks. Yet everyone feels that daily work is faster. Both are true, and the measurement answered a question nobody had. Developers seldom build from scratch. They change one file and press Run.

There is a second trap. Suppose the tasks of a build add up to 200 seconds. If many of them ran side by side, you may have waited 60. What you wait for is the longest chain of tasks that need each other, called the **critical path**. More processor cores do not shorten it. If `:core:model`, `:core:data`, a feature and `:app` must follow one another and take 20 seconds each, no computer finishes in less than 80.

### 3 · Example — a measurement protocol that actually answers the question

```bash
# 0. Warm up: run once, discard. JIT, daemon, and caches must be warm.
./gradlew assembleDebug

# 1. THE metric: incremental build after a realistic edit in a LEAF module.
#    Gradle compares file contents, so changing only the date of a file does nothing.
echo "// bench $(date +%s)" >> feature/bookmarks/impl/src/main/kotlin/.../BookmarksScreen.kt
./gradlew :app:assembleDebug --scan --console=plain

# 2. The visibility test: edit the body of a function in a widely used core module
#    (by hand, or with a comment as here). Features must stay UP-TO-DATE.
echo "// bench $(date +%s)" >> core/data/src/main/kotlin/.../OfflineFirstArticlesRepository.kt
./gradlew :app:assembleDebug --console=plain | grep compileDebugKotlin
#    Expect: :core:data executed, every :feature:* UP-TO-DATE.
#    If features compile again, look for a changed signature or an `api` that shows too much.

# 3. The ABI-change test: edit a public SIGNATURE in the same module.
#    Expect: features DO recompile — but in parallel (check the scan timeline).

# 4. Configuration cost only (no compilation at all):
./gradlew help --profile

# 5. Misconfiguration sweep:
./gradlew assembleDebug   # with the gradle-doctor plugin applied
```

(These commands are for a Unix shell or Git Bash. Remove the test lines afterwards.)

It also helps to know which modules show *other* modules to their users, since that decides how far a change spreads. A short convention plugin can list every `api` edge:

```kotlin
// build-logic/convention/src/main/kotlin/ModuleGraphReportPlugin.kt
// ./gradlew moduleGraphReport  → one line per module, plus every project-to-project `api` edge.
class ModuleGraphReportPlugin : Plugin<Project> {
    override fun apply(target: Project): Unit = with(target) {
        tasks.register("moduleGraphReport") {
            group = "reporting"
            description = "Reports each module's project dependencies, flagging `api` edges."

            // Read plain values now. A task that touches `Project` while it runs
            // makes the build fail when the configuration cache is on.
            val modulePath = target.path
            fun projectDepsOf(configuration: String): List<String> =
                configurations.findByName(configuration)
                    ?.dependencies
                    ?.filterIsInstance<ProjectDependency>()
                    ?.map { it.path }   // ProjectDependency.path — Gradle 8.11+; the old
                    ?.sorted()          // dependencyProject accessor was removed in Gradle 9.
                    ?: emptyList()

            val apiDeps = projectDepsOf("api")
            val implDeps = projectDepsOf("implementation")

            doLast {
                println("$modulePath  api=${apiDeps.size}  implementation=${implDeps.size}")
                apiDeps.forEach {
                    // Every entry here is on the compile classpath of *every* consumer,
                    // transitively. Each one is a potential rebuild cascade.
                    println("    ⚠️  api edge → $it")
                }
            }
        }
        Unit                        // register() returns something; apply() must not
    }
}
```

Run it before and after a refactor. The useful signal is not the absolute count — it is that `api` edges trend to zero everywhere except the two or three modules that genuinely publish types (`:core:model`, `:core:navigation`, feature `:api` modules). An `api` edge *to* a module named `network`, `database` or `datastore` deserves a question.

| What you measured | What it tells you | What it does NOT tell you |
|---|---|---|
| `clean assembleDebug` wall time | CI cold-build cost | Anything about daily developer experience |
| Incremental leaf-module edit | 🟢 The number that matters most | Whether core edits are cheap |
| Incremental core-body edit | Whether ABI avoidance works | Whether the graph is wide |
| Build Scan critical path | Whether more cores would help | Whether tasks are individually slow |
| Sum of task durations | Total CPU work | Wall-clock time under parallelism |
| Configuration time (`help`) | Whether you have too many modules / bad plugins | Compilation cost |

### 4 · Why it was designed this way
Gradle exposes three different views because they answer different questions:

- **`--profile`** — a local HTML report: configuration time, dependency resolution, and task execution sorted by duration. Free, offline, no account.
- **`--scan`** (Develocity Build Scan) — uploads a build report and shows the **timeline with parallelism** and the critical path. This is the only view that tells you whether your graph is wide enough.
- **Build cache / up-to-date reporting** — `--console=plain` output tells you which tasks were `UP-TO-DATE`, `FROM-CACHE`, or executed. This is how you verify ABI avoidance.

### 5 · 🏗️ How it works internally
Build Scans compute the critical path from the task execution graph plus start/end timestamps. `--profile` does not — it reports totals, which is why two builds with identical `--profile` numbers can differ 2× in wall time.

Gradle's **build cache** adds a second axis: a task can be `FROM-CACHE` (someone, possibly CI, already produced this output for these inputs). A remote cache makes fresh clones and CI dramatically faster but does nothing for the module you just edited.

### 6 · ⚠️ Caveats & gotchas
- **Never benchmark with a cold daemon.** The first build after a daemon start includes JVM warm-up; discard it.
- **`touch` is not enough for Kotlin.** Gradle uses content hashing, so a timestamp change is a no-op. Actually modify the file.
- **Build Scans upload build data.** Check your organisation's policy before enabling `--scan` on a proprietary codebase; Develocity can be self-hosted.
- **Machine variance is huge.** Compare medians of ≥5 runs on the same machine and thermal state, not a single before/after.
- **`--offline` changes results.** Gradle then uses only dependencies it has already downloaded. Good for shutting out the network, misleading as a headline number.
- **The build cache can mask a bad graph.** A `FROM-CACHE` build looks fast until you edit the module the cache entry came from.
- **Gradle Enterprise/Develocity is a paid product** for teams; `--profile` and `--console=plain` are free and sufficient for most decisions.

### 7 · 🧠 Misconceptions
- **"Module count correlates with build speed."** It correlates with configuration time. The correlation with *compile* time depends entirely on graph width and ABI narrowness.
- **"Total task time is build time."** Under parallel execution they diverge; the critical path is the *least* you can wait; with too few cores you wait longer.
- **"The build cache removes the need to measure."** It changes what you should measure (cache hit rate becomes a metric of its own) but does not remove it.
- **"`--profile` shows the critical path."** It does not. It shows sorted task durations.
- **"A faster CI build means a faster local build."** CI usually runs clean with a remote cache; local is incremental with a warm daemon. They are different workloads.

### 8 · ✅❌ Pros & cons

| Tool | ✅ Gives you | ❌ Limitation |
|---|---|---|
| `--profile` | Free, offline, configuration + task times | No critical path, no parallelism view |
| `--scan` / Develocity | Critical path, timeline, cache hits, comparison between builds | Uploads data; full features are paid |
| `--console=plain` grep | Exact `UP-TO-DATE`/`FROM-CACHE` per task — the ABI proof | Manual; no timing |
| Module-graph plugins | Visual depth/width; finds over-central modules | Static — no build-time data |
| `gradle-doctor` | Flags known misconfigurations (KAPT, JVM args, cache) | Heuristic, not project-specific |
| `--configuration-cache` reporting | Names what breaks cacheability | Can require build changes to adopt |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| `--scan` — deciding whether to split or merge modules | Data-export policy forbids it | `--profile` + `--console=plain` |
| `--profile` — a quick local check | You need parallelism insight | `--scan` |
| `--console=plain` — verifying an `api` → `implementation` fix | You need timings | `--profile` |
| Module graph plugin — reviewing a proposed split | Judging build speed | Real measurements |
| `gradle-doctor` — onboarding a legacy build | You've already tuned everything | Targeted profiling |

### 10 · 🔍 How to observe it
- `./gradlew :app:assembleDebug --scan` → open the scan → **Timeline → group by project**, and read the critical path length.
- `./gradlew :app:assembleDebug --profile` → `build/reports/profile/*.html`.
- `./gradlew :app:assembleDebug --console=plain | Select-String -Pattern "UP-TO-DATE|FROM-CACHE|Task :.*compile"` (PowerShell) to audit avoidance.
- `./gradlew buildEnvironment` and `./gradlew projects` for plugin and module inventory.
- Track the metric over time: record the incremental-edit build time weekly. A modularization effort with no time series is an opinion.

### 11 · 📚 References
- Optimize your build speed: <https://developer.android.com/build/optimize-your-build>
- Gradle performance guide: <https://docs.gradle.org/current/userguide/performance.html>
- Build Scans: <https://docs.gradle.org/current/userguide/build_scans.html>
- gradle-doctor: <https://github.com/runningcode/gradle-doctor>
- Cross-link: [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## Migration playbook: monolith to modules

### 1 · In one line
✅ Take modules out from the bottom upwards, one at a time, and release after each step.

### 2 · The problem it solves
You inherit an app with one module and 4,000 files. The tempting plan is a branch called "modularization" on which three people do it properly. Meanwhile everyone else keeps changing the same files. After two months the branch cannot be merged, and it is dropped at seventy per cent.

The other common failure is to begin with a feature. A feature uses the network, the database, the theme and the user session, so taking it out drags half the app along.

Both have the same cure: small steps in the right order.

### 3 · Example — the step-4 extraction, concretely

```kotlin
// BEFORE: inside :app, used by 40 files.
@Serializable data class ArticleDto(val id: String, val title: String)

// STEP 4: the same class, moved to :core:network and still public.
// :app keeps compiling, because it lists :core:network for now.

// STEP 6: the repository and the mapper move to :core:data.
// core/data/build.gradle.kts
dependencies {
    api(projects.core.model)                 // callers receive Article
    implementation(projects.core.network)    // ArticleDto stops here
    implementation(projects.core.database)   // ArticleEntity stops here
}
internal fun ArticleDto.asEntity() = ArticleEntity(id = id, title = title)
```

Then delete `:core:network` from the dependencies of `:app` and build. Each error is a file that used the server's class directly. Change those one by one to `Article`. If there are too many for one release, put the line back, fix ten files, release, and repeat: the dependency line is your switch, and the number of errors is your progress.

```kotlin
// Step 9: a test that keeps it that way. `import` is a Kotlin keyword, hence `it`.
@Test fun `only core-network and core-data use DTOs`() {
    Konsist.scopeFromProject()
        .files
        .filterNot { "/core/network/" in it.path || "/core/data/" in it.path }
        .assertFalse { file -> file.imports.any { it.name.endsWith("Dto") } }
}
```

**A useful intermediate state:** if a class is needed by both `:app` and a new module and you cannot yet decide where it belongs, **duplicate it temporarily** with a `// TRACK-MODULARIZATION: converge with X` marker comment (or `@Deprecated("Converge during modularization")`) and a tracking issue. Two copies for two weeks is cheaper than a stalled branch. Do not let it become permanent — the Konsist test in step 9 can assert the `TRACK-MODULARIZATION` marker count is decreasing.

### 4 · Why it was designed this way
A module can be taken out only when everything it uses is already outside, or it would have to point back into `:app`. Plain model classes use nothing, so they go first. Features use everything, so they go last.

And the convention plugins come before the modules, so that each new module starts with a four-line build file.

### 5 · 🏗️ How it works internally — the ordered playbook

| Step | Move | Why this order | Validation gate |
|---|---|---|---|
| **0** | Measure. Record incremental build time for a leaf edit and a core edit. Draw the current package dependency graph. | Without a baseline you cannot claim success, and you will extract the wrong things | A number written down, and a graph |
| **1** | Add `build-logic` with `android.library`, `android.application`, `jvm.library`, `hilt` convention plugins. Apply the application and Hilt ones to the existing `:app`; the others wait for modules. | Every later module gets a 4-line build file | `:app` builds and ships unchanged |
| **2** | Extract `:core:model` — pure Kotlin data classes and value classes, **no Android, no annotations** | It is a leaf; everything else will depend on it | It is a `jvm.library`; `android.jar` is not on its classpath |
| **3** | Extract `:core:common` *narrowly* — dispatcher qualifiers, `Result` helpers, the app-scope annotation. Resist adding anything else. | Needed by every later module | <15 files. If it grows, split it. |
| **4** | Extract `:core:database` and `:core:network` | They use only `:core:model`, and their classes are the ones most often used where they should not be | You have a list of every place in `:app` that names an entity or DTO |
| **5** | Extract `:core:datastore`, `:core:designsystem` | Independent leaves; designsystem must not depend on `:core:model` | Design system compiles with zero app knowledge |
| **6** | Extract `:core:data`, the repositories. `api` for `:core:model`, `implementation` for the rest. Then remove `:core:network` and `:core:database` from the build file of `:app` | Now the DTOs disappear from everyone else's view | Add a field to a DTO: only `:core:network` and `:core:data` compile |
| **7** | Extract `:core:ui` (composite components that know app models) and `:core:navigation` (the `Navigator`/route contract) | Features need both | `:core:ui` depends on `:core:designsystem`, not vice versa |
| **8** | Extract **one low-risk feature** end-to-end (settings is usually ideal). Wire its destination from `:app`. | Proves the whole pattern — DI, navigation, tests — on something that cannot break revenue | The feature's tests pass in its own module; `:app` still assembles |
| **9** | Add architecture tests: no Android in `:core:model`/`:core:domain`, no feature→feature imports, no public `MutableStateFlow` | Locks in what you just built before the next feature regresses it | CI fails on a deliberate violation |
| **10** | Repeat step 8 per feature, highest-churn first (they benefit most from isolated rebuilds) | Compounding build-time returns | Incremental build time improves or you stop and investigate |
| **11** | Delete the old packages from `:app` — `:app` should end as manifest, `Application`, DI root, and navigation host | An `:app` that still contains features is a monolith with extra steps | `:app`'s source set is small |
| **12** | Re-measure against step 0. Publish the numbers. | Justifies the cost; guides the next round | A before/after table |

### 6 · ⚠️ Caveats & gotchas
- **Build time will get worse before it gets better.** Steps 1–5 add modules without removing much from `:app`. Communicate this or the effort loses support at exactly the wrong moment.
- **Do not extract a feature first.** It depends on everything and will drag the whole app with it.
- **Hilt across modules needs planning.** Hilt is the dependency injection library of the next chapter. Each module that uses its annotations needs its code generator, and Android modules with `@AndroidEntryPoint` classes need its Gradle plugin too, so put both in a convention plugin at step 1. See [10 · Dependency Injection](10-dependency-injection.md).
- **Resources are a hidden blocker.** Non-transitive R classes (AGP 8+ default) mean a module cannot see another's resources implicitly; expect a wave of "cannot resolve symbol R.string.x". Migrate resources with the feature that owns them.
- **Manifest merging surprises.** Permissions and `<queries>` declared in a library module merge into the app. Audit after each extraction.
- **Tests that reached into details will break.** That is the boundary at work; let them use the public functions.
- **Feature flags complicate step 8.** Extract the flag *reader* into `:core:data` before extracting a feature that reads flags.

### 7 · 🧠 Misconceptions
- **"We should design the final module graph first."** Design the first three levels. The rest emerges from real dependency pressure; a graph designed up front encodes assumptions you have not tested.
- **"Extract by architectural layer."** That reproduces the by-layer topology and its worst property: every feature change touches every module. Extract *core* by layer, *features* by feature.
- **"Freeze feature work during migration."** Unnecessary and usually fatal to the effort. Each step here is small enough to ship inside a normal release.
- **"Once it's modular, we're done."** Module boundaries decay exactly like layer boundaries. Step 9 is not optional.
- **"A module per team is the goal."** A module per *cohesive unit of change* is the goal; team ownership follows from it, not the reverse.

### 8 · ✅❌ Pros & cons

| Dimension | Incremental (this playbook) | Big-bang rewrite |
|---|---|---|
| Risk | ✅ Each step revertable | 🔴 All-or-nothing |
| Shipping | ✅ Never blocked | 🔴 Feature freeze or permanent conflicts |
| Time to first benefit | Weeks (after step 6) | Months (or never) |
| End-state cleanliness | 🟠 Some compromises persist | ✅ Theoretically cleaner |
| Team morale | ✅ Visible progress each sprint | 🔴 Long silence, then abandonment |
| Learning | ✅ The graph is informed by real pressure | Designed from assumptions |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| An existing app with users and a release cadence | Greenfield | Start with `app`/`feature`/`core` on day one |
| Build time or ownership is a measured problem | "It feels messy" | Fix the mess in place first |
| You can dedicate ~20% capacity for a quarter | You need it done in two weeks | Extract only `:core:model` + `:core:designsystem` |
| The team agrees on the target shape | There's no agreement | Get agreement; a half-modularized app is the worst state |

### 10 · 🔍 How to observe it
- **The gate for every step:** `./gradlew :app:assembleDebug` still succeeds *and* the app still ships. If a step cannot ship, it is too big — split it.
- **Track the metric weekly:** incremental build time after a leaf edit, and after a `:core:data` body edit. Both should trend down; if the second does not, you have an `api` leak.
- **Watch `:app`'s source count shrink:** `(Get-ChildItem app/src -Recurse -Filter *.kt).Count` per step. Flat means you are adding modules without removing monolith.
- **Check the graph's depth after each extraction** with a module-graph plugin; if the longest path from `:app` grows past ~4, you are building a chain.
- **Confirm the boundary held:** after step 6, `./gradlew :app:dependencies --configuration debugCompileClasspath` must not list anything that lets `:app` name a DTO.

### 11 · 📚 References
- Android modularization guidance: <https://developer.android.com/topic/modularization>
- Now in Android modularization journey (the target shape, documented step by step): <https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md>
- Now in Android architecture journey: <https://github.com/android/nowinandroid/blob/main/docs/ArchitectureLearningJourney.md>
- Optimize your build speed: <https://developer.android.com/build/optimize-your-build>

---

## Dynamic feature modules and Play Feature Delivery

### 1 · In one line
🟠 Google Play can leave a module out of the first download and fetch it when the user needs it. This is worth its considerable trouble only for something large that few people use.

### 2 · The problem it solves
Your shopping app has a "try it in your room" camera feature. Its code and 3D parts take 40 MB, and one user in fifty opens it. The other forty-nine download it too.

A normal feature module does not change that: all library modules end up in the same app. A **dynamic feature module** is different. When you upload an **Android App Bundle**, Play builds a *base* APK and extra *split* APKs from it, and it can hold one split back until your code asks for it.

The price is that the feature may not be there. Every entrance to it needs a "downloading…" state, an error state and a retry.

### 3 · Example

```kotlin
// 🔴 Wrong — assumes the module is present, and reaches it by name.
fun openArTryOn(context: Context) {
    val intent = Intent().setClassName(context, "com.example.ar.ArActivity")
    context.startActivity(intent)     // ActivityNotFoundException until installed;
}                                     // ClassNotFoundException even after, without SplitCompat
```

```kotlin
// 🟢 Right — request, observe, handle every terminal state, then navigate.
class ArFeatureLauncher @Inject constructor(
    private val splitInstallManager: SplitInstallManager,
) {
    fun launch(activity: Activity, onState: (ArInstallState) -> Unit) {
        if (MODULE in splitInstallManager.installedModules) {
            onState(ArInstallState.Ready); return
        }
        val request = SplitInstallRequest.newBuilder().addModule(MODULE).build()
        var sessionId = 0
        lateinit var listener: SplitInstallStateUpdatedListener
        listener = SplitInstallStateUpdatedListener { state ->
            if (state.sessionId() != sessionId) return@SplitInstallStateUpdatedListener
            when (state.status()) {
                SplitInstallSessionStatus.DOWNLOADING ->
                    onState(ArInstallState.Downloading(state.bytesDownloaded(), state.totalBytesToDownload()))
                SplitInstallSessionStatus.REQUIRES_USER_CONFIRMATION ->
                    splitInstallManager.startConfirmationDialogForResult(state, activity, REQUEST_CODE)
                SplitInstallSessionStatus.INSTALLED -> {
                    splitInstallManager.unregisterListener(listener)
                    onState(ArInstallState.Ready)
                }
                SplitInstallSessionStatus.FAILED -> {
                    splitInstallManager.unregisterListener(listener)
                    onState(ArInstallState.Failed(state.errorCode()))   // NETWORK_ERROR, INSUFFICIENT_STORAGE…
                }
                SplitInstallSessionStatus.CANCELED -> {
                    splitInstallManager.unregisterListener(listener)
                    onState(ArInstallState.Cancelled)
                }
                else -> Unit
            }
        }
        splitInstallManager.registerListener(listener)
        splitInstallManager.startInstall(request)
            .addOnSuccessListener { id -> sessionId = id }
            .addOnFailureListener { error ->
                splitInstallManager.unregisterListener(listener)
                val code = (error as? SplitInstallException)?.errorCode ?: -1
                onState(ArInstallState.Failed(code))
            }
    }
    private companion object { const val MODULE = "ar_try_on"; const val REQUEST_CODE = 9001 }
}
```

```kotlin
// 🟢 In the base app's Application: SplitCompat.install(this) in attachBaseContext. And in the module:
class ArActivity : AppCompatActivity() {
    override fun attachBaseContext(base: Context) {
        super.attachBaseContext(base)
        SplitCompat.installActivity(this)
    }
}
```
The library is `com.google.android.play:feature-delivery` (2.1.0 in December 2026), with a `-ktx` version for coroutines. The older all-in-one `com.google.android.play:core` should not be used. If the screen can close during the download, also unregister the listener there; this example leaves that out.

**Architecture consequence:** the calling feature must depend only on a *contract* (`ArFeatureLauncher` + an interface for the entry point), never on the dynamic module's classes — the same dependency-inversion move as [cross-feature navigation](#cross-feature-navigation-without-cycles), now with a runtime-absence case added.

### 4 · Why it was designed this way
The Android App Bundle moved APK generation to Play. Play generates a **base APK** plus **split APKs** and installs only the ones a given device/session needs. Feature splits reuse the same `PackageManager` split mechanism as ABI and density splits, which is why they can be installed into a running app without a full reinstall.

Delivery modes exist because "when is this needed" has different answers:

| Mode | In the module's manifest, inside `<dist:delivery>` | Installed | Use for |
|---|---|---|---|
| **Install-time** (default) | `<dist:install-time/>` | With the app; can be `removable` later | Code you want split for build/ownership reasons but not download deferral |
| **On-demand** | `<dist:on-demand/>` | When your code requests it | Rare, large features |
| **Conditional** | `<dist:install-time>` containing `<dist:conditions>` (lowest API level, device feature, country) | At install, if conditions match | Hardware-gated (AR/camera) or region-specific features |

🔴 You may still see an "instant" mode in older guides. Google Play Instant was shut down in December 2025. "Fast-follow", a download that starts right after installation, exists for *asset packs* (large files such as game levels, through Play Asset Delivery), not for feature modules.

### 5 · 🏗️ How it works internally
A dynamic feature module applies `com.android.dynamic-feature` and **depends on the base app in reverse**: the `:app` module declares `dynamicFeatures = setOf(":feature:ar_try_on")`, and the feature module declares `implementation(project(":app"))`. The arrow is the reverse of a normal feature module. This is why dynamic features cannot be consumed by library modules and why they cannot be shared between two apps.

At runtime:

1. `SplitInstallManager.startInstall(request)` returns a session id; you observe a `SplitInstallStateUpdatedListener` for `PENDING → DOWNLOADING → INSTALLING → INSTALLED`, plus `REQUIRES_USER_CONFIRMATION`, which according to the documentation is seen mostly when the app was not installed through Google Play.
2. Play downloads the split and `PackageManager` adds it to the app's split list.
3. **The already-running process does not automatically see the new code or resources.** `ClassLoader` and `Resources` were created at process start. `SplitCompat.install(context)` patches the running `ClassLoader`'s dex path and the `AssetManager` so newly-installed splits become visible without a restart. This takes two calls: one for the app (`SplitCompatApplication`, or `SplitCompat.install(this)` in your own `Application.attachBaseContext`), and `SplitCompat.installActivity(this)` in each Activity of the module.
4. Only after that can you reflectively/indirectly reach the feature's entry point.

The `Context` split problem is the sharp edge: an `Activity` in a dynamically-installed module gets resources through a `Context` that must have been patched. Miss it and you get `Resources.NotFoundException` on a device that "definitely has the module installed".

### 6 · ⚠️ Caveats & gotchas
- **Pressing Run in Android Studio does not test the download.** Build the bundle and use `bundletool build-apks --local-testing`; the library then installs splits from the phone's own storage. Before release, also test the real thing with internal app sharing or an internal test track.
- **`SplitCompat` is needed twice:** once in the `Application`, and again in each Activity of the module. The second does not work without the first.
- **The name you request is the last part of the module's path.** For `:feature:ar_try_on` it is `ar_try_on`.
- **Resources are the most common failure.** A layout inflating a drawable from the split, from a `Context` that was not patched, throws at runtime on a device where the module *is* installed.
- **Dependency inversion is mandatory, not optional.** The base cannot reference the module's classes at compile time, so entry must go through reflection, an intent, or a DI-provided interface implemented by the split.
- **Android does not take in everything at once.** For some time after the download (the documentation says days, in some cases) the system does not apply new manifest entries from the module, and system UI such as notifications cannot use its resources. Put a notification icon in the base module.
- **Deferred installs are silent.** `deferredInstall` schedules for a later idle moment with no progress and no completion signal you can await.
- **Uninstall is deferred too.** `deferredUninstall` does not free space immediately.
- **Manifests are merged.** What a feature module declares, including permissions, ends up in the merged manifest of the app.
- **Crash reporting and ANR attribution get harder** — stack traces reference classes not present in the base build's mapping unless you upload mappings for every split.

### 7 · 🧠 Misconceptions
- **"Dynamic features reduce APK size."** They reduce the **initial download**. For a user who later installs every module, the total is the same or larger. Measure with the Play Console's size report, not the AAB file size.
- **"Modularization requires dynamic features."** Completely separate. A `com.android.library` feature module gives you all the build and ownership benefits with none of the runtime tax.
- **"Install-time delivery is pointless."** It is the safe default and still allows `removable="true"` for later removal, and it lets you *start* with the module structure and switch to on-demand once the runtime path is proven.
- **"Once installed, the module just works."** Not in the already-running process, without `SplitCompat`.
- **"R8 handles splits automatically."** Shrinking runs across the bundle, but keep rules and mapping files need attention per split, and reflective entry points need explicit keeps.

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Initial download | Genuinely smaller — the entire point | No saving for users who install the module; the total may be larger |
| Install conversion | Measurable for large apps | Irrelevant for a 15 MB app |
| Build | Same as any module | 🟠 Reverse dependency (`:feature → :app`) blocks library reuse |
| Runtime | Conditional delivery gates hardware features cleanly | Install API, listeners, error codes, user confirmation flow |
| Testing | Local testing mode in bundletool | 🟠 Extra steps for each try; the real path needs a Play test track |
| Code structure | Forces clean entry-point contracts | Reflection or DI indirection at every boundary |
| Observability | — | Crash symbolication and mapping per split |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| A feature is >10 MB and used by a minority | App is small; the win is <5% of download | R8 + resource shrinking + WebP/AVIF assets |
| Hardware-gated (AR, ML models) → conditional delivery | Every user needs the feature | Install-time delivery or a plain library module |
| Region/locale-specific flows | The team cannot take on the extra testing | Regular modules, with on-demand *asset* packs for large media |
| Large ML models / media | It's code you could shrink instead | Play Asset Delivery for assets specifically |

### 10 · 🔍 How to observe it
- **See real split sizes:** Play Console → App bundle explorer → download size per device configuration. `bundletool build-apks --connected-device` + `get-size total` reproduces it locally.
- **List installed splits at runtime:** `splitInstallManager.installedModules`, or `adb shell pm dump <package> | grep -i split`.
- **Verify `SplitCompat`:** deliberately load a drawable from the split in a non-patched `Context` in a debug build; it should throw, proving your patched path is what makes it work.
- **Test the failure path:** `FakeSplitInstallManagerFactory.create(context)` gives a stand-in whose `setShouldNetworkError(true)` makes the next request fail as if the network were gone.
- **`adb shell dumpsys package <package>`** shows `splits=[base, config.xxhdpi, ar_try_on]`.

### 11 · 📚 References
- Play Feature Delivery overview: <https://developer.android.com/guide/playcore/feature-delivery>
- On-demand delivery (`SplitInstallManager` flow): <https://developer.android.com/guide/playcore/feature-delivery/on-demand>
- Install-time delivery: <https://developer.android.com/guide/playcore/feature-delivery/install-time>
- Conditional delivery: <https://developer.android.com/guide/playcore/feature-delivery/conditional>
- `SplitInstallManager` reference: <https://developer.android.com/reference/com/google/android/play/core/splitinstall/SplitInstallManager>
- `SplitCompat` reference: <https://developer.android.com/reference/com/google/android/play/core/splitcompat/SplitCompat>
- Android App Bundle: <https://developer.android.com/guide/app-bundle>

---

## MVVM vs MVI at scale

### 1 · In one line
🟠 Both keep state flowing one way. MVI also sends every change through one function, which makes the order of changes visible and testable. That costs more code for every action, so use it where the order really is the problem.

### 2 · The problem it solves
**Part 4 is about choosing between designs**, and assumes you have built a few screens.

Type "ko" in a search field and then, quickly, "kotlin". The request for "ko" is slow and its answer arrives *last*. The field says "kotlin" and the list shows results for "ko".

Nothing crashed and each line of code was right. Two pieces of work updated the same state, and the older one won. As a ViewModel collects more work running at the same time, this kind of fault becomes common.

`_state.update { }` does not prevent it. It makes sure two updates cannot damage each other, but it does not say which one should come last.

There are two answers. In **MVVM** (Model–View–ViewModel, the style used so far in this chapter), you cancel the old search when a new one begins. In **MVI** (Model–View–Intent), every change becomes a message, and one function decides what each message does to the state:

### 3 · Example

```kotlin
// 🔴 Wrong — MVVM with independently mutable fields. This is not UDF.
class SearchViewModel(private val repo: SearchRepository) : ViewModel() {
    val query = MutableStateFlow("")            // public + mutable: the UI writes state
    val results = MutableStateFlow(emptyList<Article>())
    val isLoading = MutableStateFlow(false)

    fun search(q: String) = viewModelScope.launch {
        isLoading.value = true
        results.value = repo.search(q)          // slow response overwrites a newer one
        isLoading.value = false                 // three separate emissions, three frames
    }
}
```

```kotlin
// 🟢 Right (a): MVVM with one state object. A new query cancels the old search.
class SearchViewModel(private val repo: SearchRepository) : ViewModel() {
    private val _state = MutableStateFlow(SearchUiState())
    val state: StateFlow<SearchUiState> = _state.asStateFlow()      // read-only to the UI

    private val queries = MutableStateFlow("")

    init {
        viewModelScope.launch {
            queries.collectLatest { q ->                            // a new query cancels all of this
                if (q.isBlank()) {
                    _state.update { it.copy(results = emptyList(), refresh = Refresh.Idle) }
                    return@collectLatest
                }
                delay(300)                                          // wait for a pause in typing
                _state.update { it.copy(refresh = Refresh.Running) }   // old results stay visible
                try {
                    val rows = repo.search(q)
                    _state.update { it.copy(results = rows, refresh = Refresh.Idle) }
                } catch (e: CancellationException) {
                    throw e                                         // a newer query took over
                } catch (e: Exception) {
                    _state.update { it.copy(refresh = Refresh.Failed(e.message ?: "Search failed")) }
                }
            }
        }
    }

    fun onQueryChange(q: String) {
        queries.value = q
        _state.update { it.copy(query = q) }
    }
}
```

`collectLatest` cancels the block when a new value arrives, so "the newest wins" follows from the structure of the code. `flatMapLatest` and `mapLatest` do the same for flows. **Most ordering bugs blamed on MVVM are a missing `…Latest`, and need no reducer.** Two details matter. The `delay` is *inside* the block. With `debounce(300)` before it, the old search would go on for another 300 ms after the user typed, and its answer could still appear under the new query. And `repo.search` must be a suspending call that stops when cancelled. (While a new search runs, the list still shows the results of the previous one. If that could mislead, show them dimmed.)

```kotlin
// 🟢 Right (b) — MVI when you genuinely need replayable transitions.
sealed interface SearchAction {
    data class QueryChanged(val q: String) : SearchAction
    data class ResultsLoaded(val q: String, val rows: List<Article>) : SearchAction
    data class LoadFailed(val q: String, val reason: String) : SearchAction
}

// Pure: no IO, no clock, no analytics. Effects are returned as data.
fun reduce(state: SearchUiState, action: SearchAction): Pair<SearchUiState, List<SearchEffect>> =
    when (action) {
        is SearchAction.QueryChanged ->
            state.copy(query = action.q, refresh = Refresh.Running) to listOf(SearchEffect.Search(action.q))
        is SearchAction.ResultsLoaded ->
            // Stale-response guard is now explicit and unit-testable.
            if (action.q != state.query) state to emptyList()
            else state.copy(results = action.rows, refresh = Refresh.Idle) to emptyList()
        is SearchAction.LoadFailed ->
            if (action.q != state.query) state to emptyList()       // an old failure is old news too
            else state.copy(refresh = Refresh.Failed(action.reason)) to listOf(SearchEffect.LogFailure(action.reason))
    }
```

The stale-response guard (`action.q != state.query`) is the concrete thing MVI buys: it is a *testable line* rather than an emergent property of operator choice.

#### Step-by-Step Dry Run: UDF State-Reduction Loop Under Out-of-Order Network Responses

Follow the reducer through the search from the beginning of this section. "ko" takes 400 ms to answer, "kotlin" takes 150 ms.

| Time | Action | State afterwards | Effect |
|---|---|---|---|
| 0 ms | `QueryChanged("ko")` | `query="ko"`, no results, running | `Search("ko")` |
| 100 ms | `QueryChanged("kotlin")` | `query="kotlin"`, no results, running | `Search("kotlin")` |
| 250 ms | `ResultsLoaded("kotlin", [A1, A2])` | `results=[A1, A2]`, idle | none |
| 400 ms | `ResultsLoaded("ko", [Old1, Old2])` | **unchanged**, because `"ko" != "kotlin"` | none |

In version (a) the same typing goes differently. The pause after "ko" was only 100 ms and the code waits 300, so "ko" is never sent; the only request leaves at 400 ms and its answer arrives at 550 ms. If the user pauses longer, "ko" is sent and then cancelled when "kotlin" follows. Both versions end in the right state. One prevents the late answer, the other recognises and ignores it. (The reducer compares the query text. If the user types "a", then "b", then "a" again, an answer to the *first* "a" passes the check. Give each request a number and compare that, if it matters.)

### 4 · Why it was designed this way
The idea comes from web programming (Elm and Redux). The one function is called a **reducer**: it takes the current state and an action and returns the new state. It must be **pure**, which means that its result depends on its inputs only and it does nothing else: no network, no clock, no logging. Purity makes two things possible:

- **Replay.** The first state and the list of actions give you back any later state exactly. That fails as soon as `reduce` reads the clock.
- **Testing with made-up sequences.** Feed it random actions and check that some rule always holds.

The cost is that work such as a request cannot be done in the reducer. It returns a description of it, an **effect**, and other code carries that out. This detour is what people mean by the ceremony of MVI.

### 5 · 🏗️ How it works internally
The libraries differ in where the loop lives:

| Library | Runtime model | Notable mechanic |
|---|---|---|
| **Orbit MVI** | Coroutine-based container with `intent { reduce { } }` blocks | Each `reduce` is atomic. The work inside two intents can still finish in either order |
| **MVIKotlin** | Store with `Executor` + `Reducer` + `Bootstrapper` | Explicitly separates "what triggers work" (bootstrapper) from "what changes state" (reducer); has time-travel tooling |
| **Mobius** (Spotify) | `Update` function returns `Next<Model, Effect>`; effect handlers are separate | The purest of the three — the update function *cannot* perform IO because it returns effects as data |
| **Circuit** (Slack) | Compose-runtime presenters: `@Composable fun present(): UiState` | State production is a composition; `rememberRetained` handles config change; screens are navigable values |
| **Molecule** (Cash App) | Runs the Compose runtime off-screen to turn `@Composable` state logic into a `StateFlow` | You write state production in Compose idioms (`remember`, `LaunchedEffect`) and consume a `Flow` |

Circuit and Molecule take a different road. They have no reducer; a composable function computes the state, and it runs again when something it read has changed. This is elegant, and every state change now runs a composition, so measure before using it for something that changes many times a second.

### 6 · ⚠️ Caveats & gotchas
- **A reducer with any hidden side effect is not a reducer.** `analytics.track()`, `System.currentTimeMillis()`, `UUID.randomUUID()` inside `reduce` all break replay and make tests order-dependent. Pass the clock/id as part of the action.
- **MVI does not remove races; it relocates them.** Two effects completing out of order still produce two actions in arbitrary order. You still need the check on `action.q`.
- **Framework lock-in is real.** Orbit/MVIKotlin/Mobius each impose their own testing DSL; migrating 60 screens off one is a quarter of work.
- **Molecule runs the Compose runtime.** Every state change is a composition pass. Fine for a screen; measure before using it for a 60 Hz sensor stream.
- **Circuit changes your navigation model** (screens are serializable values held by the presenter layer). Adopting it is an architecture decision, not a state-management one.
- **`_state.update { }` may run its block more than once.** It computes the new value, and if another thread changed the state meanwhile it tries again (a compare-and-set loop). So do nothing in it except compute the value.

### 7 · 🧠 Misconceptions
- **"MVI is more testable."** Both are testable. MVI makes the *transition function* testable in isolation without coroutines; MVVM tests need a `TestDispatcher`. That is a convenience difference, not a capability difference.
- **"MVVM can't do UDF."** It can, and the "Right (a)" example above does: private mutable state, public read-only `StateFlow`, one mutation point.
- **"Sealed `UiState` means we're doing MVI."** No. MVI is defined by the single pure transition function, not by the state type.
- **"Time-travel debugging is a standard MVI benefit."** It requires purity you probably do not have, plus tooling most teams never wire up. Do not justify adoption with a feature you will not use.

### 8 · ✅❌ Pros & cons

| Dimension | MVVM + `StateFlow` | MVI (reducer + effects) |
|---|---|---|
| Files per screen | 2–3 (ViewModel, UiState, Route) | 5–7 (+ Action, Effect, Reducer, Store/Container) |
| Ordering guarantees | From operator choice (`flatMapLatest`) — implicit | From a single queue — explicit and testable |
| Replayability | No | ✅ if reducers are genuinely pure |
| Onboarding cost | Near zero for Android devs | Days; the effect indirection is the confusing part |
| Runtime cost | One `StateFlow` | Action allocation per interaction + effect dispatch |
| Refactor friction | Add a field | Add an action, a reducer branch, and possibly an effect |
| Best fit | 90% of screens | Screens with many concurrent, order-sensitive inputs |

### 9 · 🎯 When to use / avoid

| Use when | Avoid when | Use instead |
|---|---|---|
| MVVM + one atomic state + `flatMapLatest` | You have measured ordering bugs that operators can't fix | MVI reducer |
| MVI — many concurrent inputs (real-time collab, multiplayer, complex forms) | A CRUD list screen | MVVM |
| Circuit — you want screens-as-values and Compose-native presenters | You're not ready to change navigation | Nav3 + MVVM |
| Molecule — you like Compose idioms for state, need a `Flow` out | Very high emission frequency | Plain flow operators |
| A framework the team already uses everywhere | Greenfield, no measured pain | Start MVVM; migrate a screen if it hurts |

### 10 · 🔍 How to observe it
- **Prove you have an ordering bug before adopting MVI:** log `(action, stateBefore, stateAfter, timestamp)` for a week and look for a state whose `after` is older data than its `before`. If you cannot find one, MVI is solving a problem you do not have.
- **Property-test the reducer:** generate random action sequences, assert invariants (e.g. `refresh == Running` implies a pending effect exists).
- **Detect impure reducers mechanically:** a Konsist/ArchUnit rule that files matching `*Reducer.kt` may not import `android.*`, `java.time.Clock`, `kotlin.random`, or your analytics package.
- **Measure Molecule/Circuit overhead** before rolling out: put `trace("present") { … }` around the presenter's work, read its count and duration with `TraceSectionMetric` in a Macrobenchmark, and look at frame times beside it ([chapter 14](14-performance-and-memory.md)).

### 11 · 📚 References
- Orbit MVI: <https://orbit-mvi.org/>
- MVIKotlin: <https://arkivanov.github.io/MVIKotlin/>
- Mobius (Spotify): <https://github.com/spotify/mobius>
- Circuit (Slack): <https://slackhq.github.io/circuit/>
- Molecule (Cash App): <https://github.com/cashapp/molecule>
- Introductory treatment of these patterns: [sibling guide · 06 Architectural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md#mvi-model-view-intent)

---

## Architecture anti-patterns

### 1 · In one line
🔴 Nearly every architecture mistake is one of two: something is kept for the wrong length of time, or something knows about a part it should not know.

### 2 · The problem it solves
None of these mistakes looks foolish on the day it is made. Calling the network from a composable is the shortest way to a working screen. A `Context` in a use case saves you a class. The cost comes later and lands on somebody else: a test that cannot be written, a change here that breaks something there.

When you review code, or inherit it, two questions find most of them. *How long does this object live, and is that right for what it holds?* *Who does this class know about, and should it?*

### 3 · Example — the two most expensive ones, with fixes

```kotlin
// 🔴 Public MutableStateFlow — UDF is gone; any caller is now a writer.
class ProfileViewModel : ViewModel() {
    val uiState = MutableStateFlow(ProfileUiState())      // public and mutable
}
// Somewhere else, six months later:
profileViewModel.uiState.value = profileViewModel.uiState.value.copy(isPremium = true)
// Now nobody can say who set isPremium, and the next update from the repository overwrites it.
```

```kotlin
// 🟢 One place that changes the state; the types enforce it.
class ProfileViewModel @Inject constructor(
    private val repository: ProfileRepository,
) : ViewModel() {
    private val _uiState = MutableStateFlow(ProfileUiState())
    val uiState: StateFlow<ProfileUiState> = _uiState.asStateFlow()

    fun onPremiumUpgraded() = viewModelScope.launch {
        repository.upgradeToPremium()          // writes to the SSoT; the flow below re-emits
    }

    init {
        repository.observeProfile()
            .onEach { profile -> _uiState.update { it.copy(profile = profile) } }
            .launchIn(viewModelScope)
    }
}
```

```kotlin
// 🔴 Context in the domain layer — kills JVM tests, KMP portability, and leaks if it's an Activity.
class GetCheckoutErrorUseCase(private val context: Context) {
    operator fun invoke(cart: Cart): String =
        if (cart.isEmpty()) context.getString(R.string.cart_empty) else ""
}
```

```kotlin
// 🟢 Return a typed reason; the UI owns strings, plurals, and locale.
sealed interface CheckoutBlock {
    data object EmptyCart : CheckoutBlock
    data class OverLimit(val limit: Money) : CheckoutBlock
}

class GetCheckoutBlockUseCase {
    operator fun invoke(cart: Cart, account: Account): CheckoutBlock? = when {
        cart.isEmpty()            -> CheckoutBlock.EmptyCart
        cart.total > account.limit -> CheckoutBlock.OverLimit(account.limit)
        else                      -> null
    }
}

// In the UI layer only:
@Composable
fun CheckoutBlock.message(): String = when (this) {
    CheckoutBlock.EmptyCart -> stringResource(R.string.cart_empty)
    is CheckoutBlock.OverLimit -> stringResource(R.string.over_limit, limit.format())
}
```

### 4 · Why it was designed this way
Nobody designs these. They are what you get by always choosing the quickest way to make today's screen work. So do not only correct the code: ask what made the shortcut attractive. If a colleague puts logic into a composable because creating a ViewModel takes four files, the four files are part of the problem.

### 5 · 🏗️ How it works internally — the catalogue

| Anti-pattern | The actual mechanism that bites | Symptom in production | Fix |
|---|---|---|---|
| **God ViewModel** (15 deps, 900 lines) | Every dependency is a reason to change; tests need 15 fakes | Merge conflicts on every PR; nobody dares touch it | Split by *screen section* into sub-state-holders; extract multi-repo rules into use cases |
| **Business logic in a Composable** | A composable runs again whenever its state changes, in no fixed order, and may be skipped | Duplicate network calls; logic that runs 4× per frame | Move to the state holder; Composables read state and emit events only |
| **Business logic in an Activity** | The Activity is destroyed on rotation and gone on process death | State loss; leaked coroutines started in `onCreate` | ViewModel + repository |
| **`Context` in the domain layer** | `Context` is Android-only and lifecycle-bound; it defeats JVM tests and KMP, and holding an `Activity` context leaks the window | Slow Robolectric tests; leaks flagged by LeakCanary | Return typed values (`Reason.OverLimit(limit)`); resolve strings in the UI |
| **Repository returning `Cursor`/`Uri`/`LiveData`** | Forces every consumer onto the Android runtime and couples them to a cursor's lifetime | Cannot unit-test; cursor leaks | Return `Flow<DomainModel>` |
| **Interface for every class with one impl** | One more file and one more binding per class; "go to declaration" lands on the interface | Slower to read, slower to build | Inject the concrete class; extract an interface when a *second* implementation appears |
| **`EventBus` / global `SharedFlow` bus** 🔴 | Producers and consumers are invisible to each other; there is no compile-time graph and no lifecycle | "Who sent this event?" is unanswerable; subscriptions leak | Explicit dependencies; navigation contracts; scoped effect flows |
| **Singleton as ambient state** (`object AppState`) | Dies with the process (so it is not durable) but lives forever within it (so it pollutes test ordering) | State survives logout; tests pass alone and fail in a suite | Repository + real persistence; `@Singleton` with injected, resettable scope |
| **Public `MutableStateFlow`** | Any caller can `.value = …`, so there is no single mutation point and UDF is gone | State changes with no traceable origin | `private val _s = MutableStateFlow(...)`; `val s = _s.asStateFlow()` |
| **`:feature:a → :feature:b`** | Gradle cycles; coupled rebuild and release scope | Build failure or 20-module rebuilds | [Navigation contracts](#cross-feature-navigation-without-cycles) |
| **`:core:common` junk drawer** | Everything depends on it and it changes daily | Every build recompiles everything | Split by capability; delete aggressively |
| **`GlobalScope.launch`** | Not cancelled by any lifecycle; survives the screen and often the user's intent | Work continues after logout; leaks | `viewModelScope`, or an injected app-scope with a documented owner |
| **Mapping inside `LazyColumn` items** | Allocation on the frame path, re-run on every recomposition | Jank while scrolling | Map in the state holder, above `stateIn` |

### 6 · ⚠️ Caveats & gotchas
- **"Anti-pattern" is contextual.** A singleton holding an immutable config loaded at startup is fine. The anti-pattern is a *mutable* ambient singleton.
- **`compositionLocalOf` is an intentional ambient mechanism** and is correct for cross-cutting UI concerns (theme, density). Using it to pass business data is the same bug as an EventBus, in Compose clothing.
- **Splitting a God ViewModel wrongly makes it worse.** Five state holders that all mutate one shared state object is the same problem with more files. Split so each holder owns a disjoint slice.
- **Not every one-impl interface is wrong.** A repository interface with one production implementation and one fake in `:core:data-test` has a real second implementation.
- **Removing an EventBus is a big refactor** — it usually reveals that nobody knows the full producer/consumer set. Instrument first (log every post/subscribe), then replace incrementally.

### 7 · 🧠 Misconceptions
- **"A ViewModel with many dependencies is fine if they're all repositories."** Ten repositories means the screen orchestrates ten data domains; that orchestration is domain logic sitting in the UI layer.
- **"Interfaces everywhere is 'good SOLID practice'."** DIP is about depending on abstractions *across an architectural boundary*, not about wrapping every class. See the sibling guide's [DIP section](https://github.com/sachin2dehury/android-design-patterns/blob/main/02-solid-principles.md#d--dependency-inversion-principle-dip).
- **"EventBus is fine if it's a Kotlin `SharedFlow` singleton."** The mechanism changed; the problem (invisible producers, no compile-time graph, no scope) did not.
- **"`Application` is a singleton, so ambient state is idiomatic."** `Application` is a framework-instantiated object, not an instance of the Singleton *pattern*, and its lifetime is the process — which is exactly the lifetime that does not survive.

### 8 · ✅❌ Pros & cons — why each anti-pattern is *tempting*

| Anti-pattern | ✅ What it genuinely buys you | ❌ What it costs later |
|---|---|---|
| God ViewModel | One file to open; no wiring | Untestable; every PR conflicts |
| Logic in Composable | Fewest files; fastest to write | Runs on recomposition; unpredictable |
| `Context` in domain | One line instead of a sealed type | Robolectric everywhere; no KMP |
| EventBus | Zero wiring between distant components | Unknowable dataflow; leaks |
| Ambient singleton | Available everywhere with no DI | Test pollution; logout doesn't clear it |
| Public `MutableStateFlow` | No `_`-prefixed backing field | Untraceable mutations |
| One-impl interfaces | "Ready for a second implementation" | File count, KSP time, navigation friction |
| `:core:common` | A home for anything, immediately | Everything on the critical path |

### 9 · 🎯 When to use / avoid

| It is actually fine when | It is an anti-pattern when | Replace with |
|---|---|---|
| A singleton holds immutable startup config | It holds mutable session/user state | Repository + DataStore |
| A Composable computes a derived display value | It calls a repository or launches work | State holder |
| An interface has a real second implementation (incl. a shipped fake) | It exists "for testability" with a mock | The concrete class |
| A ViewModel has 3–5 focused dependencies | It has 10+ | Use cases + sub-state-holders |
| `GlobalScope` in a `main()` of a CLI tool | Anywhere in an Android app | `viewModelScope` / injected app scope |
| A `compositionLocal` for theme/density | For business data | Explicit parameters |

### 10 · 🔍 How to observe it
- **Public mutable state:** `rg -n "val \w+\s*[:=].*MutableStateFlow" --glob '*.kt' | rg -v "private"` — every hit is a UDF violation. Promote it to a lint rule once the list is empty.
- **God ViewModels:** `rg -c "" --glob '**/*ViewModel.kt' | Sort-Object { [int]($_ -split ':')[-1] } -Descending` (PowerShell) lists them by line count; anything over ~250 lines deserves a look. Also count constructor parameters.
- **`Context` in domain:** the Konsist test in [Dependency direction](#dependency-direction-and-layering-rules).
- **Feature cycles:** `./gradlew :app:dependencies` plus the Konsist cross-feature import test.
- **Ambient singletons:** run the test suite in a random order. For JUnit 5 tests, set the system properties `junit.jupiter.testclass.order.default` to `org.junit.jupiter.api.ClassOrderer$Random` and `junit.jupiter.testmethod.order.default` to `org.junit.jupiter.api.MethodOrderer$Random`; `junit.jupiter.execution.order.random.seed` repeats a particular order. JUnit 4 tests ignore them. Failures that depend on the order mean shared mutable state.
- **`GlobalScope`:** it is flagged by the `GlobalCoroutineUsage` detekt rule and is trivially greppable — ban it in CI.

### 11 · 📚 References
- Architecture recommendations (states the positive form of most of these rules): <https://developer.android.com/topic/architecture/recommendations>
- UI layer / state holders: <https://developer.android.com/topic/architecture/ui-layer/stateholders>
- Domain layer: <https://developer.android.com/topic/architecture/domain-layer>
- SOLID background: [sibling guide · 02 SOLID principles](https://github.com/sachin2dehury/android-design-patterns/blob/main/02-solid-principles.md)

---

## Architecture north star

A north star is what you steer by when the map runs out. Libraries and fashions change. The pressures under them have hardly moved in ten years, so when two designs both look reasonable, ask which of these each one answers. A rule that answers none of them is a preference. You may keep it, but do not argue as if it were a law.

([Chapter 00](00-introduction.md#the-five-forces-that-shaped-every-android-api) introduces the five forces. Here they are with their consequences for architecture.)

| Force | Hard number | Architectural consequence | Failure when ignored |
|---|---|---|---|
| Frame deadline | 16.6 ms @60 Hz, 11.1 ms @90 Hz, 8.3 ms @120 Hz | UI renders an already-prepared immutable snapshot; mapping/IO happens upstream | Jank; frozen frames ≈700 ms |
| Process lifecycle | Process can be killed with **no callback** | Durable state lives on disk or in `SavedStateHandle`, not in a ViewModel field | Checkout draft vanishes from Recents |
| Memory pressure | Binder ~1 MB per process, `CursorWindow` 2 MB | Limited lifetimes, reading in pages, no caches without an owner | `TransactionTooLargeException`; OOM on return from background |
| Security sandbox | Permissions, scoped storage, a user id for each app | `Context` and permissions stay at the edges | Domain code cannot run on JVM tests or on KMP |
| Fragmentation | Often API 23–26 up to API 37 in one app | Platform branching hidden behind module boundaries | `Build.VERSION` checks smeared across features |

```mermaid
flowchart LR
  User[User input] --> Event[Event / intent]
  Event --> VM[State holder]
  VM --> Domain[Domain layer - optional]
  Domain --> Repo[Repository - SSoT owner]
  Repo --> Local["Room / DataStore (Disk)"]
  Repo --> Network[Network refresh]
  Local --> Repo --> VM --> State[Immutable UiState] --> UI[Compose / View] --> User
```

Experience shows less in the answers than in the first question asked:

| Junior framing | Senior framing |
|---|---|
| Which pattern — MVVM or MVI? | Which *lifetime* owns this value, and what kills it? |
| Should we adopt Clean Architecture? | Which dependency edge is forcing 40 modules to recompile? |
| Should every screen have a repository? | Who owns the conflict-resolution policy when two devices write? |
| Should every screen have a ViewModel? | Does this state outlive the Composable call site? If not, why is it in a ViewModel? |
| How do features navigate to each other? | Can they, without creating a Gradle cycle or a shared mega-module? |

---

## Precise definitions

Many arguments about architecture turn out to be about words. This is how the chapter uses them, which is stricter than everyday use. Look things up here; there is no need to read it through.

**Unidirectional data flow (UDF)**. A dataflow *constraint*: state moves in exactly one direction (owner → UI) and events move in exactly one direction (UI → owner). The UI never writes the state it renders. *Often confused:* UDF is not a pattern with named participants and it is not MVI. It is an invariant. MVVM, MVI, and even MVP with immutable view models can all satisfy it — or violate it.

**MVVM**. A presentation pattern: the View observes a ViewModel that exposes observable state; the ViewModel holds **no reference to the View**. *Often confused:* MVVM alone does not imply UDF. A ViewModel exposing five independently mutable `MutableStateFlow`s that the UI writes back into is still MVVM — and not UDF.

**MVI**. UDF plus two extra constraints: (a) a screen has **exactly one** state value, and (b) every transition goes through a single function `(State, Intent) → State` that is pure. Side effects are values (`Effect`/`Command`) produced by that function, executed elsewhere. *Often confused:* "We use a sealed `UiState`" is not MVI. Without the single pure reducer you have MVVM with a sum type.

**State**. A value that is correct to render at any moment and correct to deliver *more than once*. Re-delivery is idempotent. *Often confused:* "Is the user logged in" is state. "Show a toast" is not.

**Event (one-off / effect)**. A transition that is correct to handle **exactly once**. Re-delivery is a bug; non-delivery may also be a bug. Both failure directions must be chosen deliberately. *Often confused:* An event is not "a state with a boolean flag" unless you also model the acknowledgement, which turns it back into state.

**Single source of truth (SSoT)**. For one datum, exactly one component owns writes; every other component derives its view from it. *Often confused:* SSoT is **per data type**, not per app. Room can be the SSoT for articles while a `SavedStateHandle` is the SSoT for the current search query.

**Offline-first**. Reads are served from local storage unconditionally; the network is a *writer into* local storage, never a read path the UI waits on. *Often confused:* An app that calls the network and falls back to cache on failure is cache-fallback, not offline-first — the first frame still depends on the radio.

**ABI (of a Gradle module)**. What the modules that use it are compiled against: public and protected signatures, supertypes, generic bounds, annotations kept in class files, `const val` values, and the bodies of public `inline` functions. *Often confused:* The *body* of an ordinary function is not part of it. That is why editing one need not recompile other modules.

**Non-ABI change**. A change that users of the module cannot see, such as a different function body. Gradle skips the users. In practice adding a `private` or `internal` *member* still makes their compile task run ([measured](#why-modularize)), though it then has little to do. *Often confused:* Adding a parameter with a default value **is** an ABI change, because the compiled function has a new signature. Changing the default *value* is not.

**Binary compatibility**. Already-compiled consumers link and run against the new artifact without recompiling. *Often confused:* Distinct from source compatibility (consumers still *compile*). Renaming a parameter is source-compatible for positional callers but breaks named-argument callers; changing a return type breaks both.

**Composition root**. The single place that knows every concrete implementation and wires the object graph. On Android this is `:app` plus the DI component it installs. *Often confused:* A feature module that constructs its own dependencies has become a second composition root and can no longer be reconfigured by the app.

**Layer** vs **module**. A *layer* is a dependency-direction rule (UI may depend on data, never the reverse). A *module* is a Gradle compilation and ownership unit. *Often confused:* Layers can exist inside one module; modules can span layers. Conflating them produces `:core:common` junk drawers.

---

## 🧩 Design patterns in play

This section is for readers who know the classic design patterns, or prepare for interviews, and want to see where they appear in this chapter. A name is worth little by itself. What helps is to say which class plays which part and which way the dependency points, because that tells you how far a change will spread. (🟡 marks a loose fit.)

**The UDF screen loop** · [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) 🟡

UI subscribes to a state stream it does not own. 🟡 because the classic Observer has a stable observer registry, while lifecycle-aware collection means observers appear and disappear on their own schedule and the subject is unaware.

Roles: **Subject** = `StateFlow<UiState>` owned by the state holder · **Observers** = `collectAsStateWithLifecycle` call sites · **Attach/detach** = `repeatOnLifecycle(STARTED)` · Dependency points UI → holder; data flows holder → UI.

**`SharingStarted` (`Eagerly` / `Lazily` / `WhileSubscribed`)** · [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅

A pluggable algorithm object selected at the call site that changes *when* sharing starts and stops, with an identical interface.

Roles: **Strategy interface** = `SharingStarted` (`command(subscriptionCount): Flow<SharingCommand>`) · **Concrete strategies** = `Eagerly`, `Lazily`, `WhileSubscribed(t)` · **Context** = the sharing coroutine created by `stateIn`/`shareIn`.

**ViewModel as a screen's entry point** · [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) 🟡

It presents one small screen-shaped API over repositories, use cases and dispatchers. 🟡 because a pure Facade is stateless delegation, and a ViewModel also owns lifetime and state production.

Roles: **Facade** = `FeedViewModel` · **Subsystems** = repositories, use cases · **Clients** = Composables · **Owner** = `ViewModelStoreOwner` (Activity or `NavBackStackEntry`).

**Repository** · [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) ✅ + [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) 🟡

Facade over local + remote + sync sources; Strategy in that freshness and conflict policies are swappable objects.

Roles: **Facade** = `ArticlesRepository` · **Subsystems** = `ArticleDao`, `ArticlesApi`, `WorkManager` · **Strategies** = refresh policy, conflict policy · **Clients** = use cases / state holders.

**Offline-first coordination** · [Mediator](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#mediator) 🟡

The repository is the only object that knows about DAO, API and the sync queue simultaneously; they never talk to each other.

Roles: **Mediator** = `OfflineFirstArticlesRepository` · **Colleagues** = DAO, API, outbox, `WorkManager` · **Notification channel** = Room's `InvalidationTracker` → DAO `Flow`.

**Use case / interactor** · [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) 🟡

An operation reified as an object with its dependencies bound at construction and `invoke()` as `execute()`. 🟡 because there is usually no undo and no queueing, which are core to GoF Command.

Roles: **Command** = `ToggleBookmarkUseCase` · **Receiver** = repositories · **Invoker** = ViewModel or Worker · **Binding** = constructor injection.

**MVI action + reducer** · [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) ✅ + [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state) 🟡

Actions are reified requests placed on a queue — canonical Command. 🟡 State because the sealed `UiState` selects behaviour, but the *transition* lives in the reducer rather than in the state objects themselves.

Roles: **Command** = `SearchAction` · **Queue/Invoker** = the store or container · **Receiver** = `reduce` · **State** = sealed `UiState` variants · **Effects** = returned as data, executed by an effect handler.

**DTO ↔ entity ↔ domain ↔ UI mapping** · [Data Mapper](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md#mapper-data-mapper) ✅ — **not** the GoF Adapter 🟡

GoF Adapter makes an *existing incompatible interface* usable through a target interface, via an object holding the adaptee. A Kotlin mapping extension function is a pure transformation between two data types — a Data Mapper, not a structural Adapter.

Roles: **Source** = `NetworkArticle` · **Target** = `ArticleEntity`/`Article`/`ArticleUiModel` · **Mapper** = `internal fun NetworkArticle.asEntity()` · **Client** = the repository.

**Navigation contracts (`:core:navigation`, feature `:api` modules)** · [Dependency Inversion](https://github.com/sachin2dehury/android-design-patterns/blob/main/02-solid-principles.md#d--dependency-inversion-principle-dip) ✅

Both the caller and the implementer depend on an abstraction owned by neither (or by the implementer, in the `:api` split); the concrete wiring happens at the composition root.

Roles: **Abstraction** = `NavKey` subtypes (`TopicNavKey`) · **High-level module** = `:feature:bookmarks:impl` · **Low-level module** = `:feature:topic:impl` · **Composition root** = `:app` installing every `EntryProvider`.

**DI multibindings for feature registration** · [Abstract Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) 🟡 + Registry

Each feature contributes a factory for its destinations; the app consumes a `Set` of them without naming any.

Roles: **Factories** = `FeatureEntries` implementations · **Registry** = the `Set<FeatureEntries>` multibinding · **Client** = `:app`'s `NavDisplay`.

**Gradle convention plugin** · [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡

The plugin fixes the configuration skeleton; the module supplies the variable parts. 🟡 because the "hooks" are DSL properties rather than overridden methods.

Roles: **Template** = `AndroidFeatureImplConventionPlugin.apply()` · **Fixed steps** = apply library + Hilt, set test options, add core deps · **Hooks** = `namespace`, extra `dependencies { }` · **Clients** = every `:feature:*:impl`.

**`Channel` / `SharedFlow` effect pipeline** · Producer–Consumer 🟡 — **not** a GoF pattern

`Channel` is a bounded queue with hand-off semantics; `SharedFlow` is a multicast subject. Calling both "Observer" hides the difference that decides correctness: one consumer receives each element vs every consumer receives it.

Roles: **Producer** = state holder · **Buffer** = `Channel`'s capacity or `SharedFlow`'s replay + extra capacity · **Consumer(s)** = lifecycle-scoped collectors.

**`RecyclerView.Adapter` (name contrast)** · **Not** the GoF Adapter 🔴

Despite the name, nothing is being adapted to a client-expected interface. It is a data source plus a **Factory Method** for `ViewHolder`s. Included here because the misnaming shows up in interviews.

Roles: **Factory method** = `onCreateViewHolder` · **Product** = `ViewHolder` · **Binder** = `onBindViewHolder` · **Client** = `RecyclerView`/`LayoutManager`. See [08 · The View System & RecyclerView](08-view-system-and-recyclerview.md).

```mermaid
flowchart LR
  UI["Composable<br/>(Observer)"] -->|"event = Command"| VM["ViewModel<br/>(Facade + state production)"]
  VM -->|invoke| UC["UseCase<br/>(Command)"]
  UC --> Repo["Repository<br/>(Facade + Mediator)"]
  Repo --> DAO["Room DAO"]
  Repo --> API["Network API"]
  Repo --> WM["WorkManager outbox"]
  DAO -->|"InvalidationTracker → Flow"| Repo
  Repo -->|"domain models"| VM
  VM -->|"immutable UiState via StateFlow"| UI
  SS["SharingStarted<br/>(Strategy)"] -.->|"controls stateIn"| VM
```

Cross-links: [sibling guide · structural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) · [behavioral patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) · [architectural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md)

---

## 🎤 Senior-level questions

1. **Why does Google's architecture put the data layer *below* an optional domain layer, instead of letting a ViewModel call Retrofit directly?**
   Because the four things that make data hard — freshness, offline reads, write conflicts, and sync scheduling — are *policies* with no natural home in a screen. A ViewModel calling Retrofit couples the screen's lifetime to network availability and makes the post-process-death state different from the pre-death state, because nothing was written to disk.

   The domain layer is optional precisely because *rule reuse* is a separate problem from *data policy*; you can need one without the other.

   Google recommends a repository even for a single data source, because it gives you a place to add caching later and a seam for tests. For one request that is sent and forgotten, the gain is small, and saying so is a better answer than defending the rule in every case.

2. **Why was `stateIn(viewModelScope, WhileSubscribed(5_000), initial)` designed the way it is, and why 5 seconds?**
   Repository flows are cold — each collector starts its own upstream. `stateIn` converts that to a hot `StateFlow` with a synchronously-readable latest value, which is what Compose needs.

   `WhileSubscribed(t)` exists because `collectAsStateWithLifecycle` uses `repeatOnLifecycle(STARTED)`, which cancels collection at `ON_STOP`; on a configuration change the subscriber count goes 1 → 0 → 1 with a gap in between. With timeout 0 the upstream restarts — a fresh Room query and possibly a fresh network call on every rotation.

   The 5 s value is 🟠 a **convention**, not a derived constant: comfortably longer than the worst realistic recreation gap on a slow device, far shorter than a battery-relevant idle period. Google's samples standardise on it (Now in Android uses it in `BookmarksViewModel`, `MainActivityViewModel` and `NiaAppState`). Tune it: a GPS upstream might want 0; an expensive paged query might want more.

3. **Why is `api` vs `implementation` the single biggest build-speed lever in a modular app — what is the mechanism?**
   The Kotlin Gradle plugin compares the **ABI** of each compile-classpath entry with the previous build's, ignoring function bodies. If a consumer's compile classpath hashes identically, its compile task is skipped entirely.

   `implementation` keeps a dependency off consumers' compile classpaths, so an ABI change there cannot invalidate them — the cascade stops. `api` puts it on every consumer's classpath transitively, so one field added to a DTO can recompile every feature module.

   The corollary interview answer: the three legitimate reasons for `api` are a type in a public signature, a supertype of a public type, and a type touched by a public `inline` function or `const val`.

4. **Production: a snackbar appears twice after every rotation. Diagnose it.**
   Two candidates, distinguished by one experiment. If the effect is modelled as state (`UiState(showSnackbar = true)`) and never cleared, the recreated collector reads the same `true`. If it is a `MutableSharedFlow(replay = 1)`, the new collector receives the replayed value.

   Distinguish by logging at emit and at handle with a correlation id: one emit + two handles = replay/state; two emits = the producer is firing twice (usually a `LaunchedEffect` whose key changed, or two collectors).

   Fix: consumable state with an explicit `onSnackbarShown(id)` acknowledgement, or, if losing the message now and then is acceptable, `Channel(BUFFERED)`. Regression test: Turbine — collect, cancel, re-collect, `expectNoEvents()`.

5. **Production: a one-line change in `:core:network` recompiles 20 modules. Walk through the investigation.**
   Run `./gradlew :app:assembleDebug --console=plain` and note which `compileDebugKotlin` tasks executed vs `UP-TO-DATE`. Then `./gradlew :feature:x:impl:dependencies --configuration debugCompileClasspath` — if `:core:network` appears there, some module declares `api(projects.core.network)` (frequently in a convention plugin, which makes it invisible in module build files). Confirm with `dependencyInsight`.

   The root cause is almost always a DTO in a public signature — `fun observe(): Flow<List<NetworkArticle>>`. Fix: return domain models and switch to `implementation`. Making the DTO `internal` is not enough by itself: it protects against use, and an `internal` change can still make the users' compile task run.

   Verify by adding another field to the DTO and confirming the feature modules report `UP-TO-DATE`. Other suspects: a public `inline` function, a `const val` whose value changed, or a new member of any visibility.

6. **Production: users report losing an in-progress checkout after switching apps for a few minutes. What do you check first, and what is the fix?**
   First establish which failure it is: rotation, `onStop`, or process death. `adb shell am kill <package>` reproduces only the third. If it reproduces there but not on rotation, the state lives in a ViewModel or a singleton — both die with the process.

   The fix depends on size and sensitivity: small reconstructive keys (cart id, step index) go in `SavedStateHandle`; the draft itself goes in Room or DataStore. What you must **not** do is put the whole cart in `SavedStateHandle` — it is `Bundle`-backed and crosses Binder, so you would trade data loss for `TransactionTooLargeException`.

7. **When is a sealed `UiState` better than one immutable `data class` — and what is the failure each one still allows?**
   Sealed when phases are mutually exclusive (first-load / empty / failed / content): it makes impossible combinations unrepresentable and makes `when` exhaustive, so adding a phase produces compile errors at every render site instead of a silent `else`.

   `data class` when fields are orthogonal (query, filter, selected tab, refresh status) — and critically, it is the shape that keeps stale content rendered during a refresh, because `results` and `refresh` are independent fields. Each still allows something: the `data class` allows `firstLoad = Failed` with a non-empty list; the sealed hierarchy invites variant explosion and duplicated shared fields.

   The practical answer is a `data class` at the top with sum types for each phase inside it.

8. **Why can modularization make builds *slower*, and how do you tell whether yours helped?**
   Three ways it goes wrong: (a) a deep chain (`:app → :feature:a → :feature:b → :core:x`) serialises compilation so parallelism buys nothing; (b) `api` leaks mean every core change cascades anyway; (c) hundreds of tiny modules push configuration time past the compile-time saving.

   Measure the right thing: clean builds get *slower* after modularization almost by definition. The metrics that matter are the incremental build after a leaf-module edit and after a core-module *body* edit — the second should leave every feature `UP-TO-DATE`. Use a Build Scan for the **critical path**; `--profile` reports task totals and cannot show you whether parallelism is working.

9. **How does `:feature:checkout` navigate to a profile screen owned by `:feature:profile` without a Gradle cycle?**
   Depend on a contract, not an implementation. Three shapes:

   (1) route keys in a shared `:core:navigation` — simplest, but that module then changes whenever any feature adds a screen and it is on everyone's classpath; (2) dependency injection that collects a set to which each feature adds its own entry provider and `:app` assembles the set — maximum decoupling, but a feature that forgets to register is noticed only when its key is opened and Navigation 3 throws "Unknown screen"; (3) a feature-owned `:api` module holding only the `NavKey` — what Now in Android does (`:feature:bookmarks:impl` depends on `:feature:topic:api`).

   Note that even a *one-way* feature→feature dependency is wrong: it couples rebuild scope, test scope and release cadence.

10. **Why are fakes preferred over mocks at architecture boundaries, and when is a mock still right?**
    A fake implements the contract, so a test can assert the observable outcome: "after `setBookmarked(id, true)`, the observing `Flow` emits an article with `isBookmarked = true`". A mock asserts that a method was called, which passes even when the behaviour is wrong and fails when you rename the method.

   With `Flow`-based repositories the difference is stark — mocking means hand-stubbing every emission, and the test becomes a transcription of the implementation.

   Mocks remain right for third-party SDKs you do not own and for pure side effects with no observable state (an analytics call). The real risk with fakes is drift: give them explicit failure switches and test the failure paths, or add contract tests that run against both the fake and the real implementation.

11. **`NetworkBoundResource` — what was it, why is it 🔵 historical, and what survived?**
    It was the 2017 Architecture Components generic base class encoding `loadFromDb → shouldFetch → createCall → saveCallResult → re-observe db`, exposing `LiveData<Resource<T>>`. The **algorithm** survived and is still exactly right: the network writes to local storage, and the UI observes local storage.

   What did not survive is the packaging: it fused observation and refresh into one call (so you cannot refresh without an observer), `Resource.Loading/Success/Error` uses one type for "the first load failed" and "a refresh failed, here is the old content", and `shouldFetch` is a single boolean where real freshness policy needs per-entity timestamps and a force flag. Modern repositories split it into `observeX(): Flow<T>` and `suspend refreshX(force: Boolean)`.

12. **Binary vs source compatibility in a module API — why does an app developer care?**
    Source compatibility means consumers still *compile*; binary compatibility means already-compiled consumers still *link*. For an app, the practical manifestation is incremental build invalidation: a binary-incompatible change to a module's ABI forces every consumer to recompile.

   For a published AAR it is more serious — a binary-incompatible change breaks apps that did not recompile. The Android-specific traps: adding a parameter with a default value replaces the compiled signature, so already compiled callers fail with `NoSuchMethodError` although their source still compiles; changing a `const val`'s *value* changes consumers' bytecode because it was inlined; and changing a public `inline` function's body recompiles consumers for the same reason. See [24 · Library & API Design](24-library-design-and-publishing.md).

13. **Are dynamic feature modules worth it? Give a decision, not a list.**
    Usually no. They deliver one real benefit — a smaller *initial download*, which matters when a genuinely large, genuinely rare feature exists (AR try-on, a once-a-year tax wizard, a region-specific payment flow).

   The costs are structural: testing the download needs bundletool's local testing mode or a Play test track, `SplitCompat` must be installed in the `Application` and in each Activity of the module or resources throw at runtime on devices where the module *is* installed, the base app cannot reference the module's classes so entry must go through reflection or a DI-provided interface, and the dependency direction is inverted (`:feature → :app`), which blocks reuse.

   Before adopting: exhaust R8, resource shrinking, and modern image formats; consider Play **Asset** Delivery if the bulk is media or ML models rather than code. Regular library modules give you the build and ownership benefits with none of this.

14. **A teammate proposes an `Interface` for every class "for testability". Argue the other side.**
    An interface with one implementation adds a file, a DI binding, a KSP round, and an indirection that makes "go to declaration" land on a signature instead of code — and it buys nothing, because the test can use the concrete class. The Dependency Inversion Principle is about depending on abstractions *across an architectural boundary*, not about wrapping every class.

   The genuine cases: a repository whose fake ships in `:core:data-test` has a real second implementation; a platform capability with a stub for tests (`Clock`, `ConnectivityMonitor`) does too. The heuristic: create the interface when the second implementation exists, not in anticipation of it — and note that in a modular app, the *module boundary* already gives you the substitution seam that the interface was supposed to provide.

15. **Your `:core:common` module is on the critical path of every build and changes weekly. What happened, and what do you do?**
    It became a junk drawer: it is the module with no membership criterion, so anything that does not obviously belong elsewhere lands there — and because everything depends on it, its ABI churn invalidates the whole graph.

   The fix is to split by *capability*, not by "commonness": `:core:datetime`, `:core:result`, `:core:dispatchers`, `:core:analytics`. Each is small, each has an owner, and most of them change rarely. Anything that turns out to have exactly one consumer moves into that consumer.

   Then add a rule — a Konsist test asserting the module stays under a file count, or simply a `CODEOWNERS` entry that forces review — because the drawer refills otherwise. Verify with a Build Scan: after the split, a change to `:core:datetime` should recompile a handful of modules, not all of them.

---

## ✅ Best practices checklist

**State and lifetime**
- [ ] 🔴 Expose `StateFlow`, never `MutableStateFlow`. Backing field private, `asStateFlow()` public, one mutation point per state object.
- [ ] 🔴 Drive UI from immutable state and collect with `collectAsStateWithLifecycle()` — `collectAsState()` never stops the upstream, and a `val` holding a mutable collection is not immutable, so Compose will not see the change.
- [ ] 🔴 Verify durable state with `adb shell am kill <package>`, not rotation. A ViewModel survives rotation, never process death.
- [ ] 🔴 Keep `SavedStateHandle` to IDs, queries, enum ordinals and indices. It is `Bundle`-backed and crosses Binder; large values become `TransactionTooLargeException`. Drafts belong in Room or DataStore.
- [ ] 🟠 Use `stateIn(viewModelScope, WhileSubscribed(5_000), initial)` as the default and treat 5 s as a tunable convention, not a constant.
- [ ] 🟠 Put state at the shortest lifetime where it is still correct (`remember` → plain state holder → `ViewModel`), and model first-load, empty-success, refresh-over-stale-content, refresh-failure and first-load-failure as five distinct states rather than three booleans.

**Events**
- [ ] 🔴 Decide explicitly whether an effect may be lost, duplicated, or must be durable — *before* choosing `Channel`, `SharedFlow`, or consumable state.
- [ ] 🔴 If losing the effect loses money or data, it is not an effect: persist it as state and derive the navigation from that state.
- [ ] 🟠 Prefer `Channel(BUFFERED)` over `Channel.UNLIMITED` so that a runaway sender is noticed. Do not treat `tryEmit() == true` as delivery: with no collector it is `true` and the event is gone.

**Data layer**
- [ ] 🔴 One source of truth per data type, with exactly one writer. SSoT is per datum, not per app.
- [ ] 🔴 For offline-capable data, read from local storage unconditionally; the network writes into it. If the first frame awaits the radio, it is not offline-first.
- [ ] 🔴 Write the optimistic local change and its pending-sync record in the **same** transaction, and store the rollback value on disk.
- [ ] 🔴 Give every write that can be repeated an idempotency key that the server checks. A lost reply means the same request is sent again.
- [ ] 🔴 When a reply arrives, check that the user has not changed the value again since it was sent.
- [ ] 🟠 Choose a conflict policy by name (last-write-wins / server-authoritative / versioned / field-merge), write it down, and return `Flow` for anything observable — `suspend fun get()` forces every consumer to poll.

**Layers and mapping**
- [ ] 🔴 No `Context`, `Resources`, `Uri`, `Cursor`, `LiveData`, Retrofit DTO or Room entity in the domain layer. If you make `:core:domain` a plain Kotlin module, this becomes a compile error; it must then own the repository interfaces.
- [ ] 🔴 Give features domain models only. Hide DTOs and entities with `internal` if they share a module with the repository, or behind `implementation` if they have their own.
- [ ] 🟠 Add a use case when it composes ≥2 sources, has ≥2 callers, or encodes a named rule — not one per repository method — and map at boundaries and above `stateIn`, never inside a `LazyColumn` item lambda.

**Modularization and build**
- [ ] 🔴 Default to `implementation`. Justify every `api` in a comment — the good reasons are a public signature, a supertype, or a public `inline` function.
- [ ] 🔴 No feature module may depend on another feature module, in either direction. Route through a contract module, a feature `:api` module, or DI multibindings.
- [ ] 🔴 Review convention plugins as public API: one `api` there leaks into every module that applies it.
- [ ] 🟠 Prefer a wide, shallow graph (`:app → :feature:* → :core:*`) and measure the *incremental* build after a leaf edit and after a core-body edit, never `clean assembleDebug`.
- [ ] 🟠 Split `:core:common` by capability before it becomes the module everything waits on, and adopt dynamic delivery only after R8, resource shrinking and asset formats are exhausted.

**Enforcement and verification**
- [ ] 🔴 Every architectural rule must be able to fail a build: Gradle boundaries first, then `internal`, then lint, then Konsist/ArchUnit tests run project-wide in CI. A rule that only exists in a document does not exist.
- [ ] 🔴 Test state holders with fakes and assert emitted state sequences; give fakes explicit failure switches; do not `verify()` calls on interfaces you own.
- [ ] 🟠 Add a boundary only when you can name the fault it prevents.
- [ ] 🟠 Re-verify after every architectural change with the same four checks: process kill, airplane mode, rotation, and an incremental-build measurement.

---

## Where you are now

You can take a screen that does everything and say what will go wrong with it, move its state to where it survives, give each fact one owner, and stop when the next boundary would buy nothing. That is enough to structure a real app in one module.

If you stopped at the exercises, come back to part 3 when a build makes you wait or a second team joins, and to part 4 when somebody proposes a new pattern for the whole app.

One question was left open in step 2: who creates the repository, and how do both ViewModels receive the same one? [Chapter 10](10-dependency-injection.md) continues with this same app and answers it. After that, [chapter 11](11-data-and-persistence.md) teaches Room properly, [12](12-networking-serialization-images.md) the network, and [13](13-concurrency-and-background-work.md) the background work that empties the outbox.

**Previous:** [← 08 · The Classic View System & RecyclerView](08-view-system-and-recyclerview.md) · **Index:** [README](README.md) · **Next:** [10 · Dependency Injection at Scale →](10-dependency-injection.md)

