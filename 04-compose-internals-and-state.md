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


## 🔬 Compiler-to-runtime: annotated traces

### Transformed `@Composable` signature

The Compose compiler rewrites every `@Composable` function to accept hidden parameters. Given source:

```kotlin
@Composable
fun Greeting(name: String, onClick: () -> Unit) {
    Text(name, Modifier.clickable { onClick() })
}
```

The compiler emits (conceptually):

```kotlin
fun Greeting(
    name: String,
    onClick: () -> Unit,
    $composer: Composer,    // injected runtime cursor
    $changed: Int           // bitmask: 2 bits per param
) {
    val $dirty: Int
    $composer.startRestartGroup(/* stable call-site key */)
    $dirty = $changed
    // Bits 1-0 for `name`: 00=unknown, 01=certain-equal, 10=certain-changed, 11=force
    if ($changed and 0b0110 == 0) {            // bits unknown → must check
        $dirty = $dirty or if ($composer.changed(name)) 0b0100 else 0b0010
    }
    // `onClick` is a Function type: strong skipping remembers it; without strong
    // skipping, a new lambda instance would always be 0b0100 (certain-changed).
    if ($dirty and 0b1011 != 0b1010 || !$composer.skipping) {
        // body executes
        Text(name, Modifier.clickable { onClick() }, $composer, /* $changed */ 0)
    } else {
        $composer.skipToGroupEnd()   // O(1): cursor jumps to end of group
    }
    $composer.endRestartGroup()?.updateScope { nextComposer, _ ->
        // lambda the runtime uses to restart this scope when state changes
        Greeting(name, onClick, nextComposer, $changed or 0b0001)
    }
}
```

**How the bitmask drives skipping:**  
Each parameter occupies two bits. `01` = the caller proved equality (e.g. the same stable value); `10` = caller proved it changed; `11` = force recompose; `00` = unknown, must call `$composer.changed(x)`. Before the body, the compiler ORs result bits into `$dirty`. The body executes only if any parameter has a non-`01` result AND `$composer.skipping` is true (the scope was previously composed). This means `skipToGroupEnd()` is a fast cursor advance — no diffing, no virtual dispatch — explaining why stable parameters are so valuable for frame-budget work.

Since Kotlin 2.0.20 strong skipping is the default: `onClick: () -> Unit` is automatically `remember`-wrapped at the call site so its instance identity is stable across recompositions unless the captured values changed.

---

### SlotTable gap-buffer: inserting at position 1 of a 3-item list

Compose stores remembered values in a flat array that acts as a **gap buffer**: a pair of indices (`gapStart`, `gapEnd`) marks an empty region; writes at the cursor just advance the gap start, giving O(1) amortised cost at the cursor position.

**Initial composition — list [A, B, C] without `key()`:**

```
slot index:  [0       1       2       3       4       5       6       7       8  ...]
contents:    [grp(A)  rem(A)  ← gap → grp(B)  rem(B)  grp(C)  rem(C) ...]
             cursor position for future composition at row-A start
```

Each row's `remember { }` value lives in the slot immediately after its group header. The group header encodes `(key=callSite, size, slotRange)`.

**User inserts row N at index 1: new list [A, N, B, C].**

Without `key()`:

1. Recomposition restarts the list loop from slot 0.
2. Row 0 → slot 0: group key matches call site 0 → **reused** for A. ✓
3. Row 1 → slot 2: group key matches call site 1 → runtime **reuses B's remembered state for N**. The wrong `remember` value is returned to N's body. ✗
4. Row 2 → slot 4: runtime **reuses C's state for B**. ✗
5. Row 3: no prior slot → allocates. C's old group is abandoned.

With `key(item.id)`:

1. Row 0: `key("A")` → group key `"A"` matches slot 0's stored key → reused. ✓
2. Row 1: `key("N")` → no slot with key `"N"` found at this position → Compose **moves the gap** to insert a new group, shifting B and C's slots right in the buffer. N's group is freshly allocated.
3. Rows 2-3: `key("B")` and `key("C")` match their stored keys after the gap move → reused with correct remembered state. ✓

