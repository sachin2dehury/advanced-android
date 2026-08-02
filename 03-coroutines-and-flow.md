# 03 · Coroutines & Flow

> Coroutines are Android's modern answer to the oldest mobile problem: doing work without freezing the only thread that can draw the UI, leaking work across lifecycles, or losing correctness when cancellation and process death arrive at the worst possible time.

**In this chapter:**
[Async history](#async-history-callbacks-asynctask-loaders-rxjava-coroutines) · [Suspend internals](#suspend-functions-continuations-and-the-generated-state-machine) · [Context & Job](#coroutinecontext-and-job) · [Structured concurrency](#structured-concurrency) · [Cancellation](#cancellation-timeouts-and-cleanup) · [Dispatchers](#dispatchers-threading-and-main-safety) · [Android integration](#android-integration) · [Callback interop](#callback-interop) · [Flow](#flow-fundamentals) · [Operators](#flow-operator-field-guide) · [State & events](#stateflow-sharedflow-livedata-and-events) · [Testing](#testing-coroutines-and-flow) · [Failures](#failure-modes-and-debugging) · [Reference index](#reference-index)

---

## Precise definitions

| Term | Precise definition | Senior-level trap |
|---|---|---|
| **Suspending** | The coroutine saves its continuation and returns the underlying thread to the dispatcher until it is resumed. | `suspend` does not imply background work. A suspend function can block if its body blocks. |
| **Blocking** | The current OS thread waits and cannot run other work. | Blocking Main causes jank/ANR; blocking Default steals CPU workers; blocking IO still consumes pool capacity. |
| **Cold Flow** | A `Flow` whose upstream block starts separately for each collector. | Two collectors can run two network calls unless you share with `shareIn`/`stateIn`. |
| **Hot Flow** | A producer/source that exists independently of any one collector. | Lifetime is owned by a scope or object, so it can leak/burn battery when scoped wrongly. |
| **Structured concurrency** | Child work is attached to a parent scope; parent waits for children; cancellation/errors propagate by defined rules. | Creating a fresh `Job()` often breaks structure rather than improving it. |
| **Backpressure** | A producer/consumer speed mismatch. Flow's default answer is **suspension** of `emit`, not a strategy enum. | `buffer`, `conflate`, and `collectLatest` are explicit semantic changes. |
| **Conflation** | Keeping only the latest value while older intermediate values are skipped. | Correct for progress/state; wrong for audit logs, payments, or every-event streams. |
| **Rendezvous** | A zero-capacity channel hand-off where send and receive meet. | Sender suspends until a receiver is ready. |
| **Cooperative cancellation** | Cancellation is observed at suspension points or explicit checks such as `ensureActive`. | Tight CPU loops ignore cancellation until they check. |
| **Dispatcher** | Coroutine execution policy that intercepts continuations and decides where they resume. | It is not necessarily a dedicated thread pool. |
| **Executor** | Java abstraction that accepts `Runnable`s. | Can back a dispatcher via `asCoroutineDispatcher`, but lacks coroutine job semantics. |
| **Thread pool** | A set of OS threads executing queued work. | Coroutines are scheduled onto pools; they are not themselves threads. |

---
## Async history: callbacks, AsyncTask, Loaders, RxJava, coroutines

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
| 2014-2020 | RxJava | Composable async streams, schedulers, backpressure | Large API, disposal leaks, type explosion, not Kotlin-native | 🟠 Depends |
| 2018+ | Coroutines + Flow | Sequential syntax, scopes, cancellation, Kotlin compiler support | Requires cancellation and dispatcher discipline | 🟢 Default |

📚 Android's `AsyncTask` docs say it was deprecated in API 30 and call out UI integration leaks, missed callbacks or crashes on configuration changes, inconsistent behavior across platform versions, swallowed exceptions, and little utility over `Executor`: <https://developer.android.com/reference/android/os/AsyncTask>.

### 3 · Why it was designed this way
Coroutines align with the five forces from chapter 00.
They protect the **frame deadline** by suspending instead of blocking.
They address **process lifecycle** with owned scopes and cancellation.
They reduce **memory pressure** by representing suspended work as objects, not parked OS thread stacks.
They fit **fragmentation** because Kotlin and AndroidX can evolve without platform releases.
Google moved guidance away from RxJava not because RxJava is bad, but because coroutines are a better Kotlin-first default: compiler-supported suspension, structured concurrency, AndroidX scopes, clearer cancellation, and simpler repository APIs.

### 4 · How it works internally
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

    fun onQueryChanged(query: String) = viewModelScope.launch {
        _uiState.update { it.copy(loading = true) }
        val results = repository.search(query)
        _uiState.update { it.copy(loading = false, results = results) }
    }
}
```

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

## Suspend functions, Continuations, and the generated state machine

### 1 · In one line
A **suspend function** compiles to a function with a hidden `Continuation` parameter and a generated state machine that returns either a value or the `COROUTINE_SUSPENDED` sentinel.

### 2 · The problem it solves
Callbacks preserve threads but destroy local reasoning.
Threads preserve local reasoning but block and allocate OS stacks.
Suspension preserves sequential source code while storing the rest of the computation as data.

### 3 · Why it was designed this way
Kotlin chose a compiler transform rather than special Android runtime threads.
That works on JVM, Android, JS, Native, and old platform versions.
The trade-off is that generated bytecode is less obvious, and debugging needs logical stack recovery.

### 4 · 🏗️ How it works internally
Source:
```kotlin
suspend fun loadProfile(id: UserId): Profile {
    val user = api.fetchUser(id)
    val posts = api.fetchPosts(user.id)
    return Profile(user, posts)
}
```

Conceptual decompiled shape 🟡:
```kotlin
fun loadProfile(id: UserId, completion: Continuation<Profile>): Any? {
    val cont = if (completion is LoadProfileContinuation) completion
               else LoadProfileContinuation(completion)
    when (cont.label) {
        0 -> {
            cont.label = 1
            val r = api.fetchUser(id, cont)
            if (r === COROUTINE_SUSPENDED) return COROUTINE_SUSPENDED
        }
        1 -> {
            val user = cont.result as User
            cont.user = user
            cont.label = 2
            val r = api.fetchPosts(user.id, cont)
            if (r === COROUTINE_SUSPENDED) return COROUTINE_SUSPENDED
        }
        2 -> return Profile(cont.user, cont.result as List<Post>)
        else -> error("resume before invoke")
    }
}

