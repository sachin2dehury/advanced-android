# 07 · Lifecycle, ViewModel, Navigation & Process Death

> Modern Android UI is a reconstruction machine: lifecycles say when work is safe, ViewModels survive rotation, saved state survives process death, and navigation is the user-visible stack of that state.

**In this chapter:** [Lifecycle-aware components](#lifecycle-aware-components) · [Configuration changes](#configuration-changes) · [ViewModel internals](#viewmodel-internals) · [SavedStateHandle](#savedstatehandle--process-death) · [LiveData](#livedata) · [Navigation 3](#navigation-3-nav3-) · [Navigation 2](#navigation-2-navcontrollernavhost-) · [Predictive back](#predictive-back) · [Results and deep-link stacks](#results-and-deep-link-task-stacks)

---

```mermaid
flowchart LR
VM[ViewModel] -->|config change yes| NewUI[Recreated UI]
VM -->|process death no| Gone[Heap gone]
SSH[SavedStateHandle / rememberSaveable] -->|config + process restore yes| NewUI
Disk[Room/DataStore/files] -->|config + process + cold start yes| NewUI
```

## Lifecycle-aware components

**In one line:** Lifecycle is a state machine that lets observers and coroutines start and stop with a UI owner.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- Lifecycle-aware components turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- LifecycleOwner exposes Lifecycle; LifecycleRegistry stores State and dispatches Event transitions.
- DefaultLifecycleObserver gives typed callbacks; LifecycleEventObserver handles raw events.
- State vs Event is a lattice: INITIALIZED, CREATED, STARTED, RESUMED, DESTROYED with upward/downward events.
- ProcessLifecycleOwner approximates app foreground by counting started/resumed Activities; it is not process-death detection.
- repeatOnLifecycle cancels and restarts a child block; launchWhenX is historical because upstream could remain active/suspended.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| LifecycleOwner exposes Lifecycle;  | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| DefaultLifecycleObserver gives typ | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| State vs Event is a lattice | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| ProcessLifecycleOwner approximates | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| repeatOnLifecycle cancels and rest | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
viewLifecycleOwner.lifecycleScope.launch { repeatOnLifecycle(Lifecycle.State.STARTED) { flow.collect { render(it) } } }
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/lifecycle>
- <https://developer.android.com/reference/androidx/lifecycle/repeatOnLifecycle>
- <https://developer.android.com/topic/libraries/architecture>

---

## Configuration changes

**In one line:** Configuration changes recreate Activities so resources and layouts are reselected for the new environment.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- Configuration changes turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- Activity is destroyed and recreated; saved instance state and retained non-config are handed to the new instance.
- android:configChanges is rarely correct because you must handle resources, font scale, locale, night mode, layout direction, and size yourself.
- onRetainCustomNonConfigurationInstance is the low-level mechanism behind retained non-config; ViewModel is the supported API.
- API 36 ignores orientation/resizability locks at sw>=600dp, so tablets/foldables require adaptive layouts.
- isChangingConfigurations distinguishes rotation/window changes from final finish.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| Activity is destroyed and recreate | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| android | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| onRetainCustomNonConfigurationInst | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| API 36 ignores orientation/resizab | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| isChangingConfigurations distingui | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
override fun onCreate(s: Bundle?) { super.onCreate(s); setContent { AdaptiveScreen(windowSizeClass()) } }
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/guide/topics/resources/runtime-changes>
- <https://developer.android.com/about/versions/16/behavior-changes-all>
- <https://developer.android.com/topic/libraries/architecture>

---

## ViewModel internals

**In one line:** ViewModel is retained non-view presentation state scoped to a ViewModelStoreOwner.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- ViewModel internals turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- ViewModelStore is a key-to-ViewModel map retained across config change until the owner is finished/popped.
- ViewModelProvider.Factory and CreationExtras provide SavedStateHandle, Application, nav args, and DI inputs.
- onCleared runs when scope truly ends; viewModelScope is SupervisorJob + Main.immediate and is cancelled on clear.
- Scopes: Activity, Fragment, nav graph/back-stack entry, and Compose entry each imply different sharing.
- Anti-pattern: Context/View/Activity in ViewModel; AndroidViewModel should be rare and app-context-only.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| ViewModelStore is a key-to-ViewMod | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| ViewModelProvider.Factory and Crea | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| onCleared runs when scope truly en | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Scopes | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Anti-pattern | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
class VM(private val repo: Repo, handle: SavedStateHandle): ViewModel() { val id:String=checkNotNull(handle["id"]) }
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/viewmodel>
- <https://developer.android.com/topic/libraries/architecture>

---

## SavedStateHandle & process death

**In one line:** SavedStateHandle is Bundle-backed small state for reconstruction after process death; durable truth belongs on disk.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- SavedStateHandle & process death turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- SavedStateRegistry collects SavedStateProvider Bundles during save and restores them into owners.
- SavedStateHandle merges default args with restored state and writes values back to the registry.
- rememberSaveable uses SaveableStateRegistry; custom Saver converts rich UI state to Bundle-safe values.
- onSaveInstanceState shares practical Binder limits; keep under a few hundred KB total and store IDs only.
- Testing: adb shell am kill after backgrounding; Do not keep activities is useful but not the same; recents swipe removes task state.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| SavedStateRegistry collects SavedS | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| SavedStateHandle merges default ar | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| rememberSaveable uses SaveableStat | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| onSaveInstanceState shares practic | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Testing | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
var draft by rememberSaveable { mutableStateOf(handle["draft"] ?: "") }; LaunchedEffect(draft){ handle["draft"] = draft }
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate>
- <https://developer.android.com/develop/ui/compose/state-saving>
- <https://developer.android.com/topic/libraries/architecture>

---

## LiveData

**In one line:** LiveData is lifecycle-aware versioned observable state; legacy-but-fine, while StateFlow is the modern default.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- LiveData turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- Internals: current value, version, pending posted value, and active observer wrappers.
- observe(owner) auto-removes at DESTROYED and is active at least STARTED.
- setValue is main-thread; postValue coalesces pending values and can drop intermediate progress updates.
- MediatorLiveData and Transformations map/switchMap combine sources; distinctUntilChanged avoids redundant renders.
- SingleLiveEvent is a hack; model events as state/effects; bridge with asFlow/asLiveData when migrating.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| Internals | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| observe(owner) auto-removes at DES | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| setValue is main-thread; postValue | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| MediatorLiveData and Transformatio | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| SingleLiveEvent is a hack; model e | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
val state: StateFlow<UiState> = repo.flow.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), UiState.Loading)
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/livedata>
- <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>
- <https://developer.android.com/topic/libraries/architecture>

