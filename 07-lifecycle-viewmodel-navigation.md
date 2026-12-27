# 07 · Lifecycle, ViewModel, Navigation & Process Death

> A screen on Android is temporary. Turning the phone replaces it, and running short of memory removes the whole app behind the user's back. This chapter is about putting each piece of state where it will still be there when the screen comes back, and stopping each piece of work when nobody can see it.

You need the lifecycle methods and the tap-to-first-screen story from chapter 06, and `launch`, `Flow` and `StateFlow` from chapter 03. You do not need chapter 04. The examples show their screens with a few lines of Compose, and the words you need are explained just below.

1. **Start here:** [a note that disappears](#-beginner-mental-model--60-second-intuition), three times, for three different reasons.
2. **Keeping state:** [Configuration changes](#configuration-changes) · [ViewModel](#viewmodel-internals) · [`SavedStateHandle`](#savedstatehandle--process-death)
3. **Stopping work:** [Lifecycle-aware components](#lifecycle-aware-components) · [`repeatOnLifecycle`](#repeatonlifecycle--lifecycle-aware-collection)
4. **Moving between screens:** [Activity Result APIs](#activity-result-apis) · [Navigation 3](#navigation-3-) · [Navigation 2](#navigation-2-) · [Deep links](#deep-links--synthetic-back-stacks) · [Predictive back](#predictive-back)
5. **Older apps:** [LiveData](#livedata-)
6. **Test yourself:** [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do parts 1 to 3, then Navigation 3 and predictive back, reading subsections 1 to 3 of each section, and then the exercises. Read Navigation 2 and LiveData when you meet an app that uses them, which will probably be your first job. Subsections 4 and 5 explain the design and the internals.

Checked in December 2026 against Lifecycle 2.11.1, Activity 1.13.1, Navigation 3 1.2.2, Navigation 2 2.10.2 and Android 17 (API 37). Commands containing `| grep` run as written on macOS and Linux; on Windows, put everything after `adb shell` in double quotes so that `grep` runs on the phone.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### A few words of Compose first

The screens in this chapter are drawn with Compose. Chapter 04 teaches it properly; here you need only this much.

- A **composable** is a function marked `@Composable` that describes part of a screen. `setContent { … }` puts one in an Activity's window.
- `mutableStateOf("")` makes a box around a value. When the value in the box changes, Compose runs the composables that read it again, and the screen shows the new value. Running again is called **recomposition**.
- `var text by mutableStateOf("")` lets you write `text` instead of `box.value`.
- Because a composable runs many times, an ordinary variable inside it starts afresh each time. `remember { … }` keeps a value between runs, for as long as that part of the screen exists. `rememberSaveable { … }` keeps it for longer, as you will see in Step 2.

### The bug: a note that disappears

```kotlin
class NoteActivity : ComponentActivity() {
    private var text by mutableStateOf("")

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            TextField(value = text, onValueChange = { text = it })
        }
    }
}
```

Type "Buy milk". Turn the phone on its side. The field is empty.

Nothing crashed. Android created a **new** `NoteActivity` object, and the new object has a new box with an empty `text`. It did so because a different shape of screen may need different layouts, and starting again is the safest way to load the right ones. A change like this (rotation, dark mode, language, window size) is called a **configuration change**.

### Step 1: something that outlives the Activity

The text must live in an object that is not replaced. Android provides one:

```kotlin
class NoteViewModel : ViewModel() {
    var text by mutableStateOf("")
}

class NoteActivity : ComponentActivity() {
    private val viewModel: NoteViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            TextField(value = viewModel.text, onValueChange = { viewModel.text = it })
        }
    }
}
```

The first time, `by viewModels()` creates a `NoteViewModel`. After a rotation, the new Activity asks for one and receives **the same object**. Rotate as often as you like; "Buy milk" stays.

A `ViewModel` is not magic. When the old Activity is about to be replaced, Android passes a small box of objects from it to the new one, inside your app's memory. The `ViewModel` is in the box.

### Step 2: when the whole app disappears

Now type "Buy milk", press Home, and run:

```bash
adb shell am kill com.example.notes
```

This is what Android does when it needs memory for another app. Open your app again from Recents. The field is empty again.

The kill removed the **process**, and with it every object in memory, including the box. This is **process death**. The user does not know it happened. They left for ten minutes, came back, and your app forgot their note.

What survives is a small note that the *system* keeps for you, in its own process. A `SavedStateHandle` is a map that is written into that note:

```kotlin
class NoteViewModel(private val saved: SavedStateHandle) : ViewModel() {
    val text: StateFlow<String> = saved.getStateFlow("text", "")

    fun onTextChange(new: String) {
        saved["text"] = new
    }
}
```

Inside `setContent`, read it with `val text by viewModel.text.collectAsStateWithLifecycle()`, which turns a `StateFlow` into a value that Compose watches, and pass `viewModel::onTextChange` to the field. Type, press Home, kill, return: the text is there. (`rememberSaveable` writes into the same note from inside a composable. Use it for state that only the UI cares about, such as whether a section is open.)

The note must be small. It is for "which screen, which item, what was typed", not for a downloaded list.

### Step 3: when the user closes the app

Swipe the app away in Recents and open it again. Empty, and this time the system is right: the user *closed* it, so Android threw its note away too. If a note should still be there tomorrow, it belongs in a database or a file (chapter 11).

So there are three places, and each survives more than the one before:

| What the user does | What Android destroys | What survives automatically | What you must use to keep state |
|---|---|---|---|
| **Rotates the phone, switches to dark mode, resizes the window** | The Activity, its views, and `remember` state | `ViewModel`, the saved note, disk | `ViewModel` for screen data and running work; `rememberSaveable` for small UI state |
| **Leaves the app; Android ends the process; the user returns from Recents** | Everything in memory: every `ViewModel`, singleton and coroutine | The saved note (`SavedStateHandle`, `rememberSaveable`) and disk | `SavedStateHandle` for ids, search text, the selected tab; `Room` or `DataStore` for drafts and user data |
| **Swipes the app away in Recents, or the screen calls `finish()`** | The screen **and** its saved note. After a swipe, usually the process too | Disk and server | `Room`, `DataStore` or your server |

(On Android 12 and later, Back on your app's first screen only moves the app to the background, so it belongs in the second row.)

```mermaid
flowchart LR
VM[ViewModel] -->|rotation: yes| NewUI[New screen]
VM -->|process death: no| Gone[Memory gone]
SSH[SavedStateHandle / rememberSaveable] -->|rotation and process death: yes| NewUI
Disk[Room / DataStore / files] -->|always: yes| NewUI
```

### Step 4: stop when nobody is looking

State has to stay. Work has to stop. This shows a position on a map:

```kotlin
lifecycleScope.launch {
    viewModel.location.collect { showOnMap(it) }
}
```

Press Home. The Activity is not destroyed, only hidden, so the coroutine keeps going. GPS stays on in the user's pocket and nobody sees the map. The fix is to run the collection only while the screen is visible:

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {      // visible
        viewModel.location.collect { showOnMap(it) }
    }
}
```

The block is cancelled when the screen is hidden and starts afresh when it returns. In Compose, `collectAsStateWithLifecycle()` does the same.

### Step 5: more than one screen

Opening a note from a list puts the note *on top of* the list, and Back takes it off. That pile is the **back stack**. In Compose it can be an ordinary list:

```kotlin
// A list that Compose watches, like mutableStateOf, but for several values.
val backStack = remember { mutableStateListOf<Any>(NoteList) }

backStack.add(NoteDetail(id = 7))     // open
backStack.removeLastOrNull()          // back
```

This plain list has the weakness from Step 1: `remember` loses it when the Activity is replaced. A navigation library supplies a list that is saved in the same small note, draws whatever is on top, and can give each entry its own `ViewModel`, removed when the entry is popped.

### The whole model

| You saw | Its name | What to read for more |
|---|---|---|
| A new Activity after rotation | configuration change | [Configuration changes](#configuration-changes) |
| The object that is handed over | `ViewModel` | [ViewModel](#viewmodel-internals) |
| The small note the system keeps | saved instance state | [`SavedStateHandle`](#savedstatehandle--process-death) |
| Work that stops when hidden | lifecycle-aware collection | [`repeatOnLifecycle`](#repeatonlifecycle--lifecycle-aware-collection) |
| The pile of screens | back stack | [Navigation 3](#navigation-3-) |

---

## Configuration changes

### 1 · In one line
When the phone's settings change (its rotation, language, dark mode or window size), Android normally throws your Activity away and creates a new one that fits.

### 2 · The problem it solves
Your screen is showing white backgrounds, English text and a one-column layout. The user turns the phone and switches to dark mode. Every one of those is now wrong. They were all chosen from resource folders such as `values-night/` and `layout-land/` when the screen was created.

Android cannot fix your screen in place. It does not know which of your variables came from a resource, or were calculated from one. The only method that is right for every app, without its help, is to start again: discard the Activity and let your code build a new one with the new settings.

The price is that everything you kept *in* the Activity is lost, as in the opening example. The benefit is less obvious. Rotation happens so often that a screen which cannot be rebuilt shows its bug on the first day, instead of on a customer's phone.

You can refuse the recreation with `android:configChanges` in the manifest. It looks like a fix. The example shows why it usually is not.

### 3 · Example
First the tempting manifest setting, then the approach that works: let the Activity be recreated, keep the state outside it, and choose the layout from the current width.

```kotlin
// ❌ The manifest "fix" that hides the bug instead of solving it.
//
// <activity android:name=".EditorActivity"
//     android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout|keyboardHidden" />
//
// Rotation stops recreating the Activity, so the lost-draft bug disappears in
// QA. It is still there for: font scale, locale, dark mode, density, and —
// the one that actually reaches users — background process death. And the
// already-inflated layout keeps values from `layout-land/` or `values-sw600dp/`
// that no longer apply.

// ✅ Let recreation happen; make the screen cheap and correct to rebuild.
class EditorActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            // LocalConfiguration is Compose's way to read the current settings. Whatever
            // reads it runs again when they change, so this is right after a recreation
            // AND after a resize in place (drag-to-resize, unfolding, multi-window).
            val widthDp = LocalConfiguration.current.screenWidthDp
            val twoPane = widthDp >= 600

            // ViewModel survives the recreation (non-config instance);
            // the draft text survives process death (SavedStateHandle).
            EditorScreen(twoPane = twoPane, viewModel = viewModel())
        }
    }
}
```

For production adaptive layouts prefer the window-size-class / `currentWindowAdaptiveInfo()` APIs over raw `screenWidthDp`; see [05 · Compose UI performance & adaptive](05-compose-ui-performance-and-adaptive.md).

### 4 · Why it was designed this way
The design is a deliberate **forcing function**. Because recreation happens constantly on real devices, any state your screen cannot rebuild breaks visibly and immediately in development, rather than silently at 3 % of sessions in production. Rotation is the cheap, frequent rehearsal for the expensive, rare event: **process death**. An app that survives rotation by hoisting state into `ViewModel` + `SavedStateHandle` gets most of process-death survival for free.

`android:configChanges` exists for the narrow case where recreation is genuinely too expensive to be correct — a live camera preview, an active video decode session, a game holding GL state. It was never intended as a rotation-bug fix, which is why the docs describe it as a last resort.

### 5 · 🏗️ How it works internally
- Each config axis has a bit in `ActivityInfo.CONFIG_*` (`CONFIG_ORIENTATION`, `CONFIG_SCREEN_SIZE`, `CONFIG_FONT_SCALE`, `CONFIG_UI_MODE`, `CONFIG_LOCALE`, `CONFIG_DENSITY`, `CONFIG_LAYOUT_DIRECTION`, …). `android:configChanges` is a bitmask of the axes you claim to handle.
- The system diffs old and new `Configuration` (`Configuration.diff()`), masks out the bits you declared, and if anything remains it schedules a **relaunch**: `ActivityThread.handleRelaunchActivity` performs `handleDestroyActivity` followed by `handleLaunchActivity` reusing the same `ActivityClientRecord`.
- Two payloads cross that gap, and they are completely different mechanisms:
  1. **`NonConfigurationInstances`** — a plain object reference stored on the `ActivityClientRecord` in *your process*. The platform wrapper carries the Activity's retained value; AndroidX's retained wrapper includes the `ViewModelStore`, through which modern `FragmentManager` non-config state is retained. No serialization or Binder boundary is involved.
  2. **The `Bundle`** from `onSaveInstanceState`. During a relaunch it too is handed over inside your process. When the Activity is *stopped*, for example because the user pressed Home, a copy is parcelled over Binder into `system_server`: serialized, size-limited, and able to survive the process.
- `androidx.activity.ComponentActivity` makes `onRetainNonConfigurationInstance()` **final** — it packs the `ViewModelStore` into its own `NonConfigurationInstances` and delegates to the app-overridable `onRetainCustomNonConfigurationInstance()` 🔵. Activity-scoped ViewModels are a safe API over this handoff; custom `ViewModelStoreOwner`s are responsible for their own retention.
- `isChangingConfigurations()` reads a flag set by `ActivityThread` before the relaunch. It is how `ComponentActivity` decides whether `onDestroy` should clear the `ViewModelStore` or hand it over.
- With `android:configChanges` matching, no relaunch happens: you get `onConfigurationChanged(newConfig)` with the **whole** new `Configuration` (not a delta), and `onSaveInstanceState` is not called for that change. Already-inflated Views keep their old resource values until you re-resolve them yourself. Compose is much better positioned here because `LocalConfiguration` is a composition local — recomposition re-reads everything derived from it.
- **Android 17 recreates less often.** From API 37 the system no longer recreates an Activity by default when only the keyboard, the keyboard's availability, the navigation method, the touchscreen or the colour mode changes, or when the device enters or leaves desk mode. The Activity stays and gets `onConfigurationChanged()`, as if you had declared those axes yourself. If a screen depends on a full restart to load the right resources, list the changes in `android:recreateOnConfigChanges="keyboard|navigation"` on that `<activity>`. Rotation, window size, language, dark mode and font size still recreate it.
- **API 36 / Android 16 behaviour change.** For apps targeting SDK 36, on displays whose smallest width is **≥ 600 dp**, orientation, resizability and aspect-ratio restrictions are ignored by default. A temporary compatibility opt-out can be declared under `<activity>` or `<application>` as `<property android:name="android.window.PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY" android:value="true" />`. The documentation explicitly warns that this property does **not** lock display orientation or prevent rotation. For apps targeting API 37, the opt-out is unavailable.

### 6 · ⚠️ Caveats & gotchas
- **`android:configChanges` does not re-resolve resources.** Anything already inflated keeps its old values. You must re-read dimens, strings, drawables and re-run layout logic in `onConfigurationChanged` by hand.
- **`orientation` without `screenSize` is a no-op on every modern device.** Since API 13 a rotation also changes the screen size, so the un-declared `CONFIG_SCREEN_SIZE` bit still forces the relaunch.
- **With `configChanges`, `onSaveInstanceState` is not called for that change** — so a team that "fixed rotation" this way often has *zero* saved-state coverage, and process death loses everything.
- **`android:screenOrientation="portrait"` is not reliable at `sw ≥ 600dp` on targetSdk 36.** It is ignored by default; the temporary compatibility property above still does not guarantee a hard orientation lock. Layout math, aspect-ratio assumptions and camera preview rotation must adapt.
- **The keyboard may not come back after a rotation.** From Android 17, for all apps, the system no longer restores the keyboard's visibility after a configuration change that the app does not handle itself. If the screen needs it, set `android:windowSoftInputMode="stateAlwaysVisible"` or request it in `onCreate()`.
- **Font scale reaches 200 %** and, since API 34, scales non-linearly — large `sp` text grows proportionally less than small text. Fixed-height rows clip.
- **`AppCompatDelegate.setDefaultNightMode()` can recreate started activities** when the effective mode changes, unless the relevant configuration is handled in place.
- **The `Application` object is not recreated** — only Activities. State parked in a custom `Application` survives rotation and hides bugs that process death will expose.
- **View state restore requires stable `android:id`s.** A view without an id, or with an id that changed between layouts, silently loses its saved state.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "`configChanges` prevents state loss" | It prevents *recreation*. Process death still wipes the heap, and that is the case that actually loses user data in production. |
| "Rotation is the configuration change" | It is one of many: font scale, locale, dark mode, density, keyboard availability, layout direction, multi-window resize, foldable posture. Testing only rotation tests one bit of a bitmask. |
| "Android saves the ViewModel across rotation" | Nothing is saved. The `ViewModelStore` reference is handed from the dying Activity to its replacement through `ActivityThread` inside the same process. |
| "`onConfigurationChanged` gives me what changed" | It gives you the complete new `Configuration`. Diffing is your job (`Configuration.diff()` / `updateFrom`). |
| "`configChanges` is a performance optimisation" | You trade one Activity recreation for owning re-layout correctness on every axis, forever. It is almost always a net loss. |
| "Locking orientation avoids the whole problem" | The request is ignored by default at targetSdk 36 on large screens and is never relevant to font scale, locale or dark mode. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Default recreation | Resources always correct; rotation rehearses reconstruction daily | Activity + view-tree teardown and re-inflation add main-thread work whose cost varies with hierarchy, device and caches |
| `android:configChanges` | Avoids teardown for camera/GL/video sessions where recreation is genuinely unaffordable | You own every resource axis you declared; bugs are silent and only visible on the device configuration you did not test |
| Compose + recreation | `LocalConfiguration` and remembered state make rebuild cheap; `rememberSaveable` covers the Bundle path | Recomposition is not free either — a badly-keyed `remember` re-runs expensive work on every config change |
| `isChangingConfigurations()` | Cleanly separates "recreating" from "really finishing" for one-shot cleanup | Returns `false` during process death (nothing runs at all), so it can never be your only cleanup hook |
| Adaptive layout instead of locks | Works on foldables, tablets, desktop windowing, and satisfies API 36 | Two or more layout paths to design, test and maintain |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| Ordinary screen losing state on rotation | Hoist to `ViewModel` + `SavedStateHandle`; let it recreate | Never reach for `configChanges` here — it hides the process-death bug |
| Live camera preview, GL/game surface, active video decode | `android:configChanges` for the axes you truly handle, and re-resolve resources manually | The session can be cheaply rebuilt → prefer recreation |
| "The app must stay portrait" | Design an adaptive layout; assume the request can be ignored at `sw ≥ 600dp` on targetSdk 36 | A genuinely fixed-orientation experience (a viewfinder) → still handle rotation and resizing |
| Expensive object rebuilt on every recreation | `ViewModel`, or a DI-scoped singleton | The object is a `View`/`Context` holder → it must not survive; rebuild it |
| Detecting "the user is really leaving" | `isFinishing` in `onDestroy` (not merely `!isChangingConfigurations`, which is also true when the system destroys the Activity to rebuild it later) | You need durability → save as the user edits, because nothing runs on `SIGKILL` |
| Verifying config coverage | Cycle font scale, locale, night mode, density and window size in CI | Only rotating → you are testing one bit of the mask |

### 10 · 🔍 How to observe it
```bash
# Drive each axis independently — rotation alone proves almost nothing
adb shell settings put system font_scale 1.30
adb shell cmd uimode night yes
adb shell wm density 560            # reset with: adb shell wm density reset
adb shell wm size 1600x2560         # reset with: adb shell wm size reset

# What the system thinks the current configuration is, per task
adb shell dumpsys activity activities | grep -E "mConfiguration|overrideConfig"
```

Developer options → **Don't keep activities** destroys each Activity as soon as it stops, so returning to the app exercises the full `savedInstanceState` restore path (and clears the `ViewModelStore`) while the process — and therefore your DI graph and in-memory caches — stays alive.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/resources/runtime-changes>
- <https://developer.android.com/about/versions/16/behavior-changes-all>
- <https://developer.android.com/about/versions/16/behavior-changes-16>
- <https://developer.android.com/about/versions/17/behavior-changes-17>
- <https://developer.android.com/develop/adaptive-apps/guides/app-orientation-aspect-ratio-resizability>
- <https://developer.android.com/guide/practices/device-compatibility-mode>
- <https://developer.android.com/topic/libraries/architecture/saving-states>
- <https://developer.android.com/reference/android/app/Activity>

---

## ViewModel internals

### 1 · In one line
A `ViewModel` holds a screen's data and running work, and stays alive while the Activity is replaced. How long it lives depends on one thing only: which **owner** you asked for it.

### 2 · The problem it solves
A screen loads an order from the network. The user rotates the phone while it is loading. Without help, the first request is wasted, a second one starts, and the first may still finish and try to update a screen that no longer exists.

You need two things: a place for the data that is not replaced with the Activity, and a point at which running work is cancelled because the user has really left. Before 2017 Android offered only a method for passing one object along by hand (`onRetainNonConfigurationInstance()`). People passed the Activity itself by accident, which kept the dead screen in memory, and there was nowhere to cancel. Fragments had a separate switch, `setRetainInstance(true)`, with problems of its own, and Loaders (`LoaderManager`, `AsyncTaskLoader`) solved keeping and cancelling but tied both to database cursors.

A `ViewModel` is those two things together:

- it is kept in a **`ViewModelStore`**, a map that is handed from the old Activity to the new one;
- it has a **`viewModelScope`**, in which you launch coroutines, and which is cancelled when the store is cleared;
- and `onCleared()` is called at that moment.

"The user has really left" depends on the owner. A ViewModel that belongs to the Activity is cleared when the Activity finishes. One that belongs to a single entry on the back stack is cleared when that entry is popped.

### 3 · Example
An order screen. The `Factory` tells Android how to build a ViewModel whose constructor needs something; libraries such as Hilt (chapter 10) write it for you. `stateIn` turns the repository's cold flow into a `StateFlow` that several collectors share, and `WhileSubscribed(5_000)` keeps it running for five seconds after the last one leaves, long enough for a rotation. The order's id arrives through the `SavedStateHandle`, which is filled from the Activity's extras or, with Navigation 2, from the route. Navigation 3 passes it directly, as its own example shows.

```kotlin
class OrderDetailViewModel(
    private val repository: OrderRepository,
    private val savedState: SavedStateHandle,
) : ViewModel() {

    // Comes from the arguments on first creation, and from the restored Bundle after
    // process death. Either way the handle is filled before the constructor runs,
    // so reading it in an initialiser is safe.
    private val orderId: String = checkNotNull(savedState["orderId"]) {
        "OrderDetailViewModel requires an 'orderId' argument"
    }

    val ui: StateFlow<OrderUi> = repository.observeOrder(orderId)
        .map { order -> OrderUi.Loaded(order) }
        .stateIn(
            scope = viewModelScope,
            // 5 s grace: a rotation unsubscribes and resubscribes within a frame,
            // and must not tear down and restart the upstream query.
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = OrderUi.Loading,
        )

    override fun onCleared() {
        // viewModelScope is ALREADY cancelled here: clear() closes registered
        // Closeables before calling onCleared(). Synchronous cleanup only —
        // and remember this never runs on process death.
        repository.releaseCacheLock(orderId)
    }

    companion object {
        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                val app = this[ViewModelProvider.AndroidViewModelFactory.APPLICATION_KEY] as OrdersApp
                OrderDetailViewModel(
                    repository = app.orderRepository,
                    savedState = createSavedStateHandle(),
                )
            }
        }
    }
}

// Call site — the owner passed here is the ONLY thing that sets the lifetime.
@Composable
fun OrderDetailRoute() {
    val viewModel: OrderDetailViewModel = viewModel(factory = OrderDetailViewModel.Factory)
    val ui by viewModel.ui.collectAsStateWithLifecycle()
    OrderDetailScreen(ui)
}
```

### 4 · Why it was designed this way
- **A map, not a field.** Making the retained payload a keyed store rather than a single object lets several independent features retain state on one Activity, lets libraries register their own entries, and gives a single choke point for teardown (`clear()`).
- **The owner *is* the scope.** There is deliberately no `@ScreenScoped` annotation, no lifetime parameter. `ViewModelProvider(owner)` and nothing else decides the lifetime, which makes the lifetime greppable at the call site.
- **`viewModelScope` is bundled** because the historical failure was never "state was lost", it was "work outlived the screen". Tying a `SupervisorJob` to `clear()` makes structured cancellation the default rather than an opt-in.
- **`CreationExtras` replaced constructor guesswork.** The old `AbstractSavedStateViewModelFactory` had to know the owner, its saved-state registry, and default args up front. `CreationExtras` is a typed key/value map passed *through* the provider, so `createSavedStateHandle()` and `APPLICATION_KEY` work from a plain lambda and DI frameworks can add their own keys.

### 5 · 🏗️ How it works internally
- The current `ViewModelStore` wraps a `MutableMap<Any?, ViewModel>`; `ViewModelProvider` normally supplies `String` keys. `clear()` snapshots and empties the map first, then calls internal `ViewModel.clear()` on each snapshot value.
- `ViewModel.clear()` **closes all registered `Closeable`s first, then calls `onCleared()`**. `viewModelScope` is registered as one of those closeables, so by the time your `onCleared()` body runs the scope is already cancelled — launching a coroutine there is a silent no-op.
- `viewModelScope` is a `CloseableCoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)`, created lazily and cached. `SupervisorJob` means one failing child does not cancel its siblings; `Main.immediate` means work launched from the main thread starts synchronously rather than being posted.
- `ViewModelProvider(owner)[VM::class]` builds the key `"androidx.lifecycle.ViewModelProvider.DefaultKey:" + canonicalName`. Two ViewModels of the same class in one owner therefore need an explicit key: `provider["left", VM::class.java]`.
- `CreationExtras` well-known keys: `APPLICATION_KEY`, `SAVED_STATE_REGISTRY_OWNER_KEY`, `VIEW_MODEL_STORE_OWNER_KEY`, `DEFAULT_ARGS_KEY`, `VIEW_MODEL_KEY`. `CreationExtras.createSavedStateHandle()` builds the handle from the registry owner plus default args.
- Who implements `ViewModelStoreOwner`: `ComponentActivity`, `Fragment`, `NavBackStackEntry` (Nav2, backed by a `NavControllerViewModel` scoped to the Activity), and — in Nav3 — whatever `rememberViewModelStoreNavEntryDecorator()` provides per entry.
- 🔴 **Why `Context`/`View` in a ViewModel is fatal, not merely untidy.** The ViewModel is *designed* to outlive the Activity instance. One retained `Activity` reference therefore retains that destroyed window, its view tree and its `Resources` for as long as the store lives. More instances accumulate only if code stores additional Activity references. `AndroidViewModel` narrows this to `Application` — leak-safe, but it still couples the class to Android and blocks plain JVM unit tests.

#### `ViewModelStore` across rotation vs across a process kill

**Rotation (configuration change):**
1. The user rotates. The Activity gets `onPause → onStop → onDestroy`, in quick succession.
2. Before `onDestroy`, `ActivityThread.handleRelaunchActivity` calls `retainNonConfigurationInstances()` on the Activity.
3. `ComponentActivity.onRetainNonConfigurationInstance()` packs the `ViewModelStore` into a `NonConfigurationInstances` object.
4. That object is held on the `ActivityClientRecord` inside your process — a strong reference, not GC-able, not serialized.
5. The new Activity instance is created; `getLastNonConfigurationInstance()` returns the retained wrapper.
6. `ViewModelProvider(this)[OrderDetailViewModel::class]` finds the existing instance under the same key — **the same object**, no re-creation, no re-fetch.
7. `isChangingConfigurations()` is `true` for this window, so `onDestroy` skips `viewModelStore.clear()` and `onCleared()` is **not** called.

**Process kill (LMKD, or `adb shell am kill`):**
1. `SIGKILL` delivers no new lifecycle callback. A background Activity normally already received `onPause`/`onStop` and saved state; the kill itself does **not** call `onDestroy`.
2. The `ViewModelStore` was heap memory in that process. It no longer exists.
3. What survives is the `Bundle` from the last `onSaveInstanceState`, held in the `ActivityRecord` inside `system_server`.
4. The user returns; a new process is forked and a new Activity is created with that `Bundle` passed to `onCreate`.
5. `ViewModelProvider(this)[OrderDetailViewModel::class]` finds an **empty** store and constructs a new instance.
6. Every in-flight network call, timer and cache that lived in the old ViewModel is gone. `onCleared()` never ran, so any cleanup you put there never happened.
7. `SavedStateHandle` is populated from the restored `Bundle`, which is the only bridge the new ViewModel has to the old screen's state.

### 6 · ⚠️ Caveats & gotchas
- **`onCleared()` runs with `viewModelScope` already cancelled.** Any `viewModelScope.launch { saveDraft() }` there is dropped without error. Persist on state change, not on teardown.
- **`onCleared()` is not a persistence hook at all** — it never runs on process death, and it never runs during a configuration change.
- **Activity-scoped ViewModels normally clear only when the Activity finishes.** Using `by activityViewModels()` for unrelated screens can retain shared state for the whole Activity lifetime.
- **In a plain `setContent { }`, `LocalViewModelStoreOwner` is the Activity.** Two Compose screens calling `viewModel<SearchViewModel>()` get the *same* instance unless you scope per navigation entry.
- **Same class twice in one owner collides.** A master/detail screen with two `EditorViewModel`s needs explicit keys.
- **`viewModelScope` is `Main.immediate`.** `viewModelScope.launch { heavyParse() }` runs on the main thread; you still need `withContext(Dispatchers.Default)`.
- **`SavedStateHandle` on an Activity-scoped ViewModel** reads the Activity's saved state and the Activity's Intent extras — not the nav arguments of the screen you are looking at. If the Activity is exported, those extras come from any app on the phone, so validate them. (Activity 1.14, in alpha in December 2026, stops copying them in automatically for exported Activities.)
- **A smaller owner than the screen** is available since Lifecycle 2.11: `rememberViewModelStoreOwner()` gives, for example, each page of a pager its own ViewModel, kept through rotation and cleared when that part of the UI is removed.
- 🔴 **Never hold `Context`, `Activity`, `Fragment`, `View`, `Resources`, `NavController`, or a `LifecycleOwner`** in a ViewModel. If you need strings, resolve them in the UI layer or expose resource ids.
- **Hilt:** `@HiltViewModel` + `hiltViewModel()`. Runtime arguments still need `@AssistedInject` or `SavedStateHandle` — the DI graph cannot supply an `orderId`.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "ViewModel survives process death" | It survives a *configuration change*, by object handoff inside one process. `SIGKILL` destroys it with the rest of the heap. |
| "ViewModel is a singleton" | It is one instance **per key per store**. An Activity-scoped and a Fragment-scoped instance of the same class coexist happily and never see each other's state. |
| "`onCleared()` is where you save data" | The scope is dead and the callback is not guaranteed to run. Persist as state changes; treat `onCleared()` as synchronous resource release. |
| "It is called ViewModel because it implements MVVM" | It is a lifetime-scoped state holder. It works identically in MVI, MVP-with-presenter-as-VM, or no pattern at all; it requires neither data binding nor two-way binding. |
| "AndroidViewModel is fine because `Application` cannot leak" | Correct about the leak, wrong about the design: it couples the class to the Android framework and forces Robolectric/instrumentation for tests that would otherwise be plain JUnit. |
| "ViewModel must expose `LiveData`" | It has no opinion. `StateFlow` is the current default; `LiveData` is supported for interop. |
| "Sharing a ViewModel between screens is what `activityViewModels()` is for" | Prefer a **navigation-graph-scoped** or explicitly shared owner. Activity scope lasts until that Activity finishes, not merely until a screen is popped or the app is backgrounded. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Non-config retention | State and in-flight work survive rotation with zero serialization cost — it is a pointer copy | Zero survival across process death; a second, unrelated mechanism (`SavedStateHandle`) is mandatory |
| `viewModelScope` | Structured cancellation tied to teardown; the class of "work outlived the screen" bug disappears | `Main.immediate` by default surprises people into doing CPU work on the UI thread |
| Owner-based scoping | Lifetime is explicit and greppable at the call site | The wrong owner is a *silent* memory-growth bug, not a crash — Activity scope is the usual culprit |
| `CreationExtras` + `viewModelFactory` | Typed construction without reflection; DI-friendly; `createSavedStateHandle()` works from a lambda | More boilerplate than the old default constructor; a factory forgotten at one call site works while the instance already exists and crashes when that call happens to be first |
| `onCleared()` | One deterministic teardown hook for the normal path | Runs with a dead scope, and never on process death — so it can never be the only cleanup |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| Screen UI state and in-flight screen work | `ViewModel` scoped to the screen's owner | The state is user data → also persist it (Room/DataStore/server) |
| State shared by a multi-step flow (checkout, onboarding) | Nav-graph-scoped (Nav2) or a parent-entry owner (Nav3) | The flow is two fragments in one screen → the shared parent Fragment, not the Activity |
| Value that must be right after process death | `SavedStateHandle` inside the ViewModel | It is larger than a few KB → disk, and keep only the id in saved state |
| Needing `Context` for strings/resources | Resolve in the UI layer; expose ids or a sealed `UiText` | You genuinely need app-scoped services → inject the *service*, not the `Context` |
| Work that must finish even if the user leaves | `WorkManager`, or a scope owned by DI | Never `viewModelScope` — it is cancelled by design |
| Two instances of the same ViewModel class on one screen | `ViewModelProvider(owner)["left", VM::class.java]` | You actually wanted one shared instance → check the owner first |

### 10 · 🔍 How to observe it
```kotlin
// Identity tracing answers "same instance or new instance?" in one line of logcat.
class TracedOrderDetailViewModel : ViewModel() {
    init { Log.d("VM", "created ${System.identityHashCode(this)}") }
    override fun onCleared() { Log.d("VM", "cleared ${System.identityHashCode(this)}") }
}
// Rotate  -> "created" once, no "cleared"       (store handed over)
// Back    -> "cleared"                           (owner finished)
// am kill -> "created" with a NEW hash, no "cleared" (process died)
```

```bash
adb shell am kill com.example.app        # simulate LMKD; app must be backgrounded
adb shell dumpsys meminfo com.example.app | grep -E "TOTAL|Objects"
```

In Android Studio's **Memory Profiler**, capture a heap dump after several rotations and filter for `ViewModelStore`: exactly one instance per live owner is correct. Two `ViewModelStore`s reachable from two `Activity` instances means the old Activity is leaking — LeakCanary will name the retaining field.

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/architecture/viewmodel>
- <https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-factories>
- <https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-apis>
- <https://developer.android.com/reference/androidx/lifecycle/ViewModelStore>
- <https://developer.android.com/reference/androidx/lifecycle/viewmodel/CreationExtras>

---

## `SavedStateHandle` & process death

### 1 · In one line
A `SavedStateHandle` is a small map inside your ViewModel that the system stores for you, so that it survives even when your whole process is killed.

### 2 · The problem it solves
The user types a long search, switches to another app for ten minutes, and returns. Android needed the memory, so your process was killed. The user does not know, and expects the search to be there.

The `ViewModel` cannot help, because it was in the memory that was lost. Android does ask for a small `Bundle` of values before the app becomes killable (`onSaveInstanceState`), and gives it back later. But it gives it to the *Activity*, while your state is in the *ViewModel*. Joining the two by hand meant passing the bundle through a factory into a constructor on every screen. Hardly anybody did it, and hardly anybody noticed, because the only thing they tested was rotation, and the `ViewModel` already covered that.

`SavedStateHandle` puts the bundle *inside* the ViewModel. You write `saved["query"] = "compose"`, and after a kill the new ViewModel starts with it.

What to put in: the few values from which the screen can be rebuilt. Not the 20 search results, but the text that finds them again.

### 3 · Example
A search screen in which the query is saved and the results are not. After a kill, the query comes back and the results are loaded again from it. Test it with the commands below the code; there is no other quick way to see this bug.

```kotlin
class SearchViewModel(
    private val repository: SearchRepository,
    private val savedState: SavedStateHandle,
) : ViewModel() {

    // Backed by the same map the SavedStateProvider serialises, so every
    // keystroke is already "saved" as far as the registry is concerned.
    val query: StateFlow<String> = savedState.getStateFlow(KEY_QUERY, "")

    @OptIn(FlowPreview::class, ExperimentalCoroutinesApi::class)
    val results: StateFlow<List<Hit>> = query
        .debounce(300)                                        // wait for a pause in typing
        // For each new query, cancel the old search and start a new one.
        .flatMapLatest { q -> if (q.isBlank()) flowOf(emptyList()) else repository.search(q) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())

    fun onQueryChanged(newQuery: String) {
        savedState[KEY_QUERY] = newQuery
    }

    private companion object { const val KEY_QUERY = "query" }
}

