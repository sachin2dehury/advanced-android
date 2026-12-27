# 03 · Coroutines & Flow

> An Android screen is drawn by one thread. Coroutines let that thread start slow work, get on with drawing, and pick the work up again when the result arrives. They also give every piece of work an owner, so it stops when nobody needs it.

You need chapters 01 and 02 (lambdas, classes, collections) and nothing about threads. The chapter is in three parts:

1. **Start here:** [your first coroutine, from a frozen button to a live screen](#-beginner-mental-model--60-second-intuition).
2. **The core:** [Suspend functions](#suspend-functions-continuations-and-the-generated-state-machine) · [Context & Job](#coroutinecontext-and-job) · [Structured concurrency](#structured-concurrency) · [Cancellation](#cancellation-timeouts-and-cleanup) · [Dispatchers](#dispatchers-threading-and-main-safety) · [Flow](#flow-fundamentals) · [State & events](#stateflow-sharedflow-livedata-and-events) · [Operators](#flow-operator-field-guide) · [Android integration](#android-integration)
3. **Professional tools:** [Callback interop](#callback-interop) · [Channels & locks](#backpressure-channels-select-mutex-and-semaphore) · [Testing](#testing-coroutines-and-flow) · [Failures & debugging](#failure-modes-and-debugging) · [Exercises](#exercises)

For looking things up later: [Async history](#async-history-callbacks-asynctask-loaders-rxjava-coroutines) · [Definitions](#precise-definitions) · [Reference index](#reference-index) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, read each core section down to its example and its caveats. The boxes marked "Under the hood" explain library internals; skip them until the everyday behaviour feels natural, because nothing in the core depends on them.

Library behaviour was checked against `kotlinx.coroutines` 1.11.0, the stable release as of December 2026.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The bug: a button that freezes the app

A shopping app has a Refresh button. This is its click handler:

```kotlin
fun onRefreshClicked() {
    showSpinner()
    val price = readPriceFromSlowFile()   // takes 1 second
    showPrice(price)
}
```

You tap Refresh. The spinner never appears, scrolling stops, and after a second everything jumps to the new price at once.

A **thread** is one worker that executes code line by line. Android gives each app one special worker, the **main thread**, and only that worker may draw the screen and handle touches. While it waits inside `readPriceFromSlowFile()`, it cannot draw even the spinner you just asked for. We say the call **blocks** the thread: the worker stands still until the answer comes. If a touch waits about five seconds for a blocked main thread, Android shows the "App isn't responding" dialog, known as an **ANR**. (For network calls Android is stricter still: a blocking request on the main thread normally throws `NetworkOnMainThreadException`.)

### The fix: pause the work and free the worker

```kotlin
class PriceViewModel(private val shop: PriceService) : ViewModel() {
    var status by mutableStateOf("")
        private set

    fun onRefreshClicked() {
        viewModelScope.launch {
            status = "Loading"
            val price = shop.price()   // pauses here for 1 second
            status = "₹$price"
        }
    }
}

interface PriceService {
    suspend fun price(): Int
}
```

Take the new words one at a time.

- **`suspend`** marks a function that is allowed to *pause* and continue later. While it is paused it does not hold a thread. That is the opposite of blocking.
- **`launch { … }`** starts a **coroutine**: a piece of work that can pause and resume. `launch` does not wait for the result. As soon as the work pauses, `onRefreshClicked` can finish and the main thread goes back to drawing.
- **`viewModelScope`** is the coroutine's owner. A `ViewModel` is the Android object that holds a screen's data ([chapter 07](07-lifecycle-viewmodel-navigation.md)). When the user leaves the screen for good, this **scope** stops every coroutine started in it.
- `mutableStateOf` holds a value the screen displays. Chapter 04 explains it; here, read it as "assigning to `status` updates the text on screen".

(This first version assumes that the call succeeds. An exception that nobody catches inside `launch` crashes the app. [Structured concurrency](#structured-concurrency) shows where to catch it.)

A suspend function can only be called from another suspend function or from inside a coroutine. That is why the compiler rejects `shop.price()` in a plain click handler: a plain function has no way to pause.

### See the pause for yourself

`delay` is a suspend function that waits without blocking. `runBlocking` is a bridge for small command-line programs and tests: it starts a coroutine and holds the calling thread until it finishes. Never use it in a click handler, where holding the thread is the original bug.

```kotlin
fun main() = runBlocking {
    println("start")
    val job = launch {
        println("load begins")
        delay(1_000)
        println("load ends")
    }
    println("after launch")
    job.join()              // suspend until that coroutine has finished
}
```

It prints:

```text
start
after launch
load begins
load ends
```

In this program `after launch` comes second, because `runBlocking` puts the new coroutine in a queue and reaches it when `main` pauses at `join()`. Do not rely on that order in general. `viewModelScope` starts the body straight away when you are already on the main thread, and runs it up to its first pause before `launch` returns. `launch` returned a **`Job`**, a handle you can use to wait for the work or stop it.

```mermaid
sequenceDiagram
    participant M as Main thread
    participant C as Coroutine
    participant N as Network
    M->>C: launch
    C->>N: price()
    Note over C: paused, no thread held
    Note over M: draws frames, handles touches
    N-->>C: 499
    M->>C: resumes after price()
    C->>M: status = "₹499"
```

### Two answers at the same time

Inside one coroutine, lines still run in order. If shop A and shop B each take one second, this takes two:

```kotlin
val a = shopA.price()
val b = shopB.price()       // starts only after A has answered
```

When the calls do not depend on each other, start both and then wait. `async` is like `launch`, but its handle can deliver a value through `await()`:

```kotlin
suspend fun cheapest(): Int = coroutineScope {
    val a = async { shopA.price() }
    val b = async { shopB.price() }
    minOf(a.await(), b.await())
}
```

This takes about one second, the time of the slower call. `coroutineScope { }` gives the two children a temporary owner and does not return until both are finished, so neither can be forgotten.

### Work that nobody needs any more

The user opens the screen and leaves half a second later. The owner is cancelled, and cancellation reaches the paused coroutine:

```kotlin
val job = launch {
    try {
        delay(10_000)
        println("never printed")
    } finally {
        println("cleaning up")
    }
}
delay(100)
job.cancelAndJoin()         // prints "cleaning up" and returns after about 0.1 s
```

Cancellation arrives at a pausing point as an exception, so `finally` blocks run. Two consequences will matter later: a loop that never pauses never notices, and code that catches every exception can swallow the request to stop.

### More than one value: Flow

`price()` answers once. A price that changes all day is a *stream* of values, and Kotlin's type for that is **`Flow`**:

```kotlin
val prices: Flow<Int> = flow {
    println("flow starts")
    emit(499)
    delay(1_000)
    emit(479)
}
```

Building `prices` prints nothing. A flow like this is a recipe; it runs when someone calls `prices.collect { println(it) }`, and it runs again from the top for the next collector. A recipe of this kind is called **cold**.

A screen usually wants something different: "what is the value *now*, and tell me when it changes". That is **`StateFlow`**, which always holds one current value and exists whether or not anyone is watching. It is **hot**.

### What you have, and where each idea goes next

| You have met | The question it raises | Section |
|---|---|---|
| `suspend` | How can a function stop halfway and continue? | [Suspend functions](#suspend-functions-continuations-and-the-generated-state-machine) |
| `launch`, `async`, scopes | What happens when a child fails? | [Structured concurrency](#structured-concurrency) |
| cancellation | How do I stop work cleanly? | [Cancellation](#cancellation-timeouts-and-cleanup) |
| the main thread | Where should slow work run? | [Dispatchers](#dispatchers-threading-and-main-safety) |
| `Flow`, `StateFlow` | How does live data reach the screen safely? | [Flow](#flow-fundamentals), then [Android integration](#android-integration) |

---

## Suspend functions, Continuations, and the generated state machine

### 1 · In one line
A suspend function is an ordinary function that the compiler has cut into steps, so that it can return early, remember where it was, and be called again to continue.

### 2 · The problem it solves
Here is a function that pauses twice:

```kotlin
suspend fun loadProfile(id: String): Profile {
    val user = api.fetchUser(id)          // pause 1
    val posts = api.fetchPosts(user.id)   // pause 2
    return Profile(user, posts)
}
```

An ordinary function keeps its place and its local variables on the thread's **stack**, the memory a thread uses for calls in progress. If `loadProfile` let go of the thread at pause 1, that memory would be reused and `user` would have nowhere to live.

Before coroutines, you solved this by hand with a **callback**, a function you pass in to be called with the result:

```kotlin
api.fetchUser(id) { user ->
    api.fetchPosts(user.id) { posts ->
        show(Profile(user, posts))
    }
}
```

No thread is held, but every step nests one level deeper, errors need a separate path at each level, and there is no simple way to cancel. The other choice, one blocked thread per request, keeps the code straight and spends a whole thread stack on each wait. A suspend function gives you the straight code and frees the thread.

### 3 · Why it was designed this way
Kotlin does the cutting in the compiler instead of asking the operating system or the Android runtime for a new kind of thread. The same feature therefore works on old Android versions, on servers, in browsers and on iOS. The price is that the code which runs differs from the code you wrote, so stack traces and debugging need help from tools.

### 4 · 🏗️ How it works internally
If you had to write a pausable function yourself, you would need three things: a record of which step comes next, a place to keep the local variables, and a way for the network layer to say "continue". The compiler puts all three in one object, called a **`Continuation`**: "the rest of this work, ready to be resumed".

The caller passes a continuation as an extra, hidden last parameter. This hand-written version does the same job as the compiled one and can be run:

```kotlin
class LoadProfileFrame(
    private val completion: Continuation<Profile>,   // who is waiting for our answer
) : Continuation<Any?> {
    var label = 0                 // which step comes next
    var result: Any? = null       // the value the last pause produced
    lateinit var user: User       // a local variable that must survive pause 2
    override val context get() = completion.context

    override fun resumeWith(result: Result<Any?>) {        // "continue, here is the answer"
        val outcome = runCatching {
            this.result = result.getOrThrow()
            loadProfile("", this)                          // call the function again
        }
        if (outcome.getOrNull() !== COROUTINE_SUSPENDED) {
            @Suppress("UNCHECKED_CAST")
            completion.resumeWith(outcome as Result<Profile>)
        }
    }
}

fun loadProfile(id: String, completion: Continuation<*>): Any? {
    @Suppress("UNCHECKED_CAST")
    val frame = completion as? LoadProfileFrame
        ?: LoadProfileFrame(completion as Continuation<Profile>)
    while (true) {
        when (frame.label) {
            0 -> {
                frame.label = 1
                frame.result = fetchUser(id, frame)
                if (frame.result === COROUTINE_SUSPENDED) return COROUTINE_SUSPENDED
            }
            1 -> {
                frame.user = frame.result as User
                frame.label = 2
                frame.result = fetchPosts(frame.user.id, frame)
                if (frame.result === COROUTINE_SUSPENDED) return COROUTINE_SUSPENDED
            }
            else -> {
                @Suppress("UNCHECKED_CAST")
                return Profile(frame.user, frame.result as List<Post>)
            }
        }
    }
}
```

`COROUTINE_SUSPENDED` is a special marker value meaning "no answer yet; I will call your continuation". That is why the return type is `Any?`: the function returns either the real result or the marker. A function shaped like this, where a stored number decides which step runs next, is called a **state machine**.

Follow one call to `loadProfile("u-42")` started from the main thread:

| Moment | `label` | Saved in the frame | Returned | What the main thread does |
|---|---|---|---|---|
| First call | 0 → 1 | nothing yet | the marker | Goes back to drawing |
| User arrives, `resumeWith(user)` | 1 → 2 | `user` | the marker | Free again |
| Posts arrive, `resumeWith(posts)` | 2 | `user` | `Profile(…)` | Runs the code after `loadProfile` |

If `fetchUser` already has the answer, for instance from a cache, it returns the `User` directly. The loop moves on to step 1 without any pause. So `suspend` means "may pause", not "will pause", and it says nothing about threads.

Three practical facts follow:

- Every local variable needed after a pause is stored in the frame for the length of that pause. If one of them is an `Activity`, the paused coroutine keeps that `Activity` in memory.
- A paused coroutine is a small object, not a thread. Ten thousand of them is reasonable; ten thousand threads is not.
- A suspend function that calls a blocking API still blocks. The compiler changes how a function pauses at suspend calls, not what other calls do.

<details>
<summary><b>Under the hood:</b> what the real compiled code adds</summary>

**Reuse of the frame.** One frame object serves every pause in one call; only `label`, `result` and the saved locals change. The hand-written version recognises its own frame by type. Real code must also handle a *recursive* `loadProfile`, whose caller's frame has the same type but belongs to a different call. The generated `invokeSuspend` therefore sets the top bit of `label` (often called the resume flag) before re-entering. A frame with that bit set is being resumed; without it, a new frame is needed. In decompiled code you will see saved locals named `L$0`, `L$1` for objects and `I$0` for ints. The marker appears there as a call to `getCOROUTINE_SUSPENDED()`, and the function itself as `Object loadProfile(String, Continuation)`: the JVM return type is `Object` because the result may be either a `Profile` or the marker.

**The class hierarchy.**

```text
Continuation<T>
  ↑
BaseContinuationImpl    // the resume loop
  ↑
ContinuationImpl        // context + cached dispatcher wrapper
  ↑
generated class for loadProfile
```

**The resume loop.** Suppose twenty suspend functions call each other and the innermost finishes. If each frame called the next one's `resumeWith`, the stack would grow by twenty calls. `BaseContinuationImpl.resumeWith` walks up the chain in a loop instead (a technique called a *trampoline*):

```kotlin
final override fun resumeWith(result: Result<Any?>) {
    var current = this
    var outcome = result
    while (true) {
        val completion = current.completion!!
        val next = try {
            val r = current.invokeSuspend(outcome)   // the state machine sees success and failure
            if (r === COROUTINE_SUSPENDED) return
            Result.success(r)
        } catch (t: Throwable) {
            Result.failure(t)
        }
        current.releaseIntercepted()
        if (completion is BaseContinuationImpl) {
            current = completion
            outcome = next
        } else {
            completion.resumeWith(next)
            return
        }
    }
}
```

`invokeSuspend` receives the whole `Result`, so an exception is thrown *inside* your function at the pause point, where your own `try/catch` can see it.

**The primitive.** Everything is built on `suspendCoroutineUninterceptedOrReturn`. It hands a block the raw continuation, and the block must either return a value or return `COROUTINE_SUSPENDED` and resume later. `suspendCancellableCoroutine` and `withContext` add cancellation and thread switching on top.

</details>

### 5 · Example — seeing it in your own code
```kotlin
suspend fun cacheThenNetwork(id: String): User {
    localDao.find(id)?.let { return it }
    val remote = service.fetchUser(id)
    localDao.insert(remote)
    return remote
}
```
This function reads the local database first and goes to the network only when the user is missing. Paste it into a project and open **Tools ▸ Kotlin ▸ Show Kotlin Bytecode ▸ Decompile** in Android Studio. You should find an extra `Continuation` parameter, a `switch` on `label` with one case per suspend call, and `L$0`, `L$1` holding `this` and `id` or `remote`.

### 6 · ⚠️ Caveats & gotchas
- A suspend function can still block if it calls blocking APIs on the current dispatcher.
- Locals captured across suspension live longer; avoid retaining `Activity`/`View` references.
- A crash after a pause does not show the original caller on the physical stack, because that caller returned long ago. The debugger and `kotlinx.coroutines` rebuild a logical trace, which is useful but not identical.
- Creating a coroutine is cheap, not free. Switching threads and chaining many Flow operators both allocate objects.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Suspend starts a background thread." | Dispatchers decide threads. |
| "Suspending blocks." | Suspension releases the thread; blocking parks it. |
| "Coroutines cost nothing." | They are lightweight state machines, not zero-cost magic. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Sequential style | Slow work reads top to bottom | Generated code is harder to inspect |
| Compiler support | Cross-platform and old-Android compatible | Debugging needs coroutine tooling |
| Suspension | Scales beyond thread-per-task | Underlying work must cooperate or be dispatched |

### 9 · 🎯 When to use / avoid
| Use suspend when | Avoid / use another shape when |
|---|---|
| Operation returns one result or throws | Operation emits many values: use `Flow` |
| Caller should be able to cancel | Work must survive process death: use WorkManager |
| Implementation can be main-safe | Java-only API surface needs callbacks/futures |

### 10 · 🔍 How to observe it
- Decompile Kotlin bytecode.
- Name coroutines with `CoroutineName`.
- Use allocation tracking in hot Flow chains.

### 11 · 📚 References
- Kotlin overview: <https://kotlinlang.org/docs/coroutines-overview.html>
- KEEP coroutine proposal: <https://github.com/Kotlin/KEEP/blob/master/proposals/coroutines.md>
- Coroutine context/debugging: <https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html>

---

## CoroutineContext and Job

### 1 · In one line
Every coroutine carries a small set of settings, its **context**. The most important one is its **`Job`**: the handle that knows whether the work is running, finished or cancelled, and who its parent is.

### 2 · The problem it solves
In the first lesson, `viewModelScope.launch { … }` somehow knew which thread to run on and when to stop. You never passed either. Now suppose you want one coroutine to run elsewhere and to show up by name in the logs:

```kotlin
viewModelScope.launch(Dispatchers.Default + CoroutineName("ParsePrices")) {
    println(coroutineContext[CoroutineName])   // CoroutineName(ParsePrices)
}
```

`Dispatchers.Default` is a **dispatcher**, the setting that chooses threads; it has [its own section](#dispatchers-threading-and-main-safety). The `+` builds a new context, and `launch` combines it with the one inherited from the scope. Anything you do not mention, including the parent `Job`, stays as it was.

### 3 · Why it was designed this way
Each setting has its own key, and a new value replaces the old one with the same key. That makes a local override predictable: change the thread, keep the owner. Passing a dispatcher, an owner and a name as parameters through every function would work too, and nobody would keep it up.

### 4 · 🏗️ How it works internally
Four elements cover almost everything you will meet:

| Element | Role | Android example |
|---|---|---|
| `Job` | Lifecycle/cancellation | `viewModelScope` cancelled in `onCleared()` |
| `CoroutineDispatcher` | Chooses the thread each step runs on | `Dispatchers.Main.immediate` for UI state |
| `CoroutineName` | Debug label | `CoroutineName("RefreshFeed")` |
| `CoroutineExceptionHandler` | Last chance to log a failure nobody caught | Crash reporting on app scope |

A `Job` moves through a fixed life. The surprising state is *Completing*: the body has returned, but the coroutine is not finished until its children are.

```mermaid
stateDiagram-v2
    [*] --> New: CoroutineStart.LAZY
    New --> Active: start() / first await
    Active --> Completing: body returns; wait children
    Completing --> Completed: all children done
    Active --> Cancelling: cancel() or child failure
    Completing --> Cancelling: late child failure
    Cancelling --> Cancelled: handlers + children done
    Completed --> [*]
    Cancelled --> [*]
```

| Job state | Meaning | Observation |
|---|---|---|
| New | Lazy coroutine not started | `launch(start = LAZY)` |
| Active | Running or suspended normally | `job.isActive` |
| Completing | Body done, waiting children | Handlers not called yet |
| Cancelling | Cause chosen, children cancel | `finally` blocks run |
| Cancelled | Completed exceptionally/cancelled | `isCancelled` |
| Completed | Normal completion | `invokeOnCompletion` cause is null |

`job.invokeOnCompletion { cause -> … }` calls you back once the job has ended. `cause` is `null` after success, a `CancellationException` after cancellation, and the error after a failure. Use it for logging or for releasing something outside the coroutine; inside, use `try/finally`.

### 5 · Example
Some work belongs to the whole app rather than one screen, such as syncing settings. It needs an owner with the right parts:

```kotlin
val handler = CoroutineExceptionHandler { context, throwable ->
    val name = context[CoroutineName]?.name ?: "unnamed"
    crashReporter.record("Coroutine $name failed", throwable)
}

val appScope = CoroutineScope(
    SupervisorJob() + Dispatchers.Default + CoroutineName("AppScope") + handler
)
```
A plain `Job()` here would end the whole scope the first time any task failed. `SupervisorJob` lets the tasks fail independently; the [next section](#structured-concurrency) explains how. Create this scope once and inject it, so tests can replace it.

<details>
<summary><b>Under the hood:</b> how contexts and jobs are stored</summary>

### 5.1 · Deep internals: `CoroutineContext` as a persistent data structure

```kotlin
interface CoroutineContext {
    operator fun <E : Element> get(key: Key<E>): E?
    fun <R> fold(initial: R, operation: (R, Element) -> R): R
    operator fun plus(context: CoroutineContext): CoroutineContext
    fun minusKey(key: Key<*>): CoroutineContext
    interface Element : CoroutineContext { val key: Key<*> }
    interface Key<E : Element>
}
```

`CoroutineContext` is deliberately tiny.
Most coroutine contexts contain only a few elements: `Job`, dispatcher, optional name, optional exception handler.
So Kotlin optimizes for immutable composition and simple lookup rather than a hash map.

| Implementation | Shape | Meaning |
|---|---|---|
| `EmptyCoroutineContext` | singleton | no elements |
| `Element` | leaf that is also a full context | `Job`, `CoroutineName`, dispatcher, handler |
| `CombinedContext` | left-nested linked structure | one element plus the rest |

Conceptual shape:

```text
(((Empty + Job) + Dispatchers.Main) + CoroutineName("Feed")) + CoroutineExceptionHandler
```

`get(key)` walks the small linked structure until it finds the matching key.
`fold` traverses all elements.
`minusKey` removes one key and reuses the rest.
`plus` is **right-biased**: elements from the right operand replace elements with the same key on the left.

```kotlin
val base = SupervisorJob() + Dispatchers.Main + CoroutineName("Screen")
val ioNamed = base + Dispatchers.IO + CoroutineName("Repository")
// ioNamed has the same Job, but dispatcher=IO and name=Repository.
```

Looking up an element walks the chain, so it takes longer as the chain grows (O(n)). That is fine because `n` is normally 2 to 5.
A mutable `HashMap` would allocate more, require synchronization/copying, and make context inheritance less predictable.
This is why `CoroutineContext` behaves like a persistent, immutable, indexed set rather than a mutable map.

### 5.2 · Deep internals: `JobSupport`, completion handlers, and parent/child links

Most concrete jobs inherit from internal `JobSupport`.
At its center is an atomic `_state` field.
That field moves through states such as:

| Internal state | Meaning |
|---|---|
| `Empty` | no handlers yet. There are two shared instances, `EMPTY_NEW` (lazy, not started) and `EMPTY_ACTIVE` (running), so a job without handlers needs no extra object |
| `InactiveNodeList` | lazy/new job with a handler list allocated |
| `NodeList` | active job with completion/cancellation handlers |
| `Finishing` | completing/cancelling while children or handlers still run |
| completed value | normal result |
| completed exception | failed/cancelled result |

Completion handlers are `JobNode`s stored in a lock-free linked list.
`invokeOnCompletion` adds a node to that list.
Child relationships are also nodes: `ChildHandleNode` represents a child job attached to a parent; `ChildContinuation` is a **cancellation node installed on the parent `Job`** for a suspended `CancellableContinuationImpl` — when the parent is cancelled, it calls `parentCancelled()` on the continuation so the suspended child is also cancelled.

Concrete parent-child trace:

1. `viewModelScope.launch { launch { repository.load() } }` creates an outer `AbstractCoroutine`.
2. The inner `launch` calls `attachChild` on the parent job.
3. Parent adds a `ChildHandleNode` to its lock-free list.
4. If the parent is cancelled, it walks child handles and cancels children.
5. If a child fails with a non-`CancellationException`, it reports to the parent.
6. The parent enters `Finishing`, cancels siblings, waits for all children, then completes exceptionally.

`AbstractCoroutine` is the key bridge type: it is both a `Job` **and** a `Continuation`.
As a `Job`, it participates in parent/child lifecycle.
As a `Continuation`, it receives the final result of the coroutine body.
That dual role is why a coroutine can be awaited/cancelled from the outside while also being resumed by the compiler-generated state machine from the inside.

</details>

### 6 · ⚠️ Caveats & gotchas
- Passing a new `Job()` to `launch` replaces the parent link, so leaving the screen no longer cancels that work. Since `kotlinx.coroutines` 1.11, passing a `Job` to a builder is flagged as deprecated for this reason.
- `CoroutineExceptionHandler` is not a child coroutine catch block.
- `invokeOnCompletion` must stay small and non-blocking.
- `CoroutineName` is diagnostic only.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "A context is just a map." | It behaves like a small keyed set of elements. |
| "Adding a `Job` makes it safer." | The wrong job breaks structure. |
| "Completion means success." | Inspect the `cause`. |

### 8 · ✅❌ Pros & cons
| Design | ✅ Pro | ❌ Cost |
|---|---|---|
| Keyed context | Extensible and composable | Replacement rules are subtle |
| Job tree | Automatic cancellation/error path | Scope ownership matters |
| Dispatcher element | Local thread override | Excessive hopping hurts |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| Named scopes at architecture boundaries | New jobs inside every helper |
| `SupervisorJob` when you create a long-lived scope | `launch(SupervisorJob())` inside a scope that already exists |
| `invokeOnCompletion` for callback cleanup | Heavy cleanup in handlers |

### 10 · 🔍 How to observe it
- Print `coroutineContext` inside a coroutine.
- Inspect the debugger job tree.
- Name important work before tracing.

### 11 · 📚 References
- Coroutine context: <https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html>
- Job API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-job/>
- Exception handling: <https://kotlinlang.org/docs/exception-handling.html>

---

## Structured concurrency

### 1 · In one line
Work started inside a block belongs to that block: the block waits for it, cancels it, and hears about its failures.

### 2 · The problem it solves
A checkout screen loads the cart and the prices at the same time. The price server fails. What should happen to the cart request that is still running? With hand-made threads, nothing happens: it finishes later and writes into a screen that is already showing an error, or that no longer exists.

With `coroutineScope`, the answer comes from the shape of the code:

```kotlin
suspend fun loadCheckout(): Checkout = coroutineScope {
    val cart = async { cartRepository.loadCart() }
    val prices = async { pricingRepository.loadPrices() }
    Checkout(cart.await(), prices.await())
}
```

If `loadPrices` throws, the scope cancels the cart request, waits for it to stop, and then throws the price error from `loadCheckout`. The caller handles it with an ordinary `try/catch`.

```mermaid
flowchart TD
    S["viewModelScope"] --> L["launch"]
    L --> CS["coroutineScope in loadCheckout"]
    CS --> A["async: cart"]
    CS --> B["async: prices"]
    B -- "1. fails" --> CS
    CS -- "2. cancels" --> A
    CS -- "3. rethrows" --> L
```

### 3 · Why it was designed this way
You already rely on this idea for ordinary code. When a function returns, its local variables are gone, and you never wonder whether an `if` block is still running. Structured concurrency gives concurrent work the same guarantee. On Android it means a closed screen leaves nothing behind that uses battery or updates views that are gone.

### 4 · 🏗️ How it works internally — the rules
Sometimes the tasks are independent. A home screen should still show the news when the weather fails. For that there is `supervisorScope`, in which one child's failure does not touch its siblings.

| Construct | Failure direction | Waits children | Use |
|---|---|---|---|
| `coroutineScope` | Child failure cancels siblings and scope | Yes | All-or-nothing parallel tasks |
| `supervisorScope` | Parent cancels children; child failure isolated | Yes | Independent UI panels/optional requests |
| `SupervisorJob` | Child failure does not cancel supervisor/siblings | N/A | Long-lived scope root |

🔴 **Classic mistake:**
```kotlin
viewModelScope.launch(SupervisorJob()) {
    launch { loadHeader() }
    launch { loadFeed() }
}
```
The `SupervisorJob` becomes the parent of the *outer* `launch`. The two inner ones are still children of an ordinary job, so if the header fails, the feed is cancelled. The outer coroutine has also lost its link to `viewModelScope` and keeps running after the screen is gone. Supervise the siblings directly:
```kotlin
viewModelScope.launch {
    supervisorScope {
        launch { loadHeaderOrShowError() }    // each child handles its own expected failures
        launch { loadFeedOrShowError() }
    }
}
```
Supervision keeps one failure from cancelling the sibling. It does not *handle* the failure: an exception that leaves a supervised `launch` still reaches the thread's uncaught handler and crashes the app. So each function above catches its own errors (and lets cancellation through, as shown in the next section).

Where an exception goes depends on which builder threw it and who the parent is. A *root* coroutine is one started directly in a scope, with no coroutine above it.

| Case | What happens | Where to handle |
|---|---|---|
| Root `launch` throws | Uncaught; goes to handler/thread handler | Handler on root or catch inside body |
| Child `launch` throws | Cancels parent; child handler ignored | Catch inside child or supervise |
| Root `async` throws | Stored in `Deferred` until `await()` | `try/catch` around `await()` |
| Child `async` throws | Cancels normal parent immediately | Supervise or catch inside async |
| `awaitAll` | Fails when any awaited deferred fails | Inside `supervisorScope` or around the whole `coroutineScope`. Catching at `awaitAll` cannot rescue a normal parent that is already cancelled |
| `try { launch { throw e } }` | Does not catch body failure | Put try/catch inside launch |

### 5 · Example
The checkout above is all-or-nothing. Here each part may fail alone:

```kotlin
suspend fun loadHomeSections(): HomeUiState = supervisorScope {
    // Not runCatching: it would also catch the exception that means "stop". See Cancellation.
    val news = async {
        try { Result.success(newsRepository.load()) }
        catch (e: CancellationException) { throw e }
        catch (e: Exception) { Result.failure(e) }
    }
    val weather = async {
        try { Result.success(weatherRepository.load()) }
        catch (e: CancellationException) { throw e }
        catch (e: Exception) { Result.failure(e) }
    }
    HomeUiState(news.await().getOrDefault(emptyList()), weather.await().getOrNull())
}
```
If the weather server is down, the user sees the news and an empty weather card. Choosing between the two scopes is a product question before it is a technical one: would showing half the result mislead anyone? Half a checkout would. Half a home screen would not.

<details>
<summary><b>Under the hood:</b> builders, start modes and exception routing</summary>

### 5.1 · Deep internals: `launch`, `async`, start modes, and exception routing

`launch` and `async` are both builders on `CoroutineScope`, but they create different concrete coroutine objects.

| Builder | Internal coroutine | Public handle | Result storage | Failure behavior |
|---|---|---|---|---|
| `launch` | `StandaloneCoroutine` | `Job` | no value | uncaught root failure is reported |
| `async` | `DeferredCoroutine<T>` | `Deferred<T>` | result or exception stored | exception is observed by `await()` for root async |

End-to-end `launch` trace:

1. Builder combines parent scope context with arguments.
2. A child `Job` is attached to the parent unless a new job detached it.
3. A `StandaloneCoroutine` is created; it is both the job and final continuation.
4. `CoroutineStart` decides whether the body is scheduled now, lazily, atomically, or undispatched. The default calls `startCoroutineCancellable`, which is why a coroutine cancelled while still waiting in the queue never runs its body.
5. If the body throws and no parent handles it, `handleJobException` routes to `CoroutineExceptionHandler`.
6. If no handler exists, `handleCoroutineExceptionImpl` uses platform hooks such as `ServiceLoader` handlers and finally the thread's uncaught exception handler.

End-to-end `async` trace:

1. A `DeferredCoroutine<T>` is created and attached to the parent.
2. The result or exception is stored in the job state.
3. `await()` checks completion; if failed, it rethrows the stored exception to the awaiting coroutine.
4. A **root** `async` can appear to "vanish" if nobody awaits it; a **child** `async` still cancels its parent on failure in a normal scope.

`CoroutineStart` changes the first step:

| Start mode | What changes | Senior trap |
|---|---|---|
| `DEFAULT` | scheduled according to dispatcher; cancellable before start | normal default |
| `LAZY` | created in `New`; starts on `start`, `join`, or `await` | forgotten lazy job never runs |
| `ATOMIC` | cannot be cancelled before it starts running | useful for must-start registration, not must-finish work |
| `UNDISPATCHED` | starts immediately in caller thread until first suspension | can run Main-thread code before first suspension |

Where `CoroutineExceptionHandler` is honoured:

| Location | Honoured? | Why |
|---|---|---|
| root `launch(handler)` | Yes | uncaught launch failure reaches root |
| child `launch(handler)` | No | child delegates failure to parent |
| root `async(handler)` | **No effect** — `CoroutineExceptionHandler` is never consulted for `async` failures | exception is captured in `Deferred` and must be observed via `await()` |
| supervised child `launch(handler)` | Yes | a supervisor does not take over its child's failure, so the child reports it like a root coroutine |

</details>

### 6 · ⚠️ Caveats & gotchas
- `supervisorScope` does not swallow exceptions thrown by its own block.
- `CoroutineExceptionHandler` is logging, not recovery.
- Forgotten `await()` can hide root `async` failures.
- Use an explicit injected app scope when work truly outlives UI.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`SupervisorJob` anywhere isolates everything." | It must be the parent of siblings you want isolated. |
| "`try/catch` around `launch` catches its body." | The body runs asynchronously; catch inside. |
| "`async` failures are always lazy." | Child `async` still cancels parent unless supervised. |

### 8 · ✅❌ Pros & cons
| Feature | ✅ Pro | ❌ Cost |
|---|---|---|
| Parent-child jobs | No orphaned work | Need explicit long-lived scopes |
| Failure propagation | Partial-state bugs surface | Optional child failures need supervision |
| Supervision | Independent children | Easy to misuse by replacing jobs |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| `coroutineScope` for all-or-nothing parallel work | Optional tasks that may fail independently |
| `supervisorScope` for independent child tasks | Blanket exception suppression |
| Injected app scope for app-wide sync | `GlobalScope` in ViewModel/repository/UI |

### 10 · 🔍 How to observe it
- Log parent/child `finally` blocks.
- Use debugger job tree.
- Test sibling cancellation/isolation with `runTest`.

### 11 · 📚 References
- Exception handling: <https://kotlinlang.org/docs/exception-handling.html>
- Android coroutine features: <https://developer.android.com/kotlin/coroutines>
- CoroutineScope API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/>

---

## Cancellation, timeouts, and cleanup

### 1 · In one line
Cancelling a coroutine is a request. The coroutine notices it when it pauses or checks, and your code must not swallow the exception that carries it.

### 2 · The problem it solves
A user opens a photo editor, starts a filter, and presses back. The filter runs for ten more seconds, heats the phone, and then tries to update a screen that is gone:

```kotlin
viewModelScope.launch(Dispatchers.Default) {
    while (true) crunchNextChunk()      // cancelled, but never notices
}
```

`viewModelScope` was cancelled correctly. The loop never pauses, so it never finds out.

### 3 · Why it was designed this way
The system could stop the thread at whatever instruction it had reached. That might be halfway through writing a file or while holding a lock, leaving the app's data broken. So cancellation is **cooperative**: the coroutine stops only at points where stopping is safe. The price is that long calculations must offer such points.

### 4 · 🏗️ How it works internally
`job.cancel()` marks the job and all its children as cancelled. Library functions that pause, such as `delay`, `withContext`, `await` and most Flow operators, check that mark. When it is set they throw a **`CancellationException`**. It travels up through your code like any exception, running `finally` blocks on the way, and the machinery treats it as a normal ending rather than a crash.

For code that does not pause, add a check yourself:

| API | What it does | Use |
|---|---|---|
| `isActive` | Boolean job check | Loops that can return quietly |
| `ensureActive()` | Throws if cancelled | CPU loops that should abort |
| `yield()` | Checks cancellation and gives dispatcher a turn | Fairness in long loops |
| `NonCancellable` | Suppresses cancellation in a block | Short suspend cleanup |
| `withTimeout` | Cancels the block and throws `TimeoutCancellationException` | You will catch that exact type (see below) |
| `withTimeoutOrNull` | Cancels block and returns null | Timeout is expected absence |

### 5 · Example
✅ **The filter from above, made cooperative**
```kotlin
viewModelScope.launch(Dispatchers.Default) {
    while (isActive) {
        crunchNextChunk()
    }
}
```
With chunks of about 10 ms, the filter now stops within about 10 ms of leaving the screen. Smaller chunks react faster and check more often.

❌ **Catching too much.** `runCatching` catches every exception, including the one that means "stop":
```kotlin
suspend fun refresh(): Result<Unit> = runCatching { repository.sync() }
```
When the user leaves, this returns a "failure" and the caller carries on, perhaps showing an error for something the user cancelled.

✅ **Let cancellation through**
```kotlin
suspend fun refresh(): Result<Unit> = try {
    repository.sync(); Result.success(Unit)
} catch (e: CancellationException) {
    throw e
} catch (e: Exception) {
    Result.failure(e)
}
```

❌ **A timeout that disappears.** `TimeoutCancellationException` is a kind of `CancellationException`, so inside a `launch` it looks like an ordinary cancellation. This coroutine ends with no crash, no log and a spinner that never stops:
```kotlin
viewModelScope.launch {
    _state.update { it.copy(loading = true) }
    val data = withTimeout(5_000) { repository.load() }   // after 5 s: silently over
    _state.update { it.copy(loading = false, data = data) }
}
```
✅ **Turn the timeout into a value you must handle**
```kotlin
val data = withTimeoutOrNull(5_000) { repository.load() }
_state.update { it.copy(loading = false, data = data, timedOut = data == null) }
```
If `null` is a legitimate result, use `withTimeout` and catch `TimeoutCancellationException` *before* `CancellationException`.

✅ **Cleanup that itself needs to pause.** In a cancelled coroutine the next pausing call throws at once, so a "goodbye" request in `finally` would never be sent. `NonCancellable` switches the check off for one block. Keep the block short and give it a limit, because the parent waits for it:
```kotlin
try {
    uploadLoop(session)
} finally {
    withContext(NonCancellable) {
        withTimeoutOrNull(1_000) { analytics.closeSession(session) }
    }
}
```

(As of December 2026, the 1.12.0 release candidate introduces a `nonCancellable` replacement for `NonCancellable`. Check the release notes when you upgrade.)

<details>
<summary><b>Under the hood:</b> how the request reaches a paused coroutine</summary>

### 5.1 · Deep internals: how cancellation reaches your next suspension point

Cancellation is stored in the `Job`.
When a parent or caller cancels a job, `JobSupport` transitions toward cancelling with a cause.
Children are cancelled, completion handlers are invoked, and suspended cancellable continuations are resumed with cancellation.

Concrete trace for `delay(10_000)` cancelled after rotation:

1. Fragment view collector runs inside `viewLifecycleOwner.lifecycleScope`.
2. `delay` registers a cancellable continuation with the scheduler and with the current job.
3. `onDestroyView()` cancels the view lifecycle job.
4. The job invokes cancellation handlers registered by suspended children.
5. The delayed continuation is resumed with `CancellationException`.
6. The next line after `delay` is never executed; `finally` blocks do run.

`CancellableContinuationImpl` is the bridge used by many cancellable suspend functions.
Conceptually it has decision states:

| Decision/state | Meaning |
|---|---|
| active | suspended and waiting for result/cancel |
| resumed | producer supplied a value/exception |
| cancelled | job cancelled first |
| completed handler installed | cleanup callback registered |

This handles the race where a callback result and cancellation arrive at nearly the same time. Only one wins. If cancellation wins, `invokeOnCancellation` cleanup runs. If the result wins, it is normally delivered; but when the job is cancelled after `resume` and before the coroutine has actually been given its thread, it still throws `CancellationException`. This is the *prompt cancellation guarantee*, and it means a resource passed to `resume` can be lost. For something that must be closed, use the `resume` overload that takes an `onCancellation` callback.

`CancellationException` is special:

- It is ignored by coroutine exception reporting because cancellation is normal completion.
- Stack-trace recovery may copy/recreate throwable instances; internal support such as `CopyableThrowable` helps preserve useful debug information when available.
- `handleJobException` does not treat plain cancellation as a crash.

`NonCancellable` is a `Job` that is always active.
`withContext(NonCancellable)` temporarily replaces the cancellable job element so suspension inside cleanup is allowed.
It must be short because it delays parent completion and can keep a UI scope alive longer.

</details>

### 6 · ⚠️ Caveats & gotchas
- `catch (Exception)` catches `CancellationException`; rethrow it first.
- A `CancellationException` does not always mean that *you* were cancelled. Awaiting a `Deferred` that somebody else cancelled throws one too, and rethrowing it would end your coroutine silently. Where that can happen, call `currentCoroutineContext().ensureActive()` in the `catch` block. It throws if you were cancelled; if it returns, treat the exception as an ordinary failure.
- Keep `NonCancellable` tiny; it delays parent completion.
- Cancellation cannot interrupt a thread that is blocked in ordinary file or network code. `runInterruptible(Dispatchers.IO) { … }` helps when the blocking call responds to thread interruption.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Cancel kills immediately." | Code observes cancellation at checks/suspension points. |
| "CancellationException is an error." | It is normal cancellation. |
| "Timeout is separate." | Timeout is implemented with cancellation. |

### 8 · ✅❌ Pros & cons
| Design | ✅ Pro | ❌ Cost |
|---|---|---|
| Cooperative | Safe cleanup | Loops must participate |
| Exception-based | Fits Kotlin control flow | Broad catches break it |
| Parent propagation | Stops old screen work | Wrong scopes surprise |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| `ensureActive()` in CPU loops | `while(true)` without checks |
| `withTimeoutOrNull` for optional windows | Turning cancellation into UI errors |
| Tiny `NonCancellable` cleanup | Whole repository calls in `NonCancellable` |

### 10 · 🔍 How to observe it
- Add `finally` logs.
- Cancel jobs in tests and `advanceUntilIdle()`.
- Use Perfetto/StrictMode for blocking cleanup.

### 11 · 📚 References
- Cancellation/timeouts: <https://kotlinlang.org/docs/cancellation-and-timeouts.html>
- Exception handling: <https://kotlinlang.org/docs/exception-handling.html>
- `runInterruptible`: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/run-interruptible.html>

---

## Dispatchers, threading, and main-safety

### 1 · In one line
A **dispatcher** chooses which thread runs each step of a coroutine. The function that does the slow work chooses it, not the caller.

### 2 · The problem it solves
Marking a function `suspend` did not move it anywhere. This still freezes the screen:

```kotlin
suspend fun readReport(file: File): String = file.readText()   // blocks whoever calls it
```

`File.readText()` is an old-style blocking call, and a coroutine in `viewModelScope` runs on the main thread. Send the blocking part to a thread that is allowed to wait:

```kotlin
suspend fun readReport(file: File): String = withContext(Dispatchers.IO) {
    file.readText()
}
```

`withContext` moves the block to an IO thread, pauses the caller without holding the main thread, and brings the result back to the original thread. A suspend function that is safe to call from the main thread like this is called **main-safe**.

Do not add it everywhere. Room's and Retrofit's suspend functions already move their own work, so wrapping them again gains nothing. You need it for blocking calls you make yourself and for heavy calculation.

### 3 · Why it was designed this way
The person who writes `readReport` knows that it reads a file; the ten people who call it should not have to. Because the dispatcher is part of the coroutine's context, it can also be replaced, which is how a test runs the same code on a controlled clock.

### 4 · 🏗️ How it works internally
Choose by asking what the work does. Does it touch the screen, does it calculate, or does it wait for something?

| Dispatcher | Threading model | Use | Caveat |
|---|---|---|---|
| `Dispatchers.Main` | The main thread, through its message queue | UI state, Views, Compose | Never block |
| `Dispatchers.Main.immediate` | Runs now if already on main, otherwise queues | The default in AndroidX scopes | Work may run before the next line of the caller |
| `Dispatchers.Default` | About one thread per CPU core | Parsing, sorting, image maths | Blocking calls waste a core's place |
| `Dispatchers.IO` | Up to 64 parallel tasks (or the core count, if larger) | Blocking files, databases, old SDKs | Large, not unlimited |
| `Dispatchers.Unconfined` | Starts caller thread, resumes where suspension chooses | Narrow tests/low-level code | 🔺 Rarely correct |
| Custom executor | `Executor.asCoroutineDispatcher()` | Subsystem isolation | Close and size carefully |

Why different limits? A phone with 8 cores can calculate 8 things at once, so more threads would only take turns. A thread waiting for a disk uses no core, so 64 can wait together.

### 5 · Example
Both functions below are main-safe. The second one also limits itself: decoding 200 photos with 64 threads would use a lot of memory at once, so it allows four at a time.

```kotlin
class InvoiceRepository(
    private val dao: InvoiceDao,
    private val pdfWriter: PdfWriter,
    private val io: CoroutineDispatcher,
) {
    suspend fun exportInvoice(id: InvoiceId): File = withContext(io) {
        val invoice = dao.loadBlocking(id)
        pdfWriter.write(invoice)
    }
}

private val thumbnails = Dispatchers.IO.limitedParallelism(4)
suspend fun loadThumbnails(ids: List<ImageId>) = coroutineScope {
    ids.map { async(thumbnails) { decoder.decodeBlocking(it) } }.awaitAll()
}
```

🔴 `runBlocking` in app code blocks a thread and can ANR:
```kotlin
fun onClick() { runBlocking { repository.refresh() } }
```
Use `runBlocking` in tests, command-line `main`, or controlled migration glue — not UI callbacks, composables, ViewModels, repositories, or Workers.

<details>
<summary><b>Under the hood:</b> how a coroutine changes threads, and how the pools share them</summary>

### 5.0 · Deep trace: `intercepted()` and `DispatchedContinuation`

The continuation says *what to do next*. A dispatcher is a `ContinuationInterceptor`, which decides *where* that happens. `ContinuationImpl.intercepted()` asks the context for its interceptor and caches the wrapper it returns; for dispatchers that wrapper is a `DispatchedContinuation`.

```text
LoadProfile frame  -- intercepted() -->  DispatchedContinuation(dispatcher, frame)
```

Conceptually, its resume path is:

```kotlin
override fun resumeWith(result: Result<T>) {
    val state = result.toState()
    if (dispatcher.isDispatchNeeded(context)) {
        this.state = state
        dispatcher.dispatch(context, this)      // put a Runnable in the dispatcher's queue
    } else {
        executeUnconfinedOrInline { continuation.resumeWith(result) }
    }
}
```

A trip from Main to IO and back takes these steps:

1. A coroutine on Main reaches `withContext(Dispatchers.IO)`, which captures "continue on Main after this block".
2. IO says a dispatch is needed and queues the block.
3. A worker thread runs it.
4. Completion resumes the original continuation through the Main dispatcher.
5. Main posts it to the message queue. `Main.immediate` would run it inline if it were already on the main thread, which it is not after an IO block.

`Dispatchers.Unconfined` starts in the current call and later continues on whatever thread the suspending function resumes it on. An internal event loop stops recursive unconfined resumes from growing the stack without limit. It is useful in narrow tests and low-level code, and rarely correct in an app.

### 5.1 · Deep internals: scheduler, IO elasticity, and Main dispatch

`Dispatchers.Default` and `Dispatchers.IO` are backed by the same coroutine scheduler machinery on the JVM.
Conceptually, `CoroutineScheduler` is a work-stealing pool:

| Component | Role |
|---|---|
| worker thread | executes tasks; can be CPU-acquired or parked |
| local queue | each worker's fast path for recently scheduled work |
| global queue | shared queue when local queues cannot accept or for external submissions |
| work stealing | idle workers steal from others to improve utilization |
| CPU task mode | limited around `availableProcessors` / core pool size |
| blocking task mode | allows extra workers so blocking calls do not consume all CPU permits |

`Default` is for CPU tasks and is limited around the number of processors.
`IO` is an elastic `LimitedDispatcher`-style view that marks tasks as blocking and permits more concurrent blocking work, with the documented default parallelism of `max(64, cores)`.
Because both share the same scheduler resources, saturating IO with thousands of blocking SDK calls can still affect latency elsewhere.
`Dispatchers.IO.limitedParallelism(4)` creates a view with its own limit for one subsystem. The limit is separate: it is neither taken from IO's 64 nor capped by it. The Kotlin documentation gives the example of views of 100 and 60 beside IO's 64, which can together run up to 64 + 100 + 60 = 224 blocking tasks at peak while sharing threads.

Concrete starvation trace:

1. A repository launches 500 blocking image metadata reads on `Dispatchers.IO`.
2. IO creates/allows more blocking workers, but those workers still share scheduler resources.
3. CPU parsing on `Default` now competes for scheduling and cache locality.
4. UI does not directly run on Default, but delayed state production can make frames appear stale or late.
5. Fix: bound the subsystem with `limitedParallelism`, batch work, or move the blocking library to a dedicated executor if isolation is required.

`Dispatchers.Main` on Android is a `HandlerDispatcher`/`HandlerContext` backed by a `Handler` for the main `Looper`.
Dispatch is literally a `Handler.post`-style enqueue.
`Main.immediate` first checks whether `Looper.myLooper() == mainLooper`.
If already on Main, it resumes inline; otherwise it posts.
That is why `Main.immediate` can avoid one main-Looper message enqueue/dispatch in re-entrant UI updates, but can also change ordering compared with always posting.

</details>

### 6 · ⚠️ Caveats & gotchas
- CPU work belongs on `Default`; blocking I/O belongs on `IO` or a subsystem dispatcher.
- IO shares resources with Default; unlimited fan-out can still starve work.
- `Main.immediate` avoids a post but changes ordering and stack depth.
- Pass dispatchers in through the constructor so tests can replace them.
- Switching threads costs a little each time. Wrap a whole loop in one `withContext`, not each iteration.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "IO and Default are separate pools." | IO shares threads/resources with Default. |
| "The caller chooses IO." | Main-safe suspend functions choose internally. |
| "Unconfined is faster Main." | It has unusual resume semantics. |

### 8 · ✅❌ Pros & cons
| Choice | ✅ Pro | ❌ Cost |
|---|---|---|
| Main-safe APIs | Safe simple callers | Library owns dispatchers |
| `limitedParallelism` | Caps fan-out | Not complete business backpressure |
| Custom executors | Isolation | Lifecycle/tuning burden |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| Main/Main.immediate for UI | Blocking or long CPU on Main |
| Default for CPU | Blocking sockets/files on Default |
| IO.limitedParallelism for bounded blocking | Casual fixed pools everywhere |
| Test dispatchers in tests | Hardcoded dispatchers in business logic |

### 10 · 🔍 How to observe it
- Log thread names with coroutine names.
- Use StrictMode for disk/network on main.
- Use Perfetto for stalls and pool saturation.
- Replace Main with `Dispatchers.setMain(testDispatcher)` in tests.

### 11 · 📚 References
- Android main-safety: <https://developer.android.com/kotlin/coroutines>
- Dispatchers.IO API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html>
- Coroutine dispatchers: <https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html>

---

## Flow fundamentals

### 1 · In one line
A `Flow` is a recipe for producing values over time. It does nothing until someone collects it, and it runs once for each collector. (That describes the ordinary, *cold* kind; the hot kinds come in the next section.)

### 2 · The problem it solves
A suspend function answers once. Many things on a phone keep changing: rows in a database, the text in a search box, network status. Suppose the messages screen asks for the unread count when it opens. A new message arrives, and the badge still shows the old number. You could ask again every second, or you could describe the stream and let values come to you:

```kotlin
val unread: Flow<Int> = flow {
    while (true) {
        emit(dao.countUnread())    // hand one value to the collector
        delay(5_000)
    }
}

viewModelScope.launch {
    unread
        .map { count -> if (count > 99) "99+" else "$count" }
        .collect { badge -> showBadge(badge) }
}
```

There are three parts: a **builder** that produces values, **operators** such as `map` that change them on the way, and a **terminal operator** such as `collect` that starts everything. `emit` and `collect` are both suspend functions, and that gives you two things without extra work. If `showBadge` is slow, `emit` waits for it. If the scope is cancelled, the flow stops at its next pause.

(Room can return a `Flow` directly and emits only when the table changes, which is better than this polling loop.)

Useful terminal operators: `collect { }` handles every value; `first()` takes one and cancels the rest; `toList()` gathers a flow that ends; `launchIn(scope)` collects in a new coroutine, usually after `onEach { }`.

### 3 · Why it was designed this way
Flow reuses what you already know. A slow consumer makes the producer wait by suspending, and stopping is ordinary cancellation. The stream library RxJava needed separate types and a subscription object for these jobs.

### 4 · 🏗️ How it works internally
There are two rules to learn. First, a cold flow runs its builder again for every collector, so two collectors of a network flow make two network requests. Second, values arrive in the collector's context. The producer may work elsewhere, but it must not call `emit` from another context; `flowOn`, shown below, moves the producer correctly.

```mermaid
flowchart LR
    subgraph Cold[Cold flow]
      C1[Collector A] --> B1[Run builder A]
      C2[Collector B] --> B2[Run builder B]
    end
    subgraph Hot[Hot flow]
      P[Producer exists now] --> S[StateFlow / SharedFlow / Channel]
      S --> H1[Collector A]
      S --> H2[Collector B]
    end
```

### 5 · Example
❌ Wrong:
```kotlin
val f = flow { withContext(Dispatchers.IO) { emit(dao.load()) } }
```
✅ Right:
```kotlin
val f = flow { emit(dao.load()) }.flowOn(Dispatchers.IO)
```
The first version fails with "Flow invariant is violated". In the second, `flowOn` runs everything *above* it (upstream) on IO and leaves everything below it where the collector is:

```kotlin
flow { emit(dao.load()) }       // IO
    .map { parse(it) }          // IO
    .flowOn(Dispatchers.IO)
    .map { toUiText(it) }       // collector's thread, usually Main
    .collect { show(it) }       // collector's thread
```

**Errors follow the same direction.** `catch` handles failures from above it, not from below:

```kotlin
repository.prices()
    .map { it.toUi() }
    .catch { error -> emit(PriceUi.Failed(error.message)) }   // covers prices() and map
    .collect { render(it) }                                    // a crash here is not caught
```

After `catch` the flow is over; it does not restart the source. Use `retry` or `retryWhen` for that.

<details>
<summary><b>Under the hood:</b> why operators are simple, and what <code>flowOn</code> adds</summary>


### 5.1 · Deep internals: why Flow operators are simple

At the core, Flow is almost comically small:

```kotlin
interface Flow<out T> {
    suspend fun collect(collector: FlowCollector<T>)
}

fun interface FlowCollector<in T> {
    suspend fun emit(value: T)
}
```

That shape explains most operators.
`map` returns a new `Flow` whose `collect` calls `upstream.collect` with a collector that transforms before forwarding.
Each operator wraps the flow above it and adds one behaviour (the Decorator pattern).

```kotlin
fun <T, R> Flow<T>.map(transform: suspend (T) -> R): Flow<R> = flow {
    collect { value -> emit(transform(value)) }
}
```

Real implementations are optimized, but the link is the same:

```text
collector
  ← map collector
    ← filter collector
      ← upstream flow
```

### 5.2 · Deep internals: `SafeCollector`, context preservation, and `flowOn`

`flow {}` uses `SafeCollector`.
It records the collection context and checks every `emit`.
If you call `withContext(Dispatchers.IO)` inside `flow {}` and then `emit`, the current context no longer matches the original collector context.
`SafeCollector.checkContext` fails because allowing arbitrary emission contexts would make downstream operators receive values concurrently or from unexpected threads.

That is why this throws:

```kotlin
flow {
    withContext(Dispatchers.IO) {
        emit(load()) // wrong context for this collector
    }
}
```

`flowOn(IO)` solves the problem by creating a boundary **upstream** of the collector.
When dispatcher changes, the implementation uses `ChannelFlow`/`ChannelCoroutine`-style machinery:

1. Downstream collector stays in its original context, often Main.
2. Upstream flow is collected in IO.
3. Values cross a channel boundary.
4. Downstream receives values safely in its own context.

Adjacent `flowOn`, `buffer`, `conflate`, `channelFlow`, and `produceIn` can fuse into one `ChannelFlow` so the chain does not create a new channel for every operator.
This is why operator order near `flowOn` and `buffer` matters for performance and cancellation.

</details>

### 6 · ⚠️ Caveats & gotchas
- Cold flows repeat work per collector.
- Hot flows never complete by default.
- `flowOn` affects only upstream operators.
- `catch` catches upstream exceptions, not downstream exceptions after it.
- Inside `flow { }`, do not put `emit` in a `try/catch`. An exception thrown by the collector travels back up through `emit`, so you would catch a bug in the screen as if the source had failed. Wrap only the work before `emit`, or use the `catch` operator.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Flow always runs on background." | It runs in collector context unless source/`flowOn` changes it. |
| "Cold means cached." | Cold means starts per collector. |
| "Hot means faster." | Hot means shared lifetime; it can leak. |

### 8 · ✅❌ Pros & cons
| Type | ✅ Pro | ❌ Cost |
|---|---|---|
| Cold Flow | Simple, cancellable, isolated | Duplicate upstream work |
| StateFlow | Current state | Equality traps |
| SharedFlow | Broadcast + replay/buffer | Subtle lifetime semantics |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| Cold Flow for repository streams | Expensive cold upstream collected many times |
| `flowOn` for upstream dispatcher | `withContext` around `emit` |
| Hot flow for documented shared state/signal | Hidden hot lifetime in repository |

### 10 · 🔍 How to observe it
- Add `onStart { log("start") }`.
- Log threads before/after `flowOn`.
- Test with two collectors.

### 11 · 📚 References
- Kotlin Flow guide: <https://kotlinlang.org/docs/flow.html>
- Flow API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-flow/>
- `flowOn`: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/flow-on.html>

---

## StateFlow, SharedFlow, LiveData, and events

### 1 · In one line
`StateFlow` answers "what is the value now?". `SharedFlow` announces something to everyone listening. A `Channel` hands each item to exactly one receiver.

### 2 · The problem it solves
A cold flow has no "now". Rotate the phone and the new screen starts collecting from the beginning, repeating the network call and showing an empty screen meanwhile. What a screen needs is a value that already exists:

```kotlin
data class ProfileUiState(val loading: Boolean = false, val name: String = "")

class ProfileViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(ProfileUiState())     // only we can write
    val uiState: StateFlow<ProfileUiState> = _uiState.asStateFlow() // the screen can read

    fun onNameLoaded(name: String) {
        _uiState.update { it.copy(loading = false, name = name) }
    }
}
```

After a rotation the new screen collects `uiState` and receives the latest `ProfileUiState` immediately.

Use `update { }` rather than `_uiState.value = _uiState.value.copy(…)`. The second form reads and then writes; if another coroutine writes in between, its change is lost. `update` notices the clash and tries again.

### 3 · Why it was designed this way
For state, only the latest value matters. If the screen is busy while `loading` becomes `true` and then `false`, it should draw the final state, not replay history. So `StateFlow` keeps one value, skips values a slow collector missed (this is called **conflation**), and ignores an assignment equal to the current value.

Announcements are different: two identical "message sent" notices are two events. `SharedFlow` therefore skips nothing by default and lets you choose how many past values a newcomer receives (`replay`) and how many waiting values to store (`extraBufferCapacity`).

`LiveData` is the older Android observable from before coroutines. It knows about lifecycles by itself and works well from Java. You will meet it in existing code.

Here is the difference with a collector that takes 50 ms per value:

| Time | Producer | `MutableStateFlow("S0")` collector | `MutableSharedFlow(extraBufferCapacity = 2)` collector |
|---|---|---|---|
| Collector starts | – | Gets `S0` at once | Gets nothing, waits |
| 0 ms | `S1` | Starts on `S1` | Starts on `S1` |
| 10 ms | `S2`, `S3` | Busy; `S3` replaces `S2` | Busy; both wait in the buffer |
| 30 ms | `S3` again | Ignored, equal | Buffer full, so `emit` waits (`tryEmit` returns `false`) |
| Later | – | Next value: `S3` | Next values: `S2`, `S3`, then the waiting `S3` |

### 4 · 🏗️ How it works internally — the decision tables
| Need | Best default | Why | Avoid |
|---|---|---|---|
| Screen state | `StateFlow<UiState>` | current value, Compose-friendly | `SharedFlow` as fake state |
| One latest domain setting | `StateFlow` | conflated value | Channel |
| Broadcast app signal | `SharedFlow` | all active collectors receive | StateFlow without meaningful current value |
| Navigation/snackbar event | 🟠 Depends | delivery semantics are product-specific | undocumented replay/drop behavior |
| Java/XML legacy lifecycle binding | `LiveData` | lifecycle-aware and Java-friendly | new Kotlin-only repositories |
| Work queue to one consumer | `Channel` | each value consumed once | SharedFlow broadcast |

| Feature | StateFlow | SharedFlow |
|---|---|---|
| Hot? | Yes | Yes |
| Completes? | Never normally | Never normally |
| Current value? | Required initial `value` | replay cache only if configured |
| Replay | latest one | `replay` values |
| Conflation | strong equality via `Any.equals` | no automatic distinct |
| Emit suspends? | **Never** — `value` setter is not a suspend function; `emit()` completes immediately (equal values are dropped, different values are published synchronously) | Yes if even one subscriber is too far behind and `onBufferOverflow = SUSPEND`; `tryEmit` never suspends |
| Buffer | no extra beyond latest | `replay + extraBufferCapacity` |
| Implementation note | lock; O(1) subscriber add; O(N) update | lock; O(1) subscriber add; O(N) emit |

### 5 · Example — and the event debate
**Keep the state immutable.** If `ProfileUiState` held a `MutableList` and you added to it in place, the old and new state would be the same object, the comparison would say "equal", and the screen would not change. Copy instead: `it.copy(items = it.items + newItem)`.

**A broadcast** that several listeners may hear:

```kotlin
private val _messages = MutableSharedFlow<SystemMessage>(
    replay = 0,
    extraBufferCapacity = 16,
    onBufferOverflow = BufferOverflow.DROP_OLDEST,
)
val messages = _messages.asSharedFlow()
```
With `replay = 0`, a message emitted while nobody is listening is gone. The buffer only helps listeners who are present and slow.

**Turning a cold flow into state.** A repository usually offers a cold `Flow`. `stateIn` starts one coroutine that collects it and keeps the latest value for everybody, so ten collectors cause one database query. `shareIn` does the same for a `SharedFlow`. The `started` parameter says when that coroutine should run:

| Policy | Start | Stop | Use |
|---|---|---|---|
| `Eagerly` | immediately | scope cancel | warm app cache |
| `Lazily` | first subscriber | scope cancel | start on demand, keep alive |
| `WhileSubscribed()` | first subscriber | after last subscriber + timeout | UI state from repositories |

🟢 `WhileSubscribed(5_000)` is the common ViewModel default because it keeps upstream alive for about five seconds after the last UI collector disappears. That usually covers the short unsubscribe/resubscribe gap during configuration changes without restarting expensive upstream work, yet stops real off-screen work after the grace window. `WhileSubscribed(stopTimeoutMillis, replayExpirationMillis)` also controls when replay is reset; by default replay is kept forever.

```kotlin
val uiState: StateFlow<FeedUiState> = repository.feedStream
    .map<List<Post>, FeedUiState> { FeedUiState.Ready(it) }   // name the wider type, so catch can emit Error
    .catch { emit(FeedUiState.Error(it)) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), FeedUiState.Loading)
```

🟠 **One-off events are contested.** "Show this message once" and "go to the next screen" are not quite state and not quite a broadcast. Android's architecture guide says that an event from a ViewModel should always become a state update: put `errorMessage` in the UI state, show it, then call back to clear it. Many teams use a channel instead. Each choice loses something:

| Position | Argument | Risk |
|---|---|---|
| `Channel(Channel.BUFFERED).receiveAsFlow()` | one consumer, queued event | multiple collectors compete; process death loses event |
| `MutableSharedFlow` | broadcast to active collectors | no replay drops during rotation; replay can repeat |
| events as state | durable, explicit acknowledgement | boilerplate and consumed-state design |

Decide by asking what happens if the user rotates the phone at the worst moment. If a lost event would confuse them or lose money ("payment succeeded"), it must be state, saved if necessary. If it would not matter (a "copied" notice), a channel is fine.

<details>
<summary><b>Under the hood:</b> how the hot flows store values</summary>

### 5.1 · Deep internals: `StateFlowImpl`, `SharedFlowImpl`, `stateIn`, and `shareIn`

`MutableStateFlow` is implemented by `StateFlowImpl`.
Conceptually it has:

- an atomic `_state` reference,
- a slot array for active collectors,
- equality-based deduplication,
- no suspending `emit` path for normal `value` updates.

Update trace:

1. Caller sets `state.value = newState`.
2. Implementation compares `oldState == newState`.
3. If equal, update is dropped.
4. If different, atomic state is changed.
5. Collector slots are marked/resumed so each collector sees the latest value.
6. Slow collectors skip intermediate values and receive the newest state.

That is why `StateFlow` is excellent for state and dangerous for every-event streams.
It conflates and deduplicates by `equals`.

`MutableSharedFlow` is implemented by `SharedFlowImpl`.
Conceptually it maintains a ring buffer containing replay values plus extra buffered values.
It tracks collector indices into that buffer.
`replay` controls what a new subscriber receives first.
`extraBufferCapacity` allows slow subscribers to lag.
`onBufferOverflow` decides whether emit suspends, drops oldest, or drops latest when at least one subscriber is slow.
With no subscribers, only replay is retained; overflow policy does not meaningfully run.

`stateIn` and `shareIn` create a sharing coroutine in the provided scope.
That coroutine collects the cold upstream and writes into a `StateFlowImpl` or `SharedFlowImpl`.
`SharingStarted` is a strategy object that observes subscription count and emits commands such as start, stop, and replay expiration.
`WhileSubscribed(5_000)` delays the stop command so a configuration-change collector gap does not restart upstream.

</details>

### 6 · ⚠️ Caveats & gotchas
- `StateFlow` drops equal updates; use immutable state or a version/id when equal updates matter.
- A default `MutableSharedFlow()` has no buffer. `emit` waits for every subscriber, and `tryEmit` returns `true` only when there are no subscribers, in which case the value is lost.
- Hot flows never complete normally.
- A `Channel` is usually point-to-point; multiple collectors of `receiveAsFlow()` compete.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "StateFlow emits every assignment." | It suppresses equal values. |
| "SharedFlow replaces all LiveData." | State should usually be StateFlow; SharedFlow is broadcast. |
| "5 seconds is magic." | It is long enough to cover a rotation and short enough to stop work soon after the user leaves. |
| "Events are solved." | Delivery semantics are product-specific. |

### 8 · ✅❌ Pros & cons
| Type | ✅ Pro | ❌ Cost |
|---|---|---|
| StateFlow | current state, Compose-friendly | equality/mutability traps |
| SharedFlow | configurable replay/buffer/broadcast | O(N) emit and subtle no-subscriber behavior |
| LiveData | lifecycle-aware and Java/XML friendly | less powerful Kotlin stream model |
| Channel | queue semantics | close/capacity/consumer complexity |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| StateFlow for ViewModel UI state | mutable objects inside state |
| SharedFlow for broadcast signals | navigation events without delivery policy |
| WhileSubscribed(5_000) for UI state sharing | Eagerly on expensive upstream by default |
| Channel for one-consumer event queues | broadcast to many independent collectors |

### 10 · 🔍 How to observe it
- Count upstream starts with `onStart`.
- Test equal-value assignments.
- Rotate and assert `WhileSubscribed(5_000)` avoids restart.
- Use Turbine with multiple collectors.

### 11 · 📚 References
- StateFlow API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/>
- SharedFlow API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/>
- WhileSubscribed API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-sharing-started/-companion/-while-subscribed.html>
- Android `stateIn` + 5 seconds example: <https://developer.android.com/topic/libraries/architecture/coroutines>

---

## Flow operator field guide

### 1 · In one line
Most operators change one value at a time and keep the order. The interesting ones differ in what they do when a new value arrives while the old one is still being handled.

### 2 · The problem it solves
A search box is the classic case. The user types `ko`, then `kotlin`. Without care you send a request per keystroke, and if the answer for `ko` arrives last, the screen shows results for the wrong word.

```kotlin
val results: StateFlow<List<Result>> = query            // a MutableStateFlow<String>
    .mapLatest { text ->                                // new text cancels everything below
        if (text.isBlank()) return@mapLatest emptyList()
        delay(300)                                      // wait until typing pauses for 300 ms
        repository.search(text)
    }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
```

Suppose the user types `ko` at 0 ms and `kotlin` at 200 ms. The block for `ko` is cancelled while it is still in `delay`, so `ko` is never sent. At 500 ms the block for `kotlin` gets past its delay, and one request goes out. If the user types more while that request is running, or clears the field, `mapLatest` cancels it at once, so an old answer cannot overwrite a new one.

This version leaves out errors, and a real one must not. If `repository.search` throws, the exception ends the whole pipeline, and in `viewModelScope` it crashes the app. A `catch` after `mapLatest` stops the crash, but the search box is still dead, because `catch` does not restart the source. So handle the failure *inside* the `mapLatest` block: rethrow `CancellationException`, and for anything else return a value that the screen can show as an error.

There is also a `debounce(300)` operator, and you will often see `query.debounce(300).filter { it.isNotBlank() }.mapLatest { … }`. It has a gap: for the first 300 ms after a new letter the old search is still running and may still deliver, and clearing the field cancels nothing, because the blank text is filtered out. `debounce` is a good choice when there is no running work to cancel, for example when saving a draft.

### 3 · Why it was designed this way
Operators stay cold and sequential unless you ask for more, so a chain behaves like a loop you can read. The few that add concurrency (`buffer`, `flatMapMerge`, `flowOn`, `shareIn`, `stateIn`) are named for it.

### 4 · 🏗️ How it works internally — the operator decision table
Learn `map`, `filter`, `combine`, `debounce`, `flatMapLatest`, `catch` and `stateIn` first; look the others up when you need them. An operator marked `@FlowPreview` or `@ExperimentalCoroutinesApi` works, but may change, and needs an opt-in annotation.

| Operator | Use | Android example | Internal/caveat |
|---|---|---|---|
| `map` | one input to one output | DTO to UI model | sequential; suspends if transform suspends |
| `filter` | drop values | valid search queries | preserves order |
| `transform` | emit zero/one/many | loading plus data | most flexible basic operator |
| `onEach` | side effect | logging/cache write | value unchanged |
| `onStart` | before upstream | initial loading | per collection |
| `onCompletion` | observe completion | hide spinner | cause may be cancellation |
| `catch` | handle upstream error | emit error state | does not catch downstream |
| `retry` | retry predicate/count | transient HTTP | beware non-idempotent work |
| `retryWhen` | retry with attempt | backoff | delay is virtual-time testable |
| `debounce` (`@FlowPreview`) | wait for quiet | search box | drops intermediate |
| `sample` (`@FlowPreview`) | latest periodically | sensor sampling | may miss final |
| `distinctUntilChanged` | drop equal consecutive | avoid redundant UI | uses equals |
| `buffer` | let the producer run ahead | slow rendering | keeps order; uses memory; can drop values if told to |
| `conflate` | keep latest | progress percent | drops intermediate |
| `collectLatest` | cancel old body | render latest search | body must be cancellable |
| `mapLatest` (`@ExperimentalCoroutinesApi`) | transform only the newest value | search request | cancels the running transform |
| `flatMapLatest` (`@ExperimentalCoroutinesApi`) | switch latest inner | query results | cancels previous inner; buffered by default |
| `flatMapMerge` (`@ExperimentalCoroutinesApi`) | merge inners concurrently | parallel details | interleaves order; default concurrency = **16** |
| `flatMapConcat` (`@ExperimentalCoroutinesApi`) | inner flows sequentially | ordered writes | slow for many |
| `combine` | latest from each | form validation | emits on any source after all emit |
| `zip` | pair nth values | aligned finite streams | waits for pairs; completes with one side |
| `merge` | interleave same-type flows | multiple UI intents | no pairing |
| `scan` | running accumulation | incremental state | copy immutable state |
| `stateIn` | cold to StateFlow | ViewModel UI state | needs scope, started, initial |
| `shareIn` | cold to SharedFlow | shared ticker/events | needs scope/replay |

### 5 · Example — classic comparisons
#### `combine` vs `zip`
A form's Submit button depends on three fields. When any one changes, you want to recalculate with the latest of all three. That is `combine`. `zip` instead pairs the first with the first, the second with the second, and so on.

| Question | `combine` | `zip` |
|---|---|---|
| When emits? | After all sources emit once, then on any update | When each source has next unpaired value |
| Mental model | Spreadsheet recalculates latest inputs | Zipper pairs rows by index |
| Best for | UI state from independent state streams | Finite aligned sequences |
| Trap | Fast source emits many times | Waits forever if partner missing |

```kotlin
val canSubmit = combine(name, email, accepted) { n, e, a ->
    n.isNotBlank() && e.contains('@') && a
}
val paired = localIds.zip(remoteIds) { local, remote -> local to remote }
```

#### `flatMapLatest` vs `flatMapMerge` vs `flatMapConcat`
Use these when each value starts *another flow*. The user picks account 7, and you want to watch that account's messages: `selectedId.flatMapLatest { id -> dao.messages(id) }`. The three differ in what happens to account 7's flow when account 9 is picked.

| Operator | Ordering | Cancellation | Concurrency | Use |
|---|---|---|---|---|
| `flatMapLatest` (`@ExperimentalCoroutinesApi`) | latest only | cancels old inner | one latest | search query / selected account |
| `flatMapMerge` (`@ExperimentalCoroutinesApi`) | interleaved | old inners continue | many (default 16) | parallel independent loads |
| `flatMapConcat` (`@ExperimentalCoroutinesApi`) | outer order | no switching | one | queued dependent work |

### 6 · ⚠️ Caveats & gotchas
- `catch` catches upstream only; put it after operators whose exceptions you want to handle.
- `collectLatest` cancels the previous body; do not use it for non-idempotent writes unless safe.
- Time operators need virtual-time tests.
- `flatMapMerge` can create too much concurrency; bound it.
- Sharing operators need explicit scope and `SharingStarted` policy.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`combine` and `zip` are interchangeable." | Latest-state vs index-pairing. |
| "Every operator adds a thread." | Most are sequential; only some add coroutines/channels. |
| "`collectLatest` makes work faster." | It cancels obsolete work if cancellable. |

### 8 · ✅❌ Pros & cons
| Style | ✅ Pro | ❌ Cost |
|---|---|---|
| Sequential transforms | Readable | Operator/lambda allocations |
| Concurrent operators | Throughput | Ordering/cancellation complexity |
| Sharing | Avoid duplicate upstream | Lifetime/replay complexity |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| `combine` for UI state | `zip` for live UI state |
| `flatMapLatest` for switching user intent | Must-complete writes |
| `buffer` for measured imbalance | Buffers as race fixes |
| `stateIn` for ViewModel UI state | Cold chains collected by many Compose nodes |

### 10 · 🔍 How to observe it
- Put `onEach` before/after suspect operators.
- Use Turbine for emission order.
- Use virtual time for debounce/retry/sample.

### 11 · 📚 References
- Flow guide: <https://kotlinlang.org/docs/flow.html>
- Flow API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/>

---

## Android integration

### 1 · In one line
Start each coroutine in the scope of the thing that needs its result, and collect flows only while the screen is visible.

### 2 · The problem it solves
This Fragment shows a live location:

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    lifecycleScope.launch {
        viewModel.location.collect { binding.label.text = "$it" }
    }
}
```

It has two bugs. When the user presses Home, collecting goes on, so the GPS stays active behind a screen nobody sees. And when the user goes to another Fragment and returns, Android destroys and recreates the *view* while the Fragment object survives. `onViewCreated` runs again, a second collector starts, and the first one still holds the old, dead view.

### 3 · Why it was designed this way
Android has several lifetimes nested inside each other: process, ViewModel, Fragment, its view, one composable. No single scope can fit them all, so AndroidX offers one for each. You choose by asking when the result stops being useful.

### 4 · 🏗️ How it works internally — the API map
"STARTED" below is the lifecycle state of a screen that is visible. [Chapter 07](07-lifecycle-viewmodel-navigation.md) covers the states in full.

| API | Owner lifetime | Cancels/stops when | Default use |
|---|---|---|---|
| `viewModelScope` | `ViewModel` | `onCleared()` | Screen state surviving config changes |
| `lifecycleScope` | `LifecycleOwner` | lifecycle destroyed | Activity/Fragment UI work |
| `viewLifecycleOwner.lifecycleScope` | Fragment view | `onDestroyView()` | View binding collection |
| `rememberCoroutineScope()` | Composition call site | leaves composition | event handlers such as snackbar |
| `LaunchedEffect(key)` | Composition + keys | leaves or key changes | declarative Compose effects |
| `CoroutineWorker` | WorkManager work | work stopped/cancelled | deferrable persistent work |
| `repeatOnLifecycle(STARTED)` | active lifecycle window | below STARTED | View Flow collection |
| `flowWithLifecycle` | Flow gate | below min state | simple single-flow gating |
| `collectAsStateWithLifecycle()` | Compose + Lifecycle | below STARTED by default | 🟢 Android Compose state collection |

Both `viewModelScope` and `lifecycleScope` use `SupervisorJob() + Dispatchers.Main.immediate`. So one failed `launch` does not cancel its neighbours, and your code starts on the main thread. An exception nobody catches still crashes the app.

`repeatOnLifecycle(state)` **serially cancels and relaunches** its block as the lifecycle crosses the threshold. When the lifecycle drops below `state`, the block's `Job` is cancelled (triggering structured cancellation of everything inside). When the lifecycle rises back to `state`, the block is launched fresh. This means each active window is a new coroutine, not a resumed one.

🔵 `launchWhenStarted` is older/deprecated guidance. It suspended the coroutine below the lifecycle state; upstream hot producers could remain active. `repeatOnLifecycle` cancels and restarts the block, cancelling upstream collection and saving battery.

### 5 · Example
The same Fragment, fixed, and then the Compose equivalent:

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.uiState.collect { render(it) }
        }
    }
}

@Composable
fun FeedRoute(viewModel: FeedViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    FeedScreen(uiState, onRefresh = viewModel::refresh)
}
```
Press Home and collection is cancelled; return and it starts again, receiving the current state first. To collect two flows, put two `launch { … }` blocks inside `repeatOnLifecycle`. A second `collect` written after the first would never run, because collecting a `StateFlow` never finishes.

This is also why `WhileSubscribed(5_000)` pairs well with it. The screen stops collecting, the count of subscribers drops to zero, and five seconds later the ViewModel stops the GPS or the database query as well.

`collectAsState()` is fine for platform-independent Compose or intentional always-on collection; Android app UI should default to `collectAsStateWithLifecycle()`.

### 6 · ⚠️ Caveats & gotchas
- In Fragments with Views, prefer `viewLifecycleOwner.lifecycleScope`, not `fragment.lifecycleScope`.
- In Compose, `rememberCoroutineScope` is for click handlers and `LaunchedEffect` is for work tied to being on screen. [Chapter 04](04-compose-internals-and-state.md#side-effects) teaches both.
- `CoroutineWorker` is still governed by WorkManager constraints, quotas, retries, and process death.
- Collecting hot flows forever without lifecycle gating burns battery off-screen.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`viewModelScope` pauses when UI stops." | It survives rotation and cancels at ViewModel clear; it does not pause at STOP. |
| "`launchWhenStarted` stops upstream." | It suspends; `repeatOnLifecycle` cancels/restarts the block. |
| "`collectAsState` is equivalent." | It lacks Android lifecycle gating. |

### 8 · ✅❌ Pros & cons
| API | ✅ Pro | ❌ Cost |
|---|---|---|
| `viewModelScope` | Survives rotation | Not persistent after process death |
| `repeatOnLifecycle` | Stops upstream off-screen | Restart semantics must be idempotent |
| `collectAsStateWithLifecycle` | Safe Compose default | AndroidX lifecycle dependency |
| `CoroutineWorker` | Structured persistent work | Scheduling constraints and retries |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| `viewModelScope` for screen state production | Long uploads that must survive process death |
| `repeatOnLifecycle(STARTED)` for View Flow collection | `launchWhenStarted` for active streams |
| `collectAsStateWithLifecycle` in Android Compose | Manual collection for plain UI state |
| `rememberCoroutineScope` for event callbacks | Data loads every recomposition |

### 10 · 🔍 How to observe it
- Log collection start/stop while rotating and backgrounding.
- Use battery/network profiler to prove upstream stops.
- Watch collector count after navigation.

### 11 · 📚 References
- Lifecycle-aware coroutines: <https://developer.android.com/topic/libraries/architecture/coroutines>
- Android coroutines: <https://developer.android.com/kotlin/coroutines>
- Compose side effects: <https://developer.android.com/develop/ui/compose/side-effects>
- WorkManager `CoroutineWorker`: <https://developer.android.com/reference/kotlin/androidx/work/CoroutineWorker>

---

## Callback interop

### 1 · In one line
Wrap a callback that fires once with `suspendCancellableCoroutine`, and a listener that keeps firing with `callbackFlow`.

### 2 · The problem it solves
Plenty of Android still talks through listeners. A location request looks like this:

```kotlin
client.getLastLocation(
    onSuccess = { location -> show(location) },
    onError = { error -> showError(error) },
)
```

You cannot call that in the middle of a suspend function and get a value back. You need an adapter that pauses the coroutine, resumes it from the callback, and tells the old API to stop if the coroutine is cancelled:

```kotlin
suspend fun LocationClient.awaitLastLocation(): Location =
    suspendCancellableCoroutine { continuation ->
        val request = getLastLocation(
            onSuccess = { continuation.resume(it) },
            onError = { continuation.resumeWithException(it) },
        )
        continuation.invokeOnCancellation { request.cancel() }
    }
```

This is the `Continuation` from the first core section, now in your own hands. `resume` may be called only once; a second call throws. That is why an API that fires repeatedly needs a Flow.

### 3 · Why it was designed this way
Kotlin cannot change old Java APIs, so it gives you small adapters. Write each one once, at the edge of the app, and the rest of the code never sees a listener.

### 4 · 🏗️ How it works internally — the API map
| Adapter | Use for | Cancellation cleanup | Caveat |
|---|---|---|---|
| `suspendCoroutine` | non-cancellable one-shot callback | none | rarely enough on Android |
| `suspendCancellableCoroutine` | one-shot callback/listener | `invokeOnCancellation` | preferred bridge |
| `callbackFlow` | multi-shot listener stream | `awaitClose` | channel capacity matters |
| `future` / `asDeferred` | future interop | adapter-specific | Java boundary |
| Rx adapters | Rx boundary | disposable bridge | migration boundary |
| `runInterruptible` | interruptible blocking calls | thread interrupt | API must honor interrupt |

### 5 · Example
```kotlin
suspend fun <T : Any> Call<T>.awaitBody(): T = suspendCancellableCoroutine { cont ->
    enqueue(object : Callback<T> {
        override fun onResponse(call: Call<T>, response: Response<T>) {
            val body = response.body()
            if (response.isSuccessful && body != null) cont.resume(body)
            else cont.resumeWithException(HttpException(response))
        }
        override fun onFailure(call: Call<T>, t: Throwable) {
            if (call.isCanceled) cont.cancel(CancellationException("Call cancelled", t))
            else cont.resumeWithException(t)
        }
    })
    cont.invokeOnCancellation { cancel() }
}

data class LightReading(val lux: Float, val timestampNanos: Long)

fun SensorManager.lightReadings(sensor: Sensor): Flow<LightReading> = callbackFlow {
    val listener = object : SensorEventListener {
        override fun onSensorChanged(event: SensorEvent) {
            // Android may reuse the event object, so copy out what you need now.
            trySend(LightReading(lux = event.values[0], timestampNanos = event.timestamp))
        }
        override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) = Unit
    }
    if (!registerListener(listener, sensor, SensorManager.SENSOR_DELAY_NORMAL)) {
        close(IllegalStateException("Could not register for ${sensor.name}"))
    }
    awaitClose { unregisterListener(listener) }
}
```

`awaitClose` keeps the flow open and runs its block when the collector leaves. Without it, `callbackFlow` throws, because the listener would never be removed. `trySend` puts a value in the flow's buffer (64 by default) without pausing, which matters because a listener is an ordinary function. If the buffer is full the value is dropped, which is acceptable for light readings and not for payments. Add `.conflate()` when only the newest reading matters.

### 6 · ⚠️ Caveats & gotchas
- For synchronously firing callbacks, initialize state before registration.
- If an API can call both success and error, make sure only the first one resumes the continuation.
- Unregister in `awaitClose`, with the same listener object you registered. A new lambda will not match, and the old listener leaks.
- Use `trySend` from normal callbacks; `send` is suspend.
- Choose buffer capacity intentionally for event-heavy flows.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Any callback can become `suspendCoroutine`." | Multi-shot callbacks are streams; use `callbackFlow`. |
| "Coroutine cancellation cancels SDK work automatically." | Only if you wire cleanup. |
| "`callbackFlow` is hot." | The builder is cold; each collector registers. |

### 8 · ✅❌ Pros & cons
| Adapter | ✅ Pro | ❌ Cost |
|---|---|---|
| `suspendCancellableCoroutine` | Precise one-shot bridge | Manual race/cancellation handling |
| `callbackFlow` | Structured listener stream | Channel overhead and cleanup discipline |
| Rx/future adapters | Gradual migration | Boundary complexity |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| `suspendCancellableCoroutine` for exactly one result | Listener streams |
| `callbackFlow` for listeners until closed | Raw `MutableSharedFlow` adapters with no cleanup |
| `runInterruptible` for interruptible blocking APIs | Non-interruptible native calls |

### 10 · 🔍 How to observe it
- Count listener registration/unregistration.
- Navigate away and assert `awaitClose` ran.
- Use LeakCanary for leaked owners/listeners.

### 11 · 📚 References
- `callbackFlow`: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/callback-flow.html>
- `suspendCancellableCoroutine`: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/suspend-cancellable-coroutine.html>
- Integration modules: <https://github.com/Kotlin/kotlinx.coroutines/tree/master/integration>

---

## Backpressure, Channels, select, Mutex, and Semaphore

### 1 · In one line
When a producer is faster than its consumer, something must wait, be stored, or be dropped. These tools let you say which.

### 2 · The problem it solves
A sensor sends 200 readings a second and your screen can draw 60. By default a Flow slows the producer down: `emit` waits until the collector is ready. This pressure from the slow side on the fast side is called **backpressure**. A sensor cannot be slowed down, so you must choose what to lose.

A second problem looks similar. Two coroutines find the same cache entry missing, and both download it. They need to take turns:

```kotlin
private val cacheMutex = Mutex()

suspend fun cachedUser(id: UserId): User = cacheMutex.withLock {
    memoryCache[id] ?: repository.load(id).also { memoryCache[id] = it }
}
```

A **`Mutex`** lets one coroutine in at a time. The others pause without holding a thread. The second caller enters after the first has finished and finds the entry in the cache.

This simple version also makes callers for *different* users wait for each other during a download. If that shows up in measurements, keep one lock per id, or store the running `Deferred` in the map.

### 3 · Why it was designed this way
Java's `synchronized` solves turn-taking by blocking the thread, and it cannot contain a suspend call. Coroutine tools do the same jobs by suspending.

A **`Channel`** is the lower-level queue under many Flow operators. One coroutine calls `send`, another calls `receive`, and each item goes to exactly one receiver. Use it when you want work shared out among several workers, or one consumer for a queue of events.

### 4 · 🏗️ How it works internally
| Tool | Meaning | Use | Trap |
|---|---|---|---|
| `Channel.RENDEZVOUS` / `0` | no buffer; sender and receiver meet | handshake protocols | sender suspends |
| `Channel.BUFFERED` | default buffered capacity | UI one-off queue | capacity is implementation/config dependent |
| `Channel.CONFLATED` | keep latest only | progress/state-like signal | drops intermediate values |
| `Channel.UNLIMITED` | sender never capacity-suspends | rare trusted producer | unbounded memory growth |
| `buffer(capacity, onBufferOverflow)` | channel between upstream/downstream | producer/consumer imbalance | memory or drops |
| `conflate()` | keep latest when collector is slow | progress percent | drops intermediate |
| `collectLatest` | cancel old collector body | search result rendering | body must be cancellation-safe |
| `select {}` | first available suspending clause wins | channel/deferred/time races | fairness complexity |
| `Mutex` | suspending mutual exclusion | cache critical section | not `synchronized` |
| `Semaphore` | suspending permits | API fan-out limit | FIFO resumption order (contractual) ≠ completion order after dispatch; not fairness magic |

### 5 · Example
```kotlin
sensorEvents
    .buffer(capacity = 64, onBufferOverflow = BufferOverflow.DROP_OLDEST)
    .sample(250.milliseconds)
    .collect { renderSensorSummary(it) }

private val navigationEvents = Channel<NavigationEvent>(Channel.BUFFERED)
val navigationFlow: Flow<NavigationEvent> = navigationEvents.receiveAsFlow()

private val apiSlots = Semaphore(4)
suspend fun <T> limitedApiCall(block: suspend () -> T): T = apiSlots.withPermit { block() }
```
The first pipeline keeps at most 64 waiting readings, throws away the oldest when full, and draws four times a second. The `Semaphore` is a `Mutex` with four places: at most four API calls run at once and the fifth waits.

`select` waits for whichever of several things happens first, for example a value or a stop signal:

```kotlin
val next: String? = select {
    messages.onReceive { it }
    stopped.onJoin { null }        // stopped is a Job
}
```

If both are ready, the first clause listed wins, so put the more important one first. You will rarely need it in app code.

<details>
<summary><b>Under the hood:</b> how a channel matches senders and receivers</summary>

### 5.1 · Deep internals: `BufferedChannel`, rendezvous, and `select`

Modern kotlinx.coroutines channels are implemented on a lock-free `BufferedChannel` design conceptually modelled as **one segmented infinite array** where senders and receivers each claim positions via separate monotonic counters.
The exact implementation is heavily optimized, but the senior mental model is:

| Concept | Meaning |
|---|---|
| segment | fixed-size chunk of logical cells; the array grows by appending segments so no single giant array is needed |
| logical cell | can hold a sender's value, a suspended sender, a suspended receiver, a closed marker, or a transition state |
| send counter | monotonically increasing; sender claims the next send position |
| receive counter | monotonically increasing; receiver claims the next receive position |
| rendezvous | sender and receiver claim the same cell index at the same time |
| continuation nodes | suspended senders/receivers parked in a cell and resumed when a matching peer arrives |

Capacity changes matching semantics:

| Capacity | Internal behavior | Example |
|---|---|---|
| rendezvous `0` | sender and receiver must meet; otherwise one suspends | hand-off protocol |
| buffered `n`/`BUFFERED` | sender fills cells until capacity; then suspends or overflows | UI event queue |
| conflated | one logical latest slot; older value replaced | progress |
| unlimited | send index can advance without capacity suspension | rare trusted producer |

Rendezvous trace:

1. Sender calls `send(value)` on capacity 0.
2. No receiver is waiting, so sender's continuation is recorded in a cell and suspended.
3. Receiver calls `receive()`.
4. Receiver atomically claims the sender cell, extracts the value, and resumes sender.
5. Both coroutines continue without a blocked OS thread.

Buffered trace:

1. Sender claims the next send index.
2. If the number of in-flight elements is below capacity, value is stored and sender continues.
3. If full and overflow is `SUSPEND`, sender continuation is stored.
4. If overflow is `DROP_OLDEST` or `DROP_LATEST`, buffer state is updated according to policy.

`select {}` integrates by registering cancellable clauses with channels/deferreds.
Whichever clause wins atomically resumes the select continuation; losing clauses are disposed.
This is powerful but subtle because fairness, cancellation, and registration order can affect behavior.

</details>

### 6 · ⚠️ Caveats & gotchas
- Unbounded channels hide backpressure until memory pressure.
- `close()` on a channel means "no more items". Items already sent are still received. An exception passed to `close(cause)` is thrown to the receiver after them.
- `Mutex` is **non-reentrant** — a coroutine that calls `withLock` while already holding the lock waits for itself forever.
- Do not run blocking work inside `Mutex.withLock` on Main.
- Keep `select` small and tested.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Flow has no backpressure." | Default `emit` suspends. |
| "`buffer` fixes slow collectors." | It trades waiting for memory or drops. |
| "`Mutex` is Kotlin `synchronized`." | `Mutex` suspends coroutines; `synchronized` blocks threads. |

### 8 · ✅❌ Pros & cons
| Tool | ✅ Pro | ❌ Cost |
|---|---|---|
| Suspension backpressure | Simple safe default | Producer tied to consumer |
| Buffer/conflate/latest | Responsiveness | Value loss or memory growth |
| Channel | Explicit coroutine queue | Closing/capacity/fan-out complexity |
| Mutex/Semaphore | Thread-friendly coordination | Logical deadlocks still possible |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| Default Flow suspension for repository streams | Buffers by habit |
| `conflate` for progress/latest-only streams | Audit logs or financial events |
| `Channel.BUFFERED` for one-consumer event queues | `UNLIMITED` from untrusted producers |
| `Mutex.withLock` for suspend-safe critical sections | `synchronized` around suspend code |

### 10 · 🔍 How to observe it
- Use Turbine to assert dropped vs buffered values.
- Track producer counts and heap growth.
- Heap-dump unbounded queues.

### 11 · 📚 References
- Channels: <https://kotlinlang.org/docs/channels.html>
- Channel API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.channels/-channel/>
- Mutex API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.sync/-mutex/>
- Semaphore API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.sync/-semaphore/>

---

## Testing coroutines and Flow

### 1 · In one line
`runTest` runs coroutines on a fake clock, so a test of a five-second timeout takes milliseconds and gives the same answer every time.

### 2 · The problem it solves
The search box waits 300 ms after the last keystroke. A test that sleeps for 300 ms is slow, and it fails now and then on a busy machine. You want to say "300 ms have passed" and check exactly what happened.

### 3 · Why it was designed this way
`delay` asks the dispatcher to wake it later. A test dispatcher keeps its own clock and moves it forward only when told, or when everything is waiting. This only works if your code uses the test's dispatcher, which is the practical reason for passing scopes and dispatchers in instead of hardcoding them.

### 4 · 🏗️ How it works internally — and the API map
| API | Role | Use | Caveat |
|---|---|---|---|
| `runTest` | runs the test body with a virtual clock | every coroutine test | uncaught child failures fail the test |
| `runCurrent()` | runs everything due at the current time | after `advanceTimeBy` | does not move the clock |
| `backgroundScope` | scope cancelled when the test ends | collectors that never finish | not for work you must wait for |
| `TestScope` | scope with test scheduler | inject into ViewModel/app scope | owns scheduler semantics |
| `StandardTestDispatcher` | queued deterministic dispatcher | most unit tests | call `runCurrent`/advance APIs |
| `UnconfinedTestDispatcher` | starts eagerly on current thread | simple eager tests | can hide ordering bugs |
| `advanceTimeBy(ms)` | moves virtual clock | debounce/retry/timeouts | not performance measurement |
| `advanceUntilIdle()` | drains queued work | after launching | infinite work can hang |
| `Dispatchers.setMain` | replace Main in JVM tests | ViewModel/Compose-adjacent tests | reset after test |
| Turbine | Flow assertion library | hot/infinite flow assertions | extra test dependency |

### 5 · Example
This class and test compile and pass as shown. (`mapLatest` needs an opt-in annotation.)

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class SearchStateHolder(
    private val search: suspend (String) -> List<String>,
    scope: CoroutineScope,
) {
    private val query = MutableStateFlow("")

    val results: StateFlow<List<String>> = query
        .mapLatest { text ->
            if (text.isBlank()) return@mapLatest emptyList()
            delay(300)
            search(text)
        }
        .stateIn(scope, SharingStarted.Eagerly, emptyList())

    fun onQueryChanged(text: String) { query.value = text }
}

@Test
fun search_waits_until_typing_stops() = runTest {
    val requests = mutableListOf<String>()
    val holder = SearchStateHolder(
        search = { text -> requests += text; delay(200); listOf("result for $text") },
        scope = backgroundScope,
    )

    holder.results.test {                              // Turbine: collect and inspect
        assertEquals(emptyList<String>(), awaitItem()) // initial value
        runCurrent()                                   // let the pipeline start

        holder.onQueryChanged("ko")
        advanceTimeBy(200)
        holder.onQueryChanged("kotlin")
        runCurrent()
        advanceTimeBy(299)
        runCurrent()
        assertEquals(emptyList<String>(), requests)    // 299 ms of quiet: still waiting

        assertEquals(listOf("result for kotlin"), awaitItem())
        assertEquals(listOf("kotlin"), requests)       // "ko" was never searched
    }
}

@Test
fun clearing_the_field_cancels_a_running_search() = runTest {
    val holder = SearchStateHolder({ delay(1_000); listOf("late answer") }, backgroundScope)
    runCurrent()
    holder.onQueryChanged("kotlin")
    advanceTimeBy(500)                                 // the search is now running
    holder.onQueryChanged("")
    advanceTimeBy(5_000)
    assertEquals(emptyList<String>(), holder.results.value)
}
```

`test { }` and `awaitItem()` come from **Turbine**, a small library that collects a flow and lets you take values one by one. The final `awaitItem()` waits, so the fake clock moves on by itself through the last millisecond and the 200 ms search.

When a class switches threads itself, give it its dispatchers too. Projects with many such classes often pass one small object instead of three parameters:

```kotlin
interface AppDispatchers {
    val main: CoroutineDispatcher
    val io: CoroutineDispatcher
    val default: CoroutineDispatcher
}
```

A test supplies a version in which all three are `StandardTestDispatcher(testScheduler)`. Sharing the test's scheduler matters: a dispatcher with its own scheduler has its own clock, and `advanceTimeBy` would not move it.

For a `ViewModel`, `viewModelScope` uses `Dispatchers.Main`, which does not exist on a desktop JVM. Replace it around each test:

```kotlin
class MainDispatcherRule(
    private val dispatcher: TestDispatcher = StandardTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) = Dispatchers.setMain(dispatcher)
    override fun finished(description: Description) = Dispatchers.resetMain()
}
```

`runTest` then shares that dispatcher's clock. A `stateIn` that uses `WhileSubscribed` starts only when something collects it, so reading `.value` in a test without a collector returns the initial value for ever. Collect it, for example with `backgroundScope.launch { vm.uiState.collect {} }`, and then call `runCurrent()` before asserting, so that the collector and the upstream really start. (`advanceUntilIdle()` is not enough here: it does not wait for work that exists only in `backgroundScope`.)

### 6 · ⚠️ Caveats & gotchas
- Do not use `Thread.sleep` for coroutine timing tests; use virtual time.
- If production code hardcodes `Dispatchers.IO`, tests cannot fully control it; inject dispatchers.
- `StandardTestDispatcher` does not run new coroutines immediately.
- Reset Main after replacing it to avoid cross-test pollution.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`runBlockingTest` is modern." | Use `runTest`; older APIs were replaced. |
| "Virtual time tests performance." | It tests ordering/time semantics, not CPU/I/O speed. |
| "Turbine is mandatory." | It is useful; finite flows can use `first`, `single`, or `toList`. |

### 8 · ✅❌ Pros & cons
| Tool | ✅ Pro | ❌ Cost |
|---|---|---|
| `runTest` | fast deterministic delay skipping | scheduler literacy required |
| Dispatcher injection | full production/test control | plumbing overhead |
| Turbine | readable emission assertions | extra dependency |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| `StandardTestDispatcher` for deterministic unit tests | assuming launches ran before advancing |
| `UnconfinedTestDispatcher` for simple eager tests | complex ordering-sensitive tests |
| Turbine for hot/infinite flows | `toList()` on infinite `StateFlow` without `take` |

### 10 · 🔍 How to observe it
- Assert `currentTime` inside `runTest`.
- Intentionally omit `advanceUntilIdle()` once to understand queued tasks.
- Use Turbine timeouts to catch missing emissions clearly.

### 11 · 📚 References
- kotlinx-coroutines-test API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/>
- Android coroutine testing guide: <https://developer.android.com/kotlin/coroutines/test>
- Turbine: <https://github.com/cashapp/turbine>
- Broader strategy: [17 · Testing Strategy](17-testing.md)

---

## Failure modes and debugging

### 1 · In one line
Coroutine bugs rarely crash where they start. Find the owner, the dispatcher and the last pause, and most of them explain themselves.

### 2 · The problem it solves
A tester reports: "After using the app for ten minutes the phone is warm, even on the home screen." There is no crash and no stack trace. Something is still running, and you need to find what started it. The usual symptoms are of this kind: battery drain, duplicate requests, an old result over a new one, a spinner that never stops, tests that fail one time in fifty.

A practical order of questions:

1. **Who owns it?** Search for the `launch` and ask what cancels that scope.
2. **What is it waiting for?** List the living coroutines with a dump.
3. **Which thread is it on?** Log `Thread.currentThread().name`, or look at a trace.
4. **Did somebody swallow a cancellation or a timeout?** Search for `catch (e: Exception)`, `runCatching` and `withTimeout`.

### 3 · Why it was designed this way — why debugging needs special tools
A blocked thread shows its whole history on the stack. A paused coroutine is an object in memory with no stack at all, so an ordinary thread dump does not show it. Coroutine tools read those objects and rebuild the picture.

### 4 · 🏗️ How it works internally — the failure-mode table
| Failure | Symptom | Root cause | Fix |
|---|---|---|---|
| `GlobalScope` leak 🔴 | work continues after owner gone | no owner cancels it | owned scope or injected app scope |
| unbounded `Channel` | memory climb / OOM | producer faster than consumer | bound capacity + overflow policy |
| forgotten `awaitClose` | listener leak / duplicate callbacks | callbackFlow never unregisters | always unregister |
| `flowOn` misuse | wrong thread or lost in-flight values | misunderstood upstream boundary | place near source and test |
| forever `SharedFlow` collection | off-screen work | no lifecycle gate | repeatOnLifecycle / collectAsStateWithLifecycle |
| IO starvation | jank/timeouts | too many blocking calls | limit parallelism / isolate executor |
| swallowed cancellation | stale UI update | `runCatching` / broad catch | rethrow `CancellationException` |
| mutable StateFlow state | UI does not update | in-place mutation / equals trap | immutable copies |

### 5 · Example — the debugging tools
| Tool | What it shows | How to use |
|---|---|---|
| `-Dkotlinx.coroutines.debug` | coroutine id/name in thread names | JVM arg for local/debug runs |
| `CoroutineName` | human-readable job labels | add to important scopes/launches |
| `DebugProbes` | coroutine dumps for JVM/debug | local diagnostics and tests |
| Stack-trace recovery | logical suspend stack | exception analysis |
| Android Studio coroutine debugger | active/suspended coroutines | debug app and inspect jobs |
| Perfetto | thread scheduling, main stalls, long slices | performance ground truth |
| StrictMode | disk/network on main | debug builds |
| LeakCanary | leaked scope owners/listeners | lifecycle leaks |

In a test or a debug build with the `kotlinx-coroutines-debug` module, a dump takes two lines:

```kotlin
DebugProbes.install()        // once, at the start
DebugProbes.dumpCoroutines() // when it hangs: every live coroutine and where it is paused
```

(`DebugProbes` relies on a JVM agent, so use it in local JVM tests. On a device, use Android Studio's coroutine debugger.)

For the warm phone, the dump or debugger shows a coroutine paused in `collect` on the location flow, created from `lifecycleScope.launch` in a Fragment that has been stopped for nine minutes. That is the missing `repeatOnLifecycle` from the Android section.

### 6 · ⚠️ Caveats & gotchas
- Debug mode changes names and sometimes timing; do not benchmark with it.
- A coroutine dump does not show every native wait or SDK callback.
- Perfetto shows threads; map coroutine names/thread names back to jobs.
- Inspect causes and suppressed exceptions, not just top-level stack text.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "No crash means coroutine code is fine." | Leaks and battery drain often never crash. |
| "IO dispatcher prevents ANRs." | Blocking main before/after IO or saturating pools can still cause jank/ANRs. |
| "Hot flows are passive." | Shared upstream can keep running depending on policy. |

### 8 · ✅❌ Pros & cons
| Practice | ✅ Pro | ❌ Cost |
|---|---|---|
| Name coroutines | readable dumps/logs | minor verbosity |
| Lifecycle-gated collection | battery and leak safety | restart semantics |
| Tracing | ground truth | setup and interpretation time |

### 9 · 🎯 When to use / avoid
| Use | Avoid |
|---|---|
| Debug probes locally | heavy instrumentation in release |
| Perfetto for performance claims | debug logs as frame evidence |
| StrictMode in debug builds | ignoring violations because coroutines are involved |

### 10 · 🔍 How to observe it
- Reproduce by rotating, backgrounding, and navigating rapidly.
- Count active collectors and upstream starts.
- Capture a Perfetto trace during the exact gesture.
- Dump coroutines when a test times out.

### 11 · 📚 References
- Coroutine debugging docs: <https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html#debugging-coroutines-and-threads>
- kotlinx.coroutines debug module: <https://github.com/Kotlin/kotlinx.coroutines/tree/master/kotlinx-coroutines-debug>
- Android tracing docs: <https://developer.android.com/topic/performance/tracing>
- Coroutine debugger, step by step (the same tool is in Android Studio): <https://kotlinlang.org/docs/debug-coroutines-with-idea.html>

---

## Exercises

Try each one on paper first. The first two can be run in a plain Kotlin project.

**1. How long does it take, and what is printed?**

```kotlin
fun main() = runBlocking {
    val a = async { delay(300); println("A"); 1 }
    delay(100)
    val b = async { delay(100); println("B"); 2 }
    println(a.await() + b.await())
}
```

**2. Predict the output.** What would change if `supervisorScope` became `coroutineScope`?

```kotlin
supervisorScope {
    val bad = async { delay(10); error("boom") }
    val good = async { delay(50); 7 }
    val first = try { bad.await() } catch (e: IllegalStateException) { -1 }
    println("$first ${good.await()}")
}
```

**3. Review this code.** Find three problems.

```kotlin
class FeedViewModel(private val repo: FeedRepository) : ViewModel() {
    val state = MutableStateFlow(FeedState(items = mutableListOf()))

    fun refresh() = GlobalScope.launch {
        val result = runCatching { repo.load() }
        result.onSuccess { state.value.items.addAll(it) }
    }
}
```

**4. Design.** A user taps "Send message" and immediately leaves the screen. The message must be sent even if Android later kills the app. Which of these owns the work: `viewModelScope`, an injected app scope, or WorkManager? Why not the other two?

**5. Design.** A dashboard combines a `Flow` of prices (ten per second) with a `Flow` of the user's holdings (rarely changes) and does a 40 ms calculation for each result. The screen lags. Suggest a pipeline.

<details>
<summary>Answers</summary>

**1.** It prints `B`, `A`, `3` and takes about 300 ms. A starts at 0 and finishes at 300 ms. B starts at 100 and finishes at 200 ms. Awaiting A first does not delay B, because both are already running.

**2.** It prints `-1 7`. In a supervisor scope the failure of `bad` is stored until `await()`, where it is caught, and `good` continues. With `coroutineScope`, the failure of `bad` cancels the scope and `good` at 10 ms, and the scope then throws "boom". Catching the exception at `await()` does not help, because the scope has already failed.

**3.** `GlobalScope` has no owner, so the request survives the screen; use `viewModelScope`. `runCatching` swallows cancellation and here also hides every error from the user; catch real failures and show them in the state. The list is mutable and changed in place, so `StateFlow` sees no new value and the screen does not update; use `state.update { it.copy(items = it.items + new) }` with an immutable `List`. (A fourth: `state` is publicly writable. Expose it with `asStateFlow()`.)

**4.** WorkManager. It stores the request on disk and runs it again after the process is killed. `viewModelScope` is cancelled as the user leaves. An app scope survives leaving the screen but dies with the process. In practice, save the message in the database as "sending" first, then enqueue the work, so the screen can show its status.

**5.** At ten prices a second with 40 ms each, the calculation takes 400 ms of every second, and on the main thread that ruins scrolling. One good pipeline is `combine(prices, holdings) { p, h -> p to h }.conflate().map { (p, h) -> calculate(p, h) }.flowOn(Dispatchers.Default)`, followed by `stateIn`. The calculation leaves the main thread, and if it falls behind, `conflate` skips to the newest inputs. Add `sample(250.milliseconds)` before it if people cannot read ten updates a second anyway.

</details>

---

## Async history: callbacks, AsyncTask, Loaders, RxJava, coroutines

This section is background. Read it when you meet old code or an interviewer asks why coroutines won.

### 1 · In one line
🟢 **Do this:** use structured coroutines and `Flow` for new Kotlin Android code; know the older models because their failure modes still appear in legacy code.

### 2 · The problem it solves
Android has one UI thread.
That thread handles input, lifecycle callbacks, layout, drawing, and frame scheduling.
If it waits for network, disk, bitmap decode, SQLite, or a blocking binder call, the user sees jank or an ANR.
The platform therefore moved through multiple async models.

| Era | API | What it tried to fix | What broke at scale | Status |
|---|---|---|---|---|
| 2008 | `Thread` + `Handler` | Move blocking work off main and post back | Manual lifecycle, no parent-child relation, callback pyramids | 🔵 Historical |
| 2009-2020 | `AsyncTask` | Small background task with UI callbacks | Context leaks, missed callbacks/crashes after config changes, serial-vs-parallel executor confusion, swallowed exceptions, weak cancellation | 🔴 Deprecated API 30 |
| 2011-2017 | Loaders | Survive Activity/Fragment recreation | Awkward API, Cursor-centric, poor composition | 🔵 Historical |
| 2014-2020 | RxJava | Streams of values with many operators | Large API, forgotten subscriptions leak, several stream types | 🟠 Depends |
| 2018+ | Coroutines + Flow | Sequential syntax, scopes, cancellation, Kotlin compiler support | Requires cancellation and dispatcher discipline | 🟢 Default |

📚 Android's `AsyncTask` docs say it was deprecated in API 30 and call out UI integration leaks, missed callbacks or crashes on configuration changes, inconsistent behavior across platform versions, swallowed exceptions, and little utility over `Executor`: <https://developer.android.com/reference/android/os/AsyncTask>.

### 3 · Why it was designed this way
Coroutines answer four of the five forces from [chapter 00](00-introduction.md#the-five-forces-that-shaped-every-android-api). They keep to the frame deadline by suspending instead of blocking. Scopes match Android's lifecycles. Waiting work costs a small object instead of a thread, which saves memory. And they ship in libraries, so old Android versions get them too.
Google moved guidance away from RxJava not because RxJava is bad, but because coroutines are a better Kotlin-first default: compiler-supported suspension, structured concurrency, AndroidX scopes, clearer cancellation, and simpler repository APIs.

### 4 · 🏗️ How it works internally
`AsyncTask` wrapped a `FutureTask`, an executor, and a `Handler` posting callbacks to main.
Its execution policy changed: serial initially, parallel after Donut, serial by default again after Honeycomb unless `executeOnExecutor(THREAD_POOL_EXECUTOR)` was used.
Cancellation set a flag and optionally interrupted; `doInBackground()` still had to poll `isCancelled()`.
Loaders retained a manager across configuration changes and delivered results to callbacks.
RxJava builds a graph of sources, operators, schedulers, and disposable subscriptions.
Coroutines compile suspend functions into continuation-passing state machines and attach them to a parent `Job`.

### 5 · Example
🔴 **Deprecated / anti-pattern**
```java
class SearchActivity extends Activity {
  private class SearchTask extends AsyncTask<String, Void, List<Result>> {
    protected List<Result> doInBackground(String... query) {
      return api.blockingSearch(query[0]);
    }
    protected void onPostExecute(List<Result> results) {
      render(results); // Activity may already be destroyed after rotation.
    }
  }
}
```

✅ **Canonical**
```kotlin
class SearchRepository(
    private val api: SearchApi,
    private val io: CoroutineDispatcher = Dispatchers.IO,
) {
    suspend fun search(query: String): List<Result> = withContext(io) {
        api.blockingSearch(query)
    }
}

class SearchViewModel(private val repository: SearchRepository) : ViewModel() {
    private val _uiState = MutableStateFlow(SearchUiState())
    val uiState: StateFlow<SearchUiState> = _uiState.asStateFlow()

    private var running: Job? = null

    fun onSearchClicked(query: String) {
        running?.cancel()                              // only the latest search may answer
        running = viewModelScope.launch {
            _uiState.update { it.copy(loading = true) }
            val results = repository.search(query)
            _uiState.update { it.copy(loading = false, results = results) }
        }
    }
}
```
The result survives rotation because the ViewModel does. Error handling is left out to keep the comparison short: catch failures inside the `launch`, as in the [cancellation section](#cancellation-timeouts-and-cleanup), or a failed search crashes the app. For search as you type, use the `mapLatest` pipeline from the [operator section](#flow-operator-field-guide).

### 6 · ⚠️ Caveats & gotchas
- Coroutines do not make blocking code non-blocking; they let you move it and suspend around it.
- A coroutine launched in the wrong scope leaks like an Rx subscription that is never disposed.
- `Dispatchers.IO` is not infinite; unbounded blocking can still starve shared resources.
- RxJava remains common in mature codebases and SDKs; bridge at boundaries instead of rewriting blindly.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Coroutines replaced threads." | Coroutines schedule onto threads; dispatchers and pools still matter. |
| "RxJava is obsolete everywhere." | Stable Rx systems can remain valid; coroutines are the default for new Kotlin Android code. |
| "`suspend` means background." | `suspend` means may suspend; dispatcher choice is separate. |

### 8 · ✅❌ Pros & cons
| Option | ✅ Pros | ❌ Cons |
|---|---|---|
| Coroutines + Flow | Kotlin-native, structured, lightweight, AndroidX integration | Cooperative cancellation, hot-flow traps, test dispatcher injection needed |
| RxJava | Mature, huge operator set, Java-friendly, explicit stream types | Disposal leaks, steep learning curve, verbose with suspend APIs |
| Threads/Executors | Universal, precise control | Manual lifecycle, cancellation, backpressure, errors, and main handoff |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Coroutines for one-shot async and lifecycle-bound work | `GlobalScope` in app code | `viewModelScope`, `lifecycleScope`, `CoroutineWorker`, injected app scope |
| Flow for streams of values | Flow for a single callback result | `suspendCancellableCoroutine` |
| Rx interop at SDK boundaries | Duplicated Rx/coroutine ownership | Bridge once in repository |

### 10 · 🔍 How to observe it
- Trace every `launch` to the scope that cancels it.
- Enable coroutine debug names with `-Dkotlinx.coroutines.debug` in JVM/local runs.
- Use Android Studio's coroutine debugger and Perfetto for jobs, threads, and frame stalls.

### 11 · 📚 References
- Android coroutines: <https://developer.android.com/kotlin/coroutines>
- Lifecycle-aware coroutines: <https://developer.android.com/topic/libraries/architecture/coroutines>
- Kotlin coroutines overview: <https://kotlinlang.org/docs/coroutines-overview.html>
- AsyncTask reference: <https://developer.android.com/reference/android/os/AsyncTask>

---

## Precise definitions

Short, exact wording for review comments and interviews. Every term was introduced earlier in the chapter.

**Suspending.** A function pauses, stores its progress in a `Continuation`, and releases the thread. If the answer is ready it does not pause at all. *Trap:* `suspend` does not mean "in the background"; a suspend function whose body blocks will block its thread.

**Blocking.** The thread waits and can do nothing else. *Trap:* the cost depends on the thread. Blocking Main freezes the screen, blocking Default takes a CPU worker out of use, and blocking IO still uses one of a limited number of places.

**Cold flow.** The producer starts separately for each collector. *Trap:* two collectors make two network calls unless you share with `shareIn` or `stateIn`.

**Hot flow.** The source exists independently of any one collector. *Trap:* something must own its lifetime, or it runs for ever.

**Structured concurrency.** Child work belongs to a scope. The scope waits for its children, and cancellation and failure travel along the parent–child links. *Trap:* passing a fresh `Job()` cuts the link.

**Backpressure.** The way a slow consumer limits a fast producer. In Flow, `emit` suspends. *Trap:* `buffer`, `conflate` and `collectLatest` do not remove the problem; they trade waiting for memory, for lost values, or for cancelled work.

**Conflation.** A slow consumer skips to the newest value. *Trap:* right for progress and state, wrong for payments or audit logs.

**Rendezvous.** A channel with no storage: the sender waits until a receiver takes the item.

**Cooperative cancellation.** Cancelling is a request, noticed at cancellable suspension points or explicit checks such as `ensureActive()`. *Trap:* not every suspension point checks. A coroutine paused in plain `suspendCoroutine` does not respond.

**Dispatcher.** The part of the context that decides where a coroutine's steps run. *Trap:* it is a policy, not necessarily its own pool; IO and Default share threads.

**Executor.** Java's interface for running a `Runnable`. It becomes a dispatcher through `asCoroutineDispatcher()`, but has no idea of parents or cancellation by itself.

**Thread pool.** A set of threads that take tasks from a queue. Coroutines run *on* pools; they are not threads.

---

## Reference index

### Coroutine choice cheat sheet
| Need | Use | Why |
|---|---|---|
| One async result | `suspend fun` | sequential cancellable result |
| Multiple values | cold `Flow` | lazy stream |
| Current UI state | `StateFlow` | latest value |
| Broadcast signal | `SharedFlow` | all active collectors |
| One-consumer queue | `Channel` | each element consumed once |
| Persistent background | WorkManager / `CoroutineWorker` | survives process death with constraints |
| All-or-nothing parallel | `coroutineScope` + `async` | structured siblings |
| Independent children | `supervisorScope` | failure isolation |

### Red flags in code review
- ❌ `GlobalScope.launch` in app code.
- ❌ `runBlocking` inside Activity, Fragment, ViewModel, Composable, repository, or Worker callback.
- ❌ `launch(SupervisorJob())` inside an existing scope.
- ❌ `withTimeout` inside `launch` with nothing catching `TimeoutCancellationException`.
- ❌ `try/catch (Exception)` without rethrowing `CancellationException`.
- ❌ `flow { withContext { emit(...) } }`.
- ❌ Mutable lists/maps inside `MutableStateFlow` state.
- ❌ Undocumented `MutableSharedFlow` for navigation.
- ❌ `Channel.UNLIMITED` from user/network/input producer.
- ❌ Fragment collecting into view binding from `fragment.lifecycleScope`.
- ❌ Android Compose `collectAsState()` where lifecycle gating is expected.

### Green flags in code review
- ✅ Repository suspend functions are main-safe and inject dispatchers.
- ✅ ViewModels expose immutable `StateFlow<UiState>` and update with immutable copies.
- ✅ UI collection uses `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()`.
- ✅ Parallel child tasks use `coroutineScope` or `supervisorScope` according to failure policy.
- ✅ Callback adapters use `suspendCancellableCoroutine` or `callbackFlow` with cleanup.
- ✅ Flow sharing uses `stateIn/shareIn` with explicit `SharingStarted` policy.
- ✅ Tests use `runTest`, virtual time, and Turbine.
- ✅ Important scopes and launches are named with `CoroutineName` in debug-friendly code paths.

### End-to-end call trace: `viewModelScope.launch { repo.load() }`

You will write this line more than any other in the chapter. Here is what happens at each layer.

```kotlin
viewModelScope.launch { repo.load() }
```

1. **`viewModelScope`** holds a context of `SupervisorJob() + Dispatchers.Main.immediate`. It is created on first use. Internally it is a `CloseableCoroutineScope`, a scope that is also `AutoCloseable`: the ViewModel keeps a list of closeable resources and closes them just *before* it calls `onCleared()`. So a `viewModelScope.launch` inside `onCleared()` never runs. Last work that must finish belongs in an app scope or WorkManager.
2. **`launch`** combines that context with its own arguments, creates a `StandaloneCoroutine`, and attaches its job as a child of the scope's job.
3. **The body starts.** The compiler has turned `{ repo.load() }` into a state machine with one pause. Its continuation is wrapped in a `DispatchedContinuation`. If you are already on the main thread, `Main.immediate` runs the body straight away, before `launch` returns; otherwise it is queued.
4. **`repo.load()` reaches `withContext(Dispatchers.IO)`** and returns `COROUTINE_SUSPENDED`. The body passes that marker up, and the main thread is free. A worker thread runs the blocking part.
5. **The worker finishes.** It resumes the waiting continuation through the *caller's* dispatcher, so the rest is posted to the main thread's message queue.
6. **Back on the main thread**, the state machine re-enters after `repo.load()`. When the body returns, the job waits for any children, becomes *Completed*, and detaches from the scope.

**Key classes**, if you want to set breakpoints: `StandaloneCoroutine`, `DispatchedContinuation`, `DispatchedTask`, `JobSupport`, `LimitedDispatcher`.

### Worked bug: `StateFlow` dropped update

A tester says: "When I pull to refresh on office Wi-Fi, the spinner never appears."

```kotlin
fun reload() {
    viewModelScope.launch {
        _state.update { it.copy(loading = true) }                  // A
        val data = repo.load()
        _state.update { it.copy(loading = false, items = data) }   // B
    }
}
```

**What happens.** On a fast network, B follows A within a few milliseconds. The collector, or the screen that draws at most once per frame, has not looked in between. `StateFlow` keeps only the latest value, so the screen goes from the old list straight to the new one.

**Is it a bug?** Usually not. The final state is right, and a spinner that flashes for one frame looks like a glitch. If design wants visible feedback for every refresh, make that a rule about time and not about delivery:

```kotlin
_state.update { it.copy(loading = true) }
val data = coroutineScope {
    val load = async { repo.load() }
    delay(400)                       // keep the spinner for at least 400 ms
    load.await()
}
_state.update { it.copy(loading = false, items = data) }
```

**What not to do.** Moving `loading` into a `SharedFlow` "so that it is always delivered" swaps this for a worse bug. With `replay = 0` a value emitted while the phone is rotating is lost, and a screen that missed `loading = false` spins for ever. State that must be right belongs in state.

**Checklist when an update seems to go missing:** Is the new value `equals` to the old one? Was an object changed in place? Did a later value replace it? Was anyone collecting at that moment?

### Primary references
- 📚 Android coroutines: <https://developer.android.com/kotlin/coroutines>
- 📚 Lifecycle-aware coroutines and Flow: <https://developer.android.com/topic/libraries/architecture/coroutines>
- 📚 Coroutine testing: <https://developer.android.com/kotlin/coroutines/test>
- 📚 Kotlin coroutines overview: <https://kotlinlang.org/docs/coroutines-overview.html>
- 📚 Kotlin Flow guide: <https://kotlinlang.org/docs/flow.html>
- 📚 Kotlin exception handling: <https://kotlinlang.org/docs/exception-handling.html>
- 📚 Dispatchers.IO API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html>
- 📚 Flow `flowOn` API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/flow-on.html>
- 📚 StateFlow API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/>
- 📚 SharedFlow API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/>
- 📚 SharingStarted.WhileSubscribed API: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-sharing-started/-companion/-while-subscribed.html>
- 📚 AsyncTask API: <https://developer.android.com/reference/android/os/AsyncTask>
- 📚 kotlinx.coroutines GitHub docs: <https://github.com/Kotlin/kotlinx.coroutines/tree/master/docs>

---

## 🧩 Design patterns in play

Coroutines are not a direct implementation of one GoF pattern.
They are a runtime made of several small pattern-shaped pieces.
Use these labels as a learning aid, not as a claim that the library was designed from a pattern catalog.
For the broader pattern vocabulary, cross-read [Creational patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md), [Structural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md), and [Behavioral patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

| Coroutine machinery | Pattern | Honesty | Participants | How components are linked |
|---|---|---|---|---|
| `Continuation` | Continuation-Passing Style / Callback; Command | ✅ / 🟡 | continuation = callback for the rest; `resumeWith` = execute | Compiler passes continuation through every suspend call; resumption re-enters `invokeSuspend`. Command is approximate because it reifies "do the rest". |
| `CoroutineContext` | Chain of Responsibility + Composite | 🟡 / ✅ | `CombinedContext` nodes, `Element` leaves, `Key` requests | Lookup walks elements like a small chain; an `Element` is itself a context, giving Composite leaf/node uniformity. |
| `ContinuationInterceptor` / `DispatchedContinuation` | Decorator | ✅ | wrapped continuation + interceptor wrapper | Dispatcher wraps a continuation, adds scheduling, then forwards to the original continuation. |
| `CoroutineDispatcher` | Strategy | ✅ | dispatcher interface + Main/Default/IO/test implementations | Same coroutine body can use interchangeable execution policies. |
| `Job` parent/child tree | Composite + Observer | ✅ / 🟡 | parent jobs, child jobs, completion handlers | Jobs form a tree; `invokeOnCompletion` registers observer-like one-shot handlers. |
| `Flow` / `FlowCollector` | Observer / Reactive Streams | 🟡 | producer flow + collector | Different from GoF Observer: cold by default, no registration list, pull-driven by collection, backpressure by suspension. |
| Flow operators | Decorator | ✅ | upstream `Flow`, downstream wrapper flow | Each operator returns a new flow whose `collect` wraps upstream/downstream. |
| `flow {}` / `channelFlow {}` | Builder / Template Method | 🟡 | builder lambda + framework collection algorithm | Lambda describes emission recipe; framework controls collection/cancellation. |
| `Channel` | Producer–Consumer / Blocking Queue | ✅ | sender, receiver, buffered cells | Values move through rendezvous or buffered cells; suspension replaces blocking. |
| `CoroutineScope` | not GoF; context holder | 🟡 | scope + `coroutineContext` | Ownership boundary for new coroutines, not a classic pattern. |
| `SharingStarted` | Strategy | ✅ | `Eagerly`, `Lazily`, `WhileSubscribed` | `stateIn`/`shareIn` delegate start/stop policy to an interchangeable strategy. |

```mermaid
flowchart TD
    CoroutineScope["CoroutineScope<br/>+CoroutineContext coroutineContext"]
    CoroutineContext["CoroutineContext<br/>+get(Key) +plus(Context)"]
    Job["Job<br/>+cancel() +invokeOnCompletion()"]
    Continuation["Continuation<br/>+CoroutineContext context<br/>+resumeWith(Result)"]
    ContinuationInterceptor["ContinuationInterceptor<br/>+interceptContinuation()"]
    CoroutineDispatcher["CoroutineDispatcher<br/>+isDispatchNeeded() +dispatch()"]
    DispatchedContinuation["DispatchedContinuation<br/>-Continuation delegate<br/>-CoroutineDispatcher dispatcher<br/>+resumeWith()"]
    Flow["Flow<br/>+collect(FlowCollector)"]
    FlowCollector["FlowCollector<br/>+emit(value)"]

    CoroutineScope --> CoroutineContext
    CoroutineContext --> Job
    CoroutineContext --> ContinuationInterceptor
    CoroutineDispatcher -. "extends" .-> ContinuationInterceptor
    CoroutineDispatcher --> DispatchedContinuation
    DispatchedContinuation --> Continuation
    Job -- "parent/child" --> Job
    Flow -- "emits to" --> FlowCollector
    Continuation --> CoroutineContext
```

🧠 **Structural insight:** the coroutine body is resumed through a decorated continuation; the decorator uses a dispatcher strategy; the job tree owns lifetime; flows are decorator chains around a one-method producer/collector pair.

---

## 🎤 Senior-level questions

Answer aloud before opening each one.

<details>
<summary><b>1.</b> Why was structured concurrency invented?</summary>

To tie the lifetime of concurrent work to a block of code. Children cannot outlive their parent, the parent waits for them, and failure and cancellation travel along known links. That prevents leaked work, callbacks into dead screens, and half-finished state after one of several tasks fails.

</details>

<details>
<summary><b>2.</b> Why does <code>runCatching</code> swallow cancellation and how do you fix it?</summary>

`runCatching` catches exceptions into `Result`, and `CancellationException` is an exception. Fix by catching `CancellationException` first and rethrowing, then handling real failures.

</details>

<details>
<summary><b>3.</b> Why does <code>withContext</code> inside <code>flow {}</code> throw when emitting?</summary>

`flow {}` uses `SafeCollector` to enforce context preservation. Emitting from a different context would violate single-context sequential collection. Use `flowOn` for upstream work.

</details>

<details>
<summary><b>4.</b> Why did <code>StateFlow</code> drop my update?</summary>

`StateFlow` conflates by `Any.equals`. Equal new values are suppressed, and in-place mutation can make changes invisible. Use immutable copies or a version/event id.

</details>

<details>
<summary><b>5.</b> Do <code>Dispatchers.IO</code> and <code>Default</code> share a pool?</summary>

Yes. IO is an elastic blocking view over the same scheduler resources. Heavy unbounded IO can affect Default latency; use `limitedParallelism`, batching, or an isolated executor.

</details>

<details>
<summary><b>6.</b> Why is <code>WhileSubscribed(5_000)</code> recommended?</summary>

It keeps sharing alive through short collector gaps during configuration change, avoiding upstream restart, then stops work when UI is really gone. It is a grace period, not correctness.

</details>

<details>
<summary><b>7.</b> <code>combine</code> vs <code>zip</code>?</summary>

`combine` emits latest values after all sources emit once and then whenever any source changes. `zip` pairs nth values. Use `combine` for UI state; `zip` for aligned finite streams.

</details>

<details>
<summary><b>8.</b> <code>flatMapLatest</code> vs <code>flatMapMerge</code>?</summary>

`flatMapLatest` cancels the previous inner flow on new input. `flatMapMerge` collects multiple inner flows concurrently and interleaves results.

</details>

<details>
<summary><b>9.</b> Where is <code>CoroutineExceptionHandler</code> honoured?</summary>

On uncaught root `launch` failures or supervised children that are effectively roots. It is ignored for normal children delegating to parents and for `async` failures stored for `await`.

</details>

<details>
<summary><b>10.</b> What happens to a coroutine on process death?</summary>

The process is killed; memory disappears; jobs do not run `finally`; in-memory flows/events vanish. Durable work needs WorkManager/persistence; UI restoration needs saved state/storage.

</details>

<details>
<summary><b>11.</b> My Flow collector keeps running in the background and drains battery. How do you diagnose?</summary>

Find the scope and collection API. Hot flow collection in `lifecycleScope.launch` without `repeatOnLifecycle` can keep running while stopped. Count collectors/upstream starts and lifecycle-gate it.

</details>

<details>
<summary><b>12.</b> My <code>async</code> exception vanished. What happened?</summary>

A root `async` stores failure in `Deferred`; it is rethrown only when awaited. If nobody awaits, it appears silent. Child `async` in a normal scope still cancels its parent.

</details>

<details>
<summary><b>13.</b> Why is <code>try { launch { ... } } catch</code> wrong?</summary>

`launch` returns immediately with a `Job`; the body runs later. Put `try/catch` inside the launched body or use `async/await` and catch at `await`.

</details>

<details>
<summary><b>14.</b> How would you debug dispatcher starvation?</summary>

Capture Perfetto, log coroutine/thread names, inspect blocking calls on Default/IO, bound fan-out with `limitedParallelism`, and isolate third-party blocking SDKs if needed.

</details>

<details>
<summary><b>15.</b> When should an event become state?</summary>

When it must survive process death, rotation, or collector absence, or when duplicate/lost delivery is unacceptable. In-memory `SharedFlow`/`Channel` events are session-scoped semantics.

</details>

---

## ✅ Best practices checklist

- [ ] **Hard rule:** Make repository `suspend` APIs main-safe; move blocking work inside the implementation with an injected dispatcher.
- [ ] **Hard rule:** Use `viewModelScope`, `lifecycleScope`, `rememberCoroutineScope`, `LaunchedEffect`, or `CoroutineWorker` instead of `GlobalScope` in app code.
- [ ] **Hard rule:** Rethrow `CancellationException` before catching `Exception` or wrapping work in `runCatching`.
- [ ] **Hard rule:** Use `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()` for UI Flow collection on Android.
- [ ] **Hard rule:** Use `suspendCancellableCoroutine` for one-shot callback adapters and wire `invokeOnCancellation` cleanup.
- [ ] **Hard rule:** Use `callbackFlow` plus `awaitClose` for listener streams; unregister every listener in `awaitClose`.
- [ ] **Hard rule:** Do not call `runBlocking` from Android app callbacks, composables, ViewModels, repositories, or Workers.
- [ ] **Hard rule:** Inside `launch`, prefer `withTimeoutOrNull`; an uncaught `withTimeout` ends the coroutine silently.
- [ ] **Hard rule:** Do not emit from a different context inside `flow {}`; use `flowOn` for upstream dispatcher changes.
- [ ] **Hard rule:** Keep `StateFlow` state immutable; update with `copy`/`update` instead of mutating nested lists or maps in place.
- [ ] **Hard rule:** Bound channel and Flow buffering deliberately; avoid `Channel.UNLIMITED` for user, network, or sensor producers.
- [ ] **Hard rule:** Put `try/catch` inside a `launch` body when handling its failure; do not expect `try { launch { ... } }` to catch asynchronous exceptions.
- [ ] **Judgement call:** Use `coroutineScope` for all-or-nothing sibling work and `supervisorScope` only when child failures are intentionally independent.
- [ ] **Judgement call:** Prefer `SharingStarted.WhileSubscribed(5_000)` for ViewModel UI state derived from cold upstream flows.
- [ ] **Judgement call:** Model navigation/snackbar events as state when durability matters; use `Channel` or `SharedFlow` only with documented delivery semantics.
- [ ] **Judgement call:** Use `Dispatchers.Main.immediate` only when avoiding an extra main-thread post is worth the ordering change.
- [ ] **Judgement call:** Use `Dispatchers.IO.limitedParallelism(n)` or a dedicated executor for noisy blocking subsystems.
- [ ] **Judgement call:** Choose `combine` for live UI state and `zip` only for finite, index-aligned streams.
- [ ] **Judgement call:** Choose `flatMapLatest` for switching user intent, `flatMapMerge` for bounded parallel work, and `flatMapConcat` for ordered work.
- [ ] **Hard rule:** Test coroutine timing with `runTest` virtual time; do not use `Thread.sleep` for debounce, timeout, or retry tests.
- [ ] **Hard rule:** Replace `Dispatchers.Main` in local JVM tests with `Dispatchers.setMain` and reset it after the test.
- [ ] **Judgement call:** Add `CoroutineName` to long-lived scopes and important launches before debugging production-like traces.
- [ ] **Hard rule:** Verify performance claims with Perfetto or profiling, not intuition from coroutine syntax.

---

## Where you are now

You can start slow work without freezing the screen, run tasks side by side, stop them cleanly, choose a thread for the right reason, and deliver live data to a screen that comes and goes. That is enough to work on most Android code.

Come back later for three things: the "Under the hood" boxes when a stack trace or a race makes you curious, [Channels and locks](#backpressure-channels-select-mutex-and-semaphore) when you first share state between coroutines, and the [senior questions](#-senior-level-questions) before an interview. [Chapter 13](13-concurrency-and-background-work.md) continues with threads, services and WorkManager.

**Next on the [README's route](README.md): [chapter 06](06-app-components-manifest-resources.md)** and then [07](07-lifecycle-viewmodel-navigation.md), about the screen that your coroutines work for: what an Activity is, and how long it lives. After them, chapter 04 lets a `StateFlow` meet Compose and answers the question this chapter left open: when the state changes, how does the right piece of the UI change with it? The link below follows the file numbers.

**Previous:** [02 · Kotlin Standard Library & Everyday APIs ←](02-kotlin-stdlib-and-apis.md) · **Index:** [README](README.md) · **Next:** [04 · Jetpack Compose Internals & State →](04-compose-internals-and-state.md)