---

## Navigation 3 (Nav3) 🟢

**In one line:** Nav3 is Compose-first navigation: you own a typed back stack as state and NavDisplay renders entries.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- Navigation 3 (Nav3) 🟢 turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- Verified API concepts: NavKey, NavBackStack as SnapshotStateList, rememberNavBackStack, NavDisplay, entryProvider, NavEntry.
- Nav3 is stable since Nov 2025 and recommended for new Compose apps in this guide baseline.
- Why rebuilt: Nav2 owned an opaque controller stack that fought Compose state hoisting, adaptive/multi-pane, and typed routes.
- Entry decorators provide lifecycle, saved state, ViewModel scoping, and state retention per entry.
- Scene strategies can render multiple destinations for adaptive layouts; deep links should parse URI into typed keys.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| Verified API concepts | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Nav3 is stable since Nov 2025 and  | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Why rebuilt | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Entry decorators provide lifecycle | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Scene strategies can render multip | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
val backStack = rememberNavBackStack(Home)
val entries = backStack.rememberDecoratedEntries { key -> NavEntry(key) { Screen(key) } }
NavDisplay(entries = entries, onBack = { backStack.removeLastOrNull() })
```

> 🟡 *Verify against the current Nav3 release notes.*

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/guide/navigation/navigation-3>
- <https://github.com/android/nav3-recipes>
- <https://developer.android.com/jetpack/androidx/releases/navigation3>
- <https://developer.android.com/topic/libraries/architecture>

---

## Navigation 2 (`NavController`/`NavHost`) 🔵

**In one line:** Nav2 is legacy-but-everywhere: graphs, NavController-owned back stack, deep links, typed routes, and entry scopes.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- Navigation 2 (`NavController`/`NavHost`) 🔵 turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- NavController owns a deque of NavBackStackEntry objects with Lifecycle, SavedStateRegistry, and ViewModelStore.
- NavHost renders current destination; FragmentNavigator uses FragmentTransactions; Compose navigator invokes composables.
- 2.8+ typed routes with @Serializable reduce string-route bugs; SafeArgs remains common in XML Fragment graphs.
- Nested graphs, multiple bottom-nav back stacks, popUpTo/inclusive/launchSingleTop/restoreState are powerful and easy to misuse.
- Migration Nav2→Nav3: controller.navigate becomes list mutation; route string becomes NavKey; NavHost becomes NavDisplay.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| NavController owns a deque of NavB | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| NavHost renders current destinatio | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| 2.8+ typed routes with @Serializab | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Nested graphs, multiple bottom-nav | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Migration Nav2→Nav3 | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
navController.navigate(Profile(id)) { launchSingleTop = true; restoreState = true; popUpTo(start) { saveState = true } }
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/guide/navigation>
- <https://developer.android.com/guide/navigation/use-graph/navigate>
- <https://developer.android.com/topic/libraries/architecture>

---

## Predictive back

**In one line:** Predictive back is a progress-driven system gesture; onBackPressed is dead for modern targets.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- Predictive back turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- targetSdk 36 makes predictive back behavior mandatory in this guide baseline.
- OnBackInvokedCallback is the platform callback; OnBackPressedDispatcher bridges lifecycle-aware AndroidX callbacks.
- Compose BackHandler handles simple back; PredictiveBackHandler handles progress/cancel/commit animations.
- Back follows user history; Up follows app hierarchy and may need TaskStackBuilder synthetic parents.
- Callbacks must be ordered and cancellable; progress-driven animation must handle cancellation.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| targetSdk 36 makes predictive back | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| OnBackInvokedCallback is the platf | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Compose BackHandler handles simple | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Back follows user history; Up foll | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Callbacks must be ordered and canc | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
BackHandler(enabled = hasUnsavedChanges) { showDiscardDialog = true }
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture>
- <https://developer.android.com/reference/android/window/OnBackInvokedCallback>
- <https://developer.android.com/topic/libraries/architecture>

---

## Results and deep-link task stacks

**In one line:** Activity/Fragment results, deep links, and notifications are navigation mechanisms with process-death and task semantics.

### The problem it solves
- Android can destroy and recreate UI objects while the user expects continuity.
- Navigation and state must be explicit enough to rebuild after configuration change or process death.
- Results and deep-link task stacks turns externally driven lifecycle events into a testable app-level rule.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Process lifecycle | Heap state is disposable; retained state, saved state, and disk have different guarantees. |
| Frame deadline | Collection, rendering, and back progress must stop/start without blocking the main thread. |
| Memory pressure | Scopes clear observers, coroutines, and ViewModels when owners really end. |
| Security sandbox | External results/deep links are untrusted IPC and must be validated. |
| Fragmentation | AndroidX owns compatibility while targetSdk 36 changes back/orientation expectations. |

### 🏗️ How it works internally
- ActivityResultRegistry maps stable launcher keys to callbacks and pending results, replacing request-code collisions and process-death unsafe onActivityResult.
- Fragment setFragmentResult delivers keyed Bundles to STARTED listeners.
- TaskStackBuilder creates synthetic back stacks for notifications/deep links so Up has a parent path.
- Deep-link cold start must parse URI, validate auth, create typed keys, and build the desired stack.
- PendingIntent equality ignores extras; requestCode/action/data choices decide notification correctness.
- Owners expose Lifecycle/SavedState/ViewModelStore; libraries compose those owner interfaces.
- State restoration is not one mechanism: ViewModel retention, SavedStateRegistry Bundle, and disk persistence layer together.
- Navigation entries are lifecycle/state owners; popping a stack entry clears its scoped state.
- All UI-facing callbacks should be assumed main-thread and cancellation-aware.

### API and failure table
| Detail | Correct practice | Verification |
|---|---|---|
| ActivityResultRegistry maps stable | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Fragment setFragmentResult deliver | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| TaskStackBuilder creates synthetic | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| Deep-link cold start must parse UR | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |
| PendingIntent equality ignores ext | Use the current AndroidX/platform API, not a legacy callback. | Test rotation, `adb shell am kill`, Back, and deep-link cold start. |

### Example
```kotlin
val pi = TaskStackBuilder.create(this).addNextIntentWithParentStack(intent).getPendingIntent(1, PendingIntent.FLAG_IMMUTABLE)!!
```

### ⚠️ Caveats & gotchas
- Rotation success does not prove process-death safety.
- Do not hold View, Activity, or Fragment references in ViewModel.
- Do not navigate from arbitrary background callbacks; emit state/effects and let an active UI owner apply them.
- Saved-state Bundles are small; persist durable truth to Room/DataStore/files/server.
- Predictive back and large-screen orientation changes are target/API behavior changes, not optional polish.

### 🧠 Misconceptions
- “Lifecycle prevents process death.” It only tells you owner state while the process exists.
- “ViewModel is saved state.” It is retained heap; SavedStateHandle is Bundle restoration.
- “Back, Up, and close are the same.” Back follows actual history; Up follows app hierarchy.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Explicit lifetimes make leaks and state loss debuggable | More scopes mean more wrong-owner bugs |
| AndroidX handles compatibility | APIs changed over time; legacy samples mislead |
| Typed navigation/state improves tests | You own migrations and invalid-state handling |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use lifecycle-aware APIs for UI collection and callbacks | Avoid global singletons or callbacks that ignore owner state |
| Use saved state for small reconstructive values | Avoid storing lists/bitmaps/domain truth in Bundle |
| Use Nav3 for new Compose apps, Nav2 knowledge for legacy | Avoid mixing stack owners without a clear boundary |

### 🔍 How to observe it
- Lifecycle logs with owner IDs; LeakCanary for retained owners.
- `adb shell am kill <package>` for background process-death restoration.
- `dumpsys activity activities` for task/back-stack interaction.
- Compose Layout Inspector/Nav debug UI for stack state.

### 📚 References
- <https://developer.android.com/training/basics/intents/result>
- <https://developer.android.com/develop/ui/views/notifications/navigation>
- <https://developer.android.com/topic/libraries/architecture>

---

## Migration and testing appendices

### Test: rotate phone
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: change locale
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: change font scale
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: toggle dark mode
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: split screen resize
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: fold/unfold
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: background then adb am kill
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: tap notification from killed process
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: open verified app link
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: open unverified custom scheme
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: press predictive back and cancel
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: press toolbar Up
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: switch bottom-nav tabs
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: popUpTo inclusive flow
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: submit ActivityResult after rotation
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: Fragment view destroyed on back stack
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: ViewModel onCleared after pop
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: SavedStateHandle restored after kill
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: LiveData postValue progress
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: StateFlow repeatOnLifecycle cancellation
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: Nav3 stack serialization
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: Nav2 typed route argument
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: TaskStackBuilder parent chain
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: recents swipe difference
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.

### Test: process death after low memory
- **Setup:** start from a release or benchmarkable build; avoid debug-only timing assumptions.
- **Expected:** state is reconstructed from ViewModel/SavedStateHandle/disk according to its guarantee.
- **Bug signal:** duplicated navigation, lost form, leaked view, stale locale/resource, or Back exiting unexpectedly.
- **Tool:** lifecycle logs, adb, dumpsys activity, LeakCanary, Macrobenchmark, or UI test.


**Previous:** [06 · App Components, Manifest & Resources ←](06-app-components-manifest-resources.md)
## Interview-grade scenario bank

### Scenario: Flow collected in Fragment after view destroyed
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: ViewModel holds Activity through repository callback
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: SavedStateHandle stores 2 MB JSON
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: rememberSaveable custom object lacks Saver
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: postValue loses progress events
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: SingleLiveEvent redelivers after rotation
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: ProcessLifecycleOwner used for bank lock
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: android configChanges handles orientation only
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: API 36 tablet ignores portrait lock
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Nav2 popUpTo removes graph ViewModel
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Nav2 bottom tab loses scroll state
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Nav3 duplicate typed keys produce duplicate screens
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Nav3 deep link replaces wrong stack
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Predictive back callback always enabled
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: BackHandler hides modal sheet back
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: TaskStackBuilder missing parent
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: ActivityResult launcher registered too late
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: onActivityResult request code collision
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: recents swipe mistaken for LMKD
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: adb am kill not tested
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: ViewModel scope does infinite polling
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: CreationExtras missing assisted parameter
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: AndroidViewModel used for UI context
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: nav graph ViewModel shared too broadly
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Fragment result listener uses wrong lifecycle
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: SavedStateProvider key collision
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Bundle classloader issue after process death
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Flow launchWhenStarted sample copied
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: LiveData observer uses Fragment as owner
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Up button calls finish randomly
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Deep link bypasses auth
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: PendingIntent extras reused wrong item
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Multiple tasks due NEW_TASK
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: singleTop onNewIntent not handled
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Nav3 key schema changed after update
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: StateFlow WhileSubscribed timeout too short
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: cold start after notification loses args
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: configuration locale change stale formatter
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: font scale changes not saved
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: dark mode recreates screen
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: split-screen resize loses two-pane state
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: dialog result after process death
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: permission result after rotation
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: photo picker URI grant not persisted
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: process death during checkout
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: ViewModel onCleared expected on rotation
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Saved state expected on force-stop
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: recomposition navigates repeatedly
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: event channel lost while stopped
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: SharedFlow no replay event loss
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: LaunchedEffect wrong key navigates twice
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Nav2 SafeArgs large Parcelable
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Nav3 scene strategy back semantics
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: predictive back cancel commits state
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: OnBackPressedDispatcher callback leak
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: toolbar Up vs system Back confusion
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: bottom nav multiple back stack duplicates
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: nested graph start destination popped
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: activity recreation with retained callback
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: ViewModel factory default constructor crash
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: KMP module exposes LiveData
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: domain layer depends on Android Lifecycle
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: SavedStateHandle used as repository
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: DataStore read blocking on main
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: restore after process kill from deep link
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: state restored without server auth check
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: navigation from repository callback
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: global Navigator singleton race
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: testing only with Dont Keep Activities
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: Macrobenchmark not release-like
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: lifecycle logs no owner identity
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: LeakCanary ignored Fragment leak
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: dumpsys task not inspected
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: route string encoding slash bug
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: typed route missing @Serializable
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: process death after background service
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: orientation lock on foldable
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.

### Scenario: predictive back targetSdk 36 regression
- **One-liner:** Treat this as a mismatch between owner lifetime, saved-state guarantee, or task/back-stack semantics.
- **Problem it solves:** The platform API exists so UI can be recreated without pretending heap objects are durable.
- **Why designed this way:** process lifecycle and frame deadline require cancellation, small Bundles, and explicit stack ownership.
- **Internal check:** identify the owner (LifecycleOwner, ViewModelStoreOwner, SavedStateRegistryOwner, or task) that actually owns the data.
- **Fix pattern:** move durable data to disk/server, keep only IDs in saved state, collect with repeatOnLifecycle, and mutate navigation from active UI state.
- **Observe:** rotate, resize, db shell am kill, deep-link cold start, then inspect logs/dumpsys/LeakCanary.
- **Misconception:** if rotation works, process death works; if Back works in one path, task semantics are correct.


## Quick comparison tables
| Mechanism | Survives config | Survives process death | Survives cold start | Use for |
|---|---|---|---|---|
| ViewModel | ✅ | ❌ | ❌ | derived UI state and in-flight screen work |
| SavedStateHandle | ✅ | ✅ task restore | ❌ fresh launch | small reconstructive values |
| rememberSaveable | ✅ | ✅ task restore | ❌ fresh launch | Compose local small state |
| Room/DataStore/files | ✅ | ✅ | ✅ | durable truth |
| Nav3 key | ✅ if saved | ✅ if serializable/restored | depends on entry point | destination identity |
| Nav2 entry args | ✅ | ✅ if Bundle small | depends on deep link | legacy graph args |

| Navigation question | Nav2 answer | Nav3 answer |
|---|---|---|
| Who owns stack? | NavController | App state list |
| Destination identity | route/destination id/typed route | NavKey |
| Renderer | NavHost | NavDisplay |
| Adaptive multi-pane | possible but awkward | scene strategy |
| ViewModel scope | NavBackStackEntry/graph | entry decorator/scope |
| Migration risk | popUpTo/string args | invalid stack states you own |


## Final debugging checklist
- [ ] Owner identity logged
- [ ] Rotation tested
- [ ] Font scale tested
- [ ] Locale tested
- [ ] Multi-window tested
- [ ] adb am kill tested
- [ ] Deep link cold start tested
- [ ] Notification PendingIntent tested
- [ ] Predictive back commit tested
- [ ] Predictive back cancel tested
- [ ] Up vs Back documented
- [ ] Saved-state Bundle size reviewed
- [ ] ViewModel context leak checked
- [ ] Nav2 popUpTo audited
- [ ] Nav3 key serialization audited
- [ ] Activity Result lifecycle tested
- [ ] Fragment viewLifecycleOwner used
- [ ] LiveData postValue avoided
- [ ] StateFlow collection scoped
- [ ] Disk truth restored



## 🔬 Precise definitions & deeper internals

| Term | Rigorous definition | Informal gloss |
|---|---|---|
| **Lifecycle state** | A durable state label (`INITIALIZED`, `CREATED`, `STARTED`, `RESUMED`, `DESTROYED`) owned by a `LifecycleRegistry`. | Where the owner is now. |
| **Lifecycle event** | A transition signal (`ON_CREATE`, `ON_START`, etc.) used to move observers between states. | What just happened. |
| **Cold Flow** | A Flow whose upstream block starts separately for each collector. | Collection starts the work. |
| **Hot Flow** | A producer that exists independently of collectors, such as `StateFlow`/`SharedFlow`. | Work can exist before UI observes. |
| **Idempotence** | Repeating an operation with the same inputs leaves the system in the same logical state. | Safe to run again after recreation. |
| **Process death** | Linux process termination that destroys the heap; Android may later recreate components from Intent + saved state. | Rotation is not enough. |
| **Back stack entry** | A lifecycle/saved-state/ViewModel owner representing one navigable destination while it remains on the stack. | Screen state owner. |
| **Blocking vs suspending** | Blocking occupies a thread; suspending releases the thread and resumes a continuation later. | Don't block main. |

### End-to-end: `repeatOnLifecycle`

1. The outer coroutine is launched in a lifecycle-bound scope, usually `viewLifecycleOwner.lifecycleScope`.
2. `repeatOnLifecycle(STARTED)` registers a lifecycle observer and suspends the caller until the lifecycle is destroyed.
3. When the owner reaches STARTED, it launches a child coroutine for the block.
4. When the owner falls below STARTED, it cancels that child coroutine; upstream Flow collection receives cancellation.
5. If the owner starts again, a new child coroutine runs the block again. Therefore the block must be idempotent and the upstream must tolerate repeated collection.
6. At DESTROYED the observer is removed and the outer call completes.

### End-to-end: ViewModel retention

1. A `ViewModelProvider` asks the current `ViewModelStoreOwner` for its `ViewModelStore`.
2. It builds a key from class/key parameters and returns an existing instance if present.
3. If missing, it calls the configured `Factory.create()` with `CreationExtras`; SavedState integration provides a `SavedStateHandle` from default args and restored Bundle.
4. On configuration change, Activity non-config plumbing retains the `ViewModelStore` and gives it to the recreated owner.
5. On finish or nav-entry pop, the store clears entries, cancels `viewModelScope`, and calls `onCleared()`.
6. On process death, none of these objects survive; only saved state and disk/server state can reconstruct.

### End-to-end: Navigation state restoration

1. A deep link, click, or result is reduced to a destination identity: a Nav2 route/entry or a Nav3 `NavKey`.
2. The navigation owner mutates the stack: Nav2 through `NavController`, Nav3 by editing a state list.
3. Each stack entry owns lifecycle, saved-state registry, and often a ViewModel store.
4. Rendering observes the top or scene-selected entries and creates UI content.
5. Back removes or moves entries; clearing an entry clears its scoped ViewModels and saved-state providers.
6. For process restoration, only serializable route/key data and saved-state Bundles return; callbacks and repositories must be recreated by DI/composition.

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
    Owner[LifecycleOwner] --> Registry[LifecycleRegistry]
    Registry --> Observer[DefaultLifecycleObserver]
    Owner --> Store[ViewModelStore]
    Store --> VM[ViewModel]
    NavStack[Back stack] --> Entry[NavBackStackEntry/NavEntry]
    Entry --> Store
    Entry --> Saved[SavedStateRegistry]
```

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `LifecycleOwner`/`LifecycleObserver` | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) ✅ | Observers subscribe to lifecycle state changes from an owner. | Subject = `LifecycleRegistry`; Observer = `DefaultLifecycleObserver`/`LifecycleEventObserver`; Owner = Activity/Fragment/viewLifecycleOwner. |
| `LifecycleRegistry` | [State](../android-design-patterns/05-behavioral-patterns.md#state) 🟡 | It stores the current lifecycle state and changes valid behavior of observers; states are enum values, not state objects. | Context = owner; State = `Lifecycle.State`; Transitions = `Lifecycle.Event`. |
| `repeatOnLifecycle` | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | Library owns start/cancel/restart algorithm while caller supplies the block hook. | Algorithm = repeat observer; Hook = suspend block; Context = lifecycle. |
| `ViewModelProvider.Factory` | [Factory Method](../android-design-patterns/03-creational-patterns.md#factory-method) ✅ | Creation is delegated to a factory so DI/default constructors/SavedState can vary. | Creator = `Factory`; Product = `ViewModel`; Client = `ViewModelProvider`; Parameters = `CreationExtras`. |
| `ViewModelStore` | [Registry](../android-design-patterns/06-architectural-patterns.md) 🟡 | It maps stable keys to retained instances and owns their cleanup. | Registry = `ViewModelStore`; Entries = ViewModels; Owner = Activity/Fragment/nav entry. |
| `SavedStateRegistry` | [Memento](../android-design-patterns/05-behavioral-patterns.md#memento) 🟡 | Providers export compact state snapshots that can later restore owner state. | Originator = screen/provider; Memento = `Bundle`; Caretaker = `SavedStateRegistry`. |
| `LiveData` | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | Observers receive value changes, but delivery is lifecycle-gated and versioned. | Subject = `LiveData`; Observer = `Observer<T>`; Gate = `LifecycleOwner`; Version = internal `mVersion`. |
| `MediatorLiveData` | [Mediator](../android-design-patterns/05-behavioral-patterns.md#mediator) ✅ | One object coordinates multiple LiveData sources and emits a combined result. | Mediator = `MediatorLiveData`; Colleagues = source LiveData objects; Output observers depend only on mediator. |
| Nav2 `Navigator` | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Different destination types navigate differently behind a shared controller. | Context = `NavController`; Strategy = `Navigator`; Concrete strategies = Fragment/Compose/dialog navigators. |
| Nav3 `entryProvider` | [Abstract Factory](../android-design-patterns/03-creational-patterns.md#abstract-factory) 🟡 | It creates matching entry/content objects for a family of typed keys; it is a function, not a class hierarchy. | Factory = entry provider lambda; Product = `NavEntry`; Product family = screens for `NavKey`s. |
| Activity Result contracts | [Command + Adapter](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | A contract adapts typed input/output to Intent IPC and a registry command. | Contract = `ActivityResultContract<I,O>`; Invoker = launcher/registry; Command payload = Intent; Result mapper = `parseResult`. |

---

## 🎤 Senior-level questions

### 1. Why was `repeatOnLifecycle` introduced when `launchWhenStarted` already existed?
`launchWhenStarted` suspended the coroutine when the lifecycle dropped below the target state, which could leave upstream hot producers or callbacks active in surprising ways. `repeatOnLifecycle` cancels the child block, so Flow collection propagates cancellation to upstream operators. The mechanism is a lifecycle observer that launches and cancels a child coroutine as states cross the threshold. The trade-off is that the block may run multiple times, so work inside it must be idempotent.

### 2. Why does ViewModel survive configuration change but not process death?
A ViewModel is retained in a `ViewModelStore` held by the owner’s non-configuration instance plumbing. During rotation, the old Activity is destroyed but the store is handed to the new Activity. During process death, the Linux process and heap are gone, so there is no store to hand over. SavedStateHandle and disk/server persistence solve a different problem: compact reconstruction data after heap loss.

### 3. Production bug: a Fragment screen keeps receiving Flow emissions after navigating away and crashes with a null binding. Diagnose it.
The collector is probably launched in the Fragment lifecycle or global scope instead of the view lifecycle. A Fragment object can remain on the back stack after `onDestroyView()`, so its binding is null while the Fragment lifecycle is not destroyed. Use `viewLifecycleOwner.lifecycleScope` plus `repeatOnLifecycle`, and never capture a binding in a longer-lived coroutine. LeakCanary should confirm whether the old view tree is retained.

### 4. Why is storing a `Context` in ViewModel a senior-level code smell?
The ViewModel outlives Activity/Fragment instances across configuration changes. Holding an Activity context retains the destroyed window, views, and resources, creating a leak and stale configuration behavior. `AndroidViewModel` only gives application context, which is safer but often hides service-location design. Prefer injecting app-safe collaborators and passing UI-only resources through the UI layer.

### 5. Production bug: users lose a half-written form only after the app is backgrounded for a while, not on rotation. What happened?
Rotation retained the ViewModel, so the bug was masked. Background process death destroyed the heap, and the form text was not saved in `SavedStateHandle`, `rememberSaveable`, or durable storage. Store small draft fields in saved state and persist important drafts to DataStore/Room/server depending on product semantics. Reproduce with `adb shell am kill <package>` after moving the task to background.

### 6. Why did Google rebuild Compose navigation around app-owned state in Nav3?
Compose’s model is state in, UI out. Nav2’s `NavController` owns an opaque mutable stack, which makes hoisting, testing, multi-pane rendering, and typed stack persistence harder. Nav3 makes the back stack a state list of `NavKey`s and uses `NavDisplay`/entries to render it. The trade-off is that the app now owns invariants such as duplicate handling, auth redirects, and stack migration.

### 7. How should a senior engineer decide between Activity scope, Fragment scope, nav-graph scope, and entry scope for a ViewModel?
Pick the smallest owner whose lifetime matches the state-sharing requirement. Activity scope shares across the whole window and can accidentally couple unrelated screens. Fragment/entry scope isolates per-screen state and clears on pop/removal. Nav-graph scope is useful for a multi-step flow such as checkout where siblings share state until the graph exits.

### 8. Production bug: bottom navigation with Nav2 duplicates screens and loses scroll position. What do you inspect?
Check whether each tab has a separate back stack or whether `navigate()` repeatedly pushes the same destination. For Nav2, bottom nav typically needs `launchSingleTop`, `restoreState`, and `popUpTo(startDestination) { saveState = true }`. Also verify stable route arguments and entry ViewModel scopes. Use `dumpsys activity` plus NavController back-stack logging to see whether entries are duplicated or restored.

### 9. Why is `postValue()` on LiveData dangerous for progress-like streams?
`postValue()` stores one pending value and posts a main-thread runnable; multiple background calls before dispatch are coalesced. That is fine for latest-state UI but wrong for progress logs, event streams, or animations that require every intermediate value. `setValue()` on main or `StateFlow`/`SharedFlow` with appropriate replay/buffer semantics makes the behavior explicit. The caveat is that even Flow needs lifecycle collection and backpressure/buffer decisions.

### 10. What changes with predictive back at targetSdk 36?
Back is no longer just a late callback; it is a system gesture with progress, cancellation, and commit. `onBackPressed()` is legacy; use `OnBackInvokedCallback`, AndroidX dispatcher APIs, or Compose `BackHandler`/predictive APIs. Navigation components can map back to stack pops, while custom containers should animate based on progress and handle cancellation. Bugs usually come from always-enabled parent callbacks starving child sheets/dialogs.

## ✅ Best practices checklist

- [ ] [Hard rule] Collect UI Flows with `repeatOnLifecycle`, not an always-running `lifecycleScope.launch` collector.
- [ ] [Hard rule] Scope view work to `viewLifecycleOwner` in Fragments.
- [ ] [Hard rule] Keep `View`, `Activity`, and `Fragment` references out of ViewModels.
- [ ] [Hard rule] Treat ViewModel state as retained heap, not process-death persistence.
- [ ] [Hard rule] Store only small reconstructive values in `SavedStateHandle`, `rememberSaveable`, and `onSaveInstanceState`.
- [ ] [Hard rule] Persist durable user/business state in Room, DataStore, files, or the server.
- [ ] [Hard rule] Test process death with `adb shell am kill <package>` after backgrounding; do not rely only on rotation.
- [ ] [Hard rule] Use Activity Result contracts instead of `startActivityForResult`/`onActivityResult` in new code.
- [ ] [Hard rule] Use `BackHandler`/`OnBackInvokedCallback`/dispatcher APIs instead of overriding `onBackPressed()`.
- [ ] [Hard rule] Validate and authorize deep-link destinations before showing privileged state.
- [ ] [Judgement call] Use Nav3 for new Compose-first apps; keep Nav2 where migration cost outweighs benefit.
- [ ] [Judgement call] Model one-off UI effects explicitly instead of using `SingleLiveEvent` hacks.
- [ ] [Judgement call] Scope ViewModels to the smallest owner that matches sharing requirements.
- [ ] [Judgement call] Use `android:configChanges` only when you can fully handle every affected resource/config update.
- [ ] [Judgement call] Design adaptive layouts instead of relying on orientation locks on tablets/foldables.

**Next:** [08 · The Classic View System & RecyclerView →](08-view-system-and-recyclerview.md)

