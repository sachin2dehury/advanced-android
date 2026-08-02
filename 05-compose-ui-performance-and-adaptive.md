# 05 · Compose UI, Performance & Adaptive Design

> Compose performance is state placement, phase placement, stability, release measurement, and adaptive platform correctness.

**In this chapter:** [Diagnosing recomposition](#diagnosing-recomposition) · [Common performance bugs](#common-performance-bugs) · [Lazy layouts](#lazy-layouts) · [Rendering path & jank](#rendering-path--jank) · [Profiles](#baseline--startup-profiles-for-compose) · [Animation](#animation) · [Gestures](#gestures--input) · [Material 3](#theming--material-3) · [Edge-to-edge](#edge-to-edge-mandatory-at-targetsdk-36) · [Predictive back](#predictive-back-mandatory-at-targetsdk-36) · [Adaptive](#adaptive--large-screens) · [Accessibility](#accessibility) · [Text](#text) · [Real app](#compose-in-a-real-app)

---

## Diagnosing recomposition  ### In one line Diagnose with Layout Inspector counts, compiler reports, trace markers, and release Macrobenchmarks before optimizing.  ### The problem it solves
- counts alone do not equal cost
- stability/skippability hidden in source
- debug builds distort performance

### Why it was designed this way
- frame deadline needs evidence
- memory pressure needs allocation/layer data
- fragmentation makes release low-end devices truth

### 🏗️ How it works internally
- Layout Inspector: recomposition/skips
- compiler reports: restartable/skippable/stable
- txt/csv: human/aggregate metrics
- Modifier trace markers: phase slices
- highlighting: heat map not verdict

| Mechanic | Why it matters |
|------|
| Layout Inspector |  recomposition/skips |
| compiler reports |  restartable/skippable/stable |
| txt/csv |  human/aggregate metrics |
| Modifier trace markers |  phase slices |
| highlighting |  heat map not verdict |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- tool overhead is real
- tiny recompositions can be fine
- reports are module-specific

### 🧠 Misconceptions
- 🧠 red highlight is not automatically bad
- 🧠 perfect skippability is not goal

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Lazy layouts  ### In one line LazyColumn/Row/Grid/StaggeredGrid subcompose visible items; keys and contentType preserve identity and reuse; Paging uses collectAsLazyPagingItems.  ### The problem it solves
- long Columns compose too much
- RecyclerView adapters were boilerplate
- feeds need incremental loading

### Why it was designed this way
- memory pressure drives visible-only composition
- prefetch protects scroll frames
- data belongs with Paging/repos, see 11-data-and-persistence.md

### 🏗️ How it works internally
- LazyLayout: item provider+measure policy
- key: identity not index
- contentType: compatible reuse
- rememberLazyListState: scroll state
- prefetch: upcoming work
- Paging: lazy item access/load states

| Mechanic | Why it matters |
|------|
| LazyLayout |  item provider+measure policy |
| key |  identity not index |
| contentType |  compatible reuse |
| rememberLazyListState |  scroll state |
| prefetch |  upcoming work |
| Paging |  lazy item access/load states |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- nested same-axis unbounded constraints break
- bad keys corrupt state
- staggered grids need benchmarks

### 🧠 Misconceptions
- 🧠 LazyColumn is not RecyclerView syntax
- 🧠 lazy does not make item code cheap

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Rendering path & jank  ### In one line Compose records nodes/draw commands to RenderNode/RenderThread/GPU; jank is not only recomposition.  ### The problem it solves
- rendering spans app main, RenderThread, GPU, text, images, GC
- layers/clips/overdraw cost
- debug builds lie

### Why it was designed this way
- frame deadline central
- layers/cache trade memory for CPU/GPU
- release + R8 + Baseline Profiles mandatory, see 14-performance-and-memory.md

### 🏗️ How it works internally
- LayoutNode: measure/draw tree
- RenderNode: display list/layer path
- graphicsLayer: transform/alpha/clip layer
- overdraw: multiple paints
- drawWithCache: cache paths/brushes
- textMeasurer: cache text layout

| Mechanic | Why it matters |
|------|
| LayoutNode |  measure/draw tree |
| RenderNode |  display list/layer path |
| graphicsLayer |  transform/alpha/clip layer |
| overdraw |  multiple paints |
| drawWithCache |  cache paths/brushes |
| textMeasurer |  cache text layout |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- layers can hurt
- clips may force extra work
- avoid draw allocations
- judge release builds

### 🧠 Misconceptions
- 🧠 jank is not always recomposition
- 🧠 graphicsLayer is not magic

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Baseline & Startup profiles for Compose  ### In one line Baseline and startup profiles precompile hot Compose/app paths; Macrobenchmark FrameTimingMetric proves frame cost.  ### The problem it solves
- Compose has many small methods
- first use cold JIT/class loading hurts
- teams need repeatable evidence

### Why it was designed this way
- startup/frame deadlines need AOT hot paths
- ART/device fragmentation varies
- compile hot paths not everything

### 🏗️ How it works internally
- Baseline Profile: bundled hot rules
- Startup profile: dex layout/start path
- ProfileInstaller: install diagnostics
- Macrobenchmark: generate and measure StartupTimingMetric/FrameTimingMetric

| Mechanic | Why it matters |
|------|
| Baseline Profile |  bundled hot rules |
| Startup profile |  dex layout/start path |
| ProfileInstaller |  install diagnostics |
| Macrobenchmark |  generate and measure StartupTimingMetric/FrameTimingMetric |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- profiles must represent real flows
- regenerate after UI/nav changes
- compare profiled release to release

### 🧠 Misconceptions
- 🧠 profiles help early interactions too
- 🧠 library profiles are not enough

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Animation  ### In one line Use animate*AsState for simple targets, Animatable for gesture-driven interruptible animation, and frame-clock-aware transitions.  ### The problem it solves
- View animators mixed imperative lifetime
- gestures need velocity/cancel
- shared/adaptive transitions need layout awareness

### Why it was designed this way
- MonotonicFrameClock aligns vsync
- composition coroutines cancel with UI
- library APIs evolve

### 🏗️ How it works internally
- animate*AsState: target value
- Animatable: velocity/snap/animate/cancel
- updateTransition: state machine
- AnimatedVisibility/Content/Crossfade: content transitions
- LookaheadScope: future layout
- SharedTransitionLayout: verified stable modern shared elements
- spring/tween/keyframes: physics/time/timeline

| Mechanic | Why it matters |
|------|
| animate*AsState |  target value |
| Animatable |  velocity/snap/animate/cancel |
| updateTransition |  state machine |
| AnimatedVisibility/Content/Crossfade |  content transitions |
| LookaheadScope |  future layout |
| SharedTransitionLayout |  verified stable modern shared elements |
| spring/tween/keyframes |  physics/time/timeline |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- Animatable for drag
- infinite transitions waste in lists
- shared transitions need matching keys

### 🧠 Misconceptions
- 🧠 spring not always best
- 🧠 animation jank is often layout/draw/image/text

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Gestures & input  ### In one line Prefer high-level clickable/draggable/scrollable/transformable; use pointerInput for custom suspending detectors plus semantics.  ### The problem it solves
- raw touch is hard
- custom gestures need accessibility
- View detectors mismatch modifier lifecycle

### Why it was designed this way
- pointer coroutines suspend safely
- user-control force makes accessibility input correctness
- fragmentation spans touch/mouse/keyboard/stylus/TV/Wear/XR

### 🏗️ How it works internally
- pointerInput: keyed coroutine
- awaitPointerEventScope: low-level events
- draggable/scrollable/transformable: semantics-aware
- NestedScrollConnection: pre/post scroll/fling
- velocity/slop: disambiguation
- semantics actions: accessible custom gestures

| Mechanic | Why it matters |
|------|
| pointerInput |  keyed coroutine |
| awaitPointerEventScope |  low-level events |
| draggable/scrollable/transformable |  semantics-aware |
| NestedScrollConnection |  pre/post scroll/fling |
| velocity/slop |  disambiguation |
| semantics actions |  accessible custom gestures |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- pointerInput(Unit) stale captures
- early consume breaks parents
- custom gestures without semantics fail

### 🧠 Misconceptions
- 🧠 lower-level not automatically better
- 🧠 touch and accessibility are connected

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Theming & Material 3  ### In one line MaterialTheme provides color/typography/shape; Material 3 is stable; Material 3 Expressive is fast-moving/experimental in 2026, so wrap and verify.  ### The problem it solves
- apps need tokens across dark/dynamic/form factors
- View styles were inheritance-heavy
- design systems need product tokens

### Why it was designed this way
- AndroidX Material evolves across fragmentation
- dynamic color/contrast serve users
- stable tokens avoid recompute

### 🏗️ How it works internally
- MaterialTheme: CompositionLocals
- dynamic color: API31+ Material You
- dark theme: semantic roles
- custom design system: app locals/wrappers
- M3 Expressive: verified fast-moving/experimental status

| Mechanic | Why it matters |
|------|
| MaterialTheme |  CompositionLocals |
| dynamic color |  API31+ Material You |
| dark theme |  semantic roles |
| custom design system |  app locals/wrappers |
| M3 Expressive |  verified fast-moving/experimental status |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- Expressive may need opt-in
- dynamic color needs brand decision
- bespoke themes still need accessibility

### 🧠 Misconceptions
- 🧠 MaterialTheme does not block custom design
- 🧠 dynamic color needs fallback

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Edge-to-edge (MANDATORY at targetSdk 36)  ### In one line At targetSdk 36, edge-to-edge is mandatory: call enableEdgeToEdge, use typed WindowInsets, and consume once.  ### The problem it solves
- gesture nav/cutouts/taskbars/foldables break opaque bars
- users expect full display
- targetSdk36 makes migration unavoidable

### Why it was designed this way
- fragmentation drives typed insets
- system gestures must remain usable
- Compose modifiers beat global listeners

### 🏗️ How it works internally
- enableEdgeToEdge(): transparent bars/contrast
- WindowInsets types: systemBars/safeDrawing/safeContent/ime/displayCutout
- windowInsetsPadding: local padding
- consumeWindowInsets: double-padding fix
- imeNestedScroll: IME animation
- SystemBarStyle/scrims: contrast

| Mechanic | Why it matters |
|------|
| enableEdgeToEdge() |  transparent bars/contrast |
| WindowInsets types |  systemBars/safeDrawing/safeContent/ime/displayCutout |
| windowInsetsPadding |  local padding |
| consumeWindowInsets |  double-padding fix |
| imeNestedScroll |  IME animation |
| SystemBarStyle/scrims |  contrast |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- double padding common
- nav height variable
- test IME/cutout/tablet
- contrast differs

### 🧠 Misconceptions
- 🧠 edge-to-edge does not mean ignore bars
- 🧠 one padding rarely solves all

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Predictive back (MANDATORY at targetSdk 36)  ### In one line Predictive back is a progress-driven navigation contract; legacy onBackPressed assumptions fail at targetSdk36.  ### The problem it solves
- Back is now preview/commit/cancel gesture
- imperative interceptors break prediction
- `onBackPressed()` is **not called** for the back gesture at targetSdk 36; old callbacks fail silently

### Why it was designed this way
- gesture fragmentation needs consistency
- frame deadline needs progress animation
- navigation/process state explicit

### 🏗️ How it works internally
- BackHandler: simple Compose callback
- PredictiveBackHandler: progress/cancel flow
- Navigation integration: prefer library stack
- deferred progress reads: smooth layer/layout animation

| Mechanic | Why it matters |
|------|
| BackHandler |  simple Compose callback |
| PredictiveBackHandler |  progress/cancel flow |
| Navigation integration |  prefer library stack |
| deferred progress reads |  smooth layer/layout animation |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- do not globally consume
- handle cancellation
- commit destructive work after completion

### 🧠 Misconceptions
- 🧠 predictive back is navigation correctness
- 🧠 BackHandler priority can starve parents

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Adaptive & large screens  ### In one line Adaptive UI reacts to WindowSizeClass, posture, input, and multi-window; API36+ ignores orientation/resizability locks at sw>=600dp.  ### The problem it solves
- phone-only layouts waste tablets/foldables
- orientation locks no longer strategy
- keyboard/mouse/stylus/drag-drop matter

### Why it was designed this way
- fragmentation main driver
- posture is runtime state
- user/data boundary matters for drag/drop

### 🏗️ How it works internally
- WindowSizeClass: branch by space
- material3.adaptive: verified NavigableListDetailPaneScaffold, SupportingPaneScaffold, NavigableSupportingPaneScaffold, ListDetailPaneScaffold
- WindowLayoutInfo/FoldingFeature: hinge/posture
- multi-window: continuous resize
- TV/Wear/XR: see 22-kmp-and-beyond.md

| Mechanic | Why it matters |
|------|
| WindowSizeClass |  branch by space |
| material3.adaptive |  verified NavigableListDetailPaneScaffold, SupportingPaneScaffold, NavigableSupportingPaneScaffold, ListDetailPaneScaffold |
| WindowLayoutInfo/FoldingFeature |  hinge/posture |
| multi-window |  continuous resize |
| TV/Wear/XR |  see 22-kmp-and-beyond.md |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- do not branch on isTablet
- scaffolds need restoration
- hinge not always occluding

### 🧠 Misconceptions
- 🧠 responsive is runtime panes not folders
- 🧠 large screens are platform correctness

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Accessibility  ### In one line Compose accessibility is semantics: contentDescription, Role, state, merge/clear, 48dp targets, TalkBack testing, not just testTag.  ### The problem it solves
- custom UI can draw inaccessible controls
- testTag tests can pass while TalkBack fails
- focus/touch/merge correctness matters

### Why it was designed this way
- user-control force makes accessibility mandatory
- fragmentation includes TalkBack/switch/keyboard/TV/font scale

### 🏗️ How it works internally
- semantics{}: tree metadata
- contentDescription: names visual content
- mergeDescendants/clearAndSet: group/noise control
- Role/stateDescription: control meaning
- minimumInteractiveComponentSize: 48dp
- testTag: test lookup only

| Mechanic | Why it matters |
|------|
| semantics{} |  tree metadata |
| contentDescription |  names visual content |
| mergeDescendants/clearAndSet |  group/noise control |
| Role/stateDescription |  control meaning |
| minimumInteractiveComponentSize |  48dp |
| testTag |  test lookup only |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- duplicate descriptions noisy
- Canvas needs summaries
- large font breaks layouts
- merge can hide actions

### 🧠 Misconceptions
- 🧠 Text alone is not enough
- 🧠 testTag is not accessibility

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Text  ### In one line Use Material Text and state-based TextFieldState for new input; BasicText/BasicTextField are low-level escapes.  ### The problem it solves
- text involves shaping/bidi/selection/IME/fonts/emoji
- value/onValueChange can break async selection/composition
- rich text needs spans

### Why it was designed this way
- frame deadline drives measurement cache
- fragmentation includes IMEs/locales/fonts
- process lifecycle affects input state

### 🏗️ How it works internally
- Text/BasicText: styled vs low-level
- AnnotatedString: spans/annotations
- TextFieldState: verified recommended state API
- InputTransformation/OutputTransformation: robust filtering/formatting
- TextMeasurer: custom layout cache
- autoSize/emoji/fonts: verify release notes

| Mechanic | Why it matters |
|------|
| Text/BasicText |  styled vs low-level |
| AnnotatedString |  spans/annotations |
| TextFieldState |  verified recommended state API |
| InputTransformation/OutputTransformation |  robust filtering/formatting |
| TextMeasurer |  custom layout cache |
| autoSize/emoji/fonts |  verify release notes |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- do not reduce rich input to String
- font/emoji loading reflows
- test autofill/RTL/large text

### 🧠 Misconceptions
- 🧠 text input is not just String
- 🧠 BasicTextField is not default for normal forms

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Compose in a real app  ### In one line Production Compose means Navigation 3, previews, PreviewParameter, multipreview, screenshot tests, process death, profiles, and interop.  ### The problem it solves
- demos skip navigation/testing/profiling/restoration
- teams need fixtures
- integration reveals lifecycle bugs

### Why it was designed this way
- process lifecycle connects to Navigation 3 and chapter 07
- frame deadline connects to chapter 12
- fragmentation requires many previews/tests

### 🏗️ How it works internally
- Navigation3: typed Compose-friendly state
- Preview: design feedback
- PreviewParameter: UI fixtures
- multipreview: size/theme matrix
- screenshot testing: visual regressions, see 17-testing
- stateless UI: state down events up

| Mechanic | Why it matters |
|------|
| Navigation3 |  typed Compose-friendly state |
| Preview |  design feedback |
| PreviewParameter |  UI fixtures |
| multipreview |  size/theme matrix |
| screenshot testing |  visual regressions, see 17-testing |
| stateless UI |  state down events up |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- previews are not tests
- screenshots need deterministic fonts/colors
- nav state must be saveable

### 🧠 Misconceptions
- 🧠 Compose does not remove ViewModel/repository
- 🧠 previews do not replace QA

### ✅❌ Pros & cons
| ✅ Pro | ❌ Cost |
|------|
| Precise and observable | Requires runtime literacy |
| Scales when modeled well | Bad keys/state placement hurt |
| Library evolves quickly | Release notes matter |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|------|
| Use for the named problem and measured symptoms | Avoid as cargo cult |
| Use when lifetime and owner are explicit | Avoid when state ownership is hidden |
| Use with release validation | Avoid debug-only conclusions |

### 🔍 How to observe it
- Android Studio Layout Inspector
- Compose compiler reports and metrics
- Perfetto or Macrobenchmark
- LeakCanary/TalkBack when lifecycle or accessibility is involved

### 📚 References
- <https://developer.android.com/develop/ui/compose>
- <https://developer.android.com/develop/ui/compose/state>
- <https://developer.android.com/develop/ui/compose/side-effects>
- <https://developer.android.com/develop/ui/compose/performance>
- <https://developer.android.com/develop/ui/compose/performance/stability/strongskipping>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3>
- <https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive>

---

## Common performance bugs

### In one line
Use symptom → cause → fix, then verify with tools.

| Symptom | Cause | Fix |
|---------|
| whole screen recomposes on typing | state read too high | read lower / derive |
| rows lose state | missing key | stable item id |
| effect restarts | unstable key | semantic key or rememberUpdatedState |
| infinite recomposition | backwards write | move write to event/effect |
| scroll jank | work in composition | precompute/cache |
| draw jank | allocations in draw | drawWithCache/TextMeasurer |
| nested scroll crash | unbounded constraints | one Lazy or fixed bounds |
| heterogeneous feed churn | missing contentType | provide contentType |

| Area | Default | Advanced caveat | Sibling |
|------------|
| Performance | release + R8 + Baseline Profiles | debug lies | 14-performance-and-memory.md |
| Data lists | Paging + Lazy keys | contentType for mixed feeds | 11-data-and-persistence.md |
| Navigation | Navigation 3 + predictive back | process death | 07-lifecycle-viewmodel-navigation.md |
| Testing | semantics + screenshots | previews not tests | 17-testing.md |
| Beyond | TV/Wear/XR brief | form-factor libraries | 22-kmp-and-beyond.md |

**Previous:** [04 · Jetpack Compose Internals & State ←](04-compose-internals-and-state.md)


## 🔬 Worked diagnoses

### Recomposition debugging session: unstable parameter found and fixed

**Symptom:** A chat message list rerenders every row on every keystroke in the reply input field, even rows far from the visible area. Layout Inspector shows 200+ recompositions/second on `MessageRow`.

**Step 1 — compiler metrics report excerpt.**  
Run `./gradlew :app:compileDebugKotlin -Pcompose.metrics.enabled=true`.  
Generated file `build/compose_metrics/app_debug-composables.txt`:

```
restartable skippable scheme("[androidx.compose.ui.UiComposable]") fun MessageRow(
  stable message: Message
  unstable thread: ChatThread       ← FLAGGED
  stable modifier: Modifier? = @static Companion
)
```

`ChatThread` is inferred as **unstable** because it contains `val participants: List<User>` — a Kotlin mutable-backed `List` interface — even though `User` is a stable data class.

**Step 2 — root cause.**  
Every keystroke in the reply field rewrites `replyState`, which invalidates the parent `ChatScreen`. `ChatScreen` passes the same `chatThread` instance down, but because `ChatThread` is unstable, `$composer.changed(thread)` always returns `true` → `MessageRow` never skips.

**Step 3 — fix.**  
Replace `List<User>` with `ImmutableList<User>` (kotlinx-collections-immutable):

```kotlin
// before
data class ChatThread(val id: String, val participants: List<User>)

// after
data class ChatThread(val id: String, val participants: ImmutableList<User>)
```

**Step 4 — re-measure.**  
Re-run compiler metrics:

```
restartable skippable scheme("[androidx.compose.ui.UiComposable]") fun MessageRow(
  stable message: Message
  stable thread: ChatThread         ← now stable
  stable modifier: Modifier? = @static Companion
)
```

Layout Inspector shows 0 recompositions on `MessageRow` during keystroke. Macrobenchmark `FrameTimingMetric` drops p99 from 28 ms to 6 ms on a Pixel 6.

---

### `LazyColumn` missing-key bug: broken scroll animation, then fixed

**Broken version:** a contact list that can be sorted by name or by last-active time.

```kotlin
// ❌ no key — identity is index-based
LazyColumn {
    items(contacts) { contact ->
        var expanded by remember { mutableStateOf(false) }
        ContactRow(contact, expanded, onToggle = { expanded = !expanded })
    }
}
```

**Observable consequence:**  
User expands contact at index 2 (Alice). User switches sort order. Contacts reorder: Alice moves to index 7, Bob moves to index 2.

- The `remember { mutableStateOf(false) }` at slot position 2 is now read by Bob's row.
- **Bob's row appears expanded** (it inherited Alice's `expanded = true` state).
- **Alice's row appears collapsed** (she gets Bob's `expanded = false`).
- The expand/collapse animation animates the wrong row.

