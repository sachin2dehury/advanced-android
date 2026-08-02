# 04 · Jetpack Compose Internals & State

> Compose is not prettier XML: it is a compiler-assisted, snapshot-observed, SlotTable-backed runtime for restartable UI.

**In this chapter:** [Problem Compose solves](#the-problem-compose-solves) · [Compiler plugin](#the-compose-compiler-plugin) · [SlotTable](#the-slottable) · [Recomposer](#composition-recomposition-recomposer) · [Snapshots](#snapshot-system) · [State APIs](#state-apis) · [Side effects](#side-effects) · [CompositionLocal](#compositionlocal) · [Stability](#stability--skipping) · [Three phases](#the-three-phases) · [Modifiers](#modifiers) · [Interop](#interop)

---

| View failure | Compose answer | Five-force reason |
|---------|
| imperative mutation + findViewById | state projection + compiler calls | frame deadline |
| two sources of truth | state is source; nodes project it | process lifecycle |
| huge View inheritance | composables + modifier nodes | memory pressure |
| XML inflation cost | Kotlin lowering + applier | frame deadline |
| RecyclerView.Adapter boilerplate | Lazy layouts with keys/contentType | memory pressure |
| custom View difficulty | layout/draw/semantics modifiers | fragmentation |
| no cross-platform story | Kotlin/AndroidX runtime | fragmentation |

## The problem Compose solves  ### In one line Compose replaces imperative retained widgets with restartable `UI = f(state)` rendering.  ### The problem it solves
- Historical Views required mutation, findViewById, XML inflation, adapters, custom onMeasure/onDraw, and manual sync
- widget state and model state drift after recycling or process death
- View carries hundreds of fields even for simple nodes
- RecyclerView.Adapter boilerplate solved reuse but not declarative ownership
- custom View accessibility/RTL/state saving was easy to get wrong

### Why it was designed this way
- frame deadline demands skipping not manual diffs
- process lifecycle demands reconstructible UI
- memory pressure rewards compact nodes/slots
- fragmentation requires AndroidX library evolution

### 🏗️ How it works internally
- Applier: emits LayoutNode/modifier changes
- Snapshot observation: state reads map to restart scopes
- Skipping: unchanged groups call skipToGroupEnd
- Lazy subcomposition: visible items compose by key/contentType

| Mechanic | Why it matters |
|------|
| Applier |  emits LayoutNode/modifier changes |
| Snapshot observation |  state reads map to restart scopes |
| Skipping |  unchanged groups call skipToGroupEnd |
| Lazy subcomposition |  visible items compose by key/contentType |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- Compose does not remove main thread constraints
- declarative code can still do expensive work
- View assumptions in Compose cause stale state/leaks

### 🧠 Misconceptions
- 🧠 Compose is not one View per composable
- 🧠 declarative does not mean lifecycle-free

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

## The Compose compiler plugin  ### In one line `@Composable` is compiler lowering: hidden `Composer`, `$changed` masks, restart groups, and default masks, like `suspend` adds Continuation.  ### The problem it solves
- ordinary functions cannot remember, skip, or restart subtrees
- reflection would be too slow
- without compiler keys every remember would be manual
- since Kotlin 2.0 the compiler ships with Kotlin, no separate composeCompiler version

### Why it was designed this way
- frame deadline requires generated comparisons
- Kotlin compiler owns call lowering
- BOM controls runtime artifacts

### 🏗️ How it works internally
- Composer: hidden cursor
- changed masks: bit fields for equality/defaults
- startRestartGroup/endRestartGroup: restart boundaries
- skipToGroupEnd: cheap skip
- positional memoization: call position identity

| Mechanic | Why it matters |
|------|
| Composer |  hidden cursor |
| changed masks |  bit fields for equality/defaults |
| startRestartGroup/endRestartGroup |  restart boundaries |
| skipToGroupEnd |  cheap skip |
| positional memoization |  call position identity |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- private generated code changes
- non-composable callers lack Composer
- annotations like NonRestartable/ReadOnly are advanced

### 🧠 Misconceptions
- 🧠 composable is synchronous not coroutine
- 🧠 runtime edits groups, not simple React-style tree diff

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

## The SlotTable  ### In one line The SlotTable is a gap-buffer memory tape of groups, slots, and anchors; `remember` is slot read/write.  ### The problem it solves
- re-executed functions need persistent remembered values
- heap object per call would allocate too much
- loops/conditionals need identity
- inserting at list front shifts positions

### Why it was designed this way
- sequential composition favors gap buffers
- O(1) amortised insert at cursor
- anchors survive movement
- memory pressure favors arrays

### 🏗️ How it works internally
- Group: key,parent,size,flags,slot range
- Slot: remembered state/effect/node handles
- Anchor: stable group reference
- Gap buffer: cheap cursor edits
- key(): item identity in loops

| Mechanic | Why it matters |
|------|
| Group |  key,parent,size,flags,slot range |
| Slot |  remembered state/effect/node handles |
| Anchor |  stable group reference |
| Gap buffer |  cheap cursor edits |
| key() |  item identity in loops |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- missing key moves state
- remember is not persistence
- changing group order unpredictably is dangerous

### 🧠 Misconceptions
- 🧠 remember is in composition not function instance
- 🧠 list bugs often mean bad positional identity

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

## Snapshot system  ### In one line Snapshots are MVCC: mutableState keeps linked StateRecords tagged by snapshot ids, then apply/merge/conflict advances global state.  ### The problem it solves
- UI needs coherent reads while other threads write
- locking every read would jank
- thread mutation must stay consistent
- derived values should invalidate conditionally

### Why it was designed this way
- MVCC gives isolated mutable snapshots
- global advance notifies observers
- consistency is not persistence
- thread safety comes from snapshot records/apply

### 🏗️ How it works internally
- StateRecord: versioned value list
- takeMutableSnapshot/withMutableSnapshot: isolated writes
- apply/conflict/merge: commit protocol
- derivedStateOf: dependency tracking plus conditional invalidation
- snapshotFlow: snapshot reads to Flow

| Mechanic | Why it matters |
|------|
| StateRecord |  versioned value list |
| takeMutableSnapshot/withMutableSnapshot |  isolated writes |
| apply/conflict/merge |  commit protocol |
| derivedStateOf |  dependency tracking plus conditional invalidation |
| snapshotFlow |  snapshot reads to Flow |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- normal mutable collections are not observable
- derivedStateOf has cost
- snapshotFlow is not an event bus

### 🧠 Misconceptions
- 🧠 Compose state may be written off main
- 🧠 derivedStateOf is not Flow map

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

## State APIs  ### In one line State APIs encode lifetime: remember, mutableStateOf, snapshot lists/maps, rememberSaveable/Saver, produceState, rememberUpdatedState, hoisting, State vs MutableState.  ### The problem it solves
- UI state can be ephemeral, saveable, screen-owned, or durable
- wrapping mutable List and calling add does nothing
- effects need latest lambdas without restart
- Bundle limits cause TransactionTooLargeException

### Why it was designed this way
- process death separates remember/saveable/ViewModel/storage
- fine-grained containers reduce invalidation
- Bundle crosses system boundary and is limited

### 🏗️ How it works internally
- mutableStateOf: observable assignment
- mutableStateListOf/Map: observable element ops
- remember(key): invalidates slot
- rememberSaveable: SaveableStateRegistry+Bundle+Saver/listSaver/mapSaver
- produceState: LaunchedEffect plus State
- rememberUpdatedState: stale-lambda fix
- by syntax: getValue/setValue over .value

| Mechanic | Why it matters |
|------|
| mutableStateOf |  observable assignment |
| mutableStateListOf/Map |  observable element ops |
| remember(key) |  invalidates slot |
| rememberSaveable |  SaveableStateRegistry+Bundle+Saver/listSaver/mapSaver |
| produceState |  LaunchedEffect plus State |
| rememberUpdatedState |  stale-lambda fix |
| by syntax |  getValue/setValue over .value |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- keep saveable small
- do not save bitmaps/repositories
- wrong remember keys stale/recompute
- hoist ownership

### 🧠 Misconceptions
- 🧠 rememberSaveable is not a database
- 🧠 by syntax is not a new state model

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

## Side effects  ### In one line Effects are explicit bridges out of pure composition; keys define start, restart, and cleanup.  ### The problem it solves
- composable bodies can rerun/skip/abort
- analytics/listeners/coroutines are imperative
- runtime needs to know cleanup lifetime

### Why it was designed this way
- effects run after successful composition
- disposal cancels work
- keys make lifetimes reviewable

### 🏗️ How it works internally
- LaunchedEffect: keyed coroutine
- DisposableEffect: setup+onDispose
- SideEffect: publish after success
- rememberCoroutineScope: callback launches
- produceState: producer to state
- snapshotFlow: state reads to Flow

| Mechanic | Why it matters |
|------|
| LaunchedEffect |  keyed coroutine |
| DisposableEffect |  setup+onDispose |
| SideEffect |  publish after success |
| rememberCoroutineScope |  callback launches |
| produceState |  producer to state |
| snapshotFlow |  state reads to Flow |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- LaunchedEffect(Unit) can capture stale id
- unstable keys restart constantly
- launching from body duplicates work

### 🧠 Misconceptions
- 🧠 LaunchedEffect(true) can be valid with rememberUpdatedState
- 🧠 effect lifetime is composition not exactly Activity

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

## CompositionLocal  ### In one line CompositionLocal is scoped dependency lookup; dynamic locals track reads, static locals do not and recompose whole provider subtree on change.  ### The problem it solves
- ambient values like theme/density/lifecycle/analytics should not pollute every parameter
- globals break previews/tests/nested themes

### Why it was designed this way
- scoped provision beats global mutable state
- static local reduces tracking for rare changes
- dynamic local preserves precise invalidation

### 🏗️ How it works internally
- compositionLocalOf: tracked reads
- staticCompositionLocalOf: untracked reads
- Provider group: nearest value wins
- MaterialTheme: locals for colors/typography/shapes

| Mechanic | Why it matters |
|------|
| compositionLocalOf |  tracked reads |
| staticCompositionLocalOf |  untracked reads |
| Provider group |  nearest value wins |
| MaterialTheme |  locals for colors/typography/shapes |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- implicit dependencies hide contracts
- static locals are bad for frequently changing values
- previews need providers

### 🧠 Misconceptions
- 🧠 not DI
- 🧠 static means untracked not immutable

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

## Stability & skipping  ### In one line Stability controls comparison; verified strong skipping is default in Kotlin 2.0.20+ Compose compiler: unstable params compare by instance equality and lambdas are auto-remembered.  ### The problem it solves
- recomposition needs cheap change detection
- kotlin.collections List/Map/Set cannot prove immutability
- large apps need reports and stabilityConfigurationFile

### Why it was designed this way
- frame deadline drives skipping
- compiler is conservative for correctness
- strong skipping reduces annotation pressure but identity churn still matters

### 🏗️ How it works internally
- @Immutable: immutable public contract
- @Stable: observable mutation/stable equality
- Inference: stable fields propagate
- kotlin.collections problem: prefer ImmutableList/PersistentList
- strong skipping: restartable composables skippable
- stabilityConfigurationFile: audited external contracts

| Mechanic | Why it matters |
|------|
| @Immutable |  immutable public contract |
| @Stable |  observable mutation/stable equality |
| Inference |  stable fields propagate |
| kotlin.collections problem |  prefer ImmutableList/PersistentList |
| strong skipping |  restartable composables skippable |
| stabilityConfigurationFile |  audited external contracts |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- lying annotations cause stale UI
- instance churn prevents skipping
- configuration can hide bugs

### 🧠 Misconceptions
- 🧠 data class with List is not automatically stable
- 🧠 strong skipping does not make stability irrelevant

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

## Modifiers  ### In one line Modifier is an ordered immutable linked list; modern custom modifiers use Modifier.Node/ModifierNodeElement, not hot-path composed{}.  ### The problem it solves
- View inheritance bundled layout/draw/input/semantics
- Compose needs orthogonal caller-ordered behavior
- custom behavior must be retained and cheap

### Why it was designed this way
- immutable chains compose behavior
- node API reduces allocation
- order mirrors nested wrappers

### 🏗️ How it works internally
- Linked chain: order matters
- Modifier.Node: retained draw/layout/input/semantics object
- layout{}: custom measure/place
- drawBehind/drawWithCache: drawing/cache
- pointerInput: keyed pointer coroutine
- semantics: accessibility/test tree

| Mechanic | Why it matters |
|------|
| Linked chain |  order matters |
| Modifier.Node |  retained draw/layout/input/semantics object |
| layout{} |  custom measure/place |
| drawBehind/drawWithCache |  drawing/cache |
| pointerInput |  keyed pointer coroutine |
| semantics |  accessibility/test tree |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- 🔴 avoid composed{} for new hot paths
- pointerInput captures can stale
- invalidate right phase

### 🧠 Misconceptions
- 🧠 modifiers are not styling only
- 🧠 lower-level is not always faster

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

## Interop  ### In one line Interop is a migration boundary: AndroidView, AndroidViewBinding, ComposeView, and ViewCompositionStrategy decide lifecycle safety.  ### The problem it solves
- real apps have fragments/XML/maps/WebView/ads/vendor widgets
- flag-day rewrite is risky
- View and composition lifecycle differ in Fragments/RecyclerView

### Why it was designed this way
- fragmentation requires coexistence
- correct disposal protects memory
- interop should be deliberate

### 🏗️ How it works internally
- AndroidView: factory once/update often
- AndroidViewBinding: legacy binding island
- ComposeView: composition in View tree
- default strategy: detach/pool aware
- DisposeOnViewTreeLifecycleDestroyed: Fragment view lifecycle
- Nested scroll interop: bridges View/Compose

| Mechanic | Why it matters |
|------|
| AndroidView |  factory once/update often |
| AndroidViewBinding |  legacy binding island |
| ComposeView |  composition in View tree |
| default strategy |  detach/pool aware |
| DisposeOnViewTreeLifecycleDestroyed |  Fragment view lifecycle |
| Nested scroll interop |  bridges View/Compose |

### Example
```kotlin
@Composable`nfun Sample(item: Item, onClick: () -> Unit) {`n    key(item.id) { Text(item.title, Modifier.clickable { onClick() }) }`n}
```

### ⚠️ Caveats & gotchas
- wrong strategy leaks Fragment views
- AndroidView per row is costly
- state ownership must be one-sided

### 🧠 Misconceptions
- 🧠 migration can start with islands
- 🧠 AndroidView remains imperative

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

## Composition, Recomposition, `Recomposer`

### In one line
The Recomposer awaits frames via MonotonicFrameClock/withFrameNanos, consumes snapshot invalidations, and restarts/skips affected groups.

```mermaid
flowchart TD
A[State write]-->B[Snapshot apply]
B-->C[Invalidate scopes]
C-->D[Recomposer waits withFrameNanos]
D-->E{skip?}
E--yes-->F[skipToGroupEnd]
E--no-->G[restart group]
G-->H[apply changes]
```

## The three phases

### In one line
Composition → Layout (single-pass measure/place) → Drawing; deferred reads in offset{} and graphicsLayer{} skip earlier phases.

```mermaid
flowchart LR
A[Composition]-->B[Layout measure/place]
B-->C[Drawing]
A-.read.->A1[recompose]
B-.offset lambda.->B1[layout only]
C-.graphicsLayer/draw.->C1[draw only]
```

| Deferred read | Skips | Use |
|---------|
| Modifier.offset { } | composition | scroll-driven position |
| graphicsLayer { } | composition + layout (for layer props) | alpha/scale/translation |
| drawBehind { } | composition + layout | per-frame draw-phase state reads |
| drawWithCache | composition + layout (cache block re-runs on size/state change) | avoid re-allocating Path/Brush/text layout every frame |

**Previous:** [03 · Coroutines & Flow ←](03-coroutines-and-flow.md)

### Compose runtime verification card 1: restart scope
- **In one line:** verify **restart scope** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map restart scope to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when restart scope changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: restart scope is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 2: slot table
- **In one line:** verify **slot table** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map slot table to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when slot table changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: slot table is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 3: key
- **In one line:** verify **key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 4: effect key
- **In one line:** verify **effect key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map effect key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when effect key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: effect key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 5: snapshot
- **In one line:** verify **snapshot** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map snapshot to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when snapshot changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: snapshot is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 6: stable parameter
- **In one line:** verify **stable parameter** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map stable parameter to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when stable parameter changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: stable parameter is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 7: modifier node
- **In one line:** verify **modifier node** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map modifier node to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when modifier node changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: modifier node is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 8: layout phase
- **In one line:** verify **layout phase** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map layout phase to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when layout phase changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: layout phase is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 9: draw phase
- **In one line:** verify **draw phase** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map draw phase to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when draw phase changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: draw phase is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 10: frame clock
- **In one line:** verify **frame clock** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map frame clock to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when frame clock changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: frame clock is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 11: inset
- **In one line:** verify **inset** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map inset to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when inset changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: inset is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 12: back progress
- **In one line:** verify **back progress** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map back progress to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when back progress changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: back progress is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 13: pane scaffold
- **In one line:** verify **pane scaffold** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map pane scaffold to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when pane scaffold changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: pane scaffold is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 14: semantics
- **In one line:** verify **semantics** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map semantics to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when semantics changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: semantics is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 15: text input
- **In one line:** verify **text input** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map text input to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when text input changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: text input is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 16: lazy key
- **In one line:** verify **lazy key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map lazy key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when lazy key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: lazy key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 17: content type
- **In one line:** verify **content type** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map content type to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when content type changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: content type is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 18: profile
- **In one line:** verify **profile** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map profile to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when profile changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: profile is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 19: trace
- **In one line:** verify **trace** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map trace to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when trace changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: trace is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 20: state read
- **In one line:** verify **state read** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map state read to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when state read changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: state read is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 21: restart scope
- **In one line:** verify **restart scope** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map restart scope to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when restart scope changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: restart scope is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 22: slot table
- **In one line:** verify **slot table** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map slot table to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when slot table changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: slot table is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 23: key
- **In one line:** verify **key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 24: effect key
- **In one line:** verify **effect key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map effect key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when effect key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: effect key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 25: snapshot
- **In one line:** verify **snapshot** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map snapshot to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when snapshot changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: snapshot is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 26: stable parameter
- **In one line:** verify **stable parameter** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map stable parameter to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when stable parameter changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: stable parameter is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 27: modifier node
- **In one line:** verify **modifier node** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map modifier node to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when modifier node changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: modifier node is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 28: layout phase
- **In one line:** verify **layout phase** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map layout phase to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when layout phase changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: layout phase is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 29: draw phase
- **In one line:** verify **draw phase** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map draw phase to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when draw phase changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: draw phase is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 30: frame clock
- **In one line:** verify **frame clock** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map frame clock to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when frame clock changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: frame clock is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 31: inset
- **In one line:** verify **inset** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map inset to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when inset changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: inset is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 32: back progress
- **In one line:** verify **back progress** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map back progress to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when back progress changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: back progress is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 33: pane scaffold
- **In one line:** verify **pane scaffold** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map pane scaffold to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when pane scaffold changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: pane scaffold is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 34: semantics
- **In one line:** verify **semantics** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map semantics to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when semantics changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: semantics is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 35: text input
- **In one line:** verify **text input** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map text input to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when text input changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: text input is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 36: lazy key
- **In one line:** verify **lazy key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map lazy key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when lazy key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: lazy key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 37: content type
- **In one line:** verify **content type** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map content type to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when content type changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: content type is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 38: profile
- **In one line:** verify **profile** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map profile to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when profile changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: profile is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 39: trace
- **In one line:** verify **trace** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map trace to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when trace changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: trace is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 40: state read
- **In one line:** verify **state read** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map state read to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when state read changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: state read is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 41: restart scope
- **In one line:** verify **restart scope** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map restart scope to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when restart scope changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: restart scope is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 42: slot table
- **In one line:** verify **slot table** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map slot table to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when slot table changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: slot table is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 43: key
- **In one line:** verify **key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 44: effect key
- **In one line:** verify **effect key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map effect key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when effect key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: effect key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 45: snapshot
- **In one line:** verify **snapshot** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map snapshot to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when snapshot changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: snapshot is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 46: stable parameter
- **In one line:** verify **stable parameter** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map stable parameter to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when stable parameter changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: stable parameter is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 47: modifier node
- **In one line:** verify **modifier node** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map modifier node to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when modifier node changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: modifier node is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 48: layout phase
- **In one line:** verify **layout phase** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map layout phase to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when layout phase changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: layout phase is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 49: draw phase
- **In one line:** verify **draw phase** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map draw phase to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when draw phase changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: draw phase is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 50: frame clock
- **In one line:** verify **frame clock** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map frame clock to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when frame clock changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: frame clock is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 51: inset
- **In one line:** verify **inset** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map inset to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when inset changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: inset is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 52: back progress
- **In one line:** verify **back progress** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map back progress to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when back progress changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: back progress is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 53: pane scaffold
- **In one line:** verify **pane scaffold** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map pane scaffold to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when pane scaffold changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: pane scaffold is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 54: semantics
- **In one line:** verify **semantics** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map semantics to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when semantics changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: semantics is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 55: text input
- **In one line:** verify **text input** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map text input to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when text input changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: text input is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

### Compose runtime verification card 56: lazy key
- **In one line:** verify **lazy key** with a tool, not intuition.
- The problem it solves: it gives one concrete boundary for ownership, invalidation, lifecycle, or frame work.
- Why designed this way: Android is constrained by memory pressure, the frame deadline, process death, the user/security boundary, and fragmentation.
- 🏗️ Internal working: map lazy key to a compiler group, SlotTable entry, snapshot record, modifier node, layout pass, draw pass, or platform callback.
- ⚠️ Caveat: when lazy key changes at frame rate, narrow the read and move it to the latest usable phase.
- 🧠 Misconception: lazy key is not magic; it has a concrete owner, key, and invalidation trigger.
- ✅ Pro: once visible, it can be optimized surgically.
- ❌ Con: hiding it behind globals or broad state makes performance and correctness worse.
- 🎯 Use when the symptom matches; avoid when a simpler explicit parameter, state holder, or platform API is clearer.
- 🔍 Observe with Layout Inspector, compiler reports, Perfetto, Macrobenchmark, release builds, LeakCanary, or TalkBack.
- 📚 Re-check official docs and AndroidX release notes for version-sensitive details.

## 🧩 Design patterns in play

> 🧠 Compose often uses classic patterns, but the names are hidden behind compiler/runtime machinery. The important part is the participant mapping: who owns whom, who calls whom, and which direction dependencies flow.

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Snapshot state read observation | **Observer** ✅ · [pattern](../android-design-patterns/05-behavioral-patterns.md#observer) | `MutableState` writes notify the snapshot system; the runtime invalidates only `RecomposeScope`s that read the state. This is not a hand-written listener list in your code, but the dependency relation is canonical Subject → Observer. | Subject = `StateObject` / `SnapshotMutableState`; Observer = composition read observer + `RecomposeScope`; wiring = `Composer` records reads during composition, snapshot apply notifies changed state objects. |
| `Recomposer` scheduling | **Mediator** 🟡 · [pattern](../android-design-patterns/05-behavioral-patterns.md#mediator) | `Recomposer` coordinates snapshot invalidations, frame clock, composition, and apply changes so those subsystems do not all call each other directly. It is mediator-like rather than pure GoF because coroutine scheduling and frame clocks are also involved. | Mediator = `Recomposer`; Colleagues = `ControlledComposition`, `MonotonicFrameClock`, snapshot observers; wiring = composition registers invalidations, recomposer drains them on frames. |
| `remember` and `SlotTable` | **Memento** 🟡 · [pattern](../android-design-patterns/05-behavioral-patterns.md#memento) | The composition stores opaque remembered values for later restoration at the same call position. It is memento-like because callers do not manage the storage object, but unlike classic Memento, the runtime owns a positional tape rather than one caretaker object per originator. | Originator = composable call site; Memento = slot value; Caretaker = `Composer` / `SlotTable`; wiring = compiler-generated groups define lookup position. |
| `key(...)` | **Identity Map** 🟡 · [architectural pattern](../android-design-patterns/06-architectural-patterns.md) | `key` maps logical identity to a movable composition group so state follows the item rather than its index. This is not GoF, but the identity-map idea is exact enough for reasoning about list state. | Key = stable item id; Stored entity = group + slots; Owner = `Composer`; wiring = key group is inserted into the SlotTable around children. |
| `Applier` | **Visitor / Command boundary** 🟡 · [Visitor](../android-design-patterns/05-behavioral-patterns.md#visitor) | Compose records tree edits and applies them through an `Applier` abstraction, decoupling runtime composition from the concrete tree implementation. It is not a textbook Visitor because the runtime does not merely visit a stable object graph; it mutates it. | Visitor/Executor = `Applier`; Elements = emitted nodes such as `LayoutNode`; Commands = insert/remove/move/update operations; wiring = `Composer` emits change operations to the applier. |
| `Modifier` chain | **Decorator** ✅ · [pattern](../android-design-patterns/04-structural-patterns.md#decorator) | Each modifier wraps behaviour around content: layout modifies constraints/placement, draw wraps drawing, pointer input wraps input, semantics wraps metadata. Order matters exactly like nested decorators. | Component = content/layout node; Decorators = `Modifier.Element` / `Modifier.Node`; wiring = `Modifier.then` builds ordered chain consumed by node coordinator pipeline. |
| `Modifier.Node` interfaces | **Strategy** ✅ · [pattern](../android-design-patterns/05-behavioral-patterns.md#strategy) | A node opts into behaviours by implementing strategy interfaces such as `DrawModifierNode`, `LayoutModifierNode`, `PointerInputModifierNode`, or semantics-related nodes. The owning layout pipeline calls the selected strategy at the right phase. | Strategy = node interface implementation; Context = modifier node coordinator / layout pipeline; wiring = `ModifierNodeElement.create/update` owns node lifecycle. |
| `Saver`, `listSaver`, `mapSaver` | **Strategy** ✅ · [pattern](../android-design-patterns/05-behavioral-patterns.md#strategy) | Save/restore policy is injected instead of hardcoded. `rememberSaveable` delegates serialization choices to the supplied saver. | Context = `rememberSaveable` / `SaveableStateRegistry`; Strategy = `Saver<T, Saveable>`; Product/state = restored `T`; wiring = registry calls `save` before saving and `restore` after recreation. |
| `CompositionLocal` | **Service Locator** 🟡 / scoped context · [architectural pattern](../android-design-patterns/06-architectural-patterns.md) | Consumers ask `LocalX.current` for a value from the nearest provider. It is intentionally scoped and testable, unlike an app-wide singleton service locator. | Registry/context = composition local map; Provider = `CompositionLocalProvider`; Consumer = composable reading `.current`; wiring = provider group pushes values for descendants. |
| `AndroidView` | **Adapter** ✅ · [pattern](../android-design-patterns/04-structural-patterns.md#adapter) | It adapts an imperative `View` object to a declarative Compose node with `factory` and `update`. The name is not misleading here: the target interface is composable content, the adaptee is a `View`. | Target = composable UI tree; Adaptee = `View`; Adapter = `AndroidView`; wiring = Compose owns the view instance and calls `update` after recomposition. |
| `RecomposeScope` restart lambda | **Command** 🟡 · [pattern](../android-design-patterns/05-behavioral-patterns.md#command) | The compiler/runtime stores a restartable action that can re-invoke a composable group later. It is command-like because invocation is delayed and parameterized by a future composer. | Command = restart lambda from `endRestartGroup()?.updateScope`; Receiver = composable function body; Invoker = `Recomposer`; wiring = invalidated scope queues command-like restart work. |
| `SnapshotMutationPolicy` | **Strategy** ✅ · [pattern](../android-design-patterns/05-behavioral-patterns.md#strategy) | Equality/merge behaviour is supplied as a policy object rather than baked into state. Structural, referential, and never-equal policies change invalidation semantics. | Context = `SnapshotMutableStateImpl`; Strategy = `SnapshotMutationPolicy<T>`; wiring = state calls policy to decide equivalence/merge. |

```mermaid
classDiagram
    class Composer {
      +startRestartGroup(key)
      +changed(value)
      +skipToGroupEnd()
    }
    class SlotTable
    class RecomposeScope
    class Recomposer
    class SnapshotMutableState
    class Applier
    class ModifierNode
    SnapshotMutableState --> RecomposeScope : invalidates observers
    Recomposer --> RecomposeScope : schedules restart
    Composer --> SlotTable : reads/writes groups + slots
    Composer --> Applier : emits tree changes
    ModifierNode --> Applier : participates in node tree
```

### Pattern naming traps

| SDK/API name | What it sounds like | More precise reading |
|---|---|---|
| `AndroidView` | Any View wrapper | ✅ Real Adapter: adapts `View` lifecycle/update to Compose content. |
| `Saver` | Persistence object | ✅ Strategy: save/restore algorithm injected into `rememberSaveable`; persistence medium is still `Bundle` state. |
| `CompositionLocal` | Dependency injection | 🟡 Scoped Service Locator/context: lookup is runtime-scoped, but construction/lifetime still belong elsewhere. |
| `remember` | Cache | 🟡 Memento/positional memoization: it is not an LRU or process-persistent cache. |
| `Modifier` | Builder-style styling | ✅ Decorator chain plus Strategy nodes: order changes semantics and phase participation. |

## 🏗️ Staff-level internals: precise definitions and end-to-end traces

### Precise definitions

| Term | Precise definition | Informal gloss | Common bug |
|---|---|---|---|
| **Idempotent composable** | A composable whose body can execute repeatedly with the same inputs without changing external state or producing different externally visible effects. | “Safe to re-run.” | Logging, launching, mutating globals, or writing state in the body. |
| **Order-independent composable** | A composable that does not rely on sibling execution order for correctness because the runtime may skip, restart, reorder, or parallelise independent work. | “No hidden sequencing.” | Updating shared counters or analytics during composition. |
| **Stable** | A Compose compiler/runtime contract: changes to public observable properties are detectable, and equality can be used safely for skipping. | “The runtime can trust change detection.” | Marking mutable, non-observable objects `@Stable`. |
| **Immutable** | A stronger contract: public state cannot change after construction and all reachable public values obey compatible immutability. | “No public mutation exists.” | `data class(val items: List<T>)` where the list may be mutable. |
| **Thread-safe** | Operations can be called from multiple threads without corrupting internal invariants. | “Concurrent calls won't break it.” | Assuming thread-safe also means atomic business transaction. |
| **Reentrant** | Code can be entered again before a previous invocation completes without corrupting its own state. | “Safe if called while already active.” | Treating snapshot consistency as permission to mutate arbitrary shared objects. |
| **Atomic** | A set of effects appears indivisible to observers with respect to a defined consistency model. | “All-or-nothing for that boundary.” | Assuming multiple snapshot writes are a database transaction. |
| **Retention** | An object remains reachable longer than intended. | “Still referenced.” | Calling every retention a leak before checking lifecycle intent. |
| **Memory leak** | Unintended retention whose lifetime grows beyond the owner and can accumulate or keep scarce resources alive. | “Wrong owner kept it alive.” | `ComposeView` composition outliving Fragment view. |
| **Churn** | Excess allocation/creation/destruction even when objects are eventually collected. | “GC pressure.” | Recreating lambdas/models/draw objects every frame. |

### Trace: `mutableStateOf` write → recomposition

1. A composable reads `state.value` during composition.
2. The active `Composer` has a snapshot read observer installed for the current `RecomposeScope`.
3. The `SnapshotMutableState` read selects the visible `StateRecord` for the current snapshot id.
4. The read observer records “this scope depends on this state object.”
5. Later, code writes `state.value = newValue`.
6. The state object consults its `SnapshotMutationPolicy` to decide whether the value is equivalent.
7. If not equivalent, the write creates or updates a `StateRecord` in the current mutable snapshot.
8. On snapshot apply/global advance, changed state objects are reported to apply observers.
9. The owning composition invalidates the recorded `RecomposeScope`.
10. `Recomposer` waits for a frame through `MonotonicFrameClock.withFrameNanos`.
11. The invalidated group is restarted; compiler-generated `$changed` masks and runtime invalidation decide whether children execute or skip.
12. Apply changes mutate the applier tree after successful recomposition.

### Trace: `remember(key)`

1. Compiler-generated code enters a group for the call site.
2. The `Composer` compares the new key with the previous key stored for that group.
3. If the key is equal under runtime comparison, the current slot is read and returned.
4. If the key changed, the old remembered value is forgotten; `RememberObserver.onForgotten` can run for remembered observers.
5. The calculation lambda executes and its result is written into the current slot.
6. Future recompositions at the same group/key reuse that slot until the group leaves the tree or the key changes.

### Trace: `AndroidView`

1. Compose enters the `AndroidView` group and creates a host node for View interop.
2. On first composition, `factory(context)` constructs the actual `View` exactly once for that group identity.
3. The `View` is attached into the interop container managed by Compose UI.
4. On every successful recomposition where parameters may have changed, Compose calls `update(view)`.
5. The `update` block must reconcile the imperative object to the latest declarative state; it should not recreate heavyweight resources.
6. When the group leaves composition, the interop node releases the `View`; disposal timing depends on the surrounding composition strategy.

## 🎤 Senior-level questions

1. **Why was Compose designed around compiler lowering instead of runtime reflection?**  
   The frame budget makes reflection or runtime tree inspection too expensive for every UI update. The Compose compiler plugin rewrites `@Composable` calls to include a hidden `Composer`, `$changed` masks, and restart groups, so change detection is mostly generated branches and slot-table cursor movement. This is similar in spirit to how `suspend` functions receive a hidden `Continuation`, though the runtime problem is UI restartability rather than asynchronous suspension. The caveat is that correctness now depends on compiler/runtime contracts such as stable parameters and positional identity.

2. **Why does `key()` matter in loops if the list item already has an ID field?**  
   The runtime does not inspect arbitrary item fields to infer identity. Without `key`, remembered state is associated with call position, so inserting at index 0 shifts the slots for every later row. `key(item.id)` creates a group identity that lets the `SlotTable` move the group and its remembered slots with the logical item. In Lazy layouts the `key` parameter performs the same identity role.

3. **Production bug: expanding row 3, then inserting a row at the top, expands the wrong row. Diagnose it.**  
   This is positional memoization leaking into user-visible state. A `remember` inside a manual loop or Lazy item is being keyed by index/call position rather than stable item identity. Inspect the list composable for missing `key(message.id)` or missing Lazy `items(key = { it.id })`. The fix is to provide stable, unique keys and avoid using index as identity when the collection can mutate.

4. **What exactly makes `List<T>` unstable in Compose even when `T` is immutable?**  
   Kotlin's `List<T>` is a read-only interface, not a proof of immutable storage. The object may be backed by a mutable list referenced elsewhere, so the compiler cannot assume equality and public state changes are safe for skipping. A `PersistentList<T>` / immutable collection gives a stronger contract and can be treated as stable when its elements are stable. Strong skipping reduces the damage by comparing unstable params by identity, but instance churn still prevents useful skipping.

5. **Why can Compose snapshot state be mutated from any thread without corrupting the UI?**  
   Snapshot state is backed by MVCC-style `StateRecord` chains tagged with snapshot ids. A writer updates records in a mutable snapshot and applies them through the snapshot system; readers select the newest record visible to their snapshot. Compose observes global snapshot advances and invalidates scopes that read changed state. This gives consistency for snapshot state, but it does not make arbitrary domain operations atomic or replace repository/database transactions.

6. **Production bug: a `LaunchedEffect(Unit)` keeps calling an old callback after recomposition. What happened?**  
   The effect was keyed to composition lifetime, so it did not restart when the callback changed. The coroutine captured the callback value from the composition where it launched. If the effect should restart for a semantic input, include that input in the keys; if it should remain long-lived but call the latest callback, wrap the callback with `rememberUpdatedState`. The senior-level distinction is restart semantics versus stale capture semantics.

7. **Why is writing snapshot state during composition dangerous?**  
   Composition is supposed to describe UI for the current state, not mutate the state it is currently reading. A write during composition can invalidate the same or parent scope while it is being composed, producing repeated recompositions or subtle “backwards write” bugs. If the write is a result of user intent, perform it in an event callback; if it is an external publication after UI commit, use `SideEffect`; if it is suspend work, use `LaunchedEffect`.

8. **What is the difference between `compositionLocalOf` and `staticCompositionLocalOf`?**  
   `compositionLocalOf` tracks reads of `.current`, so changing the provided value invalidates only scopes that read that local. `staticCompositionLocalOf` does not track individual reads, so changing the provider value recomposes the whole provider subtree. Static locals are appropriate for values that effectively never change, such as app-wide service facades or stable design tokens. Dynamic locals are safer for values that may change at runtime.

9. **Production bug: a Fragment using `ComposeView` leaks its destroyed binding. Where do you look?**  
   Check the `ViewCompositionStrategy`. A Fragment view lifecycle is shorter than the Fragment instance and may be destroyed/recreated while the Fragment remains on the back stack. If the composition is disposed only on detach or not tied to the view lifecycle, it can retain remembered state, lambdas, and references to the old view tree. Use `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed` for Fragment view interop unless a different lifetime is explicitly required.

10. **Why does `Modifier.offset { ... }` often outperform reading scroll offset directly in composition?**  
    Reading scroll offset in composition invalidates the composable on every pixel-level change. The lambda overload of `offset` reads during layout, so Compose can skip composition and re-run only layout placement for that modifier. Similarly, `graphicsLayer { ... }` can move some animation reads to draw/layer updates. The caveat is that this helps only if the same state is not also read earlier in composition.

11. **When would you use `SnapshotMutationPolicy.neverEqualPolicy()`?**  
    Use it when every assignment must invalidate readers even if `equals()` says the value is equal, such as event-like state or values whose equality hides meaningful refresh. It changes equivalence semantics for `mutableStateOf`, so it can increase recomposition. It is not a replacement for proper event streams when every event must be delivered exactly once. The policy is a Strategy object controlling invalidation, not a persistence or concurrency primitive.

12. **Why is `Modifier.Node` preferred over `Modifier.composed {}` for new custom modifiers?**  
    `Modifier.Node` creates retained runtime nodes that implement phase-specific interfaces such as draw, layout, pointer input, or semantics. `Modifier.composed {}` runs composable code to build a modifier and can allocate/recompose more than necessary, especially in lists. Node APIs separate element description from retained node lifecycle through `ModifierNodeElement.create/update`. The trade-off is more lifecycle/invalidation complexity for library authors.

## ✅ Best practices checklist

- [ ] ☑️ **Hard rule:** Treat composables as idempotent, side-effect-free descriptions; move work to effects, callbacks, ViewModels, or repositories.
- [ ] ☑️ **Hard rule:** Add stable `key(...)` blocks or Lazy item `key` values whenever loop items can insert, remove, or reorder.
- [ ] ☑️ **Hard rule:** Do not mutate ordinary mutable collections inside `mutableStateOf`; assign a new immutable collection or use `mutableStateListOf` / `mutableStateMapOf`.
- [ ] ☑️ **Hard rule:** Keep `rememberSaveable` payloads small and Bundle-compatible; save IDs and drafts, not bitmaps, repositories, or large graphs.
- [ ] ☑️ **Hard rule:** Put suspend work in `LaunchedEffect` with semantic keys; never launch coroutines directly from a composable body.
- [ ] ☑️ **Hard rule:** Use `DisposableEffect` with `onDispose` for listeners, observers, receivers, lifecycle bridges, and View interop callbacks.
- [ ] ☑️ **Hard rule:** Use `DisposeOnViewTreeLifecycleDestroyed` for `ComposeView` inside Fragment views unless you have a measured, documented reason not to.
- [ ] ☑️ **Hard rule:** Avoid `Modifier.composed {}` for new hot-path custom modifiers; prefer `Modifier.Node` / `ModifierNodeElement`.
- [ ] ☑️ **Hard rule:** Do not lie with `@Stable` or `@Immutable`; only annotate types whose mutation/equality contract you own.
- [ ] ☑️ **Hard rule:** Read fast-changing scroll/animation state in `Modifier.offset {}`, `graphicsLayer {}`, or draw/layout lambdas when composition does not need it.
- [ ] ☑️ **Judgement call:** Use `derivedStateOf` only when inputs change more often than the derived output read by UI.
- [ ] ☑️ **Judgement call:** Prefer `PersistentList` / immutable UI models for cross-module UI state; use stability config only for audited external contracts.
- [ ] ☑️ **Judgement call:** Use `CompositionLocal` for ambient, subtree-scoped dependencies such as theme, density, and analytics—not for screen business state.
- [ ] ☑️ **Judgement call:** Use `rememberUpdatedState` for long-lived effects that need the latest lambda/value without restarting.
- [ ] ☑️ **Judgement call:** Measure compiler reports and recomposition counts before adding stability annotations or non-restartable annotations.

**Next:** [05 · Compose UI, Performance & Adaptive Design →](05-compose-ui-performance-and-adaptive.md)
