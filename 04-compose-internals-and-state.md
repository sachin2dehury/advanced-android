# 04 · Jetpack Compose Internals & State

> In Compose you do not change the screen. You change the data, and the functions that describe the screen run again. Nearly every confusing Compose bug comes from not knowing which functions run again, what they remember, and for how long.

You need Kotlin lambdas (chapter 01) and `launch`, `Flow` and `StateFlow` (chapter 03). You do not need the older View system.

1. **Start here:** [a counter that will not count](#-beginner-mental-model--60-second-intuition), and what it teaches.
2. **The core:** [State APIs](#state-apis) · [Composition & recomposition](#composition--recomposition) · [Identity and the SlotTable](#the-slottable) · [Side effects](#side-effects) · [Stability & skipping](#stability--skipping) · [derivedStateOf](#derivedstateof) · [The three phases](#the-three-phases) · [Modifiers](#modifiers) · [CompositionLocal](#compositionlocal) · [Exercises](#exercises)
3. **How it really works, and older apps:** [Compiler plugin](#the-compose-compiler-plugin) · [Snapshot system](#the-snapshot-system) · [View interop](#view-interop) · [What Compose solves](#what-compose-solves)

For looking things up later: [Definitions](#precise-definitions) · [Symptom table and API index](#reference-index) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do parts 1 and 2 and the exercises, skipping the "Under the hood" boxes. That is enough to build and debug real screens. Part 3 explains *why* the rules are what they are, and makes sense once the rules have bitten you.

Checked in December 2026 against Compose 1.13.1 (BOM 2026.12.00). Notes in the text say when something is newer than 1.9.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The bug: a counter that will not count

A **composable** is a function marked `@Composable` that describes a piece of the screen. This one shows a button:

```kotlin
@Composable
fun Counter() {
    var count = 0
    Column {                                  // one thing under the other
        Text("Tapped $count times")
        Button(onClick = { count++ }) { Text("Tap") }
    }
}
```

To try it, create an "Empty Activity" project in Android Studio and call `Counter()` inside `setContent { … }` in `MainActivity`. Android Studio adds the imports; for the later versions you also need `androidx.compose.runtime.getValue` and `setValue`.

Tap it ten times. It still says "Tapped 0 times".

The click handler works; `count` really does become 10. But the text on screen was made when the function ran, and at that moment `count` was 0. Nothing told Compose that the function's answer has changed. An ordinary Kotlin variable cannot tell anyone anything.

### Step 1: a value that can be watched

```kotlin
var count by mutableStateOf(0)
```

`mutableStateOf` makes a small box around the value. Compose notices who *reads* the box, and when someone *writes* a new value it runs the readers again. A value held like this is called **state**. Running a composable again because something it read has changed is called **recomposition**.

(`by` lets you write `count` instead of `count.value`. It is the property delegation from chapter 01.)

Put that line in the function and tap. It *still* says 0. In Android Studio the line is underlined with "Creating a state object during composition without using remember", and the reason is worth working out.

### Step 2: a value that survives running again

Follow the tap. `count` becomes 1, and Compose runs `Counter()` again. The first line of `Counter()` creates a **new** box containing 0. The 1 is thrown away with the old box.

The function needs somewhere to keep the box between runs:

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableStateOf(0) }
    Column {
        Text("Tapped $count times")
        Button(onClick = { count++ }) { Text("Tap") }
    }
}
```

`remember { … }` runs its block the first time and stores the result. On every later run it hands back the stored result. Now it counts.

So there are two separate jobs. `mutableStateOf` makes a change *noticed*. `remember` makes a value *kept*. Most early Compose bugs are one of these two missing.

### Step 3: who runs again?

```kotlin
@Composable
fun Screen() {
    Column {
        Header()
        Counter()
    }
}
```

After a tap, `Counter` runs again, because it read `count`. `Screen` and `Header` did not read it, so they are left alone. When a composable *is* called again but receives the same inputs as last time, Compose may **skip** its body and keep what is already there.

```mermaid
flowchart LR
    T["Tap"] --> W["count: 0 → 1"]
    W --> Q{"Who read count?"}
    Q -- "Counter" --> R["Runs again: Tapped 1 times"]
    Q -- "Header did not" --> N["Untouched"]
```

This has a consequence you must take seriously: *you do not decide how often a composable runs*. It may run once or sixty times a second. So the body should only describe the screen. A network call or an analytics event written directly in the body happens on every run. Such work goes in a click handler, or in an effect such as `LaunchedEffect`, taught in [Side effects](#side-effects).

### Step 4: how does it know which `remember` is which?

You never gave the stored value a name. Compose identifies it by **where the call is**: the `remember` inside this `Counter`, called from this line of `Screen`. Two `Counter()` calls have two separate counts.

That works until the same line runs for different things:

```kotlin
messages.forEach { message ->
    var expanded by remember { mutableStateOf(false) }
    MessageRow(message, expanded, onToggle = { expanded = !expanded })
}
```

Open the third message. Then a new message arrives at the top. The *third row* is still open, but it now shows a different message. Position was the identity, and the positions moved. The fix is to say what the row is *about*:

```kotlin
messages.forEach { message ->
    key(message.id) {
        var expanded by remember { mutableStateOf(false) }
        MessageRow(message, expanded, onToggle = { expanded = !expanded })
    }
}
```

### Step 5: who should own the state?

Suppose a Reset button elsewhere on the screen must set the count to 0. It cannot reach a value hidden inside `Counter`. Move the state up to the nearest composable that contains both, pass the value down, and pass the event up:

```kotlin
@Composable
fun Screen() {
    var count by remember { mutableStateOf(0) }
    Column {
        Counter(count = count, onTap = { count++ })
        TextButton(onClick = { count = 0 }) { Text("Reset") }
    }
}

@Composable
fun Counter(count: Int, onTap: () -> Unit) {
    Column {
        Text("Tapped $count times")
        Button(onClick = onTap) { Text("Tap") }
    }
}
```

This is called **state hoisting**. State flows down and events flow up, so there is always exactly one place where the count can change. `Counter` has also become easier to test and preview, because it shows whatever it is given.

### The whole model

| You saw | Its name | What to read for more |
|---|---|---|
| A box that is watched | state, `mutableStateOf` | [State APIs](#state-apis) |
| The function running again | recomposition | [Composition & recomposition](#composition--recomposition) |
| Values kept by position | `remember`, `key` | [The SlotTable](#the-slottable) |
| Work that must not repeat | effects | [Side effects](#side-effects) |
| A call that was skipped | skipping, stability | [Stability & skipping](#stability--skipping) |
| Moving state up | hoisting | [State APIs](#state-apis) |

---

## State APIs

### 1 · In one line
Choose where to keep a value by asking how long it must live.

### 2 · The problem it solves
You are writing a reply. You rotate the phone, and the text is gone. You used `remember`, which keeps a value while the composable stays on screen. Rotation destroys the screen and builds a new one.

There are five different ends a value may have to survive:

| Event | What is lost | Tool that survives it |
|---|---|---|
| Recomposition | ordinary local variables | `remember` |
| Rotation, dark-mode switch, window resize (a **configuration change**) | everything in the screen | `rememberSaveable`, `retain`, a `ViewModel` |
| Android kills the background app to free memory (**process death**) | everything in memory | `rememberSaveable`, `SavedStateHandle` |
| The user swipes the app away | the saved copy too | a database or a file |
| The user reinstalls, or changes phone | the app's own files, unless restored from a backup | a server |

So the reply needs `rememberSaveable`:

```kotlin
var reply by rememberSaveable { mutableStateOf("") }
```

Choosing wrongly in the other direction is also a bug. A "message sent" banner kept in `rememberSaveable` comes back when the user returns an hour later.

### 3 · Example
```kotlin
// 🔴 Nothing recomposes: `.add()` mutates behind the reference, `.value` is never assigned.
@Composable
fun BrokenTaskList() {
    val tasks = remember { mutableStateOf(mutableListOf<Task>()) }
    Column {
        Button(onClick = { tasks.value.add(Task("Write the RFC")) }) { Text("Add") }
        tasks.value.forEach { TaskRow(it) }
    }
}

// 🟢 Snapshot-aware collection: element operations notify.
@Composable
fun TaskList() {
    val tasks = remember { mutableStateListOf<Task>() }
    Column {
        Button(onClick = { tasks += Task("Write the RFC") }) { Text("Add") }
        tasks.forEach { task -> key(task.id) { TaskRow(task) } }
    }
}

// 🟢 Android can store text and numbers by itself, but not your own class. A Saver translates:
// "save" turns the object into a list of simple values, "restore" builds it again.
// (For a @Serializable class, rememberSerializable does this without a Saver.)
data class DraftReply(val threadId: String, val body: String, val attachmentIds: List<String>)

val DraftReplySaver: Saver<DraftReply, Any> = listSaver(
    save = { listOf(it.threadId, it.body, it.attachmentIds) },
    restore = {
        @Suppress("UNCHECKED_CAST")
        DraftReply(
            threadId = it[0] as String,
            body = it[1] as String,
            attachmentIds = it[2] as List<String>,
        )
    },
)

@Composable
fun ReplyEditor(threadId: String) {
    // Losing this on rotation would be a bug → saveable.
    var draft by rememberSaveable(threadId, stateSaver = DraftReplySaver) {
        mutableStateOf(DraftReply(threadId, "", emptyList()))
    }
    // Losing this on rotation is correct UX → plain remember.
    var showFormattingBar by remember { mutableStateOf(false) }

    ReplyFields(
        draft = draft,
        showFormattingBar = showFormattingBar,
        onDraftChange = { draft = it },
        onToggleFormatting = { showFormattingBar = !showFormattingBar },
    )
}
```

### 4 · Why it was designed this way
Compose makes lifetime a **property of the API you call**, not of a lifecycle callback you
override. That is the whole reason several near-identical-looking functions exist: the decision is
forced at the point of declaration, where the author knows the intent, instead of being buried in
a bundle-writing callback in a different file.

### 5 · 🏗️ How it works internally
"Leaves the composition" below means that the composable is no longer on the screen, for example because an `if` became false. The mechanism column names things explained in later sections; the lifetime column is what you need now.

| API | Lifetime | Mechanism |
|---|---|---|
| `remember { }` | Until the call site leaves the Composition | One `SlotTable` slot |
| `remember(key) { }` | Until the key changes, or the call site leaves | Slot plus stored key; a different key forgets the old value (`onForgotten` runs if it is a `RememberObserver`, see [Side effects](#side-effects)) and runs the block again |
| `retain { }` (Compose 1.10+) | Survives configuration change, not process death | Same object handed to the new screen; nothing is serialised |
| `mutableStateOf(v)` | A value holder — not itself remembered | `SnapshotMutableState` with a `StateRecord` chain and a mutation policy |
| `mutableStateListOf()` / `mutableStateMapOf()` | A holder, like `mutableStateOf` | A `SnapshotStateList` or `SnapshotStateMap`; each `add`, `remove` or `set` is noticed. Both types are stable |
| `rememberSaveable { }` | Survives configuration change **and process death** | Written into the Activity's saved `Bundle` and read back |
| `rememberSerializable { }` | Same as `rememberSaveable` | For types marked `@Serializable`; no `Saver` to write |
| `produceState(initial, keys) { }` | Composition lifetime | `remember` + `LaunchedEffect` fused: returns a `State<T>` fed by a coroutine |
| `rememberUpdatedState(v)` | Composition lifetime | A box refreshed on every run, for effects that must see the newest value (see [Side effects](#side-effects)) |

**`retain` or `ViewModel`?** `retain` keeps an object such as a media player alive through a rotation while leaving it owned by one composable. Never retain an `Activity`, a `View` or anything that holds one, because the old screen would stay in memory. A `ViewModel` is still the usual home for a screen's data and business logic.

**The `List` trap, precisely.** `mutableStateOf(mutableListOf<Task>())` creates exactly one
watched box, and the box holds the list *reference*. Calling `list.add(task)` changes the object
behind that reference and never assigns `.value`, so nothing is noticed and **nothing recomposes**. The list really does contain the new item — the UI simply
never hears about it, which is why this bug reads as "my data is there but the screen is stale".
Three correct forms:

1. `val tasks = remember { mutableStateListOf<Task>() }` — each `add` is itself noticed.
2. `var tasks by mutableStateOf(listOf<Task>())`, then `tasks = tasks + task` — a new list is
   assigned, and it is not equal to the old one.
3. `var tasks by mutableStateOf(persistentListOf<Task>())`, then `tasks = tasks.add(task)` — as
   (2), using a list type from `kotlinx.collections.immutable` whose `add` returns a new list and
   shares most of the old one, so large lists are not copied.

**`rememberSaveable` and `Bundle` limits.** The registry's contents are written into the same
`Bundle` as `onSaveInstanceState`. When your app goes to the background, Android sends that bundle
to a system process (`system_server`) through a buffer of about **1 MB, shared by every call your app has in
progress**. If the bundle is too big, the app crashes with `TransactionTooLargeException`, often
with a stack trace that does not mention the screen responsible. Save ids, scroll positions and draft text; never bitmaps, parsed responses or
lists of domain objects. Non-primitive types need a `Saver`:

| Saver | Use it when |
|---|---|
| `@Parcelize` on the type | The type is yours and is genuinely a small value object |
| `listSaver` | The type maps cleanly onto a positional list of saveable values |
| `mapSaver` | You want named keys so the format can evolve compatibly |
| Custom `Saver<Original, Saveable>` | Save/restore needs logic — e.g. store an id and re-resolve the object |

### 6 · ⚠️ Caveats & gotchas
* `rememberSaveable` cannot store a `Context`, a `View`, a `Flow` or an ordinary class without a
  `Saver`. It checks the value when the composable first appears and throws
  `IllegalArgumentException` at once. A value that is replaced *later* by an unsaveable one fails
  only when Android saves, so test that path.
* `mutableStateListOf` is shallow. Mutating a `var` property of an element notifies nothing;
  elements should be immutable and replaced with `list[i] = list[i].copy(...)`.
* `remember(key)` compares keys with `==`. A rebuilt list with equal contents counts as the same key,
  though comparing a long one takes time. A new object of a class without `equals` never matches, so
  the block runs every time.
* Hoist state to the **lowest common ancestor**: the nearest composable that contains everyone who
  reads or writes it. Higher than that, too much runs again; lower, it cannot be shared. That is
  often a parent composable and not a ViewModel.
* `produceState`'s producer is cancelled when the composition leaves. Never use it for work that
  must complete, such as a purchase or an upload.

### 7 · 🧠 Misconceptions
* **"`mutableStateOf` needs `remember` to be observable."** It does not — it is observable
  immediately. `remember` only stops it being *recreated* each recomposition. State held in a
  ViewModel needs no `remember` at all.
* **"`rememberSaveable` is `remember` that survives rotation."** It also survives *process death*,
  which is exactly why it is `Bundle`-constrained and why a `Saver` is sometimes required.
* **"`by` and `=` create different kinds of state."** Same object; `by` is Kotlin property
  delegation over `State.getValue` / `MutableState.setValue`.
* **"Hoisting means moving everything to the ViewModel."** Hoisting means moving state to the
  lowest common ancestor of its readers. A ViewModel is the right answer only when the state
  outlives the composition or needs a coroutine scope and repositories.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Correctness | Lifetime is declared where the state is declared and is reviewable in the diff | Four similar-looking APIs, and every wrong choice still compiles |
| Memory | Remembered values are released with their subtree | Everything remembered is retained for the subtree's whole life |
| Process death | `rememberSaveable` restores UI state with no callback plumbing | Bound by the ~1 MB Binder transaction budget; oversize throws at save time |
| Granularity | `mutableStateListOf` notices each element operation | A change to one element runs every reader of the list again |
| Testability | Hoisted state makes composables pure functions of their parameters | Over-hoisting turns every screen into a 15-parameter function |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Losing it on rotation is a bug (draft text, selection, expanded row) | `rememberSaveable` | `remember` |
| Losing it on rotation is correct (transient banner, tooltip, one-off animation flag) | `remember` | `rememberSaveable`, which resurrects stale UI |
| Needs a coroutine scope, a repository, or sharing across screens | `ViewModel` + `StateFlow` + `collectAsStateWithLifecycle()` | Composition-scoped state |
| Collection mutated in place and rendered directly | `mutableStateListOf` | `mutableStateOf(mutableListOf())`, which is silently inert |
| Collection owned by a ViewModel and passed down | An immutable list inside the UI state | Handing out a list that any composable could change |
| Long-lived effect that must call the newest callback | `rememberUpdatedState` | Adding the callback to the effect's keys |
| One suspend load feeding one `State` | `produceState(initial, key) { }` | `remember` + `LaunchedEffect` + a separate `mutableStateOf` |

### 10 · 🔍 How to observe it
Prove saved-state behaviour without waiting for a real low-memory kill:

Open the screen, type something, press Home (the command only kills an app in the background), run it, and reopen the app from Recents. The text should still be there.

```bash
adb shell am kill <package>                                  # process death, saved state kept
adb shell settings put global always_finish_activities 1     # activity recreation on every leave
adb shell settings put global always_finish_activities 0     # switch it off again when you finish
```

In instrumentation tests, `StateRestorationTester` (from `androidx.compose.ui:ui-test-junit4`)
simulates restoration in-process and is the right place to assert `rememberSaveable` coverage.
Watch logcat for `TransactionTooLargeException` to catch oversized bundles before users do.

### 11 · 📚 References
- [Save UI state in Compose — `rememberSaveable`, `Saver`/`listSaver`/`mapSaver`, and the explicit `Bundle` size warning](https://developer.android.com/develop/ui/compose/state-saving)
- [Architecting your Compose UI — state hoisting and unidirectional data flow](https://developer.android.com/develop/ui/compose/architecture)
- [State lifespans — `remember`, `retain`, `rememberSaveable` and `rememberSerializable` compared](https://developer.android.com/develop/ui/compose/state-lifespans)
- `androidx.compose.ui.test.junit4.StateRestorationTester` is covered in the Compose testing guide.

---

## Composition & recomposition

### 1 · In one line
Writing state only leaves a note saying "this part is out of date". The work happens later, once, just before the next frame is drawn.

### 2 · The problem it solves
A screen shows upload progress. The upload reports ten times between two frames. If each report ran the composable immediately, nine of the ten runs would produce something nobody sees.

First, three words that are often mixed up:

- The **Composition** is Compose's memory of your UI: which composables are on screen, how they nest, and what each one remembered.
- **Initial composition** is the first run, which creates that memory.
- **Recomposition** is running some of those functions again to bring it up to date.

Compose separates the cheap part from the expensive part:

1. A write to state marks the readers as out of date. This is called **invalidation**, and it costs almost nothing.
2. Compose waits for the next frame.
3. It runs each marked part once, however many times it was marked.

Ten progress reports, one recomposition. The unit that can be marked and run again is a **restart scope** (`RecomposeScope` in the source), and roughly every composable that returns nothing has one.

### 3 · Example
```kotlin
// 🔴 All three rules broken at once.
@Composable
fun BrokenDashboard(repo: MetricsRepository, analytics: Analytics) {
    analytics.log("dashboard_shown")           // not idempotent — fires per recomposition
    var counter = 0                            // reset every recomposition, useless
    val metrics = runBlocking { repo.load() }  // blocks the frame; side effect in composition
    metrics.forEach { counter++; MetricRow(it, position = counter) }  // relies on execution order
}

// 🟢 Each concern moved to the mechanism that owns it.
@Composable
fun Dashboard(viewModel: MetricsViewModel, analytics: Analytics) {
    LaunchedEffect(Unit) { analytics.log("dashboard_shown") }   // once per entry
    val metrics by viewModel.metrics.collectAsStateWithLifecycle()
    LazyColumn {
        itemsIndexed(metrics, key = { _, m -> m.id }) { index, metric ->
            MetricRow(metric, position = index + 1)             // order from the data, not execution
        }
    }
}
```

### 4 · Why it was designed this way
Compose waits for the display's own signal (`withFrameNanos`, a suspend function that resumes when a
new frame is about to be prepared) rather than a timer. So writes that arrive between two
frames are handled together, and nothing runs when no state has changed. When the window is no longer
visible (the lifecycle reaches STOPPED), the frame clock is paused and recomposition waits. The price is a short gap: right after `count++`, reading `count`
gives the new value, but the screen still shows the old one until the next frame.

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
  W["state.value = x"] --> P{"equal to the<br/>old value?"}
  P -- yes --> STOP["no-op"]
  P -- no --> R["store the new value"]
  R --> O["mark every scope that read it<br/>(invalidation)"]
  O --> F["wait for the next frame"]
  F --> D{"scope still<br/>on screen?"}
  D -- no --> DROP["discard"]
  D -- yes --> E["run the scope's body"]
  E --> S{"for each child call:<br/>same inputs?"}
  S -- yes --> K["skip the child"]
  S -- no --> B["run the child too"]
  E --> U["update the UI tree"]
```

* The object that does this waiting and running is the `Recomposer`, a coroutine. Its clock
  (`MonotonicFrameClock`) is driven on Android by `Choreographer`, the system class that announces
  each frame, so composition keeps step with drawing.
* Reading `state.value` registers the scope that is running *at that moment*. Read a value in the
  small composable that shows it, and only that one runs again.
* `Column`, `Row` and `Box` are inline functions, so they have no scope of their own. A read inside
  a `Column { }` belongs to the function around it, which is why the whole `Counter` ran again. A
  `Button`'s content does have its own scope: a value read only there reruns only that content.
* A scope invalidated after it has already left the Composition is dropped, not run. This is why
  a fast navigation away during a state storm is safe.
* Compose keeps the right to **skip, restart, reorder or run composables in parallel**, and to start
  a composition and abandon it. Today they normally run in order on the main thread, but your code
  must not depend on that.

**Therefore the three composable rules are not style advice, they are correctness requirements:**

| Rule | Why the runtime requires it | What breaks if you ignore it |
|---|---|---|
| **Idempotent** | The same body may run many times for one visible frame (invalidated twice, restarted after a discarded composition). | `analytics.log("screen_view")` in a body fires again on every recomposition. |
| **Side-effect free** | A composition may be *discarded* before it is applied — its writes must not have escaped. | Incrementing a counter or sending a network request that cannot be undone. |
| **Order-independent** | Siblings may execute in any order and possibly in parallel; only the *emitted* tree order is guaranteed. | `var index = 0` captured outside a loop and incremented inside items. |

### 6 · ⚠️ Caveats & gotchas
* **Writing state from a composable body** after it has been read marks the running scope as out of
  date again. This is called a *backwards write*, and it can recompose on every frame for ever.
  Write from callbacks or effects, never from the body.
* `collectAsState()` keeps collecting while the composition exists even when the Activity is
  stopped. Use `collectAsStateWithLifecycle()` (from `lifecycle-runtime-compose`) for anything
  backed by a cold upstream.
* An invalidation raised *during* the current composition pass is serviced in the same pass if
  the scope has not yet been visited, and deferred to the next frame if it has — which is why
  "sometimes it takes two frames" is a real, reproducible behaviour.
* A composable that reads state but whose enclosing function returns a value has no restart
  scope of its own, so the invalidation propagates to the caller's scope — a much wider recompose.

### 7 · 🧠 Misconceptions
* **"Recomposition means the screen redraws."** No. Composition, layout and draw are separate
  phases; a recomposition that produces an identical tree causes no draw.
* **"Recomposition re-runs the whole screen."** It restarts the nearest enclosing
  `RecomposeScope` of the code that *read* the changed state, and skips children whose
  parameters compare equal.
* **"Compose recomposes composables in source order."** It restarts invalidated scopes; the
  order in which independent scopes run is not specified.
* **"`Recomposer` uses `Dispatchers.Main`."** It uses whatever the applying dispatcher and
  `MonotonicFrameClock` are — on Android that is the `AndroidUiDispatcher` driven by
  `Choreographer`, which is why composition and animation stay in step.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| CPU | Multiple writes in one frame collapse into one recomposition | The invalidate-then-await indirection costs a frame of latency for state → pixels |
| Correctness | Scopes that left the Composition are dropped, never run stale | Composables must be genuinely idempotent, which is not enforced by the compiler |
| Battery | No frame requested → no composition at all | Anything driving state changes off-frame (a hot Flow) can keep requesting frames |
| Concurrency | State can be written from any thread safely | Ordering guarantees you might want between siblings simply do not exist |
| Debuggability | Invalidations are observable per scope | Stack traces show restart lambdas, not your call chain |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| One-shot work when a screen appears | `LaunchedEffect(key)` | Calling it in the composable body |
| Publishing a value to non-Compose code after a successful composition | `SideEffect { }` | Writing during the body |
| High-frequency state (scroll offset, animation) | Read it in a layout/draw lambda, or wrap in `derivedStateOf` | Reading it directly in composition |
| Reducing recomposition breadth | Push the state read down into the smallest composable that needs it | Hoisting everything to the screen root |
| Deferring an expensive subtree | Pass a lambda (`content: @Composable () -> Unit`) so the read happens in the child's scope | Computing the value in the parent |

### 10 · 🔍 How to observe it
Layout Inspector shows per-node **recomposition and skip counts** live; a counter climbing
while nothing visibly changes is the signature of an unstable parameter or a too-high state
read. For frame-level attribution, record a **Perfetto**/system trace: Compose emits trace
sections such as `Recomposer:recompose` and `AndroidOwner:measureAndLayout`, so you can see whether
a dropped frame was spent in composition or in layout. [Chapter 05](05-compose-ui-performance-and-adaptive.md) uses both.

### 11 · 📚 References
- [Lifecycle of composables — Composition, recomposition, call-site identity](https://developer.android.com/develop/ui/compose/lifecycle)
- [Thinking in Compose — why composables must be idempotent, side-effect-free and order-independent](https://developer.android.com/develop/ui/compose/mental-model)
- AndroidX `Recomposer.kt` and `MonotonicFrameClock.kt` in `compose/runtime` (cs.android.com) for the frame-await loop.

---

## The SlotTable

### 1 · In one line
Compose stores remembered values in the order in which your code asks for them. The store is called the **SlotTable**, and `key()` tells it when order is not identity.

### 2 · The problem it solves
`remember` has to answer one question many times per frame: "what did I store *here* last time?" You gave the value no name, and there is nothing in your data to look it up by. All Compose knows is that you reached this call, after these other calls.

So it treats its memory like a notebook written from top to bottom. On the first run each composable writes its entries in turn. On the next run Compose reads along with a finger on the page: the first `remember` it meets gets the first entry, and so on. Looking a value up costs nothing, because the finger is already there.

That is **positional memoization**: a value is identified by where the call is, not by a name or by your data. You saw what goes wrong when a list changes order. The example shows the fix in an ordinary column and in a lazy list, and the internals section shows exactly which entry each row received.

### 3 · Example
```kotlin
data class Message(val id: String, val author: String, val body: String)

// 🔴 State is bound to loop position. Prepend a message and the wrong row is expanded.
@Composable
fun BrokenThread(messages: List<Message>) {
    Column {
        messages.forEach { message ->
            var expanded by remember { mutableStateOf(false) }
            MessageRow(message, expanded, onToggle = { expanded = !expanded })
        }
    }
}

// 🟢 State is bound to the message identity and travels with it.
@Composable
fun CorrectThread(messages: List<Message>) {
    Column {
        messages.forEach { message ->
            key(message.id) {
                var expanded by remember { mutableStateOf(false) }
                MessageRow(message, expanded, onToggle = { expanded = !expanded })
            }
        }
    }
}

// 🟢 Lazy equivalent — the `key` parameter does the same job plus item reuse.
@Composable
fun LazyThread(messages: List<Message>) {
    LazyColumn {
        items(items = messages, key = { it.id }) { message ->
            var expanded by rememberSaveable(message.id) { mutableStateOf(false) }
            MessageRow(message, expanded, onToggle = { expanded = !expanded })
        }
    }
}
```

### 4 · Why it was designed this way
The obvious alternative is a map from an id to a value. Every lookup would then need an id you must invent, a hash, and an object per entry. Position needs none of that.

Composition is overwhelmingly **sequential**: the runtime walks the same call sites in the same
order almost every frame, and *changes cluster* — an insert happens at one place, not everywhere.
A text editor works the same way: you type at the cursor, and only sometimes move it. Editors use a
**gap buffer**, one flat array with a block of free space kept at the cursor:
keep the free space where the cursor is, so the common case (append/overwrite at the cursor) is
a plain array write with no shifting and no allocation. The rare case (insert elsewhere) pays a
single `System.arraycopy` to move the gap.

### 5 · 🏗️ How it works internally
A run of a composable is recorded as a **group**. Its remembered values are **slots** belonging to that group. `remember { X }` means: go to the next slot of the current group; if it is filled, return it; otherwise run `X` and store the result.

Each group carries a number the compiler made from the position of the call in your source. If the next group on the page has the expected number, Compose assumes it is the same call as last time.

**Walk through an insert into the middle.** Start with rows `A, B, C`, each with
`var expanded by remember { mutableStateOf(false) }`, and the user has expanded **C**:

```text
groups:  [ g(k=call#0) | g(k=call#0) | g(k=call#0) ]      ← same call site, 3 iterations
slots:   [ state=false | state=false | state=true  ]
rows:          A              B              C
```

Now insert `N` at index 1, giving `A, N, B, C`, with no `key()`:

```text
iteration 0 → group 0, key matches → reuse slot → A gets state=false   ✅ (by luck)
iteration 1 → group 1, key matches → reuse slot → N gets B's state     ❌
iteration 2 → group 2, key matches → reuse slot → B gets C's state=true❌ B renders expanded
iteration 3 → no group at this position → allocate new                 ❌ C is collapsed again
```

The numbers all matched because it is the *same line of code*, so Compose had no reason to think
anything had moved. What the user sees: **the third row is still open, but it now shows B, and C has
closed.**

With `key(item.id) { … }` the compiler folds the id into the group key:

```text
iteration 0 → key "A" == stored "A" → reuse                            ✅
iteration 1 → key "N" not found here → move gap to index 1, insert     ✅ fresh state
iteration 2 → key "B" == stored "B" (now shifted right)  → reuse       ✅
iteration 3 → key "C" == stored "C" → reuse, state=true preserved      ✅
```

In lazy lists you give the same information through `items(key = { it.id })`. Leaving it out falls back to the index and brings the bug back.

<details>
<summary><b>Under the hood:</b> arrays, the gap, and what happens on an insert</summary>

Two arrays back the table (names follow `SlotTable.kt` in AndroidX):

| Structure | Contents |
|---|---|
| Groups (`IntArray`) | For each group: its key, flags, how many slots and child groups it has, and its parent. Only integers. |
| Slots (`Array<Any?>`) | The remembered values, state objects and node references, group after group. |
| Gap | A run of free cells at the write position. Writing there uses the gap. Inserting elsewhere first moves the gap with one `arraycopy`. Each array has its own, described by a start and a length (`groupGapStart`/`groupGapLen` and `slotsGapStart`/`slotsGapLen` in the source). |
| Anchors | Handles that keep pointing at a group when the gap moves. Restart scopes and movable content depend on them. |

Two classes work on the table. A **`SlotReader`** walks it during composition; its `currentGroup` is the "finger on the page" from the start of this section. A **`SlotWriter`** changes it and owns the gap. There may be several readers or one writer, never both, and the table throws an error if you try. So Compose does not edit the table while reading it: it notes the changes it needs, builds new content in a separate small table, and applies everything with a writer once composition has succeeded. That is also why an abandoned composition leaves the real table untouched.

Here is the keyed insert of `N` in the slots array (`_` is gap). C is open, so its slot holds `true`:

```text
start            A=false  B=false  C=true   _       _
key N ≠ key B    A=false  _        _        B=false C=true     gap moved to index 1
write N          A=false  N=false  _        B=false C=true     gap shrinks
B, C match       A=false  N=false  _        B=false C=true     C is still true
```

One `arraycopy` moved the entries between the insertion point and the gap. The cost depends on how far the gap travels, once, not on the number of items after it. Appending at the cursor needs no copy at all, apart from the occasional growth of the array.

**A newer implementation is on its way.** Compose 1.12 and 1.13 include an opt-in, experimental `LinkComposer` that stores groups as linked records instead of a gap buffer. As of 1.13.1 the gap buffer is still the default. Everything you rely on (position, `key`, lifetimes) is the same in both. Do not build on the array layout.

</details>

### 6 · ⚠️ Caveats & gotchas
* **Keys must be unique within their parent and stable across recompositions.** Duplicate keys
  in a lazy list throw at runtime; `hashCode()` of a mutable object as a key silently breaks.
* **Keys must be `Bundle`-saveable in lazy layouts**, because they participate in saved state
  for item-level `rememberSaveable`. On Android, a key of any other type throws
  `IllegalArgumentException` as soon as the item is composed. Use a `String`, `Int` or `Long` id.
* `remember` inside a `for` loop *without* `key` is not a bug by itself — it is only a bug when
  the collection can insert, delete or reorder. Append-only lists are safe, which is why this
  bug reliably ships and then appears months later.
* A remembered value stays in memory as long as its composable is on screen. A large bitmap
  remembered at the top of the tree lives as long as the whole screen.
* Moving a composable call into a different `if` branch or lambda changes its group key and
  therefore drops its remembered state, even though the source looks equivalent.

### 7 · 🧠 Misconceptions
* **"`remember` caches by value."** It caches by *position*. Two different data values reaching
  the same call site share one slot; the same value at two call sites gets two slots.
* **"`key()` is a performance optimisation."** It is a **correctness** primitive. Its
  performance effect (avoiding needless re-creation) is secondary.
* **"The SlotTable is the UI tree."** It is not. The UI tree is the `LayoutNode` tree produced
  by the `Applier`; the `SlotTable` is the runtime's memory of the *execution*, and it also
  stores groups for composables that emit no node at all.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Lookup speed | The next entry is where the cursor already is | Fast only when read in order, which is how Compose reads it |
| Allocations | Groups are packed ints; no per-node wrapper objects | Both arrays are over-allocated by the gap and grow by copying |
| Memory | Compact and contiguous, cache-friendly | Retains every remembered value for the subtree's whole lifetime |
| Correctness | Positional identity is deterministic and reproducible | Requires the developer to supply `key()` whenever position ≠ identity |
| Structural edits | Anchors keep effects valid across moves | An insert far from the gap costs an `arraycopy` |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Loop over a collection that can insert/remove/reorder | `key(item.id) { }` or `items(key = { it.id })` | Bare `forEach` with `remember` inside |
| Item identity is genuinely the index (a fixed 7-day week strip) | Index identity is correct; no `key` needed | Adding a fake key that changes every recomposition |
| Item state must survive process death | `rememberSaveable(item.id)` | `remember`, which is lost with the Composition |
| State must outlive the list item entirely (e.g. multi-select across pages) | Hoist into the ViewModel keyed by id | Per-item `remember` |
| Two lazy items legitimately share a key value | Make the key composite (`"${section}-${id}"`) | Duplicate keys, which crash |

### 10 · 🔍 How to observe it
Let each row remember which item it was created for, and compare:

```kotlin
val createdFor = remember { message.id }
if (createdFor != message.id) {
    SideEffect { Log.w("identity", "slot of $createdFor is now showing ${message.id}") }
}
```

With correct keys this never logs. Without them, every row below an insert logs once. (Logging a leave event with `DisposableEffect(Unit)` does *not* reveal this bug, because nothing leaves: the slots are reused in place.)

### 11 · 📚 References
- [Lists and grids — `items(key = )` and lazy item identity](https://developer.android.com/develop/ui/compose/lists)
- [Compose performance best practices — why lazy layout keys change recomposition behaviour](https://developer.android.com/develop/ui/compose/performance/bestpractices)
- AOSP `androidx-main`: `SlotTable.kt` (now in the package `androidx.compose.runtime.composer.gapbuffer`) is the authoritative gap-buffer implementation (cs.android.com).

---

## Side effects

### 1 · In one line
An effect is work attached to a composable being *on screen*. For each one you decide when it starts, what makes it start again, and how it cleans up.

### 2 · The problem it solves
A profile screen should load the user when it opens:

```kotlin
@Composable
fun ProfileScreen(userId: String, api: Api) {
    var user by remember(userId) { mutableStateOf<User?>(null) }   // a new id starts empty
    LaunchedEffect(userId) {
        user = api.loadUser(userId)      // a suspend call
    }
    Text(user?.name ?: "Loading")
}
```

Written directly in the body, the load would start again on every run. `LaunchedEffect(userId)` starts a coroutine when the composable appears, leaves it alone on later runs, and cancels it when the composable disappears. If `userId` changes from "ada" to "grace", it cancels the first load and starts a new one.

The value in the parentheses is a **key**: the thing this work is *about*. Choosing it well is most of the skill. Here are the two classic mistakes in the same screen:

- `LaunchedEffect(Unit)` never starts again, because `Unit` never changes. The screen for Grace stays on "Loading".
- `LaunchedEffect(user)` starts again whenever its own result changes `user`, and loads twice.

Four tools cover nearly everything:

| You want to | Use |
|---|---|
| Run suspend work while this is on screen | `LaunchedEffect(key) { }` |
| Add a listener and remove it later | `DisposableEffect(key) { …; onDispose { } }` |
| Start a coroutine from a click | `val scope = rememberCoroutineScope()`, then `scope.launch { }` |
| Copy a Compose value to an outside object after each run | `SideEffect { }` |
| Do something short once per value, without a coroutine (Compose 1.12+) | `SideEffect(key) { }` |

Loading data in a `ViewModel` is usually better than in the composable, because a rotation restarts the effect but not the ViewModel. The example is small so that you can see the mechanism.

### 3 · Example
```kotlin
// 🔴 Four classic key bugs in one screen.
@Composable
fun BrokenLocationScreen(userId: String, onLocation: (Location) -> Unit, client: LocationClient) {
    LaunchedEffect(Unit) { analytics.trackUser(userId) }                 // 1: never restarts for a new user
    LaunchedEffect(onLocation) { client.stream().collect(onLocation) }   // 2: restarts whenever the
                                                                        //    caller passes a new lambda
    DisposableEffect(Unit) {                                            // 3: keyed to Unit, so a changed
        client.addListener(sharedListener)                              //    client is never unsubscribed
        onDispose { }                                                   // 4: empty onDispose is a real leak
    }
}

// 🟢 Each key is the thing the work is about.
@Composable
fun LocationScreen(userId: String, onLocation: (Location) -> Unit, client: LocationClient) {
    // Restart when the *user* changes — that is the semantic input.
    LaunchedEffect(userId) { analytics.trackUser(userId) }

    // The stream must keep running when the caller passes a new callback, yet call the newest one.
    // rememberUpdatedState is a box that always holds the latest lambda.
    val latestOnLocation by rememberUpdatedState(onLocation)
    LaunchedEffect(client) { client.stream().collect { latestOnLocation(it) } }

    // Registration and unregistration are symmetric and keyed to the thing registered.
    DisposableEffect(client) {
        val listener = LocationListener { latestOnLocation(it) }
        client.addListener(listener)
        onDispose { client.removeListener(listener) }
    }

    // Publishing Compose state outward after each successful composition.
    val listState = rememberLazyListState()
    val scrolling = listState.isScrollInProgress      // read in the body, so a change runs it again
    SideEffect { client.setHighAccuracy(!scrolling) }

    // State as a Flow, for work that is about a stream of changes rather than the UI.
    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex }     // already skips equal values
            .collect { analytics.trackScrollDepth(it) }
    }
}
```

### 4 · Why it was designed this way
Effects are attached to the **Composition lifecycle** (enter → recompose 0..n → leave) rather than
the Activity lifecycle, because that is the lifetime that matches the UI element. A
`LaunchedEffect` inside an `if` branch starts when the branch appears and cancels when it
disappears — something no Activity callback could express. Keys exist because "same effect, new
inputs" and "a different effect entirely" are genuinely different intents, and only the author
knows which applies.

### 5 · 🏗️ How it works internally
An effect is a remembered object that Compose tells when it enters and leaves the Composition
(the interface is `RememberObserver`). It has three callbacks: `onRemembered` when the value is really
part of the UI, `onForgotten` when it leaves, and `onAbandoned` when the composition that created it was
thrown away before it was applied. In the last case the effect never started.

| API | Starts | Restarts | Stops | Executes |
|---|---|---|---|---|
| `LaunchedEffect(keys) { }` | On entering, after the UI tree is updated | When a key changes; the old coroutine is **cancelled first** | On leaving | As a coroutine on the main thread |
| `DisposableEffect(keys) { … onDispose { } }` | On enter | On key change: `onDispose` runs, then the block | On leave: `onDispose` | Synchronously, on the applying thread |
| `SideEffect { }` | After **every** successful composition | With keys (1.12+): only when a key changes | n/a — nothing to clean up | Synchronously, after apply |
| `rememberCoroutineScope()` | Returns a scope bound to the call site | Never — it is remembered | Scope is cancelled when the call site leaves | You call `launch` from an event handler |
| `snapshotFlow { }` | When collected | n/a | With its collector | Turns state reads into a `Flow`; skips values equal to the last |

Two ordering facts that matter in practice: `SideEffect` and the *launch* of `LaunchedEffect`
happen **after** the composition is applied, so they may safely observe the resulting tree; and
`DisposableEffect`'s cleanup on a key change runs **before** the new block, so two live
registrations can never overlap.

### 6 · ⚠️ Caveats & gotchas
* **`LaunchedEffect(Unit)` means "once each time this appears, and never again for new inputs".** If
  the block uses a parameter that can change, the key is almost certainly wrong. It also does not
  mean once per visit: after a rotation the composable appears anew and the effect runs again.
* **`LaunchedEffect(someLambda)`** is the mirror-image bug. Strong skipping's automatic lambda
  memoization hides it in many cases now — which makes it *harder* to spot when a capture really
  does change and the coroutine really is restarting every frame.
* An empty `onDispose { }` is not a no-op, it is an unkept promise. Every `addX`/`registerY`
  inside a `DisposableEffect` needs its inverse.
* `rememberUpdatedState` stops an effect from restarting; it does not make restarting safe. If the work
  really depends on the new value, use a key.
* Call `rememberCoroutineScope()` in the body, keep the result, and use `scope.launch { }` in the click
  handler (the handler itself is not composable). Never call `launch` directly in a composable
  *body*: it would start another coroutine on every recomposition.
* `snapshotFlow` reports the latest state, not every state. Two quick changes may arrive as one, so
  do not use it for events that must all be counted.
* Effects inside `LazyColumn` items start when the item scrolls in and dispose when it scrolls
  out, so they fire far more often than authors expect.
* An effect suspended on the frame clock (`withFrameNanos`, any Compose animation) simply does not
  progress when no frames are produced — correct behaviour, but it looks like a hang in logs.

### 7 · 🧠 Misconceptions
* **"`SideEffect` is for one-time setup."** It runs after *every* successful composition. It is
  for publishing Compose state to non-Compose objects, not for initialisation.
* **"`LaunchedEffect` runs during composition."** It is *created* during composition and
  *launched* after the composition is applied.
* **"`onDispose` runs when the Activity is destroyed."** It runs when the effect leaves the
  *Composition*, which can happen while the Activity is very much alive — and, with the wrong
  `ViewCompositionStrategy`, may *not* happen when the Activity's view is destroyed.
* **"Changing an effect's key restarts the screen."** It cancels and relaunches that effect only;
  surrounding `remember`ed state is untouched.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Lifecycle correctness | Cleanup is guaranteed by the runtime, not by your `onStop` discipline | The Composition lifetime is not always the *visible* lifetime |
| Structured concurrency | Cancellation propagates automatically when the element disappears | Work that must outlive the screen has to move to `viewModelScope`/`WorkManager` |
| Locality | The subscription lives next to the UI that needs it | Effects buried in list items multiply invisibly |
| Explicitness | Keys document the restart contract in source | Keys are the number-one source of subtle production bugs |
| Testability | Effects are deterministic under `composeTestRule` idling | Time-based effects need `mainClock.autoAdvance = false` to be testable |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Suspend work tied to a screen or a parameter | `LaunchedEffect(parameter)` | `LaunchedEffect(Unit)` when the parameter can change |
| Registering a listener, receiver or observer | `DisposableEffect(subject) { … onDispose { } }` | `LaunchedEffect` with cleanup in a `finally` |
| Coroutine started by a user gesture | `rememberCoroutineScope()` + `launch` in the handler | `LaunchedEffect` toggled by a boolean flag |
| Pushing Compose state into a non-Compose object each frame | `SideEffect { }` | `LaunchedEffect` with a constantly changing key |
| Reacting to state as a stream (distinct, debounce, combine) | `snapshotFlow { }` inside `LaunchedEffect` | A `while (true) { delay(…) }` polling loop |
| Work that must survive navigating away | `viewModelScope` or `WorkManager` | Any composition-scoped effect |
| Effect that should pause with the UI lifecycle | `LifecycleResumeEffect` / `repeatOnLifecycle` | `LaunchedEffect`, which keeps running while stopped |

**Another use of `rememberUpdatedState`: autosave.** Every 30 seconds a draft is handed to the caller. The loop must not start again when the caller passes a new lambda, or the 30 seconds would never pass on a busy screen:

```kotlin
@Composable
fun AutoSave(threadId: String, draft: String, onSave: (String) -> Unit) {
    val latestDraft by rememberUpdatedState(draft)
    val latestOnSave by rememberUpdatedState(onSave)
    LaunchedEffect(threadId) {
        while (true) {
            delay(30_000)
            latestOnSave(latestDraft)
        }
    }
}
```

### 10 · 🔍 How to observe it
Log entry and exit and let the runtime prove or disprove your assumptions:

```kotlin
DisposableEffect(key) {
    Log.d("effect", "enter key=$key")
    onDispose { Log.d("effect", "exit key=$key") }
}
```

"Enter" without a matching "exit" is a leak; enter/exit pairs streaming past during a scroll mean
the effect is inside a lazy item. For coroutine-level detail, enable
`-Dkotlinx.coroutines.debug` and inspect the jobs in the debugger's Coroutines panel.
**LeakCanary** catches the retention that an unbalanced registration eventually produces.

### 11 · 📚 References
- [Side-effects in Compose — `LaunchedEffect`, `rememberCoroutineScope`, `rememberUpdatedState`, `DisposableEffect`, `SideEffect`, `produceState`, `snapshotFlow`](https://developer.android.com/develop/ui/compose/side-effects)
- [Lifecycle of composables — what "enters" and "leaves" the Composition precisely mean](https://developer.android.com/develop/ui/compose/lifecycle)
- `androidx.lifecycle:lifecycle-runtime-compose` supplies `collectAsStateWithLifecycle()` and `LifecycleResumeEffect`; see its AndroidX release notes.

---

## Stability & skipping

### 1 · In one line
Compose skips a composable when its inputs have not changed. **Stability** is about how it can tell.

### 2 · The problem it solves
A chat screen has a text field and a list of rows. You type one letter, the parent runs again, and it calls `MessageRow(message)` for every row. Nothing about the rows is different, so ideally all of them are skipped.

For `MessageRow(text: String)` that is easy: compare the old and new string. Now consider this class:

```kotlin
data class Message(val id: String, var text: String)
```

Another part of the app edits the message in place: `message.text = "edited"`. The parent passes the *same object* as before, so any comparison says "nothing changed". The user would keep looking at the old text. Skipping on a wrong answer shows wrong data, which is worse than being slow.

So the compiler sorts types into two groups:

- **Stable**: Compose can trust a comparison, because the object either never changes or tells Compose when it does. `String`, `Int`, a `data class` with only `val`s of stable types, and `MutableState` are stable.
- **Unstable**: it might change silently. `Message` above is unstable because of the `var`. So is anything containing a `List`, because `List` is an interface and the real object may be a `MutableList`.

Since Kotlin 2.0.20 both kinds of parameter can be skipped, but they are compared differently. This is called **strong skipping**:

| Parameter type | Counts as unchanged when |
|---|---|
| Stable | `old == new` (equal contents) |
| Unstable | `old === new` (the very same object) |

Now the `List` case is easy to predict. Pass the same list object and the row is skipped. Build a new list with the same contents on every run, for example `messages.filter { it.unread }` in the parent, and it is not.

### 3 · Example
```kotlin
// 🔴 `var` makes the class unstable; `List` makes the parameter unstable regardless.
data class OrderUi(var status: OrderStatus, val lines: List<OrderLine>)

// 🟢 Immutable by construction, and the collection type carries the guarantee.
@Immutable
data class OrderUiState(
    val id: String,
    val status: OrderStatus,
    val lines: ImmutableList<OrderLine>,   // kotlinx.collections.immutable; a handful of lines
)

@Composable
fun OrderCard(state: OrderUiState, onCancel: (String) -> Unit, modifier: Modifier = Modifier) {
    Column(modifier) {
        StatusChip(state.status)
        state.lines.forEach { line -> key(line.id) { OrderLineRow(line) } }
        Button(onClick = { onCancel(state.id) }) { Text("Cancel") }
    }
}

// 🔴 Lying with @Stable: the annotation says "you will be told when this changes",
// and this class has no way to tell anyone. Compose will skip and show stale data.
@Stable
class MutableCartHolder {
    var items: MutableList<CartItem> = mutableListOf()
}

// 🟢 If it must be mutable, make the mutation observable — that is what @Stable means.
@Stable
class CartHolder {
    var items by mutableStateOf<ImmutableList<CartItem>>(persistentListOf())
}
```

**Should you convert every `List` to `ImmutableList`?** No, and older advice (including much you will find online) says otherwise. An `ImmutableList` parameter is stable, so it is compared with `==`, which visits every element. For a cart of five lines that is nothing. For a feed of 5,000 items on every recomposition, it can cost more than the work it avoids. Android's guidance is now to keep the *same list object* instead:

```kotlin
// 🔴 A new list on every run: never the same object, so never skipped.
Feed(items = messages.filter { it.unread })

// 🟢 A new list only when messages changes. Better still, do it in the ViewModel.
val unread = remember(messages) { messages.filter { it.unread } }
Feed(items = unread)
```

Use `ImmutableList` for small collections, for lists that a data source rebuilds with equal contents, or to prevent accidental changes in your own code. Measure before converting large ones.

### 4 · Why it was designed this way
The original rule was "skip only if every parameter is stable". It was safe, but a single `List`
parameter made the whole composable unskippable, and that was very common. Strong skipping is a
compromise: compare unstable parameters by identity. One hazard remains. If you change an object in
place and pass it again, it *is* the same object, so Compose skips and shows old data. That is why the
real fix is data that never changes after it is made.

### 5 · 🏗️ How it works internally
**Inference rules the compiler applies to a type:**

| Situation | Inferred |
|---|---|
| All primitives, `String`, function types, enums | Immutable → stable |
| `class`/`data class` where every property is a `val` of a stable type | Stable |
| Any `var` property that is not backed by `MutableState` | **Unstable** |
| A property of an interface type (`List`, `Set`, `Map`, your own interface) | **Unstable** — an implementation could be mutable |
| A property whose type comes from a module compiled *without* the Compose compiler | **Unstable** — no inference data available |
| Explicitly annotated `@Stable` or `@Immutable` | Taken at face value, overriding inference |

**Why `List<T>` is unstable even when `T` is immutable.** `kotlin.collections.List` is a
*read-only interface*, not an immutable type. The instance you were handed may be an
`ArrayList` that another component still holds a reference to and mutates. `ImmutableList` and
`PersistentList` from `kotlinx.collections.immutable` make the promise in the *type*, so the compiler
treats them as stable, and `persistentListOf().add()` returns a new object, which is the signal
skipping needs.

**Strong skipping, verified behaviour (default since Kotlin 2.0.20):**

| Rule | Effect |
|---|---|
| All restartable composables become skippable | Even with unstable parameters; non-restartable ones stay unskippable |
| Unstable parameters compared with `===` | Same instance → treated as unchanged |
| Stable parameters compared with `equals()` | Value equality, as before |
| Every lambda inside a composable is auto-`remember`ed | Keyed by its captures, using the same comparison rules |
| `@NonSkippableComposable` | Opt a single composable out of strong skipping |
| `@DontMemoize` | Opt a single lambda out of auto-memoization |

Two more annotations complete the picture: `@NonRestartableComposable` removes the restart group
(for trivial delegating wrappers), and `@ReadOnlyComposable` promises the function only reads the
Composition and emits nothing, letting the compiler skip group bookkeeping entirely.

**`stabilityConfigurationFiles`** is the escape valve for types you do not own. It is a text file
of fully-qualified names (wildcards allowed) that the compiler will treat as stable:

```text
// stability_config.conf
java.time.LocalDate
com.thirdparty.analytics.EventPayload
```

Listing `kotlin.collections.*` here is possible, but it makes every `List` in the module compare by
contents, with the cost described above. In every case you are making the promise on the library's behalf. If one of those types is in fact mutated
in place, you have bought a stale-UI bug that no tool will point at.

### 6 · ⚠️ Caveats & gotchas
* **`@Stable` and `@Immutable` are unchecked assertions**, the Compose equivalent of `!!`. The
  compiler trusts you; the runtime skips; the user sees stale pixels.
* Strong skipping compares unstable parameters by `===`. A repository that allocates a fresh
  `List` on every emission produces a new instance every time, so the composable never skips even
  though the *contents* are identical. The fix is upstream (`distinctUntilChanged`, stable types),
  not more annotations.
* Conversely, a *reused* mutable instance mutated in place now compares `===` equal and **is**
  skipped — strong skipping made this failure mode more likely, not less.
* Types from modules that do not apply the Compose compiler plugin (a pure-Kotlin `:domain`
  module, most third-party libraries) are unstable by default. Either apply the plugin to those
  modules or list the types in a stability configuration file.
* `@Immutable` on a class with a plain `List` property compiles, but it is your promise that nobody
  changes that list, and it switches the comparison to `==` through every element.
* Compiler reports reflect the *last build's* configuration — re-generate them after changing
  the stability config or you will debug stale output.

### 7 · 🧠 Misconceptions
* **"Stable means immutable."** No. `MutableState` is the canonical stable type and it is
  explicitly mutable. Stable means *changes are detectable*; immutable means *changes cannot
  happen*.
* **"Strong skipping made stability irrelevant."** It removed the cliff, not the concept. A
  rebuilt but equal object is skipped only if its type is stable.
* **"Adding `@Stable` improves performance."** It changes a comparison rule. If the promise is
  false it introduces a correctness bug; the performance win comes from the model actually being
  immutable.
* **"`@Immutable` and `@Stable` produce different skipping behaviour."** For the compiler's
  skipping decision both simply mark the type stable. `@Immutable` is the stronger documented
  contract for humans and for future optimisations.
* **"A `data class` is automatically stable."** Only if every property is a `val` of a stable
  type. One `List` or one `var` is enough to make it unstable.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Recomposition | Skipping avoids re-running whole subtrees — the largest single Compose win | An unstable parameter high in the tree defeats skipping for everything below |
| Binary size | — | Nearly every composable becomes skippable and every lambda gets a `remember`; enabling strong skipping on Now in Android cost about **4 KB** of APK |
| Build time | Inference is automatic | Stability inference is an extra compiler pass; the reports add build output |
| Correctness | Conservative defaults never skip when in doubt | Manual annotations and stability config files bypass the safety net silently |
| Collections | `ImmutableList` is stable and protects against accidental changes | Compared element by element; another dependency |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| UI model class you own | All `val`s of stable types; no annotation needed | `@Stable` on a mutable class |
| Large collection passed to composables | A plain `List<T>`, keeping the same object | Rebuilding it on every run, or comparing thousands of elements |
| Small collection that is often rebuilt with equal contents | `ImmutableList<T>` | `List<T>`, which would not be skipped |
| Class must be mutable and observable (a state holder) | `@Stable` + properties backed by `mutableStateOf` | `@Stable` on plain `var` properties |
| Third-party or pure-Kotlin-module type you cannot change | `stabilityConfigurationFiles`, after auditing the type | `@Stable` on a wrapper you invented to silence the report |
| Trivial wrapper composable that always delegates | `@NonRestartableComposable` | Leaving a redundant restart group per call |
| Theme/token getter that only reads the Composition | `@ReadOnlyComposable` | A full restartable composable |
| One composable that must always re-run (a debug overlay) | `@NonSkippableComposable` | Adding a fake changing parameter |

### 10 · 🔍 How to observe it
Compiler reports are the ground truth — the `composables.txt` file marks each function
`restartable`/`skippable` and each parameter `stable`/`unstable`:

```kotlin
// build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
    stabilityConfigurationFiles.add(
        rootProject.layout.projectDirectory.file("stability_config.conf")
    )
}
```

Then grep the output for the functions on your hot path:

```bash
grep -n "unstable" build/compose_compiler/app_release-composables.txt
```

Layout Inspector's recomposition-vs-skip counts confirm the report in a running app: a composable
the report calls skippable but which never actually skips has an argument whose instance changes
every time.

### 11 · 📚 References
- [Stability in Compose — inference rules, skippable vs restartable, immutable vs stable](https://developer.android.com/develop/ui/compose/performance/stability)
- [Strong skipping mode — `===` for unstable, `equals()` for stable, lambda memoization, `@NonSkippableComposable`, `@DontMemoize`, APK impact](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)
- [Fix stability issues — immutable collections, `@Stable`/`@Immutable`, stability configuration file](https://developer.android.com/develop/ui/compose/performance/stability/fix)
- [Diagnose stability issues — compiler reports and Layout Inspector counts](https://developer.android.com/develop/ui/compose/performance/stability/diagnose)

---

## `derivedStateOf`

### 1 · In one line
Use derived state when an input changes often but the answer you show changes rarely.

### 2 · The problem it solves
An article list should show a "scroll to top" button once the first item is off the screen:

```kotlin
val showButton = listState.firstVisibleItemIndex > 0
```

`firstVisibleItemIndex` is state. Scroll through 200 articles and it changes 200 times: 0, 1, 2, 3… The composable that reads it runs 200 times, and the answer was `true` for 199 of them. You want to be told when the *answer* changes:

```kotlin
val showButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

Now the reader runs again only at the change from `false` to `true`, and back. With `firstVisibleItemScrollOffset`, which changes on almost every pixel, the saving is larger still.

**In Compose 1.13 and later, prefer `computedStateOf` for simple cases like this one.** It is written the same way and also reports only changes of the answer:

```kotlin
val showButton by remember {
    computedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

The difference is what happens on a *read*. `derivedStateOf` stores its result together with a list of the state it read, so that a second read is free; that bookkeeping costs something on every change. `computedStateOf` stores no result and simply calculates again on each read, which for `index > 0` is cheaper. Keep `derivedStateOf` when the calculation is heavy and read several times in one pass, or when you are on an older version.

### 3 · Example
```kotlin
// 🟢 Canonical correct use: high-frequency input, low-frequency boolean output.
@Composable
fun ArticleList(articles: List<Article>) {
    val listState = rememberLazyListState()
    val showScrollToTop by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
    }
    Box {
        LazyColumn(state = listState) { items(articles, key = { it.id }) { ArticleRow(it) } }
        AnimatedVisibility(showScrollToTop) { ScrollToTopButton(listState) }
    }
}

// 🔴 Misuse: input and output change at the same rate, so the cache never saves an
// invalidation — it only adds an object plus an equality check.
@Composable
fun BadName(user: User) {
    val fullName by remember(user) { derivedStateOf { "${user.first} ${user.last}" } }
    Text(fullName)
}

// 🟢 The same computation without the derived layer.
@Composable
fun GoodName(user: User) {
    val fullName = remember(user.first, user.last) { "${user.first} ${user.last}" }
    Text(fullName)
}

// 🟠 Values arrive as parameters, so this function already runs on every keystroke and a
// derived state inside it could not prevent that. (SubmitBar itself is skipped: its input is equal.)
@Composable
fun PlainForm(email: String, password: String, acceptedTerms: Boolean) {
    val isValid = email.contains("@") && password.length >= 8 && acceptedTerms
    SubmitBar(enabled = isValid)
}

// 🟢 The fields are state objects read inside the lambda, so GoodForm runs only when validity flips.
@Composable
fun GoodForm(state: SignUpState) {
    val isValid by remember(state) {
        derivedStateOf {
            state.email.contains("@") && state.password.length >= 8 && state.acceptedTerms
        }
    }
    SubmitBar(enabled = isValid)
}
```

### 4 · Why it was designed this way
Compose's invalidation is intentionally coarse — "this scope read this object, mark it dirty" —
because finer tracking would cost more than it saves in the common case. `derivedStateOf` is the
opt-in escape hatch: it is itself a `State` object, so consumers can *read* it while it *reads*
its inputs under its own observer. That indirection is what allows the equality check to happen
once, centrally, instead of in every consumer.

### 5 · 🏗️ How it works internally
`derivedStateOf { }` creates an object with two faces (`DerivedSnapshotState` in the source). To its readers it is a `State`; to its inputs
it is a reader. Tracing the scroll-button example from start to end:

| Step | What happens | Tracked? |
|---|---|---|
| 1 | `derivedStateOf { listState.firstVisibleItemIndex > 0 }` allocates the object. The lambda has **not** run yet. | — |
| 2 | A composable reads `showButton`. The composition's read observer records **scope → derived object**. | ✅ derived object is a dependency of the scope |
| 3 | The derived object evaluates the lambda under its **own** read observer, which reads `listState.firstVisibleItemIndex`. | ✅ `firstVisibleItemIndex` is a dependency of the derived object |
| 4 | The result (`false`) is cached alongside the observed value of each dependency. | — |
| 5 | Scroll 1 px: `firstVisibleItemScrollOffset` changes. The lambda never read it, so nothing happens. | ❌ not a dependency |
| 6 | Scroll past item 0: `firstVisibleItemIndex` becomes 1 → the derived object is notified and re-evaluates → `true`. | — |
| 7 | `true != false` → the derived object marks itself changed and **propagates invalidation** to the scopes from step 2. The button recomposes. | ✅ one recomposition |
| 8 | Scroll on to index 2, 3, 4… the lambda re-runs each time, the result stays `true`, **no invalidation propagates**. | ❌ zero recompositions |

The crucial asymmetry: the lambda re-runs whenever an input changes (cheap, by contract), but
*consumers* are invalidated only when the output changes (expensive). Your lambda is therefore on
the input's hot path and must be cheap and pure.

Reads that are **not** tracked: anything that is not snapshot state — a plain `var`, a value
captured into a local before the lambda, `System.currentTimeMillis()`. Such a value can change
without the derived state ever recomputing, which is a silently stale cache.

### 6 · ⚠️ Caveats & gotchas
* **Forgetting `remember`** allocates a new derived object every recomposition, discarding the
  cache entirely. It must be `remember { derivedStateOf { … } }`.
* **Key that `remember` on plain inputs, never on the state it reads.** A plain parameter used in
  the lambda is captured once, so without `remember(threshold)` a new threshold is ignored. But
  `remember(listState.firstVisibleItemIndex) { … }` reads the fast value in the body and rebuilds
  the object each time, which defeats the purpose.
* The lambda runs on the reading thread inside a read observer. Sorting, regex or parsing belongs
  in `remember(inputs)`, not here.
* Reading a derived state outside composition (in a callback) works but registers no dependency —
  use `snapshotFlow` if you need to react there.
* An output type with an expensive or identity-based `equals` (a huge `List`, a class without
  `equals`) defeats the whole mechanism.

### 7 · 🧠 Misconceptions
* **"It is `Flow.map` for state."** It is not a stream: no ordering guarantees, no backpressure,
  no promise that every intermediate value is observed. It is a memoised value.
* **"It makes composables faster."** It reduces *invalidation count*. When inputs and output
  change together it is strictly slower.
* **"It replaces `remember(inputs)`."** Use `remember(inputs)` when the inputs are ordinary values
  and the goal is avoiding recomputation; use `derivedStateOf` when the inputs are *snapshot
  state* and the goal is avoiding invalidation.
* **"It only tracks one input."** It tracks every snapshot-state read inside the lambda, however
  many, and adapts if a conditional branch reads different ones.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Recomposition count | Collapses N input changes into M output changes — often 100:1 during a fling | Zero benefit when N ≈ M, and then it is pure overhead |
| Allocation | One derived object per call site, reused across recompositions | Forgetting `remember` allocates one per recomposition |
| CPU | Consumers skip; only one equality check per input change | The lambda itself runs on every input change |
| Readability | "This is a derived signal" becomes explicit in the source | Easy to cargo-cult onto every `val` in a composable |
| Correctness | Output equality *is* the invalidation contract | Non-snapshot reads inside the lambda produce a silently stale cache |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Boolean/enum derived from scroll, drag or animation position | `remember { computedStateOf { … } }` (1.13+) or `derivedStateOf` | Reading the scroll state directly in composition |
| Form validity derived from several text fields | `remember { derivedStateOf { … } }` | Recomposing the submit bar per keystroke |
| Expensive pure transform of ordinary parameters | `remember(a, b) { transform(a, b) }` | `derivedStateOf`, which adds tracking you do not need |
| Output changes exactly as often as its input | A plain expression | `derivedStateOf` |
| Reacting to a derived value outside composition | `snapshotFlow { derived.value }.collect { }` | Reading it once in a `LaunchedEffect` body |

### 10 · 🔍 How to observe it
Call this inside the composable you suspect, and scroll. (Under strong skipping a call with an unchanged `tag` is itself skipped, so put the `SideEffect` directly in the suspect if the numbers look too low.)

```kotlin
@Composable
fun RecompositionCounter(tag: String) {
    val count = remember { intArrayOf(0) }      // not state: counting must not cause recomposition
    SideEffect {
        count[0]++
        Log.d("recompose", "$tag = ${count[0]}")
    }
}
```

A correct use keeps the consumer's count flat during a fling; a misuse tracks the input
one-for-one. Layout Inspector's recomposition/skip counters show the same thing without code.

### 11 · 📚 References
- [Compose performance best practices — deferring state reads and avoiding needless recomposition](https://developer.android.com/develop/ui/compose/performance/bestpractices)
- [State and Jetpack Compose — `State`, `remember` and derived values](https://developer.android.com/develop/ui/compose/state)
- AndroidX `DerivedState.kt` in `compose/runtime` (cs.android.com) for the dependency-record implementation.

---

## The three phases

### 1 · In one line
Compose makes each frame in three steps: decide *what* to show, *where* it goes, and *how* it is painted. Read a changing value in the latest step that needs it.

### 2 · The problem it solves
A header picture should move up at half speed while the user scrolls. The first version works but stutters on a cheap phone:

```kotlin
Modifier.offset(y = (-scrollState.value * 0.5f).dp)
```

Only the *position* of the picture changes. Yet the scroll value is read while the composable runs, so the whole composable runs again for every pixel. To see how to avoid that, you need the three steps:

1. **Composition** runs your composables. Result: a tree of things to show. Each item in the tree is a **layout node**.
2. **Layout** gives each node a size and a place.
3. **Drawing** paints them.

```mermaid
flowchart LR
    C["1. Composition<br/>what exists"] --> L["2. Layout<br/>size and place"] --> D["3. Drawing<br/>paint"]
    A["text changes"] -.-> C
    B["position changes"] -.-> L
    E["colour changes"] -.-> D
```

Compose remembers in *which step* a state was read, and starts again from that step. If you hand `offset` a lambda, it runs in step 2:

```kotlin
Modifier.offset { IntOffset(x = 0, y = (-scrollState.value * 0.5f).roundToInt()) }
```

Step 1 is now skipped while scrolling. The braces instead of parentheses made the difference. Moving a read into a later step like this is called a **deferred read**.

### 3 · Example
```kotlin
// 🔴 Composition-phase read: the whole composable recomposes on every scrolled pixel.
@Composable
fun BadParallaxHeader(scrollState: ScrollState) {
    Image(
        painter = painterResource(R.drawable.header),
        contentDescription = null,
        modifier = Modifier.offset(y = (-scrollState.value * 0.5f).dp),   // value read NOW
    )
}

// 🟢 Layout-phase read: composition is skipped; only placement re-runs.
@Composable
fun ParallaxHeader(scrollState: ScrollState) {
    Image(
        painter = painterResource(R.drawable.header),
        contentDescription = null,
        modifier = Modifier.offset { IntOffset(x = 0, y = (-scrollState.value * 0.5f).roundToInt()) },
    )
}

// 🟢 Draw-phase read plus cached allocation: the Brush survives frames,
// only the draw commands are re-recorded.
@Composable
fun ProgressStripe(progress: () -> Float, modifier: Modifier = Modifier) {
    Box(
        modifier.drawWithCache {
            val brush = Brush.horizontalGradient(listOf(Color(0xFF1B5E20), Color(0xFF66BB6A)))
            onDrawBehind {
                drawRect(brush = brush, size = size.copy(width = size.width * progress()))
            }
        },
    )
}
```

(The two versions also differ in units. `scrollState.value` is in pixels; the first treats it as dp, which moves too far on a dense screen, and the second uses pixels directly.)

Note the `progress: () -> Float` parameter: passing a *lambda* rather than a `Float` moves the
state read from the caller's composition into the callee's draw phase. This "defer the read by
passing a function" idiom is the most portable version of the whole technique.

### 4 · Why it was designed this way
Compose makes the phases explicit and *separately invalidatable* so the runtime can run the
minimum: a changed colour is a draw-only invalidation, a changed offset is a layout-only
invalidation, and only a changed structure needs composition. And Compose's layout contract —
**a node may measure each child exactly once** — avoids the classic repeated double-measure
problem of nested weighted View layouts, where each level measured its children twice and a tree five
levels deep could measure a leaf 2 × 2 × 2 × 2 × 2 = 32 times. Some layouts do need a second look at
their children. They must ask for it with explicit tools (`IntrinsicSize`, `SubcomposeLayout`,
`BoxWithConstraints`), covered in [chapter 05](05-compose-ui-performance-and-adaptive.md#layout-constraints-and-custom-layouts).

### 5 · 🏗️ How it works internally
```mermaid
flowchart LR
  S["snapshot state change"] --> W{"where was it read?"}
  W -- "composable body" --> C["Composition"] --> L["Layout"] --> D["Drawing"]
  W -- "layout lambda<br/>Modifier.offset { }" --> L
  W -- "draw / layer lambda<br/>drawBehind, graphicsLayer" --> D
```

* **Composition** runs composable bodies and emits or updates `LayoutNode`s. Output: *what* exists.
* **Layout** walks the node tree once: measure children → decide own size → place children. Each
  node is visited once, so traversal cost is linear in node count. Output: a size and an (x, y)
  per node.
* **Drawing** walks the tree again and records draw commands into the canvas / render nodes.

Compose tracks *which phase* a state read happened in, and invalidates only from that phase
onward. That is the whole mechanism behind deferred reads:

| Deferred read API | Skips | Still runs | Use it for |
|---|---|---|---|
| `Modifier.offset { IntOffset(x, y) }` (lambda overload) | Composition | Layout (placement only — the child is not re-measured) and Drawing | Scroll-driven or animated position |
| `Modifier.graphicsLayer { alpha = …; scaleX = …; translationX = … }` (lambda overload) | Composition **and** Layout | The layer property update, which is applied at draw/composite time | Alpha, scale, rotation, translation animations |
| `Modifier.drawBehind { … }` | Composition and Layout | Drawing | Per-frame draw-phase state reads (progress bars, highlights) |
| `Modifier.drawWithCache { … onDrawBehind { } }` | Composition and Layout | Drawing; the **cache block** re-runs only when size or a read state changes | Reusing `Path`, `Brush`, `Shader` or a text layout instead of allocating each frame |

Two honest caveats about that table: `Modifier.offset { }` still re-runs the *placement* step —
it defers composition, not all layout work. And `graphicsLayer { }` avoids re-layout only for the
properties the layer itself owns; a state read there that also feeds a size will still force
layout elsewhere.

The optimisation only pays if the same state is **not also read earlier**. Reading
`scrollState.value` in the composable body and *also* in an `offset { }` lambda gives you the
composition invalidation anyway.

### 6 · ⚠️ Caveats & gotchas
* `BoxWithConstraints`, `LazyColumn`/`LazyRow` and anything built on `SubcomposeLayout` **compose
  during the layout phase**, breaking the clean phase ordering. That is why `BoxWithConstraints`
  is more expensive than it looks and why it should not wrap a whole screen.
* `Modifier.offset(x, y)` (value overload) and `Modifier.offset { }` (lambda overload) look almost
  identical in a diff and have completely different invalidation behaviour. This is a real review
  hazard.
* `IntrinsicSize.Min`/`Max` asks children an extra question before the real measure pass — a
  deliberate, bounded second look, not the unbounded repeated remeasurement pathology from
  weighted View hierarchies, but not free either.
* A `graphicsLayer` gives the content its own layer: cheap to animate, but not free. With
  `alpha < 1f` the content is by default first drawn into a separate buffer, which costs GPU memory.
* Deferred reads help only if the value is *not* read in composition too; one stray read in the
  body reinstates the full pipeline.

### 7 · 🧠 Misconceptions
* **"Recomposition redraws the screen."** Composition, layout and draw are separate; a
  recomposition producing an identical tree causes no layout and no draw.
* **"Compose measures twice like `LinearLayout`."** The layout contract is single-pass by
  default; a node measures each child once. Multiple looks require explicit opt-in APIs.
* **"`graphicsLayer` skips layout for anything."** It skips layout for the *layer properties* it
  owns (alpha, scale, rotation, translation, shadow, clip). It does not make an arbitrary state
  read layout-free.
* **"Deferred reads are an advanced micro-optimisation."** For scroll and animation-driven UI they
  are frequently the difference between a smooth and a janky screen, and they cost nothing to
  adopt.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| CPU per frame | Layout is O(nodes), not O(2^depth) as with nested weights | Layouts needing two looks must adopt explicit, more expensive APIs |
| Animation | Layer-property animations skip composition and layout entirely | Each `graphicsLayer` allocates a render layer and GPU memory |
| Allocation | `drawWithCache` reuses `Path`/`Brush`/`Shader` across frames | The cache block's dependencies must be right or you cache a stale object |
| Complexity | Phases are explicit and traceable in a system trace | Value-vs-lambda modifier overloads differ by one character and behave differently |
| Predictability | Deep hierarchies are no longer inherently expensive | `SubcomposeLayout`-based components break the phase order in ways that surprise people |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Position driven by scroll or animation | `Modifier.offset { }` (lambda) | `Modifier.offset(x, y)` (value) |
| Alpha, scale, rotation or translation animation | `Modifier.graphicsLayer { }` (lambda) | Animating a `Modifier.size`/`padding` value |
| Per-frame custom drawing | `drawBehind { }` | Recomposing a composable to change pixels |
| Drawing that allocates a `Path`, `Brush` or text layout | `drawWithCache { }` | `drawBehind { }` allocating every frame |
| A child that needs the parent's constraints | `BoxWithConstraints` — used narrowly | Wrapping an entire screen in it |
| Passing a fast-changing value down | Pass `() -> Float` and read it in the child's draw/layout | Passing `Float` and recomposing the child |
| Deciding size from children's intrinsic sizes | `IntrinsicSize` on the specific axis | A `SubcomposeLayout` you wrote yourself |

### 10 · 🔍 How to observe it
Record a system trace with **Perfetto** and look at the Compose sections, such as
`Recomposer:recompose` and `AndroidOwner:measureAndLayout`. If a scroll shows recomposition on every
frame, a state read is still in the composition phase.
Layout Inspector's recomposition counters give the same signal faster: with a correct deferred
read, the counter for the animated composable **stops incrementing** while the animation runs.

### 11 · 📚 References
- [Jetpack Compose phases — composition, layout, drawing, single-pass measurement and phase-scoped state reads](https://developer.android.com/develop/ui/compose/phases)
- [Lists and grids — why `LazyColumn` composes items during the layout phase](https://developer.android.com/develop/ui/compose/lists)

---

## Modifiers

### 1 · In one line
A `Modifier` is a list of wrappers around a composable, applied from the outside in. Changing the order changes the result.

### 2 · The problem it solves
You want a red box with some space around it, and you write one of these:

```kotlin
Box(Modifier.padding(16.dp).background(Color.Red).size(48.dp))   // A
Box(Modifier.background(Color.Red).padding(16.dp).size(48.dp))   // B
```

A shows a red square of 48 dp with 16 dp of empty space around it. B shows a red square of 80 dp (16 + 48 + 16). Read each chain from left to right as layers from the outside in. In A the padding is outside, so the background starts within it. In B the background is outside and also covers the padding.

The same rule decides what can be tapped. In `clickable { }.padding(16.dp)` the padding is inside the clickable area and responds to taps. In `padding(16.dp).clickable { }` it does not.

A composable you write should accept a `modifier` and give it to its outermost element, so that whoever uses it can add space, a size or a test tag:

```kotlin
@Composable
fun PriceTag(price: String, modifier: Modifier = Modifier) {
    Text(price, modifier.background(Color.Yellow).padding(4.dp))
}
```

### 3 · Example
```kotlin
// 🔴 Legacy: composed{} runs composable code for every use and cannot be skipped.
fun Modifier.legacyHighlight(): Modifier = composed {
    val color = LocalContentColor.current
    drawBehind { drawRect(color.copy(alpha = 0.12f)) }
}

// 🟢 Modern: one retained node, updated in place, locals resolved where it is used.
private class HighlightNode(var alpha: Float) :
    Modifier.Node(), DrawModifierNode, CompositionLocalConsumerModifierNode {
    override fun ContentDrawScope.draw() {
        drawRect(color = currentValueOf(LocalContentColor).copy(alpha = alpha))
        drawContent()
    }
}

private data class HighlightElement(val alpha: Float) : ModifierNodeElement<HighlightNode>() {
    override fun create() = HighlightNode(alpha)
    override fun update(node: HighlightNode) { node.alpha = alpha }   // no re-allocation
    override fun InspectorInfo.inspectableProperties() {
        name = "highlight"
        properties["alpha"] = alpha
    }
}

fun Modifier.highlight(alpha: Float = 0.12f): Modifier = this then HighlightElement(alpha)

// 🟢 Order is semantics: these two produce visibly different UI and touch targets.
@Composable
fun OrderDemo() {
    Column {
        Box(Modifier.padding(16.dp).background(Color.Red).size(48.dp))  // red inside the padding
        Box(Modifier.background(Color.Red).padding(16.dp).size(48.dp))  // red includes the padding
    }
}
```

### 4 · Why it was designed this way
Modifiers make decoration a **value**: an immutable object you can build, hoist to a `val`, pass
as a parameter, and store. Immutability is what makes them safe to share across recompositions and
across composables; ordering is what makes them expressive, because a chain is fundamentally a
sequence of wrappers and the wrapping order is the meaning. The trade-off accepted is a real
one — every `.padding().background()` allocates chain elements, which is why the implementation
underneath had to become allocation-cheap.

### 5 · 🏗️ How it works internally
`Modifier` is an interface with `Modifier.Element`, and `then` builds a `CombinedModifier`
holding `outer` and `inner`. `Modifier.Companion` is the empty identity. Building a chain
allocates only these small immutable wrappers; it does **not** create UI objects.

At layout time, Compose folds the chain into the node's **modifier node chain**. Order is
outside-in: the first modifier in the chain is the outermost wrapper.

| `Modifier.padding(16.dp).background(Red)` | `Modifier.background(Red).padding(16.dp)` |
|---|---|
| Padding is applied first, so `background` receives the *already-shrunk* constraints | Background is applied first at the full size, then padding insets the content |
| Result: a red area **inside** the padding — 16 dp of parent showing through | Result: a red area **including** the padding |

The same rule explains `clickable().padding()` (padding is inside the touch target, so the whole
area including padding is clickable) versus `padding().clickable()` (padding is outside the touch
target, so the edges do not respond).

**`Modifier.Node` — the modern API.** A custom modifier is two objects:

| Piece | Role |
|---|---|
| `Modifier.Node` subclass | The **retained instance**. It survives recompositions, has `onAttach`/`onDetach`, can read ambient values (a `CompositionLocal`, next section) **where the modifier is used** if it implements `CompositionLocalConsumerModifierNode`, and implements only the phase interfaces it needs: `DrawModifierNode`, `LayoutModifierNode`, `PointerInputModifierNode`, `SemanticsModifierNode`. |
| `ModifierNodeElement<N>` subclass | The **description**: a small data-like value with `create(): N` and `update(node: N)`, plus `equals`/`hashCode`. On recomposition Compose compares elements; if equal, nothing happens; if different, it calls `update()` on the existing node rather than recreating it. |

Compose compares the new description with the old one. If they are equal it does nothing; if not, it
updates the existing node.

That `create`/`update` split is the whole point: a changing parameter mutates one retained node
instead of tearing down and rebuilding. It replaced `Modifier.composed { }` 🔴, which ran
*composable* code to build the modifier for each element that used it. That code could not be skipped
and made new objects on every recomposition. (A third form, a `@Composable fun Modifier.x()` factory,
has a different trap: it reads `CompositionLocal`s where the *factory is called*, not where the modifier
is finally used.)

Modifiers that hook each phase: `layout { measurable, constraints -> }` (custom measure/place),
`drawBehind {}` / `drawWithContent {}` (draw), `pointerInput(keys) {}` (gesture detection in a
coroutine scope), `semantics {}` (accessibility and test tree).

### 6 · ⚠️ Caveats & gotchas
* **`Modifier.size()` is a *constraint*, not a command.** The parent's constraints still win;
  `requiredSize()` is the one that overrides them.
* `Modifier` chains built inside a composable body allocate on every recomposition. Hoisting a
  static chain to a top-level `val` (`private val CardModifier = Modifier.padding(8.dp)`) is free
  and measurably cheaper in lists.
* A composable that accepts `modifier: Modifier = Modifier` **must** apply it to its first
  UI-emitting child, or callers silently lose padding, click handling and test tags.
* `pointerInput(Unit) { }` captures its lambda's values once, exactly like `LaunchedEffect(Unit)`
  — a changed callback is ignored until the keys change.
* `clearAndSetSemantics` (which replaces the description that screen readers use) removes what comes
  *after* it in the chain and inside the element, not what comes before. Misplaced, it hides text from
  TalkBack and from tests.
* `Modifier.Node` implementations must not allocate in `draw()`; that method runs every frame.

### 7 · 🧠 Misconceptions
* **"Modifier order is a style preference."** It changes rendered output, hit-testing and
  accessibility. `clickable().padding()` and `padding().clickable()` have different touch targets.
* **"`Modifier` is mutable because I call methods on it."** Each call returns a *new* chain; the
  receiver is unchanged. That is why you can share a `val` modifier safely.
* **"`composed {}` is just older syntax."** It is a different and slower mechanism. 🔴 Avoid in new
  code.
* **"More modifiers means proportionally slower."** Chain elements are tiny; the cost is
  dominated by what each one *does* per phase, not by chain length.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Composability | Behaviour is added at the call site, not by subclassing | Long chains become hard to read and easy to mis-order |
| Allocations | `Modifier.Node` reuses one retained instance across recompositions | Building a chain in a composable body allocates elements every recomposition |
| Reuse | A modifier `val` can be hoisted, shared and unit-tested | Hoisting a modifier that reads a `CompositionLocal` captures the wrong value |
| Performance | Node APIs let a library implement exactly one phase interface | The `Node`/`Element` split is significantly more code than `composed {}` |
| Tooling | `inspectableProperties()` surfaces values in Layout Inspector | Omitting it makes your modifier invisible to inspection |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| New custom modifier with real behaviour | `Modifier.Node` + `ModifierNodeElement` | 🔴 `Modifier.composed { }` |
| Custom modifier that just chains existing ones | A plain extension function returning `this.then(...)` | A `Node` implementation you do not need |
| Modifier needing `animate*AsState` or other composable APIs | `@Composable fun Modifier.x()` factory, used off the hot path | A `Node`, which cannot call composable APIs |
| Static chain reused across many list items | A top-level `val` | Rebuilding it inside the item composable |
| Custom measurement of one child | `Modifier.layout { measurable, constraints -> }` | A custom `Layout` composable |
| Gesture handling | `Modifier.pointerInput(keys) { detectDragGestures { } }` | A raw `PointerInputModifierNode` unless you need the control |
| Accessibility labels and test hooks | `Modifier.semantics { }` / `testTag` | Relying on text content matching in tests |

### 10 · 🔍 How to observe it
Layout Inspector shows the resolved modifier chain per node in declaration order, including
values exposed through `inspectableProperties()` — the fastest way to confirm an ordering bug.
For touch-target questions, enable **Developer options → Show layout bounds**, or add
`Modifier.border(1.dp, Color.Magenta)` at different chain positions to see exactly which
rectangle each modifier operates on.

### 11 · 📚 References
- [Compose modifiers — chaining and why order matters, with the `clickable`/`padding` example](https://developer.android.com/develop/ui/compose/modifiers)
- [Custom modifiers — `Modifier.Node`, `ModifierNodeElement`, and the documented pitfalls of composable modifier factories](https://developer.android.com/develop/ui/compose/custom-modifiers)
- [Compose phases — which phase each modifier lambda participates in](https://developer.android.com/develop/ui/compose/phases)

---

## `CompositionLocal`

### 1 · In one line
A `CompositionLocal` gives a value to everything inside a part of the UI without passing it through each function.

### 2 · The problem it solves
Your brand colour is needed by a badge that sits inside a card, inside a row, inside a list, inside a screen. Passing `colors` as a parameter would add it to four functions that do not use it. You have already used the alternative without noticing:

```kotlin
MaterialTheme(colorScheme = darkColorScheme()) {
    Text("Hello", color = MaterialTheme.colorScheme.primary)
}
```

`MaterialTheme` *provides* the colours, and any composable inside it can read them. An inner `MaterialTheme` overrides them for its own content. Making your own takes three steps:

```kotlin
val LocalCurrency = compositionLocalOf { "₹" }                 // 1. declare, with a default

CompositionLocalProvider(LocalCurrency provides "€") {         // 2. provide for this part
    PriceTag(20)
}

@Composable
fun PriceTag(amount: Int) = Text("${LocalCurrency.current}$amount")   // 3. read
```

The cost is that `PriceTag`'s signature no longer shows everything it depends on. Use this for the *environment* (theme, density, currency format), not for the screen's data.

### 3 · Example
```kotlin
// 🟢 Static: a process-scoped facade installed once at the root and never reassigned.
val LocalImageLoader = staticCompositionLocalOf<ImageLoader> {
    error("LocalImageLoader not provided")
}

// 🟢 Dynamic: genuinely flips at runtime (the user toggles high contrast mid-session),
// so read tracking confines the recomposition to the composables that use it.
val LocalContrastMode = compositionLocalOf { ContrastMode.Normal }

@Composable
fun AppRoot(imageLoader: ImageLoader, contrast: ContrastMode, content: @Composable () -> Unit) {
    CompositionLocalProvider(
        LocalImageLoader provides imageLoader,   // stable for the process lifetime
        LocalContrastMode provides contrast,     // may change at any moment
        content = content,
    )
}

// 🔺 Anti-pattern: screen business state as an implicit dependency. Nothing in the
// signature says this needs a cart; it cannot be previewed or unit-tested without a
// provider, and `find usages` no longer reveals who depends on the value.
val LocalCart = compositionLocalOf<Cart> { error("LocalCart not provided") }

@Composable
fun ImplicitCheckoutSummary() {
    Text("Total: ${LocalCart.current.total}")
}

// 🟢 Explicit parameter: the signature is the contract.
@Composable
fun CheckoutSummary(cart: Cart) {
    Text("Total: ${cart.total}")
}
```

### 4 · Why it was designed this way
Compose keeps the tree-scoped part of the theme idea and drops the inflation-time part. A
`CompositionLocalProvider` establishes a value for its `content` lambda, and `.current` resolves
to the nearest enclosing provider **at composition time**, so nested providers give per-subtree
overrides for free. (If you know Views: this replaces the `Context` theme, where changing the theme for one part of a
screen meant wrapping its context in a `ContextThemeWrapper` before inflating it.) There are two ways to declare one, `compositionLocalOf` and
`staticCompositionLocalOf`. The first keeps track of who reads the value; the second saves that
bookkeeping for values that never change.

### 5 · 🏗️ How it works internally
Provided values live in a persistent map in the Composition, keyed by the `CompositionLocal`
object itself; `.current` resolves to the nearest provider for that key.

> ✅ **Verified — and this pair is frequently stated backwards:**
> **`compositionLocalOf` IS read-tracked.** Every `.current` read is recorded against the reading
> `RecomposeScope`, so changing the provided value invalidates **only the scopes that actually
> read it**.
> **`staticCompositionLocalOf` is NOT read-tracked.** Reads are not recorded, so the runtime
> cannot know who depends on the value — and the only sound response to a change is to
> **recompose the provider's entire `content` subtree**.

| | `compositionLocalOf` | `staticCompositionLocalOf` |
|---|---|---|
| Reads tracked | ✅ yes, per `RecomposeScope` | ❌ no |
| Cost per read | Small bookkeeping | Effectively a map lookup |
| Cost per **change** | Recompose only the readers | Recompose the **whole provider subtree** |
| Right for | Values that change at runtime: colour scheme, content alpha, a live feature flag | Values that never (or almost never) change: `LocalContext`, an image loader, a DI entry point |
| Wrong for | Values read by thousands of leaves and never changed — wasted tracking | Anything that changes while the screen is visible — catastrophic recomposition |

The trade is symmetric: static is cheaper to *read* and dramatically more expensive to *change*.
**Choose on change frequency, not read frequency.**

`ProvidableCompositionLocal.provides` creates the entry; `providesDefault` provides a value only
when none is already present above. Reading a local with neither a provider nor a default throws.

### 6 · ⚠️ Caveats & gotchas
* Getting the two flavours the wrong way round is a **performance cliff, not a compiler warning**:
  a `staticCompositionLocalOf` holding a per-frame value recomposes the entire subtree under the
  provider on every frame.
* Locals resolve **where the composable executes**. Inside a *composable modifier factory* the
  local is captured at the factory's call site, so a modifier built under one provider and used
  under another keeps the first value. `Modifier.Node` resolves locals at the usage site and does
  not have this problem.
* `.current` can only be read in a composable, not inside a `LaunchedEffect` block. The effect keeps
  the value you captured when it started. Add it to the keys, or use `rememberUpdatedState`.
* `error("not provided")` as the default is usually right for services: fail loudly at the first
  render. A plausible silent default hides a missing provider until a screen renders subtly wrong
  in production.
* Providing the same local repeatedly deep in the tree (inside a lazy item, say) allocates a
  provider group per item.

### 7 · 🧠 Misconceptions
* **"`CompositionLocal` is dependency injection."** It is *service location* scoped to a subtree.
  Dependencies are not declared, cannot be verified at build time, and are invisible to callers —
  which is why Hilt/Dagger still owns graph construction and locals carry only ambient values.
* **"Static is always faster."** Faster per read; catastrophically slower per change.
* **"`MaterialTheme.colorScheme` is a global."** It is `LocalColorScheme.current` resolved from
  the nearest `MaterialTheme` — precisely why nesting themes works.
* **"A `content` lambda sees the values from where I wrote it."** It sees the values from where it is
  *called*. That is how `Surface` can change the text colour of content that you pass in from outside.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| API surface | Removes a parameter from every intermediate composable | Removes it from the *signature* too, so the dependency becomes invisible |
| Recomposition | Dynamic locals invalidate only real readers | Static locals invalidate a whole subtree on any change |
| Theming | Per-subtree override with no wrapper classes | Deep provider nesting becomes hard to reason about |
| Testing | Providers make it easy to inject fakes for a subtree | Composables silently require a provider; `@Preview` crashes without one |
| Refactoring | One provider changes behaviour everywhere below it | `find usages` no longer shows who consumes the value |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Design tokens, density, layout direction, ripple config | `CompositionLocal` — this is the canonical use | Passing a theme parameter through twelve layers |
| Process-scoped service used by leaf widgets (image loader, analytics facade) | `staticCompositionLocalOf` | `compositionLocalOf`, which pays tracking cost forever |
| Value that toggles at runtime (contrast, locale override, debug overlay) | `compositionLocalOf` | `staticCompositionLocalOf`, which recomposes the subtree |
| Screen data (cart, profile, order list) | An explicit parameter, or a ViewModel | 🔺 A `CompositionLocal` — the implicit-dependency anti-pattern |
| Reusable library component | Explicit parameters with a local-backed **default value** | Requiring every consumer to install a provider |

### 10 · 🔍 How to observe it
Layout Inspector's recomposition counts make a wrongly chosen static local unmistakable: change the value and watch whether *two* nodes recompose or
*two hundred*. To see which provider won, read `val value = MyLocal.current` in
a leaf and log it in a `SideEffect`.

### 11 · 📚 References
- [Locally scoped data with CompositionLocal — `compositionLocalOf` vs `staticCompositionLocalOf`, `provides`, and when not to use it](https://developer.android.com/develop/ui/compose/compositionlocal)
- [Custom modifiers — why a composable modifier factory resolves `CompositionLocal` at its call site rather than its usage site](https://developer.android.com/develop/ui/compose/custom-modifiers)

---

## Exercises

**1. Predict.** This composable shows a counter and a clock text. What does the user see after tapping three times, and why?

```kotlin
@Composable
fun Puzzle() {
    var taps by remember { mutableStateOf(0) }
    val opened = System.currentTimeMillis()
    Column {
        Text("Opened at $opened")
        Button(onClick = { taps++ }) { Text("Taps: $taps") }
    }
}
```

**2. Fix the screen.** The user opens product A, then product B from a "similar items" link. The same composable now receives `productId = "B"`, but still shows A's reviews.

```kotlin
@Composable
fun Reviews(productId: String, repo: ReviewRepository) {
    var reviews by remember { mutableStateOf(emptyList<Review>()) }
    LaunchedEffect(Unit) { reviews = repo.load(productId) }
    reviews.forEach { ReviewRow(it) }
}
```

**3. Choose the lifetime.** For each value name `remember`, `rememberSaveable`, a ViewModel, or a database: (a) whether a tooltip is showing; (b) a half-written review; (c) the list of reviews loaded from the network; (d) the selected tab; (e) a review the user submitted while offline.

**4. Will it be skipped?** The parent runs again on every keystroke, with strong skipping on. Say for each call whether `Rows` is skipped. `allRows` is a `List<Row>` held in the ViewModel's state.

```kotlin
Rows(allRows)
Rows(allRows.take(10))
Rows(remember(allRows) { allRows.take(10) })
```

**5. Which step runs again?** A card fades from invisible to visible. Compare `Modifier.alpha(progress.value)` with `Modifier.graphicsLayer { alpha = progress.value }`.

**6. Build it.** Write a `SearchField` that owns no state, a `SearchScreen` that keeps the query through rotation and process death, and a Clear button that appears only when the query is not empty. Then test it with `adb shell am kill`.

<details>
<summary>Answers</summary>

**1.** The button counts to 3, and "Opened at" does not change. Only the button's content reads `taps`, and a `Button`'s content has its own restart scope, so `Puzzle` itself is not run again. This is luck, not design: add `Text("$taps")` to the `Column`, which has no scope of its own, and `Puzzle` runs on every tap and the time changes. If the time must stay fixed, write `remember { System.currentTimeMillis() }`.

**2.** `LaunchedEffect(Unit)` never restarts, so the key must be `productId`. That leaves A's reviews visible while B's are loading. `remember(productId) { mutableStateOf(emptyList<Review>()) }` clears them immediately. A ViewModel per product would avoid both problems and survive rotation.

**3.** (a) `remember`; nobody misses a tooltip. (b) `rememberSaveable`; losing typed text is a bug. (c) A ViewModel, which can load it again after process death. (d) `rememberSaveable`. (e) A database, plus WorkManager to send it; saved UI state does not survive the user closing the app.

**4.** The first is skipped: it is the same object. The second is not: `take(10)` makes a new list on each run, and `List` is unstable, so it is compared by identity. The third is skipped, because `remember` returns the same list until `allRows` changes.

**5.** `Modifier.alpha(progress.value)` reads the value in the body, so composition runs on every frame of the animation. In the lambda form the value is read when the layer is updated, so neither composition nor layout runs.

**6.** One solution:

```kotlin
@Composable
fun SearchScreen() {
    var query by rememberSaveable { mutableStateOf("") }
    SearchField(query = query, onQueryChange = { query = it })
}

@Composable
fun SearchField(query: String, onQueryChange: (String) -> Unit, modifier: Modifier = Modifier) {
    Row(modifier) {
        TextField(value = query, onValueChange = onQueryChange, modifier = Modifier.weight(1f))
        if (query.isNotEmpty()) {
            TextButton(onClick = { onQueryChange("") }) { Text("Clear") }
        }
    }
}
```

To test: type, press Home, run `adb shell am kill <package>`, and reopen from Recents. The text and the Clear button should both be back.

</details>

---

## The Compose compiler plugin

### 1 · In one line
`@Composable` makes the compiler add hidden parameters and bookkeeping to your function. That is how a plain function can remember, skip and restart.

### 2 · The problem it solves
You have seen composables remember values, skip themselves and run again alone. A normal Kotlin function can do none of that. If you had to write the bookkeeping by hand, each call would have to:

1. find its own entry in the SlotTable;
2. compare each argument with the one stored last time;
3. decide whether to run the body;
4. leave behind a way to run just this function again later.

The compiler writes those four steps for you. The object that holds the current position in the table is passed along as a hidden parameter called **`Composer`**. If this reminds you of the hidden `Continuation` in a suspend function (chapter 03), it is the same trick.

### 3 · Why it was designed this way
A screen contains hundreds of calls and a frame lasts 8 to 16 ms, so deciding to skip must cost almost nothing. Only the compiler knows, before the app runs, where each call is and which types can be trusted. It turns that knowledge into plain integer checks.

> ✅ **The compiler ships with Kotlin.** Since Kotlin 2.0 the Compose compiler is part of the
> Kotlin distribution and is applied via the `org.jetbrains.kotlin.plugin.compose` Gradle
> plugin, versioned to your Kotlin version. **There is no separate `composeCompiler` *version*
> to pin, and no Kotlin↔Compose compatibility table to consult any more.** The
> `composeCompiler { }` DSL block still exists, but only for *options*
> (`reportsDestination`, `metricsDestination`, `stabilityConfigurationFiles`).

### 4 · 🏗️ How it works internally
Take the smallest useful composable:

```kotlin
@Composable
fun Greeting(name: String) {
    Text("Hello $name")
}
```

The compiler turns it into roughly this. (It is readable pseudocode; `$composer` is not a legal name in your own source.)

```text
fun Greeting(name: String, $composer: Composer, $changed: Int) {
    $composer.startRestartGroup(0x7f0a1c3e)           // 1. find my entry
    var $dirty = $changed
    if ($changed and 0b0110 == 0) {                   // 2. the caller does not know: compare
        $dirty = $dirty or (if ($composer.changed(name)) 0b0100 else 0b0010)
    }
    if ($dirty and 0b0011 != 0b0010 || !$composer.skipping) {
        Text("Hello $name", $composer, 0)             // 3a. run the body
    } else {
        $composer.skipToGroupEnd()                    // 3b. skip it
    }
    $composer.endRestartGroup()?.updateScope { next, _ ->
        Greeting(name, next, $changed or 0b0001)      // 4. how to run me again
    }
}
```

`$changed` is a set of notes from the caller, packed into one `Int`. Often the caller already knows something: in `Greeting("Ada")` the argument is written in the source and can never change, so comparing it would be a waste.

The lowest bit means "run, whatever the arguments say", and it is set when Compose restarts the function itself. Then each parameter has three bits. Two of them say what is known about the value:

| Bits | Meaning |
|---|---|
| `00` | Unknown, so the function must compare |
| `01` | The same as last time |
| `10` | Different |
| `11` | Static: can never change |

The third records whether the type is stable, and so whether to compare with `==` or `===`. For the first parameter, "same" is `01` shifted past the lowest bit, which gives `0b0010`, and "different" is `0b0100`. Those are the two numbers in the code above.

Follow `Greeting(userName)` through three runs of its parent, which passes `0` ("unknown") each time:

| Run | `name` | `$composer.changed(name)` | `$dirty` | Result |
|---|---|---|---|---|
| 1, first time | "Ada" | nothing stored → `true` | `0b0100` | Body runs |
| 2 | "Ada" | equal → `false` | `0b0010` | Skipped |
| 3 | "Grace" | not equal → `true` | `0b0100` | Body runs |

| Generated call | What it does |
|---|---|
| `startRestartGroup(key)` | Moves to this call's group, creating it the first time, and opens a restart scope |
| `$composer.changed(x)` | Compares with the stored argument and stores the new one |
| `$composer.skipping` | `false` on the first run and when this scope itself was marked out of date |
| `skipToGroupEnd()` | Jumps over the whole group using its stored size; the children are not visited |
| `endRestartGroup()?.updateScope { }` | Stores how to call this function again; `null` if the body read no state |

Recent compilers wrap the check in step 3 in `$composer.shouldExecute(…)`, which also lets Compose pause a long first composition and continue it later. The logic is the same.

Two annotations tune this: `@NonRestartableComposable` suppresses the restart group (correct
for tiny wrappers that always delegate, wrong for anything that reads state), and
`@ReadOnlyComposable` promises the function only *reads* the Composition and emits nothing,
letting the compiler leave out the group. That is why `MaterialTheme.colorScheme` costs almost
nothing to read.


### 5 · Example
A lambda is also a parameter that gets compared. If you create a new one on every run, it is never "the same":

```kotlin
// 🔴 Pre-2.0.20 (or with @DontMemoize): a fresh lambda every recomposition means
// `onClick` always compares as changed, so the child can never skip.
@Composable
fun BadRow(item: CartItem, viewModel: CartViewModel) {
    ItemRow(item = item, onRemove = { viewModel.remove(item.id) })
}

// 🟢 Explicit and version-independent: the same lambda while the id and the ViewModel are the same.
@Composable
fun GoodRow(item: CartItem, viewModel: CartViewModel) {
    val onRemove = remember(item.id, viewModel) { { viewModel.remove(item.id) } }
    ItemRow(item = item, onRemove = onRemove)
}
```

With strong skipping (default since Kotlin 2.0.20) the compiler applies that `remember` for
you, keyed by the lambda's captures. Writing it explicitly still helps when you need to control
the key, or when the capture is an unstable object that would otherwise be compared by identity.

### 6 · ⚠️ Caveats & gotchas
* **Moving a call loses its memory.** A composable that is called in the `if` branch and again in the
  `else` branch has two positions. When the condition changes, its remembered state starts afresh. If
  the state must survive the move, hoist it or use `movableContentOf`.
* **`@Composable` spreads.** Like `suspend`, it is required on every function up the call chain, and cannot be
  called from a normal function, a `LaunchedEffect` body, or a click lambda.
* **Composable functions that return a value are not skippable**, so a composable modifier
  factory or `@Composable fun rememberFoo(): Foo` runs on *every* recomposition of its caller.
* `@NonRestartableComposable` on a function that reads snapshot state silently promotes
  invalidation to the parent scope — a much bigger recomposition than you wanted.

### 7 · 🧠 Misconceptions
* **"The compiler plugin generates the UI."** It generates *bookkeeping*. All tree building
  happens at runtime through `Applier`.
* **"You must match a Compose compiler version to your Kotlin version."** Obsolete since
  Kotlin 2.0 — they are the same artifact now. The **BOM** version you still choose is for the
  AndroidX *runtime/UI/material* libraries, which are versioned independently.
* **"`$changed` counts recompositions."** It does not; it is a per-parameter certainty mask
  passed *down* from the caller, freshly computed each call.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Runtime speed | Deciding to skip takes a few integer checks | The masks must be threaded through every call, so every composable gains 2 parameters |
| Binary size | Skippable functions avoid re-running bodies | More generated code per function; enabling strong skipping on Now in Android added ~4 KB APK |
| Build time | Comparisons resolved at compile time | An extra IR lowering + stability inference pass per module |
| Debuggability | Compiler reports expose skippability per function | Stack traces contain synthetic groups and `$composer` parameters |
| Versioning | Kotlin and the plugin can never mismatch | You cannot upgrade the Compose compiler without upgrading Kotlin |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Trivial wrapper that only delegates and reads no state | `@NonRestartableComposable` | Leaving a redundant restart group per call |
| Reading a theme/`CompositionLocal` value from a helper | `@ReadOnlyComposable` on the getter | A full restartable composable |
| Function that reads snapshot state | Plain `@Composable` | `@NonRestartableComposable`, which pushes invalidation to the parent |
| Needing to know why a function is not skippable | Compiler reports (`composables.txt`) | Guessing from Layout Inspector counts |
| Pinning a Compose compiler version in Gradle | Apply `org.jetbrains.kotlin.plugin.compose` with your Kotlin version | A `composeOptions { kotlinCompilerExtensionVersion … }` block — legacy 🔵 |

### 10 · 🔍 How to observe it
Enable compiler reports and read the generated `<module>-composables.txt`: every function is
annotated `restartable` / `skippable` and every parameter `stable` / `unstable`.

```kotlin
// build.gradle.kts (module)
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
}
```

To see the lowering itself, decompile the class in Android Studio
(**Tools → Kotlin → Show Kotlin Bytecode → Decompile**) and look for the synthetic
`Composer` and `int $changed` parameters.

### 11 · 📚 References
- [Set up the Compose compiler and dependencies — `org.jetbrains.kotlin.plugin.compose`, `composeCompiler {}` options](https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler)
- [Strong skipping mode — skippability and lambda memoization rules](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)
- JetBrains' `plugins/compose/design/compiler-metrics.md` in the Kotlin repository documents the report format.

---

## The snapshot system

### 1 · In one line
Compose state keeps old versions while they are needed, so one reader sees a consistent picture while another writes.

### 2 · The problem it solves
A checkout shows a coupon and a total. A background coroutine applies the coupon in two steps:

```kotlin
withContext(Dispatchers.Default) {
    state.couponCode = "SAVE10"        // step 1
    state.totalCents = 9_000           // step 2
}
```

If a frame is drawn between the two steps, the user sees "SAVE10" next to the old price. (On the main thread this cannot happen, because no frame can start in the middle of your code.) A lock would prevent it, but then drawing might have to wait for the background work. Copying all state for every frame would also prevent it, and waste memory.

### 3 · Why it was designed this way
Databases have the same problem: one user reads a report while another edits the data. Their answer is to keep versions. A reader sees the data as it was when the read began; a writer adds new versions beside it. The technique is called **multi-version concurrency control (MVCC)**, and it suits a UI because readers never wait and only values that actually change need a new copy.

In Compose such a view is a **snapshot**. You make a group of changes invisible until they are complete:

```kotlin
Snapshot.withMutableSnapshot {
    state.couponCode = "SAVE10"
    state.totalCents = 9_000
}                                      // both become visible here, together
```

It works for Compose state only. If the block fails, nothing in your database is rolled back. Whenever you can, the simpler answer is one immutable `CheckoutUiState` object, replaced in a single write.

### 4 · 🏗️ How it works internally
Every state object holds a chain of versions called **records**. A record is a value plus the number of the snapshot that wrote it. A reader walks the chain and takes the newest record it is allowed to see.

| Piece | Role |
|---|---|
| `StateRecord` | One version of one value: `{ snapshotId, value, next }`. `SnapshotMutableStateImpl` holds the head of the chain. |
| `Snapshot` (read-only) | An id plus an *invalid set*. A read returns the newest record whose id is visible to this snapshot. |
| `MutableSnapshot` | From `Snapshot.takeMutableSnapshot()`. Writes create a record tagged with its id, visible only inside it until `apply()`. |
| `Snapshot.withMutableSnapshot { }` | Takes a mutable snapshot, runs the block, applies, disposes — the API you should normally use. |
| Global snapshot | The shared current snapshot. `Snapshot.sendApplyNotifications()` (called for you on the frame clock) advances it and notifies apply observers. |
| `SnapshotMutationPolicy` | Decides whether a write counts as a change: `structuralEqualityPolicy()` (default, `equals`), `referentialEqualityPolicy()` (`===`), `neverEqualPolicy()` (every write notifies). |
| Apply observer | Compose registers one; it receives the set of changed state objects and invalidates the `RecomposeScope`s that read them. |

**Two concurrent mutations, step by step.** The global snapshot id is 5; two workers touch the
same cart:

```text
t0  Thread A: takeMutableSnapshot() -> S6
t1  Thread B: takeMutableSnapshot() -> S7      (concurrent; both still see the value at id 5)
t2  A writes cart.couponCode = "SAVE10"
       -> StateRecord(id=6, "SAVE10") prepended; invisible to B and to the global snapshot
t3  B writes cart.couponCode = "FREESHIP"
       -> StateRecord(id=7, "FREESHIP"); B cannot see A's record, A cannot see B's
t4  A.apply()  -> nothing else applied since S6 was taken -> SUCCESS
                  record 6 becomes globally visible; the global snapshot advances
t5  B.apply()  -> couponCode changed since S7 was taken -> the policy's merge() is consulted
                  merge(previous = value@5, current = "SAVE10", applied = "FREESHIP")
                  the default policy cannot merge two different values
                  -> SnapshotApplyResult.Failure; check() on it throws
                     SnapshotApplyConflictException, so withMutableSnapshot rethrows
t6  Compose's apply observer receives { cart } and invalidates every scope that read it.
```

The nuance that decides real designs: **conflicts are detected per state object, not per
snapshot.** Had A written `couponCode` and B written `quantity`, both applies would succeed with
no merge attempted, because the two record chains are independent.

**Why you can mutate state from any thread.** Inside a mutable snapshot, a write goes into a
record that belongs to that snapshot and that others cannot see until it is applied. (Several writes in
one snapshot reuse the same record, and the runtime uses short internal locks while writing.) Readers
always land on a complete version and never wait for your background work to finish. Outside an
explicit snapshot, a write goes to the shared *global* snapshot and other readers can see it at once. So
`viewModelScope.launch(Dispatchers.IO) { uiState.isLoading = true }` is safe. What is *not* safe
is assuming a group of such writes is atomic — for that you need one snapshot around all of them.

### 5 · Example
```kotlin
class CheckoutState {
    var couponCode by mutableStateOf<String?>(null)
    var totalCents by mutableStateOf(0)
}

// 🔴 Called from a background thread, a frame can land between the two writes and show the
// new coupon next to the old total. (On the main thread this is fine.)
fun applyCouponUnsafe(state: CheckoutState, coupon: Coupon) {
    state.couponCode = coupon.code
    state.totalCents = coupon.applyTo(state.totalCents)
}

// 🟢 One atomic transition: both records become visible in the same apply.
suspend fun applyCoupon(state: CheckoutState, coupon: Coupon) = withContext(Dispatchers.Default) {
    Snapshot.withMutableSnapshot {
        state.couponCode = coupon.code
        state.totalCents = coupon.applyTo(state.totalCents)
    }
}

// 🟢 Bridging snapshot state into Flow for non-UI consumers.
fun CheckoutState.totalUpdates(): Flow<Int> = snapshotFlow { totalCents }
```

### 6 · ⚠️ Caveats & gotchas
* `Snapshot.withMutableSnapshot { }` **rethrows on conflict**. You must decide whether to retry
  with fresh reads or surface an error; swallowing it silently loses the write.
* Snapshot consistency is not durability and not a domain transaction. Room, DataStore and the
  network are outside the snapshot: two state writes plus one database write are not atomic.
* A nested snapshot's `apply()` publishes into its **parent**, not globally, until the parent
  applies.
* Assigning a value equal to the current one notifies nobody. Code that tries to force a refresh by
  setting the same value again will not work.
* Reading snapshot state on a background thread outside an explicit snapshot reads the *global*
  snapshot, which can advance mid-computation. Wrap multi-read computations in
  `Snapshot.takeSnapshot()` if you need a stable view across several reads.
* A retained `MutableSnapshot` that is never applied or disposed pins old records and keeps them
  from being collected.

### 7 · 🧠 Misconceptions
* **"Compose state must be written on the main thread."** False — cross-thread writes are the
  explicit design goal. What must be on the main thread is *composition*.
* **"A snapshot copies my data."** It does not. Only fields actually written allocate a record;
  everything else is shared.
* **"`withMutableSnapshot` gives me a transaction."** It gives atomic *visibility* of snapshot
  writes plus conflict detection. It rolls back nothing outside the snapshot system.
* **"`neverEqualPolicy()` lets me send events."** It forces invalidation per assignment, but
  state is still last-value-wins: a second write before the frame replaces the first, so events
  are dropped. Use `Channel`/`SharedFlow` when every event must be delivered.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Concurrency | Readers never block writers or each other; no UI lock | Conflict resolution is the caller's problem |
| Allocation | Only changed fields allocate a record | Long-lived snapshots pin old records and delay collection |
| Consistency | A composition sees one coherent version of everything it reads | Consistency is scoped to snapshot state only |
| Complexity | The common path (`by mutableStateOf`) needs zero snapshot knowledge | The advanced path (explicit snapshots, merge policies) is genuinely intricate |
| Performance | Invalidation targets only the scopes that read the object | Every read during composition carries read-observer bookkeeping |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Several UI fields must change together | `Snapshot.withMutableSnapshot { }`, or model them as one immutable state class | Sequential independent `mutableStateOf` writes |
| Screen state produced by business logic | `StateFlow<UiState>` in the ViewModel + `collectAsStateWithLifecycle()` | Mutable snapshot state written from many places |
| Value must re-notify even when `equals` says unchanged | `mutableStateOf(v, neverEqualPolicy())` | Wrapping the value with a fake unique id |
| Observing state changes as a stream (analytics, autosave) | `snapshotFlow { }` | A `LaunchedEffect` polling loop |
| One-shot events (navigate, show snackbar) | `Channel` / `SharedFlow` | Any `mutableStateOf`, whatever the policy |

### 10 · 🔍 How to observe it
Registering an apply observer answers "what actually changed?" faster than any tool:

```kotlin
val handle = Snapshot.registerApplyObserver { changed, _ ->
    Log.d("snapshot", "applied: " + changed.joinToString { it::class.simpleName ?: "?" })
}
// handle.dispose() when finished
```

For "which state does this code touch?", wrap the suspicious block in `Snapshot.observe(
readObserver = { … }, writeObserver = { … })` and log both sides.

### 11 · 📚 References
- [State and Jetpack Compose — `MutableState`, `mutableStateOf`, and how writes schedule recomposition](https://developer.android.com/develop/ui/compose/state)
- [Side-effects in Compose — `snapshotFlow` as the snapshot-to-Flow bridge](https://developer.android.com/develop/ui/compose/side-effects)
- AndroidX `compose/runtime/.../snapshots/Snapshot.kt` (cs.android.com) documents `StateRecord`, the invalid set, and the apply/merge protocol in source comments.

---

## View interop

### 1 · In one line
You can put a View inside Compose with `AndroidView` and Compose inside a View with `ComposeView`. The hard part is making their lifetimes match.

### 2 · The problem it solves
Your app has 80 screens built with the older View system: XML files and classes such as `TextView`. You cannot rewrite them in one release. And some components exist mainly as Views, for example web pages (`WebView`), many ad SDKs (`AdView`), video players such as Media3's `PlayerView`, anything that draws into a `SurfaceView`, and your company's own chart that took a year to tune.

So the two must live side by side for years. A `View` in Compose looks like this:

```kotlin
AndroidView(
    factory = { context -> TextView(context) },     // make it, once
    update = { view -> view.text = message },       // bring it up to date
)
```

`factory` runs once. `update` runs after that and again whenever something it uses has changed.

(Before building your own wrapper, check for a ready-made one. Google publishes `maps-compose` for maps, and Media3 and CameraX have Compose modules.)

### 3 · Why it was designed this way
The two worlds have incompatible lifetimes. A `View` is created once and mutated; a composable is
described and re-described. Interop therefore splits the `View`'s life explicitly:
`factory` creates it **once**, `update` reconciles it on every relevant recomposition, `onRelease`
tears it down. In the other direction, a Composition has no lifecycle of its own — it must borrow
one — which is why the disposal policy had to become an explicit, pluggable strategy rather than a
hardcoded rule.

### 4 · 🏗️ How it works internally
**Compose hosting Views (`AndroidView`).**

| Callback | When it runs |
|---|---|
| `factory(context)` | Exactly once for that group identity, on first composition |
| `update(view)` | After `factory`; again when a state read inside the block changes, or when recomposition passes a block with new captured values |
| `onReset(view)` | Only on the lazy-list overload; signals the `View` is about to be reused for another item. Must be non-null to enable reuse |
| `onRelease(view)` | When the node leaves the Composition for good |

`AndroidViewBinding` (from `androidx.compose.ui:ui-viewbinding`) is the same mechanism with a
generated binding class instead of a manual `factory`.

**Views hosting Compose (`ComposeView`).** `ComposeView` is a real `View` you can place in XML.
It creates a Composition that must be disposed by *something*, and that something is the
`ViewCompositionStrategy`:

| Strategy | Disposes when | Correct for |
|---|---|---|
| `DisposeOnDetachedFromWindowOrReleasedFromPool` (**the default**) | The `ComposeView` detaches from the window — or, inside a pooling container such as `RecyclerView`, when the container detaches or the item is discarded from the pool | A single-Activity Compose app; a `ComposeView` as a `RecyclerView` item |
| `DisposeOnDetachedFromWindow` | Detach from window, with no pooling awareness | Superseded by the default; kept for compatibility 🔵 |
| `DisposeOnLifecycleDestroyed(lifecycle)` | The `Lifecycle` you pass is destroyed | A `ComposeView` in a Fragment, when you have the lifecycle in hand |
| `DisposeOnViewTreeLifecycleDestroyed` | The `Lifecycle` from `ViewTreeLifecycleOwner` of the window the View attaches to is destroyed | A `ComposeView` in a Fragment's view, or anywhere the lifecycle is not known at construction time |

**Which strategy in a Fragment, and why.** A Fragment has two lifetimes: the object itself, and its *view*, which is destroyed and rebuilt when the user navigates away and back. The default strategy ends the Composition when the view leaves the *window*. In a Fragment those are not the same moment. A view can be detached and attached again while it is still valid, as some pagers do, or be detached before an exit animation or state saving has finished. The Composition then ends too early, and what you kept in `remember` is lost. `DisposeOnViewTreeLifecycleDestroyed` ends it exactly when the Fragment's view is destroyed, which is the lifetime of `viewLifecycleOwner`.

You will read that the default "leaks" in Fragments. The documentation says otherwise: disposing on detach is described as always safe for cleaning up. The risk is *lost state*, not a leak. If LeakCanary reports a retained `ComposeView`, look first for a Fragment field that still holds the view or its binding after `onDestroyView()`.

### 5 · Example
```kotlin
// 🟢 Compose hosting a View: factory once, update reconciles, effects manage the lifecycle.
@Composable
fun MapPanel(center: LatLng, zoom: Float, modifier: Modifier = Modifier) {
    // Your helper: creates the MapView and forwards onStart/onStop/onDestroy to it.
    val mapView = rememberMapViewWithLifecycle()
    AndroidView(
        modifier = modifier,
        factory = { mapView },
        update = { view ->                                // runs again when center or zoom change
            view.getMapAsync { map ->
                map.moveCamera(CameraUpdateFactory.newLatLngZoom(center, zoom))
            }
        },
        // No onDestroy() in onRelease: the helper already does it, and twice is an error.
    )
}

// 🟠 Default strategy in a Fragment: the composition ends whenever the view is detached,
// so remembered state can disappear while the view is still in use.
class BrokenFragment : Fragment() {
    override fun onCreateView(i: LayoutInflater, c: ViewGroup?, s: Bundle?): View =
        ComposeView(requireContext()).apply {
            setContent { ProfileScreen() }
        }
}

// 🟢 Disposal bound to the *view* lifecycle, which is the correct lifetime.
class ProfileFragment : Fragment() {
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = ComposeView(requireContext()).apply {
        setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
        setContent {
            AppTheme { ProfileScreen() }
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
* **Nested scrolling is not automatic in both directions.** A Compose scrollable inside a View
  scrolling container needs `Modifier.nestedScroll(rememberNestedScrollInteropConnection())` to
  cooperate with `CoordinatorLayout`/`NestedScrollView`; without it the inner container swallows
  the gesture and collapsing toolbars stop working.
* A `ComposeView` used as a `RecyclerView` item is a real cost: each one creates its own
  Composition. The default strategy handles pooling correctly, but a Compose-native
  `LazyColumn` is cheaper than `RecyclerView` + N `ComposeView`s.
* `AndroidView` inside a `LazyColumn` inflates a `View` per item unless you use the reuse overload
  with a non-null `onReset`.
* `update` must give the same result if it runs twice. Setting a text is fine; adding a listener or
  starting an animation there adds another one each time.
* A plain variable that the block captures is noticed only when recomposition passes a new block. If a
  value changes outside Compose, nothing runs `update`.
* Theming does not cross the boundary: a Compose `MaterialTheme` does not style a hosted `View`,
  and an XML theme does not style hosted Compose content. Each side needs its own theme setup, and
  `MaterialTheme` must be re-applied inside every `ComposeView.setContent`.
* Two `ComposeView`s in one screen are two Compositions with two separate `CompositionLocal`
  trees — anything provided at a Compose root must be provided in each.

### 7 · 🧠 Misconceptions
* **"`AndroidView` is slow."** The wrapper is thin; the cost is the `View` you put in it, its
  inflation and its own measure/draw.
* **"You must migrate a whole screen at once."** Both directions nest arbitrarily; a mixed screen
  is a normal, supported intermediate state.
* **"The default `ViewCompositionStrategy` is wrong."** It is correct for Activities and for
  pooling containers — that is precisely what it was designed for. In a **Fragment's view** it can end
  the Composition too early, so set the lifecycle-based one.
* **"Compose can't be used in a `RecyclerView`."** It can, via `ComposeView` items and the
  pooling-aware default strategy. Whether it *should* be is a cost question.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Migration risk | Screen-by-screen, even widget-by-widget, with no big-bang release | Two UI toolkits, two theming systems and two sets of idioms in one codebase for a while |
| Capability | Unblocks maps, ads, video, `WebView`, camera preview and legacy custom views | Those Views keep their inflation, measure and draw costs |
| Memory | Reuse overloads recycle Views in lazy lists | Each `ComposeView` carries a full Composition; N of them in a list means N Compositions |
| Correctness | The disposal strategy makes the lifetime a visible decision | The wrong one in a Fragment loses state in ways that are hard to reproduce |
| Scrolling | `nestedScroll` interop exists for both directions | It is opt-in and easy to omit, producing gestures that stop at the boundary |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| `ComposeView` inside a Fragment's view | `setViewCompositionStrategy(DisposeOnViewTreeLifecycleDestroyed)` | The default strategy, which can end before the view does |
| `ComposeView` as the whole content of an Activity | `setContent { }` on the Activity, default strategy | Manually managing a `ComposeView` |
| `ComposeView` as a `RecyclerView` item | Keep the default (pool-aware) strategy | `DisposeOnDetachedFromWindow` 🔵 |
| Embedding an existing XML layout | `AndroidViewBinding` | A manual `factory` that inflates the layout yourself |
| `AndroidView` inside a lazy list | The reuse overload with a non-null `onReset` | The basic overload, which inflates per item |
| Compose scrollable inside `CoordinatorLayout`/`NestedScrollView` | `Modifier.nestedScroll` with the nested-scroll interop connection | Assuming gestures cross the boundary automatically |
| Whole new screen in a mostly-View app | A Compose-only Activity/Fragment host | Sprinkling many small `ComposeView`s across an XML layout |

**A migration order that works:** leaf widgets → whole list items → whole screens → the
navigation host. Migrating navigation first maximises interop surface at the moment you
understand it least; migrating leaves first means every step is independently shippable.

### 10 · 🔍 How to observe it
To see when a Composition ends, put `DisposableEffect(Unit) { onDispose { Log.d("interop", "disposed") } }`
at its root, and compare with a log line in `onDestroyView()`. LeakCanary shows who still holds a
`ComposeView` that should be gone. Layout Inspector shows the hybrid tree with View and Compose nodes together, so
you can confirm where the boundary actually sits. `adb shell dumpsys gfxinfo <package> framestats`
quantifies whether an interop boundary is costing frames.

### 11 · 📚 References
- [Compose in Views — `ComposeView`, `setViewCompositionStrategy`, and the full strategy table including `DisposeOnViewTreeLifecycleDestroyed`](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views)
- [Views in Compose — `AndroidView` factory/update, `AndroidViewBinding`, and the lazy-list reuse overload with `onReset`/`onRelease`](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose)
- [`ViewCompositionStrategy` reference — when each strategy disposes](https://developer.android.com/reference/kotlin/androidx/compose/ui/platform/ViewCompositionStrategy)

---

## What Compose solves

This section compares Compose with the older View system. Read it if you maintain View code or want to know what problem all this machinery answers. [Chapter 08](08-view-system-and-recyclerview.md) teaches Views themselves.

### 1 · In one line
A View is an object that keeps its own copy of the data, and you must keep the two copies in step. A composable has no copy to keep: it is a description made afresh from the data.

### 2 · The problem it solves
`android.view` shipped in 2008 and its design assumptions never changed. Concretely:

A `TextView` stores its own text. Your ViewModel stores the real text. Every change means finding the widget and updating it by hand, and any place you forget shows old data. The example below shows the classic result in a list. Around that central problem were several others:

**Finding widgets.** `findViewById` searched the tree at run time and returned `null` when a layout variant (say, for landscape) did not have that id. ViewBinding (2019) fixed that check, but not the manual updating.

**Heavy objects.** Every `View` carries fields for background, padding, scrolling, focus, accessibility and animation, used or not. Behaviour was added by subclassing, so "clickable with rounded corners" could become a new class.

**XML inflation.** Turning a layout file into objects (`LayoutInflater`) happens on the main thread, for every screen, dialog and type of list row. `ViewStub` and `AsyncLayoutInflater` existed to avoid that cost.

**List ceremony.** A list needed an `Adapter`, a `ViewHolder`, view types and a `DiffUtil` callback, all serving the bind function in which fields were forgotten.

**Custom views.** Doing one properly meant `onMeasure`, `onLayout`, `onDraw`, saved state, XML attributes, right-to-left support and accessibility, each with its own rules.

**Repeated measuring.** Nested `LinearLayout`s with weights measured their children twice per level, so the work doubled with each level. `ConstraintLayout` was created largely to make deep nesting unnecessary.

<details>
<summary><b>Under the hood:</b> the same problems with their class names, for work on View code</summary>

- **Two copies of the data.** Every `onBindViewHolder` had to set *every* field, because a recycled row still showed whatever the previous item left behind. The copies also drifted apart after a restore, when the view brought back its own saved text.
- **Finding widgets.** `findViewById` in a layout variant without that id returned `null`, and the crash was a `NullPointerException` at run time instead of a compile error.
- **Inflation.** The inflater reads compiled XML, creates each class by reflection unless a `LayoutInflater.Factory2` steps in (AppCompat installs one), and reads its attributes through a `TypedArray`.
- **Lists.** `getItemViewType` chose the row type, `ListAdapter` with a `DiffUtil.ItemCallback` worked out what had changed, and the bind function was still yours to get right.
- **Custom views.** `onMeasure` receives `MeasureSpec` values, a mode and a size packed into one `Int`. State needs a `BaseSavedState` subclass. XML attributes go through `obtainStyledAttributes()` and a `recycle()` call. Right-to-left changes arrive in `onRtlPropertiesChanged`, and a view that draws several controls needs an `ExploreByTouchHelper` before a screen reader can see them.

[Chapter 08](08-view-system-and-recyclerview.md) teaches these properly.

</details>

### 3 · Why it was designed this way
The forcing constraint is the **frame budget** (16.7 ms at 60 Hz, 8.3 ms at 120 Hz). A naive
declarative UI re-runs the whole tree every frame — impossible on a phone. So Compose had to
buy back the cost with *fine-grained skipping*, and fine-grained skipping needs three things
the language does not provide:

1. Generated comparison and skip code at every call → a **compiler plugin**.
2. A way to say "this is the *same* call as last frame" without object identity → **positional
   memoization** in a `SlotTable`.
3. A way to know *which* code depends on *which* data → **state that notices its readers**.

Every strange thing about Compose — hidden parameters, `key()`, stability rules, effect keys —
is a consequence of one of those three. The trade-off accepted: you lose the ability to hold a
handle to a widget and poke it, and you gain automatic consistency.

### 4 · 🏗️ How it works internally
The stack is deliberately split so the interesting half is not Android-specific:

```mermaid
flowchart TD
  A["Your @Composable code"] --> B["Compose compiler plugin<br/>ships with Kotlin"]
  B --> C["androidx.compose.runtime<br/>Composer · SlotTable · Recomposer · Snapshot"]
  C --> D["Applier&lt;N&gt; — abstract tree writer"]
  D --> E["androidx.compose.ui<br/>UiApplier writes LayoutNode tree"]
  E --> F["Owner / AndroidComposeView → measure, draw, input, a11y"]
```

* `androidx.compose.runtime` has **no dependency on Android UI**. It manages a generic tree of
  `N` through `Applier<N>`. That is why the same runtime drives Compose for Desktop, Web and
  non-UI targets, and why "Compose" and "Compose UI" are separate concepts.
* `androidx.compose.ui` supplies `UiApplier`, which materialises composition output as a tree
  of `LayoutNode`s. A `LayoutNode` is a lightweight record — a measure policy, a modifier node
  chain, children — not a `View`. The **entire Compose tree lives inside one `View`**
  (`AndroidComposeView`), which is what actually receives platform measure, draw, touch and
  accessibility callbacks.
* Because there is one host `View`, Compose owns hit-testing, focus and semantics itself
  rather than delegating per-widget.

### 5 · Example
The failure mode Compose removes — a bind function with a missing branch:

```kotlin
// 🔴 View system: the bug is what you DIDN'T write.
class OrderViewHolder(private val binding: RowOrderBinding) : RecyclerView.ViewHolder(binding.root) {
    fun bind(order: Order) {
        binding.title.text = order.title
        binding.price.text = order.formattedPrice
        if (order.isUrgent) {
            binding.badge.isVisible = true       // no matching else → a recycled row that
        }                                        // showed an urgent order keeps its badge
    }
}

// 🟢 Compose: there is no "previous state" to forget to clear.
@Composable
fun OrderRow(order: Order, modifier: Modifier = Modifier) {
    Row(modifier) {
        Text(order.title)
        Text(order.formattedPrice)
        if (order.isUrgent) UrgentBadge()        // absence is expressed, not remembered
    }
}
```

The Compose version cannot leak the previous item's badge, because the description is total:
the runtime removes the `UrgentBadge` node when the `if` stops emitting it.

### 6 · ⚠️ Caveats & gotchas
* Compose does **not** move work off the main thread. Composition, layout and draw still run on
  the main thread's frame callback. A slow `@Composable` body janks exactly like a slow `onDraw`.
* Compose is *library* code, not platform code in the boot classpath, so it is not AOT-compiled
  for you on first run. First-launch and first-scroll jank is materially worse without a
  **Baseline Profile** — this matters far more for Compose than it did for Views.
* Interop boundaries reintroduce View costs. An `AndroidView` inside a `LazyColumn` inflates
  and measures a real `View` per item.
* Declarative does not mean cheap: `items(list.sortedWith(comparator))` sorts again each time the
  list's content block runs. Sort in the ViewModel or in `remember(list, comparator)`.

### 7 · 🧠 Misconceptions
* **"One composable = one View."** No — one composable typically emits zero or one `LayoutNode`.
  Some (`key`, `CompositionLocalProvider`, effects) emit none. An empty `Box` still emits one.
* **"Compose is faster than Views."** Not inherently. Compose is *skippable*; a badly written
  Compose screen with unstable parameters can do far more per-frame work than a `RecyclerView`.
  What Compose reliably removes is a class of *correctness* bugs, not a class of cost.
* **"Declarative means no lifecycle."** Composables have a precise lifecycle: enter the
  Composition, recompose 0..n times, leave. Effects are tied to exactly that lifecycle.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Correctness | Stale-widget and forgot-the-`else` bugs are structurally impossible | Requires understanding runtime identity (`key`, effect keys) |
| Build time | No XML parse/annotation step for layouts | Compiler plugin adds an IR lowering pass over every module using Compose |
| Binary size | No layout resources for Compose screens | The runtime + UI + foundation + material3 artifacts are several hundred KB of dex before R8 |
| Memory | `LayoutNode` is far lighter than `View`; no per-widget accessibility/drawable-state fields | `SlotTable` retains every remembered value for the whole subtree lifetime |
| Startup | Fewer inflation passes | Needs Baseline Profiles to avoid interpreted-first-run jank |
| Hiring/onboarding | Idiomatic Kotlin, testable without Robolectric | The mental model is a runtime, and it must actually be learned |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| New screen in any app | Compose | New XML + Fragment |
| One complex legacy screen with heavy custom Views | Keep Views, wrap in `AndroidView` where you need Compose parts | A rewrite that has no product value |
| Screen dominated by a third-party `View` (maps, ads, video, `WebView`) | Views or `AndroidView` interop | Reimplementing the widget in Compose |
| Very large existing `RecyclerView` with mature `DiffUtil` and item animators | Migrate screen-by-screen, list last | A big-bang migration |
| Widgets / notifications / RemoteViews surfaces | Glance (separate artifact) | Compose UI, which cannot render there |

### 10 · 🔍 How to observe it
Android Studio's **Layout Inspector** shows the Compose tree and, per node, recomposition and
skip counts — the single fastest way to see whether the declarative model is actually skipping
for you. Complement it with **Macrobenchmark** (`StartupTimingMetric`, `FrameTimingMetric`) so
you compare release builds with Baseline Profiles installed, not debug builds.

### 11 · 📚 References
- [Thinking in Compose — the declarative model and why widgets are not objects](https://developer.android.com/develop/ui/compose/mental-model)
- [Architecting your Compose UI — unidirectional data flow](https://developer.android.com/develop/ui/compose/architecture)
- AOSP `frameworks/base` `View.java` and `LayoutInflater.java` (cs.android.com) for the historical inflation path.

---

## Precise definitions

Exact wording for reviews and interviews. Each term was introduced earlier.

**Composition.** Compose's memory of a piece of UI: which composables are present, how they nest, and what they remembered. It is stored in a SlotTable. *Not* the act of running composables; that is *composing*.

**Initial composition.** The run that creates that memory for a screen or a part of it.

**Recomposition.** Running some composables again to update an existing Composition. *Not* redrawing: a recomposition may lead to no layout or drawing at all.

**Invalidation.** Marking a restart scope as out of date because state it read was written. It happens at the time of the write and is nearly free. Many invalidations can lead to one recomposition, or to none if the scope has left the screen.

**Composition phase.** The first step of a frame, deciding *what* exists. It creates and updates layout nodes.

**Layout phase.** The second step, deciding *where*. One pass that measures and places the nodes. `Modifier.offset { }` can rerun it without composition.

**Drawing phase.** The third step, deciding *how it looks*. It records drawing commands. `graphicsLayer { alpha = … }` can change the look without layout.

**Stable.** A type whose changes Compose can detect: if a public property changes, Compose is told, and `equals()` gives the same answer for the same two objects every time. *Not* the same as immutable: `MutableState` is stable and changes constantly.

**Immutable.** The stronger promise that no public property can ever change after construction. Every immutable type is stable; most stable types are not immutable.

**Restartable.** The function has its own restart scope, so recomposition can start at it instead of at its caller.

**Skippable.** The compiler generated a comparison of the parameters, so the body may be skipped. Restartable and skippable are separate; under strong skipping, every restartable function is also skippable unless you opt out.

**Positional memoization.** `remember` identifies a value by where the call is in the tree, not by a name or by the data. Two calls have two memories; one call reached with different data has one. That is why `key()` exists.

**Snapshot.** A consistent view of all Compose state, identified by a number. Others may write meanwhile without affecting it. *Not* a copy of your data: only values that change get a new record.

---

## Reference index

### Symptom → cause → fix

| Symptom in production | Most likely cause | Fix |
|---|---|---|
| Wrong list row is expanded / animates after an insert | Positional memoization: `remember` reached a slot belonging to a different item | `key(item.id)` or `items(key = { it.id })` |
| Adding to a list changes nothing on screen | A `List` inside `mutableStateOf`, mutated in place — the reference never changed | `mutableStateListOf`, or assign a new list |
| Whole screen recomposes on every keystroke | A parent scope reads the text | Read it in the smallest composable; derive validity with `computedStateOf`/`derivedStateOf` |
| Callback fires with stale data long after it changed | Lambda captured by a coroutine keyed `Unit` | `rememberUpdatedState`, or add the real input to the keys |
| Effect restarts every frame | An unstable value (lambda, list) used as an effect key | Key on identity/ids, not on freshly allocated objects |
| Compose content in a Fragment loses its state or vanishes during an exit animation | Default strategy ends the Composition on window detach | `DisposeOnViewTreeLifecycleDestroyed` |
| `ComposeView` retained after a Fragment pops | A Fragment field still holds the view or its binding | Clear it in `onDestroyView()` |
| Scroll janks only on the first run | Missing Baseline Profile; everything is interpreted | Ship a Baseline Profile; measure with Macrobenchmark |
| Scrolling stops at a Compose/View boundary | Nested scrolling not connected | `Modifier.nestedScroll(rememberNestedScrollInteropConnection())` |
| `TransactionTooLargeException` when the app goes to the background | Large objects in `rememberSaveable` | Save ids/offsets only; rehydrate from a repository |
| A composable runs although its data looks the same | A new object is created on every run and its type is unstable | Keep the same object (`remember`, or build it in the ViewModel), or make a small type stable |
| UI shows a stale value even though state "changed" | A reused instance mutated in place passes strong skipping's `===` check | Emit a new instance; never mutate what you already published |
| Animation stutters while another part of the screen updates | Fast-changing state read in the composable body | Read it in `offset { }` / `graphicsLayer { }` / a draw lambda |

### Which API do I reach for?

| Need | Reach for | Not |
|---|---|---|
| Local UI state that survives recomposition | `remember { mutableStateOf(…) }` | A plain `var` |
| …that also survives process death | `rememberSaveable`, or `rememberSerializable` for `@Serializable` types | `remember` alone |
| An object that must survive rotation but cannot be saved (a player) | `retain` or a ViewModel | `remember` |
| An observable collection | `mutableStateListOf` / `mutableStateMapOf` | `mutableStateOf(mutableListOf())` |
| A value computed from other state, changing less often | `remember { computedStateOf { … } }` (1.13+), or `derivedStateOf` if heavy | Either one without `remember` |
| A value computed from parameters, changing as often | `remember(a, b) { … }` | `derivedStateOf` |
| Convert a non-Compose async source into state | `produceState` | `LaunchedEffect` + a separate `mutableStateOf` |
| Observe state changes as a `Flow` | `snapshotFlow { … }` | Polling in a `LaunchedEffect` loop |
| Suspending work tied to composition | `LaunchedEffect(keys)` | `rememberCoroutineScope().launch` at top level |
| Suspending work tied to a user event | `rememberCoroutineScope()` | `LaunchedEffect` toggled by a boolean |
| Register/unregister a non-Compose listener | `DisposableEffect` + `onDispose` | `LaunchedEffect` with manual cleanup |
| Publish a Compose value to a non-Compose object | `SideEffect` | Assigning inside the composable body |
| Ambient environment value | `CompositionLocal` | Threading it through 12 parameters |
| A collaborator a screen depends on | A constructor/parameter dependency (Hilt) | `CompositionLocal` |
| Custom modifier with behaviour or state | `ModifierNodeElement` + `Modifier.Node` | `Modifier.composed { }` 🔴 |
| Custom modifier that only chains others | A plain `Modifier.() -> Modifier` extension | A `Node` you do not need |

---

## 🧩 Design patterns in play

If you know the classic design patterns, this list connects them to Compose; if not, skip it. Several popular labels are wrong. Tags: ✅ fits exactly · 🟡 fits roughly · 🔴 often claimed but wrong.

**`@Composable` lowering: ✅ Continuation-Passing Style.** The compiler rewrites every call to thread an extra context parameter through the whole call graph — structurally identical to how `suspend` threads a `Continuation`. *Composer* = the threaded context; *caller* passes `$composer` down; *callee* uses it as a cursor into the `SlotTable`. Dependency is strictly downward — no callee ever retains its caller.

**`Applier<N>`: ✅ Bridge.** Abstraction (emitting tree operations) and implementation (what the tree *is*) vary independently and are joined at runtime, not by inheritance. *Composer* = abstraction; *`Applier<N>`* = implementor interface; *`UiApplier`* (writing `LayoutNode`s) and test/desktop appliers = concrete implementors. The composer owns a reference to the applier; the applier knows nothing about composition. This is why `androidx.compose.runtime` has no Android dependency.

**`Modifier` chain: ✅ Decorator.** Behaviour is added by wrapping an existing object in another of the same interface, never by subclassing the decorated component. *`Modifier`* = component interface; *`Modifier.Element`* = concrete component; *`CombinedModifier`* = decorator holding `outer` and `inner`. Each decorator owns the next; the chain is immutable, which is exactly why `padding().background()` ≠ `background().padding()`. Cross-guide: [Structural patterns → Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md).

**`ModifierNodeElement` → `Modifier.Node`: 🟡 Factory Method + retained instance.** `create()` is a factory hook overridden per element; `update()` then mutates the retained product instead of recreating it. Often called Flyweight, but nothing is *shared* between call sites, so that label is wrong. *`ModifierNodeElement`* = cheap immutable descriptor and creator, compared by `equals`; *`Modifier.Node`* = the retained product, owned by the layout node, updated in place. The element never holds the node after `update()` returns.

**`SnapshotMutationPolicy`: ✅ Strategy.** An interchangeable algorithm — "does this write count as a change?" — injected at construction and swappable without touching the caller. *`MutableState`* = context; *`SnapshotMutationPolicy`* = strategy interface; *`structuralEqualityPolicy()`* (default), *`referentialEqualityPolicy()`*, *`neverEqualPolicy()`* = concrete strategies. The state owns the policy. Cross-guide: [Behavioral patterns → Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

**`Snapshot.registerApplyObserver`: ✅ Observer.** Registration returns a handle, and every apply pushes the changed-object set to all registered listeners. *Snapshot system* = subject; *`GlobalSnapshotManager`* and Compose's recomposer-side observer = observers; *`RecomposeScope`s* = the downstream invalidated by them. Push-based and one-directional: the subject never queries observers back.

**`StateRecord` version chain: 🟡 MVCC — not GoF Memento.** Each record is one committed version tagged with a snapshot id, and readers pick the newest visible one. It looks like Memento but the **caretaker role is absent** — the state object stores its own history. *`StateObject`* = owner and store; *`StateRecord`* = version node in a linked list; *`Snapshot` id* = visibility predicate. Contrast the `rememberSaveable` row, where all three Memento roles genuinely exist.

**`CompositionLocal` resolution: 🟡 Chain of Responsibility.** `.current` walks outward through nested provider scopes until a value is found — genuinely chain-shaped. It falls short of GoF because a provider never *declines* and forwards; the nearest one always wins. *`ProvidableCompositionLocal`* = request key; *`CompositionLocalProvider`* scopes = handlers in the chain; *the composition tree* = the chain structure itself. Cross-guide: [Behavioral patterns → Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

**`rememberSaveable` + `Saver`: ✅ Memento.** All three GoF roles exist and are distinct, and the externalised state is opaque to its holder. *The composable* = originator; *the `Saver`-produced value* = memento; *`SaveableStateRegistry` → `Bundle`* = caretaker, which stores the memento without understanding it.

**`remember(key)`: ✅ Memoization.** A pure computation is cached against a key and recomputed only when the key changes. *`SlotTable` slot* = cache store; *call position + explicit keys* = composite cache key; *the calculation lambda* = the memoized function. The cache's lifetime is the group's, so leaving the composition evicts it.

**`derivedStateOf`: ✅ Lazy computed property (Observer variant).** The value is recomputed on demand from tracked inputs and only propagates when the *output* changes. *`DerivedState`* = the computed cell; *its dependency set* = the recorded input `StateObject`s; *downstream `RecomposeScope`s* = subscribers. Dependencies flow in, notifications flow out — the inputs never learn about the derived state.

**`Recomposer` + `MonotonicFrameClock`: 🟡 Template Method + Scheduler.** `withFrameNanos` fixes the frame-tick skeleton while the recomposer supplies the compose/apply/dispatch steps. The GoF "subclass overrides a step" mechanic is replaced by suspension, hence 🟡. *`MonotonicFrameClock`* = the tick source (Android-backed by `Choreographer`); *`Recomposer`* = the scheduler consuming ticks; *invalid `RecomposeScope`s* = the work queue. The clock is injected via `CoroutineContext`, which is what makes tests deterministic.

**`AndroidView(factory, update)`: ✅ Factory Method + Adapter.** `factory` is a creation hook the caller supplies and the framework invokes once; `update` translates declarative state onto an incompatible imperative interface. *`AndroidView`* = client/framework; *`factory`* = factory method; *`update`* = the adapter; *the `View`* = adaptee; *Compose state* = target interface. `AndroidView` owns the `View` for the group's lifetime and disposes it via `onRelease`. Cross-guide: [Creational patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md).

**`SlotTable`: ✅ Gap buffer — a data structure, not a design pattern.** Two flat arrays plus a movable hole, giving O(1) amortised edits at the cursor. Naming it as a "pattern" is a category error. *`groups` `IntArray`* = structural metadata; *`slots` `Array<Any?>`* = remembered values; *the gap* = the insertion point; *`Anchor`* = a gap-stable handle. Emacs uses the same structure for text. (An experimental linked version exists; see the SlotTable section.)

**`CompositionLocal` as "DI": 🔴 Not dependency injection.** Dependencies are neither declared in signatures nor verified at build time, and the graph cannot be validated — that is service location, scoped to a subtree. Hilt/Dagger remain the DI mechanism; `CompositionLocal` is for ambient *environment* (theme, density, layout direction), not for wiring collaborators.

**Composable functions as "Builder": 🔴 Not GoF Builder.** There is no builder object accumulating parts and no terminal `build()` call. Composables emit into a runtime-owned tree through a hidden `Composer` parameter; the caller never holds a partially-constructed product.

**`remember` as "Singleton": 🔴 Not a Singleton.** It guarantees *per-call-site* identity, not global uniqueness. Two call sites produce two independent values — the exact opposite of Singleton's single shared instance. `remember` is closest to a scoped cache.

---

## 🎤 Senior-level questions

1. **Why did Compose need a compiler plugin at all? Why not a pure library?**
   Skipping decisions must run for every node of every frame inside a 16.7 ms budget, so they
   have to compile to branches on integers. Only the compiler knows each call site's static
   position (for `SlotTable` identity) and each parameter's inferred stability (for the
   comparison rule). A library would need reflection or a virtual `shouldUpdate()` call per node,
   both far too expensive. The consequence is that Compose's correctness now depends on compiler
   contracts — stability, positional identity — that are invisible in your source.

2. **Walk me through what happens between `count++` in a click handler and the pixel changing.**
   The write consults the mutation policy; if the value differs it creates a `StateRecord` in the
   current snapshot. The snapshot applies (immediately for the global snapshot, at `apply()` for
   an explicit one) and apply observers receive the changed state object. Compose looks up which
   `RecomposeScope`s read it and marks them invalid — cheap and synchronous. The `Recomposer`,
   suspended in `withFrameNanos` on the `Choreographer`-backed clock, wakes on the next vsync,
   re-runs the invalidated scopes (skipping children whose parameters compare equal), and applies
   the resulting changes to the `LayoutNode` tree. Then layout and draw run for whatever was
   actually invalidated. Note the deliberate one-frame gap between write and pixel.

3. **Why is `key()` a correctness feature rather than an optimisation?**
   `remember` is keyed by position in the `SlotTable`, not by your data. When a list inserts at
   the front, every later call site reaches a slot that belonged to a *different* item, so the
   runtime hands each row its neighbour's remembered state. The bug is visible as "the wrong row
   is expanded", not as slowness. `key(item.id)` folds the identity into the group key so the
   runtime can move the group with the item. The performance benefit — not rebuilding moved rows
   — is a side effect.

4. **`List<T>` is unstable even when `T` is `@Immutable`. Why, and what do you actually do?**
   `kotlin.collections.List` is a *read-only interface*, not an immutable type; the instance may
   be an `ArrayList` someone else still mutates, so `equals()` is not a trustworthy change
   signal. Under strong skipping an unstable parameter is compared with `===`, so the first thing to do is
   pass the *same list object*: build it in the ViewModel or in `remember(source)`, not in the
   composable body. If a data source keeps rebuilding a *small* list with equal contents, use
   `ImmutableList`, which is stable and compared with `==`. For large lists that comparison visits
   every element on each pass and can cost more than recomposing, so measure first. The same warning
   applies to `@Immutable` on a class that holds a list and to listing `kotlin.collections.*` in the
   stability configuration.

5. **Why can snapshot state be written from a background thread when the UI is single-threaded?**
   Each state keeps several versions, called records, tagged with the snapshot that wrote them. A
   composition runs in its own snapshot and takes the newest record visible to it, so it never sees a
   half-written value and never waits for the writer. A write inside a mutable snapshot stays hidden
   until `apply()`; a plain write goes to the global snapshot, and Compose is told about it before the
   next frame. What this does
   *not* give you is atomicity across several writes — for that you need one
   `Snapshot.withMutableSnapshot { }` around all of them — nor any relationship to your database
   transactions.

6. **`staticCompositionLocalOf` versus `compositionLocalOf` — which is cheaper, and when?**
   The question is deliberately ambiguous, which is the point. Static is cheaper to **read**
   because reads are not tracked; it is far more expensive to **change** because, with no reader
   records, the runtime must recompose the provider's entire content subtree. Dynamic pays small
   per-read bookkeeping and invalidates only actual readers. So: choose on change frequency.
   Static for `LocalContext` and an image loader; dynamic for anything that toggles while the
   screen is visible.

7. **Why must composables be idempotent, side-effect-free and order-independent?**
   Because the runtime reserves the right to skip a body, restart it, discard a whole composition
   before applying it, and execute independent siblings in any order or in parallel (lazy
   subcomposition and `movableContentOf` already do unusual things here). An `analytics.log()` in
   a body therefore fires an unpredictable number of times; a counter incremented across siblings
   produces unpredictable values; a network call in a discarded composition cannot be undone.
   These are not style rules — they are the preconditions that make skipping sound.

8. **Production bug: a form's "Save" button flickers enabled/disabled while the user types, and the
   whole form recomposes per keystroke. Diagnose it.**
   The validity expression is being evaluated in the parent composable, so the parent's
   `RecomposeScope` reads every field's state and restarts on each keystroke, recomposing all
   children including the button. Two fixes, applied together: compute validity in `remember { computedStateOf { … } }`
   (`derivedStateOf` before 1.13) so readers run only when the boolean flips,
   and push the text-field state reads down into the individual field composables so the parent
   scope stops reading them at all. If the button really flickers while the input stays valid, look
   for something else: validation that is asynchronous and briefly reports "invalid". Confirm with Layout Inspector: the parent's recomposition
   count should stop climbing.

9. **Production bug: Compose content inside a Fragment loses its scroll position and expanded rows
   after the user pages away and back. Nothing crashes. Where do you look?**
   At `ViewCompositionStrategy`. The default ends the Composition when the `ComposeView` leaves the
   window. A Fragment's view can be detached and attached again while it is still alive, and each time
   everything held in `remember` is lost. Set `DisposeOnViewTreeLifecycleDestroyed` in `onCreateView`,
   so that the Composition ends when the Fragment's *view* is destroyed. Then ask which of the lost
   values should have been `rememberSaveable` anyway, because they must also survive the view being
   destroyed for real. A retained `ComposeView` in LeakCanary is a different bug, usually a binding
   field that `onDestroyView()` did not clear.

10. **Production bug: a `LaunchedEffect` keeps invoking a stale `onResult` callback after the
    parent passed a new one. What happened and what are the two possible fixes?**
    The effect was keyed so that it does not restart when the callback changes — usually
    `LaunchedEffect(Unit)` — so the coroutine still holds the lambda instance captured at launch.
    The fix depends on intent. If the work should restart for the new callback, add the real
    semantic input to the keys. If the work must keep running and merely call the newest callback
    (a subscription, a timer, an autosave loop), wrap it in `rememberUpdatedState` and call the
    delegate inside the coroutine. Choosing "add the lambda to the keys" restarts the coroutine on
    every recomposition and is almost always wrong.

11. **What exactly changed with strong skipping, and what problem does it *not* solve?**
    Since Kotlin 2.0.20 it is on by default: all restartable composables become skippable
    regardless of parameter stability, unstable parameters are compared with `===`, stable ones
    with `equals()`, and every lambda in a composable is auto-`remember`ed keyed by its captures.
    That removes the old cliff where one `List` parameter made a whole function unskippable. It
    does **not** fix upstream instance churn: a repository allocating a new list per emission
    still fails `===`. And it slightly *increases* the risk of the opposite bug — a reused mutable
    instance mutated in place now compares equal and gets skipped, showing stale UI.

12. **When is `derivedStateOf` wrong, and when is omitting it wrong?**
    (Since 1.13, read "`computedStateOf`, or `derivedStateOf` when the calculation is heavy".)
    It is wrong when the output changes as often as the inputs (`"$first $last"` from two fields):
    you pay an object, a dependency set and an equality check for zero avoided invalidations —
    `remember(inputs)` is the right tool. It is wrong again if you forget the enclosing `remember`,
    which discards the cache each recomposition. Omitting it is wrong when a high-frequency
    snapshot input feeds a low-frequency output — scroll position → "show FAB", six text fields →
    "form valid" — where it converts hundreds of invalidations into one or two.

13. **Why does `Modifier.offset { }` outperform `Modifier.offset(x, y)` during a scroll, and when
    does the trick stop working?**
    Compose tracks which *phase* a state read occurred in and invalidates only from that phase
    onward. The value overload reads the offset during composition, so every pixel of scroll
    recomposes the composable and then re-lays-out and re-draws it. The lambda overload reads
    during layout, so composition is skipped and only placement re-runs; `graphicsLayer { }` goes
    one further and defers to the layer/draw stage. It stops working the moment the same state is
    *also* read in the composable body — one stray read reinstates the full pipeline. Passing the
    value as `() -> Float` instead of `Float` is the general form of the technique.

14. **Why is `Modifier.Node` preferred to `Modifier.composed { }`?**
    `composed {}` runs *composable* code to produce a modifier, so it can never be skipped
    (composables returning values are not skippable), can never be hoisted out of composition,
    and allocates per recomposition.
    `Modifier.Node` splits a cheap immutable description (`ModifierNodeElement`, compared by
    `equals`) from a retained node updated in place via `update()`, implementing only the phase
    interfaces it needs. The price is more code, which is why chaining existing modifiers remains
    the right answer when it suffices.

15. **Compose has no double-taxation problem like nested weighted `LinearLayout`. Why not, and
    what is the escape hatch?**
    The layout contract permits a node to measure each child exactly once, so a single top-down
    pass sizes and places the tree without the classic repeated double-measure cascade from
    weighted View hierarchies. Layouts that genuinely need more information must opt in visibly: `IntrinsicSize` asks
    a bounded extra question, `BoxWithConstraints` and `SubcomposeLayout` defer composition into
    the layout phase. The trade-off is that those tools are noticeably more expensive and break
    the clean phase ordering — which is exactly why they are opt-in rather than the default.

---

## ✅ Best practices checklist

- [ ] 🔴 Treat every composable body as idempotent and side-effect-free; analytics, logging,
      navigation and I/O belong in effects, callbacks or the ViewModel.
- [ ] 🔴 Never write snapshot state from a composable body. Write from event callbacks,
      `SideEffect`, or a coroutine started by an effect.
- [ ] 🔴 Supply stable `key(...)` / `items(key = { it.id })` for any collection that can insert,
      remove or reorder — before you notice a bug, not after.
- [ ] 🔴 Never wrap a mutable collection in `mutableStateOf` and mutate it in place. Use
      `mutableStateListOf`, or assign a new (ideally persistent) collection.
- [ ] 🔴 Give every `LaunchedEffect` keys derived from its **semantic inputs**. `LaunchedEffect(Unit)`
      must mean "genuinely once per entry", and should be justified in review.
- [ ] 🔴 Pair every registration in a `DisposableEffect` with its inverse in `onDispose`. An empty
      `onDispose { }` is a bug, not a formality.
- [ ] 🔴 Set `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed` on every `ComposeView`
      inside a Fragment's view.
- [ ] 🔴 Keep `rememberSaveable` payloads small and `Bundle`-compatible — ids, offsets, draft text.
      Never bitmaps, parsed responses or lists of domain objects.
- [ ] 🔴 Do not annotate a type `@Stable` or `@Immutable` unless you own and can guarantee its
      mutation contract. These are unchecked assertions.
- [ ] 🔴 Prefer `Modifier.Node`/`ModifierNodeElement` over `Modifier.composed { }` for any new
      custom modifier with behaviour.
- [ ] 🔴 Read fast-changing state (scroll, drag, animation) in `Modifier.offset { }`,
      `graphicsLayer { }` or a draw lambda — never in the composable body of a screen.
- [ ] 🔴 Ship a Baseline Profile for any Compose app; first-run and first-scroll jank is otherwise
      substantially worse than the equivalent View screen.
- [ ] 🟠 Use `remember { computedStateOf { … } }` (1.13+) or `derivedStateOf` only when the inputs change
      more often than the output. Choose `derivedStateOf` when the calculation itself is heavy.
- [ ] 🟠 Hoist state to the **lowest common ancestor** of its readers and writers — often a parent
      composable, not automatically the ViewModel.
- [ ] 🟠 Model UI state with `val`s only, and keep passing the *same* list object while its contents are
      unchanged. Use `ImmutableList` for small lists; measure before using it for large ones.
- [ ] 🟠 Group writes that must be seen together in one `Snapshot.withMutableSnapshot { }`, and
      decide explicitly what to do on conflict.
- [ ] 🟠 Choose `staticCompositionLocalOf` only for values that effectively never change; use
      `compositionLocalOf` for anything that can change while a screen is visible.
- [ ] 🟠 Keep screen business state out of `CompositionLocal`; pass it as parameters so the
      dependency is visible in the signature and previewable.
- [ ] 🟠 Use `collectAsStateWithLifecycle()` rather than `collectAsState()` for anything backed by
      a cold or expensive upstream.
- [ ] 🟠 Accept `modifier: Modifier = Modifier` in every public composable and apply it to the
      first UI-emitting child.
- [ ] 🟠 Hoist static modifier chains to top-level `val`s when they are used inside list items.
- [ ] 🟠 Apply the Compose compiler plugin to pure-Kotlin modules whose types are used as
      composable parameters, so stability can actually be inferred.
- [ ] 🟠 Enable compiler reports in CI and treat a hot-path composable turning unskippable as a
      regression worth a comment.
- [ ] 🟠 Prefer a Compose-native `LazyColumn` to `RecyclerView` + N `ComposeView`s; use the
      `AndroidView` reuse overload with `onReset` when a `View` really must live in a lazy list.
- [ ] 🟠 Verify state restoration with `StateRestorationTester` and `adb shell am kill` for any
      screen with meaningful user input.

---

## Where you are now

You can say why a composable ran again, keep a value for exactly as long as it is needed, give list rows a proper identity, choose the key of an effect, and put a fast-changing value where it does the least work. Those five skills explain most Compose bugs you will meet.

If you skipped part 3, return to the [compiler plugin](#the-compose-compiler-plugin) when a profiler shows you generated names, to the [snapshot system](#the-snapshot-system) when you write state from a background thread, and to [View interop](#view-interop) when you meet an older app.

Chapter 05 builds on this one. It covers how sizes are decided, how to find out why a frame was late, and how to make one UI fit a phone, a foldable and a desktop window.

**Previous:** [← 03 · Coroutines & Flow](03-coroutines-and-flow.md) · **Index:** [README](README.md) · **Next:** [05 · Compose UI, Performance & Adaptive Design →](05-compose-ui-performance-and-adaptive.md)
