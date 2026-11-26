# 05 · Compose UI, Performance & Adaptive Design

> Compose performance is not "fewer recompositions". It is **where state is read** (which phase),
> **what shape state has** (stability), and **which build you measured** (release + R8 + Baseline
> Profiles or nothing). Adaptive correctness is a separate axis that became non-optional at
> `targetSdk` 36: edge-to-edge, predictive back, and ignored orientation locks are platform
> contracts, not polish.

**In this chapter:**
[Precise definitions](#precise-definitions) ·
[Diagnosing recomposition](#diagnosing-recomposition) ·
[Common performance bugs](#common-performance-bugs) ·
[Lazy layouts](#lazy-layouts) ·
[Deferred reads & the phase model](#deferred-reads--the-phase-model) ·
[The rendering path](#the-rendering-path) ·
[Baseline & Startup Profiles](#baseline--startup-profiles-for-compose) ·
[Animation](#animation) ·
[Gestures & input](#gestures--input) ·
[Theming & Material 3](#theming--material-3) ·
[Edge-to-edge](#edge-to-edge-mandatory-at-targetsdk-36) ·
[Predictive back](#predictive-back-mandatory-at-targetsdk-36) ·
[Adaptive & large screens](#adaptive--large-screens) ·
[Accessibility](#accessibility) ·
[Text](#text) ·
[Compose in a real app](#compose-in-a-real-app) ·
[Design patterns](#-design-patterns-in-play) ·
[Senior questions](#-senior-level-questions) ·
[Best practices](#-best-practices-checklist)

Chapter 04 covers the runtime — snapshots, the slot table, `remember`, `RecomposeScope`
invalidation. This chapter assumes all of that and asks a narrower question: *given a working
Compose UI, why is it dropping frames, and why does it look wrong on a foldable?*

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of a Compose frame as a **three-station restaurant kitchen** that has exactly **8.3 milliseconds** (at 120 Hz) to plate a dish:
> 1. **Station 1 — The Menu Planner (`Composition`):** Decides *what* dishes are on the ticket (`LayoutNode` tree).
> 2. **Station 2 — The Expediter (`Layout` — Measure & Place):** Decides *how big* each plate is and *where* it sits on the tray (`(x, y)` coordinates).
> 3. **Station 3 — The Garnish & Heat Lamp (`Drawing` & `RenderNode`):** Paints the sauce and slides the finished tray to the runner (`RenderThread` → GPU).
>
> The #1 beginner mistake in Compose performance is **sending a ticket all the way back to Station 1 (`Composition`) just to slide a plate two inches to the left**. When you read a changing scroll offset inside a `@Composable` function body, the Menu Planner rewrites the ticket, the Expediter re-measures the plates, and the Garnish station repaints from scratch on every single pixel of scroll. When you move that state read into a lambda (`Modifier.offset { }` or `Modifier.graphicsLayer { }`), only Station 2 or Station 3 wakes up—and Station 1 sleeps through the entire scroll gesture.

### Compass: How to read this chapter if you're new

| Topic Area | Plain-English Goal | Where to Jump First |
|---|---|---|
| **The 3-Phase Pipeline** | Stop recomposing when you only meant to move or fade a node. | [Deferred reads & the phase model](#deferred-reads--the-phase-model) |
| **Compiler & Skipping Diagnostics** | Read compiler reports + Layout Inspector to prove *why* a node recomposed. | [Diagnosing recomposition](#diagnosing-recomposition) |
| **Lazy Lists & Rendering** | Keep `LazyColumn` smooth with stable `key`s, `contentType`, and zero draw allocations. | [Lazy layouts](#lazy-layouts) · [The rendering path](#the-rendering-path) |
| **Android 16 (`targetSdk` 36) Contracts** | Handle mandatory edge-to-edge insets, predictive back, and adaptive window size classes. | [Edge-to-edge](#edge-to-edge-mandatory-at-targetsdk-36) · [Predictive back](#predictive-back-mandatory-at-targetsdk-36) · [Adaptive & large screens](#adaptive--large-screens) |

---

## Precise definitions

Most Compose performance arguments are people using the same word for different things. These are
the distinctions that decide whether your fix is aimed at the right phase.

| Term | Precise meaning | What it is **not** |
|---|---|---|
| **Frame deadline** | **Plain English:** The strict countdown timer (8.3 ms at 120 Hz, 16.6 ms at 60 Hz) before the screen refreshes. Formally, the wall-clock budget per frame at the display's refresh rate: 16.6 ms @ 60 Hz, 11.1 ms @ 90 Hz, 8.3 ms @ 120 Hz. Includes UI thread *and* RenderThread work for that frame. | Not "how long `onDraw` took". A frame can miss the deadline with a 2 ms UI thread and a 30 ms GPU queue. |
| **Dropped frame** | **Plain English:** A frame that missed the vsync bus, forcing the display to repeat the previous frame for one cycle. Formally, a frame that was not presented at its scheduled vsync because the pipeline was not finished. The previous frame is shown again. | Not automatically visible. A single dropped frame during a static screen is invisible. |
| **Jank** | **Plain English:** A visible stutter or hitch the user actually notices during scrolling or animation. Formally, *user-perceptible* cadence disruption caused by dropped frames during motion. Perception needs motion plus enough consecutive/near misses. | Not a synonym for "dropped frame". Not a synonym for "slow". |
| **Frozen frame** | **Plain English:** A catastrophic pause where the UI freezes for at least 700 ms. Formally, a frame that took **≥ ~700 ms** (Play Console / Android vitals threshold). The UI is visibly stuck. | Not an ANR. ANR is a *watchdog* verdict (5 s input dispatch); a frozen frame does not imply the main thread was unresponsive to input dispatch. |
| **Recomposition** | **Plain English:** Re-running a `@Composable` function to update the `SlotTable` and node tree when state it read changes. Formally, re-running a `@Composable` function body for an invalidated `RecomposeScope` and writing the diff into the slot table. Produces a new/updated **node tree**. | Not redrawing. A recomposition that changes nothing measurable may not cause layout or draw at all. |
| **Relayout** | **Plain English:** Re-measuring sizes or re-calculating `(x, y)` positions of nodes without re-running `@Composable` functions. Formally, re-running measure and/or placement for a `LayoutNode` subtree. Triggered by `invalidateMeasurement()` / `invalidatePlacement()` — including from a deferred read in a `Modifier.offset { }` lambda with **no** recomposition. | Not caused only by recomposition. |
| **Redraw** | **Plain English:** Re-recording canvas drawing commands when visual appearance changes without changing size or position. Formally, re-recording a `LayoutNode`'s draw commands into its `RenderNode` display list, then re-rendering. Triggered by `invalidateDraw()`, `drawWithCache` invalidation, or a `graphicsLayer` lambda read. | Not the same as the GPU re-rasterising. `RenderNode` property changes (alpha, translation, scale) re-render **without** re-recording. |
| **Stable (Compose)** | **Plain English:** A type whose changes Compose can track and whose `equals()` check is guaranteed trustworthy for skipping. Formally, the compiler can prove that `equals` is consistent with observable change, so `$composer.changed()` is a valid skip test. Marked by `@Stable`/`@Immutable`, inferred for primitives, `String`, function types, and all-stable data classes. | Not "immutable". `MutableState` is *stable* and very much mutable — it just notifies. |
| **Immutable** | **Plain English:** An object whose public properties can never change after construction. Formally, no public property can change after construction, ever. `@Immutable` is a stronger promise than `@Stable`. | Not "declared with `val`". `val list: List<T>` may be backed by a `MutableList`. |
| **Skippable** | **Plain English:** A composable the runtime can skip calling when its inputs match the previous pass. Formally, a composable whose parameters are all stable, so the runtime may skip the call entirely when no parameter changed. | Not the same as restartable. All `@Composable` functions returning `Unit` with no inline restriction are *restartable*; only some are *skippable*. |
| **Deferred read** | **Plain English:** Delaying a state `.value` read until a layout or draw lambda so Compose skips earlier phases. Formally, reading snapshot state inside a lambda that the runtime invokes during layout or draw, so the read is recorded against *that* phase's observer instead of the composition observer. | Not laziness for its own sake — it moves the invalidation target, it does not remove work. |

> 🟢 Rule of thumb: name the *phase* before proposing a fix. "The list janks" is not a diagnosis;
> "placement re-runs 60×/s because the header reads `scrollState.value` in composition" is.

---

## Diagnosing recomposition

### 1 · In one line

Use the Layout Inspector for *where*, the Compose compiler reports for *why not skippable*, and a
release-mode Macrobenchmark for *whether it actually mattered*.

### 2 · The problem it solves

In the View system, the unit of "too much work" was visible in code: you could see
`notifyDataSetChanged()`, you could breakpoint `onBindViewHolder`, you could count `requestLayout()`
calls in a stack trace. In Compose, the equivalent work is generated by the compiler. Whether
`MessageRow` skips depends on a stability inference you never wrote and cannot see in the source
file. Before the compiler reports existed, the only tools were `println` in composables (which
changes what you are measuring) and guessing. Teams routinely "fixed" recomposition by wrapping
things in `remember` without ever confirming that recomposition was the cost.

### 3 · Why it was designed this way

Compose deliberately made skipping an *inference* rather than a declaration, because requiring
`@Stable` on every type would have made adoption impossible and would have pushed a Compose
annotation into pure-Kotlin domain modules. The cost of that choice is opacity — so the compiler
was given an escape hatch that dumps its own inference to disk. It is a **compiler-report**
design: the optimiser explains itself instead of the developer re-deriving it.

The second design decision is that reports are **per module**. Stability inference for a class
defined in another module is resolved from that module's compiled metadata, so a `:core:model`
class compiled without the Compose compiler is inferred conservatively.

### 4 · 🏗️ How it works internally

Three independent instruments, measuring three different things:

**Layout Inspector recomposition counts.** Android Studio attaches to a debuggable process and
enables the runtime's recomposition-count instrumentation. Each composable node accumulates two
counters: *recompositions* (the scope re-executed) and *skips* (the scope was invalidated or
re-entered but all parameters compared equal, so the body was skipped). The counters are attributed
to the composable's position in the tree, which is why a call site invoked from two places shows two
entries.

**Compose compiler reports.** Enabled through the Compose Compiler Gradle plugin's `composeCompiler`
block. At compile time, after stability inference and before code generation, the plugin serialises
its decisions into three files per module:

| File | Contents | Read it for |
|---|---|---|
| `<module>-composables.txt` | Every `@Composable`, tagged `restartable` / `skippable`, with each parameter tagged `stable` / `unstable` | "Why does this never skip?" |
| `<module>-classes.txt` | Every class, tagged `stable` / `unstable`, with per-field inference and a `<runtime stability>` verdict | "Which field poisoned my model?" |
| `<module>-composables.csv` | Machine-readable form of the composables report | CI regression gates |

The `<runtime stability>` line matters: a generic class can be `Stable` *if* its type argument is,
so the compiler emits a runtime-parameterised verdict rather than a static one.

**Strong skipping** (default since Kotlin 2.0.20) changes how you read those reports. With strong
skipping on, a composable with unstable parameters is *still* generated as skippable — the runtime
compares unstable parameters by **instance equality** (`===`) instead of `equals`. So `unstable` in
the report no longer means "never skips"; it means "skips only if the caller passes the identical
instance". Lambdas are also remembered automatically, which removes the old class of "the lambda
allocates a new instance every recomposition" bug. This is exactly why the report must be read
together with the Layout Inspector: the report tells you the *contract*, the inspector tells you the
*observed* behaviour.

**Release measurement.** Debug builds run Compose with tooling hooks, no R8, and a cold JIT.
Macrobenchmark with `FrameTimingMetric` runs your flow on a real device against a
release/`profileable` build and reports frame duration percentiles. Only this number is evidence.

### 5 · Example

A worked session. **Symptom:** typing in the reply field of a chat screen re-renders every message
row; the Layout Inspector shows `MessageRow` recomposing on every keystroke with **zero** skips.

**Step 1 — turn on the reports.** The property name matters; there is no `-Pcompose.metrics.*`
Gradle property. Use the Compose Compiler Gradle plugin DSL:

```kotlin
// app/build.gradle.kts
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.compose.compiler)   // org.jetbrains.kotlin.plugin.compose
}

android { /* ... */ }

composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
    // Optional: declare third-party types stable without annotating them.
    stabilityConfigurationFile =
        rootProject.layout.projectDirectory.file("compose_stability.conf")
}
```

**Step 2 — read `app_release-composables.txt`:**

```text
restartable scheme("[androidx.compose.ui.UiComposable]") fun MessageRow(
  stable message: Message
  unstable thread: ChatThread        // <-- flagged
  stable modifier: Modifier? = @static Companion
)
```

`MessageRow` is `restartable` but **not** `skippable`. Cross-referencing `app_release-classes.txt`:

```text
unstable class ChatThread {
  stable val id: String
  unstable val participants: List<User>
  <runtime stability> = Unstable
}
```

`List<User>` is an *interface*. `val participants: List<User> = mutableListOf(...)` is legal, so the
compiler cannot prove `equals` tracks change. `ChatThread` is unstable; `MessageRow` never skips;
every keystroke invalidates the parent and therefore every row.

**Step 3 — fix.** Two options, both legitimate:

```kotlin
// Option A — change the type so inference succeeds (preferred: the compiler stays honest).
import kotlinx.collections.immutable.ImmutableList
import kotlinx.collections.immutable.toImmutableList

data class ChatThread(val id: String, val participants: ImmutableList<User>)

// Option B — the class genuinely never mutates but lives in a module you cannot annotate.
// Declare it in compose_stability.conf (one fully-qualified name per line):
//   com.example.model.ChatThread
```

> ⚠️ Option B is a **promise you make on the compiler's behalf**. If the class ever mutates in place,
> Compose will silently render stale UI, and no tool will point at the config file.

**Step 4 — re-measure.** Rebuild, re-read the report:

```text
restartable skippable scheme("[androidx.compose.ui.UiComposable]") fun MessageRow(
  stable message: Message
  stable thread: ChatThread
  stable modifier: Modifier? = @static Companion
)
```

Layout Inspector now shows skips instead of recompositions on `MessageRow` during typing. The
number that closes the ticket is the Macrobenchmark delta on a mid-tier device, not the report.

### 6 · ⚠️ Caveats & gotchas

- **Reports are generated per variant and per module.** `app_debug-composables.txt` and
  `app_release-composables.txt` can differ; a multi-module app produces one set per Compose module,
  and a class from a non-Compose module is inferred from its bytecode only.
- **The Layout Inspector's own instrumentation costs frames.** Never read frame timing while it is
  attached; use it for counts only.
- **Zero recompositions does not mean zero cost.** Layout, draw, text measurement, image decode and
  GC are invisible to both instruments.
- **Counts are per position, not per composable.** A shared row composable used in two lists shows
  two independent counters, and "the recomposing one" may be the cheap one.
- **`stabilityConfigurationFile` changes are not always picked up by incremental builds** — if a
  report contradicts the config, do a clean build before filing a bug.

### 7 · 🧠 Misconceptions

- 🧠 *"`unstable` in the report means the composable never skips."* Under strong skipping (default
  since Kotlin 2.0.20) it skips whenever the caller passes the **same instance**. The report shows
  the compile-time contract, not the runtime outcome.
- 🧠 *"High recomposition counts are the bug."* A composable that recomposes 120×/s and does
  nothing but read an `Int` and update a `Text` is fine. The bug is *expensive* recomposition or
  recomposition of a *large subtree*.
- 🧠 *"`@Immutable` makes something fast."* It makes it *skippable*. If your `equals` walks a
  10,000-element list, you replaced recomposition with a comparison that costs more.
- 🧠 *"Profiling in debug is fine, the ratios hold."* They do not. R8 changes inlining and class
  layout; unprofiled cold code runs interpreted. Debug regularly shows costs that vanish in release
  and hides costs that only appear there.

### 8 · ✅❌ Pros & cons

| Instrument | ✅ What it proves | ❌ Real cost |
|---|---|---|
| Layout Inspector counts | Exact node, exact recompose/skip ratio, live | Requires debuggable build; instrumentation perturbs timing; no cost attribution |
| Compiler reports | Root cause at the *type* level; diffable in CI | Adds a serialisation step to every Compose module's compile; three files per module per variant to store; needs a clean build after config edits |
| Strong skipping | Removes a whole bug class (lambda identity) at zero source cost | Makes `unstable` less alarming, so teams stop fixing real stability problems |
| Macrobenchmark `FrameTimingMetric` | Release-shaped truth, percentile distributions | Needs a physical device, a `benchmark` build type, and minutes per run — not an inner-loop tool |

### 9 · 🎯 When to use / avoid

| Use | Instead use / avoid |
|---|---|
| Layout Inspector — to localise *which* node churns | Use Perfetto/Macrobenchmark when the symptom is dropped frames rather than churn |
| Compiler reports — when a node churns and you need the type-level reason | Skip them entirely if recomposition counts are already low; the bug is in layout/draw |
| `stabilityConfigurationFile` — third-party types you cannot annotate | Prefer `@Immutable`/`ImmutableList` for types you own; the config is unverified |
| Macrobenchmark — to accept or reject a fix | Never use debug-build stopwatch numbers as evidence |
| CI gate on `composables.csv` diff | Avoid gating on absolute skippability %; it drives cosmetic annotation churn |

### 10 · 🔍 How to observe it

```bash
# 1. Generate reports (they are written on every Compose module compile once configured)
./gradlew :app:assembleRelease
ls app/build/compose_compiler/

# 2. Find every non-skippable composable in the module
grep -c "restartable skippable" app/build/compose_compiler/app_release-composables.txt
grep -B1 "unstable " app/build/compose_compiler/app_release-classes.txt | head -40
```

Then: **Android Studio → Running Devices / Layout Inspector →** enable *Show Recomposition Counts*.
For frame evidence, run a Macrobenchmark with `FrameTimingMetric` (see
[14 · Performance & Memory](14-performance-and-memory.md)).

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/performance/stability/diagnose>
- <https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler>
- JetBrains Kotlin repo → `plugins/compose/design/compiler-metrics.md` — the authoritative
  description of the report format and every enabling flag (not linked: not fetched here).
- Cross-chapter: [04 · Compose Internals & State](04-compose-internals-and-state.md) for
  `RecomposeScope` invalidation; [14 · Performance & Memory](14-performance-and-memory.md) for
  Macrobenchmark setup.

---

## Common performance bugs

### 1 · In one line

Nine recurring Compose defects, each with the symptom you will actually observe, the mechanism that
causes it, and the fix — including the two `derivedStateOf` failure modes that pull in opposite
directions.

### 2 · The problem it solves

Compose replaced a *procedural* performance model with a *declarative* one, and in doing so moved
the failure modes. Nobody ever accidentally called `onBindViewHolder` 60 times per second; but
reading `scrollState.value` one composable too high does exactly that, and the code looks
completely innocent. This section exists because the same nine bugs account for the overwhelming
majority of real Compose performance tickets, and each has a *distinctive* symptom that lets you
skip straight to the cause.

### 3 · Why it was designed this way

None of these are bugs in Compose. They are the price of two deliberate trade-offs:

1. **Automatic dependency tracking.** Compose records state reads implicitly, so you never wire an
   observer manually — and equally, you never *see* how wide the dependency is. The invalidation
   granularity is exactly the enclosing `RecomposeScope`, and the tree position of that scope is a
   design decision you make by choosing where to read.
2. **A single source language for three phases.** Composition, layout and draw are all written in
   Kotlin inside the same function, so nothing syntactically stops you doing draw-shaped work in
   composition. The phase model is a convention enforced by *which lambda you write in*, not by
   the type system.

### 4 · 🏗️ How it works internally

| # | Symptom you observe | Mechanism | Fix |
|---|---|---|---|
| 1 | Whole screen recomposes on every keystroke | Unstable parameter → `$composer.changed()` always true (pre-strong-skipping) or a **new instance** every frame (post) | Make the type stable; hoist the fast-changing state lower |
| 2 | A composable recomposes even though "nothing changed" | Lambda captures an unstable value; the lambda's captured-value comparison fails | Strong skipping remembers lambdas automatically; if you must, `rememberUpdatedState(callback)` |
| 3 | Typing in a field re-renders a list 300 rows long | State read **too high**: the `TextFieldState`/`String` is read in the screen-level composable that also emits the list | Pass a *lambda* (`() -> String`) or move the read into the leaf that renders it |
| 4 | A "show scroll-to-top button" boolean flickers work on every scroll pixel | **`derivedStateOf` under-use**: `val show = state.firstVisibleItemIndex > 0` read in composition re-runs on every scroll tick | `val show by remember { derivedStateOf { state.firstVisibleItemIndex > 0 } }` — invalidates only when the boolean flips |
| 5 | `derivedStateOf` present, no improvement, extra allocation | **`derivedStateOf` misuse**: wrapping a computation whose result changes as often as its input (`derivedStateOf { user.name }`), or forgetting `remember` so a new derived state is created every composition | Delete it. `derivedStateOf` pays only when output changes *strictly less often* than input |
| 6 | Recomposition never settles; the frame loop pins a core | **Backwards write**: writing snapshot state during composition that a *already-composed* scope has read; the runtime schedules another pass to converge | Move the write into an event handler, `LaunchedEffect`, or `SideEffect` |
| 7 | An expensive `remember` recomputes every frame | Unnecessary/unstable `remember` **key**: `remember(modifier)`, `remember(lambda)`, or a key that is a freshly-allocated object | Key on identity (`item.id`), or on nothing when the value is position-scoped |
| 8 | Scrolling a "short" list is fine in dev, dies with real data | Non-lazy `Column(Modifier.verticalScroll())` composes and measures **all** children | `LazyColumn`; see [Lazy layouts](#lazy-layouts) |
| 9 | Frame time spikes on first display of each item | Expensive work in composition: sorting, `SimpleDateFormat`, regex, `Bitmap` decode, JSON parse inside the composable body | Move to the ViewModel/repository; or `remember(key)` the result |
| 10 | Steady scroll, sawtooth GC, jank every ~2 s | **Allocations in draw**: `Path()`, `Brush.linearGradient()`, `Paint()`, `TextLayoutResult` created inside `Modifier.drawBehind { }` — that lambda runs per frame | `Modifier.drawWithCache { onDrawBehind { } }`; `rememberTextMeasurer()` |

Bug #6 deserves a mechanism note, because it is the one people cannot reproduce on demand. The
snapshot system tracks, for each `RecomposeScope`, the set of state objects it read. If composition
*writes* to a state object that a scope earlier in the same pass already read, the recorded read is
now stale — the runtime cannot know the value converged, so it invalidates that scope and runs
another composition pass. If the write is unconditional, the passes never stop. Compose does not
throw; it just burns the frame budget.

### 5 · Example

Bug #4 and #5 side by side — the same API, opposite errors:

```kotlin
@Composable
fun ProductList(products: ImmutableList<Product>, state: LazyListState) {
    // ❌ #4 UNDER-USE: this read makes ProductList recompose on every scroll pixel,
    //    because firstVisibleItemIndex is snapshot state that changes continuously.
    val showScrollToTop = state.firstVisibleItemIndex > 0

    // ✅ FIX for #4: derivedStateOf absorbs the high-frequency input and only
    //    invalidates readers when the Boolean actually flips (twice per session, not 600×).
    val showScrollToTopFixed by remember {
        derivedStateOf { state.firstVisibleItemIndex > 0 }
    }

    // ❌ #5 MISUSE: the output changes exactly as often as the input. This adds a
    //    DerivedSnapshotState object, a dependency record, and an extra read indirection
    //    for zero benefit. Just write `products.size`.
    val count by remember(products) { derivedStateOf { products.size } }

    // ❌ #5 MISUSE (worse): no remember → a new DerivedSnapshotState every composition,
    //    so the cached previous result is never reused. Strictly slower than no wrapper.
    val total = derivedStateOf { products.sumOf { it.priceCents } }.value

    Box {
        LazyColumn(state = state) {
            items(products, key = { it.id }) { ProductRow(it) }
        }
        AnimatedVisibility(visible = showScrollToTopFixed) { ScrollToTopButton(state) }
    }
}
```

And bug #6, broken → fixed:

```kotlin
// ❌ Backwards write: `selected` is read by this scope (via the if) and written by it.
@Composable
fun FilterChips(filters: List<Filter>, selected: MutableState<Filter?>) {
    if (selected.value == null) {
        selected.value = filters.first()   // write during composition to a value read above
    }
    // ...
}

// ✅ Fixed: derive the effective value instead of mutating, and let the caller own defaults.
@Composable
fun FilterChips(filters: ImmutableList<Filter>, selected: Filter?, onSelect: (Filter) -> Unit) {
    val effective = selected ?: filters.firstOrNull()
    // If a real default must be *committed*, do it once, off the composition path:
    LaunchedEffect(filters) {
        if (selected == null) filters.firstOrNull()?.let(onSelect)
    }
    // ...
}
```

### 6 · ⚠️ Caveats & gotchas

- **Strong skipping fixed bug #2 but not bug #3.** Automatic lambda memoisation removes the
  identity problem; it does nothing about reading state at the wrong tree depth.
- **`derivedStateOf` results are cached but recomputed lazily on read** — the computation runs on the
  reading thread, inside whatever phase read it. A heavy derivation is still heavy.
- **`remember` is not a cache with eviction.** A `remember` inside a `LazyColumn` item lives as long
  as the item is composed, and dies when it scrolls out of the reuse window. Do not use it for
  values you need to survive that.
- **Bug #10 hides behind "the GPU is slow".** Allocation-driven jank shows as periodic spikes at a
  fixed cadence, not as a uniformly slow frame. Check the memory profiler's allocation graph shape.
- **Fixing #8 by adding `LazyColumn` inside another scrolling container** produces an infinite-height
  constraint crash or silently composes everything. Only one scroller per axis.

### 7 · 🧠 Misconceptions

- 🧠 *"`derivedStateOf` is a performance win."* It is a *frequency reducer*. Applied where input and
  output frequencies match, it is strictly a loss — an extra object, an extra dependency edge, and a
  read indirection.
- 🧠 *"Wrapping everything in `remember` makes it faster."* `remember` costs a slot-table entry and a
  key comparison, and pins the value in memory for the scope's lifetime. `remember { 2 + 2 }` is
  slower than `2 + 2`.
- 🧠 *"Passing a lambda always causes recomposition."* Since strong skipping, lambdas that capture
  only stable values are memoised by the compiler. Passing `onClick = { viewModel.select(id) }` is
  no longer an automatic defect.
- 🧠 *"An infinite recomposition loop throws or logs."* It does not. It looks like a hot core and a
  warm phone. Only the Layout Inspector's ever-climbing counter reveals it.

### 8 · ✅❌ Pros & cons

| Fix | ✅ Gain | ❌ Cost |
|---|---|---|
| Stable types (`ImmutableList`) | Skippability across the whole call graph | `kotlinx-collections-immutable` dependency (~small, multiplatform); conversion allocations at the repository boundary |
| Lambda-passing (`() -> String`) instead of value-passing | Moves the read to the leaf; parent stops recomposing | Slightly worse readability; a lambda parameter is stable, so the *skip* check gets weaker, not stronger |
| `derivedStateOf` | Collapses N high-frequency ticks into M semantic changes | One `DerivedSnapshotState` object + dependency set per instance; useless or harmful when N ≈ M |
| Hoisting work into the ViewModel | Composition stays cheap; work becomes cancellable and testable | Requires a stable UI-model type; risks re-deriving on every emission if not cached there too |
| `drawWithCache` | Removes per-frame allocation; kills sawtooth GC | Cache is invalidated on size change; holding `Path`/`Brush` increases retained memory per node |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Not this |
|---|---|---|
| High-frequency source, low-frequency consumer (scroll → boolean) | `remember { derivedStateOf { } }` | Direct read in composition |
| Same frequency in and out | Plain expression | `derivedStateOf` |
| Value must survive config change / process death | ViewModel + `SavedStateHandle`, `rememberSaveable` | `remember` |
| Expensive pure transform of a parameter | `remember(param) { transform(param) }` | Recomputing in the body, or hoisting into a ViewModel that then re-derives per emission |
| Per-frame drawing objects | `drawWithCache` / `rememberTextMeasurer` | `drawBehind { Path() … }` |
| Default selection for a nullable state | Derive locally, or commit in `LaunchedEffect` | Write during composition |

### 10 · 🔍 How to observe it

| Bug class | Instrument | Signature in the tool |
|---|---|---|
| #1–#3, #7 | Layout Inspector recomposition counts | Counter climbs on an ancestor while leaves are stable |
| #4, #5 | Compiler report + counts | Node recomposes at scroll frequency |
| #6 | Layout Inspector | Counter climbs with **no user input** |
| #9 | Android Studio CPU profiler, "Java/Kotlin Method Trace" during scroll | App frames dominated by non-Compose stack frames |
| #10 | Memory profiler allocation graph, or Perfetto with `Modifier` trace markers enabled | Sawtooth allocation, periodic GC bars aligned with dropped frames |

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/performance/stability/diagnose>
- developer.android.com → *Compose performance* → "Follow best practices" and "Stability" pages
  (not linked: not fetched here).
- Cross-chapter: [04 · Compose Internals & State](04-compose-internals-and-state.md) — snapshot
  read/write tracking and the backwards-write rule.

---
## Lazy layouts

### 1 · In one line

`LazyColumn`/`LazyRow`/`LazyVerticalGrid`/`LazyVerticalStaggeredGrid` compose only what is visible
(plus a prefetch margin) on top of the shared `LazyLayout` primitive; `key` gives items identity and
`contentType` gives them a reuse pool.

### 2 · The problem it solves

`Column(Modifier.verticalScroll())` composes, measures and places **every** child, because
composition has no concept of visibility. A 2,000-row feed builds 2,000 subtrees of `LayoutNode`s
before the first frame. `RecyclerView` solved this with view recycling, at the price of the
`Adapter`/`ViewHolder`/`DiffUtil`/`ItemDecoration` ceremony, `notifyItemRangeChanged` payload
plumbing, and the ever-present "view is recycled with stale state" bug.

Lazy layouts solve the same problem one level up: instead of recycling *views*, they recycle
*composition slots*. There is no `ViewHolder` to bind, because the item lambda **is** the binding.

### 3 · Why it was designed this way

Two constraints shaped the design:

- **Subcomposition must be able to run during measurement.** How many items fit is only known once
  constraints are known, which is during layout — but composing an item is a *composition* activity.
  `SubcomposeLayout` exists precisely to allow composition to be driven from inside a measure pass.
  This is why lazy items cannot influence their parent's intrinsic size, and why
  `LazyColumn` inside `Column(verticalScroll())` is illegal: an infinite max-height constraint gives
  the measure policy no window to compute.
- **Identity cannot be positional.** Composition state lives in the slot table keyed by call-site
  position. If item identity were positional, every insert at the head would shift every remembered
  value by one. `key` decouples slot identity from index; `contentType` decouples *reuse
  compatibility* from identity.

### 4 · 🏗️ How it works internally

The scroll frame, end to end:

1. **`LazyListState`** holds `firstVisibleItemIndex` and `firstVisibleItemScrollOffset` as snapshot
   state. Scroll deltas from `Modifier.scrollable` update them.
2. The **item provider** (`LazyLayoutItemProvider`) is built from your `LazyListScope` lambda
   (`item {}` / `items(n) {}`). It is an *index → content* function plus `getKey(index)` and
   `getContentType(index)`. Building it does **not** compose anything.
3. The **measure policy** runs inside `SubcomposeLayout`. It walks forward from
   `firstVisibleItemIndex`, subcomposing and measuring items until the viewport is filled, then
   applies `beyondBoundsItemCount`/prefetch margins.
4. **Slot matching by key.** A `key → previous index` map is maintained between passes. If the data
   set reorders, the runtime finds each key's previous slot and *moves* it, preserving `remember`ed
   state, rather than reusing the slot at that position.
5. **Reuse by `contentType`.** When an item scrolls out, its composition is kept in a reuse pool
   tagged by its content type. A new item of the same content type reuses that composition's node
   structure (`ReusableComposeNode`), so the node tree is patched instead of rebuilt. A *different*
   content type cannot reuse it and pays a full composition.
6. **Prefetch.** `LazyLayoutPrefetchState` schedules composition and measurement of the next item
   **during idle time before the frame it is needed**, via the frame clock. Nested lazy layouts
   (a `LazyRow` inside a `LazyColumn` item) also participate, so a horizontal carousel does not
   compose from scratch the moment it becomes visible.
7. **Draw** records only the visible items' display lists.

`LazyVerticalGrid` and `LazyVerticalStaggeredGrid` share this machinery, adding span resolution
(`GridCells.Fixed`/`Adaptive`/`FixedSize`, `StaggeredGridCells`) and — for the staggered variant —
per-lane offset bookkeeping, which is why staggered grids are more sensitive to unstable item
heights.

**Paging 3** plugs in at layer 2: `collectAsLazyPagingItems()` turns a `Flow<PagingData<T>>` into a
`LazyPagingItems<T>` snapshot-state-backed list that also exposes `loadState`. Its `itemKey`/
`itemContentType` helpers exist because placeholders (`null` items) have no domain key.

### 5 · Example

The missing-key bug, with its real symptoms, then fixed:

```kotlin
// ❌ BROKEN: no key. Slot identity is positional.
@Composable
fun ContactList(contacts: ImmutableList<Contact>) {
    LazyColumn {
        items(contacts) { contact ->
            var expanded by remember { mutableStateOf(false) }
            ContactRow(contact, expanded, onToggle = { expanded = !expanded })
        }
    }
}
```

Observable failures — all three are the *same* bug and are routinely filed as three separate tickets:

| User action | What the user sees | Why |
|---|---|---|
| Expand Alice (index 2), then re-sort by "last active" so Bob lands at index 2 | **Bob's row is expanded, Alice's is collapsed** | `remember { mutableStateOf(false) }` lives in slot *position* 2 and is now read by Bob |
| Delete the first contact | The row *below* the deleted one briefly shows the deleted row's expanded state / scroll offset | Every slot shifted up one; state did not move with the data |
| Re-sort with `Modifier.animateItem()` on the row | Items **flash/cross-fade instead of sliding**; the wrong row animates | Without keys the animator cannot tell "moved" from "removed + inserted", so it plays a fade, not a placement animation |

```kotlin
// ✅ FIXED: key ties slot identity to domain identity; contentType groups reuse pools.
@Composable
fun ContactList(contacts: ImmutableList<Contact>, state: LazyListState = rememberLazyListState()) {
    LazyColumn(state = state) {
        items(
            items = contacts,
            key = { it.id },                                   // stable + unique + immutable
            contentType = { if (it.isPinned) "pinned" else "normal" },
        ) { contact ->
            var expanded by remember { mutableStateOf(false) }
            ContactRow(
                contact = contact,
                expanded = expanded,
                onToggle = { expanded = !expanded },
                modifier = Modifier.animateItem(),             // now animates correctly
            )
        }
    }
}
```

Paging 3 integration — note that `key`/`contentType` must tolerate `null` placeholders:

```kotlin
@Composable
fun FeedScreen(viewModel: FeedViewModel) {
    val items = viewModel.feed.collectAsLazyPagingItems()   // Flow<PagingData<FeedEntry>>

    LazyColumn {
        items(
            count = items.itemCount,
            key = items.itemKey { entry -> entry.id },       // handles placeholder indices
            contentType = items.itemContentType { entry -> entry.kind },
        ) { index ->
            when (val entry = items[index]) {                // triggers load-around
                null -> FeedPlaceholder()                    // placeholder slot
                else -> FeedRow(entry)
            }
        }

        when (items.loadState.append) {
            is LoadState.Loading -> item(contentType = "spinner") { AppendSpinner() }
            is LoadState.Error -> item(contentType = "error") { RetryRow(onRetry = items::retry) }
            else -> Unit
        }
    }
}
```

> 🟡 *`Modifier.animateItem()` supersedes the older `Modifier.animateItemPlacement()`; confirm the
> exact parameter names against the current Compose Foundation release notes before relying on the
> spec overloads.*

### 6 · ⚠️ Caveats & gotchas

- **Keys must be stable, unique and `Parcelable`-friendly.** Compose saves lazy item state keyed by
  the item key, so a key that changes across process death loses that state. `hashCode()` of a
  data class is *not* a safe key — collisions are silent state bleed.
- **A duplicate key throws.** Two items with the same key crash the lazy layout at runtime; this is
  the common failure when merging two paged sources.
- **`contentType` with too many distinct values defeats reuse.** One type per *structural shape*,
  not per item. `contentType = { it.id }` is a correctness-neutral, performance-destroying bug.
- **Nested same-axis scrolling.** `LazyColumn` inside `Column(Modifier.verticalScroll())` throws on
  infinite constraints. Use one lazy surface and `item {}` for the static header instead.
- **Fixed-height items are cheaper than measured ones.** A staggered grid with unbounded item heights
  recalculates lane offsets and can produce visible re-layout on fling.
- **`LazyListState.layoutInfo` is snapshot state that changes every scroll tick.** Reading it in
  composition is bug #4 from the previous section.
- **Reuse is not free of state.** A reused composition keeps its slot table shape; `remember`ed
  values are reset for a *different* key, but a `DisposableEffect` cleanup ordering surprise is
  possible if you hold external resources per item.

### 7 · 🧠 Misconceptions

- 🧠 *"`LazyColumn` is `RecyclerView`."* It recycles compositions, not views, and there is no
  `ViewHolder` bind step — but it also has **no** `RecycledViewPool` you can size or share between
  screens, and no `setHasFixedSize` equivalent.
- 🧠 *"Keys are for animations."* Keys are for **state identity**. Correct animation is a
  side-effect of correct identity.
- 🧠 *"Adding `key` costs performance."* It costs a map lookup per item and saves a full
  re-composition on every reorder. It is effectively always a win for mutable data.
- 🧠 *"Lazy layouts only compose visible items."* They compose visible items **plus** prefetch and
  `beyondBoundsItemCount` items. Do not assert "invisible ⇒ not composed" in tests.
- 🧠 *"Paging placeholders are free."* Each placeholder index is a real composed slot; give
  placeholders their own `contentType` so they never reuse a real row's node tree.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Composition cost | O(visible + prefetch) instead of O(total) — the difference between 12 subtrees and 2,000 | Subcomposition inside measure adds a fixed per-item overhead vs a plain `Column` for **short** lists (< ~10 fixed items, `Column` is cheaper) |
| Memory | Only visible compositions + a bounded reuse pool are retained | Reuse pool + key→index map + saved item state map are all retained per list; a 100k-item paged list retains a growing saved-state map if keys churn |
| Correctness | `key` preserves `remember`, scroll position and item animations across reorders | Duplicate keys throw at runtime; missing keys fail *silently* with wrong-row state |
| Reuse | `contentType` avoids rebuilding node trees for the same shape | Wrong granularity (too many types) silently disables reuse with no warning |
| Paging | Incremental load, `loadState` UI, placeholder support | Placeholders are composed slots; `itemKey`/`itemContentType` indirection is easy to forget |

### 9 · 🎯 When to use / avoid

| Use | Instead use |
|---|---|
| Any list whose length is data-driven or unbounded | — |
| Heterogeneous feed | `LazyColumn` + `contentType` per shape, **not** several stacked `LazyColumn`s |
| Fewer than ~10 items, all always visible | `Column` — no subcomposition overhead, participates in intrinsics |
| Two-dimensional uniform content | `LazyVerticalGrid` with `GridCells.Adaptive(minSize)` — do **not** nest `LazyRow` per row |
| Ragged image walls (Pinterest style) | `LazyVerticalStaggeredGrid`; avoid if item heights are unknown until image decode |
| Server-paged data | Paging 3 + `collectAsLazyPagingItems`; avoid hand-rolled "load more at index N-5" |
| A scrolling screen with one small list inside | One `LazyColumn` with `item {}` sections; never a nested same-axis scroller |

### 10 · 🔍 How to observe it

```kotlin
// Assert what is actually composed, in an instrumented test.
composeTestRule.onNodeWithTag("contact_list")
    .performScrollToIndex(500)
composeTestRule.onAllNodesWithTag("contact_row").fetchSemanticsNodes().size  // ≈ visible + prefetch

// Log the real visible window at runtime (read inside a snapshotFlow, never in composition).
LaunchedEffect(state) {
    snapshotFlow { state.layoutInfo.visibleItemsInfo.map { it.key } }
        .distinctUntilChanged()
        .collect { Log.d("Feed", "visible keys=$it") }
}
```

Perfetto/Macrobenchmark during a fling shows subcomposition and prefetch slices; a missing-key bug
shows up as full item composition on every reorder instead of a placement animation.

### 11 · 📚 References

- developer.android.com → *Lists and grids* (Compose) and *Lazy layout performance* (not linked:
  not fetched here).
- AndroidX Paging 3 documentation → `collectAsLazyPagingItems`, `itemKey`, `itemContentType`
  (not linked: not fetched here).
- Cross-chapter: [08 · View System & RecyclerView](08-view-system-and-recyclerview.md) for the
  `RecycledViewPool` comparison; [11 · Data & Persistence](11-data-and-persistence.md) for the
  Paging source side.

---

## Deferred reads & the phase model

### 1 · In one line

Compose runs three phases per frame — composition, layout, draw — and a snapshot read is registered
against whichever phase's observer is active, so moving a read into a `Modifier.offset { }` or
`graphicsLayer { }` lambda downgrades a full recomposition to a placement or a layer-property update.

### 2 · The problem it solves

A parallax header, a collapsing toolbar, a drag handle, a swipe-to-dismiss row — all read a
continuously changing value (scroll offset, drag delta, animation progress) and turn it into a
position or an alpha. Written naively, each of those reads sits in the composable body, so every
pixel of movement invalidates a `RecomposeScope`, re-runs composition, then layout, then draw. At
120 Hz that is 120 full pipeline passes per second for what is fundamentally a matrix translate that
the RenderThread could do for free.

In the View system the equivalent was obvious: `setTranslationY()` (RenderNode property, no layout)
versus `setLayoutParams()` (full layout pass). Compose hides that distinction behind uniform-looking
Kotlin, so it had to be re-exposed as *which lambda you write in*.

### 3 · Why it was designed this way

Compose could have made every modifier lazy. It did not, because lambda-based modifiers are strictly
harder to reason about: the value is read at an unspecified later time, so anything captured must
still be valid then. The design instead offers **paired overloads** — `Modifier.offset(x, y)` (value,
read in composition) and `Modifier.offset { IntOffset }` (lambda, read in layout) — and makes the
phase an explicit, opt-in decision at the call site.

The deeper reason is that the three phases have genuinely different invalidation costs and different
observers. `SnapshotStateObserver` is used with a different "scope" per phase; the layout and draw
observers exist so that a read performed while executing a placement lambda invalidates only
placement. Without separate observers, every read would have to conservatively invalidate
composition.

### 4 · 🏗️ How it works internally

| Phase | Runs | Invalidation entry point | Reads registered when you write… |
|---|---|---|---|
| **Composition** | Composable function bodies; emits/updates the `LayoutNode` tree | `RecomposeScope.invalidate()` | any state read directly in a `@Composable` body |
| **Layout — measure** | `MeasurePolicy.measure()`, modifier `LayoutModifierNode`s | `invalidateMeasurement()` | reads inside a `Modifier.layout { }` measure block |
| **Layout — placement** | The `placementBlock` returned by `layout(w, h) { }` | `invalidatePlacement()` | reads inside `Modifier.offset { }`, `Modifier.padding` lambda forms, placement blocks |
| **Draw** | `DrawModifierNode.draw()`, `graphicsLayer` property block | `invalidateDraw()` / layer property set | reads inside `Modifier.drawBehind { }`, `drawWithContent { }`, `graphicsLayer { }` |

The critical asymmetry: **placement is cheap and draw is cheaper**. Re-running a placement block
walks the already-measured children and assigns new positions — no re-measure, no re-composition.
`graphicsLayer { }` is cheaper still: its block sets properties on the node's `RenderNode`
(`translationX`, `alpha`, `scaleX`, `rotationZ`, `clip`, `renderEffect`). Changing a `RenderNode`
property does **not** re-record the display list; the RenderThread re-renders the existing display
list with a new transform. That is why alpha/translation animation via `graphicsLayer` can run at
full frame rate while the UI thread is idle.

Phases still run in order within a frame — you cannot read layout results during composition, which
is why `onGloballyPositioned`/`onSizeChanged` deliver results *after* the fact and writing state from
them can cause an extra frame.

> 🌍 **Real-world analogy:** Think of `SnapshotStateObserver` as **four separate clipboard sign-in sheets**—one hung at the door of the Menu Planner (`Composition`), one at the Measuring Table (`Layout — measure`), one at the Plating Counter (`Layout — placement`), and one at the Heat Lamp (`Draw / RenderNode`). Whichever room is currently active when your code opens `scrollState.value` is the room where your name gets written down. Next frame, when `scrollState.value` changes, the kitchen manager only pages the room whose clipboard has your name on it.

#### Step-by-Step Phase Trace: `Composition → Layout → Drawing` State-Read Matrix

Suppose `scrollY` (`MutableIntState`) ticks from `100` to `104` during a 120 Hz fling. Here is the exact runtime trace depending on **where** `scrollY.intValue` is read:

| Where `scrollY.intValue` is Read | Active Read Observer / Scope | Step 1: Composition (`RecomposeScope`) | Step 2a: Layout (`measure`) | Step 2b: Layout (`place`) | Step 3a: Draw (`Canvas` display list) | Step 3b: `RenderThread` (`RenderNode` props) | Typical CPU Cost per Frame |
|---|---|---|---|---|---|---|---|
| **`@Composable` body:** `Modifier.offset(y = scrollY.intValue.dp)` | Composition read observer (`Recomposer`) | 🔄 **Runs** (re-executes function, diffs `SlotTable`) | 🔄 **Runs** (if constraints/modifier changed) | 🔄 **Runs** | 🔄 **Runs** | 🔄 **Runs** | Highest (~0.5–3.0 ms illustrative) |
| **Measure block:** `Modifier.layout { m, c -> val p = m.measure(c.offset(vertical = -scrollY.intValue)) ... }` | `onCommitAffectingMeasure` | ⏭️ **Skipped** (0 recompositions) | 🔄 **Runs** (`invalidateMeasurement()`) | 🔄 **Runs** (`invalidatePlacement()`) | ⏭️ **Skipped** (unless size changed) | 🔄 **Runs** | Medium |
| **Placement lambda:** `Modifier.offset { IntOffset(0, -scrollY.intValue) }` | `onCommitAffectingLayoutModifier` | ⏭️ **Skipped** (0 recompositions) | ⏭️ **Skipped** (child size unchanged) | 🔄 **Runs** (`invalidatePlacement()`) | ⏭️ **Skipped** (display list reused) | 🔄 **Runs** | Low (~50–150 µs illustrative) |
| **Draw block:** `Modifier.drawBehind { drawRect(..., topLeft = Offset(0f, -scrollY.intValue.toFloat())) }` | `onCommitAffectingDraw` | ⏭️ **Skipped** | ⏭️ **Skipped** | ⏭️ **Skipped** | 🔄 **Runs** (`invalidateDraw()`, re-records display list) | 🔄 **Runs** | Low |
| **Layer block:** `Modifier.graphicsLayer { translationY = -scrollY.intValue.toFloat() }` | Layer property observer | ⏭️ **Skipped** | ⏭️ **Skipped** | ⏭️ **Skipped** | ⏭️ **Skipped** (existing display list kept!) | 🔄 **Updates `RenderNode` matrix only** | Near-zero UI thread cost |

### 5 · Example

A parallax header, before and after, with the measured consequence:

```kotlin
// ❌ BEFORE — every read happens in composition.
@Composable
fun ParallaxHeader(scrollState: ScrollState, maxScroll: Float) {
    val offset = scrollState.value                       // composition read: invalidates this scope
    Box(
        Modifier
            .offset(y = (-offset * 0.5f).dp)             // value overload → composition read
            .alpha(1f - offset / maxScroll)              // value overload → composition read
    ) {
        HeaderContent()                                  // recomposed on every scroll pixel
    }
}

// ✅ AFTER — reads are deferred into the phases that actually need them.
@Composable
fun ParallaxHeader(scrollState: ScrollState, maxScroll: Float) {
    Box(
        Modifier
            .offset {                                    // lambda overload → LAYOUT (placement)
                IntOffset(x = 0, y = (-scrollState.value * 0.5f).roundToInt())
            }
            .graphicsLayer {                             // lambda → DRAW (RenderNode property)
                alpha = 1f - scrollState.value / maxScroll
            }
    ) {
        HeaderContent()                                  // never recomposed while scrolling
    }
}
```

Per-phase consequence of one scroll event:

| Version | Composition | Measure | Placement | Draw record | RenderNode re-render |
|---|---|---|---|---|---|
| Before (value overloads) | ✅ header subtree | ✅ | ✅ | ✅ | ✅ |
| After — `offset { }` only | ❌ | ❌ | ✅ | ❌ | ✅ |
| After — `graphicsLayer { }` only | ❌ | ❌ | ❌ | ❌ | ✅ |

> ⚠️ The optimisation is **negated** if anything inside `HeaderContent()` also reads
> `scrollState.value` in its own body. Deferral is a property of the *read site*, not of the modifier
> chain. One stray composition read re-arms the whole subtree.

Same principle, drag gesture:

```kotlin
// ✅ Offset lives in a plain mutable float; only the placement lambda reads it.
@Composable
fun DraggableCard(content: @Composable () -> Unit) {
    var dragX by remember { mutableFloatStateOf(0f) }    // FloatState: no autoboxing
    Box(
        Modifier
            .offset { IntOffset(dragX.roundToInt(), 0) }
            .pointerInput(Unit) {
                detectHorizontalDragGestures { _, delta -> dragX += delta }
            },
        content = { content() },
    )
}
```

### 6 · ⚠️ Caveats & gotchas

- **`Modifier.offset { }` does not affect measurement.** The child keeps its measured size and can be
  drawn outside its parent's bounds unless something clips. Use `Modifier.layout { }` when the parent
  must actually resize.
- **`graphicsLayer` moves *pixels*, not *hit testing*… except it does.** Compose applies the layer
  transform to pointer input coordinates, unlike naive canvas transforms — but content translated
  outside the parent's bounds still won't receive touches if the parent clips.
- **`mutableStateOf(0f)` autoboxes.** Use `mutableFloatStateOf` / `mutableIntStateOf` for values
  written every frame; that is one avoided allocation per frame per value.
- **Deferring a read does not make the work cheap** — it makes the *invalidated scope* smaller. A
  placement lambda that runs an O(n) layout calculation is still O(n) per frame.
- **`onGloballyPositioned` → `mutableStateOf` → read in composition** creates a one-frame lag and,
  if unguarded, a layout ↔ composition loop.
- **The `padding` value overload is a composition read**, and it is the most common accidental one:
  `Modifier.padding(top = animatedDp)` re-composes; `Modifier.offset { }` does not.

### 7 · 🧠 Misconceptions

- 🧠 *"Deferred reads skip the layout phase."* `offset { }` skips *composition and measure*;
  placement still runs. Only draw-phase reads (`graphicsLayer`) skip layout entirely.
- 🧠 *"`graphicsLayer` is a performance feature."* It is a *phase* feature. It creates or configures
  a render layer, which costs memory and can cost an offscreen buffer — see
  [the rendering path](#the-rendering-path).
- 🧠 *"Compose recomposes the whole screen on any state change."* It invalidates the nearest enclosing
  `RecomposeScope` that read the state. The reason screens *look* like they fully recompose is that
  the read was placed at the top of the screen composable.
- 🧠 *"Phases are threads."* All three run on the UI thread within one frame; only the final
  rendering of recorded display lists moves to the RenderThread.

### 8 · ✅❌ Pros & cons

| Technique | ✅ Gain | ❌ Cost |
|---|---|---|
| `Modifier.offset { }` | Composition + measure skipped; typical parallax goes from ~60 recompositions/s to 0 | Content can overflow parent bounds; no effect on measured size; lambda captures must stay valid |
| `Modifier.graphicsLayer { }` | Layout + draw-record skipped; RenderNode property update only | Allocates/uses a render layer; `CompositingStrategy.Offscreen` costs an offscreen buffer (width × height × 4 bytes) |
| Lambda parameters (`() -> Float`) across composable boundaries | Read site moves to the leaf | Weakens skipping (a function type is stable, so the parent can no longer skip on value equality) |
| `mutableFloatStateOf` | No boxing on per-frame writes | Only for primitives; no nullable form |
| Reading in `snapshotFlow` instead of composition | Moves observation off the frame path entirely | Adds a coroutine; one-frame latency |

### 9 · 🎯 When to use / avoid

| Goal | Use | Avoid |
|---|---|---|
| Move something visually, size unchanged | `Modifier.offset { }` | `Modifier.padding(animatedDp)` |
| Fade / scale / rotate / blur | `Modifier.graphicsLayer { }` | `Modifier.alpha(value)` in a hot path |
| Parent must resize with the child | `Modifier.layout { }` or `animateContentSize()` | `offset { }` — it does not change measured size |
| Value derived from scroll that changes rarely | `derivedStateOf` in composition | Deferred read of a value the *composition* legitimately needs |
| Reacting to layout results | `onSizeChanged` + `snapshotFlow` | Writing state from `onGloballyPositioned` and reading it in the same composable |

### 10 · 🔍 How to observe it

- **Layout Inspector recomposition counts** on the header node: they should be flat while scrolling.
- **Perfetto with Compose tracing** (`androidx.compose.runtime:runtime-tracing`) shows named slices
  per phase; a correct deferral shows placement slices with no composition slices.
- **Developer Options → "Profile HWUI rendering"** (on-screen bars) separates UI-thread from
  RenderThread cost — a graphicsLayer-only animation shows almost no UI-thread bar.
- Quick sanity check: put `SideEffect { Log.d("Header", "recomposed") }` in the header. If it logs
  while you scroll, the deferral is broken.

### 11 · 📚 References

- developer.android.com → *Jetpack Compose phases* and *Compose performance → Defer reads*
  (not linked: not fetched here).
- Cross-chapter: [04 · Compose Internals & State](04-compose-internals-and-state.md) for
  `SnapshotStateObserver`; [Animation](#animation) below for `Animatable` + `graphicsLayer` pairing.

---

## The rendering path

### 1 · In one line

After draw, Compose hands recorded `RenderNode` display lists to the RenderThread, which issues GPU
commands — so "make composition faster" is irrelevant when the bottleneck is overdraw, text
measurement, or a layer you created for no reason.

### 2 · The problem it solves

The whole hardware-accelerated pipeline exists because doing rasterisation on the UI thread, in
software, made every animation compete with application logic. HWUI's answer (since Android 4.x /
5.0) was: record drawing as an immutable command list, hand it to a dedicated thread, replay on the
GPU. `RenderNode` then made *properties* (transform, alpha, clip) separable from *content* (the
display list), which is what makes a translation animation free.

Compose inherits all of it. The value it adds is that a Compose `LayoutNode` maps to a `RenderNode`
only where a layer is needed, instead of the View system's one-`RenderView`-per-`View`.

### 3 · Why it was designed this way

The constraint is bandwidth, not arithmetic. A 1080×2400 screen at 120 Hz is ~1.24 GB/s for a single
opaque pass; each extra layer of overdraw multiplies that. So the design goal is to minimise
*fragments written*, not draw calls. That is why:

- `graphicsLayer` defaults to `CompositingStrategy.Auto` — allocate an offscreen buffer only when
  the effect requires it (`alpha < 1f` with overlapping content, `renderEffect`, `compositingStrategy
  = Offscreen`).
- `clipToBounds` is *not* on by default: clipping costs a scissor/stencil operation, so Compose makes
  you ask for it.
- Text layout is cached aggressively, because shaping is CPU-bound and dwarfs rasterisation.

### 4 · 🏗️ How it works internally

**Compose → RenderNode.** Each `LayoutNode` that owns a layer (because a `graphicsLayer` modifier is
present, or because the runtime inserted one) has an associated `RenderNode`
(`GraphicsLayerOwnerLayer` on modern API levels; `RenderNodeLayer`/`ViewLayer` historically).
`DrawModifierNode.draw()` writes into a `Canvas` that records into that node's display list.

**Two kinds of invalidation:**

| Change | What re-runs | Cost |
|---|---|---|
| `RenderNode` **property** (`translationX`, `alpha`, `scaleX`, `rotationZ`, `clipToBounds`) | Nothing on the UI thread; RenderThread re-renders existing display lists | ~free |
| `RenderNode` **content** (`invalidateDraw()`) | Draw modifier re-executes, display list re-recorded, then re-rendered | UI thread work + upload |

**RenderThread → GPU.** The RenderThread syncs the dirty display lists from the UI thread (a short
blocking handoff), translates them to Skia/`SkiaRecordingCanvas` operations, and submits to the GPU.
A frame misses its deadline if *either* thread overruns, which is why UI-thread-only profiling lies.

Key rendering mechanics that dominate frame time after composition and layout finish:

- **Overdraw.** Every opaque pixel written more than once is wasted bandwidth. In Compose the usual
  sources are: a `Surface` with a background inside another `Surface` with a background; a full-screen
  `Box(Modifier.background(...))` behind an opaque `Scaffold`; and scrim/gradient overlays drawn over
  already-opaque content.
- **`clipToBounds` and layers.** `Modifier.clipToBounds()` sets the clip on the layer, cheap and
  rectangular. `Modifier.clip(RoundedCornerShape(16.dp))` on non-rectangular shapes may force an
  offscreen pass — a rounded-corner clip on a large scrolling image is a classic bandwidth sink; a
  rounded-corner *background* on the same node is nearly free.
- **`drawWithCache`.** `Modifier.drawBehind { }` executes its lambda **every draw**. `drawWithCache { }`
  executes its *outer* block only when size or read state changes, and its `onDrawBehind`/
  `onDrawWithContent` block per draw — so `Path`, `Brush`, and shader objects are built once.
- **Text measurement.** Text is the most expensive common Compose operation: font resolution → shaping
  (HarfBuzz) → line breaking → `TextLayoutResult`. `Text()` caches its layout across recompositions
  when style/constraints/text are unchanged. If you measure text manually in a draw or layout lambda,
  `rememberTextMeasurer()` returns a `TextMeasurer` with an internal LRU cache — without it you re-shape
  every frame.

> 🎨 **Going beyond standard modifiers — Custom `Canvas`, AGSL Shaders & Hardware Surfaces:** When UI effects require custom geometry, `BlendMode` offscreen compositing, per-pixel GPU math (**AGSL `RuntimeShader` & `RenderEffect`**), or live hardware surfaces (**CameraX** viewfinders, **BLE**, **NFC**), jump to [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md).

> 💡 **Why release + R8 + Baseline Profiles is mandatory before judging any of this:** Compose is a
> library of many small methods on the hot path. In a debug build, none of it is AOT-compiled for your
> call graph; ART interprets, then JITs after enough invocations. R8 additionally inlines, removes dead
> composable branches, and changes DEX layout. A Baseline Profile pre-compiles the startup and
> scroll-critical methods so the first frames are not interpreted. The practical consequence: **debug
> Compose can be several times slower than release on first-run paths**, and the *ranking* of costs
> differs, not just the magnitude. A conclusion drawn in debug is not evidence.

### 5 · Example

```kotlin
// ❌ BEFORE: allocates a Brush and a Path on every single draw; the shader is
//    re-created per frame, and text is re-shaped per frame.
@Composable
fun PriceBadge(label: String, progress: Float) {
    val measurer = rememberTextMeasurer()
    Box(
        Modifier
            .size(120.dp, 40.dp)
            .drawBehind {
                val brush = Brush.horizontalGradient(listOf(Color.Cyan, Color.Blue)) // per frame
                val path = Path().apply {                                            // per frame
                    moveTo(0f, size.height); lineTo(size.width * progress, 0f); close()
                }
                drawPath(path, brush)
                drawText(measurer.measure(label), topLeft = Offset(8f, 8f))          // re-shaped
            }
    )
}

// ✅ AFTER: the outer block runs only when size (or a read state) changes.
@Composable
fun PriceBadge(label: String, progress: Float) {
    val measurer = rememberTextMeasurer()                       // internal layout cache
    // Measure once per (label, style, constraints); reuse the TextLayoutResult.
    val layout = remember(label) { measurer.measure(AnnotatedString(label)) }
    Box(
        Modifier
            .size(120.dp, 40.dp)
            .drawWithCache {
                val brush = Brush.horizontalGradient(listOf(Color.Cyan, Color.Blue))
                val path = Path().apply {
                    moveTo(0f, size.height); lineTo(size.width, 0f); close()
                }
                onDrawBehind {
                    // Per-frame work only: scale the static path instead of rebuilding it.
                    scale(scaleX = progress, scaleY = 1f, pivot = Offset.Zero) {
                        drawPath(path, brush)
                    }
                    drawText(layout, topLeft = Offset(8f, 8f))
                }
            }
    )
}
```

Layer decision, made explicitly:

```kotlin
// 🟢 Worth a layer: the whole subtree fades as one unit, so an offscreen buffer
//    prevents the "each child fades independently and shows through the others" artefact.
Modifier.graphicsLayer {
    alpha = fadeProgress
    compositingStrategy = CompositingStrategy.Offscreen
}

// 🔺 Rarely correct: a layer on every row of a long list. Each one is a RenderNode
//    plus potentially a buffer; the scroll translation was already free without it.
```

### 6 · ⚠️ Caveats & gotchas

- **`alpha` on a container with overlapping children is not the same as alpha on each child.** The
  correct-looking result needs an offscreen buffer; that buffer is `w × h × 4` bytes of GPU memory
  and a bandwidth round trip.
- **`Modifier.shadow()` / high `elevation` in a scrolling list** re-renders shadow geometry per frame
  and is a frequent unexplained-jank source on low-end GPUs.
- **`clip` with a non-rectangular shape on large content** can force an extra pass. Prefer drawing a
  rounded *background* over clipping when the content does not actually overflow.
- **`Brush.linearGradient` created at composition time is still fine**; the sin is creating it inside
  the per-frame draw lambda.
- **`TextMeasurer`'s cache is keyed by text + style + constraints + density + layout direction.**
  Changing any of them per frame (e.g. animating font size) defeats it entirely.
- **RenderThread cost is invisible to the Android Studio CPU profiler's default view.** Use Perfetto,
  the on-screen GPU rendering bars, or `FrameTimingMetric`.
- **`drawWithCache` invalidates on size change** — a node that resizes every frame gets no caching.

### 7 · 🧠 Misconceptions

- 🧠 *"Fewer recompositions ⇒ fewer dropped frames."* Recomposition is one of five stages. Frames are
  routinely lost to overdraw, image decode, text shaping, GC, and GPU queueing with zero
  recomposition.
- 🧠 *"`graphicsLayer` always helps."* It helps when it converts content invalidation into property
  updates. It hurts when it adds a buffer for content that was going to be re-recorded anyway.
- 🧠 *"Compose creates a RenderNode per composable."* It creates layers where semantics require one.
  A plain `Text` inside a `Column` does not own a layer.
- 🧠 *"Overdraw is a legacy View problem."* Nested `Surface`s and full-bleed backgrounds make it just
  as easy in Compose; the Developer Options overdraw debug view still works and still applies.
- 🧠 *"Baseline Profiles are a startup-only optimisation."* They cover any method you exercise in the
  generator flow, including scroll and animation paths.

### 8 · ✅❌ Pros & cons

| Decision | ✅ | ❌ |
|---|---|---|
| `graphicsLayer` for transform/alpha animation | Animation becomes a RenderThread property update; UI thread free | One `RenderNode` per layer; `Offscreen` strategy costs a `w×h×4` byte buffer + bandwidth |
| `drawWithCache` | Removes per-frame allocation; stops sawtooth GC | Retains cached `Path`/`Brush`/shader per node for the node's lifetime |
| `rememberTextMeasurer` + cached `TextLayoutResult` | Skips shaping (the dominant text cost) | Cache keyed on style+constraints; animated text properties bypass it |
| `clipToBounds()` | Cheap rectangular scissor; prevents overdraw of offscreen content | Prevents intentional overflow (shadows, tooltips, badge overhang) |
| Judging perf only in release+R8+Baseline Profile | The only numbers that describe user experience | Slow inner loop: build + install + benchmark run measured in minutes |

### 9 · 🎯 When to use / avoid

| Situation | Do | Don't |
|---|---|---|
| Fading a group as one unit | `graphicsLayer { alpha; compositingStrategy = Offscreen }` | Apply `.alpha()` to each child |
| Translating/scaling during scroll or drag | `graphicsLayer { }` / `offset { }` lambdas | Recompose with new dp values |
| Custom decoration behind content | `drawWithCache { onDrawBehind { } }` | `drawBehind { }` with allocations |
| Text drawn on a `Canvas` | `rememberTextMeasurer()` + cached `TextLayoutResult` | `measurer.measure()` inside the draw lambda |
| Rounded avatar in a long list | `Modifier.clip(CircleShape)` on the small image only | Clip the whole row |
| Deciding whether an optimisation worked | Macrobenchmark `FrameTimingMetric` on release | Debug-build stopwatch or "feels smoother" |

### 10 · 🔍 How to observe it

```bash
# On-screen: Developer options → Debug GPU overdraw (blue=1×, green=2×, pink=3×, red=4×+)
adb shell setprop debug.hwui.overdraw show
adb shell setprop debug.hwui.overdraw false

# Frame-by-frame breakdown including RenderThread and GPU completion
adb shell dumpsys gfxinfo <package> framestats
```

For attribution use Perfetto: the `Choreographer#doFrame` slice on the UI thread, the
`DrawFrame` slice on RenderThread, and the FrameTimeline track showing which side missed. In
Macrobenchmark, `FrameTimingMetric` reports `frameDurationCpuMs` percentiles against a release build.

### 11 · 📚 References

- developer.android.com → *Reduce overdraw*, *Compose graphics — `graphicsLayer`*, and
  *Hardware acceleration* (not linked: not fetched here).
- Cross-chapter: [14 · Performance & Memory](14-performance-and-memory.md) for Perfetto and HWUI in
  depth; [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) for why R8 changes the
  numbers; [12 · Networking, Serialization & Images](12-networking-serialization-images.md) for
  image decode cost in lists; [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md)
  for custom `Canvas` pipelines, AGSL `RuntimeShader`s, and hardware viewfinders.

---
## Baseline & Startup Profiles for Compose

### 1 · In one line

Baseline Profiles ship a list of hot classes/methods that ART compiles ahead of time at install, so
Compose's many small runtime methods are not interpreted on the user's first scroll — and
Macrobenchmark's `FrameTimingMetric` is how you prove it.

### 2 · The problem it solves

Compose's rendering pipeline is spread across hundreds of small methods in `runtime`, `ui`,
`foundation` and `material3`. Without profile guidance, ART installs the app as (mostly) uncompiled
DEX and relies on JIT: the first execution of every one of those methods is interpreted, and only
after enough invocations does the JIT produce native code — and only then does the profile get
written back for the *next* boot. The user's first launch and first fling are the slowest ones they
will ever see, and they are exactly the ones that decide retention.

Before Baseline Profiles, the only mitigations were "ship fewer classes" and `dexlayout`/multidex
ordering tricks. Cloud Profiles (aggregated from Play) helped, but only after enough installs and
only for popular apps.

### 3 · Why it was designed this way

The trade-off is install time and storage versus runtime speed. Full AOT (`speed`) compilation of a
large app is slow to install and bloats storage; pure JIT is fast to install and slow to run.
Profile-guided compilation is the middle: compile only what a *representative user journey*
actually executes. That is why the profile is generated by running a **Macrobenchmark test**, not by
static analysis — the tool needs the dynamic call set, including the reflective and interface-dispatch
paths a static analyser cannot see.

`ProfileInstaller` exists because the compiled profile must reach ART. On API 24–30 the AndroidX
library writes the profile into the app's profile file at first run and requests background
compilation; from API 31 the platform installer consumes the baseline profile at install time.

### 4 · 🏗️ How it works internally

1. A `:baselineprofile` Gradle module runs a Macrobenchmark that drives the critical journey
   (cold start → scroll the feed → open a detail screen).
2. The instrumentation captures ART's profile for those interactions and emits a
   **human-readable rules file** (`baseline-prof.txt`) of class and method descriptors with flags
   (`H` hot, `S` startup, `P` post-startup).
3. The AGP `baselineprofile` plugin merges that file into the release artifact as
   `assets/dexopt/baseline.prof` (binary form) plus its metadata.
4. On install (API 31+) or first run via `androidx.profileinstaller` (API 24–30), ART compiles the
   listed methods AOT.
5. **Startup Profiles** are a related but distinct output: they additionally drive **DEX layout**, so
   startup-critical classes are placed together in the DEX files, reducing page faults and improving
   locality during the launch sequence. Baseline Profiles say *what to compile*; startup profiles
   also influence *where it lives*.

`FrameTimingMetric` on the measurement side reads the platform's frame timeline for the measured
package and reports `frameDurationCpuMs` (and overrun) percentiles — P50/P90/P95/P99 — across
iterations. `StartupTimingMetric` reports `timeToInitialDisplay`/`timeToFullDisplay`.

`CompilationMode` in the benchmark controls what you are measuring: `CompilationMode.None()` (worst
case, no AOT), `CompilationMode.Partial(baselineProfileMode = BaselineProfileMode.Require)` (what
users get), `CompilationMode.Full()` (upper bound). Comparing `None` vs `Partial` is how you quantify
the profile's value.

### 5 · Example

```kotlin
// :baselineprofile module — generates the rules by driving the real journey.
@RunWith(AndroidJUnit4::class)
class FeedBaselineProfile {
    @get:Rule val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(packageName = "com.example.app") {
        pressHome()
        startActivityAndWait()                       // cold start path
        // Exercise the Compose paths you care about: composition, layout, draw, prefetch.
        // NOTE: UiAutomator's By.res() only finds Compose nodes if the app opts in with
        // Modifier.semantics { testTagsAsResourceId = true } at the root.
        device.findObject(By.res("feed_list")).also { list ->
            list.setGestureMargin(device.displayWidth / 5)
            repeat(3) { list.fling(Direction.DOWN) }
        }
        device.findObject(By.res("feed_row")).click()  // detail screen composition
        device.waitForIdle()
    }
}

// :macrobenchmark module — proves the effect on frames.
@RunWith(AndroidJUnit4::class)
class FeedScrollBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test fun scrollNoCompilation() = scroll(CompilationMode.None())

    @Test fun scrollWithBaselineProfile() = scroll(
        CompilationMode.Partial(baselineProfileMode = BaselineProfileMode.Require)
    )

    private fun scroll(mode: CompilationMode) = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        compilationMode = mode,
        startupMode = StartupMode.WARM,
        iterations = 10,
    ) {
        startActivityAndWait()
        device.findObject(By.res("feed_list")).fling(Direction.DOWN)
        device.waitForIdle()
    }
}
```

Runtime side — the profile must be installable:

```kotlin
// app/build.gradle.kts
dependencies {
    // Required for API 24–30 to write and trigger compilation of the shipped profile.
    implementation("androidx.profileinstaller:profileinstaller:<version>")
}
```

### 6 · ⚠️ Caveats & gotchas

- **A profile generated from an unrepresentative journey is dead weight.** If your generator only
  cold-starts and never scrolls, the scroll path stays interpreted.
- **Emulators are acceptable for generation on recent AGP but not for measurement.** Frame timing
  numbers from an emulator are meaningless.
- **`BaselineProfileMode.Require` fails the test if the profile was not applied** — that is the point;
  `Warn` silently measures the wrong thing.
- **Profiles are keyed to the compiled artifact.** A profile generated before an R8 mapping change
  can miss renamed methods; regenerate on the same commit as the release, in CI.
- **Verify on device**: `adb shell dumpsys package dexopt | grep -A1 <package>` should show a
  profile-guided compilation reason, not `verify`.
- **Do not benchmark a debuggable build.** Use a `benchmark` build type with `debuggable = false`
  and `profileable`.

### 7 · 🧠 Misconceptions

- 🧠 *"Baseline Profiles replace R8."* They are orthogonal: R8 decides *what code exists*, the
  profile decides *what is AOT-compiled*. Both, or your release numbers are neither.
- 🧠 *"Only startup benefits."* Any method in the profile benefits — scroll, animation, first
  navigation. This is why the generator should fling the list.
- 🧠 *"Compose ships its own profile so I don't need one."* AndroidX libraries do ship profiles for
  their own code; your app code, your composables, and your call graph through the libraries are not
  covered.
- 🧠 *"Cloud Profiles make this unnecessary."* They arrive later, cover only some users, and do
  nothing for the first release of a new version.
- 🧠 *"`FrameTimingMetric` measures the GPU."* It reports frame durations from the platform frame
  timeline — use `dumpsys gfxinfo`/Perfetto if you need the RenderThread/GPU split.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Runtime | Removes interpretation from covered paths — the largest single win available to a Compose app's first-run experience | Benefit is bounded by journey coverage; uncovered screens are unchanged |
| Binary size | Rules file is text, compiled form is compact | Still adds an asset + metadata to every release APK/AAB |
| Install | API 31+ compiles at install with no first-run cost | API 24–30 pays a background compilation after first launch via `ProfileInstaller` |
| Build/CI | Fully automatable with the `baselineprofile` plugin | Generation requires a device/emulator in CI and adds minutes per release build |
| Confidence | `CompilationMode.None` vs `Partial` is a real A/B | Requires a stable physical device; noisy shared CI hardware invalidates percentiles |

### 9 · 🎯 When to use / avoid

| Use | Instead / avoid |
|---|---|
| Every production Compose app | — this is not optional at release quality |
| Journey covering start + primary list scroll + primary detail | Not a 40-step exhaustive script: profile size and generation time grow, marginal benefit falls |
| `CompilationMode.Partial(Require)` for release-representative numbers | `CompilationMode.None()` only as the *baseline* arm of a comparison |
| `StartupTimingMetric` for launch work | `FrameTimingMetric` for scroll/animation work — do not mix the two into one verdict |
| Regenerate per release in CI | Hand-editing `baseline-prof.txt` |

### 10 · 🔍 How to observe it

```bash
# Did the profile actually get applied on device?
adb shell dumpsys package dexopt | grep -A 2 com.example.app
# Look for a profile-guided status rather than "verify".

# Confirm the profile is inside the artifact
unzip -l app-release.aab | grep -i baseline
```

Macrobenchmark writes JSON + a Perfetto trace per iteration into the module's build output; open the
trace to see which frames overran and on which thread.

### 11 · 📚 References

- developer.android.com → *Baseline Profiles*, *Macrobenchmark*, and *`ProfileInstaller`*
  (not linked: not fetched here).
- Cross-chapter: [14 · Performance & Memory](14-performance-and-memory.md) — full Macrobenchmark and
  startup-metric treatment; [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) —
  the `baselineprofile` plugin and release wiring. This section deliberately covers only the
  **Compose-specific** angle: what to put in the generator journey and why Compose needs it more
  than a View app does.

---

## Animation

### 1 · In one line

`animate*AsState` for declarative target values, `Animatable` for gesture-driven interruptible
motion, `updateTransition` for coordinated multi-property changes — all driven by a
`MonotonicFrameClock` that suspends until the next frame.

### 2 · The problem it solves

`ObjectAnimator`/`ViewPropertyAnimator` had two structural problems. First, an animation was a
*separate object* from state, so an interrupted animation left the View in a position the app's data
model knew nothing about — the "animation finished but the flag was already toggled back" class of
bug. Second, interruption was crude: `cancel()` stopped at the current value with no velocity
continuity, so a fling caught mid-flight and re-flung looked broken.

Compose's answer is that animation is **state**: an animating value *is* a snapshot state object, so
reading it during layout or draw participates in normal invalidation, and interrupting it is
structured coroutine cancellation with velocity preserved.

### 3 · Why it was designed this way

The frame clock is the key design choice. `withFrameNanos { }` suspends the calling coroutine until
the next frame callback; on Android the implementation is backed by `Choreographer`. Because every
animation is a coroutine suspended on that clock, three properties fall out for free:

- **Cancellation** is structured — leaving composition cancels the animation scope.
- **Coordination** is automatic — all animations resume in the same frame callback, so they cannot
  drift relative to each other.
- **Testability** — substitute a `TestMonotonicFrameClock` and drive time deterministically instead
  of sleeping.

Spring is the *default* spec (not `tween`) because physically-based motion is interruptible in a way
duration-based motion is not: a spring has a current velocity, so retargeting mid-flight is a
continuous operation, whereas retargeting a `tween` requires restarting a duration.

### 4 · 🏗️ How it works internally

| API | Shape | Interruptible | Use |
|---|---|---|---|
| `animateFloatAsState` / `animateDpAsState` / `animateColorAsState` … | `State<T>`, target-driven | Retargets smoothly (spring keeps velocity) | Declarative state → value |
| `Animatable<T, V>` | Object you own, suspend functions | Fully — `animateTo`, `snapTo`, `stop`, `animateDecay` | Gestures, flings, imperative sequencing |
| `updateTransition(state)` | `Transition<S>` with child `animateX` | Retargets as a group | Several properties driven by one enum/state |
| `AnimatedVisibility` | Enter/exit of a subtree | Reversible mid-flight | Show/hide with enter+exit specs |
| `AnimatedContent` | Swap between contents of `S` | Yes, with `ContentTransform` | Content that *changes*, not just appears |
| `Crossfade` | Simple fade between contents | Yes | The trivial case of `AnimatedContent` |
| `rememberInfiniteTransition` | Never-ending loop | n/a (cancel by leaving composition) | Shimmer, pulsing indicators |
| `Modifier.animateContentSize()` | Animates the node's measured size change | Yes | Expanding cards, growing text |

Under the hood, `animate*AsState` is `Animatable` plus a `LaunchedEffect` that calls `animateTo`
whenever the target changes — which is why it retargets rather than restarts.

**`Animatable` internals.** It holds a value, a velocity vector, optional bounds
(`updateBounds(lower, upper)`), and a mutator mutex. Starting a new animation on the same
`Animatable` **cancels the previous one** through that mutex — this is the mechanism that makes
"user grabs a flying card" work: `stop()` (or a new `animateTo`) cancels the fling, and
`animateDecay(initialVelocity)` can continue from the measured velocity.

**Specs.** `spring(dampingRatio, stiffness)` — no duration, physics-derived; `tween(durationMillis,
delayMillis, easing)` — fixed duration; `keyframes { durationMillis = …; value at ms with easing }` —
explicit waypoints. `AnimationVector` is how arbitrary types animate: a `TwoWayConverter` decomposes
`Dp`/`Color`/`Offset`/`IntSize` into 1–4 floats, animates those, and reassembles.

**`LookaheadScope`** runs a speculative pre-measure pass so children can know their *destination*
size/position before the real pass, which is what makes "animate from where it will be" possible.
`SharedTransitionLayout` builds on it: it provides a `SharedTransitionScope`, and matched
`Modifier.sharedElement(rememberSharedContentState(key = "image"), animatedVisibilityScope)` /
`Modifier.sharedBounds(...)` pairs are animated between an outgoing and incoming composable, with the
element rendered into an overlay so it can escape both parents' clip bounds.
`sharedElement` is for *identical* content (hero image); `sharedBounds` is for *visually different*
content sharing a container (the container-transform pattern, and the recommended choice for `Text`
because it survives font/colour changes).

> 🟡 *`SharedTransitionLayout`, `Modifier.sharedElement` and `Modifier.sharedBounds` are documented as
> the current high-level shared-element APIs, and several of them have carried an opt-in
> experimental annotation. Verify the current stability/annotation state against the Compose
> Animation release notes before making them load-bearing in a design system.*

### 5 · Example

Gesture-driven, interruptible swipe-to-dismiss — the case `animate*AsState` cannot express:

```kotlin
@Composable
fun SwipeToArchive(onArchive: () -> Unit, content: @Composable () -> Unit) {
    val offsetX = remember { Animatable(0f) }          // owns value AND velocity
    val scope = rememberCoroutineScope()
    val threshold = with(LocalDensity.current) { 96.dp.toPx() }

    Box(
        Modifier
            .graphicsLayer { translationX = offsetX.value }   // draw-phase read: no recomposition
            .pointerInput(Unit) {
                val tracker = VelocityTracker()
                detectHorizontalDragGestures(
                    onDragStart = { tracker.resetTracking() },
                    onHorizontalDrag = { change, delta ->
                        tracker.addPosition(change.uptimeMillis, change.position)
                        // snapTo cancels any in-flight animation and follows the finger exactly.
                        scope.launch { offsetX.snapTo(offsetX.value + delta) }
                    },
                    onDragEnd = {
                        val velocity = tracker.calculateVelocity().x
                        scope.launch {
                            if (offsetX.value < -threshold) {
                                // Continue with the user's real velocity — no visual discontinuity.
                                offsetX.animateTo(-size.width.toFloat(), initialVelocity = velocity)
                                onArchive()
                            } else {
                                offsetX.animateTo(0f, initialVelocity = velocity)
                            }
                        }
                    },
                    onDragCancel = { scope.launch { offsetX.animateTo(0f) } },
                )
            },
        content = { content() },
    )
}
```

Coordinated multi-property change with one source of truth:

```kotlin
enum class CardState { Collapsed, Expanded }

@Composable
fun ExpandableCard(state: CardState) {
    val transition = updateTransition(state, label = "card")
    // All three stay in lockstep because they share one frame-clock-driven transition.
    val corner by transition.animateDp(label = "corner") {
        if (it == CardState.Expanded) 0.dp else 16.dp
    }
    val elevation by transition.animateDp(label = "elevation") {
        if (it == CardState.Expanded) 0.dp else 4.dp
    }
    val scrimAlpha by transition.animateFloat(
        transitionSpec = { tween(durationMillis = 220, easing = FastOutSlowInEasing) },
        label = "scrim",
    ) { if (it == CardState.Expanded) 0.6f else 0f }

    Surface(shape = RoundedCornerShape(corner), tonalElevation = elevation) { /* ... */ }
}
```

### 6 · ⚠️ Caveats & gotchas

- **`Animatable.animateTo` from the wrong scope leaks the animation past the composable's life.** Use
  `rememberCoroutineScope()` (cancelled on leaving composition) or `LaunchedEffect`, never a
  ViewModel scope for view-local motion.
- **`snapTo` inside a drag must be launched, not called** — it is a `suspend` function; calling it
  from a non-suspending gesture callback requires a scope, and each `launch` competes for the
  `Animatable`'s mutex (which is exactly why the finger always wins over an in-flight animation).
- **`rememberInfiniteTransition` keeps a frame callback alive forever.** An off-screen shimmer that
  is still composed keeps waking the frame clock; gate it on visibility.
- **`AnimatedContent` needs a `label` and a sensible `SizeTransform`** or it will jump when the two
  contents differ in size.
- **`Modifier.animateContentSize()` fights `LookaheadScope`-based layouts**; do not stack it with
  shared-element animation on the same node.
- **`tween` for gesture continuation always looks wrong** — it discards velocity. Use `spring` or
  `animateDecay`.
- **Reading an animated value in composition re-arms composition every frame.** Read it in
  `graphicsLayer { }` or `offset { }` (see [deferred reads](#deferred-reads--the-phase-model)).

### 7 · 🧠 Misconceptions

- 🧠 *"`animate*AsState` restarts when the target changes."* It **retargets**: the spring continues
  from the current value and velocity. That is why it looks right under rapid state flipping.
- 🧠 *"`Animatable` is the low-level version of `animateFloatAsState`."* It is the *stateful* version.
  The difference is ownership of value and velocity, not abstraction level.
- 🧠 *"Springs can't be tuned to a duration."* They can be shaped with `dampingRatio`/`stiffness`, and
  Compose exposes named constants; but if you truly need an exact duration (choreographed with audio,
  for example) `tween` is the correct tool.
- 🧠 *"`Crossfade` and `AnimatedContent` are the same."* `Crossfade` fades; `AnimatedContent` composes
  an enter/exit `ContentTransform` **and** animates the size change between contents.
- 🧠 *"Shared element transitions need Navigation."* They need a `SharedTransitionLayout` and a scope
  that provides `AnimatedVisibilityScope` — `AnimatedContent` and `AnimatedVisibility` both qualify.

### 8 · ✅❌ Pros & cons

| API | ✅ | ❌ |
|---|---|---|
| `animate*AsState` | One line; retargets correctly; no scope to manage | No velocity access, no `snapTo`, no bounds — unusable for gestures |
| `Animatable` | Velocity continuity, bounds, decay, mutex-based interruption | You own the coroutine scope and the cancellation semantics; more code |
| `updateTransition` | Multiple properties provably in lockstep; per-property specs; tooling shows the transition | Requires a discrete state type; overkill for one value |
| `AnimatedVisibility` / `AnimatedContent` | Handles enter/exit *and* the disposal timing of the leaving subtree | The leaving content stays composed until the exit finishes — memory and effects live longer than expected |
| `rememberInfiniteTransition` | Trivial looping motion | Keeps a frame callback pending indefinitely; drains battery if not gated |
| `SharedTransitionLayout` | Removes an entire class of manual bounds arithmetic | Overlay/clipping model must be understood; opt-in annotation churn |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Colour/size follows a boolean | `animateColorAsState` / `animateDpAsState` | `Animatable` |
| Finger-tracked motion, fling, retarget with velocity | `Animatable` (+ `VelocityTracker`) | `animate*AsState` |
| Four properties driven by one enum | `updateTransition` | Four independent `animate*AsState` calls that can desync |
| Content replaced by different content | `AnimatedContent` | `Crossfade` when the sizes differ |
| Appear/disappear of a subtree | `AnimatedVisibility` | `if (visible)` + `alpha` — disposal timing breaks the exit |
| Hero image list → detail | `SharedTransitionLayout` + `sharedElement` | Manual `onGloballyPositioned` bounds math |
| Container morph with different content, or `Text` | `sharedBounds` | `sharedElement` |
| Exact duration choreography | `tween`/`keyframes` | `spring` |

### 10 · 🔍 How to observe it

- **Android Studio Animation Preview** inspects `updateTransition`, `AnimatedVisibility` and
  `animate*AsState` in a `@Preview`, with a scrubbable timeline — the fastest way to see a spec that
  is 400 ms when you thought it was 200 ms.
- **Deterministic tests**: `composeTestRule.mainClock.autoAdvance = false` then
  `mainClock.advanceTimeBy(ms)` drives the test frame clock frame by frame.
- **Layout Inspector**: an animation implemented correctly (draw-phase read) shows a *flat*
  recomposition count while it runs.
- `rememberSharedContentState(key).isMatchFound` tells you at runtime whether a shared element
  actually paired — the usual cause of "nothing animates" is a key mismatch.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/animation/shared-elements>
- developer.android.com → *Animation quick guide*, *Value-based animations*, *`Animatable`*
  (not linked: not fetched here).
- Cross-chapter: [Deferred reads](#deferred-reads--the-phase-model) above — why animated values must
  be read in `graphicsLayer`; [17 · Testing](17-testing.md) for the test clock.

---

## Gestures & input

### 1 · In one line

Use the highest-level modifier that fits (`clickable`, `draggable`, `scrollable`, `transformable`);
drop to `pointerInput` + `awaitPointerEventScope` only for genuinely custom detectors — and whatever
you build, give it semantics.

### 2 · The problem it solves

The View system's touch model was `onInterceptTouchEvent` / `onTouchEvent` returning booleans, with
`requestDisallowInterceptTouchEvent` as the escape hatch. It is a state machine spread across a class
hierarchy, and every non-trivial gesture conflict (a horizontal `ViewPager` inside a vertical
`RecyclerView` inside a `CoordinatorLayout`) turned into an intercept-flag argument nobody could
fully reason about.

Compose replaces the boolean-return protocol with **suspending gesture detectors**: a coroutine
awaits pointer events, and "I claim this gesture" is expressed by consuming the change. Sequencing
(`awaitFirstDown()` then `drag()`) is written as ordinary sequential code instead of a state machine.

### 3 · Why it was designed this way

Two constraints:

- **Composability of gestures.** A detector that is a suspending function can be composed with
  `coroutineScope { launch { … }; launch { … } }` and cancelled structurally, so "detect taps and
  drags simultaneously" is expressible without a shared mutable state machine.
- **Explicit propagation instead of implicit interception.** Compose runs each pointer event through
  three **passes**: `Initial` (parent → child, "I want first refusal"), `Main` (child → parent, the
  normal case) and `Final` (parent → child, "here's what was consumed"). This replaces
  `onInterceptTouchEvent` with a declarative pass choice, and makes "a parent can veto" and "a child
  wins by default" both expressible without flags.

Consumption is the arbitration protocol: calling `change.consume()` marks the change so ancestors
observing on `Main`/`Final` see it as already handled.

### 4 · 🏗️ How it works internally

`Modifier.pointerInput(key1) { … }` creates a `SuspendingPointerInputModifierNode` that runs your
block in a coroutine tied to the node. Inside, `awaitPointerEventScope { }` gives you
`awaitPointerEvent(pass = PointerEventPass.Main)`, which suspends until the next pointer event
reaches this node on that pass.

The high-level detectors are ordinary suspend functions built on that primitive:

| Detector | Built from | Notable behaviour |
|---|---|---|
| `detectTapGestures` | `awaitFirstDown` → `waitForUpOrCancellation` | Distinguishes tap / double-tap / long-press by timing; `onPress` gives you the press-and-release lifecycle |
| `detectDragGestures` | `awaitFirstDown` → `awaitTouchSlopOrCancellation` → `drag` | Does **not** start until touch slop is exceeded |
| `detectTransformGestures` | multi-pointer centroid math | Pan + zoom + rotate in one callback |
| `Modifier.draggable(rememberDraggableState { delta -> })` | `detectDragGestures` on one axis | Adds `startDragImmediately`, `onDragStopped(velocity)` |
| `Modifier.scrollable(rememberScrollableState { })` | `draggable` + fling | Owns fling via `FlingBehavior`, and participates in nested scroll |
| `Modifier.transformable(rememberTransformableState { zoom, pan, rotation -> })` | `detectTransformGestures` | State-based equivalent for pinch surfaces |

**Touch slop** is the distance a pointer must travel before a drag is recognised, so that a slightly
imprecise tap is still a tap. It comes from `LocalViewConfiguration.current.touchSlop` (a density-
and platform-derived value — do not hard-code a dp number). `awaitTouchSlopOrCancellation` returns
the *post-slop* delta, which is why a well-written drag has no visible jump at gesture start.

**Velocity tracking.** `VelocityTracker.addPosition(uptimeMillis, position)` accumulates samples and
`calculateVelocity()` fits a curve to produce px/s. `Modifier.draggable`'s `onDragStopped` and
`scrollable`'s fling already do this for you; you only need a manual tracker in a custom
`pointerInput`.

**Nested scroll.** `Modifier.nestedScroll(connection)` inserts a `NestedScrollConnection` into a
chain. The dispatch order per scroll delta is: parents' `onPreScroll` (outermost first) → the
scrolling child consumes what it can → parents' `onPostScroll` (innermost first). Flings mirror this
with `onPreFling`/`onPostFling` (both `suspend`, so a parent can animate before releasing the fling).
This is how a collapsing toolbar consumes scroll *before* the list gets it.

### 5 · Example

A custom detector that a high-level modifier cannot express — long-press-then-drag to reorder, with
correct slop handling and accessibility:

```kotlin
@Composable
fun ReorderHandle(
    onMove: (dragAmountY: Float) -> Unit,
    onMoveUpByOne: () -> Unit,
    onMoveDownByOne: () -> Unit,
) {
    Box(
        Modifier
            .size(48.dp)                                   // 🔴 48dp minimum touch target
            .pointerInput(Unit) {
                awaitEachGesture {
                    val down = awaitFirstDown(requireUnconsumed = false)
                    // Wait for a long press before claiming the gesture, so a quick
                    // swipe still scrolls the parent list.
                    val longPressed = withTimeoutOrNull(viewConfiguration.longPressTimeoutMillis) {
                        waitForUpOrCancellation()
                    } == null
                    if (!longPressed) return@awaitEachGesture

                    var pointerId = down.id
                    // Consume from here on: this gesture is ours, the list must not scroll.
                    drag(pointerId) { change ->
                        onMove(change.positionChange().y)
                        change.consume()
                    }
                }
            }
            // Custom gestures are invisible to TalkBack unless you say what they do.
            .semantics {
                contentDescription = "Reorder item"
                customActions = listOf(
                    CustomAccessibilityAction("Move up") { onMoveUpByOne(); true },
                    CustomAccessibilityAction("Move down") { onMoveDownByOne(); true },
                )
            }
    ) { Icon(Icons.Default.DragHandle, contentDescription = null) }
}
```

A collapsing header via `NestedScrollConnection` — parent consumes upward scroll first:

```kotlin
@Composable
fun CollapsingHeaderScreen(maxHeaderPx: Float, content: @Composable () -> Unit) {
    var headerOffset by remember { mutableFloatStateOf(0f) }

    val connection = remember(maxHeaderPx) {
        object : NestedScrollConnection {
            override fun onPreScroll(available: Offset, source: NestedScrollSource): Offset {
                val delta = available.y
                // Collapse the header before letting the list scroll (upward drags only).
                if (delta >= 0f) return Offset.Zero
                val previous = headerOffset
                headerOffset = (headerOffset + delta).coerceIn(-maxHeaderPx, 0f)
                val consumed = headerOffset - previous
                return Offset(0f, consumed)
            }
        }
    }

    Box(Modifier.nestedScroll(connection)) {
        content()
        Box(Modifier.graphicsLayer { translationY = headerOffset })   // draw-phase read
    }
}
```

### 6 · ⚠️ Caveats & gotchas

- **`pointerInput(Unit)` captures values from the composition where it was created.** If the lambda
  reads a changing value, key the modifier on it (`pointerInput(itemId)`) or the detector will act on
  stale data. This is the single most common Compose gesture bug.
- **Re-keying `pointerInput` cancels an in-flight gesture.** Keying on something that changes during
  the drag (like the drag offset) makes the gesture die mid-stroke.
- **Consuming on `Initial` steals input from every descendant.** Use `Main` unless you deliberately
  need first refusal.
- **Hard-coded slop values break on other densities and on stylus/mouse.** Always read
  `viewConfiguration.touchSlop`.
- **`detectDragGestures` ignores the pre-slop movement** — using `change.position` instead of the
  drag amount produces a visible jump at gesture start.
- **`onPreFling`/`onPostFling` are `suspend`** — long work there stalls the fling.
- **Mouse and stylus are not fingers.** `PointerEvent.changes.first().type` distinguishes
  `PointerType.Mouse`/`Stylus`/`Touch`; hover events only exist for mouse/stylus, and stylus needs
  larger cancel tolerance.
- **A custom gesture with no semantics is unusable by TalkBack, switch access and keyboard.**

### 7 · 🧠 Misconceptions

- 🧠 *"`pointerInput` is the modern way to handle touch."* It is the *low-level* way.
  `clickable`/`draggable`/`scrollable`/`toggleable` already carry semantics, ripple, focus, keyboard
  and accessibility support that a raw `pointerInput` does not.
- 🧠 *"`consume()` is like returning `true` from `onTouchEvent`."* It is per-`PointerInputChange`, not
  per-gesture, and it is advisory: a node observing on `Initial` already saw the event.
- 🧠 *"Nested scroll needs a special parent like `CoordinatorLayout`."* Any node with
  `Modifier.nestedScroll` participates; `scrollable`/lazy layouts are dispatchers and consumers by
  default.
- 🧠 *"Touch slop is a Compose thing."* It is `ViewConfiguration` behaviour shared with the View
  system so gestures feel identical across both.
- 🧠 *"`clickable` gives me a 48 dp target automatically."* `clickable` on a 24 dp icon has a 24 dp
  visual bounds; minimum interactive size enforcement applies to Material components, and for custom
  ones you must size the node.

### 8 · ✅❌ Pros & cons

| Choice | ✅ | ❌ |
|---|---|---|
| High-level modifiers | Semantics, ripple, focus, keyboard, hover, accessibility included; nested-scroll aware | Fixed behaviour; no access to raw pointer stream |
| `pointerInput` + detectors | Any gesture expressible; sequential code instead of a state machine | Zero accessibility by default; one coroutine per node; re-keying cancels gestures |
| `NestedScrollConnection` | Composes cleanly across arbitrary depth; pre/post + fling hooks | Easy to double-consume; `suspend` fling hooks can stall motion |
| Manual `VelocityTracker` | Exact control of the fling handoff | You must reset tracking per gesture or velocities blend across gestures |
| Consuming on `Initial` | Parent can veto | Silently breaks every descendant's interactivity |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Tap / long-press with ripple + a11y | `Modifier.combinedClickable` | `detectTapGestures` |
| Single-axis drag with fling | `Modifier.draggable` + `onDragStopped` | Raw `pointerInput` |
| Scrollable custom surface | `Modifier.scrollable(state, orientation)` | Manual delta accumulation |
| Pinch-zoom/rotate photo viewer | `Modifier.transformable` | `detectTransformGestures` unless you need raw centroid |
| Collapsing toolbar / pull-to-refresh | `NestedScrollConnection` | Reading `LazyListState.firstVisibleItemScrollOffset` in composition |
| Long-press-then-drag reorder | `pointerInput` + `awaitEachGesture` | Any high-level modifier — none expresses the sequencing |
| Anything custom | …plus `semantics { customActions }` | Shipping without it |

### 10 · 🔍 How to observe it

```bash
# Show every touch and its coordinates on device (Developer options equivalent)
adb shell settings put system show_touches 1
adb shell settings put system pointer_location 1
```

In tests, `performTouchInput { down(); moveBy(Offset(0f, 40f)); up() }` drives the detector
deterministically; `swipeWithVelocity` exercises fling handoff. For accessibility, enable TalkBack
and confirm your `customActions` appear in the local context menu — if they do not, the gesture is
unreachable for those users.

### 11 · 📚 References

- developer.android.com → *Understand gestures*, *Pointer input*, *Nested scrolling* (not linked:
  not fetched here).
- Cross-chapter: [08 · View System & RecyclerView](08-view-system-and-recyclerview.md) for the
  `onInterceptTouchEvent` model this replaced; [Accessibility](#accessibility) below for the
  semantics half of every custom gesture.

---

## Theming & Material 3

### 1 · In one line

`MaterialTheme` supplies colour scheme, typography and shapes through `CompositionLocal`s; dynamic
colour derives that scheme from the wallpaper on API 31+; a custom design system is the same
mechanism with your own locals.

### 2 · The problem it solves

XML themes were a global, inheritance-based, runtime-resolved attribute system: `?attr/colorPrimary`
resolved against whatever theme the `Context` carried, styles inherited across files, and a wrong
`Context` (application instead of activity) silently produced unstyled UI. Theme values were not
type-safe, not discoverable, and could not be scoped to a subtree without wrapping in a
`ContextThemeWrapper`.

Compose theming is ordinary Kotlin values passed through `CompositionLocal`s: type-safe, IDE-
navigable, and scoped exactly to the subtree you wrap.

### 3 · Why it was designed this way

`CompositionLocal` was chosen over parameters because theming is *cross-cutting* — every component
needs colour, and threading it through every signature is untenable. It was chosen over a global
singleton because a design system must support nested overrides (a dark-on-light card inside a light
screen) and previews (five themes rendered side by side in one process).

The cost is that theme values are **implicit dependencies**: a composable reading
`MaterialTheme.colorScheme` has a dependency that does not appear in its signature. Compose accepts
that for theming specifically, and pushes back everywhere else.

Material 3 exists as a separate artifact (`androidx.compose.material3`) from Material 2
(`androidx.compose.material`) rather than a version bump because the token systems are genuinely
different — M3 has a 5-key-colour tonal palette expanded into colour *roles*, while M2 had
primary/secondary/surface with manual on-colours. They can coexist in one app during migration, but
mixing them in one screen produces inconsistent elevation and colour semantics.

### 4 · 🏗️ How it works internally

`MaterialTheme(colorScheme, typography, shapes) { content }` provides three `CompositionLocal`s plus
several internal ones (content colour, text style, ripple/indication configuration). Reading
`MaterialTheme.colorScheme.primary` is a `CompositionLocal` read, which registers the reading scope
as a dependent — swapping the theme recomposes exactly the readers.

- **Colour system.** Five key colours (primary, secondary, tertiary, neutral, neutral-variant) each
  expand into a 13-tone tonal palette; roles (`primary`, `onPrimary`, `primaryContainer`,
  `onPrimaryContainer`, `surface`, `surfaceContainerHighest`, …) select tones per light/dark scheme.
  The "on" pairing is the contrast contract: text on `primaryContainer` must use `onPrimaryContainer`.
- **Dynamic colour** (`dynamicLightColorScheme(context)` / `dynamicDarkColorScheme(context)`) is
  available on **API 31+**. The platform extracts source colours from the wallpaper, runs the HCT/tonal
  palette algorithm, and exposes them as system colour resources; the Compose functions read those.
  Because it requires a `Context`, it is a runtime call, and it must be guarded by an SDK check with a
  static fallback scheme.
- **Dark theme.** `isSystemInDarkTheme()` reads the configuration's UI mode as snapshot state, so a
  system theme change recomposes the theme automatically. M3 dark schemes are *not* inverted light
  schemes — surfaces get lighter with elevation via `surfaceContainer*` roles rather than a translucent
  white overlay.
- **Custom design systems.** The same mechanism, your own types:
  `staticCompositionLocalOf` (no recomposition tracking — cheaper, but changing the value recomposes
  the entire content lambda) versus `compositionLocalOf` (tracked — only readers recompose). Use
  `staticCompositionLocalOf` for values that never change after being provided (a brand palette
  object), `compositionLocalOf` for values that change at runtime (a density-derived spacing scale that
  follows a user setting).
- **Material 3 Expressive** is documented by Google as the next evolution of Material Design 3 —
  research-backed updates to theming, components, motion and typography, implemented in the same
  `androidx.compose.material3` artifact and complementing the Android 16 visual style. It is not a
  separate library.

> 🟡 *Individual M3 APIs — including expressive components and motion schemes — may require opt-in
> via `@OptIn(ExperimentalMaterial3Api::class)` or ship in the `material3` alpha/expressive channel.
> Verify the annotation and artifact state of the specific components you adopt against the current
> Compose Material 3 release notes before exposing them across a codebase.*

### 5 · Example

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    // 🟠 Judgement call: dynamic colour is great for consumer apps, wrong for
    //    brand-critical ones. Make it a parameter, not a hard-coded policy.
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit,
) {
    val context = LocalContext.current
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S && darkTheme ->
            dynamicDarkColorScheme(context)
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S ->
            dynamicLightColorScheme(context)
        darkTheme -> BrandDarkColorScheme
        else -> BrandLightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = BrandTypography,
        shapes = BrandShapes,
        content = { ProvideBrandTokens(content) },
    )
}

// A custom design system layered on top — the same CompositionLocal mechanism.
@Immutable
data class Spacing(val xs: Dp = 4.dp, val s: Dp = 8.dp, val m: Dp = 16.dp, val l: Dp = 24.dp)

// staticCompositionLocalOf: the value is provided once and never changes ⇒ no read tracking cost.
val LocalSpacing = staticCompositionLocalOf { Spacing() }

// compositionLocalOf: this one DOES change at runtime (user "compact mode" toggle),
// so we want per-reader invalidation rather than recomposing the whole subtree.
val LocalDensityScale = compositionLocalOf { 1.0f }

@Composable
private fun ProvideBrandTokens(content: @Composable () -> Unit) {
    CompositionLocalProvider(
        LocalSpacing provides Spacing(),
        content = content,
    )
}

// Usage — extension property keeps the call site as terse as MaterialTheme's.
val MaterialTheme.spacing: Spacing
    @Composable @ReadOnlyComposable get() = LocalSpacing.current
```

### 6 · ⚠️ Caveats & gotchas

- **Dynamic colour can destroy brand identity and can produce low-contrast pairings** if you mix
  dynamic roles with hard-coded brand colours. Either fully dynamic or fully static per surface.
- **`dynamicDarkColorScheme` needs API 31**; on 26–30 you must fall back, and the fallback must be
  designed, not `lightColorScheme()` defaults.
- **Hard-coded `Color(0xFF…)` inside components** silently opts out of dark theme and dynamic colour.
  This is the single most common theming defect and is invisible until someone enables dark mode.
- **`staticCompositionLocalOf` changing at runtime recomposes the whole `content` lambda** — that is
  the documented trade, not a bug. Choose the variant deliberately.
- **M2 and M3 in one screen** produce two different elevation models (M2 shadow + overlay vs M3 tonal
  `surfaceContainer*`); migrate per screen, not per component.
- **Theme reads inside `remember` blocks are not tracked** the way you expect — `remember` runs once;
  capture theme values as parameters or re-key on them.
- **Typography scale ≠ font size.** `MaterialTheme.typography.bodyLarge` carries line height,
  letter spacing and font weight; overriding only `fontSize` breaks vertical rhythm.

### 7 · 🧠 Misconceptions

- 🧠 *"`MaterialTheme` is a `Context` theme."* It is a `CompositionLocal` provider. It has no
  relationship to the Android theme except for interop surfaces (dialogs/windows) which still resolve
  the platform theme.
- 🧠 *"Dynamic colour means the app follows the wallpaper."* It means the *scheme* is derived from
  wallpaper-extracted source colours through the tonal algorithm; the result is a full accessible
  role set, not literal wallpaper colours.
- 🧠 *"Material 3 Expressive is a different library."* Google documents it as the next evolution of
  M3, implemented in Compose Material 3 — the same `androidx.compose.material3` artifact.
- 🧠 *"You must use Material to use Compose."* `androidx.compose.foundation` has no Material
  dependency; a fully custom design system on `CompositionLocal` is a first-class option and is how
  most brand-heavy apps ship.
- 🧠 *"Dark theme is `Color.Black` backgrounds."* M3 dark surfaces are dark greys that get *lighter*
  with elevation; pure black plus tonal elevation produces invisible hierarchy.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| `CompositionLocal` theming | Type-safe, subtree-scoped, previewable, no `Context` plumbing | Implicit dependency invisible in signatures; hard to lint for "component reads a colour it shouldn't" |
| Material 3 | Complete accessible role system, dynamic colour, well-specified components | Large API surface; several APIs behind `ExperimentalMaterial3Api`; opinionated shape/motion defaults you may fight |
| Dynamic colour | Free personalisation; strong OS integration | API 31+ only; brand dilution; contrast must be re-verified per palette |
| Custom design system | Exact brand fidelity; smaller surface | You now own contrast, dark theme, states, elevation and every component |
| `staticCompositionLocalOf` | No read-tracking overhead | Any change recomposes the entire provided subtree |

### 9 · 🎯 When to use / avoid

| Situation | Use | Instead of |
|---|---|---|
| New consumer app | `MaterialTheme` (M3) + optional dynamic colour | Rolling your own component set |
| Strong brand, bespoke components | Custom design system on `CompositionLocal`, reusing M3 tokens where possible | Overriding M3 component internals |
| Value provided once at app start | `staticCompositionLocalOf` | `compositionLocalOf` |
| Value that changes at runtime | `compositionLocalOf` | `staticCompositionLocalOf` |
| Widely-used value that would go through 6 layers | `CompositionLocal` | Parameter drilling |
| A value one child needs | Parameter | `CompositionLocal` — implicit deps are a cost, not a default |
| Fast-moving expressive components | Wrap behind your own composable, then swap centrally | Calling experimental APIs from 200 call sites |

### 10 · 🔍 How to observe it

- **Multipreview**: `@PreviewLightDark` and `@PreviewDynamicColors` render a composable across both
  schemes (and dynamic wallpaper variants) in one pass — the cheapest theming regression check.
- **Layout Inspector** shows the resolved `CompositionLocal` values on the selected node, which is how
  you find the layer that provided the wrong scheme.
- **Accessibility Scanner** / contrast checkers on a dynamic palette — dynamic colour is where
  contrast regressions actually appear.
- `adb shell cmd uimode night yes|no` toggles dark mode without touching the device UI.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/designsystems/material3>
- material.io / m3.material.io → colour roles, tonal palettes, typography scale (not linked: not
  fetched here).
- Cross-chapter: [24 · Library Design & Publishing](24-library-design-and-publishing.md) for shipping
  a design system as an artifact; [Accessibility](#accessibility) below for the contrast obligations
  that a colour scheme creates.

---
## Edge-to-edge (mandatory at targetSdk 36)

### 1 · In one line

At `targetSdk` 36 the system no longer reserves opaque space for the status and navigation bars —
your content draws behind them, and you must apply the right `WindowInsets` at exactly one layer,
consuming them so descendants do not apply the same inset twice.

### 2 · The problem it solves

Historically the window manager shrank your app's usable area by the system bar heights, so apps
never had to think about insets — and consequently never got the immersive, wallpaper-aware look the
platform wanted. `fitsSystemWindows="true"` was the opt-in, and it was a *boolean on a View* whose
semantics ("consume all insets and apply them as padding to this view") could not express "apply the
top inset here and the bottom one over there". Gesture navigation (Android 10) made this urgent: with
a thin gesture handle instead of a button bar, reserving opaque space wasted real screen area.

At `targetSdk` 36 the opt-out is gone. Apps that never handled insets now render text under the
status bar clock and buttons under the gesture handle.

### 3 · Why it was designed this way

The inset API is a **consumption chain**, and it has to be, because a window has several inset
*sources* (status bar, navigation bar, IME, display cutout, system gestures, caption bar) and several
independent consumers at different tree depths. A boolean cannot express that. So:

- Insets are **typed** — `WindowInsets.statusBars`, `navigationBars`, `ime`, `displayCutout`,
  `systemGestures` — plus composed aliases: `systemBars` = status + navigation + caption;
  `safeDrawing` = everything you must not draw under; `safeContent` = `safeDrawing` + `safeGestures`.
- Applying an inset **consumes** it for the subtree, so an inner component asking for the same inset
  gets zero. Without consumption semantics, every layer would have to know what its ancestors did.

`enableEdgeToEdge()` exists as an AndroidX Activity API rather than a manifest flag because it also
picks the **system bar icon contrast policy** (light icons on dark content and vice versa,
including the scrim behaviour needed on older API levels), which is a runtime decision.

### 4 · 🏗️ How it works internally

1. `ComponentActivity.enableEdgeToEdge(statusBarStyle, navigationBarStyle)` calls
   `WindowCompat.setDecorFitsSystemWindows(window, false)` and applies the requested
   `SystemBarStyle` (transparent / auto-contrast). It must run before/around `setContent`.
2. The platform dispatches a `WindowInsetsCompat` to the decor view on every layout and on every
   system-bar/IME change.
3. Compose's `WindowInsetsHolder` (installed by the Compose `AndroidComposeView`) turns that into
   snapshot state. `WindowInsets.systemBars` and friends read that state.
4. `Modifier.windowInsetsPadding(insets)` is a **layout modifier**: during measurement it reads the
   *currently unconsumed* portion of `insets`, converts it to padding, and then marks that portion
   consumed for its subtree.
5. `Modifier.consumeWindowInsets(insets)` / `consumeWindowInsets(paddingValues)` marks insets
   consumed **without** adding padding — the tool for "my parent already handled this".
6. `Scaffold` applies `contentWindowInsets` to its bars and hands the leftover to the content lambda
   as `PaddingValues`. That padding is *applied by you*; `Scaffold` does not consume it on your
   behalf inside the content lambda, which is precisely where the double-padding bug lives.
7. The **IME** inset (`WindowInsets.ime`) animates with the keyboard on API 30+, so
   `Modifier.imePadding()` produces a smooth, frame-synchronised resize rather than a jump. The
   activity still needs `android:windowSoftInputMode="adjustResize"`.

### 5 · Example

A complete single-screen migration, including the double-padding bug shown broken then fixed:

```kotlin
// 1. Activity — enable it before setContent.
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()            // androidx.activity.enableEdgeToEdge
        super.onCreate(savedInstanceState)
        setContent { AppTheme { ProfileScreen() } }
    }
}
```

```kotlin
// 2. ❌ BROKEN — double bottom padding on gesture-nav devices.
@Composable
fun ProfileScreen(imageUrl: String) {
    Scaffold(bottomBar = { BottomNavigationBar() }) { innerPadding ->
        Column(
            Modifier
                .padding(innerPadding)          // includes space for the bottom bar + nav bar
                .navigationBarsPadding()        // ❌ adds the SAME nav-bar inset a second time
                .verticalScroll(rememberScrollState())
        ) {
            ProfileHeader(imageUrl)
            ProfileDetails()
        }
    }
}
```

The symptom is subtle and device-dependent: on a 3-button-navigation device the extra gap is ~48 dp
and obvious; on gesture navigation it is ~24 dp and reads as "slightly wrong spacing" — which is why
it ships.

```kotlin
// 3. ✅ FIXED — apply once, then consume so descendants see zero remaining inset.
@Composable
fun ProfileScreen(imageUrl: String) {
    Scaffold(bottomBar = { BottomNavigationBar() }) { innerPadding ->
        Column(
            Modifier
                .padding(innerPadding)
                .consumeWindowInsets(innerPadding)   // ✅ descendants now see 0 for these insets
                .verticalScroll(rememberScrollState())
        ) {
            ProfileHeader(imageUrl)
            ProfileDetails()
            // A nested component may now safely ask for navigationBarsPadding():
            // it resolves to 0 here, and to the real value if this component is
            // reused on a screen with no Scaffold.
        }
    }
}
```

```kotlin
// 4. Full-bleed content with only the interactive parts inset — the common
//    "hero image behind the status bar, buttons safe" pattern.
@Composable
fun ProfileHeader(imageUrl: String) {
    Box {
        AsyncImage(                                       // draws behind the status bar
            model = imageUrl,
            contentDescription = null,
            modifier = Modifier.fillMaxWidth().height(280.dp),
        )
        IconButton(
            onClick = { /* back */ },
            modifier = Modifier
                .windowInsetsPadding(WindowInsets.safeDrawing.only(WindowInsetsSides.Top))
                .padding(8.dp),                           // inset first, then visual padding
        ) { Icon(Icons.Default.ArrowBack, contentDescription = "Back") }
    }
}
```

```kotlin
// 5. A chat composer that rides the keyboard animation.
@Composable
fun ChatScreen(messages: ImmutableList<Message>) {
    Column(
        Modifier
            .fillMaxSize()
            .imePadding()                                  // animates with the IME on API 30+
            .navigationBarsPadding()
    ) {
        LazyColumn(Modifier.weight(1f), reverseLayout = true) {
            items(messages, key = { it.id }) { MessageRow(it) }
        }
        MessageComposer()
    }
}
```

Test matrix that actually catches inset bugs: **gesture navigation**, **3-button navigation**,
**display cutout in landscape** (the cutout moves to a side inset), **IME open**, **hardware
keyboard attached** (IME inset is 0 but the app must not assume it), **split-screen**.

### 6 · ⚠️ Caveats & gotchas

- **Order matters in the modifier chain.** `Modifier.padding(16.dp).windowInsetsPadding(...)` and
  `Modifier.windowInsetsPadding(...).padding(16.dp)` produce different results; apply insets first,
  then visual padding.
- **`consumeWindowInsets` with the wrong argument is worse than none.** Consuming
  `WindowInsets.safeDrawing` when you only applied `systemBars` hides the cutout inset from children.
- **`Scaffold`'s `innerPadding` must be applied to the content**, not ignored — the most common
  "content under the bottom bar" report is an unused `innerPadding` parameter.
- **`imePadding()` needs `adjustResize`.** With `adjustPan` the window translates and the inset never
  changes.
- **Cutouts are not only at the top.** In landscape the cutout becomes a left/right inset; a
  hard-coded `statusBarsPadding()` does nothing for it. Use `safeDrawing`/`displayCutout`.
- **`safeContent` includes gesture insets** and will add side padding on gesture-nav devices — correct
  for draggable content, excessive for plain text.
- **Dialogs and bottom sheets have their own windows** and their own inset handling; wrapping their
  content in `safeDrawingPadding()` is usually wrong.
- **Colours behind transparent bars must be checked in both themes** — `enableEdgeToEdge()`'s auto
  contrast picks icon colour, not your background.

### 7 · 🧠 Misconceptions

- 🧠 *"`enableEdgeToEdge()` handles insets for me."* It only stops the window reserving space and sets
  bar styling. Every inset decision after that is yours.
- 🧠 *"Edge-to-edge is a visual style."* At `targetSdk` 36 it is the default window behaviour; opting
  out is not available.
- 🧠 *"`fitsSystemWindows` is the old name for this."* `fitsSystemWindows` consumed *all* insets as
  padding on one View. The Compose model applies *typed* insets at potentially several layers.
- 🧠 *"Applying `navigationBarsPadding()` twice just adds a bit of space."* It adds a full second
  inset, and the resulting layout is off by exactly the nav bar height — a shipped, visible defect.
- 🧠 *"Insets are constant per device."* They change with rotation, multi-window, IME, foldable
  posture and even 3-button vs gesture navigation switched at runtime.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Typed insets | Express "top here, bottom there"; correct on cutouts and IME | Six-plus inset types to learn; wrong type is a silent layout bug |
| Consumption chain | Components become reusable across screens with different chrome | Double-consumption and under-consumption are both silent; no lint catches them |
| `enableEdgeToEdge()` | One call; handles bar styling and older-API scrims | Must be called before/around `setContent`; does not apply any padding |
| `imePadding()` | Frame-synchronised keyboard motion on API 30+ | Requires `adjustResize`; janky if the composer subtree recomposes per frame |
| `Scaffold` | Handles bars, FAB, snackbar insets | Its `innerPadding` is applied *by you* — the single largest source of double padding |

### 9 · 🎯 When to use / avoid

| Goal | Use | Not |
|---|---|---|
| Whole screen must avoid all system UI | `Modifier.safeDrawingPadding()` | `statusBarsPadding()` alone (misses cutouts) |
| Only the top | `windowInsetsPadding(WindowInsets.safeDrawing.only(WindowInsetsSides.Top))` | `padding(top = 24.dp)` |
| Content already inset by a parent | `consumeWindowInsets(innerPadding)` | Removing the child's inset modifier (breaks reuse elsewhere) |
| Text-input screens | `imePadding()` on the column that must move | `Modifier.padding(bottom = imeHeight)` computed manually |
| Draggable/edge-swipe surfaces | `safeContent` (includes gesture insets) | `safeDrawing` |
| Full-bleed media | No inset on the media; inset only the controls | `safeDrawingPadding()` on the whole screen |

### 10 · 🔍 How to observe it

```bash
# Force 3-button navigation to expose the largest bottom inset
adb shell cmd overlay enable com.android.internal.systemui.navbar.threebutton
# Back to gesture navigation
adb shell cmd overlay enable com.android.internal.systemui.navbar.gestural

# Simulate a display cutout (Developer options → Display cutout also works)
adb shell cmd overlay enable com.android.internal.display.cutout.emulation.tall
```

Then read the values live:

```kotlin
val insets = WindowInsets.safeDrawing.asPaddingValues()
SideEffect { Log.d("Insets", "top=${insets.calculateTopPadding()} bottom=${insets.calculateBottomPadding()}") }
```

Layout Inspector's 3D view makes double padding obvious: you will see two stacked padding boxes with
the same height at the bottom of the tree.

### 11 · 📚 References

- developer.android.com → *Display content edge-to-edge*, *`WindowInsets` in Compose*
  (not linked: not fetched here).
- Cross-chapter: [06 · App Components, Manifest & Resources](06-app-components-manifest-resources.md)
  for `windowSoftInputMode`; [19 · Platform Internals](19-platform-internals.md) for the window
  manager's inset dispatch.

---

## Predictive back (mandatory at targetSdk 36)

### 1 · In one line

At `targetSdk` 36 back is a **progress-driven gesture**, not a button event: `onBackPressed()` is no
longer called, legacy callbacks fail silently, and the supported contracts are `BackHandler`
(commit-only) and `PredictiveBackHandler` (a `Flow` of progress you drive animation from).

### 2 · The problem it solves

The old model gave the system exactly one bit of information — "the app handled back" — and it
arrived only *after* the user committed. That made the system-level preview animation (peeking the
home screen or the previous activity behind the current one) impossible: the system could not know
whether the app would consume the gesture, so it could not start an animation that might have to be
undone.

Worse, `onBackPressed()` had accumulated an unfixable ownership problem. Any component could
override it; multiple fragments fought over it; and the "did anyone handle this?" question was
answered by an override chain rather than a registry.

### 3 · Why it was designed this way

Predictive back inverts the protocol: the app **registers intent ahead of time** (an enabled callback
means "I will handle back"), so the system knows at gesture *start* whether to animate a preview of
the previous app/activity or let the app animate its own transition. That requires:

- A **registry** (`OnBackPressedDispatcher`) rather than an override chain, so enablement is queryable
  before the gesture begins.
- **Progress delivery**, so the in-app animation can be scrubbed by the finger and reversed if the
  user changes their mind.
- **Cancellation semantics**, because a back gesture can be abandoned. This is the part that breaks
  naive ports: destructive work must not happen at gesture start.

Modelling progress as a `Flow` was the natural fit — the `PredictiveBackHandler` lambda is a
suspending function receiving `Flow<BackEventCompat>`; normal completion means *committed*, a
`CancellationException` means *abandoned*.

### 4 · 🏗️ How it works internally

1. `BackHandler(enabled) { … }` and `PredictiveBackHandler(enabled) { … }` (both in
   `androidx.activity.compose`) register an `OnBackPressedCallback` with the
   `LocalOnBackPressedDispatcherOwner`'s dispatcher, keyed to the composable's lifecycle — leaving
   composition unregisters it.
2. Callbacks form a LIFO stack; the *most recently added enabled* callback wins. `enabled` is
   snapshot state, so toggling it re-evaluates who owns back **without** recomposing the dispatcher.
3. On gesture start the platform asks the dispatcher whether an enabled callback exists. If yes, the
   system suppresses its own cross-activity preview and routes progress to the app.
4. Progress events (`BackEventCompat`: `progress` 0f→1f, `swipeEdge`, `touchX`, `touchY`) are emitted
   into the flow as the finger moves.
5. **Commit** → the flow completes normally → the code after `collect` runs.
   **Cancel** → the collecting coroutine is cancelled → your `catch (e: CancellationException)`
   block runs and must restore state.
6. `BackHandler` is the degenerate case: it receives only the commit, with no progress.

**Why legacy code fails silently.** At `targetSdk` 36 the platform does not call
`Activity.onBackPressed()` at all. An app that overrode it gets *no* callback and *no* warning — back
simply finishes the activity. Similarly, callbacks registered through non-AndroidX paths are never
consulted. There is no crash, no log; the only symptom is "back does the wrong thing", which is why
this is worth an explicit audit rather than a code review comment.

### 5 · Example

```kotlin
// ❌ BROKEN at targetSdk 36 — this override is simply never invoked.
class DetailActivity : ComponentActivity() {
    // No warning at runtime, no crash: back just finishes the activity and the
    // unsaved-changes check never runs.
    override fun onBackPressed() {
        if (hasUnsavedChanges) showDiscardDialog() else super.onBackPressed()
    }
}
```

```kotlin
// ✅ Commit-only back: a confirmation gate. No animation needed, so BackHandler is right.
@Composable
fun EditorScreen(hasUnsavedChanges: Boolean, onDiscard: () -> Unit) {
    var showDiscardDialog by remember { mutableStateOf(false) }

    // enabled is snapshot state: when there is nothing to lose, back falls through
    // to the next handler (the navigator) with no extra wiring.
    BackHandler(enabled = hasUnsavedChanges) { showDiscardDialog = true }

    if (showDiscardDialog) {
        AlertDialog(
            onDismissRequest = { showDiscardDialog = false },
            confirmButton = { TextButton(onClick = onDiscard) { Text("Discard") } },
            dismissButton = {
                TextButton(onClick = { showDiscardDialog = false }) { Text("Keep editing") }
            },
            text = { Text("Discard unsaved changes?") },
        )
    }
}
```

```kotlin
// ✅ Progress-driven back: scrub a scale+fade with the finger, reverse on cancel.
@Composable
fun PhotoDetailScreen(onNavigateBack: () -> Unit) {
    val backProgress = remember { Animatable(0f) }
    var swipeFromLeft by remember { mutableStateOf(true) }

    PredictiveBackHandler(enabled = true) { progress: Flow<BackEventCompat> ->
        try {
            progress.collect { event ->
                swipeFromLeft = event.swipeEdge == BackEventCompat.EDGE_LEFT
                backProgress.snapTo(event.progress)                // 0f … 1f
            }
            // Flow completed normally ⇒ the user COMMITTED the gesture.
            // Destructive/navigational work belongs here, never inside collect.
            onNavigateBack()
        } catch (cancelled: CancellationException) {
            // User lifted the finger before the threshold ⇒ restore.
            // In PredictiveBackHandler this cancellation is the API's "gesture
            // abandoned" signal, so catching it to animate back is correct.
            backProgress.animateTo(0f, spring(stiffness = Spring.StiffnessMediumLow))
        }
    }

    Box(
        Modifier
            // Deferred read: progress is read in draw, so the gesture avoids
            // composition/layout work while the finger moves.
            .graphicsLayer {
                val progress = backProgress.value
                val scale = 1f - progress * 0.1f
                scaleX = scale
                scaleY = scale
                alpha = 1f - progress * 0.35f
                // Pivot away from the swiping edge, as the system animation does.
                transformOrigin = TransformOrigin(if (swipeFromLeft) 1f else 0f, 0.5f)
            }
    ) { PhotoDetailContent() }
}
```

### 6 · ⚠️ Caveats & gotchas

- **Never commit destructive work inside `collect`.** Deleting a draft at progress 0.3 and then having
  the user cancel is data loss with no undo path.
- **Catch `CancellationException` only for the cancel path.** In `PredictiveBackHandler` it is the
  API's gesture-abandoned signal, so restoring UI there is correct; outside that narrow case,
  swallowing cancellation is still a bug.
- **A permanently `enabled = true` handler blocks exiting the app.** Enablement must track real state;
  `BackHandler(enabled = true) { }` with an empty body is a shipped bug that makes back do nothing.
- **Reading `backProgress` in composition destroys the frame budget** — the whole point is the
  `graphicsLayer` deferred read.
- **Handler order is registration order, LIFO.** Two enabled handlers in the same subtree means the
  inner one wins; this bites when a dialog and its host both register.
- **`android:enableOnBackInvokedCallback` in the manifest** was the pre-36 opt-in and target-36
  migration bridge. It is not the migration: it does not make legacy `onBackPressed()` work, and
  the compatibility opt-out is unavailable once you target API 37.
- **Test the cancel path.** Most predictive-back bugs are in the abandoned-gesture branch, which
  manual testing skips.

### 7 · 🧠 Misconceptions

- 🧠 *"`onBackPressed()` is deprecated but still works."* At `targetSdk` 36 it is **not called**.
  Deprecation warnings are the only hint you get, and code that never had them (a subclass override
  in a legacy module) gets nothing.
- 🧠 *"Predictive back is only an animation."* It is a *contract*: the system needs to know at gesture
  start whether you will handle it, in order to decide what to render behind your window.
- 🧠 *"`PredictiveBackHandler` replaces `BackHandler`."* They coexist. If you have no progress
  animation, `BackHandler` is simpler and correct.
- 🧠 *"Navigation libraries handle this for me."* They handle *their* back stack. App-level concerns —
  unsaved changes, dismissing a custom sheet, exiting a selection mode — remain yours.
- 🧠 *"Cancellation is rare."* On gesture navigation, partial swipes are common; the cancel path runs
  constantly in real usage.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| `BackHandler` | Two lines; lifecycle-scoped; `enabled` composes naturally with state | No progress; cannot animate |
| `PredictiveBackHandler` | Finger-scrubbed, reversible transitions; matches system motion | You own commit/cancel semantics; misuse causes data loss |
| Dispatcher registry | Enablement is queryable *before* the gesture; no override chain | LIFO ordering surprises with nested handlers |
| Progress as a `Flow` | Completion = commit, cancellation = abandon — no extra callbacks | `CancellationException` handling is easy to get wrong |
| Enforcement at targetSdk 36 | Consistent system-wide back behaviour | Silent failure mode for unmigrated code — no crash, no log |

### 9 · 🎯 When to use / avoid

| Situation | Use | Not |
|---|---|---|
| Confirm-before-leaving | `BackHandler(enabled = isDirty)` | `PredictiveBackHandler` |
| Custom screen-exit animation | `PredictiveBackHandler` + `graphicsLayer` | `BackHandler` + a fixed animation |
| Dismissing a bottom sheet / closing search | `BackHandler(enabled = isOpen)` | Intercepting back globally at the activity |
| Popping a navigation destination | Let the navigation library own it | A screen-level handler that duplicates the pop |
| Exiting the app | No handler at all | `BackHandler(enabled = true) { }` |

### 10 · 🔍 How to observe it

```bash
# Who currently owns back? The dispatcher's callback stack is dumped with the activity.
adb shell dumpsys activity <package> | grep -i -A 6 "OnBackPressedDispatcher"
```

In instrumented tests, `Espresso.pressBack()` exercises the commit path;
`UiDevice.pressBack()` does the same at the system level. For the cancel path, drive a partial swipe
with `UiDevice.swipe(...)` that stops short of the commit threshold. In a `@Preview`, the predictive
back animation is not simulated — this must be tested on a device or emulator running Android 16+.

### 11 · 📚 References

- developer.android.com → *Add support for predictive back*, `androidx.activity.compose.BackHandler`
  and `PredictiveBackHandler` reference (not linked: not fetched here).
- Cross-chapter: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md) for
  back-stack ownership; [06 · App Components](06-app-components-manifest-resources.md) for the
  manifest-level flags.

---

## Adaptive & large screens

### 1 · In one line

Branch on the **window**, never the device: `currentWindowAdaptiveInfo().windowSizeClass` drives pane
count, `FoldingFeature` drives posture, and from API 36 orientation/resizability locks are ignored on
screens with `sw ≥ 600dp`, so "portrait-only phone app" is no longer a shippable assumption.

### 2 · The problem it solves

Resource qualifiers (`layout-sw600dp`) answered the wrong question: they describe the *smallest
screen dimension of the device*, which stopped being the app's usable area the moment split-screen,
freeform windows, foldables and desktop windowing existed. An app in a 400 dp-wide split-screen pane
on a tablet was still resolving `sw600dp` resources and rendering a two-pane layout into a phone-sized
window.

Worse, apps defended themselves with `android:screenOrientation="portrait"` and
`android:resizeableActivity="false"`. On API 36 those are **ignored** for apps on displays with
`sw ≥ 600dp`, so the defence is gone and the layout has to actually work.

### 3 · Why it was designed this way

Window size classes are deliberately **coarse** — three width buckets and three height buckets — for
one reason: designers can produce three layouts, not a continuum. The breakpoints
(compact `< 600dp`, medium `600–839dp`, expanded `≥ 840dp` in width) map onto the canonical layouts
(one pane, one pane with rail, two panes).

The Material 3 Adaptive library then encodes the *canonical layouts* rather than leaving every app to
re-derive them, because the hard part is not "am I wide?" — it is navigation and state: which pane is
the navigation target, what happens to the detail pane when the window shrinks, and how the back
stack behaves across those transitions.

### 4 · 🏗️ How it works internally

**Window size class.** `currentWindowAdaptiveInfo()` (from `androidx.compose.material3.adaptive`)
returns a `WindowAdaptiveInfo` containing `windowSizeClass` (an
`androidx.window.core.layout.WindowSizeClass`) and posture information. It is backed by snapshot
state derived from the window metrics, so it updates on rotation, fold, and multi-window resize —
and recomposes only the readers.

**Canonical scaffolds** in `androidx.compose.material3.adaptive`:

| Composable | Canonical layout | Behaviour |
|---|---|---|
| `NavigationSuiteScaffold` | App-level navigation | Switches bottom bar ↔ navigation rail (↔ drawer) by size class and posture |
| `ListDetailPaneScaffold` | List-detail | Two side-by-side panes on expanded; one pane on compact/medium, with the pane you navigated to shown |
| `SupportingPaneScaffold` | Supporting pane | Main content + a supporting pane on expanded; main only on compact/medium |

> 🟡 *The library also provides navigation-aware wrappers (commonly referenced as
> `NavigableListDetailPaneScaffold` / `NavigableSupportingPaneScaffold`) plus a pane
> `Scaffold`/navigator state type. I confirmed `NavigationSuiteScaffold`,
> `ListDetailPaneScaffold` and `SupportingPaneScaffold` in the current adaptive docs; verify the
> exact navigable-wrapper names and their scaffold-navigator API against the
> `compose-material3-adaptive` release notes before using them.*

**Foldables.** `WindowInfoTracker.getOrCreate(context).windowLayoutInfo(activity)` emits
`WindowLayoutInfo` whose `displayFeatures` may contain a `FoldingFeature` with:
`state` (`FLAT` / `HALF_OPENED`), `orientation` (`HORIZONTAL` / `VERTICAL`),
`occlusionType` (`NONE` / `FULL`) and `bounds`. Tabletop posture is
`state == HALF_OPENED && orientation == HORIZONTAL`; book posture is the vertical equivalent. The
`bounds` matter because a hinge with `occlusionType == FULL` must not have content underneath it.
`currentWindowAdaptiveInfo()` surfaces posture so most apps never touch `WindowInfoTracker` directly.

**Multi-window and configuration.** Resizing is a configuration change; if your activity does not
declare `configChanges` for it, the activity is recreated and every non-saved state is lost. Adaptive
UI therefore forces you to get `rememberSaveable`/`SavedStateHandle` right — a two-pane → one-pane
transition must remember which item was selected.

**Input beyond touch.** Large screens mean keyboard, mouse and stylus:
`Modifier.onKeyEvent`/`onPreviewKeyEvent`, focus traversal via `FocusRequester`/`focusGroup`, hover
via `Modifier.hoverable` and `pointerHoverIcon`, right-click via
`Modifier.onClick(matcher = PointerMatcher.mouse(PointerButton.Secondary))` on the relevant surfaces,
stylus pressure/tilt through `PointerInputChange`. Drag-and-drop between apps uses
`Modifier.dragAndDropSource` / `dragAndDropTarget` with `ClipData`-backed transfer.

> 🟡 *Mouse-button matchers and some stylus APIs differ between Compose Multiplatform and
> Compose for Android; verify the exact API for your artifact set.*

### 5 · Example

```kotlin
@Composable
fun MailApp(viewModel: MailViewModel) {
    val adaptiveInfo = currentWindowAdaptiveInfo()
    val sizeClass = adaptiveInfo.windowSizeClass

    // Selection is app state, not pane state: it MUST survive the
    // two-pane → one-pane transition and process death.
    val selectedId by viewModel.selectedThreadId.collectAsStateWithLifecycle()

    NavigationSuiteScaffold(
        navigationSuiteItems = {
            MailDestination.entries.forEach { dest ->
                item(
                    selected = dest == viewModel.currentDestination,
                    onClick = { viewModel.navigateTo(dest) },
                    icon = { Icon(dest.icon, contentDescription = null) },
                    label = { Text(dest.label) },
                )
            }
        }
    ) {
        ListDetailPaneScaffold(
            directive = calculatePaneScaffoldDirective(adaptiveInfo),
            value = paneScaffoldValueFor(sizeClass, selectedId),   // your policy
            listPane = {
                ThreadList(
                    selectedId = selectedId,
                    onSelect = viewModel::select,
                )
            },
            detailPane = {
                when (val id = selectedId) {
                    null -> EmptyDetailPlaceholder()      // expanded: never blank, show a hint
                    else -> ThreadDetail(id)
                }
            },
        )
    }
}
```

> 🟡 *`calculatePaneScaffoldDirective` and the scaffold `value` type are part of the adaptive
> library's pane API; the snippet shows the shape of the wiring — confirm the exact signatures
> against the current `compose-material3-adaptive` reference before copying.*

Posture-aware layout — tabletop mode splits above/below the hinge:

```kotlin
@Composable
fun VideoScreen(activity: Activity) {
    val layoutInfo by remember(activity) {
        WindowInfoTracker.getOrCreate(activity).windowLayoutInfo(activity)
    }.collectAsStateWithLifecycle(initialValue = null)

    val fold = layoutInfo?.displayFeatures
        ?.filterIsInstance<FoldingFeature>()
        ?.firstOrNull()

    val tabletop = fold?.state == FoldingFeature.State.HALF_OPENED &&
        fold.orientation == FoldingFeature.Orientation.HORIZONTAL

    if (tabletop) {
        // Video above the hinge, controls below — the classic tabletop affordance.
        Column {
            VideoSurface(Modifier.height(with(LocalDensity.current) { fold.bounds.top.toDp() }))
            PlaybackControls(Modifier.weight(1f))
        }
    } else {
        Box { VideoSurface(Modifier.fillMaxSize()); PlaybackControlsOverlay() }
    }
}
```

### 6 · ⚠️ Caveats & gotchas

- **`android:screenOrientation` and `resizeableActivity="false"` are ignored** on `sw ≥ 600dp`
  displays at API 36+. Code that assumed portrait will run in landscape on a tablet.
- **Do not read `Configuration.screenWidthDp` to make pane decisions** — it is the *window*, but the
  size-class API also encodes the breakpoint policy and posture; hand-rolled thresholds drift from
  Material's.
- **State must be hoisted above the panes.** Selection stored inside the detail pane's composition
  disappears when the window shrinks and the pane is removed.
- **A blank detail pane on expanded windows is a bug, not an empty state.** Either select a default
  item or render an informative placeholder.
- **Multi-window resize is a configuration change** and will recreate the activity unless declared —
  `rememberSaveable` and `SavedStateHandle` are the only things that survive.
- **Foldable hinge occlusion**: content under a `FULL`-occlusion hinge is invisible, not merely
  divided.
- **Keyboard/mouse are not optional on large screens.** Focus order, Tab traversal, Escape-to-dismiss
  and right-click menus are quality-bar items on ChromeOS and desktop windowing.
- **Test at sizes, not devices.** Resizable emulators and multi-window are the fast path;
  device-name-based branching is always wrong.

### 7 · 🧠 Misconceptions

- 🧠 *"Window size class describes the device."* It describes the **current app window**. In
  split-screen on a tablet your window can be compact.
- 🧠 *"Expanded means tablet."* Expanded means ≥ 840 dp wide — a phone in desktop windowing, a
  ChromeOS window, or an unfolded foldable all qualify.
- 🧠 *"`sw600dp` resource qualifiers are equivalent."* They resolve against the device's smallest
  dimension, not the window, and cannot react to a runtime resize.
- 🧠 *"Adaptive is a layout problem."* It is a navigation and state-restoration problem wearing a
  layout costume; the pane transitions are where bugs live.
- 🧠 *"Foldables need a special code path."* Most apps need only size classes; posture matters for
  media, camera and dual-pane reading experiences.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| `WindowSizeClass` | Three buckets designers can actually deliver; window-based, so multi-window correct | Coarse — some layouts genuinely need a continuous breakpoint |
| Adaptive scaffolds | Canonical layouts, pane navigation and back behaviour solved once | Fast-moving API surface with experimental annotations; opinionated pane semantics |
| `FoldingFeature` | Real posture and hinge bounds instead of guesswork | Requires an `Activity`; only meaningful on a small fraction of devices |
| API 36 ignoring orientation locks | Consistent large-screen experience; Play ranking benefit | Existing portrait-only apps break with no code change on their side |
| Multi-window support | Broader usage contexts | Activity recreation on resize unless configured; doubles the state-restoration test matrix |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Top-level navigation that adapts | `NavigationSuiteScaffold` | Manually swapping `NavigationBar`/`NavigationRail` |
| List → detail | `ListDetailPaneScaffold` | Two `NavHost`s side by side |
| Main + contextual side content | `SupportingPaneScaffold` | A `Row` with a hard-coded width fraction |
| A single component that reflows | `BoxWithConstraints` (local constraints) | `currentWindowAdaptiveInfo()` — window-scoped, not component-scoped |
| Media/camera on foldables | `FoldingFeature` posture | Size class alone |
| Deciding "tablet or phone" | Nothing — ask about the window instead | `Build.MODEL`, `smallestScreenWidthDp`, `isTablet()` helpers |

### 10 · 🔍 How to observe it

```bash
# Resize the window without a physical device (emulator/desktop windowing)
adb shell wm size 1600x2560 && adb shell wm density 320
adb shell wm size reset && adb shell wm density reset

# Verify the activity survives (or is recreated by) a configuration change
adb shell am configure --help    # availability varies by build; the resizable emulator is the reliable path
```

Android Studio's **resizable emulator** with the foldable/tablet/desktop presets is the practical
tool: it emits real `FoldingFeature`s. In previews, `@PreviewScreenSizes` renders the standard
reference window sizes in one pass. In tests, `StateRestorationTester` verifies that a pane
transition preserves selection.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/layouts/adaptive/get-started-with-adaptive-apps>
- developer.android.com → *Window size classes*, *`androidx.window` `FoldingFeature`*, *Large screen
  app quality guidelines* (not linked: not fetched here).
- Cross-chapter: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md) for
  saved state across pane changes; [06 · App Components](06-app-components-manifest-resources.md) for
  `configChanges` and manifest attributes.

---

## Accessibility

### 1 · In one line

Compose accessibility is the **semantics tree** — a parallel tree of properties and actions that
TalkBack, Switch Access, Voice Access and the testing framework all read — and `testTag` is a
testing hook in that tree, not an accessibility property.

### 2 · The problem it solves

In the View system, accessibility was derived from the view hierarchy by
`AccessibilityNodeProvider`, with `contentDescription` on individual views and
`importantForAccessibility` to prune. Because the source of truth was the *view* tree, a custom view
that drew everything itself was completely opaque to TalkBack unless you hand-implemented a
`ExploreByTouchHelper` — hundreds of lines for a chart or a custom slider.

Compose has no view per element, so accessibility could not be derived from the render tree at all.
The semantics tree was designed from the start as the **meaning** tree: what this node is, what state
it is in, what can be done to it — separate from how it is drawn.

### 3 · Why it was designed this way

Separating meaning from rendering has three consequences the API is built around:

- **Merging.** Accessibility services want a row read as one utterance ("Alice, 3 unread messages"),
  not four separate focusable nodes. `semantics(mergeDescendants = true)` (and the `Modifier.clickable`
  default) merges a subtree into one node.
- **Clearing.** Decorative content must be *removed* from the tree, not described. That is why
  `contentDescription = null` on an `Icon` is correct and `""` is not: `null` marks it decorative.
- **Tests and assistive tech share the tree.** `onNodeWithText`, `onNodeWithContentDescription` and
  `assertIsSelected` read the same properties TalkBack does. Writing a test therefore verifies
  accessibility — *if* you assert on semantics rather than on `testTag`.

### 4 · 🏗️ How it works internally

Each `Modifier.semantics { }` contributes a `SemanticsConfiguration` to its `LayoutNode`. Compose
builds a `SemanticsOwner` view of the tree and bridges it to the platform through an
`AccessibilityNodeProvider` on the host `AndroidComposeView`, translating Compose semantics into
`AccessibilityNodeInfo` and platform actions.

| Property / API | Meaning |
|---|---|
| `contentDescription` | Spoken label for a node with no text. `null` ⇒ decorative, omitted from the tree |
| `text` | The visible text (set automatically by `Text`) |
| `stateDescription` | The *state* in words: "selected", "3 of 7", "on" |
| `role = Role.Button` | What kind of control it is; drives the trailing "button"/"switch" utterance and gesture affordances |
| `onClick(label = "Open profile") { }` | Action + the verb TalkBack announces ("double-tap to *open profile*") |
| `customActions` | Actions only reachable by gesture, exposed in TalkBack's local context menu |
| `liveRegion = LiveRegionMode.Polite` | Announce changes without moving focus (validation errors, timers) |
| `heading()` | Enables heading-by-heading navigation |
| `disabled()` / `selected` / `toggleableState` | State that services announce and act on |
| `mergeDescendants = true` | Collapse the subtree into one accessible node |
| `clearAndSetSemantics { }` | Discard the subtree's semantics and substitute your own |
| `testTag` | Test identifier only — **not** exposed as a label to assistive services |

**Touch targets.** The 48 dp minimum is a physical-ergonomics rule (~9 mm, the pad of an adult
finger). Material components enforce a minimum interactive size internally, so a 24 dp `Icon` inside
an `IconButton` still has a 48 dp target while drawing at 24 dp. A bare
`Icon(Modifier.clickable { })` does **not**: the target is the icon's 24 dp bounds.

**Merging semantics.** `Modifier.clickable` sets `mergeDescendants = true` implicitly, which is why a
clickable `Row` reads as one node. Nested clickables therefore create nested merged nodes — usually
undesirable; give the inner control `clearAndSetSemantics` or restructure.

### 5 · Example

```kotlin
// ❌ BEFORE: five focus stops, no roles, no state, a 24dp target, testTag as "the label".
@Composable
fun MessageRowBroken(thread: Thread, onOpen: () -> Unit, onToggleStar: () -> Unit) {
    Row(Modifier.testTag("message_row").clickable { onOpen() }) {
        Image(painterResource(thread.avatar), contentDescription = "avatar")   // decorative!
        Text(thread.sender)
        Text(thread.snippet)
        Text("${thread.unreadCount}")
        Icon(
            imageVector = if (thread.starred) Icons.Filled.Star else Icons.Outlined.StarBorder,
            contentDescription = "star",
            modifier = Modifier.size(24.dp).clickable { onToggleStar() },      // 24dp target
        )
    }
}

// ✅ AFTER: one merged node with a role, a state description and a custom action;
//    the star is a real 48dp toggle; decoration is removed from the tree.
@Composable
fun MessageRow(thread: Thread, onOpen: () -> Unit, onToggleStar: () -> Unit) {
    Row(
        Modifier
            .testTag("message_row")                       // tests only
            .clickable(onClickLabel = "Open conversation") { onOpen() }
            .semantics(mergeDescendants = true) {
                // Composed, human-ordered utterance instead of four fragments.
                contentDescription =
                    "${thread.sender}. ${thread.snippet}. ${thread.unreadCount} unread"
                stateDescription = if (thread.starred) "Starred" else "Not starred"
                customActions = listOf(
                    CustomAccessibilityAction(
                        label = if (thread.starred) "Remove star" else "Add star",
                        action = { onToggleStar(); true },
                    )
                )
            }
    ) {
        Image(
            painter = painterResource(thread.avatar),
            contentDescription = null,                    // decorative ⇒ omitted, not ""
        )
        Column(Modifier.weight(1f)) {
            Text(thread.sender, style = MaterialTheme.typography.titleMedium)
            Text(thread.snippet, maxLines = 1, overflow = TextOverflow.Ellipsis)
        }
        IconToggleButton(                                 // enforces the 48dp target
            checked = thread.starred,
            onCheckedChange = { onToggleStar() },
            modifier = Modifier.clearAndSetSemantics { },  // parent's custom action covers it
        ) {
            Icon(
                imageVector = if (thread.starred) Icons.Filled.Star else Icons.Outlined.StarBorder,
                contentDescription = null,
            )
        }
    }
}

// A custom drawn control needs its semantics written by hand — nothing is inferred.
@Composable
fun VolumeDial(value: Float, onValueChange: (Float) -> Unit) {
    Canvas(
        Modifier
            .size(56.dp)
            .semantics {
                role = Role.Switch                        // closest matching role
                contentDescription = "Volume"
                stateDescription = "${(value * 100).roundToInt()} percent"
                setProgress { target -> onValueChange(target.coerceIn(0f, 1f)); true }
            }
    ) { /* draw the dial */ }
}
```

### 6 · ⚠️ Caveats & gotchas

- **`contentDescription = ""` is not `null`.** An empty string creates a focusable node that
  announces nothing — a silent trap for the user. `null` removes it.
- **Describing decoration is worse than skipping it.** "Image, avatar, image" is noise.
- **`Modifier.size(24.dp).clickable {}` ships a failing touch target.** Wrap in a Material button, or
  give the node a 48 dp size with a smaller drawn icon.
- **`clearAndSetSemantics` on the wrong node deletes real information** — including text the user
  needs. Use it to suppress *duplication*, not content.
- **`liveRegion` on a frequently-changing value floods the user.** Reserve `Polite` for meaningful
  transitions and never use `Assertive` for routine updates.
- **Custom gestures are invisible.** Drag-to-reorder, swipe-to-delete and pinch have no accessibility
  representation unless you add `customActions`.
- **Colour is not state.** A red border communicating "invalid" needs `stateDescription` or an error
  semantics property as well.
- **`testTag` in production builds** is retained in the semantics tree; it is not a leak, but relying
  on it in tests hides the accessibility gaps those tests would otherwise reveal.

### 7 · 🧠 Misconceptions

- 🧠 *"`testTag` helps accessibility."* It is a test identifier. TalkBack never speaks it and Switch
  Access never targets it.
- 🧠 *"Material components are accessible by default."* They provide roles, minimum target sizes and
  click labels. They cannot know that your row's four `Text`s are one logical item, or that a colour
  means "error".
- 🧠 *"Accessibility is for blind users."* Switch Access, Voice Access, keyboard navigation, large
  font scales and reduced-motion settings all read the same tree. Font-scale breakage (fixed-height
  `Row`s clipping text at 200%) is by far the most commonly reported issue.
- 🧠 *"Adding `contentDescription` everywhere improves it."* Over-description is a recognised defect:
  each redundant node is another swipe the user must make.
- 🧠 *"You need TalkBack expertise to test."* Turning it on and traversing one screen with swipe-right
  finds most defects in minutes.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Semantics tree | Works for fully custom-drawn UI where the View system needed `ExploreByTouchHelper` | Nothing is inferred for custom drawing — silence is the default |
| Merging | One natural utterance per row | Implicit merging via `clickable` surprises people; nested clickables produce nested merged nodes |
| Shared with tests | Every semantics assertion doubles as an accessibility check | Only if you assert on semantics; `testTag`-only tests prove nothing |
| `customActions` | Makes gesture-only interactions reachable | Extra API surface per gesture; easily forgotten |
| 48 dp enforcement in Material | Free compliance for standard components | Custom composables get no enforcement and no warning |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| A row that should read as one item | `semantics(mergeDescendants = true) { contentDescription = … }` | Four separate `contentDescription`s |
| Purely decorative image | `contentDescription = null` | `""` or "decorative image" |
| Communicating on/off, selected, progress | `stateDescription` / `toggleableState` / `setProgress` | Colour or icon shape alone |
| A gesture-only action | `customActions` | Nothing — the action is unreachable |
| Locating a node in a test | Prefer `onNodeWithText` / `onNodeWithContentDescription`; use `testTag` to disambiguate | `testTag` as the default locator |
| Suppressing duplicated child semantics | `clearAndSetSemantics { }` on the child | Removing the child's `contentDescription` (breaks reuse) |
| Announcing an async result | `liveRegion = LiveRegionMode.Polite` | Moving focus programmatically |

### 10 · 🔍 How to observe it

```kotlin
// Dump the semantics tree — the exact tree TalkBack sees.
composeTestRule.onRoot(useUnmergedTree = false).printToLog("SEMANTICS")

// Assert on meaning, not on tags.
composeTestRule
    .onNodeWithContentDescription("Alice. See you at 6. 2 unread")
    .assertHasClickAction()
    .assert(SemanticsMatcher.expectValue(SemanticsProperties.StateDescription, "Starred"))
```

Manual passes that find real bugs fast:
- **TalkBack** — swipe right through the screen; count how many stops a single row takes.
- **Accessibility Scanner** (Play Store app) — flags contrast and touch-target failures.
- **Font scale**: `adb shell settings put system font_scale 2.0` — then look for clipped text.
- **Switch Access / keyboard**: Tab through the screen; anything unreachable is a defect.

### 11 · 📚 References

- developer.android.com → *Accessibility in Compose*, *Semantics in Compose*, *Principles for
  improving app accessibility* (not linked: not fetched here).
- Cross-chapter: [17 · Testing](17-testing.md) for semantics-based test strategy;
  [Gestures & input](#gestures--input) above — every custom gesture owes a `customActions` entry.

---
## Text

### 1 · In one line

`Text` is the Material wrapper over `BasicText`; `AnnotatedString` carries span/paragraph styling and
link annotations; and for input the recommended model is **state-based** `TextField(state =
rememberTextFieldState())` with `InputTransformation`/`OutputTransformation`, not
`value`/`onValueChange`.

### 2 · The problem it solves

`EditText` conflated three things: the text model, the IME connection, and the view. The Compose
`value`/`onValueChange` form inherited the worst part of that — it made the app the **round-trip
owner** of every keystroke. The IME sends an edit, the callback fires, the app updates state
asynchronously (a `ViewModel`, a `Flow`, a network-validated field), and the composition renders one
or more frames later. In between, the IME's idea of the text and the app's disagree. The observable
results are the classic ones: characters appearing out of order under fast typing, the cursor jumping
to the end, and CJK/predictive composing regions being destroyed mid-word.

Formatting made it worse: `VisualTransformation` required you to supply an `OffsetMapping` between
raw and displayed text, and getting it slightly wrong produced cursor positions that were off by the
number of inserted separators — the "phone number field where backspace deletes the wrong digit" bug.

### 3 · Why it was designed this way

The state-based API makes `TextFieldState` the **single owner** of text, selection and composition,
and removes the `onValueChange` callback entirely. That is the whole design: with no callback there
is no place to introduce asynchrony, so the IME and the app cannot disagree. Edits are applied to the
state object synchronously; the app observes rather than mediates.

The transformation split follows from the same reasoning:

- `InputTransformation` runs **before** an edit is committed to the state — it can reject or rewrite
  (max length, digits only, uppercase).
- `OutputTransformation` changes only **presentation** — and because the underlying state is
  untouched, no offset mapping is required from you.

The `Text`/`BasicText` split exists so that `foundation` has no Material dependency: `BasicText`
provides layout and rendering; `Text` adds theme-derived colour and typography.

### 4 · 🏗️ How it works internally

- **Rendering path for text**: `AnnotatedString` + `TextStyle` → font resolution
  (`FontFamily.Resolver`, which may suspend for downloadable fonts) → shaping → line breaking under the
  incoming `Constraints` → `TextLayoutResult` (per-line metrics, per-character offsets, `getBoundingBox`,
  `getOffsetForPosition`) → draw. Shaping dominates, so `Text` caches the `TextLayoutResult` and reuses
  it when text, style, constraints, density and layout direction are unchanged.
- **`AnnotatedString`** is a `String` plus three range lists: `SpanStyle` ranges (character-level:
  colour, weight, `fontSize`, `textDecoration`), `ParagraphStyle` ranges (block-level: alignment, line
  height, text direction), and generic annotations — including `LinkAnnotation.Url` /
  `LinkAnnotation.Clickable`, which make links first-class: they are focusable, keyboard-activatable
  and exposed to accessibility, which the old `ClickableText` + `pointerInput` approach never was.
- **`TextFieldState`** holds the text, the selection range, and the IME composition range.
  `rememberTextFieldState(initialText)` is `rememberSaveable`-backed, so it survives configuration
  change and process death. Reading it (`state.text`) is a snapshot read; editing goes through
  `state.edit { … }` or the IME pipeline. `SecureTextField` builds on it with obfuscation policy for
  passwords. `TextFieldLineLimits.SingleLine` / `MultiLine(minHeightInLines, maxHeightInLines)`
  replaces the ambiguous `singleLine`/`maxLines`/`minLines` triple, and `KeyboardActionHandler`
  replaces `KeyboardActions`.
- **Fonts.** `FontFamily(Font(R.font.inter_regular, FontWeight.Normal))` for bundled fonts;
  downloadable fonts resolve asynchronously through a provider (Google Fonts) with
  `androidx.compose.ui.text.googlefonts`, requiring a certificate declaration in resources. Async
  resolution means the first frame may render a fallback — budget for it rather than blocking.
- **`autoSize`** shrinks text to fit its constraints instead of ellipsising — useful for headline
  slots with unpredictable localised lengths.

> 🟡 *`autoSize` (and its `TextAutoSize` step-based configuration) and the `LinkAnnotation` APIs have
> landed relatively recently; confirm availability in the Compose BOM version you are on before
> depending on them.*

**Emoji.** `androidx.emoji2` is auto-initialised via `androidx.startup` and back-ports emoji glyphs on
older API levels. Text measurement must account for surrogate pairs and ZWJ sequences: `String.length`
is a UTF-16 unit count, not a grapheme count, so truncating by `length` splits emoji.

### 5 · Example

```kotlin
// ✅ State-based input: TextFieldState is the single owner. No onValueChange,
//    therefore no async round trip and no cursor-jump / reordering class of bug.
@Composable
fun CardNumberField(state: TextFieldState = rememberTextFieldState()) {
    TextField(
        state = state,
        label = { Text("Card number") },
        lineLimits = TextFieldLineLimits.SingleLine,
        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
        // Runs BEFORE the edit is committed: the state never contains anything invalid.
        inputTransformation = InputTransformation
            .maxLength(16)
            .then { if (!asCharSequence().all(Char::isDigit)) revertAllChanges() },
        // Presentation only: the state stays "4111111111111111"; the user sees groups of 4.
        // No OffsetMapping to write, so backspace behaves correctly by construction.
        outputTransformation = OutputTransformation {
            for (position in listOf(12, 8, 4)) if (length > position) insert(position, " ")
        },
    )
}

// Reading the value where you need it — a snapshot read, so only readers recompose.
@Composable
fun PayButton(cardState: TextFieldState, onPay: (String) -> Unit) {
    val digits = cardState.text.toString()
    Button(onClick = { onPay(digits) }, enabled = digits.length == 16) { Text("Pay") }
}

// Validating asynchronously without ever mediating the keystrokes.
@Composable
fun UsernameField(state: TextFieldState, check: suspend (String) -> Boolean) {
    var available by remember { mutableStateOf<Boolean?>(null) }
    LaunchedEffect(state) {
        snapshotFlow { state.text.toString() }
            .debounce(400)
            .distinctUntilChanged()
            .collectLatest { available = check(it) }
    }
    TextField(state = state, isError = available == false, label = { Text("Username") })
}
```

```kotlin
// AnnotatedString with a real, accessible link — not a pointerInput hack.
@Composable
fun TermsNotice(onOpen: (String) -> Unit) {
    val text = buildAnnotatedString {
        append("By continuing you accept our ")
        withLink(
            LinkAnnotation.Clickable(
                tag = "terms",
                styles = TextLinkStyles(
                    style = SpanStyle(
                        color = MaterialTheme.colorScheme.primary,
                        textDecoration = TextDecoration.Underline,
                    )
                ),
                linkInteractionListener = { onOpen("https://example.com/terms") },
            )
        ) { append("Terms of Service") }
        append(".")
    }
    Text(text)   // focusable, keyboard-activatable, and announced as a link by TalkBack
}
```

### 6 · ⚠️ Caveats & gotchas

- **Do not mirror `TextFieldState` into a `ViewModel` `StateFlow` on every keystroke.** That
  re-introduces the exact async round trip the API removed. Hoist the *state object* itself, or read
  it with `snapshotFlow` at a debounce boundary.
- **`state.text` is a `CharSequence`, not a `String`.** `state.text == "abc"` is false; use
  `state.text.toString()` or `contentEquals`.
- **`InputTransformation` runs on every edit** — keep it cheap and pure; a regex compiled inside it
  runs per keystroke.
- **Downloadable fonts resolve asynchronously**; the first composition renders a fallback, and a
  layout that assumed the final metrics will shift.
- **`maxLines = 1` + `overflow = Ellipsis` on a `Row` with `weight`** is the standard truncation
  pattern; without `weight` the text pushes siblings off-screen instead.
- **Truncating by `String.length` splits emoji and combining marks.** Use `BreakIterator` or a
  grapheme-aware helper.
- **Text is your most expensive common composable.** A list row with five styled `Text`s costs more
  in shaping than the entire rest of the row's composition.
- **Font scale up to 200 %** is a system setting; fixed-height text containers clip. Test it.

### 7 · 🧠 Misconceptions

- 🧠 *"`BasicTextField` is the modern API and `TextField` is legacy."* The axis is Material vs
  foundation, not old vs new. The old/new axis is `value`/`onValueChange` vs `TextFieldState` — and
  both `TextField` and `BasicTextField` have state-based overloads.
- 🧠 *"`onValueChange` is fine if I update state synchronously."* It is fine *until* something between
  the callback and the render is asynchronous — a `ViewModel` hop, a `Flow`, or a validation call.
  The state-based API removes the possibility rather than the symptom.
- 🧠 *"`OutputTransformation` needs an `OffsetMapping`."* That was `VisualTransformation`'s
  requirement, and its main source of bugs. `OutputTransformation` does not.
- 🧠 *"`Text` and `BasicText` differ in performance."* `Text` resolves theme colour and typography and
  then delegates. The cost is text layout, which is identical.
- 🧠 *"emoji2 is only for old devices."* It also normalises newer emoji sequences; disabling it
  produces tofu for sequences the device font predates.

### 8 · ✅❌ Pros & cons

| Choice | ✅ | ❌ |
|---|---|---|
| State-based `TextField` | No async round trip; survives config change and process death; transformation split removes offset mapping | Migration is a redesign of validation/persistence boundaries, not a rename |
| Value-based `TextField` | Familiar; trivial to bind to an existing `StateFlow<String>` | Reordering/cursor-jump bugs under fast IME input; `VisualTransformation` offset mapping |
| `AnnotatedString` + `LinkAnnotation` | Links are focusable, keyboard-operable and accessible | Building it per recomposition allocates; `remember` it when the inputs are stable |
| `BasicText`/`BasicTextField` | No Material dependency; full control | You supply every decoration, colour and state |
| Downloadable fonts | No APK size cost for the font files | Async first frame; provider certificate config; offline fallback must be designed |
| `autoSize` | Headlines survive long localisations without ellipsis | Re-measures to find a fit; avoid in long lists |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Any new text input | `TextField(state = rememberTextFieldState())` | `value`/`onValueChange` |
| Password entry | `SecureTextField` | `TextField` + `PasswordVisualTransformation` |
| Formatted display (card, phone, currency) | `OutputTransformation` | `VisualTransformation` + hand-written `OffsetMapping` |
| Constraining input | `InputTransformation` | Filtering inside `onValueChange` |
| Line count control | `TextFieldLineLimits` | `singleLine` + `maxLines` + `minLines` |
| Inline links | `LinkAnnotation` in an `AnnotatedString` | `ClickableText` / `pointerInput` on text |
| Fully custom editing surface | `BasicTextField` + your own decoration | Fighting `TextField`'s Material internals |
| Text on a `Canvas` | `rememberTextMeasurer()` + cached `TextLayoutResult` | Measuring inside the draw lambda |

### 10 · 🔍 How to observe it

```kotlin
// Layout facts: line count, per-line bounds, hit-testing offsets.
Text(
    text = title,
    onTextLayout = { layout: TextLayoutResult ->
        Log.d("Text", "lines=${layout.lineCount} didOverflow=${layout.hasVisualOverflow}")
    },
)
```

- **Font scale**: `adb shell settings put system font_scale 2.0` (reset with `1.0`) — the fastest way
  to find clipped text.
- **Locale**: `@Preview(locale = "ar")` renders RTL; pseudo-locales
  (`adb shell settings put system system_locales en-XA`) expand strings ~50 % to expose truncation.
- **IME behaviour**: test with a predictive/gesture keyboard and a CJK IME — composing-region bugs
  only appear there.
- **Semantics**: `printToLog` shows the text field's editable text and selection as assistive
  technology sees them.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/text/user-input>
- developer.android.com → *Text in Compose*, *Style text*, *Downloadable fonts*, `androidx.emoji2`
  (not linked: not fetched here).
- Cross-chapter: [The rendering path](#the-rendering-path) above for text measurement cost;
  [18 · Security & Privacy](18-security-and-privacy.md) for password/autofill handling.

---

## Compose in a real app

### 1 · In one line

Production Compose is the integration layer: navigation (Nav3), previews and multipreview as the
inner loop, screenshot tests as the regression net, and View interop where migration is incremental —
all judged against a release build.

### 2 · The problem it solves

Every topic above is local. What breaks in a real app is the seams: a screen that works in isolation
loses its scroll position after process death because state lived in `remember`; a preview that looks
perfect crashes on device because it depended on a `ViewModel`; a design-system change silently
alters 40 screens because there was no visual regression net; a half-migrated screen loses touch
events at the `ComposeView`/`AndroidView` boundary.

### 3 · Why it was designed this way

Compose deliberately does **not** own navigation, dependency injection or data. The runtime's only
contract is "state in, UI out", which is what allows a Compose screen to be hosted by an `Activity`,
a `Fragment`, a `ComposeView` inside a `RecyclerView` row, or a wearable surface. The cost of that
neutrality is that integration is your design decision, and the most common production defects live
exactly there.

Previews are a consequence of the same property: because a composable is a function of its
parameters, it is renderable without a device — but only if the parameters are *data*, not a
`ViewModel` or a `Context`. That constraint is why "make it previewable" and "make it testable" are
the same refactor.

### 4 · 🏗️ How it works internally

**Navigation.** Navigation 3 models the back stack as an observable **list of keys** that you own,
with a display composable rendering entries for those keys. Because the back stack is ordinary state,
adaptive multi-pane layouts can render *more than one* entry at a time — the structural problem Nav2
could not solve. Detailed API and migration are in
[07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md); the Compose-side
obligations are: keys must be `Saveable`, screen state must be hoisted to a `ViewModel` scoped to the
entry, and pane transitions must not lose selection.

**Previews.** `@Preview` is processed by the tooling, which composes the function in a
`ComposeViewAdapter` inside the IDE's rendering sandbox. `@PreviewParameter(MyProvider::class)`
supplies a `Sequence<T>` of states, producing one render per element. **Multipreview** is just an
annotation annotated with several `@Preview`s — built-ins include `@PreviewLightDark`,
`@PreviewFontScale`, `@PreviewScreenSizes` and `@PreviewDynamicColors`, and you can define your own.

**Interop.** `AndroidView(factory = { … }, update = { … })` hosts a View inside Compose (`MapView`,
`PlayerView`, `AdView`); `ComposeView` hosts Compose inside a View hierarchy. The `update` lambda runs
on every recomposition where its read state changed, so it must be idempotent. A `ComposeView` inside
a `RecyclerView` needs an explicit `ViewCompositionStrategy` (typically
`DisposeOnViewTreeLifecycleDestroyed`) or compositions leak per recycled row.

**Screenshot testing.** Renders composables to bitmaps and diffs against golden images — see
[17 · Testing](17-testing.md). Note that Paparazzi and Roborazzi are community projects, not official
Google tooling.

### 5 · Example

```kotlin
// Screen split so the UI is a pure function of data: previewable AND testable.
@Composable
fun OrderRoute(viewModel: OrderViewModel = hiltViewModel()) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    OrderScreen(state = state, onRetry = viewModel::retry, onSelect = viewModel::select)
}

@Composable
fun OrderScreen(state: OrderUiState, onRetry: () -> Unit, onSelect: (OrderId) -> Unit) {
    when (state) {
        OrderUiState.Loading -> LoadingIndicator()
        is OrderUiState.Error -> ErrorPane(state.message, onRetry)
        is OrderUiState.Ready -> OrderList(state.orders, onSelect)
    }
}

// One provider, every meaningful state — including the ones QA never files bugs for.
class OrderStateProvider : PreviewParameterProvider<OrderUiState> {
    override val values = sequenceOf(
        OrderUiState.Loading,
        OrderUiState.Error("No connection"),
        OrderUiState.Ready(orders = persistentListOf()),                 // empty
        OrderUiState.Ready(orders = persistentListOf(sampleOrder)),      // single
        OrderUiState.Ready(orders = List(20) { sampleOrder }.toImmutableList()),
    )
}

// A custom multipreview: one annotation, the whole matrix.
@PreviewLightDark
@PreviewFontScale
@PreviewScreenSizes
annotation class AppPreviews

@AppPreviews
@Composable
private fun OrderScreenPreview(
    @PreviewParameter(OrderStateProvider::class) state: OrderUiState,
) {
    AppTheme { OrderScreen(state = state, onRetry = {}, onSelect = {}) }
}
```

```kotlin
// Interop that does not leak: a MapView inside a Compose screen.
@Composable
fun RouteMap(route: Route, modifier: Modifier = Modifier) {
    AndroidView(
        modifier = modifier,
        factory = { context -> MapView(context).apply { onCreate(null) } },
        update = { view -> view.drawRoute(route) },   // must be idempotent
        onRelease = { view -> view.onDestroy() },     // Compose disposal → View teardown
    )
}
```

### 6 · ⚠️ Caveats & gotchas

- **A `@Preview` that takes a `ViewModel` is not a preview** — it needs a container and often a
  `Context`. Preview the stateless composable; the route composable is untestable by design.
- **`AndroidView`'s `update` runs on every relevant recomposition.** Non-idempotent work there
  (adding a listener, starting an animation) accumulates.
- **`ComposeView` in a `RecyclerView` without a `ViewCompositionStrategy`** leaks a composition per
  recycled row — one of the most expensive Compose interop bugs.
- **`remember` does not survive process death.** Anything the user would be annoyed to lose needs
  `rememberSaveable` or a `SavedStateHandle`.
- **Previews render without real fonts, insets or window metrics** in some configurations; an
  edge-to-edge layout can look correct in preview and wrong on device.
- **Screenshot tests fail on font/renderer changes**, not only on real regressions; budget for golden
  churn when upgrading AGP, the BOM, or the JDK.
- **A preview per state ×  multipreview matrix multiplies render count** — a 5-state provider under
  `@PreviewScreenSizes` + `@PreviewLightDark` is dozens of renders and will slow the IDE.

### 7 · 🧠 Misconceptions

- 🧠 *"Previews are tests."* They render; they assert nothing. Only screenshot tests with goldens
  catch regressions.
- 🧠 *"Compose replaces Fragments/Activities."* It replaces the *view layer*. Activities remain the
  process/lifecycle/window unit; edge-to-edge, predictive back and insets are all activity-level.
- 🧠 *"Interop is a temporary migration cost."* Maps, video players, ads, web views and camera
  previews are permanently View-based for most apps.
- 🧠 *"Navigation 3 is Nav2 with a new API."* Nav2's back stack is owned by the library; Nav3's is
  owned by you, which is what makes multi-pane and adaptive back behaviour expressible.
- 🧠 *"Hoisting state to a ViewModel makes UI testable."* It makes the *screen* untestable in
  isolation unless you also keep a stateless composable underneath.

### 8 · ✅❌ Pros & cons

| Practice | ✅ | ❌ |
|---|---|---|
| Route/screen split | Previewable, screenshot-testable, unit-testable UI | One extra composable per screen; boilerplate in a large app |
| `@PreviewParameter` | Every state rendered including the ones nobody clicks to | Providers are code you must maintain alongside the model |
| Multipreview | Theme × font-scale × size matrix in one annotation | Render count explodes; IDE responsiveness suffers |
| Screenshot tests | Catches design-system regressions across every screen | Golden churn on toolchain upgrades; storage per image; flaky across renderers |
| `AndroidView` interop | Reuse mature View components | Idempotency and disposal are yours; two layout systems in one tree |
| `rememberSaveable` | Survives config change and process death | Only `Bundle`-compatible types without a custom `Saver`; large values are a `TransactionTooLarge` risk |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Screen that a designer will review | Stateless composable + `@PreviewParameter` | Preview of the route composable |
| Theme/typography regression safety | Screenshot tests over key screens | More previews |
| Transient UI state (expanded, tab) | `remember` / `rememberSaveable` | ViewModel state |
| State that must survive process death | `SavedStateHandle` / `rememberSaveable` | `remember` |
| Maps, video, ads, camera | `AndroidView` | Reimplementing in Compose |
| Incremental migration of a Fragment | `ComposeView` + explicit `ViewCompositionStrategy` | A big-bang rewrite |
| Multi-pane adaptive navigation | Nav3's owned back stack (see ch07) | Two coordinated `NavHost`s |

### 10 · 🔍 How to observe it

```kotlin
// Prove state survives process death without killing the app by hand.
@Test fun selectionSurvivesRecreation() {
    val restorationTester = StateRestorationTester(composeTestRule)
    restorationTester.setContent { OrderRoute() }
    composeTestRule.onNodeWithText("Order #1").performClick()
    restorationTester.emulateSavedInstanceStateRestore()
    composeTestRule.onNodeWithText("Order #1").assertIsSelected()
}
```

```bash
# Real process death, on device
adb shell am kill com.example.app        # then reopen from Recents
```

Android Studio's **Compose Preview → Interactive** and **Animation Preview** exercise state and
motion without a device. **Layout Inspector** on a running app shows the composition hierarchy
including `AndroidView` boundaries, which is how you find a leaked interop composition.

### 11 · 📚 References

- developer.android.com → *Compose previews*, *Compose and other libraries (interop)*,
  *Navigation 3* (not linked: not fetched here).
- Cross-chapter: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md) —
  Nav3 in full; [17 · Testing](17-testing.md) — screenshot and semantics testing;
  [09 · Architecture & Modularization](09-architecture-and-modularization.md) — the UI-state
  contract that makes the route/screen split work.

---

## 🧩 Design patterns in play

Cross-links go to the sibling guide:
[Creational](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ·
[Structural](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ·
[Behavioral](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md)

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `AnimationSpec` (`spring` / `tween` / `keyframes`) | **Strategy** ✅ canonical | Interchangeable algorithms behind one interface, selected at the call site without changing the animation machinery | *Strategy*: `AnimationSpec<T>`. *Concrete strategies*: `SpringSpec`, `TweenSpec`, `KeyframesSpec`. *Context*: `Animatable`/`Transition`, which holds a spec and delegates value computation to it. Dependency points **from** the animation **to** the spec; specs know nothing about who uses them. |
| `WindowSizeClass` layout branching | **Strategy** ✅ canonical | The layout algorithm (single pane / rail+pane / two panes) is selected by a runtime classification rather than compiled-in conditionals on device identity | *Context*: your screen composable. *Strategy selector*: `currentWindowAdaptiveInfo().windowSizeClass`. *Concrete strategies*: the pane scaffolds. Selection is re-evaluated on every window change because the size class is snapshot state. |
| `NestedScrollConnection` chain | **Chain of Responsibility** ✅ canonical | A scroll delta is offered to each ancestor in turn; each consumes what it wants and passes on the remainder | *Handlers*: each `NestedScrollConnection` in the modifier chain. *Request*: the `Offset` delta. *Chain order*: `onPreScroll` outermost→innermost, `onPostScroll` innermost→outermost. Unlike classic CoR, the request is *partially* consumed rather than terminated. Same family as touch dispatch and OkHttp interceptors. |
| `WindowInsets` apply-and-consume | **Chain of Responsibility** 🟡 approximate | Each layer handles part of the inset and passes the unconsumed remainder down — but propagation is parent→child through layout, not a linear handler list | *Handlers*: nodes with `windowInsetsPadding`/`consumeWindowInsets`. *Request*: the typed inset value. *Termination*: full consumption yields zero to descendants. |
| `Modifier` chain | **Decorator** ✅ canonical | Each modifier wraps the behaviour of what follows, preserving the `Modifier` type, so chains compose arbitrarily | *Component*: `Modifier`. *Decorators*: `Modifier.Element` implementations (`PaddingElement`, `DrawBehindElement`, …) materialised as `Modifier.Node`s. *Order is semantic*: `padding().background()` differs from `background().padding()` because each wraps the rest of the chain. |
| Lazy layout item reuse (`contentType`) | **Object Pool** ✅ canonical | Retired item compositions are kept in a pool keyed by content type and handed back out instead of being rebuilt | *Pool*: the lazy layout's reusable-composition store. *Key*: `contentType`. *Client*: the measure policy. Same family as `RecycledViewPool` and `Message.obtain()`, but pooling *compositions*, not views. |
| Lazy layout item **`key`** | **Identity Map** 🟡 approximate | A key→slot map preserves per-item state across reordering; it is not a GoF pattern, it is the identity-map idea from data mapping | *Map*: key → previous index/slot. *Identified object*: the item's composition and its `remember`ed state. |
| `CompositionLocal` (theme, density, insets) | **Service Locator** 🟡 approximate — and explicitly **not** Dependency Injection | Values are looked up implicitly by consumers rather than passed in; scoped by tree position | *Registry*: the composition's local map. *Provider*: `CompositionLocalProvider`. *Consumer*: any composable reading `.current`. It resembles a scoped Service Locator; calling it DI is wrong — nothing is injected into the consumer's signature. |
| `derivedStateOf` | **Observer + memoised projection** 🟡 approximate | Observes upstream snapshot state and re-publishes only when its computed output changes; closest classic relative is a cached computed property | *Subject*: the upstream state objects (recorded automatically). *Observer/Subject*: the `DerivedSnapshotState`. *Observers*: whoever reads it. Not the GoF Observer — registration is implicit via snapshot read recording. |
| `PredictiveBackHandler` progress `Flow` | **Observer** ✅ canonical | The system publishes gesture progress; the composable subscribes; unsubscription is coroutine cancellation | *Subject*: `OnBackPressedDispatcher` + the platform gesture. *Observer*: the collecting coroutine. *Detach*: leaving composition or gesture cancellation. |
| `Animatable` | **State machine + Command** 🟡 approximate | `animateTo`/`snapTo`/`animateDecay`/`stop` are commands mutating one owned animated value; the mutex enforces one active command | *Receiver*: `Animatable`'s value + velocity. *Commands*: its suspend functions. *Arbiter*: the internal mutator mutex, which cancels the previous command. |
| `TwoWayConverter` (`Dp` ↔ `AnimationVector1D`) | **Adapter** ✅ canonical | Converts an arbitrary type into the float-vector interface the animation engine requires, and back | *Target*: `AnimationVector`. *Adaptee*: `Dp`, `Color`, `Offset`, `IntSize`. *Adapter*: `TwoWayConverter`. This **is** the GoF Adapter, unlike `RecyclerView.Adapter`, which is not. |
| `rememberSaveable` + `Saver` | **Memento** ✅ canonical | State is externalised to an opaque bundle-compatible representation and later restored, without exposing internals to the caretaker | *Originator*: the composable's state. *Memento*: the saved value. *Caretaker*: `SaveableStateRegistry` → `Bundle`. Same family as `onSaveInstanceState`. |
| `TextMeasurer` / `drawWithCache` | **Flyweight + cache** ✅ canonical | Expensive intrinsic objects (shaped text layouts, `Path`, `Brush`) are created once and shared across frames | *Flyweight factory*: `TextMeasurer`'s internal LRU / the `drawWithCache` build block. *Flyweights*: `TextLayoutResult`, `Path`, `Brush`. *Extrinsic state*: the per-frame draw parameters. |
| `SemanticsModifier` tree | **Bridge** 🟡 approximate | A meaning abstraction is kept separate from the rendering implementation so either can vary independently | *Abstraction*: the semantics tree. *Implementor*: the platform `AccessibilityNodeProvider`. Also readable as an Adapter at the platform boundary. |
| Baseline Profile generation → consumption | **Profiling-guided optimisation** ✅ (not GoF) | A representative execution produces the input to a later optimisation decision | *Producer*: `BaselineProfileRule` journey. *Artifact*: the rules file. *Consumer*: ART at install / `ProfileInstaller` at first run. |

---

## 🎤 Senior-level questions

1. **Why did Compose make skipping an *inference* rather than something you declare, and what did
   that cost?**
   Requiring `@Stable` on every model type would have forced a Compose dependency into pure-Kotlin
   domain modules and made incremental adoption impossible. Inference keeps domain code Compose-free,
   at the cost of opacity — you cannot see from the source whether `MessageRow` skips. The compiler
   reports are the compensating mechanism: the optimiser dumps its own reasoning to disk. Strong
   skipping (default since Kotlin 2.0.20) later reduced the blast radius by comparing unstable
   parameters with instance equality and memoising lambdas, so an unstable type now degrades
   skipping rather than disabling it.

2. **Why is a spring the default animation spec instead of a duration-based tween?**
   Because interruption is the common case, not the exception. A spring carries velocity, so
   retargeting mid-flight is continuous — the user grabs a moving card and it follows without a
   visual discontinuity. A tween has no velocity; retargeting means restarting a duration, which
   produces the "snap then re-animate" artefact that made `ObjectAnimator` interruptions look broken.
   The trade-off is that a spring has no exact duration, so choreography against audio or video
   still needs `tween`/`keyframes`.

3. **Why is predictive back a *contract* rather than an animation API?**
   The system must decide at gesture *start* whether to render a preview of the previous
   activity/home behind your window. That is only possible if it can ask "will this app consume
   back?" before anything happens — which requires a queryable registry of enabled callbacks
   (`OnBackPressedDispatcher`), not an override chain resolved after the fact. Progress delivery and
   cancellation then follow, because a scrubbed gesture can be abandoned. At `targetSdk` 36 the
   legacy path is not merely deprecated: `onBackPressed()` is not called at all.

4. **Production: typing in a search field makes a 300-row list drop frames. Recomposition counts on
   the rows are high. Diagnose it.**
   Two candidate causes, and the compiler report distinguishes them. If the rows show `unstable`
   parameters, the list item type is unstable (usually a `List<T>` field) and the rows never skip
   when the parent recomposes. If the parameters are stable, the bug is read placement: the query
   string is read in the screen composable that also emits the list, so the enclosing
   `RecomposeScope` covers everything. Fix in order — hoist the text read into the field's own
   composable (or into `TextFieldState`, which removes the round trip entirely), make the item type
   stable, then re-measure with `FrameTimingMetric` on release. Do not add `remember` calls
   speculatively.

5. **Production: a `LazyColumn` shows the wrong expanded row after the user changes sort order, and
   the reorder animation flashes instead of sliding. One bug or two?**
   One. Both symptoms come from missing or unstable item `key`s. Without a key, slot identity is
   positional, so `remember { mutableStateOf(false) }` at position 2 is inherited by whatever item
   lands at position 2 after the sort. The same key map drives item animations: with no keys the
   animator cannot distinguish "moved" from "removed and inserted", so it plays a fade instead of a
   placement animation. Fix with `items(list, key = { it.id })` — the key must be stable, unique and
   survive process death, so a `hashCode()` is not acceptable.

6. **Production: scrolling janks, but recomposition counts are near zero. Where do you look next?**
   Recomposition is one of five stages. Check, in order: draw-phase allocations (memory profiler
   shows a sawtooth with GC bars aligned to the dropped frames); overdraw (Developer options
   overdraw view — nested `Surface`s and full-bleed backgrounds); text shaping (many styled `Text`s
   per row, or a `TextMeasurer` call inside a draw lambda); image decode on the main thread; and
   RenderThread/GPU cost, which the Studio CPU profiler does not show — use Perfetto's FrameTimeline
   or `dumpsys gfxinfo framestats` to see which side missed the deadline.

7. **Explain the difference between `Modifier.offset(x, y)` and `Modifier.offset { }` in terms of
   invalidation, and when the lambda form buys you nothing.**
   The value overload reads state during composition, so a changing offset invalidates the enclosing
   `RecomposeScope` — composition, then layout, then draw. The lambda overload is invoked during the
   placement pass, so the read registers against the layout observer: placement re-runs, composition
   and measure do not. It buys nothing if the same state is also read in the composable body — one
   stray composition read re-arms the whole subtree. It also buys nothing when the value changes
   only once per user action, where the extra indirection is pure cost.

8. **When does `graphicsLayer` make things *worse*?**
   When it converts a cheap operation into a buffered one. `compositingStrategy = Offscreen`, or an
   `alpha < 1f` on content with overlapping children, allocates a `w × h × 4` byte render target and
   adds a bandwidth round trip. Applying a layer per row of a long list creates a `RenderNode` per
   row for a translation that scrolling already handled for free. The rule: a layer pays when it
   turns *content* invalidation into *property* updates that recur every frame; it costs when the
   content was going to be re-recorded anyway or the animation is momentary.

9. **Why must Compose performance conclusions come from a release build with R8 and a Baseline
   Profile?**
   Compose executes a large number of small library methods per frame. In debug, none of them are
   AOT-compiled for your call graph, so early frames are interpreted and later ones JIT-compiled;
   tooling hooks and assertions add further overhead. R8 changes inlining, dead-code removal and DEX
   layout, and a Baseline Profile pre-compiles the startup and scroll paths. The consequence is not
   just a constant factor: the *ranking* of costs changes, so a debug-derived optimisation can target
   something that does not exist in release.

10. **`derivedStateOf` is described both as a fix and as a misuse. State the rule precisely.**
    It pays exactly when the output changes strictly less often than the input. Scroll offset
    (continuous) → "show scroll-to-top" (a boolean that flips twice) is the canonical win: readers
    invalidate twice instead of hundreds of times. `derivedStateOf { products.size }` changes as
    often as `products`, so it adds a `DerivedSnapshotState`, a dependency set and a read indirection
    for nothing. And without `remember`, a new derived state is allocated every composition and the
    cache is never hit — strictly worse than the plain expression.

11. **Production: a chat screen has a double gap above the keyboard, but only on some devices.
    Diagnose it.**
    Two layers applied the same inset. Typically `Scaffold` supplied `innerPadding` (which already
    accounts for the bottom bar and navigation bar), the content applied it, and a descendant also
    called `navigationBarsPadding()` or `imePadding()`. It is device-dependent because the nav-bar
    inset is ~48 dp with 3-button navigation and ~24 dp with gestures — small enough on gestures to
    read as "slightly odd spacing" and ship. The fix is to decide which layer owns each inset, apply
    it there, and call `consumeWindowInsets(innerPadding)` so descendants see zero. Verify across
    gesture nav, 3-button nav, IME open, hardware keyboard and landscape cutout.

12. **What exactly changed at API 36 for orientation and resizability, and what does it mean for a
    Compose codebase?**
    On displays with `sw ≥ 600dp`, `android:screenOrientation` and `resizeableActivity="false"` are
    ignored, so a portrait-locked phone app now runs in landscape and in arbitrary window sizes on
    tablets and foldables. For Compose that means every screen must branch on
    `currentWindowAdaptiveInfo().windowSizeClass` rather than device identity, selection state must
    be hoisted so it survives a two-pane → one-pane transition, and resize must be treated as a
    routine configuration change with `rememberSaveable`/`SavedStateHandle` coverage. It is a
    state-restoration problem as much as a layout one.

13. **Why is `TextFieldState` preferred over `value`/`onValueChange`, given both can be made to
    work?**
    Because `onValueChange` makes the app the round-trip owner of every keystroke: IME → callback →
    app state (possibly asynchronous) → recomposition. Any asynchrony in that path lets the IME's
    text and the app's diverge, producing reordered characters, cursor jumps and destroyed CJK
    composing regions. `TextFieldState` owns text, selection and composing region in one object with
    no callback, so the divergence is not expressible. It also splits `VisualTransformation` into
    `InputTransformation` (pre-commit) and `OutputTransformation` (presentation only), removing the
    hand-written `OffsetMapping` that caused the "backspace deletes the wrong digit" bug.

14. **Why is `testTag` insufficient for both accessibility and good tests?**
    `testTag` is a semantics property that assistive services ignore — TalkBack never speaks it,
    Switch Access never targets it. A custom control needs `contentDescription`, `Role`,
    `stateDescription` and actions to be operable at all. For tests, locating by `testTag` proves
    only that a node with that tag exists; locating by text, content description, role and state
    asserts the same contract assistive technology depends on, so the test doubles as an
    accessibility check. Use `testTag` to disambiguate identical nodes, not as the default locator.

15. **A colleague proposes marking every domain model `@Immutable` to "make Compose fast". What is
    wrong with that?**
    `@Immutable` is a promise the compiler cannot verify: it asserts no public property will ever
    change. Applied to a class with a `var` or a mutable-backed collection, Compose will skip
    recomposition and render stale UI, with no crash and no tool pointing at the annotation. It also
    does not make anything fast by itself — it makes composables *skippable*, and if `equals` walks a
    large structure the comparison can cost more than the recomposition it avoids. The correct move
    is to make the type genuinely immutable (`ImmutableList`), and reserve the stability
    configuration file for third-party types you cannot change.

---

## ✅ Best practices checklist

- [ ] 🔴 Judge every performance claim on a **release build with R8 and a Baseline Profile**; debug
      numbers are not evidence and can invert the ranking of costs.
- [ ] 🔴 Enable Compose compiler reports via the `composeCompiler { reportsDestination;
      metricsDestination }` DSL — there is no `-Pcompose.metrics.*` Gradle property.
- [ ] 🔴 Give every lazy item a **stable, unique, process-death-surviving `key`**; never `hashCode()`,
      never the index.
- [ ] 🔴 Give heterogeneous lazy feeds a `contentType` per **structural shape** — never per item id.
- [ ] 🔴 Never use `Column(verticalScroll())` for a data-driven list, and never nest two scrollers on
      the same axis.
- [ ] 🔴 Read fast-changing state (scroll, drag, animation progress, back progress) in
      `Modifier.offset { }` or `graphicsLayer { }`, never in a composable body.
- [ ] 🔴 Never allocate `Path`, `Brush`, `Paint` or a text layout inside a per-frame draw lambda; use
      `drawWithCache` and `rememberTextMeasurer`.
- [ ] 🔴 Never write snapshot state during composition that the same pass already read — move it to an
      event handler or `LaunchedEffect`.
- [ ] 🔴 Call `enableEdgeToEdge()` before/around `setContent`, apply each typed inset at exactly one
      layer, and `consumeWindowInsets` so descendants see zero.
- [ ] 🔴 Replace every `onBackPressed()` override with `BackHandler` / `PredictiveBackHandler`; at
      `targetSdk` 36 the old path is silently dead.
- [ ] 🔴 Commit destructive or navigational work only **after** the predictive-back flow completes;
      never inside `collect`.
- [ ] 🔴 Branch on `currentWindowAdaptiveInfo().windowSizeClass`, never on device model,
      `Build.MODEL`, or `smallestScreenWidthDp`.
- [ ] 🔴 Ensure every interactive node has a **48 dp** touch target and a `Role`; `testTag` is not
      accessibility.
- [ ] 🔴 Mark decorative images `contentDescription = null`, never `""`.
- [ ] 🔴 Give every custom gesture a `semantics { customActions }` entry — otherwise it is unreachable
      for TalkBack and Switch Access.
- [ ] 🔴 Use state-based `TextField(state = rememberTextFieldState())` for all new input;
      `InputTransformation` to constrain, `OutputTransformation` to format.
- [ ] 🔴 Hoist anything the user would be annoyed to lose into `rememberSaveable` or a
      `SavedStateHandle`, and verify with `StateRestorationTester`.
- [ ] 🟠 Use `derivedStateOf` only when the output changes strictly less often than the input — and
      always inside `remember`.
- [ ] 🟠 Prefer `ImmutableList`/`@Immutable` on types you own; reserve `stabilityConfigurationFile`
      for third-party types, and treat it as an unverified promise.
- [ ] 🟠 Use `Animatable` for gesture-driven or interruptible motion; `animate*AsState` for simple
      target values; `updateTransition` when several properties must stay in lockstep.
- [ ] 🟠 Add `graphicsLayer` only where it converts recurring content invalidation into property
      updates; measure before and after.
- [ ] 🟠 Reach for high-level gesture modifiers (`clickable`, `draggable`, `scrollable`,
      `transformable`) before `pointerInput`; key `pointerInput` on the values its lambda reads.
- [ ] 🟠 Wrap fast-moving Material 3 / adaptive / shared-element APIs behind your own composables so
      an experimental-API change is a one-file edit.
- [ ] 🟠 Split every screen into a stateful route and a stateless composable, and give the stateless
      one a `@PreviewParameter` provider covering loading, error, empty, one and many.
- [ ] 🟠 Test at font scale 2.0, in RTL, in dark theme, in split-screen, on gesture **and** 3-button
      navigation before calling a screen done.

---

**Previous:** [← 04 · Compose Internals & State](04-compose-internals-and-state.md) · **Index:** [README](README.md) · **Next:** [06 · App Components, Manifest & Resources →](06-app-components-manifest-resources.md)