private class LoadProfileContinuation(
    val downstream: Continuation<Profile>
) : ContinuationImpl(downstream) {
    var label = 0
    var result: Any? = null
    lateinit var user: User
    override fun invokeSuspend(result: Any?): Any? {
        this.result = result
        return loadProfile(/* spilled id */, this)
    }
}
```

| Mechanic | Meaning |
|---|---|
| Hidden `Continuation<T>` | The caller passes how to resume with result or exception. |
| `label` | Program counter for the generated state machine. |
| Spilled locals | Locals needed after suspension become fields on continuation. |
| `COROUTINE_SUSPENDED` | Sentinel saying control returned; result will arrive later. |
| `DispatchedContinuation` | Wrapper that resumes through the dispatcher when needed. |
| Lightweight creation | Mostly object/context setup, not an OS thread stack. |

### 4.1 · Deep trace: one suspend function from call to resume

A suspend function is invoked like `Object loadProfile(UserId, Continuation<? super Profile>)`, not like a normal JVM method returning `Profile`.
The return type is `Any?` because the call can return either the final value or the sentinel from `getCOROUTINE_SUSPENDED()`.

```kotlin
suspend fun loadProfile(id: UserId): Profile {
    val cached = cache[id]
    if (cached != null) return cached
    val user = api.fetchUser(id)        // suspension point 1
    val posts = api.fetchPosts(user.id) // suspension point 2
    return Profile(user, posts)
}
```

Conceptual JVM shape:

```kotlin
fun loadProfile(id: UserId, completion: Continuation<Profile>): Any? {
    val continuation = if (completion is LoadProfileContinuation) completion
        else LoadProfileContinuation(completion)
    var result = continuation.result
    val suspended = getCOROUTINE_SUSPENDED()

    when (continuation.label) {
        0 -> {
            throwOnFailure(result)
            val cached = cache[id]
            if (cached != null) return cached
            continuation.L$0 = id      // object local spill
            continuation.I$0 = 0       // primitive local spill example
            continuation.label = 1
            result = api.fetchUser(id, continuation)
            if (result === suspended) return suspended
        }
        1 -> {
            throwOnFailure(result)
            val user = result as User
            continuation.L$0 = user
            continuation.label = 2
            result = api.fetchPosts(user.id, continuation)
            if (result === suspended) return suspended
        }
        2 -> {
            throwOnFailure(result)
            val user = continuation.L$0 as User
            return Profile(user, result as List<Post>)
        }
        else -> error("call to resume before invoke")
    }
    val user = result as User // synchronous fast path
    continuation.L$0 = user
    continuation.label = 2
    result = api.fetchPosts(user.id, continuation)
    if (result === suspended) return suspended
    return Profile(user, result as List<Post>)
}
```

Generated continuation shape:

```kotlin
private class LoadProfileContinuation(completion: Continuation<Profile>) : ContinuationImpl(completion) {
    var result: Any? = null
    var label: Int = 0
    var L$0: Any? = null
    var I$0: Int = 0

    override fun invokeSuspend(result: Any?): Any? {
        this.result = result
        this.label = this.label or RESUME_FLAG
        return loadProfile(id = /* spilled/synthetic */, completion = this)
    }
}
```

```text
Continuation<T>
  ↑
BaseContinuationImpl
  ↑
ContinuationImpl        // context + intercepted continuation cache
  ↑