@Composable
fun SearchScreen(viewModel: SearchViewModel) {
    val query by viewModel.query.collectAsStateWithLifecycle()
    // NOT `var query by remember { mutableStateOf("") }` — that survives
    // neither rotation nor process death, and the bug only shows up on the
    // second one, weeks later, as "the app forgot what I typed".
    val results by viewModel.results.collectAsStateWithLifecycle()   // collecting starts the search
    Column {
        TextField(value = query, onValueChange = viewModel::onQueryChanged)
        results.forEach { hit -> Text(hit.title) }
    }
}
```

```bash
# 1. Open the screen and type "android"
# 2. Press Home (the app must be backgrounded — am kill ignores foreground apps)
adb shell am kill com.example.app
# 3. Reopen from Recents
# ✅ the field still reads "android"  -> SavedStateHandle restored it
# ❌ the field is empty               -> the state was ViewModel-only or remember-only
```

**Swiping from Recents is not process death.** It removes the task from the system's `ActivityRecord` list, which *deletes the saved `Bundle`*. The next launch starts a new task, with or without the old process, and `savedState["query"]` is legitimately absent. Testing that way proves nothing about process-death handling — it tests a fresh start.

### 4 · Why it was designed this way
- **Merged into the ViewModel, not parallel to it.** Putting the restored `Bundle` *inside* the `ViewModel` means there is exactly one state holder. The alternative — restore in the Activity and push into the ViewModel — reintroduces the ordering bug it was meant to fix.
- **Deliberately small and `Bundle`-typed.** The state crosses Binder into `system_server`, so the API is restricted to what `Parcel` can carry. Making it look like a general-purpose store would invite `TransactionTooLargeException` in production.
- **Available before normal ViewModel construction.** `ComponentActivity` performs registry restore at the start of `onCreate`, before `super.onCreate`. A ViewModel created through the normal path after `super.onCreate` therefore receives a populated handle before its constructor body. Trying to create it earlier is outside that guarantee.
- **Provider-based, not snapshot-based.** `registerSavedStateProvider(key) { bundle }` is pulled at save time, so nothing is copied until the system actually asks.

### 5 · 🏗️ How it works internally
- `SavedStateRegistryOwner` (every `ComponentActivity`, `Fragment`, `NavBackStackEntry`) holds a `SavedStateRegistryController` wrapping a `SavedStateRegistry`.
- `registry.registerSavedStateProvider(key, provider)` adds to a map; `registry.consumeRestoredStateForKey(key)` returns the restored sub-`Bundle` **once** and removes it.
- Current `SavedStateHandle` internals keep a regular mutable map plus provider and flow caches. At save time its provider first synchronizes mutable flows and nested providers into that map, then emits it as `SavedState` (a `Bundle` on Android); the old two-parallel-`ArrayList` representation is no longer the current implementation.
- `getStateFlow(key, initial)` / `getLiveData(key)` return observables backed by the same map, so `handle["query"] = q` updates every observer.
- The path out: `Bundle` → `Parcel` → Binder transaction → `ActivityRecord` in `system_server`. **The Binder transaction buffer is a fixed ~1 MB per process and shared by every in-flight transaction.** There is no documented safe per-`Bundle` cutoff: even moderate transactions can fail when several are in flight, and an oversized save can surface as `TransactionTooLargeException`.
- Compose: `rememberSaveable` writes into a `SaveableStateRegistry` that `ComponentActivity.setContent` registers as one provider on the Activity's `SavedStateRegistry`. A custom `Saver<T, S>` converts a rich type into something `Bundle`-safe.
- `onSaveInstanceState` **timing changed at API 28**: it is now called *after* `onStop()`; on earlier releases it ran before. Code that assumed "save happens while I'm still visible" behaves differently across that boundary.

#### `SavedStateRegistry` call order, end to end
1. `ComponentActivity.onSaveInstanceState(outState)` moves its lifecycle to `CREATED`, calls `super`, then invokes `SavedStateRegistryController.performSave(outState)` (the framework callback occurs after `onStop` on API 28+).
2. `performSave` calls every registered `SavedStateProvider.saveState()`; each returned state object is inserted into the registry's component bundle.
3. `outState` is parcelled and handed to `system_server`. **The process may be killed at any moment after this.**
4. On restore, `ComponentActivity.onCreate(savedInstanceState)` calls `SavedStateRegistryController.performRestore(savedInstanceState)` before `super.onCreate`, splitting the registry state back into per-key values.
5. Normal ViewModel creation after `super.onCreate` calls the factory. `createSavedStateHandle()` starts from the restored state of step 4 if there is one, and otherwise from the **default args** (`DEFAULT_ARGS_KEY`: Fragment `arguments`, nav args). It uses one or the other. The arguments are not lost after a restore, because they were in the handle when it was saved.
6. The `ViewModel` constructor runs with a fully populated `SavedStateHandle` — which is why reading it in a property initialiser is safe.

#### Survival matrix
| Mechanism | Rotation / config change | Process death, then the same task is reopened | New task (first launch, or after a swipe in Recents) | Correct use |
|---|---|---|---|---|
| Plain field in an Activity/Fragment | ❌ | ❌ | ❌ | Nothing |
| `remember { }` in Compose | ❌ | ❌ | ❌ | Derived/transient UI state |
| `ViewModel` property | ✅ | ❌ | ❌ | In-flight work, derived state, caches |
| `SavedStateHandle` / `rememberSaveable` / `onSaveInstanceState` | ✅ | ✅ | ❌ | Small reconstruction hints: ids, query text, scroll index, wizard step |
| Room / DataStore / files | ✅ | ✅ | ✅ | Durable user and business data |
| Server | ✅ | ✅ | ✅ (and across devices) | The source of truth |

The next table follows one search screen through every way of leaving it.

#### Step-by-Step Dry Run: Rotation vs. Process Death vs. Back Press

Trace a `SearchViewModel` holding both an in-memory `resultsCache: List<Hit>` (ViewModel field) and `savedState["query"] = "compose"` (`SavedStateHandle`):

| Step | Event | `Activity` Instance | `ViewModelStore` (in-process heap) | `SavedStateHandle["query"]` | `system_server` Task `Bundle` | User-Visible Outcome |
|---|---|---|---|---|---|---|
| **1. Initial input** | User types `"compose"`; search completes | `Activity@101` (`RESUMED`) | `Store@A` holds `SearchVM@501` (`resultsCache` = 20 hits) | `"compose"` (in-memory map) | Empty (not yet saved) | 20 results shown on screen |
| **2a. Device rotates** | `onStop` → `onSaveInstanceState` → `onDestroy` (`isChangingConfigurations = true`) → `onCreate` | `Activity@101` destroyed; `Activity@202` created | **Retained!** `Store@A` handed directly to `Activity@202` via `NonConfigurationInstances`; `onCleared()` **not** called | `"compose"` (same `SearchVM@501` instance) | Not updated. The new `Bundle` (`query="compose"`) goes straight to `Activity@202` inside the process | Instant render from `SearchVM@501.resultsCache` with zero network/DB re-query |
| **2b. Background + LMKD Kill** | User presses Home (`onStop` + `performSave`), then OS sends `SIGKILL` (`adb shell am kill`) | Process `PID 4100` killed without `onDestroy` | **Destroyed!** `Store@A` and `SearchVM@501` vanish with the process heap | Gone from app RAM, but preserved in `system_server` | Holds parcelled `Bundle` (`query="compose"`) in `ActivityRecord` | App is in background; user is in another app |
| **2c. Return from Recents after kill** | User selects app in Recents; Zygote forks `PID 5200`; `onCreate(savedInstanceState)` | Fresh `Activity@303` in new process `PID 5200` | Fresh `Store@B` creates new `SearchVM@602` | `performRestore` + `createSavedStateHandle()` pre-populates `"compose"` before constructor body | Handed back to `PID 5200` over Binder | `SearchVM@602` reads `"compose"` immediately and re-queries `repository.search("compose")` |
| **2d. Explicit `finish()`** *(on Android 12+, system Back at the root launcher activity only moves the task to background)* | `finish()` → `onDestroy` (`isChangingConfigurations = false`) | `Activity@303` destroyed | `Store@B.clear()` runs → `viewModelScope` cancelled → `onCleared()` runs | Cleared with `SearchVM@602` | Record removed from `system_server` | Next launch starts clean (`query = ""`) |
| **2e. Swipe away in Recents** | The task is removed; the process is usually killed at once | Gone | Gone. `onCleared()` may or may not run first, so do not rely on it | Gone | Removed | Next launcher tap is a clean start (`query = ""`) |

### 6 · ⚠️ Caveats & gotchas
- **There is no safe per-screen byte ceiling.** The whole saved-state tree — every Fragment, nav entry and `rememberSaveable` value — contributes to a Binder transaction that shares the process's fixed ~1 MB buffer with other in-flight transactions. Keep it small and measure representative worst cases.
- **Only saved-state-compatible values when assigned directly.** Primitives, `String`, arrays, `Parcelable`, `Serializable`, `Binder`. A kotlinx `@Serializable` class is **not** automatically safe for `handle[key] = value`; use `@Parcelize`, an explicit conversion, or the serialization-aware saved-state APIs.
- **No defensive copy.** `savedState["filters"] = mutableListOf(...)` stores the reference; mutating that list later changes what gets saved, with no signal.
- **A text field fed by a flow can lag behind the keyboard.** The typed letter goes to the handle and comes back through a collected `StateFlow`, slightly later, and with some keyboards fast typing then loses letters or moves the cursor. The examples here do it this way to keep the saving visible. In a real app keep the text in a `TextFieldState`; [chapter 05](05-compose-ui-performance-and-adaptive.md) shows how. If you must keep `value`/`onValueChange`, hold the text in `mutableStateOf(savedState["query"] ?: "")` in the ViewModel, and write to both the state and the handle in the same callback.
- **Arguments and your own keys share one namespace.** If a nav argument and a value you save are both called `query`, writing one overwrites the other, and that is what comes back after a restore.
- **`adb shell am force-stop` is the wrong tool.** It behaves like the user pressing "Force stop": it clears the task's saved state and puts the app into the stopped state. Only `am kill` simulates LMKD.
- **"Don't keep activities" is close but not equal.** It destroys Activities on stop, so it exercises the `savedInstanceState` restore path and clears the `ViewModelStore` — but the *process* survives, so DI graphs, singletons and in-memory caches still hold data that would be gone after a real kill.
- **Writing on every keystroke is cheap; saving is not.** Each write is a map put, but the whole map is saved at every configuration change and stop, and parcelled at every stop. A 10 000-character draft goes with it each time the user leaves the app.
- **`SavedStateHandle` in an Activity-scoped ViewModel** reads the Activity's state and Intent extras, not the current screen's arguments.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "Swiping the app away from Recents tests process death" | It deletes the saved `Bundle` too, so you are testing a fresh start. Use `adb shell am kill` after backgrounding. |
| "Process death is rare enough to ignore" | It is the normal end of a backgrounded session on memory-constrained devices. The user never learns it happened; they only see that your app forgot their input. |
| "`SavedStateHandle` and `ViewModel` are alternatives" | They are complements with different survival domains: the ViewModel keeps *work and derived state* alive across rotation, the handle keeps *reconstruction hints* alive across process death. |
| "The Bundle can hold a screen's worth of data" | It crosses Binder through a shared fixed-size buffer. There is no fixed safe per-screen threshold; save reconstruction keys, not loaded content. |
| "The value is written to disk when I call `handle[key] = v`" | Nothing leaves memory until `onSaveInstanceState` runs. A kill before that loses the write. |
| "`rememberSaveable` and `remember` differ only in performance" | `remember` survives neither recreation nor process death. `rememberSaveable` routes through the same registry as `SavedStateHandle`. |
| "If it survives rotation it survives process death" | Rotation is satisfied by the `ViewModel` alone. That is exactly why this bug class ships. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| `SavedStateHandle` in the ViewModel | One state holder, no `Bundle` plumbing at call sites; populated before the constructor body on the normal factory path | Adds saved-state type constraints to a class that is otherwise pure Kotlin |
| `getStateFlow(key, default)` | Observable and saved in one declaration | Every emission is a map write; the whole map is re-parcelled at save time |
| `rememberSaveable` | Restores Compose-local state with no ViewModel | A custom `Saver` per non-trivial type; an unstable identity or key resets or mis-associates state |
| Provider-based save | Nothing is copied until the system asks | Your provider runs on the main thread inside `onSaveInstanceState` — expensive serialization there is jank at exactly the wrong moment |
| Bundle over Binder | Survives the process without any app-managed disk I/O or schema | Shared ~1 MB Binder buffer, no fixed safe per-state threshold, `TransactionTooLargeException`, and no versioning story |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| Search query, filter selection, wizard step, selected tab | `SavedStateHandle` / `rememberSaveable` | It is large or must outlive the task → DataStore |
| The id of the entity on screen | `SavedStateHandle` (it also arrives as the nav arg) | — this is the canonical case |
| Scroll position of a list | `rememberSaveable` via `rememberLazyListState()` | The list is server-paged → restore by item key, not index |
| A half-written message or form | `SavedStateHandle` for the immediate case **and** DataStore/Room for the real one | Losing it is acceptable → handle alone |
| A `Bitmap`, parsed document, or downloaded payload | Never in saved state | → cache on disk and save the file path/id |
| Auth tokens / secrets | Never in saved state (it is parcelled into `system_server` and appears in bug reports) | → Keystore-backed storage; see [18 · Security & privacy](18-security-and-privacy.md) |

### 10 · 🔍 How to observe it
```kotlin
// Measure the Bundle payload as a useful warning signal. Binder adds other
// transaction overhead, and its process-wide buffer is shared.
class DebugSavedStateActivity : ComponentActivity() {
    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        if (BuildConfig.DEBUG) {
            val parcel = Parcel.obtain()
            try {
                parcel.writeBundle(outState)
                Log.d("SavedState", "instance state = ${parcel.dataSize()} bytes")
            } finally {
                parcel.recycle()
            }
        }
    }
}
```

```bash
adb shell am kill com.example.app                 # LMKD simulation (backgrounded app only)
adb shell dumpsys activity activities | grep -E "ActivityRecord|savedState"
adb shell am start -W com.example.app/.MainActivity   # measure the restore path's cost
```

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate>
- <https://developer.android.com/topic/libraries/architecture/saving-states>
- <https://developer.android.com/develop/ui/compose/state-saving>
- <https://developer.android.com/reference/androidx/savedstate/SavedStateRegistry>
- <https://developer.android.com/reference/android/os/TransactionTooLargeException>

---

## Lifecycle-aware components

### 1 · In one line
A lifecycle-aware component is an object that listens to a screen's lifecycle and starts and stops itself, so that the screen does not have to remember to do it.

### 2 · The problem it solves
You write a banner that says "You are offline". It must start listening to the network when the screen becomes visible, and stop when it is hidden. The obvious way is to add two calls to the Activity:

```kotlin
override fun onStart() { super.onStart(); banner.start() }
override fun onStop()  { super.onStop();  banner.stop() }
```

With one component that is fine. With a player, a location listener, a sensor and an analytics library, every screen has a dozen such lines, and three things go wrong:

- **Somebody forgets one**, and the listener stays registered for as long as the app runs.
- **The order is wrong**, and a callback arrives after `onStop` and touches a view that is gone.
- **A component created late**, in the middle of `onResume`, never hears that `onStart` has already happened, so it keeps its own `isStarted` flag.

Turning it round solves all three. The screen offers something to listen to, a `Lifecycle`, and the banner listens. Anything that has one, such as an Activity or a Fragment, is called a **`LifecycleOwner`**.

Fragments make this more than a convenience. A Fragment on the back stack is alive while its view is destroyed, so it has *two* lifecycles, and anything that touches a view must listen to the view's.

### 3 · Example
The banner as an observer. It has no idea which screen it is on. The Fragment adds it with one line, and the only decision left is *which* lifecycle to listen to. (The app needs the `ACCESS_NETWORK_STATE` permission in its manifest; the user is not asked for it.)

```kotlin
// A component that owns a system-callback registration and must never
// outlive the screen that shows it.
class ConnectivityBanner(
    private val connectivityManager: ConnectivityManager,
    private val onStatusChanged: (online: Boolean) -> Unit,
) : DefaultLifecycleObserver {

    private val callback = object : ConnectivityManager.NetworkCallback() {
        // "A network exists" is not "the internet works": a hotel Wi-Fi may want a login.
        // VALIDATED means the system has checked that it really reaches the internet.
        override fun onCapabilitiesChanged(network: Network, caps: NetworkCapabilities) =
            onStatusChanged(caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_VALIDATED))

        override fun onLost(network: Network) = onStatusChanged(false)
    }

    // START/STOP, not CREATE/DESTROY: an invisible screen has no business
    // holding a network callback registration open.
    override fun onStart(owner: LifecycleOwner) {
        // With no network at all, no callback arrives, so begin with "offline".
        if (connectivityManager.activeNetwork == null) onStatusChanged(false)
        connectivityManager.registerDefaultNetworkCallback(callback)
    }

    override fun onStop(owner: LifecycleOwner) {
        connectivityManager.unregisterNetworkCallback(callback)
    }
}

