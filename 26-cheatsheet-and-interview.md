# 26 · Cheatsheet & Interview Bank

> The whole guide on one page, for the evening before an interview and for the moment when you have to decide something quickly. Each answer is written so that you can say it aloud, and each links to the place where the idea is taught.

Use it as follows.

- **Before an interview:** read [How to answer well](#how-to-answer-well) and [The 60-second model](#the-60-second-model). Then cover the answers in the [question bank](#-senior-level-questions--interview-bank), say your own version, and compare. Finish with one [system design](#android-system-design-questions) question, aloud, with a clock.
- **While deciding something:** the [decision tables](#decision-tables), the [pairs that are easily confused](#commonly-confused-pairs) and the [numbers](#numbers-every-android-engineer-should-know).
- **When something is broken:** the [tools](#tooling--adb-cheatsheet) and the [trap list](#the-trap-list-production-gotchas).

If you have not read the chapters yet, this page will not teach you their content. An answer you cannot explain further falls apart at the first follow-up question. Where an answer is new to you, follow its link.

Checked in December 2026, with the versions in [chapter 00](00-introduction.md#version-baseline-for-this-guide).

---

## How to answer well

An interviewer asks: *"What is the difference between `apply()` and `commit()` in SharedPreferences?"*

A correct answer is: "`commit` writes to disk immediately and tells you whether it worked. `apply` writes in the background." It takes five seconds and shows that you have read the documentation.

Here is the same knowledge from someone who has used it: "`commit` writes at once and blocks the thread. `apply` changes the value in memory and writes later. It looks free, but Android waits for these pending writes when an Activity stops, on the main thread. With a large file and slow storage that can become an ANR. I would see it in the trace as `QueuedWork.waitToFinish`. For new code I use DataStore, whose API is asynchronous, so this cannot happen."

The second answer has a shape that you can use for almost any question:

1. **What it is,** in one sentence.
2. **Why it exists.** Name the pressure behind it: the process can be stopped, the main thread has to draw, processes are separate, the battery is shared, phones differ.
3. **How it works,** as deep as you really know.
4. **When it goes wrong,** and how you would notice. Name the tool.
5. **What you would choose,** and what would make you choose differently.

Not every question needs all five. A short question deserves a short answer; stop, and let the interviewer ask for more.

**When you do not know,** say so and show how you would find out: "I have not used that. I would expect it to run in another process, because … I would check with …". Interviewers notice invented answers, and one of them costs more than three honest gaps.

**When the answer is "it depends",** say on what, and then decide: "It depends on whether the data must survive. Here it must, so Room."

Things that weaken an answer:

- Listing lifecycle callbacks without saying which ones are guaranteed. `onDestroy()` is not.
- "Use coroutines" for a threading question. Say which dispatcher, and why.
- Calling `@Singleton` global, `List` immutable, or extension functions overridable.
- Naming a "best" library without its cost.
- Quoting a speed-up that you have not measured.

---

## The 60-second model

If you are asked "How does Android work?" or need a frame for any other answer:

> "Android runs every app in its own process and owns those processes. Five things follow.
>
> First, my process can be stopped at any time while the app is in the background, so anything the user must not lose has to be saved outside its memory.
>
> Second, one thread handles input and prepares every frame. At 120 hertz that is 8.3 milliseconds a frame, so slow work goes elsewhere.
>
> Third, other apps and system services are in other processes. Calls go through Binder, whose buffer is about one megabyte for my whole process, so I pass small things and references.
>
> Fourth, the battery is shared, so the system decides when background work runs.
>
> Fifth, phones run many Android versions and most never get the latest. That is why new features come as libraries in the app, and why behaviour changes depend on `targetSdk`."

| Because… | …these exist |
|---|---|
| the process can end | `SavedStateHandle`, `onSaveInstanceState`, `rememberSaveable`, DataStore, Room, WorkManager |
| one thread draws | dispatchers, Compose phases, view recycling, Baseline Profiles, StrictMode |
| processes are separate | `Parcelable`, `ContentProvider`, `PendingIntent`, `TransactionTooLargeException` |
| the battery is shared | Doze, standby buckets, limits on background starts, the exact-alarm permission |
| phones differ | AndroidX, `*Compat` classes, desugaring, `targetSdk`, Play services |

Taught in [00 · The five forces](00-introduction.md#the-five-forces-that-shaped-every-android-api).

---

## 🎤 Senior-level questions — interview bank

The label says at which level the question is usually asked. "Staff" questions are often a "Mid" question with one more "why".

### Kotlin

**1. Why does Kotlin have no checked exceptions?** *(Mid)*
"In Java, a checked exception forces every caller to catch or declare it. In large codebases that led to empty catch blocks, or to `throws Exception` everywhere, which says nothing. It also fits badly with lambdas. Kotlin leaves exceptions unchecked and puts *expected* failures into the return type: a nullable value, a sealed result, or `Result`. Then the compiler can make the caller deal with them. The price is that a function can throw something that its signature does not mention, so I document it." → [Exceptions](01-kotlin-language-deep-dive.md#exceptions-result-and-runcatching)

**2. `lateinit` or `by lazy`?** *(Mid)*
"`lateinit var` is for a value that somebody else sets later, such as a field filled by Hilt. It cannot be nullable or a primitive type like `Int`, and reading it too early throws. `by lazy` is for a value that computes itself on first use. It is a `val`, and by default only one thread runs the initialiser. If the initialiser throws, the next read tries again. In a Fragment I do not keep a view in `lazy`, because the Fragment outlives its view." → [Delegation](01-kotlin-language-deep-dive.md#delegation)

**3. Are extension functions polymorphic?** *(Senior)*
"No. An extension compiles to a static function whose first parameter is the receiver, and the compiler picks it by the *declared* type. If a variable is declared as `Base` and holds a `Derived`, the `Base` extension runs. If a class has a member with the same signature, the member wins. That is deliberate: otherwise an import could change the behaviour of existing code. (An extension declared *inside* an open class can be overridden in a subclass, but the receiver's type still counts as declared.) It also means that a library which adds a member can silently replace my extension." → [Extension functions](01-kotlin-language-deep-dive.md#extension-functions-and-properties)

**4. When does a value class allocate an object after all?** *(Senior)*
"A `value class UserId(val raw: String)` is normally passed as the plain `String`. It is wrapped in an object when it is used as something else: as a generic type, so also in a `List<UserId>`, as an interface or `Any`, or through reflection. Nullable is the subtle case. `UserId?` around a `String` stays a `String`, because a string can be null already. A nullable wrapper around a `Long` is boxed. So I use value classes for type safety first and count the saved allocation as a bonus." → [Value classes](01-kotlin-language-deep-dive.md#value-class-and-jvminline-boxing-rules)

**5. Why do `@field:`, `@get:` and `@param:` exist?** *(Senior)*
"One Kotlin property becomes several things in bytecode: a field, a getter, perhaps a constructor parameter. An annotation has to land on the one that the reading tool looks at. If I give no target, the compiler chooses by what the annotation allows, first the parameter, then the property, then the field, and it may use more than one. So when a library ignores my annotation, I check where it ended up before I add `@field:` by reflex." → [Use-site targets](01-kotlin-language-deep-dive.md#annotations-and-use-site-targets)

**6. What does `inline` cost?** *(Staff)*
"`inline` copies the function's body, and the lambdas passed to it, into every place that calls it. For a small function with a lambda, that saves the function object and allows `return` from the outer function and `reified` types. For a large body, or one with many callers, it copies a lot of code, which makes the app bigger and can slow the start. In a library it also freezes my code into the callers, so a correction reaches them only when they compile again." → [`inline`](01-kotlin-language-deep-dive.md#inline-noinline-crossinline-and-reified)

**7. Why avoid a `data class` in a published API?** *(Staff)*
"Because the compiler generates `copy` and one `componentN` per property from the constructor, and they become part of what others compiled against. If I add a property, the old constructor and the old `copy` disappear. My own code compiles, and a third-party SDK that was built with the old version crashes with `NoSuchMethodError`. In a library I publish an ordinary class with a factory or builder. Inside an app, data classes are fine." → [What breaks users](24-library-design-and-publishing.md#a-binary-compatibility-break-gallery)

### Coroutines and Flow

**8. What does `suspend` compile to?** *(Mid)*
"The compiler adds a hidden parameter, a `Continuation`, which is an object that knows how to go on. The body becomes a state machine: at each suspension point it stores its local variables and a label, and returns a special value, `COROUTINE_SUSPENDED`. The thread is then free. When the result arrives, the continuation is resumed and the function jumps to the stored label. So suspending is a return and a later call, not a blocked thread. The technical name is continuation-passing style, CPS. `suspend` alone does not move anything to another thread." → [The state machine](03-coroutines-and-flow.md#suspend-functions-continuations-and-the-generated-state-machine)

**9. Cold or hot flow?** *(Mid)*
"A cold flow is a recipe. Each collector runs the producer from the beginning, so two collectors mean two database queries or two requests. A hot flow exists independently of its collectors and shares what it emits. `StateFlow` always has a current value; `SharedFlow` is for events with a replay that I choose. In a ViewModel I turn the repository's cold flow into a `StateFlow` with `stateIn`." → [Flow](03-coroutines-and-flow.md#flow-fundamentals) · [StateFlow and SharedFlow](03-coroutines-and-flow.md#stateflow-sharedflow-livedata-and-events)

**10. Why does `try/catch` around `launch` not catch the exception?** *(Senior)*
"`launch` returns a `Job` and does not wait for the result, so usually the `try` block is long finished. Even when the body starts at once, its failure is not thrown to the caller of `launch`. It travels through the job hierarchy: the child fails, its parent is cancelled, and at the root it reaches the `CoroutineExceptionHandler` or crashes the app. I put the `try/catch` inside the coroutine. With `async` the exception is delivered by `await()`, but a failing `async` child still cancels its parent, unless it is in a `supervisorScope`." → [Structured concurrency](03-coroutines-and-flow.md#structured-concurrency)

**11. Why `WhileSubscribed(5_000)`?** *(Senior)*
"The screen stops collecting when it goes to the background, and also for a moment during a rotation. Without a delay, each rotation would stop the upstream and start it again, with a new query. Five seconds bridges the rotation and still stops the work when the user really leaves. The number is a convention, not a law. For a location stream I might use zero." → [StateFlow and SharedFlow](03-coroutines-and-flow.md#stateflow-sharedflow-livedata-and-events) · [State holders](09-architecture-and-modularization.md#state-holders)

**12. Why is cancellation cooperative?** *(Senior)*
"Stopping a thread in the middle of its work could leave a lock held or data half written. So cancelling only marks the coroutine. It notices at the next *cancellable* suspension point, such as `delay` or a Retrofit call, where a `CancellationException` is thrown. A loop that only calculates never reaches one, so I call `ensureActive()` in it, check `isActive`, or call `yield()`. And I must not swallow that exception. `runCatching` and `catch (e: Exception)` both catch it, and then the coroutine carries on although its screen is gone. I rethrow it first." → [Cancellation](03-coroutines-and-flow.md#cancellation-timeouts-and-cleanup)

**13. `Dispatchers.IO` and `Default` share threads. What follows?** *(Staff)*
"Switching between them often needs no thread change, which is cheap. `Default` runs as many tasks at once as there are processor cores and is for calculations. `IO` allows more, 64 by default, because its threads mostly wait. Blocking calls on `Default` can therefore occupy all of its few places. To limit *blocking* calls I use `Dispatchers.IO.limitedParallelism(4)`, not a thread pool of my own. That limits how many run on a thread at once. An upload with a `suspend` function gives its place back while it waits, so for 'four uploads at a time' I need a `Semaphore(4)` with `withPermit` around the whole upload." → [Dispatchers](03-coroutines-and-flow.md#dispatchers-threading-and-main-safety)

**14. How do you deliver a one-off event, such as "show a message"?** *(Staff)*
"First I ask whether losing it is acceptable. If not, it is state: the ViewModel holds the message in the UI state, the screen shows it and reports back that it was shown. That survives rotation. If it matters even after the process ends, it has to be saved. If losing it now and then is fine, a `Channel` read with `receiveAsFlow()` delivers each event to one collector. A `SharedFlow` without replay loses events while nobody collects, and with replay it shows them twice after a rotation." → [One-off events](09-architecture-and-modularization.md#one-off-events)

### Compose

**15. What is recomposition?** *(Mid)*
"Compose calls my UI functions again when a state that they read has changed. It runs only the affected ones and skips those whose parameters are the same. It may run a function many times, start it and throw the result away, and gives no promise about the order. So a composable must not do anything besides describing the UI. Logging, navigation and loading belong in effects, in callbacks or in the ViewModel." → [Composition & recomposition](04-compose-internals-and-state.md#composition--recomposition)

**16. How does Compose know what to run again?** *(Senior)*
"Compose state is observable. While a composable runs, Compose notes which state objects it reads. When one is written with a different value, the parts of the UI that read it are marked, and the `Recomposer` runs them in the next frame. That is why a plain `var` does not update the screen, and why adding to a mutable list inside a `mutableStateOf` does nothing: the state object still holds the same list." → [The snapshot system](04-compose-internals-and-state.md#the-snapshot-system)

**17. Why is `List<T>` unstable, and does it matter?** *(Senior)*
"`List` is only a read-only view. The object behind it may be an `ArrayList` that someone changes, so the compiler cannot trust it. Since strong skipping, that no longer prevents skipping. Unstable parameters are compared by identity instead. So the practical rule is to pass the same list object as long as nothing changed, by creating it in the ViewModel and not in the composable. For small lists that are rebuilt with equal content, `ImmutableList` helps, because it is compared by content." → [Stability & skipping](04-compose-internals-and-state.md#stability--skipping)

**18. `LaunchedEffect` or `rememberCoroutineScope`?** *(Senior)*
"`LaunchedEffect` starts work because something is on the screen: it runs when it enters, restarts when its key changes, and is cancelled when it leaves. `rememberCoroutineScope` gives me a scope for work that starts because the user did something, such as opening a drawer in a click handler. Loading data belongs in neither, but in the ViewModel, since both are cancelled by a rotation." → [Side effects](04-compose-internals-and-state.md#side-effects)

**19. What is the SlotTable, and why should I care?** *(Staff)*
"It is where Compose keeps what it remembers between runs. The entries are found by *position* in the code, not by name, so `remember` means 'the value I stored at this place'. In a list, inserting an item at the top shifts the positions, and a row can receive its neighbour's remembered state. `key(item.id)`, or the `key` of a lazy list, ties the state to the item. The table itself is an array with a movable gap, which makes insertions near the current position cheap." → [The SlotTable](04-compose-internals-and-state.md#the-slottable)

**20. A value changes on every frame. How do you avoid recomposing?** *(Staff)*
"I read it later. Compose works in three phases: composition, layout and drawing, and it repeats only from the phase in which a value was read. `Modifier.offset(y)` reads the value during composition. `Modifier.offset { … }` reads it during layout, and `graphicsLayer { … }` during drawing, so scrolling moves the element without running my composables. It stops working as soon as I read the same state in the body as well. I would confirm it with the recomposition counts in Layout Inspector." → [The three phases](04-compose-internals-and-state.md#the-three-phases)

### Lifecycle, architecture and dependency injection

**21. How does a ViewModel survive a rotation?** *(Mid)*
"The Activity is destroyed, but its `ViewModelStore` is handed to the new Activity in the same process, inside an object that the system passes along. So the new Activity finds the same ViewModel, and running requests go on. When the process ends, that memory is gone. For that I keep a small id in `SavedStateHandle` and the data itself in a database." → [ViewModel internals](07-lifecycle-viewmodel-navigation.md#viewmodel-internals)

**22. Can you rely on `onStop` and `onDestroy`?** *(Mid)*
"`onStop` normally runs when the Activity is no longer visible, and it runs before the process becomes a candidate for being stopped. `onDestroy` may never run, because Android simply ends the process. So I never save something for the first time in `onDestroy`. Better still, I save when the user changes something, and do not depend on a goodbye." → [Activity & its lifecycle](06-app-components-manifest-resources.md#activity--its-lifecycle)

**23. How do you test process death?** *(Senior)*
"I open the screen, enter something, press Home, run `adb shell am kill` with the package name, and return through Recents. Everything that was only in memory must be back or be honestly gone. Three other actions are not the same test. Rotating keeps the process. Swiping the app away means 'finished', and nothing is restored. 'Don't keep activities' destroys the Activity but leaves singletons alive, so it hides mistakes." → [Process death](07-lifecycle-viewmodel-navigation.md#savedstatehandle--process-death)

**24. Is a Dagger `@Singleton` global?** *(Senior)*
"No. It means one instance per *component* object, because the component keeps it in a field. In a Hilt app there is one `SingletonComponent` in the process, so it looks global. Each Hilt test gets its own component and therefore its own 'singleton'. If I build a component twice by hand, I have two. And I use a scope when objects must share the same instance, not to make things faster." → [Scopes](10-dependency-injection.md#scopes)

**25. What does `@AndroidEntryPoint` do?** *(Senior)*
"Android creates Activities and Fragments itself, so their dependencies cannot go through the constructor. Hilt generates a class such as `Hilt_MainActivity`, which fills the `@Inject` fields. The Hilt Gradle plugin changes my class in the bytecode so that it extends the generated one. For an Activity the fields are set during `super.onCreate()`, so they must not be used before that." → [Hilt's bytecode transform](10-dependency-injection.md#hilts-bytecode-transform)

**26. Why split an app into modules, and when not?** *(Staff)*
"There are two reasons. The compiler then enforces boundaries, such as 'features cannot touch the database', and a small edit recompiles only what it affects. It also gives teams something to own. The costs are a slower clean build, more build files, and extra work for navigation and injection between modules. Two people with a fast build should wait. I would measure before and after: the time of an incremental build after an edit in a leaf module and in a core module." → [Why modularize](09-architecture-and-modularization.md#why-modularize)

**27. `api` or `implementation`?** *(Staff)*
"`implementation` keeps a dependency private. `api` also shows it to everyone who uses my module. If that dependency's public surface changes, all of them compile again, and they can start using it directly. So `implementation` is the default. I need `api` when a type of the dependency appears in my own public functions. If a one-line change rebuilds twenty modules, a stray `api` is the first thing I look for." → [`api` vs `implementation`](09-architecture-and-modularization.md#api-vs-implementation)

### Data, network and platform

**28. Why DataStore instead of SharedPreferences?** *(Mid)*
"SharedPreferences looks like a map, but the first read may wait for the file on the main thread, and `apply()` makes the main thread wait when a screen stops. Two editors can also overwrite each other's change. DataStore offers a `Flow` for reading and `updateData` for changing, which runs changes one after another and replaces the file atomically. Its limits: it reads and writes the whole file, and there must be only one instance per file. For many records I use Room." → [DataStore](11-data-and-persistence.md#datastore-)

**29. How does Room know that a `Flow` query must run again?** *(Senior)*
"For each observed table Room creates temporary SQLite triggers on insert, update and delete. They set a flag for that table. After a write, Room reads the flags and runs the queries on those tables again. It knows the table, not the row. So a query also runs again when somebody changed a row that I do not show. I add `distinctUntilChanged()` and select only the columns I need." → [Room's `InvalidationTracker`](11-data-and-persistence.md#rooms-invalidationtracker)

**30. Application or network interceptor in OkHttp?** *(Senior)*
"An application interceptor runs once per call that my code makes, before cache, redirects and retries. It is the place for a header that every request needs. A network interceptor runs once per request that really goes over the network, so twice for one redirect and not at all for a cached answer. It sees what is really sent, including compression. Token refresh belongs in an `Authenticator`, which OkHttp calls after a 401." → [The interceptor chain](12-networking-serialization-images.md#the-interceptor-chain)

**31. Users are logged out at random. What do you suspect?** *(Senior)*
"Several requests were sent with an expired token. All get 401, and each starts a refresh. If the server replaces the refresh token on every use, the second refresh arrives with an old one, is refused, and the app thinks the session is over. I let only one refresh run at a time with a `Mutex`. Inside the lock I check whether the stored token already differs from the one that failed. If so, I use it. And only the answer `invalid_grant` ends the session. If the refresh fails because of the network or a server error, the request fails with an `IOException` and the user stays signed in." → [Token refresh](12-networking-serialization-images.md#authentication--token-refresh)

**32. Why was `AsyncTask` abandoned?** *(Senior)*
"It had no owner. An inner task held the Activity while it ran, so a rotation leaked the screen and the result came back to the old one. Cancelling was awkward, and whether tasks ran one after another or together changed between Android versions. The lesson is that work needs a scope that ends with its owner, which is what `viewModelScope` provides." → [Async history](03-coroutines-and-flow.md#async-history-callbacks-asynctask-loaders-rxjava-coroutines)

**33. What is Binder, and why did Android not use sockets or pipes?** *(Staff)*
"Binder is the kernel mechanism for calls between processes. The kernel itself tells the receiver which user id is calling, so permission checks cannot be faked. It copies the data once, manages a pool of threads in the receiver, and notices when the other side dies. A socket gives none of that. The limit is a buffer of about one megabyte per process, shared by all calls in progress. That is why a large Bundle or a bitmap in an Intent fails with `TransactionTooLargeException`." → [Binder](19-platform-internals.md#binder)

**34. A user says the app "restarts" when they come back. No crash is reported. Why?** *(Staff)*
"Android's low-memory killer, `lmkd`, probably stopped the process in the background. It chooses by an importance score, `oom_score_adj`, and background apps score badly. That is not a crash. `ApplicationExitInfo` tells me the reason on the next start; `REASON_LOW_MEMORY` would confirm it. Then I do two things: use less memory while in the background, so that it happens less often, and restore the screen properly, so that the user does not notice. On Android 17 I would also look for the memory limiter in the exit description." → [The low-memory killer](14-performance-and-memory.md#the-low-memory-killer) · [`ApplicationExitInfo`](15-crash-anr-and-observability.md#applicationexitinfo)

**35. Coroutine, WorkManager or foreground service?** *(Mid)*
"I ask what happens if the user leaves. If the work may stop, a coroutine in `viewModelScope` is enough. If it must finish at some time, even after a restart of the phone, WorkManager. If the user is following it now, such as navigation or playback, a foreground service with a notification and a declared type. It has limits: with few exceptions it cannot be started from the background, and a `dataSync` service gets six hours a day. In Doze it keeps its network and wake locks, but the app's jobs and ordinary alarms wait. For a big transfer that the user started, a user-initiated job on Android 14 and later is the better choice. For an exact moment that the user chose, `AlarmManager` with the exact-alarm permission. Work may run more than once, so it must be safe to repeat." → [WorkManager](13-concurrency-and-background-work.md#workmanager) · [Foreground services](13-concurrency-and-background-work.md#services--foreground-services)

### Performance, build and security

**36. Cold, warm and hot start?** *(Mid)*
"Cold: there is no process, so Android creates one, starts my `Application` and the first Activity, and draws. Warm: the process exists but the Activity must be created. Hot: the Activity is still there and only comes to the front. I optimise the cold start, because it contains the others. I measure it with Macrobenchmark on a release build and a slow phone. TTID is the time to the first frame; TTFD is the time until real content is there, which I report with `reportFullyDrawn()`." → [App startup](14-performance-and-memory.md#app-startup)

**37. What does a Baseline Profile do?** *(Senior)*
"It is a list of classes and methods, shipped with the app, that the phone's compiler, `dex2oat`, turns into machine code in advance. Without it, a new install interprets that code first and compiles it while the user waits. Google's figure is about 30% faster execution *of the covered code*. That is not 30% off the start. If the start spends its time on disk or network, a profile does not help. I also check that it was applied, because having it in the package is not enough." → [Baseline Profiles](14-performance-and-memory.md#baseline-profiles--startup-profiles)

**38. How does LeakCanary find a leak?** *(Senior)*
"It watches objects that should disappear, such as destroyed Activities, through a `WeakReference` with a `ReferenceQueue`, which reports when the object was collected. If one is still there after a few seconds and a garbage collection, something holds it. LeakCanary then writes a heap dump and looks for the shortest chain of strong references from a garbage collection root to the object. That chain is the answer: I look for the first link that should not exist, for example a listener that was never removed." → [LeakCanary internals](14-performance-and-memory.md#leakcanary-internals)

**39. It works in debug and crashes in release. Why?** *(Senior)*
"The release build goes through R8, which removes code that nobody seems to use and renames the rest. It cannot see names that are used only at runtime: reflection, some JSON libraries, calls from native code. I reproduce it with a release build and translate the stack trace with that build's `mapping.txt`. Then I prefer to remove the reflection, for example with kotlinx.serialization, and otherwise add the narrowest keep rule. For Gson that means the constructor *and* the fields; with the fields alone it still crashes. A rule for everything hides the problem and makes the app larger. A release that builds is no proof, so a test has to start a shrunk build before each release." → [R8](16-gradle-build-r8-delivery.md#r8-shrink-optimise-obfuscate-dex)

**40. KAPT or KSP?** *(Staff)*
"Both let a library generate code during the build. KAPT was made for Java processors, so it first writes Java stubs for all Kotlin code. That takes time and loses Kotlin details. KSP gives the processor the Kotlin declarations directly and can process only what changed. Google's migration guide says it can be up to twice as fast. As long as one processor in a module still uses KAPT, the stubs are generated, so I move a whole module at once." → [KAPT vs KSP](16-gradle-build-r8-delivery.md#kapt-vs-ksp)

**41. The build takes four minutes. How do you make it faster?** *(Staff)*
"I ask which build: a clean one, one after a small edit, or the one on CI. Then I look at a build scan to see what runs and why. The usual finds are: tasks that never come from the cache, the configuration cache being off, an `api` dependency that recompiles everything, KAPT, and variants nobody uses. I change one thing at a time and measure the same edit again. Shared build logic belongs in convention plugins and not in `buildSrc`, where a change can invalidate every build file. Splitting modules comes last, because it is the most work." → [A build-speed playbook](16-gradle-build-r8-delivery.md#a-build-speed-playbook)

**42. Is it worth detecting rooted phones in the app?** *(Staff)*
"Only as a hurdle. The attacker controls the phone and can change the check itself. Decisions about money or access belong on the server. Play Integrity helps, since Google's servers state whether app and device look genuine and *my* server verifies that statement. Even then it is one signal among others, and I would think about honest users with unusual phones before blocking anyone." → [Anti-tamper & integrity](18-security-and-privacy.md#anti-tamper--integrity)

**43. How do you find the cause of an ANR?** *(Senior)*
"I read the trace, starting with the thread `main`. If it is *Blocked*, the trace names the lock and I search for the thread that holds it. If it is waiting in a Binder call, another process is slow. If it is *Runnable*, either my code is busy or the thread got no processor time; the CPU times in the header tell me which. Tapping has a limit of five seconds, other events have other limits. Then I look in Play's vitals whether it is one phone model or all." → [Reading an ANR trace](15-crash-anr-and-observability.md#reading-an-anr-trace)

### CI/CD, Jenkins and GitHub Actions

**44. Why may pull requests read the shared build cache but not write to it?** *(Mid)*
"The cache stores task results by a key and later builds trust them. If anyone who opens a pull request could write entries, manipulated code could put a bad result there, and the release build would use it. So pull requests read, and only builds of the protected main branch write. The same reasoning keeps signing keys away from pull requests." → [27 · CI/CD](27-cicd-github-actions-jenkins-release.md)

**45. Two pull requests were green, and `main` is broken after merging both. How?** *(Senior)*
"Each was tested against an older `main`, not together with the other. One renamed a function, the other added a new call to the old name. Git sees no conflict. A merge queue solves it: it builds `main` plus the waiting changes in order (in GitHub Actions the event is `merge_group`) and merges only if that combination passes. For a small team it is enough to require that a branch is up to date before merging, at the price of more builds." → [27 · CI/CD](27-cicd-github-actions-jenkins-release.md)

**46. Our Jenkins builds fail at random, and the same commit passes elsewhere. Where do you look?** *(Senior)*
"At what is left over from earlier builds. A long-lived Jenkins agent keeps its workspace, Gradle daemons, lock files and emulator ports. Exit code 137 means that a process was killed, usually because memory ran out. A GitHub-hosted runner is a fresh machine every time, so these faults do not occur there, but it has to restore its caches. On Jenkins I would clean the workspace, limit memory and parallel builds per agent, or start each build in a new container." → [27 · CI/CD](27-cicd-github-actions-jenkins-release.md)

**47. The new version is at 10% and crashes. How do you roll back?** *(Staff)*
"I cannot, for the phones that have it. Android does not install a lower `versionCode` over a higher one; it answers `INSTALL_FAILED_VERSION_DOWNGRADE`. I halt the rollout first, so nobody else gets it. If the fault is behind a remote switch, I turn it off, which helps phones that already have the version. Then I ship a corrected build with a higher version code and start again at a small share. Play can also halt a release that is at 100% and serve the previous one, but again only to people who have not updated." → [Quality gates & release](25-best-practices-and-design-process.md#quality-gates--release)

### Media

**48. Why ExoPlayer instead of `MediaPlayer`?** *(Mid)*
"`MediaPlayer` is part of the phone. It behaves differently between manufacturers, has strict states in which a call throws, and does not let me change buffering or caching. ExoPlayer, in Jetpack Media3, is part of my app, so it is the same everywhere. It supports HLS and DASH, which adapt the quality to the network, and I can configure buffering (`LoadControl`), caching (`SimpleCache`) and DRM. It adds size to the app. For a short click sound, `SoundPool` is the better tool." → [28 · Media playback](28-media-exoplayer-mediaplayer-pipeline.md)

**49. `SurfaceView` or `TextureView` for video?** *(Senior)*
"`SurfaceView`, by default. The video goes to its own layer, which the display hardware can combine without a copy through the graphics chip. That saves power, keeps HDR, and is needed for protected video at Widevine level L1. `TextureView` draws the video like a normal view, so it can be rotated or blended freely, but it costs power, adds a frame or two of delay, and stays black for L1 content." → [28 · Media playback](28-media-exoplayer-mediaplayer-pipeline.md)

**50. A vertical video feed crashes after fast scrolling. Why?** *(Staff)*
"Probably every page creates its own player. Each needs a hardware decoder (`MediaCodec`), and a phone has only a few for all apps together. Creating the next one fails. I keep one player, or a very small pool, and attach it to the visible page. The next videos are not decoded in advance; I only load their first part into a `SimpleCache`, which costs disk and no decoder. I release the player when the app stops." → [28 · Media playback](28-media-exoplayer-mediaplayer-pipeline.md)

### Native code and hardware

**51. Why can you not store `JNIEnv*` in a global variable?** *(Senior)*
"It belongs to one thread. Used from another, it crashes or corrupts memory. `JavaVM*` is valid for the whole process, so I store that in `JNI_OnLoad`. A thread created in C++ calls `AttachCurrentThread` to get its own `JNIEnv*` and must call `DetachCurrentThread` before it ends. Objects have a similar rule: a local reference is valid only until the native method returns, so I create a global one to keep it, and delete it later." → [29 · NDK and JNI](29-ndk-jni-native-and-16kb-pages.md)

**52. Why do old native libraries fail on phones with 16 KB pages?** *(Senior)*
"The system maps a library into memory page by page (`mmap`), and its parts, the `LOAD` segments, must begin at multiples of the page size. Libraries linked for 4 KB pages do not, so `dlopen` fails or the phone needs a compatibility mode. There are two alignments: the segments inside the `.so`, and the place of the uncompressed `.so` inside the APK. I check the first with `llvm-objdump -p`, where each `LOAD` line should say `2**14` or more, and the second with `zipalign -c -P 16 -v 4`. NDK r28 or newer and AGP 8.5.1 or newer do both right by default. SDKs that contain `.so` files need new versions from their authors. Play requires support from apps that target API 35 or higher, and from 1 February 2027 it refuses updates without it." → [29 · 16 KB pages](29-ndk-jni-native-and-16kb-pages.md)

**53. The CameraX analyzer runs once and never again. Why?** *(Senior)*
"An image was not closed. The camera has only a few buffers, and `ImageProxy.close()` gives one back. If one path, such as an early return or an exception, skips it, the camera has nothing to write into. I close in `finally`, or, when a detector works asynchronously, in its completion callback, and not before it has finished reading." → [30 · Graphics & camera](30-graphics-shaders-camera-and-connectivity.md)

**54. Why does the second Bluetooth write return `false`?** *(Staff)*
"Android allows one GATT operation at a time per connection. The second call was made before the callback of the first. I put all reads, writes and the MTU request in one queue and start the next when the callback arrives, with a time limit in case it never does. I also call `close()`, not only `disconnect()`. Otherwise the phone's Bluetooth service keeps the client, and after some reconnects every attempt fails with status 133." → [30 · Bluetooth](30-graphics-shaders-camera-and-connectivity.md)

### Design and judgement

**55. You add a parameter with a default value to a library function. Is that safe?** *(Senior)*
"For ordinary Kotlin calls that are compiled again, yes. For code that is already compiled, no. The compiled method now has a different signature, so an SDK that was built with the old version crashes with `NoSuchMethodError`. I keep the old function and let it call the new one, or mark the parameter with `@IntroducedAt`. An ABI check in CI shows the removed line before release." → [24 · The update that breaks a stranger](24-library-design-and-publishing.md#step-6-the-update-that-breaks-a-stranger)

**56. How do you begin a feature when the request is "make it work offline"?** *(Senior)*
"I first ask what fails today and how often, and which part should work without a network: reading, or changing things too. Changing is much more work, because it needs an outbox and a rule for conflicts. Then I write a page with the problem, a measurable goal, what we leave out, the design and one rejected alternative, and ask Android, backend and test colleagues for objections. I build it behind a switch and turn it on in steps with limits written down beforehand." → [One feature from request to release](25-best-practices-and-design-process.md#the-request)

**57. Tell me about a mistake in production.** *(Any)*
There is no model answer, because it must be yours. Prepare one real case in five sentences: what users saw, how you noticed, what you did first to limit the damage, what the cause was, and what you changed so that this *kind* of fault is found earlier. Do not blame a colleague, and do not choose a "mistake" that is really a compliment. If your repair was "we are more careful now", think about which check could have found it. → [Change the process, not the person](25-best-practices-and-design-process.md#step-8-change-the-process-not-the-person)

**58. How do you run an A/B test in an Android app so that the result can be trusted?** *(Senior)*
"Before any code I write down one primary metric, guardrails such as crashes and cancellations with limits, one rule for shipping, and the date on which we decide. I calculate the number of people so that the *whole* rule, guardrails included, has a good chance to pass if the change is as good as we hope. A hash of the experiment's own salt and the account id gives each person a fixed arm, also offline. I freeze the answer for the session, so the screen never changes under a finger. The exposure is written to disk at the tap, in the same way in both arms, before anything of the variant loads. People without a config, without consent or on an old version are *not* control; they are not counted. On the agreed day I check the data first, starting with the sizes of the arms, and then apply the rule." → [31 · Build it on Android](31-ab-testing-and-experimentation.md#5--build-it-on-android)

**59. A 50/50 test shows 6,210 and 5,790 users, and the new version is winning. Do you ship?** *(Senior)*
"No, I do not even read the result. With 12,000 people, a fair split is this uneven only about once in 8,000 times. That is rare enough to stop, though not yet a proof of a fault. It is called a sample ratio mismatch. I compare the number of different accounts at each step: assigned, tapped according to the server's log, recorded. I look for losses, such as an exposure that one arm logs later, a crash, or a version without one of the arms, for duplicates, and for an effect of the variant on who gets that far. Even assignment alone does not name the cause. If the log confirms that one arm lost people, they are probably not like the others, so I do not reweight. I repair it and start again with a new salt." → [31 · The first number to check](31-ab-testing-and-experimentation.md#the-first-number-to-check-is-the-size-of-the-arms)

---

## Android system design questions

You get a sentence such as "Design an offline news feed" and about 40 minutes. The interviewer wants to see how you think with somebody, not whether you know the one solution. A usable plan for the time:

1. **Five minutes: questions.** Who uses it, what must work without a network, how much data, which phones? Say what you leave out.
2. **Five minutes: data.** The main tables or types, their ids, and what the server offers.
3. **Fifteen minutes: the main path.** Follow one action through the whole system, from the tap to the server and back.
4. **Ten minutes: what goes wrong.** No network, process death, double sending, a full disk, a second account.
5. **Five minutes: how you would know that it works.** Which numbers you measure and how you release it.

Here is the first question as you might say it. The others are shorter, with the points that an interviewer waits for.

### Design an offline-first feed

"Before I draw anything: should users only *read* offline, or also like and comment? … Reading and liking. How many items? … A few hundred recent ones are enough. Then I leave out comments and video.

The database is the only thing the screen reads. I have a table of posts with the server's id, and a table with the order of the feed, because the same post may appear in several lists. The server gives me pages with a cursor, so new posts do not shift the pages.

Follow the first start. The screen observes a query and shows whatever is there. Paging 3 loads more as the user scrolls: its `RemoteMediator` fetches a page and writes it to the database in one transaction, and the query updates the screen. The answer never goes directly to the screen, so online and offline look the same.

Now a like without a network. I write 'liked' and 'not yet sent' in one transaction. The screen changes at once. WorkManager sends it when there is a connection. It may send twice, so the request says 'liked = true' and not 'toggle'; repeating that does no harm. A refresh that arrives in between must not overwrite a like that was not sent yet, so merging skips that field for such rows.

What can go wrong? Process death is harmless, because everything is in the database. The table must not grow for ever, so I delete old rows, but never unsent ones. At sign-out I clear the tables. If the server rejects a like, I undo it and say so.

I would measure how often the feed opens with content on the first frame, the time until then, and how old unsent likes get. And I would test it with `adb shell am kill` between the like and the sync."

→ [Offline-first & sync](11-data-and-persistence.md#offline-first--sync) · [Paging 3](11-data-and-persistence.md#paging-3)

### Design an image-loading library

"The request is an address plus the size of the view. The size matters most: a 4000 × 3000 photo takes 48 MB in memory at 4 bytes per pixel, so I decode it at the size it is shown. I look first in a memory cache, limited by bytes and emptied from the least recently used, then in a disk cache with the downloaded file, then on the network. The memory key contains address, size and transformations.

Two views that ask for the same image share one download. `Bitmap.Config.HARDWARE` keeps the pixels only in graphics memory, which saves a copy. When a row is reused, its old request is cancelled, or a late image appears in the wrong row. Few decodes run at once, because each needs a lot of memory. When the system signals low memory, the memory cache shrinks.

Failures: a broken file, a very large image, a slow server. Each has a placeholder, and errors are not cached for long. I measure the share of memory hits, the decode time and dropped frames while scrolling."

→ [Bitmap memory](12-networking-serialization-images.md#bitmap-memory-fundamentals) · [Coil 3](12-networking-serialization-images.md#coil-3-)

### Design an analytics SDK

"The user is another developer, so I start with the call: `analytics.record(ScreenView("product"))`. It returns at once, never throws, and can be called from any thread. Events are typed, so names stay under control.

An event goes into a memory queue, a background coroutine writes it to a small database, and WorkManager sends batches when there is a network. The app can be stopped at any time, so what is not in the database yet is lost; I say so in the documentation. Each event has its own id, so the server can drop duplicates when a batch is sent twice. If the server is down, the waiting time grows, and the oldest events are deleted at a fixed limit.

Because it runs in someone else's app: few dependencies, no work at start-up, nothing personal in events, and nothing at all is sent before the app reports consent. Shrinker rules are inside the AAR, and an ABI check protects the published functions."

→ [Analytics](15-crash-anr-and-observability.md#analytics--product-observability) · [24 · Library design](24-library-design-and-publishing.md)

### Design a chat screen

"The hard parts are order, delivery and the end of the list. I store messages in Room, each with an id created on the phone *before* sending, plus the server's id and time once known. A sent message appears at once as 'sending', then 'sent' or 'failed, tap to retry'. The phone's id lets the server recognise a repeat.

While the screen is open, a WebSocket brings new messages. In the background, a push message wakes the app, and it asks the server for everything after the last one it knows. Push may be delayed or lost, so it is a hint and never the data itself. The server decides the order, because phone clocks are wrong.

The list is a `LazyColumn` with `reverseLayout` and the message id as key, so the position stays when older messages load. 'Typing' is sent at most every few seconds and never stored. The draft is saved as well. I test: send in flight mode, kill the process, come back."

→ [Lazy layouts](05-compose-ui-performance-and-adaptive.md#lazy-layouts) · [FCM](13-concurrency-and-background-work.md#fcm-as-a-background-trigger)

### Design a downloads engine

"I ask whether the user waits for it. A film for the flight: yes, with a notification and a cancel button. I store each download in a table: address, target file, bytes so far, total size, state. Unique work per file prevents doubles.

A download continues with an HTTP `Range` request from the stored position. I send the file's `ETag` along, a version mark from the server. If the file has changed, I start again. I write to a temporary file, check size and checksum, and rename it at the end, so nobody opens half a film. Before starting I check the free space.

Failures get names: no network means wait, a full disk means tell the user, 404 means give up. Long user-started transfers have their own job type, and other data-sync foreground work has a daily limit on recent Android versions. I limit parallel downloads and respect 'Wi-Fi only'."

→ [WorkManager](13-concurrency-and-background-work.md#workmanager) · [Files & storage](11-data-and-persistence.md#files--storage)

### Design a feature-flag system

"A flag answers one question while the app runs, and it must always have an answer. So each flag has a default in the code. At start I use the values stored last time and never wait for the network. New values are fetched in the background and used from the next start, so that a screen does not change under the user's finger. A kill switch is the exception: it applies as soon as possible.

The server decides by account or installation id, so one person always gets the same answer, and a share of 10% stays the same people when it grows to 20%. In code, flags are typed and listed in one file with an owner and an end date. A test fails when the date has passed.

I record which flags were on in crash reports. Two flags give four combinations, so I test the ones that will be live and remove old flags quickly."

→ [Remote Config](20-firebase-and-play-services.md) · [Team conventions](25-best-practices-and-design-process.md#team-conventions)

### Make cold start 40% faster

"I first measure where the time goes, on a slow phone with a release build: Macrobenchmark for the number, Perfetto for the parts. Without that I cannot say whether 40% is possible.

Suppose the start takes 2.0 seconds and the trace shows 0.7 s for SDKs that start themselves through content providers, 0.5 s waiting for a request before the first content, and 0.3 s for code that runs for the first time. Then I start SDKs only when needed, or when the main thread is idle (`IdleHandler`), show stored content at once and refresh later, and add a Baseline Profile. If that removes 0.6, 0.4 and 0.1 seconds, 0.9 remain, 55% less.

I change one thing at a time. And I check that the work was not merely moved into the first second after the start, where it makes scrolling stutter. A benchmark in CI keeps the result, because start-up time creeps back with each new SDK."

→ [App startup](14-performance-and-memory.md#app-startup) · [Benchmarking](14-performance-and-memory.md#benchmarking)

### Design a short video feed

"The user swipes and expects the next video at once. The scarce resources are hardware decoders, data and battery. I use one player, or two at most, and attach it to the page in front. The next two or three videos are not decoded; I load their first few hundred kilobytes into a disk cache, so the player can begin from there. A still image covers the change.

If the user swipes fast, I cancel downloads for pages already passed. On mobile data I load less in advance and limit the quality. Buffer sizes (`DefaultLoadControl`) are smaller than for a film, since most videos are left early.

In `onStop` the player pauses and releases its decoder. A phone call takes the audio focus, and I react to that. A `MediaSession` lets headphones and the system control playback. I measure the time from swipe to first picture, interruptions per hour, and the megabytes that were loaded and never watched."

→ [28 · Media playback](28-media-exoplayer-mediaplayer-pipeline.md)

---

## Decision tables

🟢 is the usual choice today, 🟠 depends on your case, 🔵 is what you meet in older code, 🔴 is to be avoided.

### Where do I put this data?
| Need | Use | Chapter |
|---|---|---|
| A few typed key/values, observable, async | **Preferences DataStore** 🟢 | [11](11-data-and-persistence.md) |
| A structured settings object with a schema | **Proto DataStore** 🟢 | [11](11-data-and-persistence.md) |
| Data you search, sort or relate, and the source for offline screens | **Room** 🟢 | [11](11-data-and-persistence.md) |
| Legacy key/values you haven't migrated | `SharedPreferences` 🔵 | [11](11-data-and-persistence.md) |
| Secrets/tokens | Encrypted with a key from the Android Keystore and excluded from backup. `EncryptedSharedPreferences` is deprecated 🔴 | [18](18-security-and-privacy.md) · [23](23-authentication-and-identity.md) |
| Large binaries / media | Files + `MediaStore`/SAF, store the **URI or MediaStore id** in the DB | [11](11-data-and-persistence.md) |
| Transient UI state | `ViewModel` / `remember` | [07](07-lifecycle-viewmodel-navigation.md) |
| Must survive process death | `SavedStateHandle` / `rememberSaveable` / disk | [07](07-lifecycle-viewmodel-navigation.md) |

### What survives what?
| Mechanism | Rotation | Process death, then back through Recents | App closed and opened anew |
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
| Each event to one consumer, while the process lives | `Channel` |
| Legacy/Java interop, lifecycle-bound observation | `LiveData` 🔵 |
| CPU-bound work | `Dispatchers.Default` |
| Blocking I/O | `Dispatchers.IO` |
| At most n *blocking* calls at once | `Dispatchers.IO.limitedParallelism(n)` |
| At most n suspending operations at once, such as uploads | `Semaphore(n)` with `withPermit` |

📚 [03 · Coroutines & Flow](03-coroutines-and-flow.md)

### Which background mechanism?
| Requirement | Use |
|---|---|
| Deferrable, must survive reboot/process death | **WorkManager** 🟢 |
| User-visible, must run now, long-running | **Foreground service** (with a type; `dataSync` and `mediaProcessing` get 6 hours a day each) |
| A long upload or download that the user started, Android 14+ | **User-initiated data transfer job** (`setUserInitiated`) |
| Exact user-facing time (alarm clock, calendar) | **AlarmManager** `setExactAndAllowWhileIdle` + permission |
| Useful only while this screen exists, including during a rotation | Coroutine in `viewModelScope` |
| Only while the screen is visible, such as location updates | Collect with `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()` |
| Triggered by server | A push message (**FCM**), which starts WorkManager |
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
| Standard video, HDR10/Dolby Vision, or Widevine L1 DRM | **`SurfaceView`** (`PlayerSurface` default) 🟢 | Has its own layer, which the display hardware combines without a copy: less power, and required for protected L1 video |
| The video must be rotated, blended or clipped like an ordinary view | **`TextureView`** 🟠 | Every frame is copied through the graphics chip: more power, and **protected L1 video stays black** |
| Background audio/podcast + lock screen / Bluetooth / Auto | **`MediaSessionService` + `MediaController`** 🟢 | The player lives in a service and goes on when the screen is closed |
| Video trim, resize, or HDR-to-SDR tone-map for upload | **Media3 `Transformer`** 🟢 | Uses the phone's own video hardware, so you do not have to ship FFmpeg |

📚 [28 · Media Playback, ExoPlayer & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md)

### Which CI/CD & release tool?
| Need | Use | Why |
|---|---|---|
| Your code is on GitHub and you do not want to run servers | **GitHub Actions** (with `gradle/actions/setup-gradle`) 🟢 | A fresh machine for each job, hardware support for emulators on Linux, login to clouds without stored keys, merge queues |
| Builds must run inside your own network or on your own hardware | **Jenkins** (Declarative `Jenkinsfile` + Shared Libraries) 🟢 | Full control and no fee per minute; you maintain and clean the machines |
| Uploading the app bundle and `mapping.txt` to Play from Gradle | **Gradle Play Publisher (GPP)** 🟢 | Knows your build variants, needs no Ruby |
| Cross-platform (Android + iOS) release lanes, changelogs & Slack/Jira orchestration | **Fastlane (`supply`)** 🟢 | Shared mobile release scripting across Android and iOS teams |

📚 [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md)

---

## Commonly confused pairs

In an interview, answer a "what is the difference" question with the difference *and* the case in which it matters.

| A vs B | The real difference | Taught in |
|---|---|---|
| `val` vs `const val` | `const` is inlined into call sites at compile time → changing it requires recompiling consumers (binary-compat hazard) | [01](01-kotlin-language-deep-dive.md) |
| `lateinit` vs `by lazy` | `lateinit`: mutable, you set it, throws if unset, no primitives. `lazy`: immutable, computed on first read, thread-safe by default | [01](01-kotlin-language-deep-dive.md) |
| Extension fn vs member fn | Extensions are **static, resolved at compile time** — no polymorphism, members always win | [01](01-kotlin-language-deep-dive.md) |
| `List` vs `ImmutableList` | `List` is a read-only *interface*, the underlying object may still be mutated. Only `PersistentList`/`ImmutableList` guarantee immutability (and Compose stability) | [02](02-kotlin-stdlib-and-apis.md) · [04](04-compose-internals-and-state.md) |
| `Sequence` vs `Iterable` | Sequence is lazy per-element; Iterable is eager per-operation. Sequences win on large/short-circuited chains, lose on small lists | [02](02-kotlin-stdlib-and-apis.md) |
| `launch` vs `async` | `launch` → `Job`, a failure goes to the parent at once. `async` → `Deferred`, `await()` throws the failure too, and a normal parent is still cancelled | [03](03-coroutines-and-flow.md) |
| `coroutineScope` vs `supervisorScope` | One child fails: the others are cancelled vs the others go on | [03](03-coroutines-and-flow.md) |
| `withContext` vs `launch` | `withContext` suspends and returns a value; `launch` starts concurrent work and returns a `Job` | [03](03-coroutines-and-flow.md) |
| `StateFlow` vs `SharedFlow` | StateFlow: always has a value, conflates, **drops equal values**. SharedFlow: configurable replay/buffer, no equality filter | [03](03-coroutines-and-flow.md) |
| `combine` vs `zip` | `combine` emits on **any** upstream emission (using latest of each); `zip` pairs emissions 1:1 and waits | [03](03-coroutines-and-flow.md) |
| `flatMapLatest` vs `flatMapMerge` vs `flatMapConcat` | On a new value: cancel the previous inner flow; run both; finish the first and then start the next | [03](03-coroutines-and-flow.md) |
| `collectAsState` vs `collectAsStateWithLifecycle` | The latter stops collecting when the lifecycle drops below STARTED — **use it on Android** | [07](07-lifecycle-viewmodel-navigation.md) · [03](03-coroutines-and-flow.md) |
| `Main` vs `Main.immediate` | `immediate` executes inline if already on the main thread (no extra frame delay) | [03](03-coroutines-and-flow.md) |
| `setValue` vs `postValue` (LiveData) | `postValue` is async and **drops intermediate values** if called rapidly | [07](07-lifecycle-viewmodel-navigation.md) |
| ViewModel vs SavedStateHandle | Config change only vs config change **and** process death | [07](07-lifecycle-viewmodel-navigation.md) |
| `Activity` context vs `applicationContext` | Has the theme, can show dialogs, ends with the screen vs lives as long as the process and must not be used for dialogs or themed views | [06](06-app-components-manifest-resources.md) |
| Fragment vs `viewLifecycleOwner` | The fragment outlives its view — observing with `this` leaks the old view | [06](06-app-components-manifest-resources.md) · [07](07-lifecycle-viewmodel-navigation.md) |
| `@Binds` vs `@Provides` | `@Binds` is an abstract 1:1 interface→impl mapping (cheaper generated code); `@Provides` runs real construction code | [10](10-dependency-injection.md) |
| `@Singleton` (Dagger) | Means "one per component instance", **not** "global" | [10](10-dependency-injection.md) |
| `api` vs `implementation` | `api` leaks the dependency onto consumers' compile classpath → ABI changes force wide recompiles | [09](09-architecture-and-modularization.md) |
| KAPT vs KSP | KAPT generates Java stubs for `javac` processors (slow); KSP reads Kotlin symbols directly and can be up to twice as fast | [16](16-gradle-build-r8-delivery.md) |
| `minSdk`/`targetSdk`/`compileSdk` | Lowest supported / behaviour-change opt-in / API surface you compile against | [00](00-introduction.md) |
| ProGuard vs R8 | R8 is the current default and does shrink+optimise+obfuscate+dex in one pass | [16](16-gradle-build-r8-delivery.md) |
| APK vs AAB | You upload an AAB; Play generates optimised split APKs per device | [16](16-gradle-build-r8-delivery.md) |
| A/B test vs staged rollout | Random groups in the same version and the same weeks: did the change *cause* an improvement? vs a growing share of users gets a new version: does it do harm? | [31](31-ab-testing-and-experimentation.md) · [15](15-crash-anr-and-observability.md) |
| Assignment vs exposure | The draw that gives a person a variant vs the moment they reach the place where the variants differ. Comparing everybody as assigned avoids choosing people by what they did later, but still needs a valid draw, reliable outcomes, and arms that do not influence each other. Count from the exposure only if it comes before any effect of the variant and is logged alike in both arms | [31](31-ab-testing-and-experimentation.md) |
| Not significant vs practically no difference | Chance could explain it, perhaps because of too few people vs shown only if the whole confidence interval lies inside a small range around zero that was fixed beforehand, on *both* sides | [31](31-ab-testing-and-experimentation.md) |
| `requestLayout()` vs `invalidate()` | Re-measure/layout the tree vs redraw only | [08](08-view-system-and-recyclerview.md) |
| `Serializable` vs `Parcelable` | Java's general mechanism, slower because it uses reflection vs Android's own, made for passing data between processes; not for storing data | [06](06-app-components-manifest-resources.md) |
| Espresso vs Robolectric | A tool that operates views, usually on a real device or emulator vs Android's framework code running on your computer, with "shadows" in place of hardware and system services (fast, less faithful) | [17](17-testing.md) |
| Fake vs Mock | A working lightweight implementation vs a recorded/verified stub — **prefer fakes** | [17](17-testing.md) |
| Cold vs hot flow | Producer starts per collector vs producer runs independently of collectors | [03](03-coroutines-and-flow.md) |
| `Mutex` vs `synchronized` | `Mutex.withLock` **suspends**; `synchronized` **blocks a thread** (never use it around suspension) | [03](03-coroutines-and-flow.md) |
| `MediaPlayer` vs `ExoPlayer` (Media3) | Part of the phone, varies between manufacturers, little to configure vs part of your app, supports HLS and DASH with adaptive quality, own buffering and caching | [28](28-media-exoplayer-mediaplayer-pipeline.md) |
| `SurfaceView` vs `TextureView` | Own layer, less power, HDR and protected video vs copied like an ordinary view, more power, no protected L1 video | [28](28-media-exoplayer-mediaplayer-pipeline.md) |
| Upload key vs App Signing key | You sign the upload with the first and can have it replaced if it is lost vs Google signs what users install with the second. Sign-in, Maps and passkeys need the fingerprints of the *second*. Google makes separate keys for each app, three for a new one; register all of them | [16](16-gradle-build-r8-delivery.md) · [27](27-cicd-github-actions-jenkins-release.md) |
| GitHub Actions runner vs stateful Jenkins agent | A new machine for each job vs a machine that keeps files, daemons and locks from earlier jobs unless you clean it | [27](27-cicd-github-actions-jenkins-release.md) |
| `JavaVM*` vs `JNIEnv*` | Process-global (safe to cache in `JNI_OnLoad`) vs strictly **thread-local** (never share across threads; call `AttachCurrentThread`) | [29](29-ndk-jni-native-and-16kb-pages.md) |
| JNI local vs global reference | Freed when the native method returns, so delete it yourself in long loops vs stays valid across calls and threads until `DeleteGlobalRef` | [29](29-ndk-jni-native-and-16kb-pages.md) |
| BLE `disconnect()` vs `close()` | Ends the connection vs releases the client in the phone's Bluetooth service. Without `close()`, later connections fail with status 133 | [30](30-graphics-shaders-camera-and-connectivity.md) |
| Nav 2.8+ `@Serializable` routes vs Nav 3 | Typed routes on top of `NavController`, which owns the back stack vs `NavDisplay`, where the back stack is a list that *you* own | [07](07-lifecycle-viewmodel-navigation.md) |

---

## Numbers every Android engineer should know

| Number | What it is | Taught in |
|---|---|---|
| **16.7 / 11.1 / 8.3 ms** | Frame budget at 60 / 90 / 120 Hz | [05](05-compose-ui-performance-and-adaptive.md) · [14](14-performance-and-memory.md) |
| **~700 ms** | "Frozen frame" threshold | [14](14-performance-and-memory.md) |
| **~1 MB** | Binder transaction buffer, **shared per process** | [19](19-platform-internals.md) |
| **no safe size** | For saved instance state. The whole tree of saved values shares the 1 MB Binder buffer, so save ids and not content | [07](07-lifecycle-viewmodel-navigation.md) |
| **2 MB** | The buffer (`CursorWindow`) through which Android's own SQLite classes return rows; one larger row throws | [11](11-data-and-persistence.md) |
| **10 KB** | WorkManager `Data` payload limit | [13](13-concurrency-and-background-work.md) |
| **4 KB** | FCM message payload limit | [20](20-firebase-and-play-services.md) |
| **5 s** | Limit for handling a touch or key before an ANR. `startForeground()` was long documented with the same limit and now says "a few seconds" | [15](15-crash-anr-and-observability.md) · [13](13-concurrency-and-background-work.md) |
| **10 s / 60 s** | Broadcast ANR timeout (foreground / background). Since Android 14, up to twice that when the processor is overloaded | [15](15-crash-anr-and-observability.md) |
| **20 s / 200 s** | Service-start ANR timeout (foreground / background) | [15](15-crash-anr-and-observability.md) |
| **6 h in 24 h** | Running time in the background for `dataSync` and for `mediaProcessing` foreground services, counted separately (apps targeting API 35+) | [13](13-concurrency-and-background-work.md) |
| **15 min** | Minimum `PeriodicWorkRequest` interval | [13](13-concurrency-and-background-work.md) |
| **64K** | Method references per dex file | [16](16-gradle-build-r8-delivery.md) |
| **64 / 5** | OkHttp `Dispatcher` maxRequests / maxRequestsPerHost | [12](12-networking-serialization-images.md) |
| **150** | JobScheduler jobs per app (100 before API 31) | [13](13-concurrency-and-background-work.md) |
| **16 × p(1 − p) ÷ d²** | Rough number of people needed in *each* of two equal arms of an A/B test with a yes/no outcome (5% false alarms, 80% power); *d* is the absolute change. Half the change needs four times the people. Guardrails need their own number, with the distance to the limit as *d* | [31](31-ab-testing-and-experimentation.md) |
| **27%** | False alarms in a simulated five-week test if you look daily and stop at p < 0.05, instead of about 5% | [31](31-ab-testing-and-experimentation.md) |
| **500** | Different event names of your own that Google Analytics accepts per app user | [15](15-crash-anr-and-observability.md) |
| **5 000 ms** | The canonical `SharingStarted.WhileSubscribed` timeout | [03](03-coroutines-and-flow.md) |
| **48 dp** | Smallest touch target | [05](05-compose-ui-performance-and-adaptive.md) |
| **4.5 : 1 / 3 : 1** | Contrast needed for normal text / for large text and icons | [05](05-compose-ui-performance-and-adaptive.md) |
| **1.09% / 0.47% / 8%** | Google Play's limits for users who see a crash / an ANR per day / either of them on one phone model | [15](15-crash-anr-and-observability.md) |
| **-128..127** | `Integer` autobox cache range | [02](02-kotlin-stdlib-and-apis.md) |
| **16 KB** | Memory page size that native libraries must support in apps targeting API 35+ (`align 2**14`). Play refuses updates without it from 1 February 2027 | [29](29-ndk-jni-native-and-16kb-pages.md) |
| **a few** | Hardware video decoders, shared by all apps. Ask the phone with `maxSupportedInstances`; it is why one player per feed row fails | [28](28-media-exoplayer-mediaplayer-pipeline.md) |
| **16 / 512** | JNI local references: 16 guaranteed per call; before API 26 at most 512. Newer versions set no limit, but the objects stay in memory until the call returns | [29](29-ndk-jni-native-and-16kb-pages.md) |
| **23 B / 517 B** | Smallest and largest Bluetooth LE packet (MTU). Without `requestMtu`, 20 bytes are left for your data | [30](30-graphics-shaders-camera-and-connectivity.md) |
| **~32** | Bluetooth GATT clients for the whole phone on many versions; after that, connecting fails with status 133 | [30](30-graphics-shaders-camera-and-connectivity.md) |

---

## Tooling & adb cheatsheet

Replace `<pkg>` with your application id. These commands act on a connected phone. On Windows, put everything after `adb shell` in double quotes when it contains a `|`, so that the filter runs on the phone.

```bash
# Lifecycle / process death
adb shell am kill <pkg>                       # simulate process death (app must be backgrounded)
adb shell am start -S -W <pkg>/<activity>     # stop the app, start it cold and show the time
adb shell am force-stop <pkg>

# Permissions & state
adb shell pm grant <pkg> android.permission.CAMERA
adb shell pm revoke <pkg> android.permission.CAMERA
adb shell pm clear <pkg>
adb shell pm get-app-links <pkg>              # App Links verification status

# Background execution
adb shell dumpsys deviceidle force-idle       # force Doze (undo: deviceidle unforce)
adb shell am set-standby-bucket <pkg> rare
adb shell dumpsys jobscheduler | grep <pkg>

# Diagnostics
adb shell dumpsys meminfo <pkg>               # PSS/RSS, private dirty
adb shell dumpsys activity lastanr            # the most recent ANR
adb shell dumpsys gfxinfo <pkg> framestats
adb shell dumpsys package dexopt              # how each app is compiled; find yours (speed-profile = by profile)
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
| Why did my process end? | `ApplicationExitInfo`, or `adb shell dumpsys activity exit-info <pkg>` |
| Is startup actually fast? | **Macrobenchmark** `StartupTimingMetric` |
| Why is my build slow? | **Build scan** (`--scan`) |

---

## The trap list (production gotchas)

Read the list once and mark the ones that your own app could contain today. The number at the end is the chapter that explains the fix.

1. `runCatching`/`catch (e: Exception)` **swallows `CancellationException`** and breaks structured concurrency. ([03](03-coroutines-and-flow.md))
2. `StateFlow` **drops emissions that are `equals()`** to the current value — mutating a list in place then re-emitting does nothing. ([03](03-coroutines-and-flow.md))
3. Leaving out `cachedIn(viewModelScope)` → after a rotation the list loads from the first page again, and collecting the same `PagingData` twice throws. Transformations go *before* `cachedIn`. ([11](11-data-and-persistence.md))
4. Observing with `this` instead of `viewLifecycleOwner` in a Fragment → leaked view. ([07](07-lifecycle-viewmodel-navigation.md))
5. Not nulling `_binding` in `onDestroyView` → leaked binding. ([08](08-view-system-and-recyclerview.md))
6. `ComposeView` in a Fragment with the default `ViewCompositionStrategy` → remembered state is lost when the view is detached and attached again. ([04](04-compose-internals-and-state.md))
7. Storing an `Activity`/`View`/themed `Context` in a singleton or `ViewModel` → leak. ([14](14-performance-and-memory.md))
8. A non-static `Handler` with a delayed message → keeps the Activity alive. ([13](13-concurrency-and-background-work.md))
9. `SharedPreferences.apply()` still blocks the main thread when an Activity stops and in service callbacks, via `QueuedWork` → ANR. ([11](11-data-and-persistence.md))
10. Two `DataStore` instances for the same file → `IllegalStateException`. ([11](11-data-and-persistence.md))
11. Room `Flow` re-emits on **any** write to the table, not just your rows → add `distinctUntilChanged`. ([11](11-data-and-persistence.md))
12. Shipping without exporting/committing Room schema JSON → untestable migrations. ([11](11-data-and-persistence.md))
13. `fallbackToDestructiveMigration()` in production → silent data loss. ([11](11-data-and-persistence.md))
14. Concurrent 401s each firing a token refresh → refresh stampede + logout loops. ([12](12-networking-serialization-images.md))
15. `HttpLoggingInterceptor(BODY)` left on in release → PII in logcat. ([12](12-networking-serialization-images.md))
16. Certificate pinning with no backup pin → app-wide outage on cert rotation. ([12](12-networking-serialization-images.md))
17. Gson producing `null` in a non-null Kotlin field via `Unsafe` → NPE far from the cause. ([12](12-networking-serialization-images.md))
18. Missing R8 keep rules for reflection/serialization, or a Gson rule with `<fields>` but no `<init>(...)` → works in debug, crashes in release. ([16](16-gradle-build-r8-delivery.md))
19. Losing `mapping.txt` → undecodable crash reports forever. ([15](15-crash-anr-and-observability.md))
20. `targetSdk 36` without handling insets (the space taken by system bars and keyboard) → content under the system bars. ([05](05-compose-ui-performance-and-adaptive.md))
21. `targetSdk 36` still using `onBackPressed()` → back button does nothing. ([07](07-lifecycle-viewmodel-navigation.md))
22. Relying on `screenOrientation="portrait"` → ignored on large screens (shorter side ≥ 600 dp) for apps targeting API 36+. ([05](05-compose-ui-performance-and-adaptive.md))
23. `PendingIntent` without an explicit mutability flag (`FLAG_IMMUTABLE` unless mutability is required) → crash on Android 12+ if the app targets API 31+. A mutable one can be a security hole. ([06](06-app-components-manifest-resources.md))
24. A component with an `<intent-filter>` and no `android:exported` → the app cannot be installed on Android 12+ if it targets API 31+. ([06](06-app-components-manifest-resources.md))
25. Registering a receiver in code without `RECEIVER_EXPORTED` or `RECEIVER_NOT_EXPORTED` → crash if the app targets API 34+. Receivers only for system broadcasts are exempt. ([06](06-app-components-manifest-resources.md))
26. Foreground service without a declared type → crash if the app targets API 34+. ([13](13-concurrency-and-background-work.md))
27. Slow work before `startForeground()` → `ForegroundServiceDidNotStartInTimeException`. ([13](13-concurrency-and-background-work.md))
28. `ImageProxy` not closed in CameraX `ImageAnalysis` → analyzer stalls. ([30](30-graphics-shaders-camera-and-connectivity.md))
29. Unverified custom-scheme deep links → hijackable by another app. ([06](06-app-components-manifest-resources.md))
30. Content instead of ids in `onSaveInstanceState` → `TransactionTooLargeException`. ([07](07-lifecycle-viewmodel-navigation.md))
31. Assuming that `ANDROID_ID` identifies the phone → it differs per signing key, user and device, and changes after a factory reset. ([18](18-security-and-privacy.md))
32. `@HiltWorker` without removing WorkManager's default initializer → the worker cannot be created, and its work fails. ([10](10-dependency-injection.md))
33. `JobService.onStartJob` runs on the **main thread**. ([13](13-concurrency-and-background-work.md))
34. `GlobalScope` work outliving the screen that started it. ([03](03-coroutines-and-flow.md))
35. Blocking calls that never return on `Dispatchers.IO` → all its places are taken and other work waits. ([03](03-coroutines-and-flow.md))
36. Benchmarking a **debug** build and drawing conclusions. ([14](14-performance-and-memory.md))
37. Judging Compose performance without R8 + Baseline Profiles. ([05](05-compose-ui-performance-and-adaptive.md))
38. Sign-in works in debug, fails in release → the fingerprints of the Play **app-signing** keys were never registered (SHA-1 for Google sign-in, SHA-256 for App Links and passkeys). ([23](23-authentication-and-identity.md))
39. `mutableStateOf(mutableListOf<String>())` and then `.add()` on the inner list → no recomposition. ([04](04-compose-internals-and-state.md))
40. Missing `key` in `LazyColumn` items → wrong scroll/animation state on reorder. ([05](05-compose-ui-performance-and-adaptive.md))
41. Calling `ExoPlayer` from another thread than its own → `IllegalStateException: Player is accessed on the wrong thread`. ([28](28-media-exoplayer-mediaplayer-pipeline.md))
42. Creating an `ExoPlayer` per item in a `VerticalPager`/`LazyColumn` → no hardware decoder left, playback fails; share one player and preload with `SimpleCache`. ([28](28-media-exoplayer-mediaplayer-pipeline.md))
43. Letting builds of untrusted pull requests write to the shared Gradle cache → manipulated results end up in release builds. ([27](27-cicd-github-actions-jenkins-release.md))
44. Using double-quoted `sh """..."""` with Jenkins credentials → Groovy puts the secret into the command text, where other processes and logs can see it. Use single quotes. ([27](27-cicd-github-actions-jenkins-release.md))
45. Using a `JNIEnv*` from another thread → native crash. Creating local references in a long loop without `DeleteLocalRef` → memory fills up (before API 26, an abort after 512). ([29](29-ndk-jni-native-and-16kb-pages.md))
46. Native libraries aligned to 4 KB (`align 2**12`) → they fail to load on phones with 16 KB pages, and Play refuses the update from 1 February 2027. ([29](29-ndk-jni-native-and-16kb-pages.md))
47. Firing back-to-back `BluetoothGatt` reads/writes without waiting for the previous callback → second call silently returns `false`. ([30](30-graphics-shaders-camera-and-connectivity.md))
48. `gatt.disconnect()` without `gatt.close()` → the phone's Bluetooth service keeps the client until new connections fail with status 133. ([30](30-graphics-shaders-camera-and-connectivity.md))
49. Adding a parameter with a default value to a published library function → `NoSuchMethodError` in code that was compiled earlier. ([24](24-library-design-and-publishing.md))
50. Cached rows without an account → the next person who signs in sees them. ([25](25-best-practices-and-design-process.md))
51. Treating every failed token refresh as a logout → users are signed out by a server fault or a tunnel. Only `invalid_grant` ends the session. ([12](12-networking-serialization-images.md))
52. A `signature` permission between two of your apps → works with local builds, refused from Play, because each app gets its own signing key unless you choose a shared one. ([18](18-security-and-privacy.md))
53. A used-up `dataSync` quota → `startForeground()` throws inside the service on Android 15+; catch it there and hand the work to WorkManager. ([13](13-concurrency-and-background-work.md))

---

## 🧩 Design patterns in play — the master map

Interviewers like to ask where Android itself uses a pattern. For looking up; the marks mean 🟡 roughly the pattern and ⚠️ often named wrongly.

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

> Naming a pattern is easy. It is more convincing to say which class plays which part. For example:
> *"OkHttp's chain is Chain of Responsibility — the Handler is `Interceptor`,
> the request context is `Chain`, and `chain.proceed()` is the delegate-to-successor call.
> Application interceptors sit before the retry/redirect handler, which is why they run once
> per call and network interceptors run once per network request."*

---

## ✅ Best practices checklist

- 🔴 Never block the main thread — enforce it with `StrictMode` in debug builds.
- 🔴 Assume process death on every screen; persist anything the user typed.
- 🔴 Never retain an `Activity`/`View`/themed `Context` beyond its lifecycle.
- 🔴 Measure performance only in **release** builds on **low-end** devices.
- 🔴 Keep `mapping.txt` for every shipped release.
- 🔴 Never ship secrets in the APK; never log personal data or tokens.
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
- 🟠 Release in stages, with limits written down beforehand and a remote switch for new features.
- 🟠 Delete a feature flag once it has fully rolled out.
- 🟠 Write the decision rule of an A/B test before it starts, and check the sizes of the arms before you read the result ([31](31-ab-testing-and-experimentation.md)).
- 🟢 Work answers out from the five pressures of [chapter 00](00-introduction.md#the-five-forces-that-shaped-every-android-api) instead of memorising details.

---

## Before you go in

Tonight, do three things and then stop. Say the [60-second model](#the-60-second-model) aloud once. Choose one app or feature that you know well, and prepare to explain one decision in it, one alternative you rejected, and one thing that went wrong. Pick the three questions above that you would least like to be asked, and read the linked sections.

In the interview, think aloud, ask when a question is unclear, and say what you do not know. The person opposite is trying to imagine working with you.

If you have read the guide in the order of the [README](README.md), this was the last stage. What remains are the special subjects of stage 6, for when your work needs them.

---

**Previous:** [← 25 · Best Practices & Design Process](25-best-practices-and-design-process.md) · **Index:** [README](README.md) · **Next:** [27 · CI/CD, GitHub Actions, Jenkins & Release Automation →](27-cicd-github-actions-jenkins-release.md)