generated LoadProfileContinuation
```

`BaseContinuationImpl.resumeWith` performs a trampoline loop:

```kotlin
final override fun resumeWith(result: Result<Any?>) {
    var current = this
    var outcome = result
    while (true) {
        val completion = current.completion
        val next = try {
            val r = current.invokeSuspend(outcome.getOrThrow())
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

The trampoline exists to avoid unbounded stack growth when many suspend frames resume synchronously.
Without it, a fast cache path through twenty suspend functions could recursively call `resumeWith` twenty times.
With the trampoline, Kotlin iteratively walks continuation frames.
The **same continuation object** is reused across all suspension points inside one function; only its `label`, `result`, and spilled local fields change.

The primitive underneath is `suspendCoroutineUninterceptedOrReturn`.
It gives a block the raw, unintercepted continuation and requires the block to either return a value immediately or return `COROUTINE_SUSPENDED` and resume later.
`suspendCoroutine`, `suspendCancellableCoroutine`, `withContext`, and dispatcher machinery add interception, cancellation, and scheduling on top.

### 4.2 · Deep trace: `intercepted()` and `DispatchedContinuation`

The compiler continuation says **what to do next**.
A `ContinuationInterceptor` decides **where it resumes**.
`ContinuationImpl.intercepted()` asks `context[ContinuationInterceptor]` for a wrapper and caches it.
For dispatchers that wrapper is a `DispatchedContinuation`.

```text
LoadProfileContinuation
  -- intercepted() --> DispatchedContinuation(dispatcher, LoadProfileContinuation)
```

Conceptual resume path:

```kotlin
override fun resumeWith(result: Result<T>) {
    val state = result.toState()
    if (dispatcher.isDispatchNeeded(context)) {
        this.state = state
        dispatcher.dispatch(context, this) // enqueue Runnable
    } else {
        executeUnconfinedOrInline { continuation.resumeWith(result) }
    }
}
```

End-to-end thread hop from Main to IO and back:

1. A Main coroutine reaches `withContext(Dispatchers.IO)`.
2. `withContext` captures the continuation representing "continue on Main after IO block".
3. IO says dispatch is needed and enqueues a runnable into the coroutine scheduler.
4. A worker thread runs the IO block.
5. Completion resumes the original continuation through `Dispatchers.Main`.
6. Main dispatcher either uses `Handler.post` or, for `Main.immediate` when already on Main, resumes inline.

`Dispatchers.Unconfined` starts in the current call frame and later resumes wherever the suspending function resumes it.
Internally, an unconfined event loop/reuse counter (`executeUnconfined`) prevents recursive unconfined resumes from growing the stack without bound.
That is why `Unconfined` is useful for narrow tests and low-level machinery, but 🔺 rarely correct in app code.

### 5 · Example: seeing it
```kotlin
suspend fun cacheThenNetwork(id: String): User {
    localDao.find(id)?.let { return it }
    val remote = service.fetchUser(id)
    localDao.insert(remote)
    return remote
}
```
Use Android Studio → **Tools ▸ Kotlin ▸ Show Kotlin Bytecode ▸ Decompile**.
Look for `Continuation`, `label`, `L$0`/`L$1`, and `COROUTINE_SUSPENDED`.

### 6 · ⚠️ Caveats & gotchas
- A suspend function can still block if it calls blocking APIs on the current dispatcher.
- Locals captured across suspension live longer; avoid retaining `Activity`/`View` references.
- Stack traces are reconstructed; useful, not identical to synchronous stacks.
- Coroutine creation is cheap, not free: dispatch hops, channels, and operators allocate.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Suspend starts a background thread." | Dispatchers decide threads. |
| "Suspending blocks." | Suspension releases the thread; blocking parks it. |
| "Coroutines cost nothing." | They are lightweight state machines, not zero-cost magic. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Sequential style | Readable async code | Generated code is harder to inspect |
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
A **CoroutineContext** is an indexed immutable set of elements; a **Job** is the element that owns lifecycle, cancellation, parent-child links, and completion handlers.

### 2 · The problem it solves
Async work needs a dispatcher, lifecycle owner, debug name, and exception policy.
Passing those manually through every API would be fragile.

### 3 · Why it was designed this way
Context elements compose by key.
`plus` replaces elements with the same key, making local overrides predictable.
Android needs exactly that: lifecycle owns cancellation, dispatcher owns thread choice, names aid debugging.

### 4 · 🏗️ Internals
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

| Element | Role | Android example |
|---|---|---|
| `Job` | Lifecycle/cancellation | `viewModelScope` cancelled in `onCleared()` |
| `CoroutineDispatcher` | Thread/queue via continuation interception | `Dispatchers.Main.immediate` for UI state |
| `CoroutineName` | Debug label | `CoroutineName("RefreshFeed")` |
| `CoroutineExceptionHandler` | Last-resort uncaught root failure handler | Crash reporting on app scope |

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

`invokeOnCompletion { cause -> ... }` runs after completion for success, cancellation, or failure.
Use it for bridge cleanup/logging, not as a replacement for `try/finally` inside the coroutine.

### 5 · Example
```kotlin
val handler = CoroutineExceptionHandler { context, throwable ->
    val name = context[CoroutineName]?.name ?: "unnamed"
    crashReporter.record("Coroutine $name failed", throwable)
}

val appScope = CoroutineScope(
    SupervisorJob() + Dispatchers.Default + CoroutineName("AppScope") + handler
)
```

### 5.1 · Deep internals: `CoroutineContext` as a persistent data structure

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

Lookup is O(n), and that is fine because `n` is normally 2-5.
A mutable `HashMap` would allocate more, require synchronization/copying, and make context inheritance less predictable.
This is why `CoroutineContext` behaves like a persistent, immutable, indexed set rather than a mutable map.

### 5.2 · Deep internals: `JobSupport`, completion handlers, and parent/child links

Most concrete jobs inherit from internal `JobSupport`.
At its center is an atomic `_state` field.
That field moves through states such as:

| Internal state | Meaning |
|---|---|
| `Empty` | no handlers yet; active or new depending on flag |
| `InactiveNodeList` | lazy/new job with a handler list allocated |
| `NodeList` | active job with completion/cancellation handlers |
| `Finishing` | completing/cancelling while children or handlers still run |
| completed value | normal result |
| completed exception | failed/cancelled result |

Completion handlers are `JobNode`s stored in a lock-free linked list.
`invokeOnCompletion` adds a node to that list.
Child relationships are also nodes: `ChildHandleNode` represents a child attached to a parent; `ChildContinuation` resumes a suspended continuation when a child is cancelled.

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

### 6 · ⚠️ Caveats & gotchas
- `context + Job()` replaces the parent job and can detach work from cancellation.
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
| `SupervisorJob` for long-lived independent children | `launch(SupervisorJob())` as superstition |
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
**Structured concurrency** means child work cannot outlive its parent, parent work waits for children, and failures propagate predictably.

### 2 · The problem it solves
Before structure, screens launched orphan tasks.
A rotated Activity could leave work running with stale references.
One child could fail while siblings kept mutating partial state.

### 3 · Why it was invented
It gives concurrent work lexical lifetime.
Leaving a block means work started by the block is complete or cancelled.
On Android this prevents leaked work, stale UI updates, and battery drain.

### 4 · 🏗️ Rules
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
This replaces the parent job for the outer coroutine and does not supervise inner siblings the way most people expect.
Use:
```kotlin
viewModelScope.launch {
    supervisorScope {
        launch { loadHeader() }
        launch { loadFeed() }
    }
}
```

| Case | What happens | Where to handle |
|---|---|---|
| Root `launch` throws | Uncaught; goes to handler/thread handler | Handler on root or catch inside body |
| Child `launch` throws | Cancels parent; child handler ignored | Catch inside child or supervise |
| Root `async` throws | Stored in `Deferred` until `await()` | `try/catch` around `await()` |
| Child `async` throws | Cancels normal parent immediately | Supervise or catch inside async |
| `awaitAll` | Fails when any awaited deferred fails | Wrap `awaitAll` or each child |
| `try { launch { throw e } }` | Does not catch body failure | Put try/catch inside launch |

### 5 · Example
```kotlin
suspend fun loadCheckout(): Checkout = coroutineScope {
    val cart = async { cartRepository.loadCart() }
    val prices = async { pricingRepository.loadPrices() }
    Checkout(cart.await(), prices.await())
}

suspend fun loadHomeSections(): HomeUiState = supervisorScope {
    val news = async { runCatching { newsRepository.load() } }
    val weather = async { runCatching { weatherRepository.load() } }
    HomeUiState(news.await().getOrDefault(emptyList()), weather.await().getOrNull())
}
```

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
4. `CoroutineStart` decides whether the body is scheduled now, lazily, atomically, or undispatched.
5. If the body throws and no parent handles it, `handleJobException` routes to `CoroutineExceptionHandler`.
6. If no handler exists, `handleCoroutineExceptionImpl` uses platform hooks such as `ServiceLoader` handlers and finally the thread's uncaught exception handler.

End-to-end `async` trace:

1. A `DeferredCoroutine<T>` is created and attached to the parent.
2. The result or exception is stored in the job state.
3. `await()` checks completion; if failed, it rethrows the stored exception to the awaiting coroutine.
4. A **root** `async` can appear to \"vanish\" if nobody awaits it; a **child** `async` still cancels its parent on failure in a normal scope.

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
| root `async(handler)` | Usually no visible effect | exception is captured in `Deferred` and expected at `await` |
| supervised child `launch(handler)` | Yes if it becomes effectively root for failure | supervisor does not consume child failure |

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
Cancellation is cooperative: suspension points check it, CPU loops must check it, and `CancellationException` must not be swallowed.

### 2 · The problem it solves
Android UIs disappear through rotation, navigation, multi-window changes, and process pressure.
Old work must stop or it wastes battery and races new UI state.

### 3 · Why it was designed this way
Killing threads at arbitrary bytecode locations is unsafe.
Cooperative cancellation lets code release resources and preserve invariants.
The price is discipline.

### 4 · 🏗️ Internals
Cancelling a `Job` records a cause and moves toward `Cancelling`.
Children receive cancellation.
Suspending APIs like `delay`, `withContext`, `await`, channel send/receive, and most Flow operators check the job and throw `CancellationException`.
`CancellationException` is normal control flow and ignored by coroutine exception handlers.

| API | What it does | Use |
|---|---|---|
| `isActive` | Boolean job check | Loops that can return quietly |
| `ensureActive()` | Throws if cancelled | CPU loops that should abort |
| `yield()` | Checks cancellation and gives dispatcher a turn | Fairness in long loops |
| `NonCancellable` | Suppresses cancellation in a block | Short suspend cleanup |
| `withTimeout` | Cancels block and throws `TimeoutCancellationException` | Timeout is error |
| `withTimeoutOrNull` | Cancels block and returns null | Timeout is expected absence |

### 5 · Examples
❌ **Tight CPU loop ignores cancellation**
```kotlin
viewModelScope.launch(Dispatchers.Default) {
    while (true) crunchNextChunk()
}
```
✅ **Cooperative loop**
```kotlin
viewModelScope.launch(Dispatchers.Default) {
    while (isActive) {
        crunchNextChunk()
        yield()
    }
}
```

❌ **`runCatching` bug**
```kotlin
suspend fun refresh(): Result<Unit> = runCatching { repository.sync() }
```
✅ **Rethrow cancellation**
```kotlin
suspend fun refresh(): Result<Unit> = try {
    repository.sync(); Result.success(Unit)
} catch (e: CancellationException) {
    throw e
} catch (e: Exception) {
    Result.failure(e)
}
```

✅ **Cleanup**
```kotlin
try {
    uploadLoop(session)
} finally {
    withContext(NonCancellable) {
        withTimeoutOrNull(1_000) { analytics.closeSession(session) }
    }
}
```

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

This handles the race where a callback result and cancellation arrive at nearly the same time.
Only one wins.
If cancellation wins, `invokeOnCancellation` cleanup runs; if resume wins, the result is delivered unless prompt cancellation prevents dispatch from reaching user code.

`CancellationException` is special:

- It is ignored by coroutine exception reporting because cancellation is normal completion.
- Stack-trace recovery may copy/recreate throwable instances; internal support such as `CopyableThrowable` helps preserve useful debug information when available.
- `handleJobException` does not treat plain cancellation as a crash.
- `withTimeout` throws `TimeoutCancellationException`, a `CancellationException` subclass.

`NonCancellable` is a `Job` that is always active.
`withContext(NonCancellable)` temporarily replaces the cancellable job element so suspension inside cleanup is allowed.
It must be short because it delays parent completion and can keep a UI scope alive longer.

### 6 · ⚠️ Caveats & gotchas
- `catch (Exception)` catches `CancellationException`; rethrow it first.
- Keep `NonCancellable` tiny; it delays parent completion.
- `withTimeout` throws a `CancellationException` subclass.
- Cancellation does not interrupt arbitrary blocking I/O unless the API cooperates or `runInterruptible` applies.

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
A **dispatcher** decides where a coroutine resumes; Android suspend APIs should be main-safe, so callers do not need to know the implementation's thread needs.

### 2 · The problem it solves
UI, CPU, disk, network, and callbacks share one codebase.
Dispatchers give structured thread selection without manual `Handler.post` everywhere.

### 3 · Why it was designed this way
Dispatcher is a context element, so the same suspend API can run on Android Main, test schedulers, or custom executors.
Main-safety moves responsibility down: the library that blocks chooses the dispatcher.

### 4 · 🏗️ Internals
A `CoroutineDispatcher` is a `ContinuationInterceptor`.
It wraps continuations and chooses immediate run, looper enqueue, or pool dispatch.
`withContext` merges context, checks cancellation, dispatches if needed, runs the block, then resumes the original continuation.

| Dispatcher | Threading model | Use | Caveat |
|---|---|---|---|
| `Dispatchers.Main` | Android main Looper | UI state, Views, Compose | Never block |
| `Dispatchers.Main.immediate` | Runs now if already on main | Avoid extra posted frame/delay | Changes ordering and stack depth |
| `Dispatchers.Default` | Shared CPU pool around core count | CPU parsing/diffing/crypto | Do not block I/O |
| `Dispatchers.IO` | Elastic view; default parallelism max(64, cores); shares pool with Default | Blocking disk/network/legacy SDK | Not infinite |
| `Dispatchers.Unconfined` | Starts caller thread, resumes where suspension chooses | Narrow tests/low-level code | 🔺 Rarely correct |
| Custom executor | `Executor.asCoroutineDispatcher()` | Subsystem isolation | Close and size carefully |

📚 `Dispatchers.IO` docs specify elasticity, `limitedParallelism`, default parallelism of 64 or cores whichever is larger, and sharing threads with `Default`: <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-dispatchers/-i-o.html>.

### 5 · Examples
```kotlin
class InvoiceRepository(private val dao: InvoiceDao, private val io: CoroutineDispatcher) {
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
`Dispatchers.IO.limitedParallelism(4)` creates a view with its own concurrency gate for a subsystem; it does not create four dedicated threads.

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
That is why `Main.immediate` can avoid one frame of delay in re-entrant UI updates, but can also change ordering compared with always posting.

### 6 · ⚠️ Caveats & gotchas
- CPU work belongs on `Default`; blocking I/O belongs on `IO` or a subsystem dispatcher.
- IO shares resources with Default; unlimited fan-out can still starve work.
- `Main.immediate` avoids a post but changes ordering and stack depth.
- Inject dispatchers for tests.
- `withContext` is cheap, not free; avoid ping-pong.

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

## Android integration

### 1 · In one line
AndroidX scopes and lifecycle-aware collectors bind coroutine lifetime to the owner that displays the result.

### 2 · The problem it solves
A coroutine can outlive an Activity, Fragment view, or composable if launched from the wrong place.
That leaks memory, burns battery, and updates invisible UI.

### 3 · Why it was designed this way
Android has multiple lifetimes: process, application, worker, ViewModel, LifecycleOwner, Fragment view lifecycle, and Compose composition.
Each integration API binds coroutine lifetime to the matching owner.

### 4 · 🏗️ API map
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

🔵 `launchWhenStarted` is older/deprecated guidance. It suspended the coroutine below the lifecycle state; upstream hot producers could remain active. `repeatOnLifecycle` cancels and restarts the block, cancelling upstream collection and saving battery.

### 5 · Example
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
`collectAsState()` is fine for platform-independent Compose or intentional always-on collection; Android app UI should default to `collectAsStateWithLifecycle()`.

### 6 · ⚠️ Caveats & gotchas
- In Fragments with Views, prefer `viewLifecycleOwner.lifecycleScope`, not `fragment.lifecycleScope`.
- `rememberCoroutineScope` is for event callbacks; use `LaunchedEffect` for declarative effects.
- `LaunchedEffect(Unit)` may need `rememberUpdatedState` to avoid stale lambdas.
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
Use `suspendCancellableCoroutine` for one-shot callbacks and `callbackFlow` + `awaitClose` for streams.

### 2 · The problem it solves
Android and SDK APIs still expose listeners, callbacks, futures, Rx types, and blocking calls.
A coroutine app needs safe boundaries that propagate cancellation both ways.

### 3 · Why it was designed this way
Coroutines cannot force every Java API to become suspend-aware.
Interop APIs convert at repository boundaries while preserving lifecycle cancellation.

### 4 · 🏗️ API map
| Adapter | Use for | Cancellation cleanup | Caveat |
|---|---|---|---|
| `suspendCoroutine` | non-cancellable one-shot callback | none | rarely enough on Android |
| `suspendCancellableCoroutine` | one-shot callback/listener | `invokeOnCancellation` | preferred bridge |
| `callbackFlow` | multi-shot listener stream | `awaitClose` | channel capacity matters |
| `future` / `asDeferred` | future interop | adapter-specific | Java boundary |
| Rx adapters | Rx boundary | disposable bridge | migration boundary |
| `runInterruptible` | interruptible blocking calls | thread interrupt | API must honor interrupt |

### 5 · Examples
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

fun SensorManager.lightSensorEvents(sensor: Sensor): Flow<SensorEvent> = callbackFlow {
    val listener = object : SensorEventListener {
        override fun onSensorChanged(event: SensorEvent) { trySend(event).isSuccess }
        override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) = Unit
    }
    registerListener(listener, sensor, SensorManager.SENSOR_DELAY_NORMAL)
    awaitClose { unregisterListener(listener) }
}
```

### 6 · ⚠️ Caveats & gotchas
- For synchronously firing callbacks, initialize state before registration.
- Guard double-resume races in low-level adapters.
- Forgetting `awaitClose` leaks listeners and can be detected by tests/LeakCanary.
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

## Flow fundamentals

### 1 · In one line
A cold `Flow` is a suspendable recipe that runs separately for each collector; hot flows are ongoing shared sources that exist independently of collectors.

### 2 · The problem it solves
Many Android sources emit multiple values: Room queries, DataStore, connectivity, search text, paging, sensors, and UI intents.
A single `suspend` result cannot model updates over time.

### 3 · Why it was designed this way
Flow extends suspending functions to streams while preserving structured cancellation and sequential syntax.
Backpressure is modeled by suspension rather than a separate reactive type hierarchy.

### 4 · 🏗️ Internals
`flow {}` creates a cold builder.
The block runs when collected and emits by calling `emit(value)`.
A normal flow preserves context: emission happens in the collector context unless changed upstream by `flowOn`.
Calling `withContext` inside `flow {}` to emit from another context violates context preservation and throws; use `flowOn`.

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
`flowOn` affects upstream only and may introduce a channel when dispatcher changes; adjacent `flowOn`, `buffer`, `channelFlow`, and `produceIn` can fuse.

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
Flow operators are therefore **Decorators** around upstream flows.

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

### 5.3 · Deep internals: `StateFlowImpl`, `SharedFlowImpl`, `stateIn`, and `shareIn`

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

### 6 · ⚠️ Caveats & gotchas
- Cold flows repeat work per collector.
- Hot flows never complete by default.
- `flowOn` affects only upstream operators.
- `catch` catches upstream exceptions, not downstream exceptions after it.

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
## Flow operator field guide

### 1 · In one line
Flow operators are suspendable transformations; choose by cancellation, buffering, ordering, and sharing semantics — not by name similarity to Rx.

### 2 · The problem it solves
Real streams need transformation, filtering, retry, combining, flattening, pacing, state accumulation, and sharing.

### 3 · Why it was designed this way
Operators stay lazy and cold unless explicitly made hot.
Most preserve sequential order and use suspension for backpressure.
A few introduce concurrency: `buffer`, `flatMapMerge`, `flowOn`, `shareIn`, and `stateIn`.

### 4 · Operator decision table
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
| `debounce` | wait for quiet | search box | drops intermediate |
| `sample` | latest periodically | sensor sampling | may miss final |
| `distinctUntilChanged` | drop equal consecutive | avoid redundant UI | uses equals |
| `buffer` | decouple producer/consumer | slow rendering | memory and reordering implications |
| `conflate` | keep latest | progress percent | drops intermediate |
| `collectLatest` | cancel old body | render latest search | body must be cancellable |
| `flatMapLatest` | switch latest inner | query results | cancels previous inner |
| `flatMapMerge` | merge inners concurrently | parallel details | interleaves order; set concurrency |
| `flatMapConcat` | inner flows sequentially | ordered writes | slow for many |
| `combine` | latest from each | form validation | emits on any source after all emit |
| `zip` | pair nth values | aligned finite streams | waits for pairs; completes with one side |
| `merge` | interleave same-type flows | multiple UI intents | no pairing |
| `scan` | running accumulation | incremental state | copy immutable state |
| `stateIn` | cold to StateFlow | ViewModel UI state | needs scope, started, initial |
| `shareIn` | cold to SharedFlow | shared ticker/events | needs scope/replay |

### 5 · Classic comparisons
#### `combine` vs `zip`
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
| Operator | Ordering | Cancellation | Concurrency | Use |
|---|---|---|---|---|
| `flatMapLatest` | latest only | cancels old inner | one latest | search query / selected account |
| `flatMapMerge` | interleaved | old inners continue | many | parallel independent loads |
| `flatMapConcat` | outer order | no switching | one | queued dependent work |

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

## Backpressure, Channels, select, Mutex, and Semaphore

### 1 · In one line
Flow's default backpressure is suspension; Channels and sync primitives expose lower-level coordination without blocking threads.

### 2 · The problem it solves
Producers and consumers run at different speeds.
Callbacks can fire faster than UI renders.
Multiple coroutines contend for caches, network slots, and mutable state.

### 3 · Why it was designed this way
Flow uses suspension as the default pressure signal: `emit` suspends until downstream is ready unless buffering changes that.
Channels expose the queue when you need direct send/receive or fan-in/fan-out.
`Mutex` and `Semaphore` coordinate coroutines without parking OS threads.

### 4 · 🏗️ Internals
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
| `Semaphore` | suspending permits | API fan-out limit | not fairness magic |

### 5 · Examples
```kotlin
sensorEvents
    .buffer(capacity = 64, onBufferOverflow = BufferOverflow.DROP_OLDEST)
    .sample(250.milliseconds)
    .collect { renderSensorSummary(it) }

private val navigationEvents = Channel<NavigationEvent>(Channel.BUFFERED)
val navigationFlow: Flow<NavigationEvent> = navigationEvents.receiveAsFlow()

private val cacheMutex = Mutex()
suspend fun cachedUser(id: UserId): User = cacheMutex.withLock {
    memoryCache[id] ?: repository.load(id).also { memoryCache[id] = it }
}

private val apiSlots = Semaphore(4)
suspend fun <T> limitedApiCall(block: suspend () -> T): T = apiSlots.withPermit { block() }
```
`Mutex` suspends waiters; `synchronized` blocks a thread and cannot contain suspend calls.

### 5.1 · Deep internals: `BufferedChannel`, rendezvous, and `select`

Modern kotlinx.coroutines channels are conceptually based on a lock-free `BufferedChannel` design.
The exact implementation is heavily optimized, but the senior mental model is:

| Concept | Meaning |
|---|---|
| segment | fixed-size chunk of channel cells so the queue can grow without one giant array |
| send cell | slot containing a value, suspended sender, closed marker, or state transition |
| receive cell | slot where a receiver can rendezvous with a sender or suspend |
| atomic indices | monotonically increasing send/receive positions |
| continuation nodes | suspended senders/receivers resumed when a match appears |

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

### 6 · ⚠️ Caveats & gotchas
- Unbounded channels hide backpressure until memory pressure.
- `Channel` close is lifecycle, not automatic error materialization.
- `Mutex` is not reentrant by default.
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

## StateFlow, SharedFlow, LiveData, and events

### 1 · In one line
Use `StateFlow` for state, `SharedFlow` for broadcast streams, `LiveData` for legacy lifecycle interop, and `Channel` for intentional one-consumer queues.

### 2 · The problem it solves
UI needs current state, events need delivery semantics, repositories may need shared upstream work, and multiple collectors should not accidentally start duplicate pipelines.

### 3 · Why it was designed this way
`StateFlow` optimizes the common case: one latest value, always readable, equality conflated, never complete.
`SharedFlow` generalizes broadcast with replay and buffer settings.
`LiveData` predates coroutines and bakes lifecycle awareness into the observable.
`Channel` models queue/hand-off rather than broadcast state.

### 4 · Decision tables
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
| Emit suspends? | **Never** — `value` setter is not a suspend function; `emit()` completes immediately (equal values are dropped, different values are published synchronously) | Yes if all subscribers are full and `onBufferOverflow = SUSPEND`; `tryEmit` never suspends |
| Buffer | no extra beyond latest | `replay + extraBufferCapacity` |
| Implementation note | lock; O(1) subscriber add; O(N) update | lock; O(1) subscriber add; O(N) emit |

### 5 · Examples and event debate
```kotlin
data class ProfileUiState(val loading: Boolean = false, val name: String = "")
private val _uiState = MutableStateFlow(ProfileUiState())
val uiState = _uiState.asStateFlow()
_uiState.update { it.copy(name = "Ada") }
```
`StateFlow` uses strong equality-based conflation: assigning an equal value drops the update. Mutable holders inside state are a trap; prefer immutable copies.

```kotlin
private val _messages = MutableSharedFlow<SystemMessage>(
    replay = 0,
    extraBufferCapacity = 16,
    onBufferOverflow = BufferOverflow.DROP_OLDEST,
)
val messages = _messages.asSharedFlow()
```
`MutableSharedFlow(replay, extraBufferCapacity, onBufferOverflow)` controls replay and slow-subscriber behavior. In absence of subscribers, only replay is kept and overflow behavior effectively does not run.

`stateIn` and `shareIn` start a sharing coroutine in the provided scope.
That sharing coroutine collects upstream and publishes to a hot state/shared flow.

| Policy | Start | Stop | Use |
|---|---|---|---|
| `Eagerly` | immediately | scope cancel | warm app cache |
| `Lazily` | first subscriber | scope cancel | start on demand, keep alive |
| `WhileSubscribed()` | first subscriber | after last subscriber + timeout | UI state from repositories |

🟢 `WhileSubscribed(5_000)` is the common ViewModel default because it keeps upstream alive for about five seconds after the last UI collector disappears. That usually covers the short unsubscribe/resubscribe gap during configuration changes without restarting expensive upstream work, yet stops real off-screen work after the grace window. `WhileSubscribed(stopTimeoutMillis, replayExpirationMillis)` also controls when replay is reset; by default replay is kept forever.

```kotlin
val uiState: StateFlow<FeedUiState> = repository.feedStream
    .map { FeedUiState.Ready(it) }
    .catch { emit(FeedUiState.Error(it)) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), FeedUiState.Loading)
```

🟠 **One-off events are contested:**
| Position | Argument | Risk |
|---|---|---|
| `Channel(Channel.BUFFERED).receiveAsFlow()` | one consumer, queued event | multiple collectors compete; process death loses event |
| `MutableSharedFlow` | broadcast to active collectors | no replay drops during rotation; replay can repeat |
| events as state | durable, explicit acknowledgement | boilerplate and consumed-state design |
If losing it after process death is unacceptable, it is state or persistent work, not an in-memory event.

### 6 · ⚠️ Caveats & gotchas
- `StateFlow` drops equal updates; use immutable state or a version/id when equal updates matter.
- Default `MutableSharedFlow()` has no replay/buffer; emit suspends until subscribers receive, and `tryEmit` only succeeds with no subscribers where the value is lost.
- Hot flows never complete normally.
- A `Channel` is usually point-to-point; multiple collectors of `receiveAsFlow()` compete.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "StateFlow emits every assignment." | It suppresses equal values. |
| "SharedFlow replaces all LiveData." | State should usually be StateFlow; SharedFlow is broadcast. |
| "5 seconds is magic." | It is a config-change grace period, not correctness. |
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
## Testing coroutines and Flow

### 1 · In one line
Use `kotlinx-coroutines-test`, virtual time, injected dispatchers, and Turbine; see [17 · Testing Strategy](17-testing.md) for the broader testing pyramid.

### 2 · The problem it solves
Real dispatchers, sleeps, timers, debounce, retry backoff, and Main dispatcher dependencies make async tests flaky and slow.

### 3 · Why it was designed this way
Tests need to control scheduler time independently of wall-clock time.
`runTest` creates a test scope and scheduler so delays can be skipped and child coroutines can be awaited before the test completes.

### 4 · 🏗️ Internals and API map
| API | Role | Use | Caveat |
|---|---|---|---|
| `runTest` | creates `TestScope` and virtual-time scheduler | default coroutine test entry | uncaught child failures fail test |
| `TestScope` | scope with test scheduler | inject into ViewModel/app scope | owns scheduler semantics |
| `StandardTestDispatcher` | queued deterministic dispatcher | most unit tests | call `runCurrent`/advance APIs |
| `UnconfinedTestDispatcher` | starts eagerly on current thread | simple eager tests | can hide ordering bugs |
| `advanceTimeBy(ms)` | moves virtual clock | debounce/retry/timeouts | not performance measurement |
| `advanceUntilIdle()` | drains queued work | after launching | infinite work can hang |
| `Dispatchers.setMain` | replace Main in JVM tests | ViewModel/Compose-adjacent tests | reset after test |
| Turbine | Flow assertion library | hot/infinite flow assertions | extra test dependency |

### 5 · Examples
```kotlin
interface AppDispatchers {
    val main: CoroutineDispatcher
    val io: CoroutineDispatcher
    val default: CoroutineDispatcher
}

@Test
fun search_is_debounced() = runTest {
    val dispatcher = StandardTestDispatcher(testScheduler)
    val viewModel = SearchViewModel(fakeRepository, dispatcher)

    viewModel.onQueryChanged("a")
    advanceTimeBy(299)
    assertThat(fakeRepository.requests).isEmpty()

    advanceTimeBy(1)
    advanceUntilIdle()
    assertThat(fakeRepository.requests).containsExactly("a")
}

@Test
fun ui_state_emits_loading_then_data() = runTest {
    viewModel.uiState.test {
        assertThat(awaitItem()).isEqualTo(FeedUiState.Loading)
        viewModel.refresh()
        assertThat(awaitItem()).isEqualTo(FeedUiState.Ready(fakeFeed))
        cancelAndIgnoreRemainingEvents()
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Do not use `Thread.sleep` for coroutine timing tests; use virtual time.
- If production code hardcodes `Dispatchers.IO`, tests cannot fully control it; inject dispatchers.
- `StandardTestDispatcher` does not run new coroutines immediately.
- `UnconfinedTestDispatcher` can hide ordering bugs because it starts eagerly.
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
Most coroutine bugs are lifetime bugs, cancellation bugs, backpressure bugs, or dispatcher bugs; make jobs visible with names, probes, tests, and traces.

### 2 · The problem it solves
Concurrency failures rarely crash at the origin.
They appear as battery drain, duplicate requests, stale UI updates, jank, flaky tests, or memory leaks.

### 3 · Why debugging needs special tools
Coroutine stacks are logical stacks reconstructed from continuations, not one physical blocked thread stack.
Hot flows may keep producing with no visible UI.
Dispatcher pools can be starved by blocking work that looks harmless in code review.

### 4 · Failure-mode table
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

### 5 · Debugging tools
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
- Android Studio coroutine debugger: <https://developer.android.com/studio/debug/kotlin-coroutines>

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

### Deep reference cards
#### Main-safety
- **In one line:** Suspend functions callable from main must move blocking work internally.
- **Problem solved:** Android callers should not memorize repository threading rules.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Continuation
- **In one line:** The hidden callback that receives success or failure.
- **Problem solved:** Suspend is a compiler contract, not a thread primitive.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### State machine label
- **In one line:** The generated program counter after each suspension point.
- **Problem solved:** Debug bytecode by finding label and spilled locals.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### COROUTINE_SUSPENDED
- **In one line:** Sentinel return value, not a real result.
- **Problem solved:** Never model business logic around it.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Job hierarchy
- **In one line:** Parent owns child cancellation and completion.
- **Problem solved:** A wrong Job breaks structure.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### invokeOnCompletion
- **In one line:** Completion callback for success/cancel/failure.
- **Problem solved:** Inspect cause and keep it non-blocking.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### CoroutineExceptionHandler
- **In one line:** Root uncaught failure logging.
- **Problem solved:** It is not child recovery.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### SupervisorJob
- **In one line:** Scope-root child isolation.
- **Problem solved:** Not a magic launch argument.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### coroutineScope
- **In one line:** All-or-nothing child group.
- **Problem solved:** Sibling failure cancels siblings.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### supervisorScope
- **In one line:** Independent child group.
- **Problem solved:** Block exceptions still fail the scope.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### CancellationException
- **In one line:** Normal cancellation signal.
- **Problem solved:** Rethrow before catching Exception.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### NonCancellable
- **In one line:** Short suspend cleanup window.
- **Problem solved:** Never wrap normal work in it.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### withTimeout
- **In one line:** Cancellation-based timeout.
- **Problem solved:** Throws a CancellationException subclass.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Main.immediate
- **In one line:** Immediate main resume when already on main.
- **Problem solved:** Avoids post, changes ordering.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Default dispatcher
- **In one line:** CPU pool.
- **Problem solved:** Do not block I/O on it.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### IO dispatcher
- **In one line:** Elastic blocking dispatcher sharing Default resources.
- **Problem solved:** Bound fan-out with limitedParallelism.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Unconfined dispatcher
- **In one line:** Caller-thread start and arbitrary resume.
- **Problem solved:** Rarely correct in app code.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### runBlocking
- **In one line:** Bridge blocking and suspending worlds.
- **Problem solved:** Valid in tests/main, bug in app callbacks.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### repeatOnLifecycle
- **In one line:** Cancels/restarts collection by lifecycle state.
- **Problem solved:** Needed because launchWhenStarted suspended only.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### collectAsStateWithLifecycle
- **In one line:** Compose Flow collection with lifecycle gating.
- **Problem solved:** Android default over collectAsState.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### suspendCancellableCoroutine
- **In one line:** One-shot cancellable callback bridge.
- **Problem solved:** Wire invokeOnCancellation cleanup.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### callbackFlow
- **In one line:** Multi-shot callback bridge.
- **Problem solved:** awaitClose is mandatory.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### flowOn
- **In one line:** Moves upstream context.
- **Problem solved:** withContext around emit violates context preservation.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### buffer
- **In one line:** Channel between upstream and downstream.
- **Problem solved:** Trades suspension for memory/drops.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### conflate
- **In one line:** Keep latest value only.
- **Problem solved:** Wrong for audit/event streams.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### collectLatest
- **In one line:** Cancel previous collector body.
- **Problem solved:** Body must be cancellation-safe.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### combine
- **In one line:** Latest values after all sources emit.
- **Problem solved:** UI state workhorse.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### zip
- **In one line:** Nth-with-nth pairing.
- **Problem solved:** Not for live independent UI state.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### flatMapLatest
- **In one line:** Switch to latest inner flow.
- **Problem solved:** Search/query selection.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### flatMapMerge
- **In one line:** Concurrent inner flows.
- **Problem solved:** Bound concurrency.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### flatMapConcat
- **In one line:** Sequential inner flows.
- **Problem solved:** Preserves order, can be slow.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### StateFlow equals
- **In one line:** Equal assignments are suppressed.
- **Problem solved:** Immutable state is safest.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### SharedFlow replay
- **In one line:** New collectors get replay cache first.
- **Problem solved:** Replay can repeat events.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### WhileSubscribed 5s
- **In one line:** Grace period for config-change resubscribe.
- **Problem solved:** Not a correctness guarantee.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Channel events
- **In one line:** One-consumer queue semantics.
- **Problem solved:** Multiple collectors compete.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Mutex
- **In one line:** Suspending mutual exclusion.
- **Problem solved:** Not reentrant synchronized.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Semaphore
- **In one line:** Suspending permits.
- **Problem solved:** Good for API fan-out limits.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Turbine
- **In one line:** Flow assertion DSL.
- **Problem solved:** Great for hot/infinite streams.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### DebugProbes
- **In one line:** Coroutine dumps.
- **Problem solved:** Local diagnostics, not release.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

#### Perfetto
- **In one line:** Thread/frame ground truth.
- **Problem solved:** Use for performance claims.
- **Why designed this way:** Android cannot afford orphan work, main-thread blocking, unbounded queues, or hidden lifecycle ownership.
- **Internals:** implemented through continuations, contexts, jobs, dispatch queues, channels, or flow-sharing machinery depending on the API.
- ⚠️ **Gotcha:** the safe default becomes unsafe when scope, buffer, dispatcher, or delivery semantics are ambiguous.
- 🧠 **Misconception:** the API name matters less than lifetime, cancellation, and delivery guarantees.
- ✅ **Pro:** composes with structured concurrency.
- ❌ **Con:** requires edge-case tests for cancellation, ordering, or lifecycle restart.
- 🎯 **Use:** when the documented semantic exactly matches your product invariant.
- 🔍 **Observe:** write a cancellation test and a lifecycle restart test.
- 📚 **Reference:** official Kotlin and Android coroutine docs first.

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

**Previous:** [02 · Kotlin Standard Library & Everyday APIs ←](02-kotlin-stdlib-and-apis.md)

---

## 🧩 Design patterns in play

Coroutines are not a direct implementation of one GoF pattern.
They are a runtime made of several small pattern-shaped pieces.
Use these labels as a learning aid, not as a claim that the library was designed from a pattern catalog.
For the broader pattern vocabulary, cross-read [Creational patterns](../android-design-patterns/03-creational-patterns.md), [Structural patterns](../android-design-patterns/04-structural-patterns.md), and [Behavioral patterns](../android-design-patterns/05-behavioral-patterns.md).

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
classDiagram
    class CoroutineScope { +CoroutineContext coroutineContext }
    class CoroutineContext { +get(Key) +plus(Context) }
    class Job { +cancel() +invokeOnCompletion() }
    class Continuation { +CoroutineContext context +resumeWith(Result) }
    class ContinuationInterceptor { +interceptContinuation() }
    class CoroutineDispatcher { +isDispatchNeeded() +dispatch() }
    class DispatchedContinuation { -Continuation delegate -CoroutineDispatcher dispatcher +resumeWith() }
    class Flow { +collect(FlowCollector) }
    class FlowCollector { +emit(value) }
    CoroutineScope --> CoroutineContext
    CoroutineContext --> Job
    CoroutineContext --> ContinuationInterceptor
    ContinuationInterceptor <|-- CoroutineDispatcher
    CoroutineDispatcher --> DispatchedContinuation
    DispatchedContinuation --> Continuation
    Job --> Job : parent/child
    Flow --> FlowCollector : emits to
    Continuation --> CoroutineContext
```

🧠 **Structural insight:** the coroutine body is resumed through a decorated continuation; the decorator uses a dispatcher strategy; the job tree owns lifetime; flows are decorator chains around a one-method producer/collector pair.

---

## 🎤 Senior-level questions

| Question | Senior answer |
|---|---|
| Why was structured concurrency invented? | To make concurrent work obey lexical ownership: children cannot outlive parents, parents wait for children, and failure/cancellation propagation is deterministic. It prevents leaked work, orphan callbacks, and partial-state races. |
| Why does `runCatching` swallow cancellation and how do you fix it? | `runCatching` catches exceptions into `Result`, and `CancellationException` is an exception. Fix by catching `CancellationException` first and rethrowing, then handling real failures. |
| Why does `withContext` inside `flow {}` throw when emitting? | `flow {}` uses `SafeCollector` to enforce context preservation. Emitting from a different context would violate single-context sequential collection. Use `flowOn` for upstream work. |
| Why did `StateFlow` drop my update? | `StateFlow` conflates by `Any.equals`. Equal new values are suppressed, and in-place mutation can make changes invisible. Use immutable copies or a version/event id. |
| Do `Dispatchers.IO` and `Default` share a pool? | Yes. IO is an elastic blocking view over the same scheduler resources. Heavy unbounded IO can affect Default latency; use `limitedParallelism`, batching, or an isolated executor. |
| Why is `WhileSubscribed(5_000)` recommended? | It keeps sharing alive through short collector gaps during configuration change, avoiding upstream restart, then stops work when UI is really gone. It is a grace period, not correctness. |
| `combine` vs `zip`? | `combine` emits latest values after all sources emit once and then whenever any source changes. `zip` pairs nth values. Use `combine` for UI state; `zip` for aligned finite streams. |
| `flatMapLatest` vs `flatMapMerge`? | `flatMapLatest` cancels the previous inner flow on new input. `flatMapMerge` collects multiple inner flows concurrently and interleaves results. |
| Where is `CoroutineExceptionHandler` honoured? | On uncaught root `launch` failures or supervised children that are effectively roots. It is ignored for normal children delegating to parents and for `async` failures stored for `await`. |
| What happens to a coroutine on process death? | The process is killed; memory disappears; jobs do not run `finally`; in-memory flows/events vanish. Durable work needs WorkManager/persistence; UI restoration needs saved state/storage. |
| My Flow collector keeps running in the background and drains battery. How do you diagnose? | Find the scope and collection API. Hot flow collection in `lifecycleScope.launch` without `repeatOnLifecycle` can keep running while stopped. Count collectors/upstream starts and lifecycle-gate it. |
| My `async` exception vanished. What happened? | A root `async` stores failure in `Deferred`; it is rethrown only when awaited. If nobody awaits, it appears silent. Child `async` in a normal scope still cancels its parent. |
| Why is `try { launch { ... } } catch` wrong? | `launch` returns immediately with a `Job`; the body runs later. Put `try/catch` inside the launched body or use `async/await` and catch at `await`. |
| How would you debug dispatcher starvation? | Capture Perfetto, log coroutine/thread names, inspect blocking calls on Default/IO, bound fan-out with `limitedParallelism`, and isolate third-party blocking SDKs if needed. |
| When should an event become state? | When it must survive process death, rotation, or collector absence, or when duplicate/lost delivery is unacceptable. In-memory `SharedFlow`/`Channel` events are session-scoped semantics. |
## ✅ Best practices checklist

- [ ] **Hard rule:** Make repository `suspend` APIs main-safe; move blocking work inside the implementation with an injected dispatcher.
- [ ] **Hard rule:** Use `viewModelScope`, `lifecycleScope`, `rememberCoroutineScope`, `LaunchedEffect`, or `CoroutineWorker` instead of `GlobalScope` in app code.
- [ ] **Hard rule:** Rethrow `CancellationException` before catching `Exception` or wrapping work in `runCatching`.
- [ ] **Hard rule:** Use `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()` for UI Flow collection on Android.
- [ ] **Hard rule:** Use `suspendCancellableCoroutine` for one-shot callback adapters and wire `invokeOnCancellation` cleanup.
- [ ] **Hard rule:** Use `callbackFlow` plus `awaitClose` for listener streams; unregister every listener in `awaitClose`.
- [ ] **Hard rule:** Do not call `runBlocking` from Android app callbacks, composables, ViewModels, repositories, or Workers.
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
**Next:** [04 · Jetpack Compose Internals & State →](04-compose-internals-and-state.md)