class OrdersFragment : Fragment(R.layout.fragment_orders) {

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?,
    ) {
        val banner = view.findViewById<View>(R.id.offline_banner)

        // viewLifecycleOwner — NOT `this`. When this fragment goes onto the
        // back stack the view is destroyed while the Fragment stays CREATED;
        // registering on `this` keeps the NetworkCallback alive holding a
        // reference to a detached View.
        viewLifecycleOwner.lifecycle.addObserver(
            ConnectivityBanner(
                requireContext().getSystemService(ConnectivityManager::class.java)
            ) { online ->
                // Connectivity callbacks are not guaranteed to run on the main thread.
                banner.post { banner.isVisible = !online }
            }
        )
    }
}
```

### 4 · Why it was designed this way
Three deliberate trade-offs:

- **Two axes (State + Event) instead of one.** A single event stream cannot answer "where am I now?" for a late subscriber. A single state enum cannot express "a transition is happening". Keeping both lets `addObserver` compute the gap and replay upward events, which is what removes the `isStarted` boolean from every library.
- **Main-thread confinement, not thread safety.** Locking every dispatch would slow down the thread that draws the screen and would still not make observers safe — they touch Views. So `LifecycleRegistry` calls `enforceMainThreadIfNeeded` and pushes the problem where it belongs.
- **Push observers, not polling.** Only the registry can enforce that downward dispatch is LIFO (children stop before parents) and upward dispatch is FIFO. A polling design cannot express ordering at all.

### 5 · 🏗️ How it works internally
- `LifecycleRegistry` keeps a `FastSafeIterableMap<LifecycleObserver, ObserverWithState>` — an insertion-ordered linked map explicitly designed to tolerate mutation while it is being iterated, because observers routinely add or remove observers during dispatch.
- Each entry stores **the observer's own current state**, not just the registry's. `addObserver` computes the minimum of registry, preceding-sibling and re-entrant parent state for the newcomer, then loops `Event.upFrom(observerState)` until it catches up. That replay loop is the whole "you can register at any time" guarantee.
- `handleLifecycleEvent(event)` → `moveToState(event.targetState)` → `sync()`. `sync()` walks the map **forward** for upward events and **backward** for downward events, and re-checks after each step (`isSynced()`), so a state change triggered from inside an observer converges instead of interleaving.
- Re-entrancy is guarded by `handlingEvent` and `addingObserverCounter`; nested dispatch is constrained by `parentStates` rather than allowed to advance past the callback currently running.
- **Where events come from.** `ComponentActivity` uses `Activity.registerActivityLifecycleCallbacks` on API 29+, and injects a headless `ReportFragment` on older releases to observe the real Activity callbacks.
- **`Fragment` has two owners.** `Fragment` itself is a `LifecycleOwner` spanning `onAttach`→`onDetach`. `getViewLifecycleOwner()` returns a *separate* registry created in `onCreateView` and driven to `DESTROYED` in `onDestroyView`. A back-stacked Fragment therefore sits at `CREATED` on one owner and `DESTROYED` on the other, simultaneously.
- **`ProcessLifecycleOwner`** is a singleton registry fed by `ActivityLifecycleCallbacks` across the whole process. It counts started and resumed Activities and applies a **700 ms** delay before dispatching `ON_PAUSE`/`ON_STOP`, so an Activity→Activity handoff or a rotation does not momentarily look like "the user left the app". It never dispatches `ON_DESTROY`.

The replay is easiest to believe when you follow one late observer through it. It is walked up one state at a time, so its `onCreate`, `onStart` and `onResume` always run in that order. On the way down, observers are told in the reverse of the order in which they joined.

#### Step-by-Step Dry Run: Late Observer Catch-Up & Teardown in `LifecycleRegistry`

Suppose `OrdersFragment`'s view lifecycle is already at `RESUMED`, and code registers a `ConnectivityBanner` observer late (for example, after an async feature-flag check completes):

| Step | Trigger / Action | `registry.state` | `observer.state` | Event Dispatched to Observer | Why this invariant holds |
|---|---|---|---|---|---|
| **0** | `addObserver(banner)` called while screen is visible | `RESUMED` | `INITIALIZED` (initial state assigned on entry) | *(none yet)* | Every new observer starts at `INITIALIZED` (unless registry is already `DESTROYED`). |
| **1** | Catch-up loop iteration 1 (`Event.upFrom(INITIALIZED)`) | `RESUMED` | `INITIALIZED` → `CREATED` | `ON_CREATE` | `observer.state < targetState`, so registry replays `ON_CREATE`. |
| **2** | Catch-up loop iteration 2 (`Event.upFrom(CREATED)`) | `RESUMED` | `CREATED` → `STARTED` | `ON_START` (`banner` registers network callback) | Observer reaches `STARTED` and acquires its active resource. |
| **3** | Catch-up loop iteration 3 (`Event.upFrom(STARTED)`) | `RESUMED` | `STARTED` → `RESUMED` | `ON_RESUME` | `observer.state == registry.state`; `sync()` converges and exits. |
| **4** | User navigates to detail screen (`Fragment` pushed to back stack) | `RESUMED` → `DESTROYED` (for `viewLifecycleOwner`) | `RESUMED` → `STARTED` → `CREATED` → `DESTROYED` | `ON_PAUSE`, then `ON_STOP` (`banner` unregisters callback), then `ON_DESTROY` | Downward pass walks backward (`Event.downFrom`) step by step; `Fragment` instance stays `CREATED`, but `viewLifecycleOwner` reaches `DESTROYED`. |

### 6 · ⚠️ Caveats & gotchas
- **`viewLifecycleOwner` vs `this` is the single most common Fragment bug.** The symptom is a `NullPointerException` on a view binding, or an observer that fires for a screen the user left three navigations ago.
- **`DESTROYED` is terminal and a registry is not reusable.** An observer added after destruction starts at `DESTROYED` and receives no replayed event; the registry can never move upward again. Custom owners must create a fresh `LifecycleRegistry`, never reset one.
- **`ProcessLifecycleOwner` never reaches `DESTROYED`.** Code that awaits `ON_DESTROY` on it — a `lifecycle.repeatOnLifecycle` cleanup, a `suspendCancellableCoroutine` — waits forever.
- **A foreground service alone does not start `ProcessLifecycleOwner`.** It only counts Activities, so a music app playing in the background reports `CREATED`.
- **`onPause` stopped meaning "the user left" at API 29.** Multi-resume allows several visible Activities to be `RESUMED` at once in multi-window; a dialog over your Activity has never triggered `onStop`.
- **`LifecycleObserver` + `@OnLifecycleEvent` is deprecated** (lifecycle 2.4). It resolved callbacks reflectively or via generated adapters; `DefaultLifecycleObserver` is a plain interface with no reflection and better R8 behaviour.
- **`LifecycleRegistry` throws off the main thread.** For unit tests without a main looper, `LifecycleRegistry.createUnsafe(owner)` skips the check — never ship it.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "An observer registered in `onResume` misses `ON_CREATE`/`ON_START`" | `addObserver` replays upward events until the new observer reaches the owner's current state. Late registration is a supported, first-class case. |
| "`ProcessLifecycleOwner` detects process death" | It detects *foreground*. Process death produces no lifecycle callback at all — the process is simply gone. |
| "`State` and `Event` are two names for the same thing" | `State` is where the owner is (`STARTED`); `Event` is what just happened (`ON_START`). Observers are stored per-state; dispatch happens per-event. |
| "Lifecycle-aware means thread-safe" | The guarantee is about *timing*, not concurrency. Every registry mutation must happen on the main thread. |
| "`onDestroy()` always runs" | It runs on ordinary teardown only. On `SIGKILL` nothing runs, which is why cleanup that matters belongs in `onStop`/`onPause` or on disk. |
| "Fragment lifecycle and view lifecycle are the same, just different accessors" | They are two independent `LifecycleRegistry` instances with different spans. A back-stacked Fragment holds one at `CREATED` and one at `DESTROYED`. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| `DefaultLifecycleObserver` | Every callback defaults to a no-op, so partial implementations are safe; no reflection, R8-friendly | One object + one `FastSafeIterableMap` entry per observer per owner (tens of bytes; irrelevant at UI scale, measurable if you register per list item) |
| Event replay on `addObserver` | Removes the `isStarted` boolean from every library that integrates with a screen | Registration cost is O(states-to-replay), and your `onStart` may run inside someone else's `addObserver` call |
| `viewLifecycleOwner` | Correctly models the Fragment/View lifetime split | A second registry per Fragment, and a permanent API footgun — both owners compile |
| `ProcessLifecycleOwner` | Zero-config app foreground/background signal | 700 ms debounce means you cannot use it for anything time-critical; Activity-count heuristic ignores services |
| `LifecycleRegistry` in a custom owner | Makes custom Views, presenters and tests first-class owners | You own event ordering; driving it wrong produces observers stuck in the wrong state with no error |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| A component holding a system callback (network, sensors, location, player) | `DefaultLifecycleObserver` on `viewLifecycleOwner`, register in `onStart`/release in `onStop` | The resource must outlive the screen → move it behind a repository owned by DI, not by the UI |
| A custom `View` that needs lifecycle | `view.findViewTreeLifecycleOwner()` | The view is in a `RecyclerView` row → use `onAttachedToWindow`/`onDetachedFromWindow`; per-row observers do not scale |
| Global app foreground/background (session tracking, cache warm-up) | `ProcessLifecycleOwner.get().lifecycle` | You need exact background timing or service awareness → `ActivityLifecycleCallbacks` with your own counter |
| Raw event access for logging | `LifecycleEventObserver` with a `when (event)` | Production code → `DefaultLifecycleObserver`; the `when` silently ignores new events |
| Unit-testing an observer | Drive a `LifecycleRegistry` with `handleLifecycleEvent()` | You need real Activity behaviour → `ActivityScenario`/`FragmentScenario` (`moveToState`) |
| Reacting to screen-off | `BroadcastReceiver(ACTION_SCREEN_OFF)` or `PowerManager.isInteractive` | Never lifecycle — the screen turning off does not stop Activities on all devices |

### 10 · 🔍 How to observe it
```kotlin
// Drop-in tracer: attach to any owner and every transition is logged with identity.
class LifecycleTracer(private val tag: String) : DefaultLifecycleObserver {
    override fun onCreate(owner: LifecycleOwner) = log(owner, "onCreate")
    override fun onStart(owner: LifecycleOwner) = log(owner, "onStart")
    override fun onResume(owner: LifecycleOwner) = log(owner, "onResume")
    override fun onPause(owner: LifecycleOwner) = log(owner, "onPause")
    override fun onStop(owner: LifecycleOwner) = log(owner, "onStop")
    override fun onDestroy(owner: LifecycleOwner) = log(owner, "onDestroy")

    private fun log(owner: LifecycleOwner, cb: String) = Unit.also {
        // identityHashCode distinguishes "the same screen recreated" from
        // "a second instance that should not exist".
        Log.d("Lifecycle", "$tag@${System.identityHashCode(owner)} $cb -> ${owner.lifecycle.currentState}")
    }
}
```

```bash
# Which activities the system believes are resumed/stopped right now
adb shell dumpsys activity activities | grep -E "mResumed|mStopped"

