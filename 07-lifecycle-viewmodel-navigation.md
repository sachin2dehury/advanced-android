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

### 🏗️ How it works internally
- LifecycleOwner exposes Lifecycle; LifecycleRegistry stores State and dispatches Event transitions.
- DefaultLifecycleObserver gives typed callbacks; LifecycleEventObserver handles raw events.
- State vs Event is a lattice: INITIALIZED, CREATED, STARTED, RESUMED, DESTROYED with upward/downward events.
- ProcessLifecycleOwner approximates app foreground by counting started/resumed Activities; it is not process-death detection.
- repeatOnLifecycle cancels and restarts a child block; launchWhenX is historical because upstream could remain active/suspended.

### `repeatOnLifecycle` vs `launchWhenStarted`: two implementations and battery consequence

```kotlin
// ❌ launchWhenStarted — upstream Flow stays active when app goes to background
class MyFragment : Fragment() {
    override fun onViewCreated(view: View, state: Bundle?) {
        lifecycleScope.launchWhenStarted {
            viewModel.locationFlow.collect { loc ->  // ← Flow still collected in foreground,
                updateMap(loc)                        //   but ALSO running if app is paused?
            }
            // Reality: the coroutine SUSPENDS at collect when lifecycle < STARTED,
            // but the UPSTREAM (e.g. a SharedFlow or a Room Flow) keeps producing values.
            // A GPS location producer or a hot SharedFlow emitting sensor data continues
            // consuming resources (CPU, battery, network) even though the UI is invisible.
        }
    }
}

// ✅ repeatOnLifecycle — CANCELS the child block (and cancels upstream collection)
class MyFragment : Fragment() {
    override fun onViewCreated(view: View, state: Bundle?) {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.locationFlow.collect { loc ->
                    updateMap(loc)
                }
                // When lifecycle drops to STOPPED: this block is CANCELLED.
                // The cancellation propagates up to the Flow's upstream operator chain.
                // GPS producer / SharedFlow subscription is paused.
                // On STARTED again: a NEW coroutine runs the block; upstream re-subscribes.
            }
        }
    }
}
```

**Battery consequence:** with `launchWhenStarted`, a GPS `StateFlow` or a `callbackFlow` wrapping `LocationManager` stays subscribed while the screen is off or another app is in front. GPS hardware keeps firing, battery drains. With `repeatOnLifecycle(STARTED)`, the upstream `callbackFlow` receives cancellation, calls `awaitClose { locationManager.removeUpdates(...) }`, and GPS stops. On resuming, the `awaitClose` block re-subscribes.

**Mechanism:** `repeatOnLifecycle` installs a `DefaultLifecycleObserver` on the owner. On `onStart`, it launches a child `Job`. On `onStop`, it calls `childJob.cancel()`. Since Kotlin coroutine cancellation is cooperative and structured, the cancellation propagates through every `collect`, `map`, and `channelFlow` operator in the chain.

### Example
```kotlin
viewLifecycleOwner.lifecycleScope.launch { repeatOnLifecycle(Lifecycle.State.STARTED) { flow.collect { render(it) } } }
```

### 🔍 How to observe it
```bash
# Watch lifecycle events in logcat — ComponentActivity logs them at DEBUG level
adb logcat -s "LifecycleRegistry"
# Or add a DefaultLifecycleObserver and log each callback
```

⚠️ **Caveats & gotchas**

- **`ProcessLifecycleOwner` is not a crash detector.** It goes `STARTED` when any Activity starts and `STOPPED` when all Activities are stopped, with a 700 ms debounce. A cold foreground service never moves it to `STARTED`.
- **Fragment has two lifecycles.** The Fragment lifecycle and `viewLifecycleOwner` diverge the moment `onDestroyView()` is called (back-stack pause). Collecting from the Fragment lifecycle in a back-stacked Fragment keeps a stale observer alive.
- **`repeatOnLifecycle` block must be idempotent.** It re-runs from scratch on every start; if you emit an analytics event inside, you'll double-fire on every rotation.
- **`DefaultLifecycleObserver` vs `LifecycleEventObserver`:** `DefaultLifecycleObserver` has all 8 callbacks with default no-ops (safe to implement partially); `LifecycleEventObserver` receives raw `ON_ANY` and needs a `when` switch — fine for debugging, brittle for production.
- **`launchWhenX` is soft-deprecated.** `@Deprecated` in 2.6; migration is `repeatOnLifecycle`.