**Fixed version:**

```kotlin
// ✅ stable unique key — identity follows the domain object
LazyColumn {
    items(contacts, key = { it.id }) { contact ->
        var expanded by remember { mutableStateOf(false) }
        ContactRow(contact, expanded, onToggle = { expanded = !expanded })
    }
}
```

With `key = { it.id }`, the `SlotTable` moves Alice's remembered slot with her domain identity. Alice stays expanded; Bob stays collapsed. The item-animator also uses the keys to drive `animateItemPlacement()` correctly — without keys the animator cannot distinguish a moved item from a removed+inserted item, producing a flash instead of a slide.

---

### Deferred-read refactor: `Modifier.offset { }` and `graphicsLayer { }`

**Scenario:** a parallax header whose vertical offset tracks scroll position.

**Before — read in composition:**

```kotlin
// ❌ reads scrollState.value during composition
val scrollOffset = scrollState.value
Box(
    Modifier
        .offset(y = (-scrollOffset * 0.5f).dp)
        .graphicsLayer { alpha = 1f - scrollOffset / maxScroll }
) { HeaderContent() }
```

Every pixel of scroll invalidates `HeaderContent`'s `RecomposeScope` → composition runs → layout runs → draw runs. 60 fps scroll = 60 recompositions/second on the whole header subtree.