# Verbose FragmentManager transactions, including view-lifecycle moves
adb shell setprop log.tag.FragmentManager VERBOSE
```

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/architecture/lifecycle>
- <https://developer.android.com/reference/androidx/lifecycle/LifecycleRegistry>
- <https://developer.android.com/reference/androidx/lifecycle/DefaultLifecycleObserver>
- <https://developer.android.com/reference/androidx/lifecycle/ProcessLifecycleOwner>
- <https://developer.android.com/guide/fragments/lifecycle>
- <https://developer.android.com/guide/components/activities/activity-lifecycle>

---

## `repeatOnLifecycle` & lifecycle-aware collection

### 1 · In one line
`repeatOnLifecycle(STARTED) { … }` runs a block each time the screen becomes visible, and cancels it each time the screen is hidden.

### 2 · The problem it solves
In the opening, a map screen left the GPS on after the user pressed Home. The first tool for this, `launchWhenStarted`, looked right and was not. It *paused* the coroutine while the screen was hidden. But a paused collector is still a subscriber, so whatever was producing the values carried on:

- GPS wrapped in a `callbackFlow` stayed on with the screen off;
- a WebSocket shared with `shareIn(…, SharingStarted.WhileSubscribed())` still had a subscriber, and stayed connected;
- a database query kept its observer registered.

Nothing crashed. The complaint came weeks later, about battery, or as an "excessive wake locks" warning in Play Console. Those functions were deprecated in Lifecycle 2.6.

The difference is one word. `repeatOnLifecycle` does not pause, it **cancels**. Cancelling is the only signal that reaches the producer and lets it switch off. And because something cancelled cannot continue, the block has to run again from the top next time. Hence "repeat".

### 3 · Example
The same screen with the old function and the new one, and then the producer, where you can see the exact line that switches the GPS off.

```kotlin
// ❌ launchWhenStarted (deprecated) — the collector suspends, the producer does not stop.
class LaunchWhenStartedTrackingFragment : Fragment(R.layout.fragment_tracking) {
    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?,
    ) {
        lifecycleScope.launchWhenStarted {
            viewModel.locationFlow.collect { location -> updateMap(location) }
            // Below STARTED this coroutine parks at `collect`. The upstream
            // callbackFlow around LocationManager is still subscribed, so the
            // GPS hardware keeps producing fixes while the screen is off.
        }
    }
}

// ✅ repeatOnLifecycle — the block is cancelled, and cancellation reaches the producer.
class RepeatOnLifecycleTrackingFragment : Fragment(R.layout.fragment_tracking) {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                // One block, several flows: cheaper than one flowWithLifecycle each.
                launch { viewModel.locationFlow.collect { updateMap(it) } }
                launch { viewModel.etaFlow.collect { renderEta(it) } }
            }
            // Normally reached at ON_DESTROY; parent cancellation can exit earlier.
        }
    }
}

// The producer that makes the difference observable. The app must already hold the
// ACCESS_FINE_LOCATION permission, or requestLocationUpdates throws a SecurityException.
@RequiresPermission(Manifest.permission.ACCESS_FINE_LOCATION)
fun LocationManager.locationFlow(): Flow<Location> = callbackFlow {
    val listener = LocationListener { trySend(it) }
    // Naming the main looper lets this flow be collected from any thread.
    requestLocationUpdates(
        LocationManager.GPS_PROVIDER, 1_000L, 0f, listener, Looper.getMainLooper(),
    )
    // repeatOnLifecycle reaches this at ON_STOP. launchWhenStarted normally
    // leaves it until owner destruction or some other cancellation.
    awaitClose { removeUpdates(listener) }
}
```

**Battery consequence, concretely.** With `launchWhenStarted`, `awaitClose` is not reached at `ON_STOP`, so `removeUpdates` is not called and the GPS client stays registered — visible in `dumpsys location`. It is eventually reached when the owner is destroyed or the job is otherwise cancelled. With `repeatOnLifecycle(STARTED)`, `ON_STOP` cancels the child job, cancellation propagates through `collect` → `callbackFlow` → `awaitClose`, and the GPS client is deregistered promptly. `ON_START` re-runs the block, which re-subscribes.

**Pair it with `SharingStarted.WhileSubscribed(5_000)`.** The 5 s grace period exists precisely so that the unsubscribe/resubscribe caused by a rotation does not tear down and restart the upstream. `WhileSubscribed()` with no timeout re-runs the whole upstream on every configuration change.

### 4 · Why it was designed this way
**Cancellation is the structured signal that tears a collection down.** It reaches `awaitClose { … }`, `finally`, and `onCompletion`; merely suspending downstream does not end the subscription. There is no general pause/resume protocol in the Flow contract, so the lifecycle API had to cancel.

Given that it cancels, it must also **restart**, otherwise you would have to re-launch it yourself on every `onStart`. Restartability is what lets the call sit once at the top of `onViewCreated`. The price is explicit and accepted: **your block runs N times per screen visit**, so it must be idempotent. Google chose "correct by default, one documented constraint" over "convenient by default, invisible battery bug".

### 5 · 🏗️ How it works internally
- `Lifecycle.repeatOnLifecycle(state, block)` first rejects `Lifecycle.State.INITIALIZED` as a target (there is no event that lands on it) and returns immediately if the lifecycle is already `DESTROYED`.
- It runs inside `withContext(Dispatchers.Main.immediate)` and suspends the caller with `suspendCancellableCoroutine`, installing one `LifecycleEventObserver`.
- On the up-event that reaches `state`, it does `launch { block() }` in a `coroutineScope { }` so the child is structurally attached to *your* coroutine. On the matching down-event it cancels that child and nulls the reference.
- On `ON_DESTROY` it resumes the outer continuation; `finally` cancels any child and removes the observer. In the normal lifecycle path, `repeatOnLifecycle` therefore returns at destruction; parent-coroutine cancellation can end it earlier.
- `flowWithLifecycle(lifecycle, minActiveState)` is the operator form: it wraps the source in a `callbackFlow` that runs `repeatOnLifecycle` internally and forwards values through a channel. That extra channel hop is real, which is why the docs recommend nesting several `collect`s inside one `repeatOnLifecycle` rather than chaining `flowWithLifecycle` onto each flow.
- `collectAsStateWithLifecycle()` (`androidx.lifecycle:lifecycle-runtime-compose`) reads `LocalLifecycleOwner`, defaults `minActiveState` to `STARTED`, and drives a `produceState` from a `repeatOnLifecycle` block. Plain `collectAsState()` has **no** lifecycle awareness: it collects for as long as the composition exists, which includes the whole time the app is in the background.

### 6 · ⚠️ Caveats & gotchas
- **The block re-runs on every start.** One-shot work inside it double-fires: an analytics `screen_view`, a `navigate()` call, a "welcome" dialog. Move one-shots outside, or gate them on state that survives the restart.
- **Nothing after `repeatOnLifecycle` runs at start time.** It normally returns at `ON_DESTROY` (or exits earlier if its parent is cancelled). Code after it is teardown, not initialization.
- **`repeatOnLifecycle(RESUMED)` flaps.** A dialog, a permission prompt, multi-window focus changes, or a system overlay all drop you below `RESUMED`, restarting your block each time. `STARTED` is almost always the correct threshold.
- **`collectAsStateWithLifecycle` in a `LazyColumn` item** collects per visible item, and the lifecycle it observes is the *screen's*, not the item's visibility. Scrolling does not stop collection; leaving the screen does.
- **Inside a `Dialog` or popup, `LocalLifecycleOwner` is the host's owner**, so a "dialog-scoped" collector actually follows the Activity.
- **Compose has no lifecycle awareness on its own.** `LaunchedEffect(Unit) { flow.collect { } }` (a coroutine tied to a composable) and `collectAsState()` keep collecting in the background. Compose stops *recomposition* of off-screen content; it does not stop *your coroutines*.
- **Cancellation is cooperative.** A block doing a tight CPU loop with no suspension point is not cancelled at `ON_STOP`; it finishes first.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "`launchWhenStarted` leaks memory" | It does not leak — it is scoped and will be cancelled at destroy. It *wastes work*: CPU, radio, GPS, network while invisible. A different and much harder-to-spot bug class. |
| "`repeatOnLifecycle` re-emits the last value on restart" | It restarts the **collector**. Whether you see a value again depends on the flow: `StateFlow` replays its current value, `SharedFlow(replay = 0)` does not, a cold flow re-runs from scratch. |
| "`collectAsState` is the Compose equivalent of `repeatOnLifecycle`" | `collectAsState` ignores lifecycle entirely. `collectAsStateWithLifecycle` is the equivalent, and it lives in a separate artifact you must add. |
| "Cancelling the collector cancels the ViewModel's work" | If the flow is `stateIn(viewModelScope, …)`, the sharing coroutine lives in the ViewModel. The UI's cancellation only unsubscribes; `SharingStarted` decides whether the upstream stops. |
| "You need one `repeatOnLifecycle` per flow" | One block can `launch` a collector per flow. Nesting is cheaper than `flowWithLifecycle` per flow, which adds a channel each. |
| "It is safe because it is `suspend`" | It is safe because it *cancels*. `launchWhenStarted` was also `suspend`. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| `repeatOnLifecycle` | Upstream producers actually stop; the only construct that reaches `awaitClose` | One observer + one child `Job` per call; block must be idempotent |
| `flowWithLifecycle` | Reads as a normal operator, composes into an existing chain | Adds a `callbackFlow` + channel per flow — allocation and one extra hop of latency per emission |
| `collectAsStateWithLifecycle` | Correct default for Compose; one line | Extra artifact (`lifecycle-runtime-compose`); silently observes the *screen* lifecycle inside dialogs and list items |
| Restart-on-start semantics | No manual re-launch on every `onStart` | Re-subscription cost per app foregrounding: a cold flow re-runs its whole upstream unless shared with a timeout |
| `WhileSubscribed(5000)` pairing | Rotation no longer restarts the upstream | 5 s of continued upstream work after the user genuinely leaves |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| Collecting UI state in a Fragment | `viewLifecycleOwner.lifecycleScope.launch { viewLifecycleOwner.repeatOnLifecycle(STARTED) { … } }` | — this is the default; there is no cheaper correct form |
| Collecting UI state in Compose | `collectAsStateWithLifecycle()` | The value must keep updating while backgrounded (a media position feeding a notification) → collect in the ViewModel |
| Exactly one flow, already in an operator chain | `flowWithLifecycle(lifecycle)` then `collect` | Two or more flows → one `repeatOnLifecycle` block with nested `launch` |
| Work that must survive backgrounding | `viewModelScope`, or WorkManager for guaranteed work | Never `repeatOnLifecycle` — cancelling it is the entire point |
| Animations / camera preview / video playback | `repeatOnLifecycle(RESUMED)` is defensible here | Anything else → `STARTED`; `RESUMED` flaps on dialogs and multi-window |
| Migrating a `launchWhenStarted` call site | Wrap the body in `repeatOnLifecycle(STARTED)` and audit for one-shots | The body was one-shot init → move it out of the lifecycle block entirely |

### 10 · 🔍 How to observe it
```kotlin
// Make subscribe/unsubscribe visible before and after the migration.
suspend fun <T> Flow<T>.collectWithSubscriptionLogging() {
    onStart { Log.d("Collect", "subscribe @${SystemClock.uptimeMillis()}") }
        .onCompletion { cause -> Log.d("Collect", "unsubscribe cause=$cause") }
        .collect { value -> Log.d("Collect", "value=$value") }
}
```

```bash
# Who currently holds a location request — the ground truth for the GPS example
adb shell dumpsys location | grep -A5 "com.example.app"

# Wake locks and per-uid radio/GPS time since last reset
adb shell dumpsys batterystats --reset
adb shell dumpsys batterystats com.example.app
```

Enable `-Dkotlinx.coroutines.debug` (or `System.setProperty("kotlinx.coroutines.debug", "on")` in a debug build) so coroutine names appear in stack traces and you can see which child job was cancelled at `ON_STOP`.

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/architecture/coroutines>
- <https://developer.android.com/reference/kotlin/androidx/lifecycle/package-summary>
- <https://developer.android.com/reference/kotlin/androidx/lifecycle/compose/package-summary>
- <https://developer.android.com/develop/ui/compose/lifecycle>
- <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>

---

## Activity Result APIs

### 1 · In one line
This is how you open a screen that gives something back, such as a photo picker or a permission dialog, and receive its answer safely.

### 2 · The problem it solves
The user taps "Change photo". You open the system's photo picker, which is another app. While they look for a photo, *your* app is in the background, and Android may kill it. Then they choose one. Who receives the answer?

The old API was `startActivityForResult(intent, 1001)`, with the answer in `onActivityResult(requestCode, …)`. It had three problems. The number was yours to invent, and two libraries could choose the same one. (`FragmentActivity` also used the upper 16 bits of it to remember which Fragment had asked, so a large number crashed with "Can only use lower 16 bits for requestCode".) All answers for all requests arrived in one method. And the answer had no type; you dug it out of an `Intent` by name.

The new API separates the two moments. When the screen is created you **register**: "when a photo comes back, do this". When the user taps, you **launch**. Because registration happens every time the screen is created, a new Activity in a new process is ready for the answer.

A **contract** describes one kind of question: what goes in and what comes out. `PickVisualMedia` gives you a `Uri?`, and `RequestPermission` gives you a `Boolean`.

### 3 · Example
The old way, then the new one with two contracts, then the same in Compose. Notice that `registerForActivityResult` is called in a property, not in the click handler.

```kotlin
// ❌ Legacy: a global int namespace, and after process death you must
// re-derive what 1001 meant and where the result should go.
class LegacyProfileActivity : AppCompatActivity() {
    private var pendingAvatarUri: Uri? = null      // null after process death
    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        if (requestCode == 1001 && resultCode == Activity.RESULT_OK) {
            viewModel.onAvatarPicked(pendingAvatarUri!!)   // NPE in production
        }
    }
}

// ✅ Contract-based.
class ProfileActivity : AppCompatActivity(R.layout.activity_profile) {

    // Property initialiser => registration happens during Activity
    // initialisation, before STARTED and in a stable order.
    private val pickAvatar = registerForActivityResult(
        ActivityResultContracts.PickVisualMedia()
    ) { uri: Uri? ->
        // Delivered on the main thread once this owner is STARTED again.
        // After recreation, the restored request-code mapping reconnects the
        // system-delivered result to this callback.
        if (uri != null) viewModel.onAvatarPicked(uri)
    }

    private val requestCamera = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted: Boolean ->
        when {
            granted -> viewModel.onCameraAllowed()
            // `false` covers both "denied once" and "denied forever"; only
            // this call distinguishes them, and only AFTER the result.
            shouldShowRequestPermissionRationale(Manifest.permission.CAMERA) -> showRationale()
            else -> showAppSettingsHint()
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        findViewById<Button>(R.id.change_avatar).setOnClickListener {
            pickAvatar.launch(
                PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly)
            )
        }
        findViewById<Button>(R.id.take_photo).setOnClickListener {
            requestCamera.launch(Manifest.permission.CAMERA)
        }
    }
}

// Compose: rememberLauncherForActivityResult registers through composition
// and survives recomposition. Keep it at a stable, unconditional call site.
@Composable
fun AvatarPicker(onPicked: (Uri) -> Unit) {
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.PickVisualMedia()
    ) { uri -> uri?.let(onPicked) }

    Button(onClick = {
        launcher.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
    }) { Text(stringResource(R.string.change_avatar)) }
}
```

### 4 · Why it was designed this way
- **Register early, launch later.** Registration is forced to happen before `STARTED` so the registry can restore pending results and re-attach callbacks *before* any result is delivered. The API throws if you register late rather than dropping results silently — a deliberate loud failure.
- **The contract, not the caller, owns the Intent.** `ActivityResultContract<I, O>` turns "take a picture" into a function `Uri -> Boolean`. Encoding and parsing live in one testable object, and `getSynchronousResult` can answer without launching another Activity when, for example, a permission is already granted.
- **Registry keys plus generated platform codes.** The registry correlates a stable registration key with an unused platform request code, so callers work with typed launchers rather than sharing a hand-managed integer namespace. The convenience API still depends on registrations occurring unconditionally in the same order after recreation.
- **A registry on the owner** gives one place to hook `SavedStateRegistry`, making callback routing reconstructible after owner recreation. It does not save arbitrary fields captured by the callback.

### 5 · 🏗️ How it works internally
- `ActivityResultRegistry` maintains `keyToRc: Map<String, Int>`, `rcToKey`, `keyToCallback`, `keyToLifecycleContainers`, `parsedPendingResults`, and a `pendingResults: Bundle`.
- `register(key, owner, contract, callback)` chooses a random unused request code in `0x00010000..Int.MAX_VALUE`, records the mappings, and adds a `LifecycleEventObserver` that **attaches the callback at `ON_START`**, detaches at `ON_STOP`, and unregisters at `ON_DESTROY`.
- If a result for that key is already sitting in `parsedPendingResults`/`pendingResults`, it is delivered when the callback attaches at `ON_START`.
- The registry saves request-code mappings, launched keys and buffered raw results into the Activity's `SavedStateRegistry`. If the external Activity returns after the caller was recreated, the system delivers to the new Activity and the restored mapping routes that result; no result literally executes inside a dead process.
- `ComponentActivity.registerForActivityResult` generates keys in registration order (`activity_rq#0`, `activity_rq#1`, …), so every recreation must perform the same unconditional registrations in the same order.
- Registering after `STARTED` throws `IllegalStateException` — *"LifecycleOwners must call register before they are STARTED"* — because a later registration would have missed the restore window.
- `ActivityResultContract<I, O>` has `createIntent(context, input)`, `parseResult(resultCode, intent)`, and optional `getSynchronousResult(context, input)`. Built-ins live in `ActivityResultContracts`: `StartActivityForResult`, `RequestPermission`, `RequestMultiplePermissions`, `TakePicture`, `PickVisualMedia`, `OpenDocument`, `CreateDocument`, `StartIntentSenderForResult`.
- **Fragment results** (`setFragmentResult(key, bundle)` / `setFragmentResultListener`) use the same shape for Fragment-to-Fragment communication: the `FragmentManager` stores the result and delivers it when the listener's owner reaches `STARTED`, then clears it. The stored results are part of the `FragmentManager`'s saved state, so they too survive process death.

### 6 · ⚠️ Caveats & gotchas
- 🔴 **Activity/Fragment registration must precede `STARTED` and keep the same order.** Use a property initialiser or unconditional `onCreate`/`onAttach` path, never a click handler or `onResume`. In Compose, call `rememberLauncherForActivityResult` from a stable, unconditional composition position; it uses the registry's composition-managed overload rather than the lifecycle-bound registration check.
- **State the callback needs must survive the process.** A `pendingUri` field is null after a kill; put it in `SavedStateHandle` or derive it from the result itself.
- **`RequestPermission` returns `false` for both "denied" and "denied permanently".** Only `shouldShowRequestPermissionRationale` *after* the result distinguishes them, and it is `false` in both the never-asked and the permanently-denied case — so track "have we asked before" yourself.
- **`getSynchronousResult` can avoid launching another Activity.** `ComponentActivity` still posts that result through the main `Handler`, so its callback is not re-entrant before `launch()` returns.
- **Custom `parseResult` must handle `intent == null`** — that is what a cancelled result looks like.
- **`StartActivityForResult` with an unresolvable implicit Intent throws `ActivityNotFoundException` at `launch()`**, not in the callback.
- **A launcher is a UI-owned registry handle, not a ViewModel dependency.** Activity/Fragment launchers are lifecycle-bound and Compose launchers are composition-managed; expose an event and let the UI launch.
- **Manual `unregister()` is rarely correct.** Launching an unregistered Activity/Fragment launcher throws; Compose's managed launcher does not permit callers to unregister it.
- **Fragment results are delivered once and cleared.** A result set before the listener exists is buffered for exactly one delivery under that request key.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "`onActivityResult` was replaced because it was ugly" | It was replaced because request-code routing was global, untyped and centrally coupled, with no scoped callback/state reconstruction model. Aesthetics were the least of it. |
| "An Activity/Fragment launcher can be created lazily when the button is clicked" | The lifecycle-bound registry overload enforces registration before `STARTED` and throws. |
| "The result callback runs on a background thread" | Main thread. Lifecycle-bound Activity/Fragment callbacks attach at `STARTED`; a Compose launcher remains registered while its composable is in the composition. |
| "Permissions need `onRequestPermissionsResult`" | That is the same legacy path. `RequestPermission`/`RequestMultiplePermissions` provide typed callbacks through the same recreation-aware registry. |
| "Activity Result works from a ViewModel" | It requires a `LifecycleOwner` and an `ActivityResultRegistry`. The ViewModel emits an event; the UI owns the launcher. |
| "A `null` result means an error" | For most contracts `null`/`false` is the *cancelled* case and is expected. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Contracts | Typed input/output; Intent construction and parsing tested in isolation, reusable across the app | A custom contract per non-standard flow, and `parseResult` must be null-safe |
| Registry + saved state | Request-code mappings, launched keys and buffered results can be restored after recreation | Callback state must *also* be saved; registration order must be stable |
| Registry-managed routing | Callers avoid a shared hand-written integer namespace and its old 16-bit Fragment routing constraints | Convenience keys are generated by registration order, so conditional registration can misroute restoration |
| Lifecycle-attached callbacks | Delivery only while `STARTED`; no "result after `onSaveInstanceState`" crash | Registration timing is enforced with an exception, which surprises people once |
| `getSynchronousResult` | `RequestPermission` can avoid opening another Activity when already granted | The production registry still posts delivery to the main queue; tests with custom registries may choose different timing |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| Runtime permissions | `RequestPermission` / `RequestMultiplePermissions` | Never `requestPermissions` + `onRequestPermissionsResult` in new code |
| Photo/file selection | `PickVisualMedia`, `OpenDocument`, `CreateDocument` | You need a custom picker UI → a normal in-app screen, no contract at all |
| Camera capture | `TakePicture` with a `FileProvider` `Uri` | You need frames or control → CameraX in your own screen |
| Starting your own Activity for a result | `StartActivityForResult`, or a custom contract for a reusable flow | Both screens are Compose in one Activity → shared state, not an Intent round trip |
| Fragment-to-Fragment result (dialog → host) | `setFragmentResult` / `setFragmentResultListener` | Both are in the same nav graph → a shared graph-scoped ViewModel |
| A flow used from many screens | Write an `ActivityResultContract` once | One call site with a fixed Intent → `StartActivityForResult` inline |

### 10 · 🔍 How to observe it
```kotlin
// Prove the process-death path rather than assuming it.
class ResultDebugActivity : ComponentActivity() {
    private val pickAvatar =
        registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
            Log.d("Result", "delivered uri=$uri pid=${android.os.Process.myPid()}")
        }
}
// "Don't keep activities" exercises Activity recreation in the same process.
// `adb shell am kill` while the picker is foreground exercises a new process:
// the delivered-result pid then differs from the launch pid.
```

