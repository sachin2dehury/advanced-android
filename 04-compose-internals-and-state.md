# 04 · Jetpack Compose Internals & State

> Compose is not "XML with nicer syntax". It is a general-purpose, tree-shaped, **restartable
> execution runtime** (`androidx.compose.runtime`) that knows nothing about Android, with a UI
> library (`androidx.compose.ui`) bolted on top. Nearly every confusing Compose bug — state
> attached to the wrong list row, an effect that never restarts, a screen recomposing 60× a
> second — is a *runtime-semantics* bug, not a UI bug. This chapter is about the runtime.

**In this chapter:**
[What Compose solves](#what-compose-solves) · [Compiler plugin](#the-compose-compiler-plugin) · [SlotTable](#the-slottable) · [Composition & recomposition](#composition--recomposition) · [Snapshot system](#the-snapshot-system) · [derivedStateOf](#derivedstateof) · [State APIs](#state-apis) · [Side effects](#side-effects) · [CompositionLocal](#compositionlocal) · [Stability & skipping](#stability--skipping) · [Three phases](#the-three-phases) · [Modifiers](#modifiers) · [View interop](#view-interop) · [Definitions](#precise-definitions) · [Reference index](#reference-index) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine a **live theatre director's prompt book** (the `SlotTable`) vs. **building a physical movie set out of bricks** (the legacy Android `View` system). In the old View system, `LayoutInflater` built heavy physical props (`TextView`, `Button`) once, and whenever the story changed you had to walk onto the stage and manually repaint each prop (`textView.setText(...)`)—if you forgot to wipe a prop when recycling a row, yesterday's paint stayed on screen. In Compose, your `@Composable` functions are **stage directions** read top-to-bottom. As the director reads the script, they jot notes into numbered margins of the prompt book (`SlotTable` slots). When a single line of dialogue (`MutableState`) changes, the director doesn't rebuild the theatre or re-read the whole script—they flip straight to the exact page (`RecomposeScope`) that read that line, check whether the actors' cues (`$changed` bitmask) actually changed, and skip every unchanged scene in $O(1)$ time.

### Compass: How to read this chapter if you're new

| Concept | Plain-English Role | The #1 Question It Answers |
|---|---|---|
| **Compose Compiler Plugin** | Rewrites `@Composable` functions to accept a hidden `Composer` cursor and `$changed` bitmask. | *"How does a plain Kotlin function know whether it can skip running its body?"* |
| **`SlotTable` (Gap Buffer)** | Two flat arrays (`groups` + `slots`) with a sliding empty gap that stores `remember`ed values by call position. | *"Why does inserting an item at the top of a list without `key()` attach the wrong state to every row below it?"* |
| **Snapshot System (MVCC)** | Versioned state records (`StateRecord`) that track which `RecomposeScope` read which variable. | *"How can a background thread update state safely while the UI thread is mid-frame?"* |
| **Side Effects (`LaunchedEffect`, etc.)** | Lifecycle-bound escape hatches that run *after* composition commits. | *"Why must I never fire a network call or analytics event directly inside a `@Composable` body?"* |
| **Three Phases (`Composition → Layout → Drawing`)** | The per-frame pipeline where reading state later skips earlier work. | *"Why does `Modifier.offset { }` run at 120 Hz without recomposing a single widget?"* |

---

## Precise definitions

Compose vocabulary is routinely used loosely, and the loose usage is the source of the bugs.
These are the distinctions that matter in review and in interviews.

| Term | Precise meaning | Not the same as |
|---|---|---|
| **Composition** | **Plain English:** The runtime's saved memory of your UI tree and every `remember`ed value inside it. Formally, the runtime's persistent, tree-shaped record of *which* composables ran, in what nesting, plus every value they remembered. Physically it is a `SlotTable`. | The act of running composables — that is *composing*. |
| **Initial composition** | **Plain English:** The very first pass that builds the `SlotTable` from scratch for a screen or subtree. Formally, the first execution that populates the `SlotTable` for a subtree. | Recomposition, which only *updates* an existing `SlotTable`. |
| **Recomposition** | **Plain English:** Re-running only the `@Composable` functions whose state inputs changed so the `SlotTable` stays up to date. Formally, re-executing a subset of composable bodies to update an existing Composition. Costs CPU. | Redrawing. A recomposition may produce zero layout or draw work. |
| **Invalidation** | **Plain English:** Raising a cheap flag on a composable scope the instant a state value it read is written. Formally, *marking* a `RecomposeScope` dirty because state it read changed. Nearly free, happens at write time, synchronously. | Recomposition, which happens later, batched, on the next frame. Many invalidations can collapse into one recomposition — or into none if the scope left the Composition. |
| **Composition (phase)** | **Plain English:** Step 1 of a frame—running `@Composable` functions to decide *what* UI nodes exist. Formally, deciding **what** UI exists: runs your `@Composable` bodies, emits/updates `LayoutNode`s. | Layout. Emitting a node is not measuring it. |
| **Layout (phase)** | **Plain English:** Step 2 of a frame—measuring every node's width/height and placing it at `(x, y)`. Formally, deciding **where**: one measure + place pass over the node tree. | Composition. `Modifier.offset { }` changes layout without recomposing. |
| **Drawing (phase)** | **Plain English:** Step 3 of a frame—issuing canvas drawing commands (`drawRect`, `drawText`) to render pixels. Formally, deciding **how it renders**: recording draw commands into a canvas / render node. | Layout. `graphicsLayer { alpha = … }` changes drawing without re-measuring. |
| **Stable** | **Plain English:** A promise that Compose will be notified if the object ever changes, and that `equals()` can be trusted to decide whether to skip. Formally, a compiler/runtime *contract*: the type may be mutable, but **if a public property changes, the Compose runtime will be notified**, and `equals()` is a trustworthy change signal. `MutableState` is the canonical stable-but-mutable type. | Immutable. Stable does **not** mean unchanging. |
| **Immutable** | **Plain English:** A rock-solid guarantee that nothing inside the object can ever change after it is constructed. Formally, the stronger contract: no public property can *ever* change after construction and all methods are referentially transparent. Implies stable. | Stable. Every immutable type is stable; most stable types are not immutable. |
| **Skippable** | **Plain English:** A composable the runtime is allowed to bypass completely when its inputs haven't changed. Formally, the compiler generated a parameter comparison, so the runtime *may* skip the body when arguments compare equal. | Restartable. |
| **Restartable** | **Plain English:** A composable that acts as a checkpoint where recomposition can begin directly without re-running its parent. Formally, the function has its own `RecomposeScope`, so recomposition can *start* at it rather than at its parent. | Skippable. A function can be one, both, or neither. |
| **Positional memoization** | **Plain English:** Remembering values based on *which line and loop index* called `remember`, rather than by variable name. Formally, `remember` is keyed by **where the call is in the tree**, not by variable name or by the data. Two calls at two call sites are two independent memories; the same call site reached with different data reuses the same memory. | Caching by value. This is why `key()` exists. |
| **Snapshot** | **Plain English:** A freeze-frame view of all Compose state variables so one thread never sees half-updated data from another thread. Formally, an isolated, internally consistent view of all snapshot state, identified by an integer id. Reads see one coherent version even while other threads write. | A copy of your data. Nothing is deep-copied; only changed `StateRecord`s are allocated. |

---

## What Compose solves

### 1 · In one line
Compose deletes the *mutable, self-owning widget* — the thing you had to keep manually in sync
with your model — and replaces it with a function the runtime re-executes, so the sync problem
moves out of your code and into the framework.

### 2 · The problem it solves
`android.view` shipped in 2008 and its design assumptions never changed. Concretely:

| View-system failure | What it actually cost you |
|---|---|
| **Imperative mutation + `findViewById`** | An unchecked, `O(depth)` tree walk returning `View`. Nothing proved the id existed in the *currently inflated* variant, so a `layout-land/` file missing one `TextView` produced a `NullPointerException` at runtime, not at compile time. ViewBinding (2019) fixed type and nullability — it did not fix mutation. |
| **Two sources of truth** | `TextView` owns a `CharSequence`; your ViewModel owns another. They drift after restore, after a partial `bind()`, after a recycled row is reused. Every `onBindViewHolder` had to write **every** field, because any field you forgot still showed the previous item's pixels. |
| **Deep inheritance** | `View` carries background, padding, scroll, layout params, focus, drawable state, touch delegate, accessibility delegate and animation fields whether or not you use them — every node pays. Customisation meant subclassing, so "clickable + rounded corners" was a class, not a composition. `ViewGroup` added child management on top. |
| **XML inflation cost** | `LayoutInflater` parses compiled binary XML, instantiates each tag (reflectively unless a `LayoutInflater.Factory2` intercepts), then resolves attributes through `TypedArray` — all on the main thread, once per Activity, Fragment, dialog and *view type*. `ViewStub` and `AsyncLayoutInflater` existed purely to dodge this bill. |
| **Adapter boilerplate** | A list needed `Adapter` + `ViewHolder` + `getItemViewType` + `DiffUtil.ItemCallback` + `ListAdapter`, and the payload of that ceremony was the bind function — the exact place the two-sources-of-truth bug lives. |
| **Custom-view difficulty** | `onMeasure` with bit-packed `MeasureSpec` ints, `onLayout`, `onDraw` with hand-pooled `Paint`, `onSaveInstanceState`/`BaseSavedState`, `declare-styleable` + `obtainStyledAttributes()` + `recycle()`, RTL through `onRtlPropertiesChanged`, accessibility through `ExploreByTouchHelper`. Getting all six right was a specialism. |
| **Multi-pass measurement** | Nested weighted `LinearLayout` measures children twice per level, so work multiplies with nesting depth and repeated parent/child remeasurement becomes expensive fast. `ConstraintLayout` was created largely to flatten hierarchies away from this. |

### 3 · Why it was designed this way
The forcing constraint is the **frame budget** (16.6 ms at 60 Hz, 8.3 ms at 120 Hz). A naive
declarative UI re-runs the whole tree every frame — impossible on a phone. So Compose had to
buy back the cost with *fine-grained skipping*, and fine-grained skipping needs three things
the language does not provide:

1. Generated comparison and skip code at every call → a **compiler plugin**.
2. A way to say "this is the *same* call as last frame" without object identity → **positional
   memoization** in a `SlotTable`.
3. A way to know *which* code depends on *which* data → **observable snapshot state**.

Every strange thing about Compose — hidden parameters, `key()`, stability rules, effect keys —
is a consequence of one of those three. The trade-off accepted: you lose the ability to hold a
handle to a widget and poke it, and you gain automatic consistency.

### 4 · 🏗️ How it works internally
The stack is deliberately split so the interesting half is not Android-specific:

```mermaid
flowchart TD
  A["Your @Composable code"] --> B["Compose compiler plugin<br/>(ships with Kotlin)"]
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
* Declarative does not mean cheap: `items(list.sortedWith(comparator))` re-sorts on every
  recomposition, which can mean every scrolled pixel.

### 7 · 🧠 Misconceptions
* **"One composable = one View."** No — one composable typically emits zero or one `LayoutNode`.
  Many (`Box` with only a modifier, `key`, `CompositionLocalProvider`) emit none.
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

## The Compose compiler plugin

### 1 · In one line
`@Composable` is not an annotation the runtime reads — it is a **calling-convention change**:
the compiler adds a hidden `Composer` parameter and `$changed` bitmask parameters, and wraps
the body in a restart group, exactly as `suspend` adds a hidden `Continuation`.

### 2 · The problem it solves
A plain Kotlin function has no identity across calls and no memory. Without compiler help you
would need to hand-write, at every call site, the equivalent of: "look up the memory for this
call position, compare each argument with last time, decide whether to run the body, and
register a callback that can re-run just this body later." Doing that reflectively at runtime
is far too slow for a 16.6 ms budget; doing it by hand is unmaintainable.

### 3 · Why it was designed this way
Skipping decisions must be **branches on ints**, because that is the only thing cheap enough to
run for every node of every frame. The compiler is the only component that knows, statically,
each call site's position and each parameter's inferred stability, so it is the only component
that can pre-compute those bits.

> ✅ **The compiler ships with Kotlin.** Since Kotlin 2.0 the Compose compiler is part of the
> Kotlin distribution and is applied via the `org.jetbrains.kotlin.plugin.compose` Gradle
> plugin, versioned to your Kotlin version. **There is no separate `composeCompiler` *version*
> to pin, and no Kotlin↔Compose compatibility table to consult any more.** The
> `composeCompiler { }` DSL block still exists, but only for *options*
> (`reportsDestination`, `metricsDestination`, `stabilityConfigurationFile`).

### 4 · 🏗️ How it works internally
Given this source:

```kotlin
@Composable
fun Greeting(name: String, onClick: () -> Unit) {
    Text(name, Modifier.clickable { onClick() })
}
```

the plugin lowers it to roughly the following. This is **conceptual pseudo-Kotlin**, not the
literal IR — `$composer` is not a legal Kotlin identifier:

```text
fun Greeting(name: String, onClick: () -> Unit, $composer: Composer, $changed: Int) {
    $composer.startRestartGroup(0x7f0a1c3e)      // stable key derived from the call site
    var $dirty = $changed

    // Two bits per parameter:
    //   00 = unknown, must compare      01 = caller proved equal
    //   10 = caller proved changed      11 = force (uncertain / same-instance)
    if ($changed and 0b0110 == 0) {
        $dirty = $dirty or (if ($composer.changed(name)) 0b0100 else 0b0010)
    }

    if ($dirty and 0b0011 != 0b0010 || !$composer.skipping) {
        Text(name, Modifier.clickable { onClick() }, $composer, 0)   // body runs
    } else {
        $composer.skipToGroupEnd()               // O(1) cursor jump past this group
    }

    $composer.endRestartGroup()?.updateScope { next, _ ->
        Greeting(name, onClick, next, $changed or 0b0001)            // how to restart me
    }
}
```

Reading that machinery:

| Generated call | What the runtime does |
|---|---|
| `startRestartGroup(key)` | Positions the `SlotTable` cursor at this call site's group, creating it on initial composition; installs a `RecomposeScope` so this function can be restarted independently of its parent. |
| `$composer.changed(x)` | Reads the previously stored argument from a slot, compares (`equals` or `===` per stability), writes the new one back, returns whether it differed. |
| `$composer.skipping` | False during initial composition and whenever the scope was explicitly invalidated — this is what stops "all params equal" from wrongly skipping the *first* run or a `mutableStateOf`-driven restart. |
| `skipToGroupEnd()` | Advances the cursor past the whole group using the group's stored size. No diffing, no tree walk, no allocation — this is why skipping is cheap. |
| `endRestartGroup()?.updateScope { }` | Stores a lambda that can re-invoke exactly this function later. Returns `null` when nothing in the body read state, so the scope is discarded and the function becomes non-restartable in practice. |

Two annotations tune this: `@NonRestartableComposable` suppresses the restart group (correct
for tiny wrappers that always delegate, wrong for anything that reads state), and
`@ReadOnlyComposable` promises the function only *reads* the Composition and emits nothing,
letting the compiler omit group bookkeeping — this is why `MaterialTheme.colorScheme` is nearly
free to read.

> 🌍 **Real-world analogy:** Think of `$changed` and `$dirty` as an **airport security pre-check stamp**. If the caller already knows a parameter is a compile-time constant (`"Submit"`), it stamps `01` (*"Pre-checked: definitely unchanged"*) on the boarding pass so the callee doesn't even open the bag (`$composer.changed(x)` is skipped). If the caller isn't sure (`00`), the callee opens the bag, compares the item against the locker (`SlotTable` slot), and updates the stamp (`01` unchanged or `10` changed) before deciding whether to run the scene or jump straight to the exit (`skipToGroupEnd()`).

#### Step-by-Step Dry Run: `$changed` & `$dirty` Bitmask Evaluation Across 3 Frames

Suppose `Greeting(name = userName, onClick = stableClick)` is called across three frames:

| Frame & Scenario | Caller passes `$changed` | `$composer.changed(name)` Slot Check | Resulting `$dirty` Bitmask | Branch Taken (`skipping` check) | Runtime Cost |
|---|---|---|---|---|---|
| **Frame 1: Initial composition** (`userName = "Ada"`) | `0b0000` (unknown) | Writes `"Ada"` to empty slot #0 → returns `true` (changed) | `0b0100` (param 1 marked changed) | `!$composer.skipping` is `true` → **Executes body**, emits `Text("Ada")` | Allocates group + slots in `SlotTable` |
| **Frame 2: Parent recomposes, same `"Ada"`** | `0b0000` (unknown) | Compares `"Ada" == "Ada"` in slot #0 → returns `false` (equal) | `0b0010` (all params proven equal) | `$dirty == 0b0010 && $composer.skipping` → Calls **`skipToGroupEnd()`** | **$O(1)$ cursor jump**; zero child execution |
| **Frame 3: Parent recomposes, new `"Grace"`** | `0b0000` (unknown) | Compares `"Grace" == "Ada"` in slot #0 → overwrites slot with `"Grace"`, returns `true` | `0b0100` (param 1 changed) | `$dirty != 0b0010` → **Executes body**, updates `Text("Grace")` | Re-runs `Greeting` body only |

### 5 · Example
The bitmask is why *how you pass a lambda* changes measured performance:

```kotlin
// 🔴 Pre-2.0.20 (or with @DontMemoize): a fresh lambda every recomposition means
// `onClick` always compares as changed, so the child can never skip.
@Composable
fun BadRow(item: CartItem, viewModel: CartViewModel) {
    ItemRow(item = item, onRemove = { viewModel.remove(item.id) })
}

// 🟢 Explicit and version-independent: the lambda instance is stable while `item.id` is.
@Composable
fun GoodRow(item: CartItem, viewModel: CartViewModel) {
    val onRemove = remember(item.id) { { viewModel.remove(item.id) } }
    ItemRow(item = item, onRemove = onRemove)
}
```

With strong skipping (default since Kotlin 2.0.20) the compiler applies that `remember` for
you, keyed by the lambda's captures. Writing it explicitly still helps when you need to control
the key, or when the capture is an unstable object that would otherwise be compared by identity.

### 6 · ⚠️ Caveats & gotchas
* **Conditional call sites shift group keys.** Wrapping a composable in a new `if` or moving it
  into a different lambda changes its position, so its `remember`ed state is discarded. This is
  intended behaviour, and it surprises people during refactors.
* **`@Composable` is viral.** It propagates up the call chain like `suspend`, and cannot be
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
| Runtime speed | Skip decisions are int-mask branches, no reflection | The masks must be threaded through every call, so every composable gains 2 parameters |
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

## The SlotTable

### 1 · In one line
The `SlotTable` is a **gap buffer** — two flat arrays plus a movable hole — that stores the
Composition as groups and slots, giving O(1) amortised writes at the cursor and making
`remember` nothing more than "read the slot under the cursor".

### 2 · The problem it solves
The runtime needs to answer, thousands of times per frame: *"for this call, what did I store
last time?"* A `HashMap` keyed by something would cost hashing and allocation per lookup and
would need a key that survives recomposition. A tree of objects would cost pointer chasing and
per-node allocation. Neither fits a frame budget where composition is only one of three phases.

### 3 · Why it was designed this way
Composition is overwhelmingly **sequential**: the runtime walks the same call sites in the same
order almost every frame, and *changes cluster* — an insert happens at one place, not everywhere.
That is precisely the access pattern text editors have, and a gap buffer is the classic answer:
keep the free space where the cursor is, so the common case (append/overwrite at the cursor) is
a plain array write with no shifting and no allocation. The rare case (insert elsewhere) pays a
single `System.arraycopy` to move the gap.

### 4 · 🏗️ How it works internally
Two parallel arrays back the table (names follow the AOSP `SlotTable.kt` implementation):

| Structure | Contents |
|---|---|
| **Groups array** (`IntArray`) | Fixed-width records per group: a **key** (the compiler-generated call-site hash, optionally combined with a `key()` value), flags, the number of slots the group owns, the number of child groups, and a parent pointer. Integers only — no boxing. |
| **Slots array** (`Array<Any?>`) | The actual remembered values, `State` objects, `RememberObserver`s and node references, laid out contiguously per group. |
| **Gap** (`gapStart`, `gapLen`) | A contiguous free region kept at the write cursor. Writing at the cursor consumes gap; inserting elsewhere `arraycopy`s the gap into position first. |
| **Anchors** | Stable handles into the table that survive gap moves, because they track the group rather than a raw index. Effects, `RecomposeScope`s and `movableContentOf` rely on anchors to remain valid after items shift. |

A read-only `SlotReader` and a mutating `SlotWriter` are opened around composition; only one
writer may be open at a time, which is why writing state during composition is hazardous.

**`remember` in terms of this:** `remember { X }` compiles to *"enter group; if this group
already has a slot value, return it; otherwise evaluate `X`, write it into the slot"*. There is
no map and no key derived from your data — **identity is position**.

**Why `key()` matters — walk an insert into the middle.** Start with rows `A, B, C`, each with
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

The keys all matched because they are the *same call site*, so the runtime had no reason to
believe anything moved. The visible bug: **the wrong row is expanded, and the expansion appears
to have jumped up one position.**

With `key(item.id) { … }` the compiler folds the id into the group key:

```text
iteration 0 → key "A" == stored "A" → reuse                            ✅
iteration 1 → key "N" not found here → move gap to index 1, insert     ✅ fresh state
iteration 2 → key "B" == stored "B" (now shifted right)  → reuse       ✅
iteration 3 → key "C" == stored "C" → reuse, state=true preserved      ✅
```

The gap move is one `arraycopy` of the slots between the insertion point and the current gap —
O(m) once per recomposition, not per item — and anchors keep every moved group's effects and
`RecomposeScope`s valid. In lazy layouts the same mechanism is reached through
`items(key = { it.id })`; omitting it falls back to index identity and reproduces the bug above.

> 🌍 **Real-world analogy:** A gap buffer is like a **train with three empty flatcars coupled together right where the loading crane is standing**. As long as you load or unload cargo right under the crane (the current composition cursor), it takes zero effort. If a new shipment suddenly needs to be inserted near the front of the train (`key("N")` inserted at index 1), the crew shifts the intervening cars once (`System.arraycopy`) so the empty flatcars sit at index 1, drops the new container in, and every existing container keeps its original shipping label (`Anchor`).

#### Step-by-Step State Trace: `SlotTable` Gap Buffer During Initial Composition vs. Keyed Insert

| Step | Event | Cursor `currentGroup` | `groups` Array (Keys & Sizes) | `slots` Array (`gapStart..gapEnd` = `_`) | `Anchor` for Item `"C"` |
|---|---|---|---|---|---|
| **1. Initial Composition** | Compose `["A", "B", "C"]` (`C` is expanded) | `3` (end of list) | `[g("A"), g("B"), g("C"), _, _]` | `[false, false, true, _, _]` (`gapStart = 3, gapLen = 2`) | Points to index `2` (`slots[2] = true`) |
| **2. Recompose (`["A", "N", "B", "C"]`) — Step A** | Visit index 0: key `"A"` matches `groups[0]` | `1` | `[g("A"), g("B"), g("C"), _, _]` | `[false, false, true, _, _]` (gap unchanged) | Points to index `2` |
| **3. Recompose — Step B (Gap Shift)** | Visit index 1: key `"N"` ≠ `groups[1]` (`"B"`). Runtime moves gap to index 1 via `arraycopy` | `1` | `[g("A"), _, _, g("B"), g("C")]` | `[false, _, _, false, true]` (`gapStart = 1, gapLen = 2`) | Updated to index `4` (`gapStart + gapLen`) |
| **4. Recompose — Step C (Insert `"N"`)** | Write new group `g("N")` into the first gap slot | `2` | `[g("A"), g("N"), _, g("B"), g("C")]` | `[false, false, _, false, true]` (`gapStart = 2, gapLen = 1`) | Still points to index `4` (`slots[4] = true`) |
| **5. Recompose — Step D (`"B"` and `"C"`)** | Visit indices 2 & 3: keys `"B"` and `"C"` match shifted groups; parameters equal → skip! | `4` (done) | `[g("A"), g("N"), _, g("B"), g("C")]` | `[false, false, _, false, true]` | `"C"` retains `true` (expanded!) without losing state |

### 5 · Example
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

### 6 · ⚠️ Caveats & gotchas
* **Keys must be unique within their parent and stable across recompositions.** Duplicate keys
  in a lazy list throw at runtime; `hashCode()` of a mutable object as a key silently breaks.
* **Keys must be `Bundle`-saveable in lazy layouts**, because they participate in saved state
  for item-level `rememberSaveable`. An arbitrary object key can fail on restore.
* `remember` inside a `for` loop *without* `key` is not a bug by itself — it is only a bug when
  the collection can insert, delete or reorder. Append-only lists are safe, which is why this
  bug reliably ships and then appears months later.
* Reading a slot is cheap; **retaining a slot is not**. Everything remembered in a subtree stays
  alive for the lifetime of that subtree's groups, so a `remember { Bitmap… }` high in the tree
  is a long-lived retention.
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
* **"Gap buffer means inserts are always O(1)."** Inserts at the cursor are amortised O(1);
  inserts far from the current gap pay one `arraycopy`.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Lookup speed | Array indexing at a cursor; no hashing, no pointer chasing | Only fast for *sequential* access — random access is not the design point |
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
Layout Inspector's recomposition/skip counters show the symptom (items recomposing on an insert
that should have moved them). To confirm identity is the cause, put a
`DisposableEffect(Unit) { onDispose { Log.d("slot", "row ${item.id} left composition") } }`
inside the item: with correct keys an insert disposes nothing, with broken keys you will see
every row below the insertion point dispose and re-enter.

### 11 · 📚 References
- [Lists and grids — `items(key = )` and lazy item identity](https://developer.android.com/develop/ui/compose/lists)
- [Compose performance best practices — why lazy layout keys change recomposition behaviour](https://developer.android.com/develop/ui/compose/performance/bestpractices)
- AOSP `androidx-main`: `compose/runtime/runtime/src/commonMain/kotlin/androidx/compose/runtime/SlotTable.kt` is the authoritative gap-buffer implementation (cs.android.com).

---

## Composition & recomposition

### 1 · In one line
The `Recomposer` is a coroutine-driven scheduler that collects snapshot **invalidations**,
waits for a frame through `MonotonicFrameClock.withFrameNanos`, and re-runs only the
`RecomposeScope`s that were marked dirty.

### 2 · The problem it solves
State can change at any moment, from any thread, many times per frame — a Flow emitting, an
animation ticking, a touch handler firing. Recomposing synchronously on every write would
recompose the same screen dozens of times per frame and would let a background thread mutate the
UI tree mid-layout. Something must *batch* the writes to the frame boundary and *order* the work.

### 3 · Why it was designed this way
The design decision is that **recomposition is scheduled, not immediate**. The pipeline is:
write → invalidate (cheap, synchronous) → await frame → recompose (expensive, batched). Coupling
it to `withFrameNanos` rather than a timer means Compose does exactly one composition pass per
*displayed* frame and none at all when nothing is on screen — a paused Activity's `Recomposer`
simply never gets a frame. The price is that reading state immediately after writing it in the
same frame gives you the new value from the snapshot, but the UI has not been updated yet.

### 4 · 🏗️ How it works internally
```mermaid
flowchart TD
  W["state.value = x<br/>(any thread)"] --> P{"policy says<br/>equivalent?"}
  P -- yes --> STOP["no-op"]
  P -- no --> R["new StateRecord in snapshot<br/>+ snapshot apply"]
  R --> O["apply observer:<br/>invalidate reader RecomposeScopes"]
  O --> F["Recomposer awaits<br/>withFrameNanos on Choreographer"]
  F --> D{"scope still<br/>in composition?"}
  D -- no --> DROP["discard"]
  D -- yes --> E["run updateScope lambda"]
  E --> S{"params equal &&<br/>composer.skipping?"}
  S -- yes --> K["skipToGroupEnd()"]
  S -- no --> B["execute body + applyChanges<br/>to LayoutNode tree"]
```

* On Android the `MonotonicFrameClock` is backed by `Choreographer`, so composition happens in
  the same vsync cadence as measure/draw.
* `RecomposeScope` is the unit of restart — one per restartable composable invocation. Reading
  `state.value` inside a composable registers *that scope*, which is why reading state as low in
  the tree as possible ("read where you use it") reduces recomposition scope size.
* A scope invalidated after it has already left the Composition is dropped, not run. This is why
  a fast navigation away during a state storm is safe.
* The runtime deliberately reserves the right to **skip, restart, reorder and run composables in
  parallel**. Recomposition normally runs on the main thread's frame clock, but `LazyColumn`
  subcomposition, `movableContentOf` and experimental parallel composition already break naive
  assumptions, and the API contract has always permitted it.

**Therefore the three composable rules are not style advice, they are correctness requirements:**

| Rule | Why the runtime requires it | What breaks if you ignore it |
|---|---|---|
| **Idempotent** | The same body may run many times for one visible frame (invalidated twice, restarted after a discarded composition). | `analytics.log("screen_view")` in a body fires 3–40× per screen. |
| **Side-effect free** | A composition may be *discarded* before it is applied — its writes must not have escaped. | Incrementing a counter or sending a network request that cannot be undone. |
| **Order-independent** | Siblings may execute in any order and possibly in parallel; only the *emitted* tree order is guaranteed. | `var index = 0` captured outside a loop and incremented inside items. |

### 5 · Example
```kotlin
// 🔴 All three rules broken at once.
@Composable
fun BrokenDashboard(repo: MetricsRepository, analytics: Analytics) {
    analytics.log("dashboard_shown")           // not idempotent — fires per recomposition
    var counter = 0                            // reset every recomposition, useless
    val metrics = runBlocking { repo.load() }  // blocks the frame; side effect in composition
    metrics.forEach { counter++; MetricRow(it, position = counter) }  // order-dependent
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

### 6 · ⚠️ Caveats & gotchas
* **Writing snapshot state from a composable body** can invalidate the scope currently being
  composed, producing an infinite recomposition loop or the runtime's "backwards write" warning.
  Write from callbacks, `SideEffect`, or `LaunchedEffect` — never from the body.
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
sections such as `Recomposer`, `recompose`, and `AndroidOwner:measure`, so you can see whether a
dropped frame was spent in composition or in layout/draw.

### 11 · 📚 References
- [Lifecycle of composables — Composition, recomposition, call-site identity](https://developer.android.com/develop/ui/compose/lifecycle)
- [Thinking in Compose — why composables must be idempotent, side-effect-free and order-independent](https://developer.android.com/develop/ui/compose/mental-model)
- AndroidX `Recomposer.kt` and `MonotonicFrameClock.kt` in `compose/runtime` (cs.android.com) for the frame-await loop.

---

## The snapshot system

### 1 · In one line
Compose state is a **multi-version concurrency control (MVCC)** system: every `mutableStateOf`
holds a linked list of `StateRecord`s tagged with the snapshot id that wrote them, so each
thread reads a coherent version while others write.

### 2 · The problem it solves
The UI must read a set of values that are *consistent with each other* — you must never render
`items.size == 3` next to "total for 4 items" because a background thread updated one field
between two reads. The classic answers are both bad: lock every read (janks the frame the moment
a background write holds the lock) or deep-copy the model per frame (allocates the world).

### 3 · Why it was designed this way
Databases solved this decades ago with MVCC, and MVCC's cost profile fits a UI perfectly:
**readers never block, and only *changed* fields allocate.** A snapshot is an integer id plus a
set of ids it must ignore; a read walks the record chain and takes the newest record the snapshot
is allowed to see. The cost of consistency is therefore proportional to how much changed, not to
the size of the model.

The deliberate trade-off: consistency is **per-state-object, not transactional across your
domain**. Applying a snapshot is not a database transaction, and a conflict is reported to you
rather than resolved for you.

### 4 · 🏗️ How it works internally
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

**Why you can mutate state from any thread.** A write never mutates a shared value in place; it
prepends a record that is invisible until apply. Readers walking the chain always land on a
committed version, so there is no torn read and no lock. The visibility hand-off happens at
apply, which is the single ordering point. So
`viewModelScope.launch(Dispatchers.IO) { uiState.isLoading = true }` is safe. What is *not* safe
is assuming a group of such writes is atomic — for that you need one snapshot around all of them.

### 5 · Example
```kotlin
class CheckoutState {
    var couponCode by mutableStateOf<String?>(null)
    var totalCents by mutableStateOf(0)
}

// 🔴 Two independent writes. A frame can land between them and render the new
// coupon next to the old total — a visibly wrong price for one frame.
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
* With the default structural policy, assigning an `equals`-equal value notifies nothing — which
  silently breaks "force refresh" semantics for value classes and data classes.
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

## `derivedStateOf`

### 1 · In one line
`derivedStateOf` inserts a caching layer between fast-changing inputs and a slow-changing output,
so downstream readers are invalidated only when the *computed result* actually changes.

### 2 · The problem it solves
Some state changes at input frequency but is consumed at semantic frequency.
`firstVisibleItemIndex` updates continuously during a fling; "should the scroll-to-top button be
visible?" changes twice in the whole gesture. Reading the raw value in composition ties the
consumer's recomposition rate to the *input*, so a 120 Hz scroll recomposes the button 120 times
a second to recompute the same boolean.

### 3 · Why it was designed this way
Compose's invalidation is intentionally coarse — "this scope read this object, mark it dirty" —
because finer tracking would cost more than it saves in the common case. `derivedStateOf` is the
opt-in escape hatch: it is itself a `State` object, so consumers can *read* it while it *reads*
its inputs under its own observer. That indirection is what allows the equality check to happen
once, centrally, instead of in every consumer.

### 4 · 🏗️ How it works internally
`derivedStateOf { }` creates a `DerivedSnapshotState<T>` that is both a `State<T>` and a snapshot
read observer. Tracing the scroll-button example end to end:

| Step | What happens | Tracked? |
|---|---|---|
| 1 | `derivedStateOf { listState.firstVisibleItemIndex > 0 }` allocates the object. The lambda has **not** run yet. | — |
| 2 | A composable reads `showButton`. The composition's read observer records **scope → derived object**. | ✅ derived object is a dependency of the scope |
| 3 | The derived object evaluates the lambda under its **own** read observer, which reads `listState.firstVisibleItemIndex`. | ✅ `firstVisibleItemIndex` is a dependency of the derived object |
| 4 | The result (`false`) is cached alongside the observed value of each dependency. | — |
| 5 | Scroll 1 px: `firstVisibleItemScrollOffset` changes, but that field was never read, so nothing is invalidated at all. | ❌ untracked read → zero work |
| 6 | Scroll past item 0: `firstVisibleItemIndex` becomes 1 → the derived object is notified and re-evaluates → `true`. | — |
| 7 | `true != false` → the derived object marks itself changed and **propagates invalidation** to the scopes from step 2. The button recomposes. | ✅ one recomposition |
| 8 | Scroll on to index 2, 3, 4… the lambda re-runs each time, the result stays `true`, **no invalidation propagates**. | ❌ zero recompositions |

The crucial asymmetry: the lambda re-runs whenever an input changes (cheap, by contract), but
*consumers* are invalidated only when the output changes (expensive). Your lambda is therefore on
the input's hot path and must be cheap and pure.

Reads that are **not** tracked: anything that is not snapshot state — a plain `var`, a value
captured into a local before the lambda, `System.currentTimeMillis()`. Such a value can change
without the derived state ever recomputing, which is a silently stale cache.

### 5 · Example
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

// 🔴 Under-use: the submit bar recomposes on every keystroke of every field.
@Composable
fun BadForm(email: String, password: String, acceptedTerms: Boolean) {
    val isValid = email.contains("@") && password.length >= 8 && acceptedTerms
    SubmitBar(enabled = isValid)
}

// 🟢 Now the submit bar recomposes only when validity flips.
@Composable
fun GoodForm(state: SignUpState) {
    val isValid by remember {
        derivedStateOf {
            state.email.contains("@") && state.password.length >= 8 && state.acceptedTerms
        }
    }
    SubmitBar(enabled = isValid)
}
```

### 6 · ⚠️ Caveats & gotchas
* **Forgetting `remember`** allocates a new derived object every recomposition, discarding the
  cache entirely. It must be `remember { derivedStateOf { … } }`.
* **Do not add keys to that `remember`** unless the *identity* of the computation changes.
  `remember(query) { derivedStateOf { … } }` throws the cache away whenever `query` changes,
  which is usually the opposite of the intent.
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
| Boolean/enum derived from scroll, drag or animation position | `remember { derivedStateOf { … } }` | Reading the scroll state directly in composition |
| Form validity derived from several text fields | `remember { derivedStateOf { … } }` | Recomposing the submit bar per keystroke |
| Expensive pure transform of ordinary parameters | `remember(a, b) { transform(a, b) }` | `derivedStateOf`, which adds tracking you do not need |
| Output changes exactly as often as its input | A plain expression | `derivedStateOf` |
| Reacting to a derived value outside composition | `snapshotFlow { derived.value }.collect { }` | Reading it once in a `LaunchedEffect` body |

### 10 · 🔍 How to observe it
Instrument both sides of the boundary and scroll:

```kotlin
@Composable
fun RecompositionCounter(tag: String) {
    val count = remember { mutableIntStateOf(0) }
    SideEffect {
        count.intValue++
        Log.d("recompose", "$tag = ${count.intValue}")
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

## State APIs

### 1 · In one line
Compose's state APIs are not interchangeable alternatives — each encodes a different **lifetime**:
recomposition (`remember`), configuration change *and* process death (`rememberSaveable`), screen
(`ViewModel`), forever (DataStore/Room).

### 2 · The problem it solves
Android destroys and recreates UI for three different reasons at three different scopes —
recomposition, configuration change, process death — and before Compose each had an unrelated
mechanism (`onSaveInstanceState`, retained Fragments, `ViewModel`, `SharedPreferences`). Choosing
wrongly produced two symmetric bug families: state that vanished on rotation, and state that
stubbornly survived when it should have been discarded.

### 3 · Why it was designed this way
Compose makes lifetime a **property of the API you call**, not of a lifecycle callback you
override. That is the whole reason several near-identical-looking functions exist: the decision is
forced at the point of declaration, where the author knows the intent, instead of being buried in
a bundle-writing callback in a different file.

### 4 · 🏗️ How it works internally
| API | Lifetime | Mechanism |
|---|---|---|
| `remember { }` | Until the call site leaves the Composition | One `SlotTable` slot |
| `remember(key) { }` | Until the key compares unequal, or the call site leaves | Slot plus stored key; on mismatch the old value is forgotten (`RememberObserver.onForgotten` fires) and the lambda re-runs |
| `mutableStateOf(v)` | A value holder — not itself remembered | `SnapshotMutableState` with a `StateRecord` chain and a mutation policy |
| `mutableStateListOf()` / `mutableStateMapOf()` | Same | `SnapshotStateList` / `SnapshotStateMap`, where **each element operation** (`add`, `remove`, `set`) is itself a snapshot write |
| `rememberSaveable { }` | Survives configuration change **and process death** | Registers with `SaveableStateRegistry`, whose contents go into the Activity's `Bundle` through saved instance state |
| `produceState(initial, keys) { }` | Composition lifetime | `remember` + `LaunchedEffect` fused: returns a `State<T>` fed by a coroutine |
| `rememberUpdatedState(v)` | Composition lifetime | A `MutableState` rewritten on every recomposition, so long-lived effects read the newest value **without restarting** |

**The `List` trap, precisely.** `mutableStateOf(mutableListOf<Task>())` creates exactly one
snapshot value: the list *reference*. Calling `list.add(task)` mutates the object behind that
reference and never assigns `.value`, so no `StateRecord` is created, no apply notification
fires, and **nothing recomposes**. The list really does contain the new item — the UI simply
never hears about it, which is why this bug reads as "my data is there but the screen is stale".
Three correct forms:

1. `val tasks = remember { mutableStateListOf<Task>() }` — element operations *are* snapshot writes.
2. `var tasks by mutableStateOf(listOf<Task>())`, then `tasks = tasks + task` — a new list is
   assigned, so the structural-equality policy sees a change.
3. `var tasks by mutableStateOf(persistentListOf<Task>())`, then `tasks = tasks.add(task)` — as
   (2), and the type is also *stable* when passed as a parameter.

**`rememberSaveable` and `Bundle` limits.** The registry's contents are written into the same
`Bundle` as `onSaveInstanceState`, which crosses a Binder transaction to `system_server`. That
buffer is roughly **1 MB per process and shared by every in-flight transaction**, so oversized
saved state throws `TransactionTooLargeException` — frequently attributed to an innocent
unrelated call. Save ids, scroll positions and draft text; never bitmaps, parsed responses or
lists of domain objects. Non-primitive types need a `Saver`:

| Saver | Use it when |
|---|---|
| `@Parcelize` on the type | The type is yours and is genuinely a small value object |
| `listSaver` | The type maps cleanly onto a positional list of saveable values |
| `mapSaver` | You want named keys so the format can evolve compatibly |
| Custom `Saver<Original, Saveable>` | Save/restore needs logic — e.g. store an id and re-resolve the object |

### 5 · Example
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

// 🟢 A custom Saver keeps a rich draft small enough for the Bundle.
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
fun ReplyEditor(threadId: String, onAutoSave: (DraftReply) -> Unit) {
    // Losing this on rotation would be a bug → saveable.
    var draft by rememberSaveable(threadId, stateSaver = DraftReplySaver) {
        mutableStateOf(DraftReply(threadId, "", emptyList()))
    }
    // Losing this on rotation is correct UX → plain remember.
    var showFormattingBar by remember { mutableStateOf(false) }

    // The autosave loop must not restart when the caller passes a new lambda.
    val latestOnAutoSave by rememberUpdatedState(onAutoSave)
    LaunchedEffect(threadId) {
        while (true) {
            delay(30_000)
            latestOnAutoSave(draft)
        }
    }

    ReplyFields(
        draft = draft,
        showFormattingBar = showFormattingBar,
        onDraftChange = { draft = it },
        onToggleFormatting = { showFormattingBar = !showFormattingBar },
    )
}
```

### 6 · ⚠️ Caveats & gotchas
* `rememberSaveable` cannot save a lambda, a `Context`, a `View`, a `Flow`, or any object with a
  non-saveable field — and it fails at *save* time, i.e. in the field rather than in your
  happy-path test.
* `mutableStateListOf` is shallow. Mutating a `var` property of an element notifies nothing;
  elements should be immutable and replaced with `list[i] = list[i].copy(...)`.
* `remember(key)` where the key is a fresh instance each recomposition (a lambda, a list literal,
  an unstable data holder) recomputes every time — the exact opposite of the intent.
* `rememberUpdatedState` does not make an effect restart-safe; it makes it *not* restart. If the
  work genuinely depends on the new value, add a key instead.
* State hoisted too high recomposes too much; hoisted too low it cannot be shared or tested. Hoist
  to the **lowest common ancestor** of all readers and writers — often a parent composable, not a
  ViewModel.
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
| Granularity | `mutableStateListOf` invalidates on each element operation | Snapshot collections carry per-element record bookkeeping and are unstable as parameters |
| Testability | Hoisted state makes composables pure functions of their parameters | Over-hoisting turns every screen into a 15-parameter function |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Losing it on rotation is a bug (draft text, selection, expanded row) | `rememberSaveable` | `remember` |
| Losing it on rotation is correct (transient banner, tooltip, one-off animation flag) | `remember` | `rememberSaveable`, which resurrects stale UI |
| Needs a coroutine scope, a repository, or sharing across screens | `ViewModel` + `StateFlow` + `collectAsStateWithLifecycle()` | Composition-scoped state |
| Collection mutated in place and rendered directly | `mutableStateListOf` | `mutableStateOf(mutableListOf())`, which is silently inert |
| Collection passed down as a parameter to other composables | `mutableStateOf(persistentListOf())` | `mutableStateListOf`, which is unstable as a parameter type |
| Long-lived effect that must call the newest callback | `rememberUpdatedState` | Adding the callback to the effect's keys |
| One suspend load feeding one `State` | `produceState(initial, key) { }` | `remember` + `LaunchedEffect` + a separate `mutableStateOf` |

### 10 · 🔍 How to observe it
Prove saved-state behaviour without waiting for a real low-memory kill:

```bash
adb shell am kill <package>                                  # process death, saved state kept
adb shell settings put global always_finish_activities 1     # activity recreation on every leave
```

In instrumentation tests, `StateRestorationTester` (from `androidx.compose.ui:ui-test-junit4`)
simulates restoration in-process and is the right place to assert `rememberSaveable` coverage.
Watch logcat for `TransactionTooLargeException` to catch oversized bundles before users do.

### 11 · 📚 References
- [Save UI state in Compose — `rememberSaveable`, `Saver`/`listSaver`/`mapSaver`, and the explicit `Bundle` size warning](https://developer.android.com/develop/ui/compose/state-saving)
- [Architecting your Compose UI — state hoisting and unidirectional data flow](https://developer.android.com/develop/ui/compose/architecture)
- `androidx.compose.ui.test.junit4.StateRestorationTester` is covered in the Compose testing guide.

---

## Side effects

### 1 · In one line
Effect APIs are the only sanctioned bridges out of a pure composition, and each is fully defined
by two things: **when it starts** and **what makes it stop or restart**.

### 2 · The problem it solves
Composable bodies may run many times per frame and may be discarded before being applied, so
anything with an observable consequence — a coroutine, a listener registration, a callback into
non-Compose code — cannot live there. Before these APIs, that code lived in `onStart`/`onStop`,
coupled to the *Activity* rather than to the UI element that actually needed the subscription.

### 3 · Why it was designed this way
Effects are attached to the **Composition lifecycle** (enter → recompose 0..n → leave) rather than
the Activity lifecycle, because that is the lifetime that matches the UI element. A
`LaunchedEffect` inside an `if` branch starts when the branch appears and cancels when it
disappears — something no Activity callback could express. Keys exist because "same effect, new
inputs" and "a different effect entirely" are genuinely different intents, and only the author
knows which applies.

### 4 · 🏗️ How it works internally
All of them are built on `remember` plus `RememberObserver`
(`onRemembered` / `onForgotten` / `onAbandoned`), which the runtime invokes when a slot enters or
leaves the Composition.

| API | Starts | Restarts | Stops | Executes |
|---|---|---|---|---|
| `LaunchedEffect(keys) { }` | On entering the Composition, **after** the composition is applied | When any key compares unequal — the old coroutine is **cancelled first** | On leaving the Composition | A coroutine in the composition's scope, with `MonotonicFrameClock` in its context |
| `DisposableEffect(keys) { … onDispose { } }` | On enter | On key change: `onDispose` runs, then the block | On leave: `onDispose` | Synchronously, on the applying thread |
| `SideEffect { }` | After **every** successful composition | n/a — it has no keys | n/a — nothing to clean up | Synchronously, after apply |
| `rememberCoroutineScope()` | Returns a scope bound to the call site | Never — it is remembered | Scope is cancelled when the call site leaves | You call `launch` from an event handler |
| `snapshotFlow { }` | When collected | n/a | With its collector | Emits at snapshot-apply granularity; drops values equal to the previous one |

Two ordering facts that matter in practice: `SideEffect` and the *launch* of `LaunchedEffect`
happen **after** the composition is applied, so they may safely observe the resulting tree; and
`DisposableEffect`'s cleanup on a key change runs **before** the new block, so two live
registrations can never overlap.

### 5 · Example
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

// 🟢 Keys chosen from semantics, not convenience.
@Composable
fun LocationScreen(userId: String, onLocation: (Location) -> Unit, client: LocationClient) {
    // Restart when the *user* changes — that is the semantic input.
    LaunchedEffect(userId) { analytics.trackUser(userId) }

    // A long-lived stream that must survive callback changes: capture the latest lambda.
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
    SideEffect { client.setHighAccuracy(listState.isScrollInProgress) }

    // Snapshot state → Flow, for work that is a stream concern rather than a UI concern.
    LaunchedEffect(listState) {
        snapshotFlow { listState.firstVisibleItemIndex }
            .distinctUntilChanged()
            .collect { analytics.trackScrollDepth(it) }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
* **`LaunchedEffect(Unit)` is the single most common Compose bug.** It means "start once, never
  restart"; people write it meaning "once per screen" and then cannot explain why a changed
  parameter is ignored.
* **`LaunchedEffect(someLambda)`** is the mirror-image bug. Strong skipping's automatic lambda
  memoization hides it in many cases now — which makes it *harder* to spot when a capture really
  does change and the coroutine really is restarting every frame.
* An empty `onDispose { }` is not a no-op, it is an unkept promise. Every `addX`/`registerY`
  inside a `DisposableEffect` needs its inverse.
* `rememberCoroutineScope().launch { }` from a click handler is correct; calling `launch` from a
  composable *body* is not — it re-launches on every recomposition.
* `snapshotFlow` emits at snapshot-apply granularity and conflates equal consecutive values. It
  is not an event bus and will drop intermediate values under load.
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

## `CompositionLocal`

### 1 · In one line
`CompositionLocal` is tree-scoped implicit lookup, and the choice between `compositionLocalOf`
and `staticCompositionLocalOf` is a choice between **read tracking** and **whole-subtree
recomposition**.

### 2 · The problem it solves
Some values are needed by nearly every leaf and by almost nothing in between: colours, typography,
density, layout direction, the current `Context`, the ripple configuration. Threading them as
parameters gives every intermediate composable a parameter it does not use — and each such
parameter widens that composable's recomposition surface. The View system solved this with the
`Context`/theme hierarchy: powerful, but resolved at inflation time and awkward to override for
one subtree without a `ContextThemeWrapper`.

### 3 · Why it was designed this way
Compose keeps the tree-scoped part of the theme idea and drops the inflation-time part. A
`CompositionLocalProvider` establishes a value for its `content` lambda, and `.current` resolves
to the nearest enclosing provider **at composition time**, so nested providers give per-subtree
overrides for free. Two flavours exist because tracking every read costs bookkeeping, and for a
value that never changes that bookkeeping is pure waste.

### 4 · 🏗️ How it works internally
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

### 5 · Example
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

### 6 · ⚠️ Caveats & gotchas
* Getting the two flavours the wrong way round is a **performance cliff, not a compiler warning**:
  a `staticCompositionLocalOf` holding a per-frame value recomposes the entire subtree under the
  provider on every frame.
* Locals resolve **where the composable executes**. Inside a *composable modifier factory* the
  local is captured at the factory's call site, so a modifier built under one provider and used
  under another keeps the first value. `Modifier.Node` resolves locals at the usage site and does
  not have this problem.
* A local read inside a `LaunchedEffect` body is read once at launch and then frozen — the effect
  does not restart when the local changes.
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
* **"Everything below the provider inherits it."** Everything composed *within the provider's
  `content` lambda* inherits it. A `content` lambda passed in from outside is composed in the
  caller's position for local resolution.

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
Layout Inspector shows resolved local values per node, and its recomposition counts make a
mis-chosen static local unmistakable: change the value and watch whether *two* nodes recompose or
*two hundred*. In code, a temporary `SideEffect { Log.d("local", "${MyLocal.current}") }` in a
leaf confirms which provider actually won.

### 11 · 📚 References
- [Locally scoped data with CompositionLocal — `compositionLocalOf` vs `staticCompositionLocalOf`, `provides`, and when not to use it](https://developer.android.com/develop/ui/compose/compositionlocal)
- [Custom modifiers — why a composable modifier factory resolves `CompositionLocal` at its call site rather than its usage site](https://developer.android.com/develop/ui/compose/custom-modifiers)

---

## Stability & skipping

### 1 · In one line
Stability is a **compile-time promise about change detection** that decides how a parameter is
compared — and since Kotlin 2.0.20, strong skipping compares unstable parameters by identity
(`===`), stable ones by `equals()`, and auto-remembers every lambda.

### 2 · The problem it solves
Skipping needs to answer "is this argument the same as last time?" For a `String` or an `Int`
that is trivial. For `data class Order(var status: Status)` it is unanswerable: `equals()` can
return `true` while the object's contents differ from what the UI last rendered, because a `var`
can be mutated in place with nobody informed. Skipping on a wrong "equal" answer means the UI
silently shows stale data — the worst possible failure. So the compiler's default had to be
pessimistic: **if in doubt, do not skip.**

### 3 · Why it was designed this way
The original rule ("skip only if every parameter is stable") was safe but produced a cliff: one
`List<T>` parameter anywhere made a whole composable unskippable, and that was extremely common
in real code. Strong skipping resolves the tension differently — it makes *everything*
restartable skippable, and downgrades the comparison for unstable parameters to **identity**.
Identity comparison is always sound (the same instance genuinely is the same object), it just
skips less often than value comparison would. The remaining hazard is a *mutated-in-place same
instance*, which is why the correct fix is still immutable UI models rather than annotations.

### 4 · 🏗️ How it works internally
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
`ArrayList` that another component still holds a reference to and mutates. `equals()` on it can
return `true` before and `false` after a mutation the runtime never saw. `ImmutableList` /
`PersistentList` from `kotlinx.collections.immutable` carry the guarantee in the *type*, so the
compiler treats them as stable — and `persistentListOf().add()` returns a new instance, which is
exactly the signal skipping needs.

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

**`stabilityConfigurationFile`** is the escape valve for types you do not own. It is a text file
of fully-qualified names (wildcards allowed) that the compiler will treat as stable:

```text
# stability_config.conf
kotlin.collections.*
java.time.LocalDate
com.thirdparty.analytics.EventPayload
```

You are asserting the contract on the library's behalf. If one of those types is in fact mutated
in place, you have bought a stale-UI bug that no tool will point at.

### 5 · Example
```kotlin
// 🔴 `var` makes the class unstable; `List` makes the parameter unstable regardless.
data class OrderUi(var status: OrderStatus, val lines: List<OrderLine>)

// 🟢 Immutable by construction, and the collection type carries the guarantee.
@Immutable
data class OrderUiState(
    val status: OrderStatus,
    val lines: ImmutableList<OrderLine>,   // kotlinx.collections.immutable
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
* `@Immutable` on a class with an `ImmutableList` property is fine; `@Immutable` on a class with
  a plain `List` property is a lie that happens to compile.
* Compiler reports reflect the *last build's* configuration — re-generate them after changing
  the stability config or you will debug stale output.

### 7 · 🧠 Misconceptions
* **"Stable means immutable."** No. `MutableState` is the canonical stable type and it is
  explicitly mutable. Stable means *changes are detectable*; immutable means *changes cannot
  happen*.
* **"Strong skipping made stability irrelevant."** It removed the cliff, not the concept. Stable
  parameters still compare by value and therefore skip far more often than identity-compared ones.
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
| Dependencies | `kotlinx.collections.immutable` gives compile-time-safe stable collections | Another dependency, and it is still pre-1.0 |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| UI model class you own | All `val`s + `ImmutableList` — stable by construction | `@Stable` on a mutable class |
| Collection parameter passed to composables | `ImmutableList<T>` / `PersistentList<T>` | `List<T>`, which is unstable by inference |
| Class must be mutable and observable (a state holder) | `@Stable` + properties backed by `mutableStateOf` | `@Stable` on plain `var` properties |
| Third-party or pure-Kotlin-module type you cannot change | `stabilityConfigurationFile`, after auditing the type | `@Stable` on a wrapper you invented to silence the report |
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
    stabilityConfigurationFile =
        rootProject.layout.projectDirectory.file("stability_config.conf")
}
```

Then grep the output for the functions on your hot path:

```powershell
Get-Content build\compose_compiler\app_release-composables.txt | Select-String "unstable"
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

## The three phases

### 1 · In one line
Every Compose frame runs Composition → Layout → Drawing, layout is **single-pass**, and reading
state inside a layout or draw lambda ("deferred reads") skips the earlier phases entirely.

### 2 · The problem it solves
In the View system, "the value changed" and "the whole pipeline must run" were the same event.
Animating `translationX` invalidated layout on many custom views; a scroll offset held in a field
forced `requestLayout()`. Worse, nested weighted `LinearLayout`s measure children **twice per
level**, so a five-deep hierarchy could measure a leaf 32 times — the "double taxation" problem
that made `ConstraintLayout` necessary and that hierarchy-flattening advice existed to dodge.

### 3 · Why it was designed this way
Compose makes the phases explicit and *separately invalidatable* so the runtime can run the
minimum: a changed colour is a draw-only invalidation, a changed offset is a layout-only
invalidation, and only a changed structure needs composition. And Compose's layout contract —
**a node may measure each child exactly once** — avoids the classic repeated double-measure
pathology from weighted View hierarchies and keeps ordinary traversal proportional to node count.
That is why Compose has no `WRAP_CONTENT`-vs-weight
double-measure pathology; the cost is that some layouts genuinely need two looks at their
children and must use explicit tools (`SubcomposeLayout`, `IntrinsicSize`, `BoxWithConstraints`),
which are opt-in and visible in the source.

### 4 · 🏗️ How it works internally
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

### 5 · Example
```kotlin
// 🔴 Composition-phase read: the whole composable recomposes on every scrolled pixel.
@Composable
fun BadParallaxHeader(scrollState: ScrollState) {
    Image(
        painter = painterResource(R.drawable.header),
        contentDescription = null,
        modifier = Modifier.offset(y = (scrollState.value * 0.5f).dp),   // value read NOW
    )
}

// 🟢 Layout-phase read: composition is skipped; only placement re-runs.
@Composable
fun ParallaxHeader(scrollState: ScrollState) {
    Image(
        painter = painterResource(R.drawable.header),
        contentDescription = null,
        modifier = Modifier.offset { IntOffset(x = 0, y = (scrollState.value * 0.5f).toInt()) },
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

Note the `progress: () -> Float` parameter: passing a *lambda* rather than a `Float` moves the
state read from the caller's composition into the callee's draw phase. This "defer the read by
passing a function" idiom is the most portable version of the whole technique.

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
* A `graphicsLayer` promotes the content to its own render layer: cheap to animate, but it costs
  GPU memory and forces an offscreen buffer when `alpha < 1f` combines with clipping.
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
Record a system trace with **Perfetto** (or `Debug.startMethodTracing` for coarse work) and look
at the Compose trace sections: composition, `AndroidOwner:measure`, `AndroidOwner:draw`. If a
scroll shows composition work every frame, a state read is still in the composition phase.
Layout Inspector's recomposition counters give the same signal faster: with a correct deferred
read, the counter for the animated composable **stops incrementing** while the animation runs.

### 11 · 📚 References
- [Jetpack Compose phases — composition, layout, drawing, single-pass measurement and phase-scoped state reads](https://developer.android.com/develop/ui/compose/phases)
- [Lists and grids — why `LazyColumn` composes items during the layout phase](https://developer.android.com/develop/ui/compose/lists)

---

## Modifiers

### 1 · In one line
A `Modifier` is an **ordered, immutable, singly-linked chain** of elements; order is semantics,
not style, and modern custom modifiers are `Modifier.Node`/`ModifierNodeElement`, not
`composed {}`.

### 2 · The problem it solves
In the View system, "how a widget behaves" was fixed by its class. Making a `TextView` clickable
with rounded corners and a content description meant a subclass, a background drawable resource,
and an XML attribute — three unrelated mechanisms, none composable with each other. Decoration
could not be added, removed or reordered at the call site.

### 3 · Why it was designed this way
Modifiers make decoration a **value**: an immutable object you can build, hoist to a `val`, pass
as a parameter, and store. Immutability is what makes them safe to share across recompositions and
across composables; ordering is what makes them expressive, because a chain is fundamentally a
sequence of wrappers and the wrapping order is the meaning. The trade-off accepted is a real
one — every `.padding().background()` allocates chain elements, which is why the implementation
underneath had to become allocation-cheap.

### 4 · 🏗️ How it works internally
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
| `Modifier.Node` subclass | The **retained instance**. It survives recompositions, has `onAttach`/`onDetach`, can read `CompositionLocal`s **at the usage site**, and implements only the phase interfaces it needs: `DrawModifierNode`, `LayoutModifierNode`, `PointerInputModifierNode`, `SemanticsModifierNode`. |
| `ModifierNodeElement<N>` subclass | The **description**: a small data-like value with `create(): N` and `update(node: N)`, plus `equals`/`hashCode`. On recomposition Compose compares elements; if equal, nothing happens; if different, it calls `update()` on the existing node rather than recreating it. |

That `create`/`update` split is the whole point: a changing parameter mutates one retained node
instead of tearing down and rebuilding. It replaced `Modifier.composed { }` 🔴, which ran
*composable* code to build a modifier — meaning it could never be skipped, could never be hoisted
out of composition, allocated per recomposition, and resolved `CompositionLocal`s at the wrong
place (the factory's call site rather than where the modifier is used).

Modifiers that hook each phase: `layout { measurable, constraints -> }` (custom measure/place),
`drawBehind {}` / `drawWithContent {}` (draw), `pointerInput(keys) {}` (gesture detection in a
coroutine scope), `semantics {}` (accessibility and test tree).

### 5 · Example
```kotlin
// 🔴 Legacy: composed{} is never skippable, allocates per recomposition, and
// captures LocalContentColor from the CALL SITE of the factory.
fun Modifier.legacyHighlight(): Modifier = composed {
    val color = LocalContentColor.current
    drawBehind { drawRect(color.copy(alpha = 0.12f)) }
}

// 🟢 Modern: one retained node, updated in place, locals resolved where it is used.
private class HighlightNode(var alpha: Float) : DrawModifierNode, Modifier.Node() {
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
* Multiple `semantics {}` modifiers in a chain merge in chain order; a later `clearAndSetSemantics`
  discards everything before it, which silently breaks TalkBack and UI tests.
* `Modifier.Node` implementations must not allocate in `draw()`; that method runs every frame.

### 7 · 🧠 Misconceptions
* **"Modifier order is a style preference."** It changes rendered output, hit-testing and
  accessibility. `clickable().padding()` and `padding().clickable()` have different touch targets.
* **"`Modifier` is mutable because I call methods on it."** Each call returns a *new* chain; the
  receiver is unchanged. That is why you can share a `val` modifier safely.
* **"`composed {}` is deprecated syntax for the same thing."** It is a different mechanism with
  worse performance and different `CompositionLocal` resolution semantics. 🔴 Avoid in new code.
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

## View interop

### 1 · In one line
Interop is a lifecycle boundary, not a rendering boundary: `AndroidView` puts Views inside
Compose, `ComposeView` puts Compose inside Views, and `ViewCompositionStrategy` decides when the
Composition is disposed — the single setting behind the classic Fragment leak.

### 2 · The problem it solves
No real app rewrites its UI in one release. Meanwhile some widgets have no Compose equivalent at
all — `MapView`, `AdView`, `PlayerView`, `WebView`, `SurfaceView`-based camera previews — and some
existing custom Views represent years of tuning. Without interop, adopting Compose would be
all-or-nothing per app.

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
| `update(view)` | After composition, whenever a `State` read *inside the update block* changes — this is what makes the block the Compose→View data channel |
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

**The Fragment leak, precisely.** A Fragment has **two** lifecycles: the Fragment instance and its
*view*. On a back-stack navigation the Fragment survives while `onDestroyView()` destroys the
view. Under the default strategy the Composition is disposed when the `ComposeView` detaches from
the window — but for a Fragment on the back stack the view hierarchy may be detached and later
**re-attached** without the Composition ever being torn down and rebuilt, so remembered state,
effects and their captured references (including the destroyed `ViewBinding`) stay alive and
attached to a view tree that no longer exists. Setting
`DisposeOnViewTreeLifecycleDestroyed` binds disposal to `viewLifecycleOwner`, which is exactly
the lifetime the composition should have.

### 5 · Example
```kotlin
// 🟢 Compose hosting a View: factory once, update reconciles, effects manage the lifecycle.
@Composable
fun MapPanel(center: LatLng, zoom: Float, modifier: Modifier = Modifier) {
    val mapView = rememberMapViewWithLifecycle()          // handles onStart/onStop/onDestroy
    AndroidView(
        modifier = modifier,
        factory = { mapView },                            // constructed once
        update = { view ->                                // re-runs when `center`/`zoom` change
            view.getMapAsync { map -> map.moveCamera(newLatLngZoom(center, zoom)) }
        },
        onRelease = { it.onDestroy() },
    )
}

// 🔴 Fragment interop with the default strategy: composition can outlive the
// destroyed view, retaining remembered state and the binding it captured.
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
  scrolling container needs `Modifier.nestedScroll` plus a `NestedScrollInterop` connection to
  cooperate with `CoordinatorLayout`/`NestedScrollView`; without it the inner container swallows
  the gesture and collapsing toolbars stop working.
* A `ComposeView` used as a `RecyclerView` item is a real cost: each one creates its own
  Composition. The default strategy handles pooling correctly, but a Compose-native
  `LazyColumn` is cheaper than `RecyclerView` + N `ComposeView`s.
* `AndroidView` inside a `LazyColumn` inflates a `View` per item unless you use the reuse overload
  with a non-null `onReset`.
* Only state read **inside the `update` block** triggers `update`. Reading a value in the
  composable body and using it in `update` without reading it there does not re-run the block.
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
  pooling containers — that is precisely what it was designed for. It is wrong specifically for
  **Fragment views**, whose lifecycle is shorter than their host.
* **"Compose can't be used in a `RecyclerView`."** It can, via `ComposeView` items and the
  pooling-aware default strategy. Whether it *should* be is a cost question.

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Benefit | ❌ Cost |
|---|---|---|
| Migration risk | Screen-by-screen, even widget-by-widget, with no big-bang release | Two UI toolkits, two theming systems and two sets of idioms in one codebase for a while |
| Capability | Unblocks maps, ads, video, `WebView`, camera preview and legacy custom views | Those Views keep their inflation, measure and draw costs |
| Memory | Reuse overloads recycle Views in lazy lists | Each `ComposeView` carries a full Composition; N of them in a list means N Compositions |
| Correctness | Explicit disposal strategy makes lifetime a reviewable decision | The wrong strategy in a Fragment is a silent leak that LeakCanary finds only in QA |
| Scrolling | `nestedScroll` interop exists for both directions | It is opt-in and easy to omit, producing gestures that stop at the boundary |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| `ComposeView` inside a Fragment's view | `setViewCompositionStrategy(DisposeOnViewTreeLifecycleDestroyed)` | The default strategy, which can outlive `onDestroyView()` |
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
**LeakCanary** is the definitive tool for the disposal question: a retained
`AndroidComposeView`/`ComposeView` after popping a Fragment names the wrong strategy directly in
the leak trace. Layout Inspector shows the hybrid tree with View and Compose nodes together, so
you can confirm where the boundary actually sits. `adb shell dumpsys gfxinfo <package> framestats`
quantifies whether an interop boundary is costing frames.

### 11 · 📚 References
- [Compose in Views — `ComposeView`, `setViewCompositionStrategy`, and the full strategy table including `DisposeOnViewTreeLifecycleDestroyed`](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views)
- [Views in Compose — `AndroidView` factory/update, `AndroidViewBinding`, and the lazy-list reuse overload with `onReset`/`onRelease`](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose)
- Nested-scroll interop is covered in the Compose nested scrolling guide; `LeakCanary` documents the `ComposeView` retention signature.

---

## Reference index

### Symptom → cause → fix

| Symptom in production | Most likely cause | Fix |
|---|---|---|
| Wrong list row is expanded / animates after an insert | Positional memoization: `remember` reached a slot belonging to a different item | `key(item.id)` or `items(key = { it.id })` |
| Adding to a list changes nothing on screen | A `List` inside `mutableStateOf`, mutated in place — the reference never changed | `mutableStateListOf`, or assign a new list |
| Whole screen recomposes on every keystroke | A parent scope reads text state; validity computed inline | Push reads down + `remember { derivedStateOf { … } }` |
| Callback fires with stale data long after it changed | Lambda captured by a coroutine keyed `Unit` | `rememberUpdatedState`, or add the real input to the keys |
| Effect restarts every frame | An unstable value (lambda, list) used as an effect key | Key on identity/ids, not on freshly allocated objects |
| `ComposeView` retained after a Fragment pops | Default strategy disposes on window detach, not view-lifecycle destroy | `DisposeOnViewTreeLifecycleDestroyed` |
| Scroll janks only on the first run | Missing Baseline Profile; everything is interpreted | Ship a Baseline Profile; measure with Macrobenchmark |
| Gestures stop at a Compose/View boundary | Nested-scroll interop not wired | `Modifier.nestedScroll` with the interop connection |
| `TransactionTooLargeException` on rotation | Large objects in `rememberSaveable` | Save ids/offsets only; rehydrate from a repository |
| A composable is unskippable in the compiler report | An unstable parameter type, or the module lacks the compiler plugin | `ImmutableList`/`@Immutable`, `stabilityConfigurationFile`, or apply the plugin |
| UI shows a stale value even though state "changed" | A reused instance mutated in place passes strong skipping's `===` check | Emit a new instance; never mutate what you already published |
| Animation stutters while another part of the screen updates | Fast-changing state read in the composable body | Read it in `offset { }` / `graphicsLayer { }` / a draw lambda |

### Which API do I reach for?

| Need | Reach for | Not |
|---|---|---|
| Local UI state that survives recomposition | `remember { mutableStateOf(…) }` | A plain `var` |
| …that also survives process death | `rememberSaveable` (+ `Saver` if not `Bundle`-native) | `remember` alone |
| An observable collection | `mutableStateListOf` / `mutableStateMapOf` | `mutableStateOf(mutableListOf())` |
| A value computed from other state, changing less often | `remember { derivedStateOf { … } }` | `derivedStateOf` without `remember` |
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

Compose's runtime is unusually pattern-dense, but several of the popular labels are wrong. Tags:
✅ canonical · 🟡 approximate · 🔴 commonly claimed but incorrect.

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `@Composable` lowering | ✅ Continuation-Passing Style | The compiler rewrites every call to thread an extra context parameter through the whole call graph — structurally identical to how `suspend` threads a `Continuation`. | **Composer** = the threaded context; **caller** passes `$composer` down; **callee** uses it as a cursor into the `SlotTable`. Dependency is strictly downward — no callee ever retains its caller. |
| `Applier<N>` | ✅ Bridge | Abstraction (emitting tree operations) and implementation (what the tree *is*) vary independently and are joined at runtime, not by inheritance. | **Composer** = abstraction; **`Applier<N>`** = implementor interface; **`UiApplier`** (writing `LayoutNode`s) and test/desktop appliers = concrete implementors. The composer owns a reference to the applier; the applier knows nothing about composition. This is why `androidx.compose.runtime` has no Android dependency. |
| `Modifier` chain | ✅ Decorator | Behaviour is added by wrapping an existing object in another of the same interface, never by subclassing the decorated component. | **`Modifier`** = component interface; **`Modifier.Element`** = concrete component; **`CombinedModifier`** = decorator holding `outer` and `inner`. Each decorator owns the next; the chain is immutable, which is exactly why `padding().background()` ≠ `background().padding()`. Cross-guide: [Structural patterns → Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md). |
| `ModifierNodeElement` → `Modifier.Node` | 🟡 Factory Method + retained instance | `create()` is a factory hook overridden per element; `update()` then mutates the retained product instead of recreating it. Often called Flyweight, but nothing is *shared* between call sites, so that label is wrong. | **`ModifierNodeElement`** = cheap immutable descriptor and creator, compared by `equals`; **`Modifier.Node`** = the retained product, owned by the layout node, updated in place. The element never holds the node after `update()` returns. |
| `SnapshotMutationPolicy` | ✅ Strategy | An interchangeable algorithm — "does this write count as a change?" — injected at construction and swappable without touching the caller. | **`MutableState`** = context; **`SnapshotMutationPolicy`** = strategy interface; **`structuralEqualityPolicy()`** (default), **`referentialEqualityPolicy()`**, **`neverEqualPolicy()`** = concrete strategies. The state owns the policy. Cross-guide: [Behavioral patterns → Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md). |
| `Snapshot.registerApplyObserver` | ✅ Observer | Registration returns a handle, and every apply pushes the changed-object set to all registered listeners. | **Snapshot system** = subject; **`GlobalSnapshotManager`** and Compose's recomposer-side observer = observers; **`RecomposeScope`s** = the downstream invalidated by them. Push-based and one-directional: the subject never queries observers back. |
| `StateRecord` version chain | 🟡 MVCC — **not** GoF Memento | Each record is one committed version tagged with a snapshot id, and readers pick the newest visible one. It looks like Memento but the **caretaker role is absent** — the state object stores its own history. | **`StateObject`** = owner and store; **`StateRecord`** = version node in a linked list; **`Snapshot` id** = visibility predicate. Contrast the `rememberSaveable` row, where all three Memento roles genuinely exist. |
| `CompositionLocal` resolution | 🟡 Chain of Responsibility | `.current` walks outward through nested provider scopes until a value is found — genuinely chain-shaped. It falls short of GoF because a provider never *declines* and forwards; the nearest one always wins. | **`ProvidableCompositionLocal`** = request key; **`CompositionLocalProvider`** scopes = handlers in the chain; **the composition tree** = the chain structure itself. Cross-guide: [Behavioral patterns → Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md). |
| `rememberSaveable` + `Saver` | ✅ Memento | All three GoF roles exist and are distinct, and the externalised state is opaque to its holder. | **The composable** = originator; **the `Saver`-produced value** = memento; **`SaveableStateRegistry` → `Bundle`** = caretaker, which stores the memento without understanding it. |
| `remember(key)` | ✅ Memoization | A pure computation is cached against a key and recomputed only when the key changes. | **`SlotTable` slot** = cache store; **call position + explicit keys** = composite cache key; **the calculation lambda** = the memoized function. The cache's lifetime is the group's, so leaving the composition evicts it. |
| `derivedStateOf` | ✅ Lazy computed property (Observer variant) | The value is recomputed on demand from tracked inputs and only propagates when the *output* changes. | **`DerivedState`** = the computed cell; **its dependency set** = the recorded input `StateObject`s; **downstream `RecomposeScope`s** = subscribers. Dependencies flow in, notifications flow out — the inputs never learn about the derived state. |
| `Recomposer` + `MonotonicFrameClock` | 🟡 Template Method + Scheduler | `withFrameNanos` fixes the frame-tick skeleton while the recomposer supplies the compose/apply/dispatch steps. The GoF "subclass overrides a step" mechanic is replaced by suspension, hence 🟡. | **`MonotonicFrameClock`** = the tick source (Android-backed by `Choreographer`); **`Recomposer`** = the scheduler consuming ticks; **invalid `RecomposeScope`s** = the work queue. The clock is injected via `CoroutineContext`, which is what makes tests deterministic. |
| `AndroidView(factory, update)` | ✅ Factory Method + Adapter | `factory` is a creation hook the caller supplies and the framework invokes once; `update` translates declarative state onto an incompatible imperative interface. | **`AndroidView`** = client/framework; **`factory`** = factory method; **`update`** = the adapter; **the `View`** = adaptee; **Compose state** = target interface. `AndroidView` owns the `View` for the group's lifetime and disposes it via `onRelease`. Cross-guide: [Creational patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md). |
| `SlotTable` | ✅ Gap buffer — a **data structure**, not a design pattern | Two flat arrays plus a movable hole, giving O(1) amortised edits at the cursor. Naming it as a "pattern" is a category error. | **`groups` `IntArray`** = structural metadata; **`slots` `Array<Any?>`** = remembered values; **the gap** = the insertion point; **`Anchor`** = a gap-stable handle. Same structure Emacs uses for text buffers. |
| `CompositionLocal` as "DI" | 🔴 **Not** dependency injection | Dependencies are neither declared in signatures nor verified at build time, and the graph cannot be validated — that is service location, scoped to a subtree. | Hilt/Dagger remain the DI mechanism; `CompositionLocal` is for ambient *environment* (theme, density, layout direction), not for wiring collaborators. |
| Composable functions as "Builder" | 🔴 **Not** GoF Builder | There is no builder object accumulating parts and no terminal `build()` call. | Composables emit into a runtime-owned tree through a hidden `Composer` parameter; the caller never holds a partially-constructed product. |
| `remember` as "Singleton" | 🔴 **Not** a Singleton | It guarantees *per-call-site* identity, not global uniqueness. | Two call sites produce two independent values — the exact opposite of Singleton's single shared instance. `remember` is closest to a scoped cache. |

---

## 🎤 Senior-level questions

1. **Why did Compose need a compiler plugin at all — why not a pure library?**
   Skipping decisions must run for every node of every frame inside a 16.6 ms budget, so they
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
   signal. Options in order of preference: use `ImmutableList`/`PersistentList` from
   `kotlinx.collections.immutable` (the guarantee is in the type); wrap the list in a class you
   annotate `@Immutable` and genuinely never mutate; or, if you accept the contract codebase-wide,
   add `kotlin.collections.*` to the `stabilityConfigurationFile`. Strong skipping softens the
   damage by comparing unstable parameters with `===`, but a fresh list instance per emission
   still defeats skipping.

5. **Why can snapshot state be written from a background thread when the UI is single-threaded?**
   Writes never mutate a shared value in place — they prepend a `StateRecord` tagged with the
   writing snapshot's id, invisible to everyone else until `apply()`. Readers walk the chain and
   take the newest record visible to *their* snapshot, so a reader can never observe a torn or
   half-written value and never needs a lock. Apply is the single ordering point. What this does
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
   children including the button. Two fixes, applied together: wrap the validity computation in
   `remember { derivedStateOf { … } }` so consumers are invalidated only when the boolean flips,
   and push the text-field state reads down into the individual field composables so the parent
   scope stops reading them at all. Confirm with Layout Inspector: the parent's recomposition
   count should stop climbing.

9. **Production bug: after popping a Fragment, LeakCanary reports a retained `ComposeView` holding
   the destroyed `ViewBinding`. Where do you look?**
   `ViewCompositionStrategy`. A Fragment has two lifecycles — the instance and its view — and the
   default `DisposeOnDetachedFromWindowOrReleasedFromPool` ties disposal to window attachment, not
   to `viewLifecycleOwner`. A Fragment on the back stack can have its view destroyed while the
   Composition, its remembered state, its effects and everything they captured stay alive. Set
   `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed` in `onCreateView`. Then check the
   same file for effects capturing the binding, since the leak often has two contributing causes.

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
    allocates per recomposition, and resolves `CompositionLocal`s at the factory's call site
    rather than where the modifier is used — a genuine correctness difference, not just cost.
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
- [ ] 🟠 Use `remember { derivedStateOf { … } }` only when the inputs change more often than the
      output, and always inside `remember` with no unnecessary keys.
- [ ] 🟠 Hoist state to the **lowest common ancestor** of its readers and writers — often a parent
      composable, not automatically the ViewModel.
- [ ] 🟠 Model UI state with `val`s and `ImmutableList`/`PersistentList` so stability is a property
      of the type rather than of an annotation.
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

**Previous:** [← 03 · Coroutines & Flow](03-coroutines-and-flow.md) · **Index:** [README](README.md) · **Next:** [05 · Compose UI, Performance & Adaptive Design →](05-compose-ui-performance-and-adaptive.md)