**After — deferred reads into layout and draw lambdas:**

```kotlin
// ✅ reads happen in layout phase (offset lambda) and draw phase (graphicsLayer lambda)
Box(
    Modifier
        .offset { IntOffset(x = 0, y = (-scrollState.value * 0.5f).toInt()) }
        .graphicsLayer { alpha = 1f - scrollState.value / maxScroll.toFloat() }
) { HeaderContent() }
```

`Modifier.offset { ... }` — the lambda overload — runs during the **layout** (placement) phase. Compose registers `scrollState` as a dependency of the placement pass only. Scroll changes → placement re-runs → composition is **skipped**.  
`graphicsLayer { ... }` — the lambda overload — runs during the **draw** (RenderNode properties) phase. Alpha changes without rerunning layout or composition.

| Version | Phases triggered per scroll event |
|---|---|
| Before (read in composition) | Composition + Layout + Draw |
| After (offset lambda) | Layout placement only |
| After (graphicsLayer lambda) | Draw / layer properties only |

**Caveat:** if `HeaderContent` also reads `scrollState.value` directly inside its own composable body, the optimisation is negated because that read still invalidates composition. Ensure fast-changing state is read only at the latest phase that actually needs it.

---

### Edge-to-edge migration: one screen, with the `consumeWindowInsets` double-padding bug