```bash
adb shell dumpsys activity activities | grep -E "ActivityRecord|resultTo"
adb shell am kill com.example.app     # while the photo picker is foreground
```

### 11 · 📚 References
- <https://developer.android.com/training/basics/intents/result>
- <https://developer.android.com/reference/androidx/activity/result/contract/ActivityResultContracts>
- <https://developer.android.com/guide/fragments/communicate>
- <https://developer.android.com/reference/kotlin/androidx/activity/compose/package-summary>

---

## Navigation 3 🟢

### 1 · In one line
In Navigation 3 the back stack is an ordinary list that you own. You add to it to open a screen and remove from it to go back, and `NavDisplay` shows whatever is at the end.

### 2 · The problem it solves
In Compose you do not change the screen. You change the data, and the screen follows, as `text` did in the opening. The older navigation library did not work like that. Its stack was hidden inside a controller, and you gave it orders: `navigate()`, `popBackStack()`. In Compose apps that caused four regular annoyances:

- **You cannot simply look at the stack.** To know "is the detail screen open?" you listened for changes and kept your own copy.
- **Its standard host shows only the top screen.** On a tablet you want the list *and* the detail. That was possible, but needed a custom navigator.
- **Changing several entries takes several orders**, each with a state in between. (With a list, edits made in one click handler are drawn together. From another thread, wrap them in `Snapshot.withMutableSnapshot { … }`.)
- **Tests need a controller and a host**, even when all you want to check is which screen comes next.

With a list, all four go away. `backStack.last()` is the current screen, a tablet layout may look at the last two entries, an edit is an edit, and a test compares lists.

Three words are used from here on. A **key** is a small object that names a screen and carries its arguments, such as `OrderDetail("A-17")`. An **entry** is a key together with its content. A **decorator** wraps entries to give them something extra, for example a ViewModel each.

### 3 · Example
Two screens. The keys are marked `@Serializable` so that the list can be written into the saved note and survive process death. Leave the two decorators in: the comment explains what silently goes wrong without the second one.

```kotlin
@Serializable data object OrderList : NavKey
@Serializable data class OrderDetail(val orderId: String) : NavKey

class OrderViewModel(orderId: String, repository: OrderRepository) : ViewModel() {
    val ui: StateFlow<OrderUi> = repository.observeOrder(orderId)
        .map { order -> OrderUi.Loaded(order) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), OrderUi.Loading)
}

@Composable
fun OrdersApp(repository: OrderRepository) {
    // Survives configuration change AND process death, because every key is a
    // @Serializable NavKey and rememberNavBackStack routes through rememberSerializable.
    val backStack = rememberNavBackStack(OrderList)

    NavDisplay(
        backStack = backStack,
        // You own the invariant: never let the list become empty. NavDisplay
        // rejects an empty back stack with IllegalArgumentException.
        onBack = { if (backStack.size > 1) backStack.removeLastOrNull() },
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),
            // Requires androidx.lifecycle:lifecycle-viewmodel-navigation3.
            // Without it, viewModel() below resolves to the ACTIVITY store and
            // the "detail" ViewModel silently outlives every detail screen, and the
            // second order you open shows the first one's data.
            rememberViewModelStoreNavEntryDecorator(),
        ),
        entryProvider = entryProvider {
            entry<OrderList> {
                OrderListScreen(
                    onOpenOrder = { id -> backStack.add(OrderDetail(id)) },
                )
            }
            entry<OrderDetail> { key ->
                // Scoped to THIS entry by the decorator above: created on this
                // first viewModel() request, then cleared after the entry pops.
                // The id comes from the key; nothing puts it in a SavedStateHandle for you.
                val viewModel = viewModel { OrderViewModel(key.orderId, repository) }
                val ui by viewModel.ui.collectAsStateWithLifecycle()
                OrderDetailScreen(ui)
            }
        },
    )
}

// Because the stack is plain state, "did we already open this order?" is a
// list question — no controller, no listener, no mirrored state.
fun Iterable<NavKey>.hasOpenOrder(id: String): Boolean =
    any { key -> key is OrderDetail && key.orderId == id }
```

### 4 · Why it was designed this way
The premise is Compose's own: **state in, UI out**. A `SnapshotStateList` is the kind of list that `mutableStateListOf` makes, one that Compose watches. If the back stack is a `SnapshotStateList<T>` that *you* own, then `navigate` is `list.add`, `pop` is `list.removeLastOrNull`, "replace the flow" is `list.subList(…).clear()` plus adds, and a unit test is a list assertion with no Android dependency at all.

The cost is deliberate: **you now own stack invariants directly** — root-pop policy, duplicate identity, auth redirects and deep-link seeding. Nav2 centralizes more transition and graph validation, but it can also be popped to no current destination and it does not deduplicate ordinary `navigate()` calls automatically.

Two capabilities fall out of the choice rather than being bolted on: `Scene`s can read *several* entries from the list to build a multi-pane layout, and `rememberNavBackStack` can round-trip `@Serializable NavKey`s through `rememberSerializable` — surviving configuration change **and** process death.

### 5 · 🏗️ How it works internally
- **Keys.** A key is any type, but `rememberNavBackStack` requires it to implement the marker interface `NavKey` and carry `@Serializable`, because it persists the stack through `rememberSerializable`. `rememberNavBackStack(Home)` returns a `NavBackStack<NavKey>`; for a sealed app-specific key hierarchy you write your own `rememberSerializable(serializer = serializer()) { NavBackStack(*elements) }`.
- **Entry provider.** A function `(key) -> NavEntry<T>`. Either a `when` over your key types, or the `entryProvider { entry<Home> { … } }` DSL, which also supplies a default "unknown key" error branch. `NavEntry` holds the key, an optional `metadata: Map<String, Any>` read by containers, and the composable content.
- **`NavDisplay`** observes the `SnapshotStateList`, so a mutation recomposes it. The commonly used back-stack overload takes `backStack` and `entryProvider`; key optional parameters include `onBack`, `entryDecorators`, and `sceneStrategies`, alongside transition and scene-decoration hooks.
- **Entry decorators** wrap each entry's content to attach per-entry infrastructure. `rememberSaveableStateHolderNavEntryDecorator()` gives each entry its own saveable-state holder; `rememberViewModelStoreNavEntryDecorator()` (from `androidx.lifecycle:lifecycle-viewmodel-navigation3`) gives each entry a `ViewModelStoreOwner`. A ViewModel is created only when `viewModel()` first requests it, and its store is **cleared after the entry is removed and leaves composition**. Order matters — the saveable-state decorator is listed first.
- **Scenes.** A `Scene<T>` exposes `key`, `entries: List<NavEntry<T>>`, `previousEntries: List<NavEntry<T>>`, `content`, and `metadata`. A `SceneStrategy.calculateScene(entries)` either claims the entries and returns a `Scene`, or returns `null` to let the next strategy try; `NavDisplay` falls back to `SinglePaneSceneStrategy`. `previousEntries` is what lets predictive back animate toward the correct prior layout, even when that layout is a different `Scene` class. Custom `Scene`s must implement `equals`/`hashCode` over `key`/`entries`/`previousEntries` and **exclude callbacks** such as `onBack`, or every recomposition looks like a scene change.
- **Deep links** are stable since 1.2.0 (September 2026). A `DeepLinkRequest` is built from an `Intent` or a URI. A `DeepLinkMatcher` turns it into a key: `UriDeepLinkMatcher` for patterns such as `www.example.com/orders/{orderId}`, `StaticKeyDeepLinkMatcher` for a fixed link. `withBackStack { … }` makes it return a whole stack, through a `BackStackMatcher`, and `DeepLinkSerializer` handles arguments that are not simple types. You still call it yourself, in `onCreate` and `onNewIntent`. On 1.1 you parse the `Intent` and fill the list by hand, which remains a good choice for two or three links.
- **Results between screens** are also part of 1.2: a `ResultEventBus`, supplied by `rememberResultEventBusNavEntryDecorator()`, lets a "choose an address" entry return its answer to the entry below, which receives it with `ResultEffect` or as state.

### 6 · ⚠️ Caveats & gotchas
- 🔴 **An empty back stack throws.** The public back-stack overload requires a non-empty list and throws `IllegalArgumentException("NavDisplay backstack cannot be empty")`. Its navigation handler is disabled when the current scene has no previous entries, so system Back can fall through at the root; still guard every direct stack mutation and make programmatic root-pop policy explicit.
- **Duplicate content keys collide.** `NavEntry` defaults `contentKey` to `key.toString()`, and decorators use it for saveable state, composition identity and ViewModel stores. Give repeat destinations a distinguishing field or supply a unique stable content-key factory.
- **`@Serializable` is checked at runtime, not compile time.** A `NavKey` without the annotation compiles and then fails when `rememberNavBackStack` looks up a serializer.
- **Forgetting the ViewModel decorator is silent.** `viewModel()` resolves through `LocalViewModelStoreOwner`, which without the decorator is the Activity — so the ViewModel is shared by every visit and never cleared.
- **Custom `Scene`s that include `onBack` in `equals`** change identity on every recomposition, restarting scene transitions.
- **No Fragment navigator.** Nav3 is Compose-only; a mixed Fragment/Compose app keeps Nav2 for the Fragment part.
- **No built-in "Up".** Hierarchical up is a function you write over the list; Nav3 gives you Back only.
- **A deep link does not handle itself.** Unlike Nav2, nothing reads the incoming `Intent` for you. Forgetting the call in `onNewIntent` gives the familiar bug in which only the first link works.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "Nav3 is Navigation 2.x version 3" | Different library, different artifact group (`androidx.navigation3` vs `androidx.navigation`), different model. There is no automatic migration and the two can coexist during one. |
| "The back stack holds screens" | It holds **keys**. Content is resolved on demand by the entry provider, which is why the stack is cheap to serialize and to inspect. |
| "Nav3 removes the need for per-screen ViewModels" | It makes per-entry scoping explicit through a decorator you must add. Omit it and you get Activity-scoped ViewModels. |
| "The back stack is saved automatically" | Only via `rememberNavBackStack` with `NavKey` + `@Serializable`. A `remember { mutableStateListOf(...) }` survives recomposition and nothing else. |
| "Multi-pane means two `NavDisplay`s" | One `NavDisplay`; a `SceneStrategy` claims several entries and renders them side by side. |
| "Owning the stack means more boilerplate everywhere" | The stack operations are shorter (`add`/`removeLastOrNull`); the extra work is concentrated in invariants and deep-link seeding. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| App-owned `SnapshotStateList` stack | Readable, testable and mutable as ordinary state; several edits in one click handler are drawn as one change; navigation tests need no Android | Root-pop, content-key identity and redirect invariants are yours; an empty stack throws and a collision can merge per-entry state |
| `rememberNavBackStack` | Config-change **and** process-death persistence for free | Every key must be `NavKey` + `@Serializable`; violations surface at runtime |
| Scene strategies | Genuine adaptive multi-pane, with predictive back across layout changes via `previousEntries` | A custom `Scene` is real work: `equals`/`hashCode` correctness drives animation and lifecycle |
| Entry decorators | Per-entry saved state and ViewModel scoping, opt-in and composable | An extra artifact plus an easily-forgotten list; the failure mode is silent wrong scoping |
| Maturity | 1.0.0 became stable on 19 November 2025 and 1.2.0, with deep links and results, on 23 September 2026 | Still young: for many patterns the recipes repository is the best documentation |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| New Compose-only app | Nav3 🟢 | The team needs Fragment destinations → Nav2 |
| Tablet/foldable list-detail | Nav3 with a `SceneStrategy` | Phone-only, single pane forever → either works; Nav3 is still simpler to read |
| Navigation state that must survive process death | `rememberNavBackStack` with `@Serializable` `NavKey`s | Keys carry non-serializable payloads → store an id and resolve from a repository |
| Large existing Nav2 Compose app | Migrate screen-by-screen; the two can coexist behind one Activity | The app is mostly Fragments → the migration cost is not repaid |
| Mixed View/Fragment/Compose codebase | Nav2 for the Fragment shell | The Compose part is a self-contained flow → Nav3 inside a single host |
| Many deep links with arguments | The `DeepLinkMatcher` APIs (1.2+) | Two or three simple links → parse the `Intent` into `List<NavKey>` yourself |

### 10 · 🔍 How to observe it
```kotlin
// The stack is plain state, so observing it needs no library support at all.
@Composable
fun LogNavStack(backStack: List<NavKey>) {
    LaunchedEffect(backStack) {
        snapshotFlow { backStack.toList() }
            .collect { stack ->
                Log.d("Nav3", stack.joinToString(" > ") { it::class.simpleName ?: "?" })
            }
    }
}

// And a navigation test is a list assertion — no Activity, no NavController.
class NavStackTest {
    @Test
    fun openingAnOrderPushesDetail() {
        val stack = NavBackStack<NavKey>(OrderList)
        stack.add(OrderDetail("A-17"))
        assertEquals(listOf(OrderList, OrderDetail("A-17")), stack.toList())
    }
}
```

To verify process-death restoration of the stack itself: navigate three levels deep, press Home, `adb shell am kill com.example.app`, then reopen from Recents — all three entries should return. Missing serializers or a non-saveable stack can make restoration fail rather than quietly returning only the root.

### 11 · 📚 References
- <https://developer.android.com/guide/navigation/navigation-3>
- <https://developer.android.com/guide/navigation/navigation-3/basics>
- <https://developer.android.com/guide/navigation/navigation-3/save-state>
- <https://developer.android.com/guide/navigation/navigation-3/scenes>
- <https://developer.android.com/guide/navigation/navigation-3/naventrydecorators>
- <https://developer.android.com/jetpack/androidx/releases/navigation3>
- <https://github.com/android/nav3-recipes>
- <https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:navigation3/>
- <https://android-developers.googleblog.com/2025/05/announcing-jetpack-navigation-3-for-compose.html>

---

## Navigation 2 🔵

### 1 · In one line
Navigation 2 is the library most existing apps use. A `NavController` owns the back stack, and you ask it to go to a destination.

### 2 · The problem it solves
Before 2018, moving between Fragments meant writing each transaction by hand: replace this, add that to the back stack, pass arguments in a `Bundle` under string names, decide what Up does, and repeat it for every link into the app. Every team did it slightly differently, and `Can not perform this action after onSaveInstanceState` was among the commonest crashes on Android.

Navigation 2 gathered all of that in one place. You declare the destinations in a **graph**. A `NavController` moves between them, builds the screens underneath when the user arrives through a link, and saves and restores the stack. Its best idea is the **`NavBackStackEntry`**: each screen on the stack has its own lifecycle, saved state and ViewModels, which disappear when it is popped. Navigation 3 kept that idea.

You will meet it with XML and Fragments, with Compose and text routes such as `"product/42"`, and with Compose and typed routes. For a new app with only Compose, use Navigation 3.

### 3 · Example
The same two-screen shop, three ways: old text routes, **type-safe `@Serializable` routes** (Navigation 2.8+), and **Navigation 3**. If you maintain an older app you will see the first; the other two show where it can go. The tables after the code compare them, and the last snippet is the one everybody looks up: tabs that remember where you were.

```kotlin
// (Inside a NavHost { … } block.)
// 🔴 Legacy Nav2 string routes: untyped Bundle keys, manual URI encoding, and a "/"
//    inside productId ("sku/2026") silently breaks the route pattern at runtime.
composable(
    route = "product/{productId}?promo={promoCode}",
    arguments = listOf(
        navArgument("productId") { type = NavType.StringType },
        navArgument("promoCode") { type = NavType.StringType; nullable = true },
    ),
) { backStackEntry ->
    val productId = backStackEntry.arguments?.getString("productId").orEmpty()
    val promoCode = backStackEntry.arguments?.getString("promoCode")
    ProductScreen(productId = productId, promoCode = promoCode)
}
```

```kotlin
// Shared @Serializable route types. Implementing NavKey is harmless in Nav 2.8+
// and lets the exact same route classes drive Nav3's rememberNavBackStack later!
@Serializable data object CatalogRoute : NavKey
@Serializable data class ProductRoute(
    val productId: String,
    val promoCode: String? = null,
) : NavKey

// ===================== Nav 2.8+ (Type-Safe @Serializable Routes) =====================
@HiltViewModel
class ProductViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
) : ViewModel() {
    // Nav 2.8+ decodes the NavBackStackEntry Bundle directly inside the ViewModel too:
    private val route: ProductRoute = savedStateHandle.toRoute<ProductRoute>()
    val productId: String = route.productId
}

@Composable
fun ShopNav2TypeSafe() {
    val navController = rememberNavController()

    NavHost(navController = navController, startDestination = CatalogRoute) {
        composable<CatalogRoute> {
            CatalogScreen(
                onOpenProduct = { id ->
                    navController.navigate(ProductRoute(productId = id, promoCode = "WELCOME10"))
                },
            )
        }
        composable<ProductRoute> { backStackEntry ->
            val route: ProductRoute = backStackEntry.toRoute<ProductRoute>()
            ProductScreen(
                productId = route.productId,
                promoCode = route.promoCode,
                onBack = { navController.popBackStack() },
            )
        }
    }
}

// ===================== Nav 3 (App-Owned SnapshotStateList + NavDisplay) =====================
@Composable
fun ShopNav3() {
    val backStack = rememberNavBackStack(CatalogRoute)

    NavDisplay(
        backStack = backStack,
        onBack = { if (backStack.size > 1) backStack.removeLastOrNull() },
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),
            rememberViewModelStoreNavEntryDecorator(),
        ),
        entryProvider = entryProvider {
            entry<CatalogRoute> {
                CatalogScreen(
                    onOpenProduct = { id ->
                        backStack.add(ProductRoute(productId = id, promoCode = "WELCOME10"))
                    },
                )
            }
            entry<ProductRoute> { route ->
                // No Bundle decode step needed: `route` IS the key instance from backStack.
                ProductScreen(
                    productId = route.productId,
                    promoCode = route.promoCode,
                    onBack = { if (backStack.size > 1) backStack.removeLastOrNull() },
                )
            }
        },
    )
}
```

#### Nav 2 String Routes vs. Nav 2.8+ Type-Safe Routes vs. Nav 3 Decision & Migration Table

| Dimension | Nav 2 String Routes 🔴 (Legacy) | Nav 2.8+ Type-Safe Routes 🔵 (Bridge / Fragment+Compose) | Navigation 3 🟢 (New Compose Standard) |
|---|---|---|---|
| **Artifact & status** | `androidx.navigation:navigation-compose` (< 2.8) — avoid in new code | `androidx.navigation:navigation-compose` (2.8+) + `kotlinx-serialization` | `androidx.navigation3:navigation3-runtime` & `-ui` + `androidx.lifecycle:lifecycle-viewmodel-navigation3` (1.0+ stable) |
| **Who owns the back stack?** | `NavController` (opaque internal `ArrayDeque<NavBackStackEntry>`) | `NavController` (same opaque `ArrayDeque` engine underneath) | **Your app** (`SnapshotStateList<NavKey>` / `NavBackStack`) |
| **Route & argument contract** | Interpolated template strings (`"product/$id"`); breaks on `/` or `?` unless manually URI-encoded | `@Serializable` `data object` / `data class` compiled to serializer descriptors | `@Serializable` types implementing `NavKey` (plain Kotlin objects in memory) |
| **Reading arguments in UI & `ViewModel`** | `entry.arguments?.getString("id")` / `savedStateHandle["id"]` (untyped string keys) | `backStackEntry.toRoute<ProductRoute>()` and `savedStateHandle.toRoute<ProductRoute>()` | Direct property access on `key` (`route.productId`); pass key or `AssistedInject` to `ViewModel` |
| **Renderer & adaptive multi-pane** | Single-pane `NavHost` | Single-pane `NavHost` (multi-pane requires separate `SupportingPaneScaffold` state) | **`NavDisplay` + `SceneStrategy`** natively renders 1 or N back-stack entries side by side |
| **Per-entry `ViewModel` scoping** | Automatic (`NavBackStackEntry` is `ViewModelStoreOwner`) | Automatic (`NavBackStackEntry` is `ViewModelStoreOwner`) | Explicit opt-in via `rememberViewModelStoreNavEntryDecorator()` |
| **Process-death restoration** | Controller saves route strings + argument `Bundle`s automatically | Controller encodes `@Serializable` args into entry `Bundle`s automatically | `rememberNavBackStack` serializes `@Serializable NavKey` list via `rememberSerializable` |
| **Unit-testing navigation** | Requires Android runtime / `TestNavHostController` + Robolectric or device | Requires `TestNavHostController` + Robolectric or device | Pure JVM `kotlin.test` assertions on `List<NavKey>` — zero Android dependencies |
| **Recommended migration step** | Convert string templates to `@Serializable` classes first (1-to-1 mechanical refactor) | Keep for Fragment/mixed hosts; add `: NavKey` to route classes to prep for Nav 3 | Adopt directly for greenfield Compose apps and adaptive list-detail flows |

#### Step-by-Step Dry Run: Process Death & Back-Stack Restoration (Nav 2.8+ vs. Nav 3)

Trace what happens when a user opens `CatalogRoute` → taps a product (`ProductRoute("SKU-42", "WELCOME10")`) → types `"blue"` into a size filter backed by `SavedStateHandle` → backgrounds the app → the OS kills the process (`SIGKILL`) → the user returns from Recents:

| Step | User / OS Event | Nav 2.8+ (`NavHost` + `NavController`) | Nav 3 (`NavDisplay` + `rememberNavBackStack`) | Failure Mode if Misconfigured |
|---:|---|---|---|---|
| **1** | Cold launch to start destination | `NavController` pushes `NavBackStackEntry(uuid = e1, route = CatalogRoute)` (`RESUMED`). | `rememberNavBackStack(CatalogRoute)` creates `[CatalogRoute]`; decorators attach saveable + VM scopes for `contentKey = "CatalogRoute"`. | Passing an empty list to `NavDisplay` throws `IllegalArgumentException`. |
| **2** | User taps product `SKU-42` | `navigate(ProductRoute("SKU-42", "WELCOME10"))` serializes fields into `e2.arguments` `Bundle`; `e1` drops to `CREATED`, `e2` reaches `RESUMED`. | `backStack.add(ProductRoute("SKU-42", "WELCOME10"))` mutates snapshot list; `NavDisplay` recomposes and scopes `ProductViewModel` to `e2`'s `contentKey`. | Omitting `rememberViewModelStoreNavEntryDecorator()` in Nav 3 silently scopes `ProductViewModel` to the **Activity**. |
| **3** | User enters `"blue"` in filter & presses Home | `onSaveInstanceState()` asks `NavController.saveState()` to write `[e1, e2]` UUIDs + argument `Bundle`s + per-entry `SavedStateHandle` (`"filter" = "blue"`) into Activity state parcel. | `rememberNavBackStack` serializes `[CatalogRoute, ProductRoute("SKU-42", "WELCOME10")]` via `kotlinx.serialization`; `SaveableStateHolder` + VM `SavedStateHandle` flush `"filter" = "blue"` into the `SavedStateRegistry` parcel. | Storing a 1 MB product JSON instead of `"SKU-42"` exceeds the ~1 MB Binder buffer → `TransactionTooLargeException`. |
| **4** | OS reclaims cached process (`adb shell am kill`) | Entire process, `NavControllerViewModel`, and in-memory `ProductViewModel` are wiped (`SIGKILL`, no `onCleared()`). `ActivityTaskManagerService` retains the serialized `Bundle` in `system_server`. | Entire process, snapshot list, and `ViewModelStore` are wiped (`SIGKILL`). `system_server` retains the serialized `SavedStateRegistry` `Bundle`. | Using `remember { mutableStateListOf(CatalogRoute) }` instead of `rememberNavBackStack` loses the entire stack here. |
| **5** | User taps app card in Recents | New process forks; `rememberNavController()` restores `[e1, e2]` with original UUIDs; `savedStateHandle.toRoute<ProductRoute>()` reconstructs `ProductRoute("SKU-42", "WELCOME10")` and `"filter" == "blue"`. | New process forks; `rememberNavBackStack` deserializes both `NavKey`s; `NavDisplay` renders `ProductRoute("SKU-42", "WELCOME10")` on top and restores `"filter" == "blue"` from `SavedStateHandle`. | A `NavKey` missing `@Serializable` crashes at save/restore time when `kotlinx.serialization` looks up its serializer. |
| **6** | User swipes Back (`onBack`) | `navController.popBackStack()` destroys `e2`, clears `e2`'s `ViewModelStore`, and promotes `CatalogRoute` (`e1`) back to `RESUMED`. | `backStack.removeLastOrNull()` pops `ProductRoute`; once exit transition finishes, `NavDisplay` disposes `ProductRoute`'s composition and clears its `ViewModelStore`. | Popping without `if (backStack.size > 1)` in Nav 3 empties the list and crashes `NavDisplay`. |

**Bottom navigation with per-tab back stacks** — the option block that makes Nav2 behave:

```kotlin
fun NavController.selectTopLevel(tabRoute: Any) {
    navigate(tabRoute) {
        // Save the outgoing tab's stack and restore the incoming one.
        popUpTo(graph.findStartDestination().id) { saveState = true }
        launchSingleTop = true   // re-tapping a tab must not push a duplicate
        restoreState = true
    }
}
```