🧠 **Misconceptions**

| Misconception | Reality |
|---|---|
| "`ProcessLifecycleOwner` detects process death" | It detects *foreground*; process death doesn't trigger lifecycle callbacks at all |
| "Lifecycle `State` and `Event` are the same thing" | `State` = where you are (`STARTED`); `Event` = what just happened (`ON_START`). Events are emitted during the transition, states are the stable positions |
| "`repeatOnLifecycle` re-emits the latest value when it restarts" | No — it restarts the upstream *collector*. Whether a value is re-emitted depends on whether the Flow itself replays (e.g. `StateFlow` replays the latest; `SharedFlow(0)` doesn't) |
| "Lifecycle-aware means thread-safe" | `LifecycleRegistry` must be updated from the main thread; the safety guarantee is about *timing*, not *concurrency* |

✅❌ **Pros & cons**

| Aspect | ✅ Pro | ❌ Con |
|---|---|---|
| **Lifecycle-aware collection** | Stops work automatically when UI is invisible; prevents null-binding crashes | Block re-executes on every start; stateful side effects inside must be guarded |
| **`DefaultLifecycleObserver`** | All callbacks are no-ops by default; safe partial implementation | Slight overhead of an interface object per observer |
| **`ProcessLifecycleOwner`** | Zero-config app-foreground tracking | Debounce and Activity-count heuristic; not reliable for precise background work |
| **`LifecycleRegistry`** | Provides a custom owner for tests and custom views | Not thread-safe; must be driven from main thread only |

🎯 **When to use / avoid**

| Scenario | Recommendation | Alternative |
|---|---|---|
| Collecting a `StateFlow` in a Fragment | `viewLifecycleOwner.lifecycleScope + repeatOnLifecycle(STARTED)` ✅ | Avoid plain `lifecycleScope.launch` — it outlives the view |
| Lifecycle callbacks in a custom `View` | `LifecycleEventObserver` + owner injection or `findViewTreeLifecycleOwner()` | Don't hold a static reference to the owner |
| Detecting app foreground/background globally | `ProcessLifecycleOwner.get().lifecycle` | Not suitable for strict foreground-service logic |
| Testing lifecycle transitions | `LifecycleRegistry` with manual `handleLifecycleEvent()` | Avoid `Robolectric` if only testing the observer logic |
| Reacting to screen off / window focus | `WindowManager` callbacks or `BroadcastReceiver(ACTION_SCREEN_OFF)` | Do NOT use lifecycle — screen off doesn't stop Activities |

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/lifecycle>
- <https://developer.android.com/reference/androidx/lifecycle/repeatOnLifecycle>
- <https://developer.android.com/topic/libraries/architecture>

---

## Configuration changes

**In one line:** Configuration changes recreate Activities so resources and layouts are reselected for the new environment.

### 🏗️ How it works internally
- Activity is destroyed and recreated; saved instance state and retained non-config are handed to the new instance.
- android:configChanges is rarely correct because you must handle resources, font scale, locale, night mode, layout direction, and size yourself.
- onRetainCustomNonConfigurationInstance is the low-level mechanism behind retained non-config; ViewModel is the supported API.
- API 36 ignores orientation/resizability locks at sw>=600dp, so tablets/foldables require adaptive layouts.
- isChangingConfigurations distinguishes rotation/window changes from final finish.

### Example
```kotlin
override fun onCreate(s: Bundle?) { super.onCreate(s); setContent { AdaptiveScreen(windowSizeClass()) } }
```

### 📚 References
- <https://developer.android.com/guide/topics/resources/runtime-changes>
- <https://developer.android.com/about/versions/16/behavior-changes-all>
- <https://developer.android.com/topic/libraries/architecture>

---

## ViewModel internals

**In one line:** ViewModel is retained non-view presentation state scoped to a ViewModelStoreOwner.

### 🏗️ How it works internally
- ViewModelStore is a key-to-ViewModel map retained across config change until the owner is finished/popped.
- ViewModelProvider.Factory and CreationExtras provide SavedStateHandle, Application, nav args, and DI inputs.
- onCleared runs when scope truly ends; viewModelScope is SupervisorJob + Main.immediate and is cancelled on clear.
- Scopes: Activity, Fragment, nav graph/back-stack entry, and Compose entry each imply different sharing.
- Anti-pattern: Context/View/Activity in ViewModel; AndroidViewModel should be rare and app-context-only.

### ViewModelStore: rotation vs process kill — concrete trace

**Rotation (config change):**
1. User rotates device. Activity receives `onPause → onStop → onDestroy`.
2. Before `onDestroy`, the framework calls `ActivityThread.handleRelaunchActivity`, which invokes `retainNonConfigurationInstances()` on the `Activity`.
3. `ComponentActivity.onRetainNonConfigurationInstance()` returns the `ViewModelStore` wrapped in a `NonConfigurationInstances` object.
4. The framework holds this object in `ActivityThread.mActivities` (process-owned, not heap-GC-able).
5. The new Activity instance is created. `ComponentActivity.getLastNonConfigurationInstance()` retrieves the retained `ViewModelStore`.
6. `ViewModelProvider(this)["key"]` finds the existing `ViewModel` in the same store — same object, no re-creation.
7. `isChangingConfigurations()` returns `true` during this window; `onCleared()` is NOT called.

**Process kill (background LMKD / `adb shell am kill`):**
1. Linux `SIGKILL` kills the process. No `onPause/onStop` callbacks in the killed process.
2. The `ViewModelStore` object is gone — it was heap memory in the killed process.
3. Android preserves the Activity's `onSaveInstanceState` `Bundle` in the system server's `ActivityRecord`.
4. When the user returns, a new process is forked. A new `Activity` is created with the preserved `Bundle` passed to `onCreate`.
5. `ViewModelProvider(this)["key"]` finds an empty `ViewModelStore` — creates a new `ViewModel` instance.
6. The `ViewModel` must re-fetch/reload state; any in-flight work (network calls, timers) that was in the old `ViewModel` is gone.
7. `SavedStateHandle` is populated with the values saved in `onSaveInstanceState`, allowing the new `ViewModel` to restore small UI-reconstructive values.

**Diagnostic command:**
```
adb shell am kill com.example.myapp   # simulate LMKD while app is backgrounded
```
Then return to the app. If the screen restores correctly, `SavedStateHandle` is working. If state is lost, the `ViewModel` relies on in-memory state only.

### Example
```kotlin
class VM(private val repo: Repo, handle: SavedStateHandle): ViewModel() { val id:String=checkNotNull(handle["id"]) }
```

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/viewmodel>
- <https://developer.android.com/topic/libraries/architecture>

---

## SavedStateHandle & process death

**In one line:** SavedStateHandle is Bundle-backed small state for reconstruction after process death; durable truth belongs on disk.

### 🏗️ How it works internally
- SavedStateRegistry collects SavedStateProvider Bundles during save and restores them into owners.
- SavedStateHandle merges default args with restored state and writes values back to the registry.
- rememberSaveable uses SaveableStateRegistry; custom Saver converts rich UI state to Bundle-safe values.
- onSaveInstanceState shares practical Binder limits; keep under a few hundred KB total and store IDs only.
- Testing: adb shell am kill after backgrounding; Do not keep activities is useful but not the same; recents swipe removes task state.

### SavedStateRegistry save/restore call order and adb kill example

**Call order relative to `onSaveInstanceState`:**

1. Activity/Fragment `onSaveInstanceState(outState)` is called.
2. Inside, each registered `SavedStateProvider.saveState()` is called; the returned `Bundle` is inserted into the `outState` Bundle under the owner's key.
3. `onSaveInstanceState` completes; the merged Bundle is handed to the system server.
4. *(Process may be killed any time after this.)*
5. On recreation, Activity `onCreate(savedInstanceState)` runs.
6. `SavedStateRegistry.performRestore(savedInstanceState)` extracts each provider's sub-Bundle.
7. `ViewModelProvider` is called; `SavedStateHandle` is constructed by merging **default args** (nav args / factory extras) with the **restored sub-Bundle** from step 6.
8. `ViewModel` constructor runs with the restored `SavedStateHandle`.

**Step 7 is critical:** the `SavedStateHandle` is ready by the time the `ViewModel` constructor runs, so doing `val query = savedStateHandle["query"] ?: ""` in `init {}` or as a property initializer is safe.

**Worked example that survives `adb shell am kill`:**

```kotlin
// ViewModel
class SearchViewModel(handle: SavedStateHandle) : ViewModel() {
    // Reads the restored Bundle value (empty string if first launch)
    val queryFlow: StateFlow<String> = handle.getStateFlow("query", "")

    fun onQueryChanged(q: String) {
        handle["query"] = q   // written back into the registry on every keystroke
    }
}

// Fragment / Composable
@Composable
fun SearchScreen(vm: SearchViewModel = viewModel()) {
    val query by vm.queryFlow.collectAsStateWithLifecycle()
    TextField(value = query, onValueChange = vm::onQueryChanged, label = { Text("Search") })
}
```

**To test:**
```bash
# 1. Open the screen, type "android" in the search field
# 2. Press Home to background the app
adb shell am kill com.example.myapp
# 3. Return to the app via recents
# ✅ The TextField should show "android" — SavedStateHandle restored it
# ❌ If blank, the field is in local Compose state only (rememberSaveable or handle["query"])
```

**What recents swipe does instead:** removes the task from the ActivityRecord list in the system server, clearing the saved Bundle. `handle["query"]` returns `null` on the next cold start. This is user-intentional and correct.

### Example
```kotlin
var draft by rememberSaveable { mutableStateOf(handle["draft"] ?: "") }; LaunchedEffect(draft){ handle["draft"] = draft }
```

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate>
- <https://developer.android.com/develop/ui/compose/state-saving>
- <https://developer.android.com/topic/libraries/architecture>

---

## LiveData

**In one line:** LiveData is lifecycle-aware versioned observable state; legacy-but-fine, while StateFlow is the modern default.

### 🏗️ How it works internally
- Internals: current value, version, pending posted value, and active observer wrappers.
- observe(owner) auto-removes at DESTROYED and is active at least STARTED.
- setValue is main-thread; postValue coalesces pending values and can drop intermediate progress updates.
- MediatorLiveData and Transformations map/switchMap combine sources; distinctUntilChanged avoids redundant renders.
- SingleLiveEvent is a hack; model events as state/effects; bridge with asFlow/asLiveData when migrating.

### `LiveData.postValue` dropped-value race

```kotlin
// Simulating a background upload flow that emits progress percentage
class UploadViewModel : ViewModel() {
    private val _progress = MutableLiveData<Int>()
    val progress: LiveData<Int> = _progress

    fun startUpload(bytes: ByteArray) {
        viewModelScope.launch(Dispatchers.IO) {
            for (chunk in bytes.chunked(4096).withIndex()) {
                uploadChunk(chunk.value)
                // ❌ postValue: stores the value and schedules ONE main-thread runnable.
                // If postValue is called again before the runnable runs,
                // the PENDING value is overwritten — only the last value reaches observers.
                _progress.postValue(chunk.index * 100 / (bytes.size / 4096))
            }
        }
    }
}

// If the background thread emits: 10 → 20 → 30 faster than vsync allows dispatch,
// observers may only see: 10 … 30 (20 was dropped).
// A progress bar would jump from 10% to 30% skipping 20%.

// ✅ Fix: use SharedFlow with replay=0 if every event matters,
//          or StateFlow/MutableStateFlow if latest-state is sufficient.
class UploadViewModelFixed : ViewModel() {
    private val _progress = MutableStateFlow(0)
    val progress: StateFlow<Int> = _progress.asStateFlow()
    // Or for events: private val _events = MutableSharedFlow<UploadEvent>(extraBufferCapacity = 64)

    fun startUpload(bytes: ByteArray) {
        viewModelScope.launch(Dispatchers.IO) {
            for (chunk in bytes.chunked(4096).withIndex()) {
                uploadChunk(chunk.value)
                // StateFlow.value = assignment is thread-safe; latest value always wins.
                // For ordered events without dropping, use SharedFlow with a buffer.
                _progress.value = chunk.index * 100 / (bytes.size / 4096)
            }
        }
    }
}
```

**Why `postValue` drops:** `MutableLiveData.postValue` stores the new value in `mPendingData` and posts a `Runnable` to the main thread only once (`if (mPendingData != NOT_SET)` check). If called again before the `Runnable` dispatches, it just updates `mPendingData` — a single `Runnable` delivers the last-written value. The intermediate values are never seen by observers.

### Example
```kotlin
val state: StateFlow<UiState> = repo.flow.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), UiState.Loading)
```

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/livedata>
- <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>
- <https://developer.android.com/topic/libraries/architecture>

---

## Navigation 3 (Nav3) 🟢

**In one line:** Nav3 is Compose-first navigation: you own a typed back stack as state and NavDisplay renders entries.

### 🏗️ How it works internally
- Verified API concepts: NavKey, NavBackStack as SnapshotStateList, rememberNavBackStack, NavDisplay, entryProvider, NavEntry.
- Nav3 is stable since Nov 2025 and recommended for new Compose apps in this guide baseline.
- Why rebuilt: Nav2 owned an opaque controller stack that fought Compose state hoisting, adaptive/multi-pane, and typed routes.
- Entry decorators provide lifecycle, saved state, ViewModel scoping, and state retention per entry.
- Scene strategies can render multiple destinations for adaptive layouts; deep links should parse URI into typed keys.

### Example
```kotlin
val backStack = rememberNavBackStack(Home)
val entries = backStack.rememberDecoratedEntries { key -> NavEntry(key) { Screen(key) } }
NavDisplay(entries = entries, onBack = { backStack.removeLastOrNull() })
```

> 🟡 *Verify against the current Nav3 release notes.*

### 📚 References
- <https://developer.android.com/guide/navigation/navigation-3>
- <https://github.com/android/nav3-recipes>
- <https://developer.android.com/jetpack/androidx/releases/navigation3>
- <https://developer.android.com/topic/libraries/architecture>

---

## Navigation 2 (`NavController`/`NavHost`) 🔵

**In one line:** Nav2 is legacy-but-everywhere: graphs, NavController-owned back stack, deep links, typed routes, and entry scopes.

### 🏗️ How it works internally
- NavController owns a deque of NavBackStackEntry objects with Lifecycle, SavedStateRegistry, and ViewModelStore.
- NavHost renders current destination; FragmentNavigator uses FragmentTransactions; Compose navigator invokes composables.
- 2.8+ typed routes with @Serializable reduce string-route bugs; SafeArgs remains common in XML Fragment graphs.
- Nested graphs, multiple bottom-nav back stacks, popUpTo/inclusive/launchSingleTop/restoreState are powerful and easy to misuse.
- Migration Nav2→Nav3: controller.navigate becomes list mutation; route string becomes NavKey; NavHost becomes NavDisplay.

### Nav2 → Nav3 migration of the same screen, side by side

**Screen:** a Profile detail screen that navigates to Edit Profile.

```kotlin
// ===== Nav2 =====

// 1. Define route (Nav2 2.8+ typed route)
@Serializable data class Profile(val userId: String)
@Serializable data class EditProfile(val userId: String)

// 2. NavGraph in NavHost
@Composable fun AppNav() {
    val navController = rememberNavController()
    NavHost(navController, startDestination = Profile("")) {
        composable<Profile> { entry ->
            val args = entry.toRoute<Profile>()
            ProfileScreen(
                userId = args.userId,
                onEdit = { navController.navigate(EditProfile(args.userId)) }
            )
        }
        composable<EditProfile> { entry ->
            val args = entry.toRoute<EditProfile>()
            EditProfileScreen(
                userId = args.userId,
                onDone = { navController.popBackStack() }
            )
        }
    }
}

// ===== Nav3 =====

// 1. Define NavKeys (same serializable data classes — migration-friendly)
@Serializable data class Profile(val userId: String)
@Serializable data class EditProfile(val userId: String)

// 2. App owns the back stack; NavDisplay renders entries
@Composable fun AppNav() {
    val backStack = rememberNavBackStack(Profile("default"))

    val entries = backStack.rememberDecoratedEntries { key ->
        NavEntry(key) {
            when (key) {
                is Profile -> ProfileScreen(
                    userId = key.userId,
                    onEdit = { backStack.add(EditProfile(key.userId)) }   // ← list mutation
                )
                is EditProfile -> EditProfileScreen(
                    userId = key.userId,
                    onDone = { backStack.removeLastOrNull() }
                )
            }
        }
    }

    NavDisplay(entries = entries, onBack = { backStack.removeLastOrNull() })
}
```

> 🟡 *Verify against the current Nav3 release notes.*

**Key differences:**

| | Nav2 | Nav3 |
|---|---|---|
| Stack owner | `NavController` (opaque) | `SnapshotStateList<NavKey>` (app-owned) |
| Navigate | `navController.navigate(route)` | `backStack.add(key)` |
| Back | `navController.popBackStack()` | `backStack.removeLastOrNull()` |
| Rendering | `NavHost` implicit | `NavDisplay(entries, onBack)` explicit |
| Entry lifecycle | implicit from NavController | `rememberDecoratedEntries` |
| ViewModel scope | `NavBackStackEntry` | entry decorator/scope via `rememberDecoratedEntries` |
| Migration risk | built-in invariants | app owns duplicate/empty-stack invariants |

### Example
```kotlin
navController.navigate(Profile(id)) { launchSingleTop = true; restoreState = true; popUpTo(start) { saveState = true } }
```

### 📚 References
- <https://developer.android.com/guide/navigation>
- <https://developer.android.com/guide/navigation/use-graph/navigate>
- <https://developer.android.com/topic/libraries/architecture>

---

## Predictive back

**In one line:** Predictive back is a progress-driven system gesture; onBackPressed is dead for modern targets.

### 🏗️ How it works internally
- targetSdk 36 makes predictive back behavior mandatory in this guide baseline.
- OnBackInvokedCallback is the platform callback; OnBackPressedDispatcher bridges lifecycle-aware AndroidX callbacks.
- Compose BackHandler handles simple back; PredictiveBackHandler handles progress/cancel/commit animations.
- Back follows user history; Up follows app hierarchy and may need TaskStackBuilder synthetic parents.
- Callbacks must be ordered and cancellable; progress-driven animation must handle cancellation.

### Example
```kotlin
BackHandler(enabled = hasUnsavedChanges) { showDiscardDialog = true }
```

### 📚 References
- <https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture>
- <https://developer.android.com/reference/android/window/OnBackInvokedCallback>
- <https://developer.android.com/topic/libraries/architecture>

---

## Results and deep-link task stacks

**In one line:** Activity/Fragment results, deep links, and notifications are navigation mechanisms with process-death and task semantics.

### 🏗️ How it works internally
- ActivityResultRegistry maps stable launcher keys to callbacks and pending results, replacing request-code collisions and process-death unsafe onActivityResult.
- Fragment setFragmentResult delivers keyed Bundles to STARTED listeners.
- TaskStackBuilder creates synthetic back stacks for notifications/deep links so Up has a parent path.
- Deep-link cold start must parse URI, validate auth, create typed keys, and build the desired stack.
- PendingIntent equality ignores extras; requestCode/action/data choices decide notification correctness.

### Example
```kotlin
val pi = TaskStackBuilder.create(this).addNextIntentWithParentStack(intent).getPendingIntent(1, PendingIntent.FLAG_IMMUTABLE)!!
```

### 📚 References
- <https://developer.android.com/training/basics/intents/result>
- <https://developer.android.com/develop/ui/views/notifications/navigation>
- <https://developer.android.com/topic/libraries/architecture>

---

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