**Screen: `ProfileScreen` inside a `Scaffold` with a bottom bar.**

**Step 1 — call `enableEdgeToEdge()` in `Activity.onCreate()`:**

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    enableEdgeToEdge()   // sets transparent system bars, picks contrast policy
    super.onCreate(savedInstanceState)
    setContent { AppTheme { NavHost(...) } }
}
```

**Step 2 — `Scaffold` handles top and bottom system bars:**

```kotlin
Scaffold(
    bottomBar = { BottomNavigationBar() }
) { innerPadding ->
    // innerPadding encodes the space Scaffold has already consumed for
    // the status bar (top) and navigation bar (bottom via bottomBar height).
    ProfileContent(
        modifier = Modifier.padding(innerPadding)
    )
}
```

**Step 3 — the double-padding bug.**

Inside `ProfileContent`, a developer adds:

```kotlin
// ❌ BUG: Scaffold's innerPadding already consumed navigationBarsPadding.
// This re-applies it, adding a second gap at the bottom.
Column(Modifier.navigationBarsPadding()) { ... }
```

Symptom: on gesture-nav devices, the content has a double bottom gap — one from `Scaffold`'s inset consumption and one from the explicit modifier.

**Fix — consume once, at the correct layer:**

```kotlin
// ✅ Scaffold consumes system bar insets via innerPadding.
// Children use consumeWindowInsets to signal they are already handled.
Scaffold(...) { innerPadding ->
    ProfileContent(
        modifier = Modifier
            .padding(innerPadding)
            .consumeWindowInsets(innerPadding)  // prevents descendants re-applying same insets
    )
}
```

`consumeWindowInsets(padding)` marks the padding values as consumed for the subtree, so any child that calls `windowInsetsPadding(WindowInsets.navigationBars)` sees zero remaining insets and adds no extra gap.

**Test matrix:** gesture navigation (no nav bar height), 3-button nav (tall nav bar), hardware keyboard (IME inset), display cutout (extra top inset).

---

### Predictive back: progress-driven animation, and why `onBackPressed()` fails silently at targetSdk 36

**Context:** at `targetSdk` 36 and above, `onBackPressed()` is **not called** for the back gesture on any device running Android 16+. Legacy `OnBackPressedCallback` objects registered via the pre-AndroidX API also fail silently — they receive no callback. The only contracts that work are `BackHandler` and `PredictiveBackHandler` via the AndroidX Activity APIs.

**Implementation — progress-driven scale-and-fade animation:**

```kotlin
@Composable
fun ProfileDetailScreen(onNavigateBack: () -> Unit) {
    var backProgress by remember { mutableFloatStateOf(0f) }
    val scale by animateFloatAsState(
        targetValue = 1f - (backProgress * 0.08f),  // shrink 8% at full progress
        animationSpec = spring(stiffness = Spring.StiffnessMediumLow)
    )
    val alpha by animateFloatAsState(
        targetValue = 1f - (backProgress * 0.4f)    // fade 40% at full progress
    )

    PredictiveBackHandler(enabled = true) { progressFlow ->
        // progressFlow emits BackEventCompat(progress, swipeEdge, touchX, touchY)
        try {
            progressFlow.collect { event ->
                backProgress = event.progress   // 0f…1f as gesture progresses
            }
            // flow completes normally → user committed the gesture
            onNavigateBack()
        } catch (e: CancellationException) {
            // user cancelled (lifted finger before threshold)
            backProgress = 0f   // animate back to full size
        }
    }

    Box(
        Modifier
            .graphicsLayer {             // deferred read: runs in draw phase only
                scaleX = scale
                scaleY = scale
                this.alpha = alpha
            }
    ) {
        DetailContent()
    }
}
```

**Key design points:**
- Progress reads are deferred into `graphicsLayer { }`, so animation runs without recomposition per frame.
- Destructive work (database delete, navigation pop) happens **only after the flow completes** (`onNavigateBack()` call), not at gesture start.
- Cancellation resets state; `animate*AsState` springs back smoothly because it tracks velocity.
- `BackHandler` (simpler) receives only the final commit event; use it when you need command-style back without animation.
- `onBackPressed()` is **not called** at targetSdk 36 — old callbacks fail silently; migrating to `PredictiveBackHandler` is required, not optional.

## 🏗️ Staff-level internals: precise definitions and end-to-end traces

### Precise definitions

| Term | Precise definition | Informal gloss | Common bug |
|---|---|---|---|
| **Jank** | A visible cadence disruption caused by missing one or more frame deadlines. | “Animation/scroll stutter.” | Blaming recomposition without checking RenderThread/GPU/GC. |
| **Frozen frame** | A very long frame where the UI appears stuck, often hundreds of milliseconds. | “One giant hitch.” | Treating it like ordinary small jank. |
| **ANR** | Platform watchdog condition where the app fails to respond to input/broadcast/service deadlines. | “System says app not responding.” | Confusing ANR with jank; janky apps can still respond. |
| **Blocking** | Occupying a thread until work completes. | “Thread cannot do other work.” | Blocking main with I/O or locks. |
| **Suspending** | Parking a coroutine continuation without blocking the underlying thread. | “Coroutine waits; thread may run other work.” | Calling blocking APIs inside suspend functions. |
| **AOT** | Ahead-of-time compilation before execution, often guided by profiles. | “Precompiled.” | Assuming all app code is AOT compiled. |
| **JIT** | Runtime compilation of hot code after observation. | “Compiled after warming up.” | Benchmarking first-run UI before profiles/JIT warmup. |
| **Interpreted** | Executing bytecode without native compilation. | “Slow path.” | Judging Compose startup from cold unprofiled debug. |
| **Backpressure** | A producer/consumer coordination problem where producers can outpace consumers and must buffer, drop, suspend, or conflate. | “Too much data too fast.” | Treating scroll/text events as unlimited work queues. |
| **Stable vs immutable** | Stable means Compose can safely detect changes for skipping; immutable means public state cannot change after construction. | “Skippable contract vs no mutation contract.” | Passing `List<T>` and assuming immutable. |
| **Retention vs leak vs churn** | Retention is reachability; leak is unintended accumulating retention; churn is excessive short-lived allocation. | “Kept vs leaked vs constantly recreated.” | Fixing churn with leak tools or leaks with allocation tweaks. |

### Trace: Lazy list scroll frame

1. Pointer input or nested scroll produces a scroll delta.
2. `LazyListState` updates scroll position in snapshot state.
3. If composition reads that scroll state high in the tree, broad recomposition can be scheduled; if placement reads it in layout, less work runs.
4. Lazy layout measure policy computes visible item intervals from constraints, scroll offset, item sizes, and pinned items.
5. For newly visible items, Lazy subcomposition invokes item lambdas with key and content type metadata.
6. Existing item compositions are matched by key; compatible shapes can benefit from content type grouping.
7. Measurement places visible items and records beyond-bounds/prefetch opportunities.
8. Draw records visible item commands; image/text/layer work may still dominate even if composition is cheap.
9. RenderThread/GPU execute display lists; missed deadlines show in Perfetto FrameTimeline.

### Trace: `enableEdgeToEdge` + insets

1. Activity calls `enableEdgeToEdge()` before or during setup, configuring system bar transparency and contrast policy through AndroidX Activity APIs.
2. Compose root draws behind bars because the window no longer reserves opaque system bar space.
3. Components read typed insets such as `WindowInsets.safeDrawing`, `systemBars`, `ime`, or `displayCutout`.
4. `windowInsetsPadding` converts currently unconsumed inset sides to padding during layout measurement.
5. `consumeWindowInsets` marks padding/inset values as handled for descendants.
6. If a child applies the same unconsumed insets again, the UI shows double padding; if no child applies needed insets, controls can land under bars/gestures.
7. IME appearance updates `WindowInsets.ime`; `imeNestedScroll` coordinates scroll with keyboard animation.

### Trace: predictive back progress

1. The system starts a back gesture and asks registered callbacks whether they are enabled.
2. Compose's back handler bridge exposes either simple `BackHandler` invocation or `PredictiveBackHandler` progress events.
3. Progress values should drive lightweight layer/layout state; expensive recomposition per progress tick can jank the gesture.
4. If the user cancels, UI must animate/state-reset without committing navigation or destructive work.
5. If the gesture completes, navigation state is popped or the app-level command runs.
6. Legacy `onBackPressed()` assumptions fail because predictive back is a progress contract, not only a final button event.

### Trace: state-based text input

1. `TextFieldState` owns text, selection, and composition/editing state.
2. IME edit commands update the state object through the text input pipeline.
3. `InputTransformation` can reject or modify incoming edits before they become committed state.
4. `OutputTransformation` changes presentation without corrupting the underlying text model.
5. Text layout uses style, density, font resolver, constraints, and cached measurement where possible.
6. Accessibility and autofill read semantics from the text field, not merely the visual text.

## 🧩 Design patterns in play

Compose UI and performance patterns map to recognisable design pattern vocabulary.

| Compose UI mechanic | Pattern | Honesty | How components are linked |
|---|---|---|---|
| Lazy layout subcomposition | Virtual List / Flyweight | ✅ | Only visible items are composed; key+contentType drive slot reuse, analogous to RecyclerView's holder pool but at the composition level. |
| `derivedStateOf` for scroll thresholds | Computed Property / Filter | ✅ | Absorbs high-frequency scroll ticks and emits only semantically meaningful changes to the composable. |
| `Modifier.offset { }` / `graphicsLayer { }` lambdas | Deferred Evaluation | ✅ | Phase-aware lambdas defer reads to layout or draw, preventing composition from being the invalidated phase for every pixel change. |
| `Animatable` with coroutines | State Machine + Command | 🟡 | Each animation target is a command; `snapTo`/`animateTo`/`stop` control the state machine; coroutine cancellation provides interruptibility. |
| `PredictiveBackHandler` progress flow | Observer (cold Flow) | ✅ | Progress events are emitted by the system gesture; the composable observes and drives animation state; cancellation resets the observer. |
| `enableEdgeToEdge` + `consumeWindowInsets` | Decorator chain with consumption | 🟡 | Each layer applies and then "consumes" its inset, preventing downstream layers from double-applying the same padding. |
| `WindowSizeClass` branch | Strategy | ✅ | UI selects a layout strategy (single pane, list-detail, supporting pane) based on the current window class without hard-coding device names. |
| Baseline Profile + Macrobenchmark | Profiling-Guided Optimisation | ✅ | Hot paths are identified by representative user flows and pre-compiled; measurement precedes optimisation. |
| `DrawWithCache` / `TextMeasurer` | Flyweight + Cache | ✅ | Expensive objects (Path, Brush, text layout) are created once and retained in the modifier node's cache, reused across frames. |
| `NavigableListDetailPaneScaffold` | Composite + Strategy | 🟡 | Scaffold composes navigation, pane visibility, and size-class-driven layout decisions; pane content is supplied by callers. |

## 🎤 Senior-level questions

1. **Why must Compose performance be judged in a release build with R8 and Baseline Profiles?**  
   Compose uses many small runtime and app methods, so cold interpreted/JIT paths can dominate debug startup and first interaction. R8 changes inlining, class layout, dead-code removal, and allocation patterns, while Baseline Profiles guide ART to precompile hot paths. A debug build also carries tooling and assertion overhead that changes recomposition and tracing cost. The senior answer is to benchmark the artifact shape users run, not the one developers inspect.

2. **Production bug: a LazyColumn loses checkbox state after paging refresh. Diagnose it.**  
   The likely cause is unstable or missing item keys, so remembered row state is tied to index rather than domain identity. During refresh, placeholders, inserts, or reorders shift positions and the SlotTable reuses slots for different items. Check `items(..., key = ...)` or Paging's `itemKey { it.id }`, and ensure keys are stable and unique even across placeholders. Also consider hoisting selection state out of rows if it is business state.

3. **Why does `contentType` matter for a heterogeneous feed?**  
   Lazy layouts can make better reuse/subcomposition decisions when they know which items have compatible structure. A hero card, ad, message row, and loading row have different measurement and composition shapes; treating them all the same can increase churn. `contentType` is not a MIME type; it is a reuse compatibility hint. It is most valuable when a feed mixes several recurring row templates.

4. **Production bug: scrolling is janky but recomposition counts look low. What next?**  
   Low recomposition does not rule out layout, draw, RenderThread, GPU, text measurement, image decode, or GC. Record a Perfetto trace with FrameTimeline and inspect whether missed frames are app-main, RenderThread, or GPU-bound. Use allocation profiler for draw/composition churn and check images/text/layers. If the jank appears only in debug, rerun a release/profileable Macrobenchmark before changing code.

5. **Why can `graphicsLayer` both improve and harm performance?**  
   It can isolate content into a layer so alpha/scale/translation/clip changes update layer properties instead of re-running composition or re-recording all drawing. But layers can allocate offscreen buffers, increase memory pressure, add overdraw, and cost GPU bandwidth. It helps when a retained layer avoids expensive repeated work; it hurts when applied broadly without measurable benefit. Always verify with frame timing and memory/overdraw observations.

6. **How do Baseline Profiles differ from startup profiles?**  
   Baseline Profiles tell ART which methods/classes are hot enough to compile ahead of time or prioritize, improving startup and early interactions. Startup profiles are more specifically about startup-critical code layout and DEX locality. Both are generated from representative flows and consumed by build/runtime tooling, but they optimize different parts of the loading/compilation path. They complement R8 rather than replacing it.

7. **Why is `Animatable` better for gesture-driven animation than `animate*AsState`?**  
   `animate*AsState` follows target values declaratively and is excellent for simple state changes. Gesture-driven motion needs imperative interruption, velocity continuity, `snapTo`, bounds, cancellation, and sometimes decay/fling; `Animatable` owns that animated value and velocity state. It runs in coroutines on the frame clock, so it composes with structured cancellation. The caveat is that you must own coroutine lifetime and avoid fighting user input with competing animations.

8. **Production bug: a chat input gets double bottom padding when the IME appears. Diagnose it.**  
   Some parent, often `Scaffold`, already applied IME or safe drawing insets, and a child applied the same unconsumed insets again. Inspect the modifier chain for `windowInsetsPadding`, `navigationBarsPadding`, `imePadding`, and missing `consumeWindowInsets`. The fix is to decide which layer owns each inset and consume it after applying padding. Test gesture nav, 3-button nav, and hardware keyboard because inset values differ.

9. **Why is predictive back a navigation contract rather than just an animation API?**  
   The system needs to know what destination will be revealed and whether the app can handle or cancel the gesture. `PredictiveBackHandler` exposes progress, completion, and cancellation semantics, while `BackHandler` is a simpler command-like callback. If an app consumes back globally or performs destructive work at gesture start, it breaks system prediction and user expectations. Navigation state must be explicit and restorable so the preview and commit are correct.

10. **What does “orientation locks ignored at `sw >= 600dp` on API 36+” mean for Compose design?**  
    It means a phone-only portrait layout assumption is no longer reliable on large-screen devices targeting modern Android. Compose UI should branch on window size class, constraints, and posture rather than device name or requested orientation. Adaptive scaffolds such as `NavigableListDetailPaneScaffold` and `SupportingPaneScaffold` encode common pane patterns. The caveat is that adaptive UI also needs navigation and saved-state design across pane changes.

11. **Why is `testTag` insufficient for accessibility and often insufficient for tests?**  
    `testTag` is a testing metadata hook; accessibility services do not treat it as a role, label, state, or action. A custom control needs semantics such as `contentDescription`, `Role`, `stateDescription`, and custom actions so TalkBack and switch access can operate it. Tests should prefer user-observable semantics when possible because they validate the same contract assistive tech sees. Use `testTag` for disambiguation, not as a substitute for meaning.

12. **Why is `TextFieldState` the preferred modern text input model?**  
    Text input is not just a `String`; it includes selection, IME composing regions, edit commands, transformations, undo-like editing state, accessibility, and autofill semantics. `TextFieldState` keeps that state in a dedicated object and avoids async `value/onValueChange` races where the IME sends edits faster than app state is reflected. Input and output transformations separate model validation from presentation. The caveat is that migration requires rethinking validation and persistence boundaries rather than simply renaming parameters.

## ✅ Best practices checklist

- [ ] ☑️ **Hard rule:** Judge Compose performance only in release/profileable builds with R8 and Baseline Profiles enabled.
- [ ] ☑️ **Hard rule:** Use Layout Inspector and Compose compiler reports before optimizing recomposition; do not optimize from visual intuition.
- [ ] ☑️ **Hard rule:** Provide stable Lazy item keys for any list that can insert, remove, reorder, page, or restore item state.
- [ ] ☑️ **Hard rule:** Provide `contentType` for heterogeneous Lazy feeds so incompatible item shapes are not reused blindly.
- [ ] ☑️ **Hard rule:** Do not use non-lazy `Column` / `Row` for long or unbounded collections; use Lazy layouts or paging.
- [ ] ☑️ **Hard rule:** Avoid same-axis nested scroll containers with unbounded constraints; redesign into one Lazy surface or bound the child.
- [ ] ☑️ **Hard rule:** Move expensive filtering, sorting, formatting, image work, and allocation-heavy mapping out of composition or cache it with correct keys.
- [ ] ☑️ **Hard rule:** Do not allocate `Path`, `Brush`, text layouts, or other heavy objects inside per-frame draw lambdas; use `drawWithCache` or `TextMeasurer`.
- [ ] ☑️ **Hard rule:** Enable edge-to-edge with `enableEdgeToEdge()` for targetSdk 36+ and consume each `WindowInsets` path exactly once.
- [ ] ☑️ **Hard rule:** Migrate legacy back handling to `BackHandler` / `PredictiveBackHandler` and commit destructive work only after back gesture completion.
- [ ] ☑️ **Hard rule:** Test adaptive UI at compact, medium, expanded, foldable, and multi-window sizes; do not branch on “tablet” device names.
- [ ] ☑️ **Hard rule:** Add semantics, role, state, and 48dp touch targets for custom interactive UI; `testTag` is not accessibility.
- [ ] ☑️ **Judgement call:** Use `graphicsLayer` for measured transform/alpha wins, not as a universal animation performance switch.
- [ ] ☑️ **Judgement call:** Use `Animatable` for gesture-driven or interruptible animations; use `animate*AsState` for simple target-value transitions.
- [ ] ☑️ **Judgement call:** Wrap fast-moving Material 3 Expressive or adaptive APIs behind app components before exposing them across the codebase.
- [ ] ☑️ **Judgement call:** Prefer state-based `TextFieldState` for new text input; drop to `BasicTextField` only for fully custom editing surfaces.
- [ ] ☑️ **Judgement call:** Add previews and screenshot tests for meaningful UI states, but verify lifecycle, process death, and performance on devices.
- [ ] ☑️ **Judgement call:** Link authentication-only UI patterns such as biometric prompts or Credential Manager flows to `23-authentication-and-identity.md` rather than hiding auth policy in Compose widgets.

**Next:** [06 · App Components, Manifest & Resources →](06-app-components-manifest-resources.md)