### 4 · Why it was designed this way
- **A graph as a resource** so tooling could visualise it and so the manifest could derive `<intent-filter>`s from `<nav-graph>` at build time.
- **`Navigator` as a strategy** (`@Navigator.Name("fragment")`, `"composable"`, `"dialog"`, `"activity"`) so the controller's stack algorithm is shared while destination *rendering* varies. Adding a Compose navigator required no change to the controller.
- **`NavBackStackEntry` carrying all three owners** so that a destination — not the host Activity or Fragment — is the scope for state. This is the single most valuable idea in Nav2 and Nav3 preserved it.
- **Typed routes with `@Serializable` (2.8, 2024)** replaced string routes because string interpolation of arguments produced encoding bugs (a `/` inside an argument silently broke the route match) that the compiler could not catch.
- **Why it is 🔵 for new Compose code**: the controller owns the stack. See [Navigation 3](#navigation-3-) for the consequences.

### 5 · 🏗️ How it works internally
- `NavController` holds `backQueue: ArrayDeque<NavBackStackEntry>` and a `NavigatorProvider` mapping navigator names to `Navigator` instances.
- Each `NavBackStackEntry` implements `LifecycleOwner`, `ViewModelStoreOwner`, `SavedStateRegistryOwner` and `HasDefaultViewModelProviderFactory`. Its `ViewModelStore` is vended by a `NavControllerViewModel` — itself a `ViewModel` scoped to the host Activity — keyed by the entry's UUID. Popping the entry clears that store, which is what makes `onCleared()` fire when a screen is popped but not when you navigate forward off it.
- Entry lifecycles are driven by the host and clamped by the controller: in an ordinary single-pane host the top entry reaches `RESUMED`, covered entries settle at `CREATED`, and transition participants sit at `STARTED` until the navigator calls `markTransitionComplete`. `SupportingPane` and visible `FloatingWindow` destinations are exceptions that can remain visible at higher states.
- **Typed routes.** A `@Serializable` route class is converted into a route pattern and a set of `NavType`-typed arguments derived from its serializer descriptor; `entry.toRoute<Profile>()` decodes the entry's argument `Bundle` back into the class. Custom types need a custom `NavType`.
- **SafeArgs** is a Gradle plugin that generates `XDirections`/`XArgs` classes from the XML graph. It is for the XML/Fragment world; Compose uses typed routes instead.
- **Multiple back stacks (2.4).** `popUpTo(id) { saveState = true }` moves the popped entries' states into a saved map keyed by destination id; `navigate(...) { restoreState = true }` restores them. This is the whole implementation of "bottom navigation tabs that remember where you were".
- `popUpTo` / `inclusive` / `launchSingleTop` are options on the *navigate* call, evaluated before the push: pop first, then push, then deduplicate.

### 6 · ⚠️ Caveats & gotchas
- **Double-tap navigation can duplicate or crash.** A route-based call may push twice; a destination-local action can run the second time against a changed current destination and throw `IllegalArgumentException`. Use `launchSingleTop` where its top-only semantics fit, debounce the event, or gate on the current entry lifecycle.
- **`popUpTo` can target a graph entry, not a leaf screen.** `popUpTo(R.id.checkout_graph)` removes destinations above that graph; `inclusive = true` removes the graph entry too. Be explicit about which level you are targeting.
- **Bottom navigation without `saveState`/`restoreState`** recreates each tab's destination, clearing its entry-scoped ViewModels and losing scroll position on every tab switch.
- **Arguments are parcelled.** A large `Parcelable` argument goes through the same saved-state path as everything else → `TransactionTooLargeException`. Pass ids.
- 🔴 **A `NavController` in a ViewModel** retains a UI object across configuration changes. Expose an event/effect and let the UI navigate.
- **Compose `NavHost` vs `NavHostFragment` differ in lifecycle detail**: Fragment destinations additionally have a `viewLifecycleOwner`, and their entry lifecycle is clamped by the fragment transaction.
- **Deep links declared in the graph only produce manifest intent filters** when you add `<nav-graph android:value="@navigation/nav_graph"/>` to the Activity.
- **Custom argument types need a `NavType`.** Typed routes cover primitives, enums and `Serializable`/`Parcelable`; a `List<CustomType>` does not work out of the box.
- **Graph-scoped ViewModels need the graph's entry**: `navController.getBackStackEntry(CheckoutGraph)` as the `ViewModelStoreOwner`, not `this`.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "SafeArgs works with Compose" | SafeArgs generates classes from XML nav graphs. Compose uses `@Serializable` typed routes (2.8+); they are unrelated mechanisms. |
| "`popBackStack()` and `navigateUp()` are the same" | `navigateUp()` additionally handles the Activity boundary — finishing, or rebuilding a synthetic parent stack after a deep link — and returns `false` at the graph root. |
| "Entries below the top are destroyed" | Ordinary covered entries drop to `CREATED` and keep their store and saved state. `SupportingPane`, visible floating destinations and transition participants are lifecycle exceptions. |
| "Every `composable {}` automatically gets its own ViewModel" | It does, *if* you resolve the ViewModel inside that composable's scope. Hoisting the `viewModel()` call up to the `NavHost` silently switches the owner to the Activity. |
| "Nav2 is deprecated" | It is the only option for Fragment destinations and remains supported. It is 🔵 *for new Compose code* specifically. |
| "`launchSingleTop` prevents all duplicates" | It only dedupes when the destination is already **on top**. The same destination deeper in the stack is untouched. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Controller-owned stack | Graph membership and navigator transitions are centralized; graph deep links can create the parent chain automatically | Not readable as ordinary state; root pops and duplicate navigations still need caller policy; multi-step edits are non-atomic |
| `NavBackStackEntry` as triple owner | Per-destination ViewModel + saved state with zero configuration — still the cleanest scoping story in the ecosystem | The store lives in an Activity-scoped `NavControllerViewModel`; a leaked entry reference leaks its ViewModels |
| Typed routes (2.8+) | Compile-time argument safety without codegen | Argument types limited by `NavType`; the route pattern is still string-based underneath |
| SafeArgs | Compile-time safety for XML graphs, including directions | Gradle plugin, generated sources, build-time cost; XML/Fragment only |
| Multiple back stacks | Correct bottom-navigation behaviour in three option lines | Options are order-sensitive and easy to get subtly wrong; failures look like "state randomly resets" |
| Fragment support | The only navigation library for Fragment destinations | Carries the whole `FragmentManager` transaction model with it |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| Fragment or XML-based app | Nav2 — it is the only option | The app is Compose-only → Nav3 |
| Existing large Nav2 Compose app | Stay; migrate a screen at a time when there is a reason | Building a new adaptive/multi-pane surface → Nav3 for that surface |
| Bottom navigation with per-tab history | `saveState`/`restoreState` + `launchSingleTop` | Nav3 → model tabs as separate lists you swap |
| State shared across a multi-step flow | Graph-scoped ViewModel via `getBackStackEntry(graphRoute)` | Activity scope — it never clears until the app exits |
| Passing an object between destinations | Pass an id; load from the repository | It is genuinely tiny and immutable → a typed route field |
| Navigating in response to a ViewModel decision | Expose an effect the UI consumes | Never hold the `NavController` in the ViewModel |

### 10 · 🔍 How to observe it
```kotlin
// Destination-change tracing: the fastest way to see double-navigation and
// unexpected re-entry.
fun NavController.installDebugLogging(owner: LifecycleOwner) {
    addOnDestinationChangedListener { _, destination, args ->
        Log.d("Nav2", "-> ${destination.route} args=$args")
    }

    // Entry lifecycle, including the STARTED plateau during animated transitions.
    owner.lifecycleScope.launch {
        currentBackStackEntryFlow.collect { entry ->
            Log.d("Nav2", "entry ${entry.destination.route} state=${entry.lifecycle.currentState}")
        }
    }
}
```

```bash
# Fragment back stack and transaction history for NavHostFragment apps
adb shell dumpsys activity top | grep -A30 "Active Fragments"
adb shell setprop log.tag.FragmentManager VERBOSE
```

### 11 · 📚 References
- <https://developer.android.com/guide/navigation>
- <https://developer.android.com/guide/navigation/design>
- <https://developer.android.com/guide/navigation/design/type-safety>
- <https://developer.android.com/guide/navigation/design/nested-graphs>
- <https://developer.android.com/guide/navigation/backstack/multi-back-stacks>
- <https://developer.android.com/guide/navigation/use-graph/navigate>
- <https://developer.android.com/guide/navigation/use-graph/safe-args>
- <https://developer.android.com/jetpack/androidx/releases/navigation>

---

## Deep links & synthetic back stacks

### 1 · In one line
When a notification or a link opens a screen deep inside your app, you decide what lies *underneath* it, so that Back does what the user expects. How the link reaches your app at all is covered in [chapter 06](06-app-components-manifest-resources.md#deep-linking--app-links).

### 2 · The problem it solves
A notification says "Your order has shipped". The user taps it, reads the order, and presses Back, expecting the list of orders. Instead the app closes.

Nothing is broken. The link opened one screen, and there was nothing beneath it. If the user had walked there, the pile would have been `Orders → Order A-17`. So when you open the order you have to build that pile yourself. It is called a **synthetic back stack**: entries the user never visited, put there so that Back and Up make sense.

The question to ask is always the same: *if the user had come here on foot, what would be on the stack?*

### 3 · Example
Two versions. For an app with several Activities, `TaskStackBuilder` reads the parent of each from the manifest and opens the whole chain. For a single-Activity app with Navigation 3, the pile is just a list, built by a function that is easy to test.

```kotlin
// AndroidManifest.xml — the hierarchy the framework will walk:
// <activity android:name=".MainActivity" />
// <activity android:name=".OrderDetailActivity"
//           android:parentActivityName=".MainActivity" />

fun buildOrderNotification(context: Context, orderId: String): Notification {
    val target = Intent(context, OrderDetailActivity::class.java)
        // Data participates in PendingIntent identity; extras do not.
        .setData(Uri.parse("https://example.com/orders/${Uri.encode(orderId)}"))
        .putExtra(EXTRA_ORDER_ID, orderId)

    val contentIntent = TaskStackBuilder.create(context)
        // Walks parentActivityName upward and prepends MainActivity, so Back
        // from the detail screen lands on the order list, not the launcher.
        .addNextIntentWithParentStack(target)
        .getPendingIntent(
            // The data URI above already makes each order's PendingIntent distinct.
            // Without it, all orders would share one token, because identity
            // (Intent.filterEquals) IGNORES extras.
            /* requestCode = */ 0,
            /* flags = */ PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
        )!!

    return NotificationCompat.Builder(context, CHANNEL_ORDERS)
        .setSmallIcon(R.drawable.ic_order)
        .setContentTitle(context.getString(R.string.order_ready, orderId))
        .setContentIntent(contentIntent)
        .setAutoCancel(true)
        .build()
}

// Nav3: the synthetic stack is just the initial list — explicit and testable.
fun Intent.toBackStack(isSignedIn: Boolean): List<NavKey> {
    val orderId = data?.takeIf { it.pathSegments.firstOrNull() == "orders" }
        ?.pathSegments?.getOrNull(1)

    return when {
        orderId == null -> listOf(OrderList)
        // Authorise BEFORE the privileged entry exists, not inside its content.
        !isSignedIn -> listOf(OrderList, SignIn(returnTo = orderId))
        else -> listOf(OrderList, OrderDetail(orderId))
    }
}

class MainActivity : ComponentActivity() {
    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        // Without this, getIntent() keeps returning the ORIGINAL launch intent
        // and the second deep link of a session is silently ignored.
        setIntent(intent)
        handleDeepLink(intent)
    }
}
```

### 4 · Why it was designed this way
Android's task model has exactly one back stack per task, and the system cannot infer your screen hierarchy from a URI. Two complementary decisions follow:

- **Declare the hierarchy statically** (`android:parentActivityName`, API 16+) so the framework can walk it without running app code.
- **Synthesize, don't fake.** `TaskStackBuilder` creates *real* Activity entries via `ActivityManager.startActivities()` rather than special-casing Back. The user then gets one consistent stack whether they arrived from Recents, a notification, or a link — and Up and Back converge instead of diverging.

### 5 · 🏗️ How it works internally
- `TaskStackBuilder.create(context).addNextIntentWithParentStack(intent)` reads `android:parentActivityName` (or `Activity.getParentActivityIntent()`) **recursively**, prepending each parent, then `addNextIntent(intent)` for the target.
- `.getPendingIntent(requestCode, flags)` wraps the resulting `Intent[]`. When fired, the system calls `startActivities()`, which launches them in order inside one transaction; only the last one is visible.
- **Up** goes through `NavUtils`: `shouldUpRecreateTask(activity, upIntent)` is `true` when the current task was not created by your app (a link from a browser), in which case you build a synthetic stack; otherwise `navigateUpTo()` simply finishes up to the existing parent.
- **Nav2** does this for you: `<deepLink app:uri="…"/>` on a destination, `<nav-graph>` in the manifest to generate the intent filters at build time, and `navController.handleDeepLink(intent)` (or `NavDeepLinkBuilder`) to create every entry from the graph root down to the target.
- **Nav3** has no controller to do it, so a deep link is a pure function `Intent → List<NavKey>` that you use as the initial stack. Since 1.2, `DeepLinkMatcher`, `BackStackMatcher` and `DeepLinkRequest` provide the matching part.
- **`PendingIntent` identity** is `Intent.filterEquals()` — action, data, type, identifier, package, component and categories. **Extras are excluded.** Two notifications built from the same template with different extras and the same request code are the *same* `PendingIntent`; without `FLAG_UPDATE_CURRENT` the second tap delivers the first one's extras.

### 6 · ⚠️ Caveats & gotchas
- **`PendingIntent` equality ignores extras.** Per-item notifications need a distinct `data` URI or a distinct request code. `FLAG_UPDATE_CURRENT` alone does not separate them: it gives them all the newest extras.
- **`FLAG_IMMUTABLE` or `FLAG_MUTABLE` is required at API 31+**; omitting both throws.
- 🔴 **Authorise before rendering.** A deep link is an untrusted, externally-craftable input. Any app can send the Intent if the component is exported. Check auth and entitlement while building the stack.
- **`onNewIntent` does not update `getIntent()`** unless you call `setIntent(intent)`. The classic symptom is "the first deep link works, later ones open the previous screen".
- **`singleTask`/`singleInstance` can defeat the intended synthetic stack.** Reusing or clearing an existing task may route the target through `onNewIntent` instead of constructing the parent chain you expected.
- **Cold vs warm produce different stacks** for the same URI. Test both: launch from a killed state, and launch while the task already exists.
- **Nav2 double-handling.** `NavHost` already consumes the deep link from the host's Intent; calling `handleDeepLink(intent)` again navigates twice.
- **`addNextIntentWithParentStack` needs `parentActivityName` at every level.** One missing declaration silently truncates the chain.
- **An App Link that fails verification opens the browser** (on Android 12+; older versions show a chooser) rather than failing loudly — diagnose with `adb shell pm get-app-links`.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "Up and Back are the same thing" | Back is chronological task history. Up is hierarchical and may have to synthesize entries the user never visited. They coincide only when the user walked the hierarchy. |
| "A deep link always starts a fresh task" | It depends on launch mode, `FLAG_ACTIVITY_NEW_TASK`, `taskAffinity`, and whether the task already exists. |
| "`TaskStackBuilder` is part of the Navigation library" | It is a framework/`androidx.core` API and works with plain Activities, with or without any navigation library. |
| "Nav2 generates intent filters automatically" | Only when you add `<nav-graph android:value="…"/>` to the Activity in the manifest. |
| "Extras on a deep-link Intent are trustworthy" | Any app can construct the same Intent against an exported component. Validate and authorise server-side identity, never the extras. |
| "Notifications with the same content can share a `PendingIntent`" | Same *filter* means same `PendingIntent`. Different content lives in extras, which are ignored by that comparison. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| `TaskStackBuilder` + `parentActivityName` | Framework-level, no library, and Up/Back converge | Static hierarchy only — cannot express "the parent depends on where the user came from" |
| Nav2 graph deep links | Whole parent chain built from the graph; intent filters generated at build time | Only as correct as the graph; auth redirects fight the automatic stack creation |
| Nav3 `Intent → List<NavKey>` | Explicit, unit-testable, trivially supports auth redirects and A/B entry points | You call it yourself; matchers for URI patterns need Navigation 3 1.2+ |
| `PendingIntent` reuse | Cheap; `FLAG_UPDATE_CURRENT` refreshes extras in place | `filterEquals` identity is a classic silent cross-item bug |
| Synthetic stacks | Consistent Back regardless of entry point | Creating 2–3 Activities on a cold start costs startup time on the exact path users judge most |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| Notification opening a detail screen | `TaskStackBuilder.addNextIntentWithParentStack` | Single-Activity app → seed the nav stack in `onCreate`/`onNewIntent` |
| Single-Activity Compose app | Map the `Intent` to a `List<NavKey>` (Nav3) or `handleDeepLink` (Nav2) | Multi-Activity → `TaskStackBuilder` |
| Deep link into a screen requiring sign-in | Insert the sign-in key into the synthesized stack with a `returnTo` | Never render the privileged screen and check auth inside it |
| Per-item notifications | A distinct `data` URI (or unique request code) **and** `FLAG_UPDATE_CURRENT` | One global notification → a constant request code is fine |
| Marketing links with campaign parameters | Strip and record parameters when seeding; never let them select the destination alone | The parameter is a real route argument → validate it explicitly |
| "Back should exit after a deep link" | Genuinely rare — measure before choosing it | Standard product expectation is a full synthetic stack |

### 10 · 🔍 How to observe it
```bash
# Fire the link exactly as the system would, and time the cold start
adb shell am start -W -a android.intent.action.VIEW \
    -d "https://example.com/orders/A-17" com.example.app

# The resulting task and the activity stack inside it
adb shell dumpsys activity activities | grep -E "Task\{|ActivityRecord\{"

# App Links verification state — the usual reason a link opens the browser instead
adb shell pm get-app-links com.example.app
```

Run each check twice: once from a fully killed app (`adb shell am force-stop` first) and once with the task already open, because launch mode makes those two paths diverge.

### 11 · 📚 References
- <https://developer.android.com/reference/androidx/core/app/TaskStackBuilder>
- <https://developer.android.com/develop/ui/views/notifications/navigation>
- <https://developer.android.com/guide/navigation/design/deep-link>
- <https://developer.android.com/guide/components/activities/tasks-and-back-stack>
- <https://developer.android.com/guide/navigation/navigation-3/basics>

---

## Predictive back

### 1 · In one line
When the user swipes from the edge, Android now shows *where Back will lead* while the finger is still moving, and the user can change their mind. Your app has to say in advance whether it wants to handle Back.

### 2 · The problem it solves
Your editor has unsaved changes, and Back should ask "Discard them?". For years you did this:

```kotlin
override fun onBackPressed() { if (dirty) askFirst() else super.onBackPressed() }
```

This runs after the swipe is over. Now the system wants to slide the screen aside *during* the swipe and show what is behind it. To do so it must know beforehand: will the app let me leave, or will it stop me? A method that decides at the end cannot tell it.

So the order is reversed. You register a **callback** and switch it on only while you have something to handle. If it is off, the system knows you will not interfere, and plays its animation. If it is on, the gesture is yours.

This has a deadline attached. For apps that target API 36, running on Android 16 or later, `Activity.onBackPressed()` is no longer called by default, and `KEYCODE_BACK` key events are no longer sent. The code still compiles, and your "Discard?" question simply never appears.

There was a second problem too. With a single `onBackPressed()` per Activity, every dialog, drawer and sheet had to be handled in one large `if`. Callbacks can be added by each part of the UI for itself.

### 3 · Example
The method that no longer works, the callback that replaces it, and a Compose sheet that follows the finger. In the last one, look at the `catch`: that is how you learn that the user changed their mind.

```kotlin
// ❌ Dead under the targetSdk 36 default on Android 16+: the platform no
// longer routes back here.
class EditorActivity : ComponentActivity() {
    override fun onBackPressed() {
        if (hasUnsavedChanges) showDiscardDialog() else super.onBackPressed()
    }
}

// ✅ View world: a lifecycle-scoped callback whose ENABLED flag is the state.
class EditorFragment : Fragment(R.layout.fragment_editor) {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        val callback = object : OnBackPressedCallback(false) {
            override fun handleOnBackPressed() = showDiscardDialog()
        }
        // Bound to viewLifecycleOwner: removed automatically at onDestroyView.
        requireActivity().onBackPressedDispatcher.addCallback(viewLifecycleOwner, callback)

        // Toggle isEnabled rather than adding/removing. Dispatch is LIFO over
        // ENABLED callbacks, so one that is always enabled takes every Back from the
        // callbacks added before it, and suppresses the system's back animation.
        viewModel.isDirty.observe(viewLifecycleOwner) { dirty -> callback.isEnabled = dirty }
    }
}

// ✅ Compose: progress-driven, and cancellation must restore the UI.
@Composable
fun EditorSheet(onDismiss: () -> Unit) {
    var dragProgress by remember { mutableFloatStateOf(0f) }

    PredictiveBackHandler(enabled = true) { progress: Flow<BackEventCompat> ->
        try {
            progress.collect { event -> dragProgress = event.progress }   // 0f..1f
            // collect returned normally => the gesture was COMMITTED.
            onDismiss()
        } catch (cancelled: CancellationException) {
            // The user released inside the cancel zone. Swallowing the exception
            // is correct HERE and only here: this API signals cancellation
            // through it by contract. Animate back to rest.
            dragProgress = 0f
        }
    }

    Box(Modifier.graphicsLayer { scaleX = 1f - dragProgress * 0.1f; scaleY = scaleX }) {
        // Sheet content.
    }
}
```

### 4 · Why it was designed this way
The system needs to know **before the gesture completes** whether the app will handle back, so it can decide whether to animate the app out of the way or let the app animate its own content. A callback that only fires at the end cannot supply that. Hence registration-in-advance (`registerOnBackInvokedCallback`) rather than notification-after-the-fact.

Making it a **dispatcher with priorities and a LIFO stack of callbacks** rather than a single override fixes the coupling: a bottom sheet registers a callback while it is open and removes it when it closes, and the Activity knows nothing about it. Making this the targetSdk 36 default moves apps toward consistent system animations; Android 16 also added a manifest opt-out, which the documentation calls temporary, so use it to buy time and not as a plan.

### 5 · 🏗️ How it works internally
- **Platform (API 33+):** `Window.getOnBackInvokedDispatcher().registerOnBackInvokedCallback(priority, callback)`. `PRIORITY_DEFAULT` is 0; `PRIORITY_OVERLAY` is a much larger constant used by system-drawn overlays. **API 34+** adds `OnBackAnimationCallback` with `onBackStarted(BackEvent)`, `onBackProgressed(BackEvent)` and `onBackCancelled()`. `BackEvent` carries `touchX`, `touchY`, `progress` (0f–1f) and `swipeEdge` (`EDGE_LEFT`/`EDGE_RIGHT`).
- **AndroidX bridge:** `OnBackPressedDispatcher` keeps an ordered list of your `OnBackPressedCallback`s and registers with the window on their behalf. (Since Activity 1.12 it is built on the NavigationEvent library, which is not tied to Android; the behaviour described here is the same.) Dispatch walks that list in **LIFO order** (last added, first asked) **over `isEnabled == true` callbacks only** and stops at the first one — Chain of Responsibility. `addCallback(lifecycleOwner, callback)` ties registration to that owner and removes it at `ON_DESTROY`; the overload without an owner never removes itself.
- The AndroidX dispatcher forwards supported animation callbacks to `OnBackPressedCallback.handleOnBackStarted/Progressed/Cancelled`, using `BackEventCompat` for source compatibility; actual gesture progress is available only where the platform supplies it.
- **Compose:** `BackHandler(enabled) { }` registers a plain callback through `LocalOnBackPressedDispatcherOwner`. `PredictiveBackHandler(enabled) { progress: Flow<BackEventCompat> -> … }` exposes the gesture as a `Flow`: **normal completion of `collect` means the gesture was committed**, and a `CancellationException` out of `collect` means the user cancelled.
- **The dispatch decision.** An enabled consuming callback at default/overlay priority hands back to your app and suppresses the system cross-activity/task animation — you own the visuals. If none exists, the system performs its animation. API 36's `PRIORITY_SYSTEM_NAVIGATION_OBSERVER` is the non-consuming exception.

### 6 · ⚠️ Caveats & gotchas
- 🔴 **`onBackPressed()` overrides are dead under the targetSdk 36 default on Android 16+** — they compile, are not called, and fail silently.
- **The manifest opt-out is temporary.** `android:enableOnBackInvokedCallback="false"`, on the application or a single Activity, disables predictive system animations and causes the platform to ignore `OnBackInvokedCallback`; AndroidX `OnBackPressedCallback` continues to work. It is documented for apps that have not migrated *yet*. (Do not confuse it with the opt-out for orientation and resizing limits, which really is gone at target 37.)
- **An always-enabled callback starves everything below it** *and* removes the system animation. Toggle `isEnabled`; never leave it permanently `true`.
- **`addCallback(callback)` without an owner never unregisters**, so back keeps being consumed by a screen the user already left.
- **Cancellation must restore state.** A sheet frozen at 60 % of its dismiss animation is the signature bug of a `PredictiveBackHandler` with no `catch`.
- **Heavy work in `onBackProgressed`/`collect` janks a system animation** running at gesture rate. Update a `graphicsLayer` value; do not re-layout.
- **Three-button navigation delivers a single click** with no start/progress/cancel. Both paths must work.
- **`ModalBottomSheet`, `Dialog` and drawers register their own callbacks.** Adding a `BackHandler` alongside them double-handles back.
- **`BackHandler(enabled = true)` inside a `LazyColumn` item registers per visible item** — all of them enabled, all pushed onto the same deque.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "Predictive back is just a new animation" | It is a dispatch-model change. Registration must happen in advance so the system can decide who animates. |
| "`BackHandler` gives me predictive progress" | `BackHandler` is the non-predictive callback. `PredictiveBackHandler` exposes the progress `Flow`. |
| "If I don't want the animation I can ignore all of this" | Under the targetSdk 36 default your `onBackPressed()` is not called. The manifest opt-out is meant as a stopgap; AndroidX callbacks are where you need to end up. |
| "Back always pops the navigation stack" | `OnBackPressedDispatcher` is general-purpose; navigation registers a callback like any other component and any enabled callback above it wins. |
| "I should migrate to the platform `OnBackInvokedCallback` directly" | AndroidX's dispatcher already performs the platform registration. Registering both is the bug, not the fix. |
| "Swallowing `CancellationException` is always wrong" | In `PredictiveBackHandler` it is the documented cancellation signal for the gesture. This is the narrow exception, not a general licence. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Dispatcher + LIFO callbacks | Each component owns its own back behaviour; the Activity `if/else` disappears | Ordering bugs are invisible: an enabled parent silently wins and nothing logs it |
| `addCallback(owner, cb)` | Automatic removal at `ON_DESTROY` | The owner-less overload compiles and leaks the callback |
| `PredictiveBackHandler` | Real progress-driven UI; cancel is a first-class outcome | Every gesture runs your block; work inside it competes with a system animation for frame time |
| Advance registration | The system knows who will handle back before the gesture ends | You must keep `isEnabled` in sync with state, and being wrong disables the system animation |
| Default at targetSdk 36 | Consistent back behaviour across the OS, with a temporary opt-out for migration | Legacy overrides fail silently when the default applies |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| "Discard unsaved changes?" confirmation | `OnBackPressedCallback` / `BackHandler`, `isEnabled` bound to dirty state | Nothing to confirm → register nothing and let the system animate |
| Custom sheet/drawer dismissal | `PredictiveBackHandler` driving the dismiss animation | Using `ModalBottomSheet` or `ModalNavigationDrawer` → they already register their own |
| Popping an in-app navigation stack | The navigation library's own callback | Nav3 → the `onBack` parameter of `NavDisplay` |
| Blocking back entirely | Almost never; treat it as a product decision requiring justification | A destructive in-progress operation → prefer a confirmation over a block |
| A back callback in a list item | Register once at the screen level, keyed on the selected item | Never per item — every visible row registers a competing callback |
| Migrating a legacy Activity | Replace `onBackPressed()` with `onBackPressedDispatcher.addCallback` | The Activity should just finish → remove the override entirely |

### 10 · 🔍 How to observe it
```kotlin
// Is anything intercepting back right now? This one line explains most
// "the system animation stopped working" reports.
fun ComponentActivity.logBackInterception() {
    Log.d("Back", "enabled callbacks = ${onBackPressedDispatcher.hasEnabledCallbacks()}")
}
```

On Android 13–14, Developer options → **Predictive back animations** enables the system animation for testing. Android 15+ removed that developer toggle; animations appear when the app participates. `adb shell input keyevent KEYCODE_BACK` and Espresso's `pressBack()` deliver a **non-predictive** back with no progress, so they verify only the commit path — cancellation needs a real gesture on a gesture-navigation device.

### 11 · 📚 References
- <https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture>
- <https://developer.android.com/guide/navigation/custom-back>
- <https://developer.android.com/about/versions/13/features/predictive-back-gesture>
- <https://developer.android.com/reference/android/window/OnBackInvokedCallback>
- <https://developer.android.com/reference/androidx/activity/OnBackPressedDispatcher>
- <https://developer.android.com/reference/kotlin/androidx/activity/compose/package-summary>

---

## LiveData 🟠

### 1 · In one line
`LiveData` is an older holder for a value that a screen observes. It delivers only while the screen is visible, and forgets the observer when the screen is destroyed. New Kotlin code uses `StateFlow`.

### 2 · The problem it solves
Coroutines were not always there. In 2017 a ViewModel told a screen about new data through a list of listeners, or through RxJava. Both shared one bug: the listener stayed registered after the screen was gone, unless somebody remembered to remove it (in RxJava, by clearing a `CompositeDisposable` in `onDestroyView`). The dead screen could not be freed, and sooner or later a callback touched it and crashed.

`LiveData` asked for the owner at the moment of observing: `observe(viewLifecycleOwner) { … }`. It could then remove the observer by itself when that owner was destroyed, and stay quiet while it was hidden. That one parameter prevented a whole family of crashes, which is why it spread so quickly and why you will find it in most apps written between 2018 and 2022.

`StateFlow` with `repeatOnLifecycle` now does the same with far more operators. `LiveData` is not deprecated, and code that uses it is not wrong. You need to be able to read it, and to know its two traps: values that are dropped, and values that are delivered twice.

### 3 · Example
The first trap, dropped values. `postValue` is the version of `value = …` that may be called from any thread.

```kotlin
// ❌ postValue on a progress stream: intermediate values are silently dropped.
class PostValueUploadViewModel : ViewModel() {
    private val _progress = MutableLiveData<Int>()
    val progress: LiveData<Int> = _progress

    fun upload(chunks: List<ByteArray>) {
        viewModelScope.launch(Dispatchers.IO) {
            chunks.forEachIndexed { index, chunk ->
                uploadChunk(chunk)
                // Each call overwrites mPendingData. If 10 %, 20 % and 30 %
                // are posted before the queued Runnable executes, observers
                // receive only 30 %. If the main thread drains between calls,
                // more than one value can be observed.
                _progress.postValue((index + 1) * 100 / chunks.size)
            }
        }
    }
}

// ✅ Choose the semantics explicitly instead of inheriting them.
class FlowUploadViewModel : ViewModel() {

    // Latest-state-wins, and honest about it. Assignment is thread-safe;
    // StateFlow conflates by equals(), which is the same trade-off made visible.
    private val _progress = MutableStateFlow(0)
    val progress: StateFlow<Int> = _progress.asStateFlow()

    // Each event goes to one collector only. Channel.send suspends when its buffer is
    // full instead of dropping an item. It is not a guarantee: an event can still be
    // lost if the collector is cancelled just as it receives it.
    private val _events = Channel<UploadEvent>(capacity = Channel.BUFFERED)
    val events: Flow<UploadEvent> = _events.receiveAsFlow()

    fun upload(chunks: List<ByteArray>) {
        viewModelScope.launch(Dispatchers.IO) {
            chunks.forEachIndexed { index, chunk ->
                uploadChunk(chunk)
                _progress.value = (index + 1) * 100 / chunks.size
                _events.send(UploadEvent.ChunkDone(index))
            }
        }
    }
}
```

**Why `postValue` drops, precisely:** the pending slot is a single field guarded by `mDataLock`, and the `Runnable` is scheduled only when that slot transitions from `NOT_SET` to a value. A second write while the slot is occupied is a plain assignment with no new scheduling. A corollary that bites in tests: `postValue(x); assertEquals(x, getValue())` fails, because `getValue()` still returns the *old* `mData` until the main-thread `Runnable` runs.

### 4 · Why it was designed this way
- **Versioning instead of replay flags.** Each observer wrapper stores `mLastVersion`, starting at `START_VERSION = -1`. `considerNotify` returns early when `wrapper.lastVersion >= liveData.version`. This is what makes "a new observer gets the current value exactly once" and "an existing observer is not re-notified after a rotation" both fall out of one rule.
- **Active/inactive as a lifecycle hook.** `onActive()`/`onInactive()` fire when the active-observer count crosses 0↔1, giving a place to start and stop the producer. `SharingStarted.WhileSubscribed` is the direct descendant of this idea.
- **`postValue` conflates on purpose.** It is designed for "latest state wins" UI, and it makes that trade-off cheap: one allocation-free flag and one main-thread `Runnable` regardless of how many background writes arrive.
- **Why it is now legacy for Kotlin.** `LiveData` predates coroutines being the standard. It has few operators, no backpressure vocabulary, no `suspend` integration, is Android-only (unusable in KMP or a pure-JVM domain layer), and uses `null` for both "no value yet" and a legitimate nullable value. Flow supplies the richer stream model; `collectAsStateWithLifecycle`/`repeatOnLifecycle` supply the lifecycle gate that was `LiveData`'s main advantage. It is **not formally deprecated** — the docs recommend Flow for Kotlin code.

### 5 · 🏗️ How it works internally
- Fields: `mData`, `mVersion` (from `START_VERSION = -1`), `mActiveCount`, `mObservers: SafeIterableMap<Observer<? super T>, ObserverWrapper>`, `mPendingData`, and the re-entrancy guards `mDispatchingValue` / `mDispatchInvalidated`.
- `observe(owner, observer)` wraps the observer in a `LifecycleBoundObserver`, itself a `LifecycleEventObserver`. `shouldBeActive()` is `owner.lifecycle.currentState.isAtLeast(STARTED)`; on `ON_DESTROY` the wrapper removes itself.
- `observeForever(observer)` uses an `AlwaysActiveObserver` that is always active and **never** self-removes. Every `observeForever` needs a matching `removeObserver`.
- `setValue(v)` asserts the main thread, does `mVersion++`, then `dispatchingValue(null)` which walks the observer map and calls `considerNotify` on each. The `mDispatchInvalidated` flag restarts the walk if an observer changes the value re-entrantly, so the last write wins and no observer sees a stale value.
- `postValue(v)` is the interesting one:
  ```java
  synchronized (mDataLock) { postTask = (mPendingData == NOT_SET); mPendingData = v; }
  if (!postTask) return;                       // a Runnable is already queued
  ArchTaskExecutor.postToMainThread(mPostValueRunnable);
  ```
  **One `Runnable` per burst.** Every background write between scheduling and execution only overwrites `mPendingData`. Observers see the last value; every intermediate value is dropped.
- `MediatorLiveData.addSource(source, onChanged)` observes `source` only while the mediator itself is active — which is why `map`/`switchMap` are lazy: the transformation never runs until somebody observes the *result*. `switchMap` removes the previous inner source before adding the new one.
- `asFlow()` bridges by `observeForever` inside a `callbackFlow`. `asLiveData(context, timeout)` produces a `CoroutineLiveData` that launches the block in `onActive` and cancels it `timeout` ms after `onInactive` — the default is **5 000 ms**, the same number as `SharingStarted.WhileSubscribed(5_000)`, for the same rotation reason.

### 6 · ⚠️ Caveats & gotchas
- **`postValue` drops intermediate values**, and `getValue()` immediately after `postValue` returns the previous value.
- **`observeForever` never self-removes.** Used from a ViewModel or a repository it retains the observer — and whatever it captures — for the life of the `LiveData`.
- **Value re-delivery on recreation looks like a duplicate event.** After rotation the new observer starts at `START_VERSION` and receives the current value, so a `LiveData<NavigationTarget>` navigates twice and a `LiveData<Snackbar>` shows twice.
- **`SingleLiveEvent` is a community workaround, not an API.** It notifies exactly one observer per value, so it silently breaks with two observers — which is exactly what a multi-pane or tablet layout introduces.
- **`distinctUntilChanged` compares with `equals`.** Mutating an object in place and re-setting the same reference is dropped as "unchanged".
- **`map`/`switchMap` run on the main thread**, so a non-trivial transformation there is jank.
- **No-value versus null is ambiguous.** `LiveData<T>.value` is nullable in Kotlin even when `T` is non-null, because a newly constructed `MutableLiveData<String>()` has no value until one is set.
- **`observe` from a Fragment must use `viewLifecycleOwner`.** Using `this` re-registers on every `onCreateView`, so a back-and-forth navigation accumulates observers and the UI updates N times.

### 7 · 🧠 Misconceptions
| Misconception | Reality |
|---|---|
| "`LiveData` is deprecated" | It is not. It is in maintenance and the documentation recommends Flow for Kotlin. Existing `LiveData` code is not a bug. |
| "`LiveData` is thread-safe" | `postValue` may be called from any thread and `setValue` may not. Neither protects the *value* itself — a mutable object inside is as unsafe as anywhere else. |
| "`SingleLiveEvent` solves the event problem" | It solves it for exactly one observer. Model one-off effects as a single-consumer `Channel`, or as state with an explicit "consumed" transition. |
| "`LiveData` prevents all leaks" | Only `observe(owner, …)` does. `observeForever` is a leak by construction unless you remove it. |
| "`StateFlow` is a drop-in replacement" | It requires an initial value, conflates by `equals()`, and has **no** lifecycle awareness of its own — you must pair it with `collectAsStateWithLifecycle`/`repeatOnLifecycle`. |
| "`Transformations.map` runs eagerly" | Nothing runs until the *result* has an active observer. That laziness is what makes long transformation chains free when the screen is hidden. |
| "`postValue` is just the async version of `setValue`" | It also changes delivery semantics from "every value" to "latest value per main-thread turn". |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Pro | ❌ Cost |
|---|---|---|
| Lifecycle-gated observers | Self-unregistering; the single biggest source of view-tree leaks disappeared | Only `STARTED`+ delivery, so it cannot express "keep working while backgrounded" at all |
| Versioned delivery | Late observers get the current value exactly once; no replay configuration | Re-delivery after recreation makes it structurally wrong for one-off events |
| `postValue` | Callable from any thread; a synchronized pending-slot update schedules at most one main-thread post per burst | Silent value loss — wrong for progress, animation and audit streams |
| `MediatorLiveData` | Real combinator with correct lazy subscription | Verbose next to `combine`; no `flatMapLatest`, `debounce`, `retry`, or backpressure vocabulary |
| Java/XML interop | Works with data binding and Java call sites with no adapters | Android-only: unusable in KMP or a pure-JVM domain layer; `null` also represents "not initialized" |
| Migration cost | `asFlow()` / `asLiveData()` allow incremental migration | Each bridge adds an observer/channel hop and a second lifetime to reason about |

### 9 · 🎯 When to use / avoid
| Scenario | Recommendation | Use instead when… |
|---|---|---|
| New Kotlin ViewModel exposing screen state | `StateFlow` + `collectAsStateWithLifecycle` | The consumer is Java or XML data binding → `LiveData`, or `asLiveData()` at the boundary |
| Existing large `LiveData` codebase | Leave it; convert at the boundary as screens are touched | A screen already migrating to Compose → convert that screen's flows |
| Progress, audit, or every-value streams | Choose explicitly: `StateFlow` for latest progress, a bounded `Channel` for one consumer, durable storage for audit | Broadcast only to active collectors → `SharedFlow` with explicit replay/buffer policy |
| One-off effects (navigate, snackbar, toast) | A `Channel` consumed once, or state with an explicit consumed flag | Never `SingleLiveEvent` — it breaks with a second observer |
| Sharing a value with a Java module | `LiveData`, or `StateFlow.asLiveData()` | Everything is Kotlin → skip the bridge |
| Domain/data layer, or KMP shared code | `Flow` | Never `LiveData` — it is an Android-only artifact |

### 10 · 🔍 How to observe it
```kotlin
// Subclass to make the active-observer transitions visible: this is where
// "why is my repository still polling?" is answered.
class TracedLiveData<T>(private val tag: String) : MutableLiveData<T>() {
    override fun onActive() { Log.d("LiveData", "$tag active, observers=${hasObservers()}") }
    override fun onInactive() { Log.d("LiveData", "$tag inactive") }
}

// At any point:
Log.d("LiveData", "observers=${vm.state.hasObservers()} active=${vm.state.hasActiveObservers()}")
```

For the `postValue` drop specifically: log inside the producer *and* inside the observer and compare counts. A producer emitting 100 values with 7 observed deliveries is the conflation, not a bug in your loop. `InstantTaskExecutorRule` (`androidx.arch.core:core-testing`) makes `postValue` synchronous in unit tests — which is convenient and also **hides this exact bug**, so assert the semantics you actually want.

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/architecture/livedata>
- <https://developer.android.com/kotlin/flow/stateflow-and-sharedflow>
- <https://developer.android.com/topic/libraries/architecture/coroutines>
- <https://developer.android.com/jetpack/androidx/releases/lifecycle>

---

## Exercises

**1. Where does it live?** For each, choose `remember`, `rememberSaveable`, a `ViewModel` field, `SavedStateHandle`, or a database: (a) the list of results from a search; (b) the search text; (c) a finished but unsent message; (d) whether a menu is open; (e) a download in progress that the user watches on this screen; (f) which of three steps of a checkout the user has reached.

**2. Predict the log.** `TraceViewModel` belongs to the Activity and prints `created` in `init` and `cleared` in `onCleared()`. The phone runs Android 14. What is printed when the user opens the app from its icon, rotates twice, presses Back, reopens the app, presses Home, the process is killed with `am kill`, and the user returns from Recents?

**3. Find both bugs.** The user goes forward to another Fragment and comes back, five times. LeakCanary now reports old `TextView`s, and a log line added inside `collect` prints six times for every message.

```kotlin
class ChatFragment : Fragment(R.layout.fragment_chat) {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        val list = view.findViewById<TextView>(R.id.messages)
        lifecycleScope.launch {
            viewModel.messages.collect { list.append(it) }
        }
    }
}
```

**4. Edit the stack.** The Navigation 3 stack is `[Home, Cart, Address, Payment]`. The payment succeeds. The user should see `Receipt`, and Back from there should lead to `Home`. Write the change. Then write a test for it that needs no Android device.

**5. A Back that never works.** A bottom sheet closes on Back. Since the last release, Back closes the sheet, but after that Back does nothing at all, and the system animation no longer appears. The code is `BackHandler { sheetOpen = false }`, always composed. What is wrong?

**6. Build it and break it.** Build the note screen from the opening with `SavedStateHandle`. Then prove each row of the survival table: rotate; switch to dark mode with `adb shell cmd uimode night yes`; press Home, run `am kill`, and return from Recents; swipe away and reopen. Write down what you expect *before* each one.

<details>
<summary>Answers</summary>

**1.** (a) A `ViewModel` field; it can be loaded again. (b) `SavedStateHandle`, because the ViewModel uses it to load the results. (c) A database: the user would be angry to lose it. (d) `remember`. (e) A `ViewModel`, if the download may stop when the user leaves; if it must finish, it is `WorkManager`'s job, and the screen only observes it. (f) `SavedStateHandle`, or simply the navigation back stack if each step is a screen.

**2.** `created` when the app opens. Nothing for the rotations. Nothing for Back: on Android 12+ the launcher Activity is only moved to the background. Nothing on reopening, since it is the same object. Nothing for the kill, because no code runs. `created` once more on return. So `created` twice, and `cleared` never. If you expected `cleared`, that is why it must not be the place where you save.

**3.** First, `lifecycleScope` is the Fragment's own scope. The Fragment survives on the back stack while its view is destroyed, so each `onViewCreated` adds another collector and the old ones are never stopped. Each old one holds an old `TextView`, and that is the leak. Second, even with `viewLifecycleOwner.lifecycleScope`, collection would continue while the app is in the background. The fix:

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.messages.collect { list.append(it) }
    }
}
```

There is a design problem left. Because the block now restarts, a flow that replays old values would append them again. Collect the whole list as state and *set* it, instead of appending.

**4.**

```kotlin
fun MutableList<NavKey>.finishCheckout() {
    val home = indexOfFirst { it is Home }
    subList(home + 1, size).clear()
    add(Receipt)
}