The gap move is O(m) where m is the number of slots between the insertion point and the current gap position, but it happens once per recomposition even if multiple items shift, and anchors in the `SlotTable` maintain stable references to moved groups for effect cleanup and `DisposableEffect` callbacks.

**In Lazy layouts**, `items(key = { it.id })` passes the key to the `LazyLayoutItemProvider`, which uses it both for `SlotTable` identity and for item reuse/recycling decisions. Omitting the key defaults to index-based identity, so the same bug manifests as state belonging to the wrong row after inserts/deletions.

---

### `derivedStateOf` read-tracking and conditional invalidation

```kotlin
val listState = rememberLazyListState()
val showFab by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

**Trace:**

1. `derivedStateOf { ... }` creates a `DerivedSnapshotState<Boolean>`.
2. When `.value` (via `showFab`) is first read inside a composable, the **active snapshot read observer** records the dependency: `showFab → DerivedSnapshotState`.
3. Evaluating the lambda inside `derivedStateOf` reads `listState.firstVisibleItemIndex`. The derived state's **own** read observer records `DerivedSnapshotState → listState.firstVisibleItemIndex`.
4. User scrolls one pixel: `listState` writes `firstVisibleItemIndex = 0` (still 0). `DerivedSnapshotState` sees its inputs changed, **re-evaluates the lambda** (0 > 0 = false), and compares with the previous value (false). **They are equal** → no invalidation propagated to the composable.
5. User scrolls past the first item: `firstVisibleItemIndex = 1`. Derived re-evaluates: true ≠ false → marks the derived value as invalid → propagates invalidation to the composable's `RecomposeScope` → the FAB composable recomposes.

Without `derivedStateOf`, reading `listState.firstVisibleItemIndex` directly in the composable would invalidate the FAB composable on **every pixel of scroll**, even though the FAB's visibility only changes at index boundary crossings. The derived layer absorbs high-frequency state changes and emits low-frequency semantic changes.

---

### Snapshot MVCC: two concurrent mutations and the apply sequence

Kotlin Snapshot state is modelled after MVCC (multi-version concurrency control). Each `MutableState` holds a linked list of `StateRecord` objects, each tagged with the snapshot ID that wrote it.

**Scenario: two concurrent background writes to a shopping cart.**

```
Global snapshot ID: 5
Thread A: withMutableSnapshot { cart.items = listOf("apple") }  // snapshot 6
Thread B: withMutableSnapshot { cart.quantity = 3 }             // snapshot 7 (concurrent)
```

1. Thread A's `withMutableSnapshot` calls `Snapshot.takeMutableSnapshot()`, returning snapshot S6.
2. S6 reads `cart` → sees the record visible at ID ≤ 5 (the current value).
3. S6 writes `cart.items = listOf("apple")` → allocates a new `StateRecord(id=6, value=listOf("apple"))` and prepends it to the record list. The global state is **not yet updated**.
4. Thread B takes S7 concurrently. It reads and writes `cart.quantity = 3` → `StateRecord(id=7, value=3)`.
5. **Thread A calls `s6.apply()`**: the snapshot system checks `mergePolicy`. For independent fields on the same object, the default policy accepts both. `cart.items` record id=6 is committed; global snapshot advances to 8.
6. **Thread B calls `s7.apply()`**: snapshot system detects S7 was taken before S6's commit. It calls `MergePolicy.merge(previous=original, current=S6-value, applied=S7-value)`. Default `StructuralEqualityPolicy` cannot merge: a **conflict** is thrown → caller must retry or handle.
7. On conflict, the `withMutableSnapshot` block can re-execute with fresh reads from the now-applied state.
8. Apply observers (including Compose's `GlobalSnapshotManager`) receive the set of changed state objects, look up which `RecomposeScope`s read them, and schedule recomposition.

**Key takeaway:** MVCC gives each thread an isolated consistent view without global locking. Compose composables run in read-only snapshots; background coroutines run in mutable snapshots. The apply + conflict protocol keeps the global state consistent while allowing concurrent mutation.

---

### `remember` vs `rememberSaveable` vs `ViewModel`: decision walk for a screen

**Screen: `ProfileScreen(userId: String)` with:**
- an edit field for display name (user types freely),
- a "saved" confirmation toast (shows briefly after network success),
- a loaded `UserProfile` from a repository,
- and navigation to a detail screen.

| State | Correct holder | Reason |
|---|---|---|
| `inputName: String` (draft text) | `rememberSaveable` | Survives rotation and back stack. Fits Bundle. Cleared intentionally on submit. |
| `toastVisible: Boolean` (ephemeral) | `remember` | Intentionally lost on rotation — showing a stale "saved" toast after rotation is wrong UX. |
| `userProfile: StateFlow<UserProfile>` | `ViewModel` (`collectAsStateWithLifecycle`) | Outlives configuration, shared with other screens, requires repository + coroutine scope, survives process restoration via SavedStateHandle or re-fetch. |
| `navEvent: Channel<Route>` (one-shot) | `ViewModel` | Navigation commands must not replay on recomposition; ViewModel owns the authoritative one-shot event channel. |

**Process death walk:**
1. User types 20 chars in `inputName` → stored in `SaveableStateRegistry` → written to Bundle when `onSaveInstanceState` fires.
2. Process killed. Activity recreated.
3. Compose restores Bundle → `rememberSaveable` restores `inputName` with the 20 chars.
4. `toastVisible` starts `false` (correct: the previous toast was ephemeral).
5. `userProfile` ViewModel survives (same process) or reloads from network/DB (process death). `SavedStateHandle["userId"]` keeps the `userId` for re-fetch.

**The decision rule in one sentence:** if losing the state on rotation is a bug, use `rememberSaveable` or `ViewModel`; if losing it on rotation is correct UX, use `remember`; if the state outlives the screen or needs a coroutine scope/repository, use `ViewModel`.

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

## 🧩 Design patterns in play

Compose internals are built from several recognisable pattern-shaped pieces. Use these labels as a learning aid.

| Compose mechanic | Pattern | Honesty | How components are linked |
|---|---|---|---|
| `@Composable` compiler lowering | Continuation-Passing Style | ✅ | Compiler injects `Composer` into every call site, analogous to passing a `Continuation` through a suspend chain. Each composable "continues" through the runtime cursor. |
| `Modifier` chain | Decorator chain | ✅ | Each modifier element wraps the next, adding draw, layout, input, or semantics behaviour without inheritance. Order determines semantics. |
| `Modifier.Node` | Flyweight + Retained Object | ✅ | One node instance survives recompositions and implements specific phase interfaces; it is updated by `ModifierNodeElement.update()` rather than recreated. |
| `CompositionLocal` | Ambient Context / Chain of Responsibility | 🟡 | Provider walks up the composition tree to find the nearest value; dynamic locals track reads for invalidation. |
| Snapshot system | MVCC (Memento-like) | 🟡 | `StateRecord` chains capture each version; apply/conflict protocol advances the global state. Not exactly GoF Memento because the records are owned by the state object, not a caretaker. |
| `derivedStateOf` | Computed Property / Lazy Evaluation | ✅ | Caches a derived value and re-evaluates only when upstream state changes, not on every read. |
| `Recomposer` + `MonotonicFrameClock` | Scheduler / Template Method | ✅ | `withFrameNanos` defines the frame-tick template; the recomposer fills in composition, apply, and dispatch. |
| `SlotTable` gap buffer | Gap Buffer (specialised Array) | ✅ | Moving the gap to the cursor position gives O(1) amortised inserts at the current write position, with O(m) for moves. |
| `LaunchedEffect` / `DisposableEffect` | Command with Lifecycle | 🟡 | Effect keys define "same command" identity; the runtime executes on start and disposes on key-change or leave. |
| `remember(key)` | Memoization | ✅ | Returns a cached result for the given key, recomputing only on key-change. |
| `AndroidView` factory/update split | Factory Method + Adapter | ✅ | `factory` is a one-time constructor; `update` is an adapter that reconciles the imperative View to the latest declarative state. |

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