@Test
fun receiptSitsOnHome() {
    val stack = mutableListOf<NavKey>(Home, Cart, Address, Payment)
    stack.finishCheckout()
    assertEquals(listOf<NavKey>(Home, Receipt), stack)
}
```

If there is no `Home`, `indexOfFirst` returns -1 and the whole list is replaced by `[Receipt]`, which is acceptable: the list is never left empty.

**5.** The handler is always enabled, so it takes every Back, including those when the sheet is already closed, and does nothing with them. The system sees an enabled handler and therefore plays no animation. Write `BackHandler(enabled = sheetOpen) { sheetOpen = false }`.

**6.** The text survives the first three and is gone after the last. If it is gone after the *third*, it was in the ViewModel but not in the handle. If it survives the last, look at how you closed the app: only a swipe in Recents counts, not Home or Back.

</details>

---

## Precise definitions

A reference list, to come back to. Each entry ends with the mistake it prevents.

**Lifecycle `State`.** Where the owner is now, held by a `LifecycleRegistry`, in the order `DESTROYED < INITIALIZED < CREATED < STARTED < RESUMED`. `isAtLeast(x)` means `compareTo(x) >= 0`. `DESTROYED` sorts *below* `INITIALIZED`, which is why `isAtLeast(CREATED)` is false after destruction.

**Lifecycle `Event`.** The move between two states (`ON_CREATE`, `ON_START`, …). `Event.upFrom(state)` and `Event.downFrom(state)` connect the two. An observer that joins late is caught up by replaying the upward events, unless the owner is already `DESTROYED`; then it receives nothing.

**Configuration change.** The system replaces a component's `Configuration` object. By default the Activity is destroyed and recreated so that resources are chosen again. Rotation is one of about fifteen causes. Font size, language, dark mode and window resizing are the ones that break code tested only by rotating.

**Retained non-configuration instance.** An object passed from the dying Activity to its replacement through `ActivityThread`, inside the same process. It is a plain hand-over, not a copy and not saved anywhere, so it does not survive the process.

**Process death.** The process is ended by `SIGKILL`, a signal that cannot be handled or refused, from the low-memory killer (**LMKD**) or the system. All memory is gone. The task's saved `Bundle` is in `system_server` and survives. Swiping the app from Recents is *not* process death in this sense, because it also deletes that `Bundle`.

**Saved instance state.** A `Bundle` sent to `system_server` at `onSaveInstanceState` and returned when the task is restored. It travels over Binder, whose buffer of about 1 MB per process is shared by everything in flight. There is no safe size per `Bundle`; too much in total throws `TransactionTooLargeException`.

**`ViewModelStoreOwner`.** Whatever owns a `ViewModelStore` and decides when to `clear()` it: a `ComponentActivity`, a `Fragment`, a `NavBackStackEntry`, a Navigation 3 entry decorator. `ViewModelProvider` normally uses `String` keys, though the store itself accepts `Any?`. Choosing the owner is choosing the lifetime.

**Back stack entry.** In Navigation 2, a `NavBackStackEntry` is one destination that is also a `LifecycleOwner`, `SavedStateRegistryOwner` and `ViewModelStoreOwner`. Popping it clears its store. In Navigation 3, a `NavEntry` is only a key, content and metadata; `NavDisplay` and decorators add those scopes, identified by `NavEntry.contentKey`. Two entries with the same content key therefore share state by accident.

**Back and Up.** Back goes to where the user *was*. Up goes to the parent in your app's hierarchy, and may have to create screens the user never visited. They agree only when the user walked down the hierarchy.

**Idempotent block.** Running it twice with the same input leaves the same result as running it once. `repeatOnLifecycle` runs its block again on every start, so anything inside must tolerate that.

**Cold and hot producer.** A cold `Flow` starts its work once per collector. A hot one (`StateFlow`, `SharedFlow`, or a `callbackFlow` shared with `shareIn`) exists on its own. `launchWhenStarted` suspends only the *collector*, so a hot producer keeps going.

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

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `LifecycleOwner` / `LifecycleObserver` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) ✅ | Observers subscribe to state changes on a subject and are notified on transition; registration and removal are explicit. | Subject = `LifecycleRegistry`; Observers = `DefaultLifecycleObserver` / `LifecycleEventObserver`; the owner **holds** the registry, observers hold no reference back — dependency points observer → registry. |
| `LifecycleRegistry` | [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state) 🟡 | It holds a current state that determines which transitions are legal, but the states are enum constants, not polymorphic state objects with behaviour. | Context = `LifecycleRegistry`; State = `Lifecycle.State` enum; Transitions = `Lifecycle.Event`. Approximate because the behaviour lives in `sync()`, not in the states. |
| `repeatOnLifecycle` | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | The library fixes the launch/cancel/relaunch algorithm and the caller supplies the varying step. | Algorithm = the observer's start/stop loop; Hook = your `suspend` block. Approximate because the hook is a lambda parameter, not an overridden method. |
| `ViewModelProvider.Factory` | [Factory Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#factory-method) ✅ | Instantiation is deferred to an interface so the concrete `ViewModel` construction can vary per call site. | Creator = `ViewModelProvider.Factory`; Product = `ViewModel`; Client = `ViewModelProvider`; construction parameters = `CreationExtras`. The provider depends on the factory interface only. |
| `ViewModelStore` | Registry / Object Repository 🟡 | A keyed map that owns instance lifetime and cleanup. Not a GoF pattern — it is the classic *registry* idiom. | Registry = `ViewModelStore`; keys = `"…DefaultKey:" + className`; owner = `ViewModelStoreOwner`, which decides when `clear()` runs. |
| `SavedStateRegistry` / `SavedStateHandle` | [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) ✅ | An originator exports opaque state that a caretaker stores and later hands back, without the caretaker understanding it. | Originator = `SavedStateProvider` (screen / `SavedStateHandle`); Memento = `Bundle`; Caretaker = `SavedStateRegistry` → `system_server`. Same role `Bundle`/`rememberSaveable` play elsewhere in Android. |
| `LiveData` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) 🟡 | Observers are notified of value changes — but delivery is *gated* by a third party (the lifecycle) and *filtered* by a version counter, which plain Observer has no notion of. | Subject = `LiveData`; Observer = `Observer<T>`; Gate = `LifecycleOwner` via `LifecycleBoundObserver`; filter = `mVersion` vs `wrapper.mLastVersion`. |
| `MediatorLiveData` | [Mediator](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#mediator) ✅ | One object coordinates several colleagues so they never reference each other. | Mediator = `MediatorLiveData`; Colleagues = source `LiveData`s added with `addSource`; downstream observers depend only on the mediator. `map`/`switchMap` are built on it. |
| Nav2 `Navigator` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | The stack algorithm is fixed in `NavController`; *how* a destination is shown is swapped per destination type behind one interface. | Context = `NavController`; Strategy = `Navigator<D>`; Concretes = fragment / composable / dialog / activity navigators; lookup = `NavigatorProvider` by `@Navigator.Name`. |
| Nav3 `SceneStrategy` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ + Chain of Responsibility 🟡 | Interchangeable algorithms turn entries into a `Scene`; `NavDisplay` tries them in order until one claims the entries, falling back to `SinglePaneSceneStrategy`. | Context = `NavDisplay`; Strategy = `SceneStrategy.calculateScene`; the ordered list plus the `null` return is the chain. |
| Nav3 `entryProvider` | Factory Method 🟡 — **not** [Abstract Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) | It maps one key to one product type (`NavEntry`). There is no *family* of related products and no factory hierarchy, so calling it Abstract Factory is wrong. | Creator = the `entryProvider` lambda / DSL; Product = `NavEntry`; Client = `NavDisplay`. |
| Nav3 `NavEntryDecorator` | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) ✅ | Each decorator wraps an entry's content, adding a responsibility (saved state, `ViewModelStoreOwner`) while preserving the same rendering contract; they compose in list order. | Component = `NavEntry` content; Decorators = `rememberSaveableStateHolderNavEntryDecorator`, `rememberViewModelStoreNavEntryDecorator`; composition order = the `entryDecorators` list. |
| `OnBackPressedDispatcher` | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) ✅ | A back event walks a LIFO chain of handlers and stops at the first one willing to handle it; unhandled events fall through to the platform. | Handlers = `OnBackPressedCallback` (`isEnabled` is the "can handle" test); chain = the dispatcher's `ArrayDeque`; terminal handler = the system's default back. Same shape as touch dispatch and OkHttp interceptors. |
| `ActivityResultContract<I, O>` | [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) ✅ | It adapts an incompatible interface (Intent in, `resultCode`+Intent out) to the one the client wants (`I` in, `O` out). | Adaptee = the `Intent`/`onActivityResult` protocol; Adapter = the contract (`createIntent`/`parseResult`); Target = the typed callback; Client = `ActivityResultLauncher`. |
| `ActivityResultRegistry` | Registry + Memento 🟡 | It owns key→callback bindings and writes request-code mappings, launched keys and buffered raw results into `SavedStateRegistry` for recreation. | Registry = key ↔ request-code maps; Memento = registry state Bundle written into the owner's `SavedStateRegistry`. |
| `TaskStackBuilder` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) ✅ | A fluent builder assembles a complex product (`Intent[]` / `PendingIntent`) step by step, with construction separated from representation. | Builder = `TaskStackBuilder`; product = the `Intent` array; `getPendingIntent()` is the terminal build step. |
| `ViewModel` | **Not** a GoF pattern | It is a lifetime-scoped state holder. It is *not* the MVVM "ViewModel" role by definition either — it requires no binding and no view abstraction; it plays that role only if you use it that way. | See [06 · Architectural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md) for MVVM/MVI proper. |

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
Back is no longer a late callback; it is a system gesture with progress, cancellation, and commit. By default, for a target-36 app running on Android 16+, `onBackPressed()` is not called, so legacy code fails silently. Use `OnBackInvokedCallback`, AndroidX `OnBackPressedDispatcher`, or Compose `BackHandler`/`PredictiveBackHandler`. Setting `enableOnBackInvokedCallback="false"` turns predictive animations and platform callbacks off while AndroidX callbacks continue, but it is documented as a temporary step for migration.

### 11. Why did Google make predictive back the targetSdk 36 default rather than leaving it opt-in?
Because the animation is cross-app: the system must render the *previous* activity or launcher behind the user's finger while the gesture is still cancellable. That requires knowing before commit whether the app intends to consume back. `onBackPressed()` cannot answer that because it arrives after the decision; callback registration is the advance declaration the compositor needs. Android 16 provides a temporary opt-out, but the targetSdk default still moves every app, one Play deadline at a time, toward consistent behavior.

### 12. Production bug: a user picks a photo, and about one time in twenty the app comes back to an empty screen with no image and no error. Diagnose it.
This is process death while the picker is foreground. Your process is backgrounded and eligible for LMKD; the picker returns to a *recreated* Activity. `registerForActivityResult` handles routing only if Activity/Fragment launchers are registered unconditionally in the same order on every creation; Compose launchers likewise need a stable composition position. Registering only inside a click path leaves no matching registration when the result returns. The picked URI and any callback state must also survive the heap: put reconstruction state in `SavedStateHandle`, and take a persistable read grant when long-lived Photo Picker access is required. Reproduce with `adb shell am kill <package>` while the picker is up.

### 13. Why is `startActivityForResult` described as unfixable rather than merely ugly?
Three defects are structural, not cosmetic. First, the correlation key is a request code chosen by the developer (limited to 16 bits when Fragments were involved), so two independent modules — or a library and its host — can collide, and the compiler cannot detect it. Second, results arrive at a single `onActivityResult` override, which forces a `when` over request codes in the Activity/Fragment even when the caller is a nested component; a library cannot receive its own results without the host cooperating. Third, there is no typing: every call site hand-rolls `resultCode` checks and extra parsing, so a contract change fails at runtime. Fixing any of these requires changing the signature, which would break every caller — hence a parallel API. `ActivityResultRegistry` replaces the developer-chosen code with a generated one, replaces the override with per-call-site callbacks, and puts the marshalling behind a typed `ActivityResultContract`.

### 14. Production bug: a modal bottom sheet freezes halfway off-screen when the user starts a back swipe and then changes their mind. What is wrong?
The code is treating `PredictiveBackHandler`'s progress flow as fire-and-forget: it drives the sheet offset from `backEvent.progress` but only handles the completion path. When the user cancels, the flow collection throws `CancellationException` *inside* the handler block, so the code after `collect` never runs and the sheet is left at whatever offset the last event set. The fix is a `try { … } catch (e: CancellationException) { animate back to rest }` around the collection — normal return means committed, `CancellationException` means cancelled. This is the one place where catching `CancellationException` and not re-throwing is correct, because the exception is the API's cancellation *signal*, not the coroutine's own cancellation.

### 15. A screen saves its scroll position and a list of selected IDs into `SavedStateHandle` and crashes on some devices with `TransactionTooLargeException`. Explain the failure and the correct design.
Saved state is marshalled into a `Bundle` and sent through Binder to `system_server`. Binder has a fixed per-process transaction buffer of about 1 MB shared by all in-flight transactions, so there is no reliable per-screen or 500 KB safety line. Failure surfaces later during instance-state saving, not when the map is written, and depends on the combined state and concurrent transactions. Save *bounded identity, not content*: a scroll key and a small ID set may be fine; unbounded selections and loaded objects belong in Room/DataStore/network.

## ✅ Best practices checklist

🔴 = correctness or security; breaking it produces a bug you will ship. 🟠 = judgement call; defensible to deviate with a reason.

- [ ] 🔴 Collect UI flows with `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()`, never a bare `lifecycleScope.launch { flow.collect { } }`.
- [ ] 🔴 In Fragments, use `viewLifecycleOwner` for anything that touches the view hierarchy or a binding — the Fragment's own lifecycle outlives its view on the back stack.
- [ ] 🔴 Never hold a `View`, `Activity`, `Fragment`, or view-derived `Context` in a `ViewModel`; it outlives them across every configuration change.
- [ ] 🔴 Treat `ViewModel` as retained heap, not persistence: it survives rotation and nothing else.
- [ ] 🔴 Put only small, reconstructive values in `SavedStateHandle` / `rememberSaveable` / `onSaveInstanceState` — IDs and indices, not loaded content.
- [ ] 🔴 Persist anything the user would be angry to lose in Room, DataStore, files, or the server, not in saved state.
- [ ] 🔴 Test process death with `adb shell am kill <package>` after backgrounding. Rotation does not test it, and swiping from Recents is not process death — it deletes the saved `Bundle`.
- [ ] 🔴 Register Activity/Fragment Result launchers unconditionally and in the same order before `STARTED`; keep Compose launchers at stable composition call sites.
- [ ] 🔴 Do not rely on `onBackPressed()` — under the targetSdk 36 default on Android 16+ it is not called. Use `BackHandler`, `PredictiveBackHandler`, `OnBackPressedDispatcher`, or `OnBackInvokedCallback`.
- [ ] 🔴 Keep `OnBackPressedCallback.isEnabled` accurate; one that is always on takes every Back from the callbacks registered before it, and switches off the system animation.
- [ ] 🔴 Validate and authorise every deep-link destination before rendering privileged state — an incoming `Intent` is untrusted input, not navigation.
- [ ] 🔴 Make `NavKey`s `@Serializable` and free of non-serialisable payloads; a key holding a `Bitmap` or a lambda fails at restore, not at push.
- [ ] 🔴 Keep the `repeatOnLifecycle` block idempotent — it re-runs on every return to STARTED, so subscribing, logging, or firing analytics inside it double-fires.
- [ ] 🟠 Use Nav3 for new Compose-first work; stay on Nav2 where the app is Fragment-based or the migration cost exceeds the benefit.
- [ ] 🟠 Prefer `StateFlow` over `LiveData` in new code; keep `LiveData` at the boundary of Java or legacy modules and bridge with `asFlow()`/`asLiveData()`.
- [ ] 🟠 Model one-off effects as consumable state in the UI state object rather than reaching for `SingleLiveEvent`, which is silently wrong with two observers.
- [ ] 🟠 Avoid `LiveData.postValue()` for anything where intermediate values matter — it coalesces bursts and drops all but the last.
- [ ] 🟠 Scope each `ViewModel` to the smallest owner whose lifetime matches the sharing requirement: entry < Fragment < nav graph < Activity.
- [ ] 🟠 Reach for `android:configChanges` only when you can genuinely re-read every affected resource; the default recreate path is correct far more often than the manual one.
- [ ] 🟠 Build adaptive layouts instead of relying on an orientation lock — restrictions are ignored by default at `sw≥600dp` for target 36, and the API 36 compatibility opt-out is unavailable at target 37.
- [ ] 🟠 Build synthetic back stacks with `TaskStackBuilder` for notification and deep-link entry points so Up has somewhere to go.
- [ ] 🟠 Log the identity hash of the `ViewModelStore` and the owner in debug builds; the "which owner am I actually attached to" question is otherwise guesswork.

---

You can now decide where each piece of a screen's state belongs, stop its work when it is hidden, move between screens and get answers back, and prove all of it with `am kill`.

**Next on the [README's route](README.md): [chapter 04](04-compose-internals-and-state.md)**, which teaches the Compose you have been borrowing here, and then 05. If your app has XML layouts, read [chapter 08](08-view-system-and-recyclerview.md) after those. The link below follows the file numbers.

**Previous:** [← 06 · App Components, Manifest & Resources](06-app-components-manifest-resources.md) · **Index:** [README](README.md) · **Next:** [08 · The Classic View System & RecyclerView →](08-view-system-and-recyclerview.md)
