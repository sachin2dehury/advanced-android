# 06 · App Components, Manifest & Resources

> An Android app has no `main()` that you write. You hand the phone a list of doors into your app, and the system decides when to open one, when to shut the building, and when to start it again. Most of the strange rules in this chapter follow from that one fact.

You need Kotlin classes and lambdas (chapter 01) and a rough idea of `launch` (chapter 03). You do not need to know Compose; the few lines of it here are explained where they appear, and chapter 04 teaches it. A `ViewModel` appears in a few examples. For now, read it as "an object that keeps a screen's data"; chapter 07 teaches it properly.

1. **Start here:** [a screen that will not open](#-beginner-mental-model--60-second-intuition), and what happens between tapping an icon and seeing the first screen.
2. **The doors:** [Four components](#the-four-app-components) · [Activity lifecycle](#activity--its-lifecycle) · [Intent](#intent--intent-resolution) · [PendingIntent](#pendingintent) · [Launch modes & tasks](#launch-modes--tasks) · [Package visibility](#package-visibility) · [Deep linking](#deep-linking--app-links) · [Fragment](#fragment) · [Service](#service) · [BroadcastReceiver](#broadcastreceiver) · [ContentProvider](#contentprovider)
3. **The list, and starting up:** [Manifest](#the-manifest-line-by-line) · [Process start](#process-start--activitythread) · [App Startup](#app-startup-androidxstartup) · [Processes](#processes)
4. **Text, images and layouts:** [Resources](#resources) · [Localisation](#localisation--i18n)
5. **Test yourself:** [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1, then in parts 2 and 4 read subsections 1 to 3 of each section (what it is, the problem, the example) and the exercises. Subsections 4 and 5 explain the design and the internals. Come back for those, and for part 3, once you have built something with two or three screens.

Checked in December 2026 against Android 17 (API 37) and Android Gradle Plugin 9.5.3, with `targetSdk` 36, the level Google Play requires. Commands are written for a Windows terminal. `findstr /i "one two"` keeps the lines that contain either word, so on macOS or Linux write `grep -iE "one|two"` instead, and `cat` for `type`. Where a command ends in `\` and goes on below, type it as one line on Windows, without the `\`.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The bug: a screen that will not open

An **Activity** is a class that shows one window of your app. Here are two, and a button that goes from the first to the second:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Button(onClick = {
                startActivity(Intent(this@MainActivity, SettingsActivity::class.java))
            }) { Text("Settings") }
        }
    }
}

class SettingsActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { Text("Settings screen") }
    }
}
```

The part inside `setContent { … }` says what the window shows. It is written with **Compose**, Android's toolkit for screens: `Text` shows words, and `Button` runs the code in `onClick` when it is tapped. That is all the Compose you need for this chapter.

It compiles. Tap the button and the app crashes:

```text
android.content.ActivityNotFoundException: Unable to find explicit activity class
{com.example.shop/com.example.shop.SettingsActivity}; have you declared this activity
in your AndroidManifest.xml ...?
```

The class is right there in the app. Why can Android not find it? Because Android never looked in your code. It looked in a list.

### Step 1: the list

Every app contains a file called `AndroidManifest.xml`, the **manifest**. It lists the parts of the app that the system may start:

```xml
<application android:label="Shop">
    <activity android:name=".MainActivity" android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>

    <activity android:name=".SettingsActivity" android:exported="false" />
</application>
```

The last `<activity>` line is the fix. Read the rest like this:

- `android:name=".MainActivity"` is the class to create.
- The `<intent-filter>` with `MAIN` and `LAUNCHER` says "show an icon for this one on the home screen".
- `android:exported` says whether *other* apps may open this door. The home screen is another app, so `MainActivity` must be `true`. Nobody outside needs Settings, so it is `false`.

When the app is installed, Android reads this file once and keeps its contents. From then on it can answer "what can this app do?" without running a line of your code. That is also how your icon and name appear on the home screen while your app is not running.

### Step 2: the tap

You tap the icon. The home screen (its technical name is the **launcher**) does not start your app itself. It asks the system, using a small message called an **Intent**: "open `com.example.shop/.MainActivity`". Your own button did the same thing with `startActivity(Intent(…))`.

The part of Android that receives these requests is one long-lived process called **`system_server`**. It checks its list, checks that the caller is allowed in, and decides what to do.

### Step 3: waking the app

A **process** is a running program with its own private memory. Each app gets its own, so one app cannot read another's data. If your app is not running, `system_server` has one created. The new process then runs, in this order:

1. **your `ContentProvider`s**, a kind of component used for sharing data. Libraries often add one, so some library code can run before any of yours;
2. **`Application.onCreate()`**, if you wrote an `Application` class;
3. **`MainActivity.onCreate()`**, where you describe the screen;
4. **`onStart()` and `onResume()`**, after which the first picture is drawn.

While this happens the user sees a plain window with your icon, which Android draws for you. Android 12 made this **splash screen** standard; the `androidx.core:core-splashscreen` library gives older versions the same look.

```mermaid
flowchart LR
    T["Tap on icon"] --> S["system_server: is it in the list? is the caller allowed?"]
    S -- "not running" --> P["New process"]
    P --> C["ContentProviders"] --> A["Application.onCreate"]
    A --> M["MainActivity.onCreate, onStart, onResume"]
    S -- "already running" --> M
    M --> F["First frame on screen"]
```

You can watch it. Run this, then tap the icon:

```bash
adb logcat -s ActivityTaskManager:I
```

The line to look for resembles `Displayed com.example.shop/.MainActivity for user 0: +612ms`. That is the time from the request to your first frame.

Starting with no process is a **cold start**, and it is the slow case. If the process is alive but the Activity must be created again, it is a **warm start**. If both are still there and are only brought to the front, it is a **hot start**.

### Step 4: how it ends

You do not decide this either. Suppose the user has typed half a message on your screen:

| What happens | Activity object | Process | A small saved note |
|---|---|---|---|
| The phone is rotated | Replaced by a new one | Stays | Kept |
| The app is in the background and Android needs memory | Gone | Gone, with no warning to your code | Kept by `system_server` |
| The user swipes the app away in Recents | Gone | Usually gone | **Deleted** |

The "small saved note" is a `Bundle`: a little map of simple values that the system keeps for you. In the first two cases the user expects to find the screen as they left it, and in the second your app has to rebuild it from that note alone. Chapter 07 is about doing this well. Here, remember that your process can vanish at any time while it is in the background.

### Step 5: there are four kinds of door

An Activity is for showing something. There are three other reasons the system may need your app, and each has its own kind of class. Together they are the four **components**:

| Someone needs… | Component | Everyday example |
|---|---|---|
| to show a screen | `Activity` | Tapping an icon or a notification |
| to keep something running that the user can notice | `Service` | Music playing while the phone is locked |
| to tell you that something happened | `BroadcastReceiver` | The phone has finished starting |
| data that your app owns | `ContentProvider` | A mail app attaching a file you shared |

Anything else you write, such as a repository, a `ViewModel` or a composable, is an ordinary class that only your own code can reach.

### One more word: `Context`

You will see `context` passed everywhere. A **`Context`** is an object through which your code reaches the system: starting an Activity, reading a string, opening a file. There are two you will use:

- An **Activity** is itself a `Context`. It knows the screen's theme and size, and it dies with the screen.
- The **application context**, `context.applicationContext`, lives as long as the process and knows nothing about any screen.

Use the Activity for anything visual. Use the application context for anything that outlives the screen. If a long-lived object keeps hold of an Activity, the dead Activity and all its views cannot be freed from memory. That is called a **leak**.

### The whole model

| You saw | Its name | What to read for more |
|---|---|---|
| The list Android reads at install | the manifest | [Manifest](#the-manifest-line-by-line) |
| The request to open something | `Intent` | [Intent](#intent--intent-resolution) |
| The process waking up | cold start | [Process start](#process-start--activitythread) |
| `onCreate`, `onStart`, `onResume` | the lifecycle | [Activity](#activity--its-lifecycle) |
| Doors that others may open | `exported` | [Four components](#the-four-app-components) |

---

## The four app components

🟢 **Do this:** treat the manifest as a contract with the system, and every exported component as if it were a public web address.

### 1 · In one line
A component is a class that the system itself can start. There are four kinds, and you list each one in the manifest. (One exception: a `BroadcastReceiver` can also be registered in code while your app runs.)

### 2 · The problem it solves
A program on a desktop owns its own life: it starts at `main()`, and stops when it decides to. A phone cannot work that way.

- The home screen must show your icon and name **while your app is not running**.
- Play must decide whether a phone can install your app **before any of your code runs**.
- A photo app must be able to hand a picture to your app when your app is closed, and have it open with that picture in hand.
- When memory runs short, the system must be free to end your process, and the user should not notice.

Android cannot answer these by searching your code for classes. Reading your code needs a running process, and a process should not be started before the system knows the request is allowed. So the information has to be available beforehand. That is the manifest's job: it moves the knowledge from run time to install time.

### 3 · Example
Your app should appear when the user shares a photo from another app. That needs a door that other apps may open, so it is `exported`, and whatever comes through it must be checked. The XML that belongs in the manifest is shown as a comment above the class.

```kotlin
// The declaration is the contract. This Activity is reachable by other apps
// (exported), so treat everything arriving in `intent` as untrusted input.
//
// <activity
//     android:name=".share.ReceiveShareActivity"
//     android:exported="true">
//     <intent-filter>
//         <action android:name="android.intent.action.SEND" />
//         <category android:name="android.intent.category.DEFAULT" />
//         <data android:mimeType="image/*" />
//     </intent-filter>
// </activity>
class ReceiveShareActivity : ComponentActivity() {

    private val viewModel: ShareViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // ❌ Never: intent.getStringExtra("path").let { File(it).readBytes() }
        //    A caller from any UID controls that string.
        // ✅ Accept only a content:// URI that belongs to somebody else.
        val shared: Uri? = IntentCompat.getParcelableExtra(intent, Intent.EXTRA_STREAM, Uri::class.java)
        if (shared == null || shared.scheme != ContentResolver.SCHEME_CONTENT || isOurs(shared)) {
            finish()
            return
        }
        viewModel.importSharedImage(shared)
    }

    // The sender can also name one of YOUR private files, for example through your own
    // FileProvider. You may read it, so your app would hand out its own secret.
    private fun isOurs(uri: Uri): Boolean {
        val authority = uri.authority?.substringAfterLast('@') ?: return true   // "0@name" = user 0
        return packageManager.resolveContentProvider(authority, 0)?.packageName == packageName
    }
}
```

### 4 · Why it was designed this way

| Force | Design consequence |
|---|---|
| Memory pressure | Any process is killable at any time, so entry points must be re-enterable from a cold heap. |
| Frame deadline | Lifecycle callbacks run on the main `Looper`; component start-up cost is directly user-visible. |
| Security sandbox | Cross-UID reachability has to be decidable by `system_server` alone, without executing app code. |
| Fragmentation | Behaviour is gated on `targetSdk` so old declarations keep old semantics forever. |
| Battery | Components the OS starts (receivers, services) must be throttleable centrally, not per app. |

### 5 · 🏗️ How it works internally
At install, `PackageManagerService` parses the APK's **binary** `AndroidManifest.xml` into `ParsedActivity` / `ParsedService` / `ParsedProvider` / `ParsedActivity` (receiver) objects held in `system_server`. (A receiver really is parsed into the same `ParsedActivity` type as an Activity.) It then indexes their intent filters into `ComponentResolver`'s `IntentResolver` tables, keyed by action, URI scheme, authority (the host part of a URI) and MIME type (the "kind of file" label, such as `image/png`). A start request is matched against that index, not against your classes.

Only after `ActivityTaskManagerService` / `ActivityManagerService` has decided the request is legal does anything of yours load: `ActivityThread` resolves the class through `LoadedApk`'s `ClassLoader` and `Instrumentation` constructs it. Two consequences fall out immediately:

- A class that exists but is not declared is **unreachable**. Your own `startActivity()` for it throws; the system simply never starts it, and tells nobody.
- A declared class that does not exist fails with `ClassNotFoundException` when it is *started*, not when the app is installed. A class renamed by hand, or removed by the code shrinker, therefore appears as a crash on users' phones.

| Component | Started by | Runs on | Typical cost | Ends when |
|---|---|---|---|---|
| `Activity` | `startActivity`, launcher, deep link, `PendingIntent` | Main thread, owns a window + `ActivityRecord` | Window + `ViewRootImpl` + theme inflation | `finish()`, Back, task removal, process death |
| `Service` | `startService`/`startForegroundService`, `bindService` | Main thread, no window | Cheapest component; the *policy* around it is expensive | `stopSelf`/`stopService`, last unbind, system reclaim |
| `BroadcastReceiver` | Broadcast dispatch (manifest or runtime) | Main thread, object discarded after `onReceive` | Can fork a whole process for one callback | `onReceive` returns (or `goAsync()` result finishes) |
| `ContentProvider` | Any `ContentResolver` call, **and unconditionally at process start** | Main thread for `onCreate`, Binder thread pool for calls | Paid on *every* cold start whether used or not | Process death only |

**Binder** is Android's way of calling a method in another process. Each process keeps a small pool of threads to receive such calls.

### 6 · ⚠️ Caveats & gotchas
- `android:exported` is **mandatory** for any component with an `<intent-filter>` when `targetSdk >= 31`; omitting it is a build failure, and blindly setting `true` to fix the build is the most common way to ship an unintended IPC surface.
- A component declared in a library manifest is merged into yours and is yours to defend. Review the merged manifest, not your source manifest.
- Manifest-declared components cannot be added, removed or renamed at runtime — only enabled/disabled. Feature flags that gate a component must use `setComponentEnabledSetting`, and that state persists across updates. By default the call also kills your process; pass `DONT_KILL_APP` to avoid that.
- R8 keeps manifest-referenced classes automatically, but not classes referenced only from `android:name` strings you build dynamically.
- `android:name=".Foo"` is short for "`Foo` in the package given by `namespace` in `build.gradle.kts`". The app's identity on the device, `applicationId`, is a separate setting. Changing `namespace` therefore changes which class every relative name means.

### 7 · 🧠 Misconceptions
- *"My app starts at `Activity.onCreate()`."* — Six framework phases run first: fork, `ActivityThread.main()`, `bindApplication`, `attachBaseContext`, every `ContentProvider.onCreate()`, then `Application.onCreate()`.
- *"The manifest is boilerplate the IDE manages."* — It is the only description of your app that `system_server` and Play ever read. Most cross-app security incidents are manifest bugs.
- *"There are four components plus `Application`."* — `Application` is a per-process object with no `ComponentName`, no intent filter, and no way to be started from outside.
- *"An `<intent-filter>` restricts who can call me."* — It *advertises* what you accept. Any UID can send an explicit intent to an exported component that has no filter at all.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| The OS can start, kill and restart you with zero cooperation, which is what makes 2 GB devices usable | Lifecycle is externally driven; correctness depends on callbacks you do not call |
| Install-time parsing means routing/permission decisions cost no app CPU and no cold start | Component set is frozen at build; runtime flexibility is limited to enable/disable |
| Cross-app composition (share, pick, view) works between apps that never knew about each other | Every exported component is IPC attack surface, ~1 MB Binder buffer shared per process |
| Play can filter installs by `<uses-feature>`/`<uses-sdk>` before download | A library's manifest entry becomes your permission, your provider, your startup cost |

### 9 · 🎯 When to use / avoid

| Use a real component when… | Use instead… |
|---|---|
| The OS, another app, or a notification must reach you from a dead process | An in-process class, `Flow`, or a repository — no manifest entry needed |
| You publish structured data or files across the UID boundary | Direct function calls inside your module |
| You must react to a system event that only fires as a broadcast | `WorkManager` constraints (`NetworkType`, `requiresCharging`) which the OS batches for you |
| You need a user-visible ongoing task with a notification | `WorkManager` for deferrable work — it survives reboot and respects Doze |
| You need an entry point for a widget, tile or app shortcut | A destination inside your existing single Activity |

### 10 · 🔍 How to observe it
```bash
# Everything system_server knows about you, parsed from the manifest at install:
adb shell dumpsys package com.example.app

# The resolver table — what your filters actually matched into (sed runs on the phone):
adb shell "dumpsys package com.example.app | sed -n '/Activity Resolver Table/,/Receiver Resolver Table/p'"

# Ask the resolver a question directly, bypassing your app's package visibility:
adb shell cmd package query-activities -a android.intent.action.SEND -t image/png
```
In Android Studio, **Build → Analyze APK → AndroidManifest.xml** shows the merged, binary-decoded manifest that actually shipped — not the source file.

### 11 · 📚 References
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>
- <https://developer.android.com/about/versions/12/behavior-changes-12#exported>
- <https://developer.android.com/guide/topics/manifest/activity-element>

---

## Activity & its lifecycle

🟢 **Do this:** save as you go, treat `onStop` as the last callback you will realistically get, and `onDestroy` as tidying up that may never happen.

### 1 · In one line
An Activity is one window of your app. Its **lifecycle** is the set of methods the system calls to tell it "you exist", "you can be seen", "you have the user's attention", and the reverse.

### 2 · The problem it solves
Your app shows a camera preview. The user presses Home. If the camera keeps running, the battery drains and other apps cannot use it. So the app has to be told that it is no longer visible.

One "closed" event would not be enough, because three different things can happen:

- The window is **no longer visible**, but may come back in a second.
- The Activity object is **destroyed**, perhaps only to be replaced after a rotation.
- The whole **process is gone**, and no code of yours runs at all.

Here is the order in the ordinary case. Opening a screen: `onCreate`, `onStart`, `onResume`. Pressing Home: `onPause`, `onStop`. Coming back: `onRestart`, `onStart`, `onResume`. Leaving for good: `onPause`, `onStop`, `onDestroy`.

```mermaid
stateDiagram-v2
    [*] --> Created: onCreate
    Created --> Started: onStart (visible)
    Started --> Resumed: onResume (has focus)
    Resumed --> Started: onPause
    Started --> Created: onStop (not visible)
    Created --> [*]: onDestroy (may never come)
```

Going up, every step is announced. Coming down, the last one is not guaranteed. `onPause` and `onStop` are notices you will receive. `onDestroy` is a courtesy you may not receive. `onSaveInstanceState`, which writes the small saved note from the opening, is the only one whose result outlives the process.

### 3 · Example
A checkout screen. Look at what each method is *not* trusted with. `registerForActivityResult` asks another screen for an answer, here a scanned card; chapter 07 explains it.

```kotlin
class CheckoutActivity : ComponentActivity() {

    private val viewModel: CheckoutViewModel by viewModels()

    // Must be registered before STARTED — field initialiser or onCreate, never onResume.
    private val scanPayment = registerForActivityResult(ScanCardContract()) { card ->
        card?.let(viewModel::onCardScanned)
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { CheckoutScreen(viewModel, onScan = { scanPayment.launch(Unit) }) }
    }

    override fun onStop() {
        super.onStop()
        // The draft is already saved as the user types. This is only a last flush:
        // it must not block the main thread, and it may be cut short.
        viewModel.persistDraftOrder()
    }

    override fun onDestroy() {
        super.onDestroy()
        // ❌ Wrong: `if (isFinishing) clearCart()` alone — a low-memory kill
        //    never reaches this line at all, so it is not a correctness hook.
        // ✅ Right: it is only an optimisation signal.
        if (isFinishing && !isChangingConfigurations) {
            analytics.log(CheckoutAbandoned(viewModel.stage))
        }
    }
}
```

### 4 · Why it was designed this way
Two forces shaped it. **Memory pressure** means the system must be able to kill a process with no warning at all — so nothing can be promised at destruction time; the state you need must already be written. **The frame deadline** means every callback runs on the main thread and blocks the next frame, so the protocol is deliberately coarse: a handful of callbacks rather than fine-grained visibility events.

The result is asymmetric and that asymmetry is the whole design: *entering* a state is announced reliably, *leaving existence* is not.

### 5 · 🏗️ How it works internally
`system_server` holds an `ActivityRecord` and sends `ClientTransaction`s carrying lifecycle items; `TransactionExecutor` in your process computes the path from the current state to the requested one and calls the intermediate callbacks itself. That is why you can never receive `onResume` without `onStart` — the executor synthesises the missing steps.

| Callback | Fires when | Guaranteed? | Right use |
|---|---|---|---|
| `onCreate(Bundle?)` | Instance created | Yes | Inflate/compose, wire ViewModel, restore from `SavedStateHandle` |
| `onStart()` | Becoming visible | Yes | Register visible-only observers |
| `onResume()` | In the foreground, ready for input. In multi-window several Activities can be resumed and only one has focus | Yes | Start camera/sensors/animations |
| `onTopResumedActivityChanged(Boolean)` | API 29+, gains/loses *the* top slot in multi-window | Yes on API 29+ | Exclusive resources (single camera) |
| `onPause()` | Losing focus (may still be visible) | Yes | Stop input-driven work only — runs *before* the next activity resumes, so keep it under a few ms |
| `onStop()` | No longer visible | Yes, while the process lives | Release visible-only resources; last realistic durable-save point |
| `onSaveInstanceState(Bundle)` | Before the instance becomes killable | Only if the system may restore it | Small transient UI state |
| `onDestroy()` | Finishing or config-change recreation | **No** — never runs if the process is killed | Cancel scopes, null out references |
| `onNewIntent(Intent)` | Re-delivery to an existing instance | Only when an instance is reused ([launch modes](#launch-modes--tasks)) | Handle notification/deep-link re-entry |

**Ordering fact that catches everyone:** per the `Activity` reference, `onSaveInstanceState()` "will occur **after** `onStop()` for applications targeting platforms starting with `Build.VERSION_CODES.P`"; for earlier targets it occurs before `onStop()` with no guarantee relative to `onPause()`. Everything after that point is "state already saved" territory — which is precisely when `FragmentTransaction.commit()` throws.

**After `onStop()` you are living on borrowed time.** Once nothing in the process is visible or otherwise important, the process is **cached**. Android may freeze it so that no code runs at all (Android 14 made this consistent), and may kill it later without a callback. Work *started* in `onStop()` often finishes, but nothing promises it. Save important input while the user is typing, and treat `onStop()` as the last convenient moment rather than the plan.

**Discriminating the three destructions.** In `onDestroy`, `isFinishing()` and `isChangingConfigurations()` partition the reasons:

| `isFinishing` | `isChangingConfigurations` | Meaning | ViewModel |
|---|---|---|---|
| `true` | `false` | Real finish: `finish()`, or Back (except on the first screen, see below) | `onCleared()` runs |
| `false` | `true` | Rotation / night mode / window resize | Retained, `onCleared()` does **not** run |
| `false` | `false` | The system is destroying this Activity but expects to recreate it, as "Don't keep activities" does | `onCleared()` runs; the saved `Bundle` is kept |

If the *process* is killed there is no row, because no callback runs at all. Swiping the app away in Recents finishes the task, but the process is often killed immediately, so do not count on `onDestroy()` there either.

**Back on the first screen.** Since Android 12, Back on the launcher Activity at the bottom of its task no longer finishes it. The task moves to the background, as if the user had pressed Home, so the next tap on the icon is quick.

`ComponentActivity` (androidx.activity) layers the parts you actually use on top: `LifecycleRegistry`, `SavedStateRegistry`, `ViewModelStore` (retained across configuration change via `NonConfigurationInstances`), `ActivityResultRegistry`, and `OnBackPressedDispatcher` bridged to the platform `OnBackInvokedCallback`. See [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md).

### 6 · ⚠️ Caveats & gotchas
- `onPause()` runs **before** the incoming activity's `onResume()` and delays it. Disk or network work there is a measurable navigation stutter.
- Since `targetSdk` 36, orientation and resize locks are ignored on displays with `smallestWidth ≥ 600dp`, so "we don't handle rotation, we locked portrait" is no longer a strategy on tablets and foldables.
- With `targetSdk` 36 on Android 16+, `onBackPressed()` is no longer called by default. Migrate to `OnBackPressedDispatcher` / `BackHandler` ([chapter 07](07-lifecycle-viewmodel-navigation.md#predictive-back)). Setting `enableOnBackInvokedCallback="false"` in the manifest is documented only as a temporary opt-out.
- `onSaveInstanceState`'s `Bundle` is parcelled through Binder into `system_server`'s memory — it counts against the ~1 MB per-process Binder buffer and against system memory for every app on the device. A few tens of KB is the honest ceiling.
- Config-change recreation is not the same as process death. Testing rotation proves nothing about `adb shell am kill`.

### 7 · 🧠 Misconceptions
- *"`onDestroy` is where I release things."* — It is where you release things *when you get the chance*. The durable version of that logic belongs in `onStop` or a `ViewModel.onCleared`, and the real durable version belongs on disk.
- *"`onPause` means the user left."* — In multi-window and above dialogs the activity is paused but fully visible. `onStop` means invisible.
- *"`onStart`/`onStop` are cheap so I can do work there."* — They are on the navigation critical path; both are inside the frame budget of a screen transition.
- *"`onSaveInstanceState` runs before `onPause`."* — For apps targeting API 28+ it is after `onStop`. For older targets it was before `onStop`, with no promise about `onPause`.
- *"`onRestoreInstanceState` always runs if `onSaveInstanceState` ran."* — It runs only when the system actually recreates the activity from saved state; a genuine finish discards the bundle.

### 8 · ✅❌ Pros & cons

| Aspect | Callback lifecycle | Cost |
|---|---|---|
| Memory | System can reclaim any backgrounded process immediately | Every screen must be reconstructible from `Bundle` + disk |
| Battery | Explicit invisible signal lets apps stop sensors/animation | Missing the signal costs battery silently, with no crash |
| Latency | Coarse protocol, ~6 callbacks per transition | All main-thread; each one is inside the transition's frame budget |
| Correctness | Deterministic ordering, synthesised by `TransactionExecutor` | Asymmetric guarantees are the #1 source of "works on my device" bugs |
| Testability | `ActivityScenario.moveToState()` drives it exactly | Process death still needs `adb shell am kill` — no unit test covers it |

### 9 · 🎯 When to use / avoid

| Put it here | Not here |
|---|---|
| UI-visibility work → `onStart`/`onStop` | Business logic → `ViewModel`, which survives configuration change |
| Exclusive hardware → `onResume`/`onPause` | Long work in `onPause` → it blocks the next screen |
| Small transient UI state → `SavedStateHandle`, or `rememberSaveable` in Compose | Large state in `onSaveInstanceState` → `TransactionTooLargeException` |
| Durable user data → saved as the user edits, with a last flush in `onStop` | Durable user data saved *only* in `onStop` or `onDestroy` → may be cut short or never run |
| Reason-for-destruction analytics → `isFinishing`/`isChangingConfigurations` | Correctness decisions based on those flags → a kill skips them |

### 10 · 🔍 How to observe it
```bash
# Real process death: the only honest test of your restoration path.
adb shell am kill com.example.app      # then re-open from Recents

# Force the config-change path on demand:
adb shell cmd uimode night yes
adb shell settings put system user_rotation 1

# Which activities exist, in which task, in which state:
adb shell dumpsys activity activities | findstr /i "ActivityRecord state="
```
Developer options → **Don't keep activities** simulates the "destroyed but restorable" path continuously. In an instrumentation test, `ActivityScenario.recreate()` destroys and rebuilds the Activity through its saved state. (`moveToState(CREATED)` only stops it.)

### 11 · 📚 References
- <https://developer.android.com/guide/components/activities/activity-lifecycle>
- <https://developer.android.com/reference/android/app/Activity>
- <https://developer.android.com/guide/topics/resources/runtime-changes>

---

## Intent & intent resolution

🟢 **Do this:** explicit intents inside your app, narrow implicit intents outward, and always handle "nothing matched".

### 1 · In one line
An `Intent` is a message asking the system to open something. It either names the exact class to open (an **explicit** intent) or describes a job, such as "view this PDF", and lets the system find an app that can do it (an **implicit** intent).

### 2 · The problem it solves
Your app has a PDF receipt and wants to show it. You could write a PDF viewer, or you could use the one already on the phone. But you do not know which one that is, and a better one may be installed next year.

So you describe the job instead of naming the app:

```kotlin
Intent(Intent.ACTION_VIEW).setDataAndType(receiptUri, "application/pdf")
```

A viewer has declared the matching half in its own manifest: "I can `VIEW` data of type `application/pdf`". The system compares the two. This is called **late binding**: the connection is made when the user taps, not when the apps were built.

An intent can carry:

| Part | Meaning | Example |
|---|---|---|
| component | the exact class, for an explicit intent | `SettingsActivity` |
| action | what to do | `ACTION_VIEW`, `ACTION_SEND` |
| data | what to do it to, as a URI | `https://…`, `content://…` |
| type | the kind of data, as a MIME type | `application/pdf` |
| category | extra requirements | `CATEGORY_BROWSABLE` |
| extras | your own named values | `"order_id" → "A-1729"` |

Every way of reaching a component uses the same message, so notifications, alarms and links all turn out to be intents underneath.

### 3 · Example
Sharing a receipt, first wrongly and then correctly, then opening one. A `content://` URI is an address for a file inside an app; the flag `FLAG_GRANT_READ_URI_PERMISSION` lends the receiving app permission to read that one file.

```kotlin
// ❌ Three bugs in one short function.
fun shareBroken(context: Context, receipt: Uri) {
    val intent = Intent(Intent.ACTION_SEND)
        .setData(receipt)                    // 1. SEND receivers read EXTRA_STREAM, not data
        .setType("application/pdf")          // 2. ...and setType() has just erased the data
    context.startActivity(intent)            // 3. no read permission granted, and a crash
}                                            //    if no installed app accepts a PDF

// ✅ The file goes in EXTRA_STREAM, with a grant to read it, through the system chooser.
fun shareReceipt(context: Context, receipt: Uri) {
    val send = Intent(Intent.ACTION_SEND).apply {
        type = "application/pdf"
        putExtra(Intent.EXTRA_STREAM, receipt)
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }
    // With no matching app the chooser says so itself, instead of your app crashing.
    context.startActivity(Intent.createChooser(send, context.getString(R.string.share_receipt)))
}

// ✅ VIEW is different: the file *is* the data, so set data and type in one call.
fun openReceipt(context: Context, receipt: Uri) {
    val view = Intent(Intent.ACTION_VIEW)
        .setDataAndType(receipt, "application/pdf")
        .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    try {
        context.startActivity(view)
    } catch (e: ActivityNotFoundException) {
        Toast.makeText(context, R.string.no_pdf_app, Toast.LENGTH_LONG).show()
    }
}

// Reading extras on API 33+ without the deprecated untyped overload:
val ref = IntentCompat.getParcelableExtra(intent, EXTRA_ORDER, OrderRef::class.java)
```

### 4 · Why it was designed this way
The matching had to be evaluable by `system_server` without running any app code (security) and without loading any app (latency). That forces a declarative, index-friendly predicate language — hence action strings, category sets and URI/MIME patterns rather than arbitrary code.

The awkward part, `CATEGORY_DEFAULT`, exists because activities need a way to say "I am startable by an anonymous implicit request" separately from "I appear in the launcher" (`CATEGORY_LAUNCHER`) or "a browser may hand me a URL" (`CATEGORY_BROWSABLE`). Without an explicit opt-in, every `MAIN` activity in the system would be an implicit target.

### 5 · 🏗️ How it works internally
`PackageManagerService.queryIntentActivities()` walks `ComponentResolver`'s inverted index and applies `IntentFilter.match()`:

**1 · Action test.** If the intent names an action, the filter must list it. A filter with no action matches nothing. An intent with *no* action passes any filter that has at least one.

**2 · Category test.** **Every** category in the intent must appear in the filter; the filter may list more. `Context.startActivity()` implicitly adds `CATEGORY_DEFAULT` to any intent without a component — which is why *an implicit activity filter without `<category android:name="android.intent.category.DEFAULT" />` can never be started implicitly*, no matter how well the action and data match. (Launcher and browser entries work because `LAUNCHER` filters are started explicitly by the launcher and `BROWSABLE` filters also declare `DEFAULT`.) The intent object itself is not changed; the resolver simply insists on `DEFAULT`. To ask the same question from code, pass `PackageManager.MATCH_DEFAULT_ONLY`, or the answer includes Activities that `startActivity()` would not open.

**3 · Data test.** Scheme → authority (host, port) → path → MIME type, in that order:

| Intent has | Filter must have |
|---|---|
| Neither URI nor type | No `<data>` elements at all |
| URI, no type, and none can be worked out | A matching scheme/authority/path and **no** `android:mimeType` |
| Type, no URI | A matching `android:mimeType` and no scheme at all |
| Both | Both, with `content:`/`file:` assumed when the filter declares only a MIME type |

One detail saves some confusion. For a `content://` URI with no type, Android asks the provider that owns it for the MIME type (`ContentResolver.getType()`), so the intent behaves as if you had set both.

**4 · Post-filters.** Package visibility (API 30+), component `enabled` state, user/work-profile availability, domain verification state, and the user's preferred-activity settings. Only survivors are returned.

Then the modern hardening layer: since Android 16 (API 36) an app can opt into stricter matching with `android:intentMatchingFlags="enforceIntentFilter"` on `<activity>` or `<application>`, which requires even **explicit** intents to match the target's filter and rejects action-less intents (`allowNullAction` relaxes the latter). This is the "Safer Intents" initiative — Android 15 hardened the sender, Android 16 lets the receiver opt in.

Some of this is already on. On Android 13 and later, an explicit intent from *another app* to a component that has filters is delivered only if it matches one, provided the receiving app targets API 33+. Components without filters are exempt, and so are intents from your own app and from the system.

**Payload limits.** Extras are parcelled through Binder. A process shares roughly a **1 MB** Binder transaction buffer across all in-flight transactions, and `onSaveInstanceState` bundles, fragment arguments and activity results all compete for it. The crash — `TransactionTooLargeException` — surfaces at whichever transaction happens to overflow, usually `onStop`, not at the line that added the big extra. Treat tens of KB as the working ceiling and pass IDs or `content://` URIs instead.

**`Parcelable` vs `Serializable`.** `Serializable` derives a marshalling plan by reflecting over fields at runtime and writes type metadata into the stream. `Parcelable` writes fields explicitly into a `Parcel` with no metadata and no reflection — less garbage, no field-name strings, and a `CREATOR` that reads them back positionally. The cost was boilerplate, which `kotlin-parcelize` removes:

```kotlin
@Parcelize
data class OrderRef(val id: String, val lineCount: Int) : Parcelable
```
The plugin generates `writeToParcel`/`describeContents`/`CREATOR` at compile time. Note the flip side of positional marshalling: a `Parcel` is **not** a persistence format — field order is part of the wire format and changes between builds, so never write one to disk or a database.

The table below runs four requests through these tests. "Gate" means test, and gate 4 is visibility and `exported`.

#### Step-by-Step Dry Run: `IntentFilter.match()` & `PackageManagerService` Resolution

Suppose `ShareActivity` declares `<action android:name="android.intent.action.SEND"/>`, `<category android:name="android.intent.category.DEFAULT"/>`, and `<data android:mimeType="application/pdf"/>`:

| Caller's `Intent` Code | Gate 1: Action Test | Gate 2: Category Test (`DEFAULT` added by `startActivity`) | Gate 3: Data (URI + MIME) Test | Gate 4: Visibility (`<queries>`) & `exported` | Final Resolution Verdict |
|---|---|---|---|---|---|
| `Intent(ACTION_SEND).setType("application/pdf")` | ✅ Matches `ACTION_SEND` | ✅ Filter lists `CATEGORY_DEFAULT` | ✅ No URI, MIME matches `application/pdf` | ✅ Visible & `exported="true"` | **Matches `ShareActivity`** |
| `Intent(ACTION_SEND).setData(contentUri).setType("application/pdf")` | ✅ Matches `ACTION_SEND` | ✅ Matches `DEFAULT` | ✅ Matches MIME `application/pdf`, **but `setType()` wiped `contentUri`!** (In the reverse order `setData()` wipes the MIME type, which Android must then ask the provider for) | ✅ Visible & `exported="true"` | **Resolves, but `contentUri` is silently lost (`intent.data == null`)** — always use `setDataAndType()` |
| Same intent, but `ShareActivity` manifest omitted `<category DEFAULT/>` | ✅ Matches `ACTION_SEND` | ❌ **Fails Gate 2:** Intent has `DEFAULT`, filter does not | — | — | **`ActivityNotFoundException`** |
| Same valid intent, but the caller targets API 30+ with no `<queries>` | ✅ Matches `ACTION_SEND` | ✅ Matches `DEFAULT` | ✅ Matches `application/pdf` | ❌ for a *question* (`resolveActivity()`), ✅ for a *start* (`startActivity()`) | `resolveActivity()` returns `null`, yet **`startActivity()` works** |

### 6 · ⚠️ Caveats & gotchas
- `setData()` clears the type and `setType()` clears the data. Only `setDataAndType()` sets both — a silent, filter-level failure with no exception at the call site.
- `resolveActivity()` is subject to package visibility, so a null return means "not visible to you", not "not installed". Prefer `try { startActivity() } catch (ActivityNotFoundException)` over pre-checking.
- Extras from an exported component are attacker-controlled. Validate URIs: the scheme must be `content`, and the provider must not be one of your own, or a sender can make your app read its own private files. From API 35, `android:requireContentUriPermissionFromCaller="read"` on the `<activity>` makes the system refuse a caller that cannot read the URI itself. Never dereference a caller-supplied file path, and never trust a caller-supplied package name.
- An intent carrying another intent (`putExtra(EXTRA_INTENT, inner)`) that your app then starts is **intent redirection** — the classic Android privilege-escalation bug. Never start an intent you received from outside without checking its component.
- For `ACTION_SEND`, `ACTION_SEND_MULTIPLE` and `ACTION_IMAGE_CAPTURE` the system has added the URI permission flags for you, so code that forgets them still works. The documentation says this ends with Android 18. Set the flags yourself, as the examples do; on Android 17, StrictMode's `detectImplicitUriPermissionGrant()` finds the places that do not.
- `Intent` extras are lazily unparcelled: a `BadParcelableException` for a class the receiving process cannot load surfaces at the first `getExtra` call, not at delivery.

### 7 · 🧠 Misconceptions
- *"An intent filter makes my activity secure."* — Filters are matching rules. An exported component with no filter can be reached by any explicit intent. Since Android 13, if your app targets 33+ and the component *has* filters, an explicit intent from another app must match one of them, but anyone can write an intent that does.
- *"`CATEGORY_DEFAULT` is added automatically to my filter."* — It is added to the *intent*, not to your filter. You must declare it.
- *"`Serializable` is thousands of times slower than `Parcelable`."* — Modern ART narrowed the gap considerably; the durable arguments are allocation count, stream size, and the absence of reflection — not a folkloric multiplier.
- *"`TransactionTooLargeException` points at the offending code."* — It points at whichever transaction overflowed the shared buffer. The cause is usually elsewhere and earlier.
- *"Implicit intents are a nice default."* — They are a public contract with unknown apps. Inside your own app, explicit intents are faster (no resolver walk) and cannot be hijacked.

### 8 · ✅❌ Pros & cons

| Aspect | Explicit intent | Implicit intent |
|---|---|---|
| Resolution cost | Direct `ComponentName` lookup | Resolver walk over the filter index + visibility filtering |
| Failure mode | `ClassNotFoundException` / `ActivityNotFoundException`, deterministic | Silent zero matches, device-dependent |
| Security | Target is fixed at the call site | Any app can register a matching filter |
| Interop | None — same app (or a known package) only | The entire installed app ecosystem |
| Testability | Assert `ComponentName` in a unit test | Requires the resolver; `Intents.intended()` in Espresso |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| Explicit intent for anything inside your app or a known package | Implicit intent, which another app can claim |
| `Intent.createChooser` for user-facing share/send | Bare implicit `startActivity`, which can crash or silently pick a default |
| `content://` URI + `FLAG_GRANT_READ_URI_PERMISSION` | Passing bytes or file paths in extras |
| An ID + a repository read on the other side | A `Parcelable` object graph in extras |
| `ActivityResultContracts` (`PickVisualMedia`, `OpenDocument`, `GetContent`) | Hand-rolled implicit intents for standard pickers |

### 10 · 🔍 How to observe it
```bash
# Ask the resolver directly — bypasses YOUR app's package visibility, so a result
# here plus a null resolveActivity() in-app suggests a <queries> problem.
adb shell cmd package query-activities -a android.intent.action.SEND -t application/pdf

# Fire an implicit intent by hand:
adb shell am start -a android.intent.action.VIEW -d "https://shop.example.com/orders/42"

# Catch oversized parcels in debug builds before users do:
adb logcat | findstr /i TransactionTooLargeException
```
`StrictMode.VmPolicy.Builder().detectAll()` in debug builds surfaces file-URI exposure and unclosed resources at the moment of the offending call.

### 11 · 📚 References
- <https://developer.android.com/guide/components/intents-filters>
- <https://developer.android.com/kotlin/parcelize>
- <https://developer.android.com/reference/android/os/TransactionTooLargeException>
- <https://developer.android.com/about/versions/16/behavior-changes-16#safer-intents>

---

## `PendingIntent`

🔴 **Hard rule:** `FLAG_IMMUTABLE` unless a platform feature (inline reply, bubbles) genuinely requires fill-in.

### 1 · In one line
A `PendingIntent` is an intent you give to somebody else to send later, **as if your app had sent it**.

### 2 · The problem it solves
You post a notification. When the user taps it, your order screen should open. But the notification is drawn by another program (SystemUI), and by then your app may not be running.

Giving SystemUI a plain `Intent` would not work. Your order screen is not `exported`, so no other app may open it, and exporting it just for this would open it to every app on the phone.

So your app, which *does* have the right to open the screen, asks the system for a token: "whoever presents this may open that screen on my behalf". You hand over the token. Alarms, widgets and media controls work in the same way.

A token like this has power in itself, which leads to the one serious danger. If you leave parts of the inner intent empty and allow others to fill them in, the holder can decide *what your app does with your app's permissions*. The two flags below exist for that: `FLAG_IMMUTABLE` means "nobody may change this", `FLAG_MUTABLE` means "the holder may fill in the blanks".

### 3 · Example
The arguments are a context, a **request code** (your own number, which helps to tell tokens apart), the intent, and flags. The intent's `data` address also tells tokens apart, and unlike a number made from an id it cannot collide. The two activity flags decide whether an existing screen is reused; [the next section](#launch-modes--tasks) explains them.

```kotlin
// ❌ Vulnerable: mutable, and no component, so the holder chooses the target.
//    (On Android 14+, an app targeting 34+ gets an IllegalArgumentException here:
//    a mutable PendingIntent must now name its component or package.)
val bad = PendingIntent.getActivity(
    context, 0, Intent(),                                  // completely fillable
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE,
)

// ✅ Safe: explicit component, immutable, and a distinct identity per order.
fun orderPendingIntent(context: Context, orderId: String): PendingIntent =
    PendingIntent.getActivity(
        context,
        0,
        Intent(context, HomeActivity::class.java)
            .setData("shop-internal://order/${Uri.encode(orderId)}".toUri())  // the identity
            .putExtra(EXTRA_ORDER_ID, orderId)                                // the payload
            .addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP or Intent.FLAG_ACTIVITY_SINGLE_TOP),
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
    )

// 🟠 The one common legitimate mutable case: inline reply, where the system
//    must attach the user's typed text. Keep the component explicit so fill-in
//    can only add extras, never redirect the target.
fun replyPendingIntent(context: Context, threadId: Long): PendingIntent =
    PendingIntent.getBroadcast(
        context,
        0,
        Intent(context, ReplyReceiver::class.java)
            .setData("shop-internal://thread/$threadId".toUri())
            .putExtra(EXTRA_THREAD, threadId),
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_MUTABLE,
    )

// Does this token exist? Asks without creating it. It does not prove that an alarm is
// still set: the token stays after the alarm has fired, until you cancel it.
val tokenExists = PendingIntent.getBroadcast(
    context, REQ_SYNC, Intent(context, SyncReceiver::class.java),
    PendingIntent.FLAG_NO_CREATE or PendingIntent.FLAG_IMMUTABLE,
) != null
```

### 4 · Why it was designed this way
The token is deliberately opaque and lives in `system_server`, not in the holder's memory, so the holder cannot inspect or forge it — it can only trigger it. That is a capability, and it makes the security model simple: *possession is permission.*

Which immediately creates the classic capability hazard. If the wrapped `Intent` has unset fields, `Intent.fillIn()` lets the holder supply them at send time — and now an untrusted process is partially authoring an operation that runs with your identity. That is a **confused deputy**. API 31 forced everyone to state their intent by making one of `FLAG_IMMUTABLE` / `FLAG_MUTABLE` mandatory: the default was too dangerous to leave implicit.

### 5 · 🏗️ How it works internally
`PendingIntent.getActivity/getBroadcast/getService(context, requestCode, intent, flags)` performs a Binder call into `ActivityManagerService`, which creates or looks up a `PendingIntentRecord` keyed by a tuple of **creator package + kind (activity, broadcast, service) + request code + the intent's action, data, type, identifier, package, component and categories** — but **not** the extras. It returns a token wrapping an `IIntentSender` Binder proxy.

Two consequences that cause real bugs:

- **Two `PendingIntent`s with different extras but the same key are the *same* record.** Ten notifications built with `requestCode = 0` share one record; whichever extras were written last win for all ten. The fix is a distinct identity per target: a `data` URI that contains the id, or a request code that you know is unique. `orderId.hashCode()` is not: `"Aa"` and `"BB"` have the same hash, 2112. `FLAG_UPDATE_CURRENT` only refreshes the extras of an existing record; it does not separate two.
- **The record outlives your process.** `FLAG_ONE_SHOT` self-cancels after one send; `FLAG_CANCEL_CURRENT` invalidates any existing token first; `FLAG_NO_CREATE` returns null instead of creating, which tests whether the *token* exists. Many apps use that as a sign that an alarm is set. It is reliable only if you also call `cancel()` on the token when the alarm fires or is cancelled.

| Flag | Meaning | When |
|---|---|---|
| `FLAG_IMMUTABLE` (API 23) | `fillIn()` cannot change anything | 🟢 default for everything |
| `FLAG_MUTABLE` (API 31) | Holder may fill unset fields | Only `RemoteInput` inline reply, bubbles, `CarAppExtender` |
| `FLAG_UPDATE_CURRENT` | Replace extras on the existing record | Notifications with changing payloads |
| `FLAG_CANCEL_CURRENT` | Cancel the old record, create a new one | Rotating a security-sensitive payload |
| `FLAG_ONE_SHOT` | Auto-cancel after one use | Single-use confirmation links |
| `FLAG_NO_CREATE` | Return null if none exists | Finding an existing token, for example to cancel its alarm |

Since `targetSdk` 31, omitting both mutability flags throws `IllegalArgumentException` at creation time.

**The attack, concretely.** This worked until Android 14 closed the version with no component, and still works for apps that target below 34. Your app creates a mutable `PendingIntent` wrapping `Intent()` with no component, and hands it to a partner SDK for callbacks. The SDK (or anything that obtains the token) calls `send()` with a fill-in intent naming `com.yourapp/.internal.DebugExportActivity` and a `content://` URI for your private provider. `AMS` executes it **with your UID**, so the non-exported activity starts and the URI grant is honoured. Nothing in your code ran; nothing in your logs shows an external caller.

### 6 · ⚠️ Caveats & gotchas
- Extras are **not** part of the record key. Reusing `requestCode = 0` across notifications makes them all open the last one added.
- Cancelling requires reconstructing an equal `PendingIntent` (same request code and same base intent fields) — if you cannot reproduce it, you cannot cancel the alarm.
- For apps that target API 31+, a notification may not use a "trampoline": tapping cannot go through your `BroadcastReceiver`/`Service` to then call `startActivity()`. Point the `PendingIntent` at the Activity directly.
- **Opening an Activity through a `PendingIntent` needs somebody's permission to do so from the background.** A notification tap is fine, because the system sends it. When an *app* sends the token, an app targeting API 34+ no longer lends its own right to open screens unless it opts in with `ActivityOptions.setPendingIntentBackgroundActivityStartMode(…)`; from API 35 the creator must opt in too, with `setPendingIntentCreatorBackgroundActivityStartMode(…)`. At least one of the two must have opted in *and* be allowed to launch at that moment. Prefer `MODE_BACKGROUND_ACTIVITY_START_ALLOW_IF_VISIBLE` (API 36). A blocked launch shows only as a line in Logcat.
- `PendingIntent`s survive an app upgrade and are cancelled on uninstall. (Clearing the app's data removes its *alarms*, so set them again when the app next starts.) Since Android 15 they are also cancelled when the user force-stops the app, which greys out its widgets. Your app receives `BOOT_COMPLETED` when the user next opens it, so that you can register them again.

### 7 · 🧠 Misconceptions
- *"It is just a wrapped `Intent`."* — It is a reference to a record in `system_server` that carries your identity. Holding it is holding a slice of your app's authority.
- *"`FLAG_IMMUTABLE` means the extras cannot change."* — You can still update them with `FLAG_UPDATE_CURRENT`. Immutable means the *holder* cannot change anything via `fillIn()`.
- *"Two `PendingIntent`s with different extras are different."* — They are not. Extras are excluded from equality by design.
- *"Only exported components are at risk."* — The opposite: the value of the attack is reaching your **non-exported** components with your own UID.
- *"`FLAG_MUTABLE` is needed for `FLAG_UPDATE_CURRENT`."* — Unrelated flags. `UPDATE_CURRENT` is the creator updating; `MUTABLE` is the holder filling in.

### 8 · ✅❌ Pros & cons

| Aspect | Immutable | Mutable |
|---|---|---|
| Security | Holder can only trigger | Holder co-authors the intent — confused-deputy surface |
| Compatibility | API 23+ | API 31+ constant (use `PendingIntentCompat` below that) |
| Notification actions | Works for every ordinary action | Required for `RemoteInput` inline reply and bubbles |
| Debuggability | Payload is exactly what you wrote | Effective payload only exists at send time, in another process |
| Cost | Identical — one `PendingIntentRecord` in `system_server` either way | Identical |

### 9 · 🎯 When to use / avoid

| Use `PendingIntent` when… | Use instead… |
|---|---|
| A notification, alarm, widget, or `Slice` must start something in your app | A direct call — inside your process a `PendingIntent` is pure overhead |
| A trusted system API demands one (`AlarmManager`, `AppWidgetManager`, `MediaSession`) | `WorkManager`, which owns its own scheduling and survives reboot |
| You need a capability that outlives your process | A `Binder` you hand out, if both processes are alive and yours |
| `FLAG_MUTABLE` for `RemoteInput` inline reply | `FLAG_MUTABLE` "because the SDK docs said so" — ask what it fills in |

### 10 · 🔍 How to observe it
```bash
# Every PendingIntentRecord your app owns, with its key and flags:
adb shell dumpsys activity intents | findstr /i com.example.app

# Scheduled alarms and the PendingIntent behind each:
adb shell dumpsys alarm | findstr /i com.example.app
```
Android Lint flags missing mutability flags. For third-party code, `Build → Analyze APK → dex` and search for `PendingIntent.getActivity` call sites to audit the flags argument; Play Console's pre-launch security report also reports mutable-`PendingIntent` findings.

### 11 · 📚 References
- <https://developer.android.com/reference/android/app/PendingIntent>
- <https://developer.android.com/about/versions/12/behavior-changes-12#pending-intent-mutability>
- <https://developer.android.com/privacy-and-security/risks/pending-intent>

---

## Launch modes & tasks

🟠 **Depends:** `standard` + explicit `Intent` flags at the call site is right for almost every app; manifest launch modes are global and easy to get wrong.

### 1 · In one line
A **task** is the pile of screens that Back walks through. **Launch modes** and intent flags decide whether opening a screen puts a new one on the pile or reuses one that is already there.

### 2 · The problem it solves
A shopping app has the pile `Home → Category → Product`. A notification arrives, the user taps it, and `Home` opens to show an order. The pile is now `Home → Category → Product → Home`. Another notification adds another `Home`. The user presses Back four times and keeps meeting the same screens.

What the user wants is one `Home`, reused. Android can do that, but reusing has a consequence that surprises everybody once: the existing screen is **not created again**. `onCreate` does not run. The new intent arrives in a different method, `onNewIntent()`, and if you did not write one, the notification appears to do nothing.

Tasks also explain what happens when screens of two apps mix. If your app opens the contact picker, that screen joins *your* pile, so Back returns to your app. The user sees one job and one card in Recents.

### 3 · Example
`Home` handles the intent in both places. The notification asks for reuse with two flags: `CLEAR_TOP` ("close whatever is above it") and `SINGLE_TOP` ("and do not recreate it"). The Activity does not open the order itself. It notes the request and lets the screen open it when it is ready, because right after `setContent` the screen does not exist yet.

```kotlin
class HomeActivity : ComponentActivity() {

    // What the screen should open next. Compose watches a value held like this.
    private var requestedOrder by mutableStateOf<String?>(null)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // Only for a real launch. After a rotation the old intent is still here, and the
        // screen has already restored the place where the user was.
        if (savedInstanceState == null) handleIntent(intent)
        setContent {
            // HomeScreen opens the order once it is ready, then calls onOpened.
            HomeScreen(openOrder = requestedOrder, onOpened = { requestedOrder = null })
        }
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)                    // ❗ without this, getIntent() stays stale forever
        handleIntent(intent)                 // onCreate did NOT run
    }

    private fun handleIntent(intent: Intent) {
        intent.getStringExtra(EXTRA_ORDER_ID)?.let { requestedOrder = it }
    }
}

// The notification. Prefer flags at the call site over a manifest launchMode: they affect
// this one start and nothing else. orderPendingIntent() from the previous section sets
// both FLAG_ACTIVITY_CLEAR_TOP and FLAG_ACTIVITY_SINGLE_TOP.
val tap: PendingIntent = orderPendingIntent(context, orderId)
```

### 4 · Why it was designed this way
The user's notion of "the thing I'm doing" does not align with process or package boundaries, so the grouping had to live above both — hence a `system_server`-owned stack keyed by `taskAffinity` (defaulting to the package name) rather than by process.

The cost of that choice is that reuse policy is expressed in two places with overlapping semantics: a static manifest attribute (`launchMode`) that applies to *every* start of that activity, and dynamic intent flags that apply to *one* start. Where they disagree, flags win. Most launch-mode bugs are a manifest attribute silently applying to a code path nobody considered.

### 5 · 🏗️ How it works internally
`ActivityStarter` computes, in order: which task the activity belongs in (affinity + `NEW_TASK`), whether an existing record can be reused (launch mode + `SINGLE_TOP`), and what to remove (`CLEAR_TOP` / `CLEAR_TASK`). Reuse means an existing `ActivityRecord` receives a `NewIntentItem` → `onNewIntent()`; no reuse means a new `ActivityRecord` and a fresh `onCreate`.

| `launchMode` | Instances | Behaviour (per the tasks guide) |
|---|---|---|
| `standard` (default) | Unlimited, any task | New instance every start, in the caller's task |
| `singleTop` | Unlimited, but not stacked on itself | If already **at the top of the target task**, `onNewIntent()`; otherwise new instance |
| `singleTask` | One per affinity | Created at the root of a new task, or located on an existing task with the same affinity. If an instance exists, the intent is routed to it via `onNewIntent()` and **all activities above it are destroyed** |
| `singleInstancePerTask` (API 31+) | One per task, always root | Like `singleTask` but multiple task instances are allowed (multi-window / multi-display) |
| `singleInstance` | One, alone | As `singleTask`, plus nothing else is ever launched into that task |

| Flag | Effect |
|---|---|
| `FLAG_ACTIVITY_NEW_TASK` | Start in a task matching the affinity; if that task exists it is brought forward with its state and the activity gets `onNewIntent()` — the same effect as `singleTask`. Required when starting an Activity from a non-Activity `Context`. |
| `FLAG_ACTIVITY_SINGLE_TOP` | Same as `singleTop` for this one start |
| `FLAG_ACTIVITY_CLEAR_TOP` | If an instance exists in the target task, finish everything above it and deliver there |
| `FLAG_ACTIVITY_CLEAR_TASK` | With `NEW_TASK`: empty the target task first, making this activity the new root |
| `FLAG_ACTIVITY_NO_HISTORY` | The activity is finished as soon as the user navigates away; never in the back stack |

**`taskAffinity`** (default: your package name) decides which task `NEW_TASK`/`singleTask` land in. **`documentLaunchMode`** (`none` · `intoExisting` · `always` · `never`) turns activities into separate Recents "documents" — this is the correct mechanism for a multi-window editor, and `always` creates a fresh task per launch, which leaks Recents cards if you never `finishAndRemoveTask()`.

**Up vs Back are different concepts.** Back pops the *chronological* task stack and may leave your app. Up navigates the *hierarchical* parent declared by `android:parentActivityName`, and when the task was entered from a deep link there is no history to pop — you must synthesise it (`TaskStackBuilder`) or the user gets stranded.

> **Worked walkthrough — `singleTask` + `FLAG_ACTIVITY_CLEAR_TOP`**
>
> Task 42 holds `Home → Category → Product → Reviews`. `Home` is declared `android:launchMode="singleTask"`. A push notification fires a `PendingIntent` for `Home` carrying `FLAG_ACTIVITY_CLEAR_TOP` and an order-id extra.
>
> 1. `ActivityStarter` reads `Home`'s `taskAffinity` — unset, so it is `com.example.shop` — and finds task 42 already matches.
> 2. `launchMode="singleTask"` means "at most one `Home` here". An instance exists, so **no new `ActivityRecord` is created**.
> 3. `FLAG_ACTIVITY_CLEAR_TOP` finishes every record above the target. `Reviews`, which was on top, goes through `onPause → onStop → onDestroy`. `Product` and `Category` were already stopped, so they receive only `onDestroy` (sent as a `DestroyActivityItem`). (`singleTask` would have destroyed them anyway; the flag makes the intent explicit and is what you would need for a `standard` activity.)
> 4. The surviving `Home` instance receives `NewIntentItem` → **`onNewIntent(intent)`**. Its `onCreate` does **not** run again, so any routing logic that lives only in `onCreate` is skipped — this is the bug.
> 5. `Home` was stopped, so it also gets `onRestart → onStart` on its way back, and finally `onResume`. The one ordering the documentation promises is that `onNewIntent` arrives before `onResume`.
> 6. Final stack: `[Home]`, with the order id delivered to `onNewIntent`.
>
> **The fix that this walkthrough implies:** factor routing into a single `handleIntent(intent)` called from *both* `onCreate` and `onNewIntent`, and call `setIntent(intent)` in `onNewIntent` so later `getIntent()` reads are not stale.

The table below does the same for each mode. The pattern to notice: `standard` never looks for an existing screen, `singleTop` looks only at the top one, and `singleTask` (or `CLEAR_TOP` with `SINGLE_TOP`) looks through the whole stack and closes whatever was above the one it finds.

#### Step-by-Step Task Back-Stack State Trace Across Launch Modes & Flags

Starting from initial Task 42 stack **`[Home, Category, Product]`** (where `Product` is currently on top and visible):

| Incoming `startActivity` Request | Target's Policy (`launchMode` / Flags) | Stack Before | Records Destroyed (`onDestroy`) | Lifecycle Callbacks Fired on Target | Stack After |
|---|---|---|---|---|---|
| `startActivity(Product)` | `standard` (default) | `[Home, Category, Product#1]` | None | `Product#2`: `onCreate → onStart → onResume` (`Product#1` stops) | `[Home, Category, Product#1, Product#2]` |
| `startActivity(Product)` | `singleTop` (or `FLAG_ACTIVITY_SINGLE_TOP`) | `[Home, Category, Product#1]` | None (`Product#1` is at top!) | `Product#1`: `onPause` → **`onNewIntent(intent)`** → `onResume` | `[Home, Category, Product#1]` |
| `startActivity(Category)` | `singleTop` (target is *not* at top!) | `[Home, Category#1, Product]` | None (`Category#1` is buried) | `Category#2`: `onCreate → onStart → onResume` | `[Home, Category#1, Product, Category#2]` |
| `startActivity(Category)` | `standard` + `FLAG_ACTIVITY_CLEAR_TOP` (**without** `SINGLE_TOP`) | `[Home, Category#1, Product]` | `Product` **and** `Category#1`! | `Category#1` destroyed; fresh `Category#2` runs **`onCreate()`** | `[Home, Category#2]` |
| `startActivity(Category)` | `standard` + `CLEAR_TOP \| SINGLE_TOP` (or `singleTask`) | `[Home, Category#1, Product]` | `Product` only | `Category#1` survives: `onRestart → onStart`, with **`onNewIntent(intent)`** before `onResume` | `[Home, Category#1]` |

### 6 · ⚠️ Caveats & gotchas
- A manifest `launchMode` applies to **every** start, including ones written years later by someone else. Intent flags are local and reviewable.
- `singleTask`/`singleInstance` on anything other than a launcher root activity produces surprising cross-app behaviour: a chooser or a third-party app starting you can pull your whole task to the foreground.
- Starting an Activity from a `Service`, `BroadcastReceiver` or `Application` context without `FLAG_ACTIVITY_NEW_TASK` throws `AndroidRuntimeException: Calling startActivity() from outside of an Activity context…`.
- Opening a screen while your app is in the background has been restricted since API 29. The launch is blocked with a "Background activity launch blocked!" line in Logcat, not an exception. See [`PendingIntent`](#pendingintent) for the opt-in rules.
- `documentLaunchMode="always"` with no `finishAndRemoveTask()` fills Recents with stale cards that outlive the process.
- Up navigation from a deep link has no history to pop; without a synthesised stack the user is dropped on the launcher.

### 7 · 🧠 Misconceptions
- *"`singleTask` means one instance in the app."* — It means one instance per task with that affinity. Two tasks with different affinities can each hold one.
- *"`singleTask` leaves the activities above it in place."* — The tasks guide is explicit: they are destroyed.
- *"`FLAG_ACTIVITY_NEW_TASK` always creates a new task."* — If a task with the matching affinity exists, it is brought forward and `onNewIntent()` is delivered instead.
- *"Back and Up are the same when the app is the only one in the task."* — Only if your hierarchy matches the history exactly, which deep links break by construction.
- *"Launch modes matter in single-Activity apps."* — Task/back-stack behaviour still matters for notifications, deep links and share targets; it just moves into `onNewIntent` + Navigation.

### 8 · ✅❌ Pros & cons

| Aspect | Manifest `launchMode` | Intent flags |
|---|---|---|
| Scope | Every start, forever, including third-party ones | Exactly this call site |
| Reviewability | Invisible at the call site | Visible in the diff that introduces it |
| Cross-app safety | Other apps' starts inherit your policy | Only your code is affected |
| Testability | Requires launching from every entry point | Assertable per call site |
| Legitimate use | Launcher root, single-window editors, `singleInstance` for a lock screen surface | Everything else |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `standard` + `CLEAR_TOP or SINGLE_TOP` from notifications | `singleTask` in the manifest, unless the activity really is the app's only root |
| `singleInstancePerTask` for a genuinely multi-window document editor | `singleInstance`, which also blocks your own child activities |
| `documentLaunchMode="intoExisting"` for one card per document | `documentLaunchMode="always"` without `finishAndRemoveTask()` |
| `TaskStackBuilder` to synthesise Up history for deep links | Assuming `onSupportNavigateUp()` has something to pop |
| Navigation (in-app back stack) for screens inside one Activity | Multiple activities and launch-mode gymnastics |

### 10 · 🔍 How to observe it
```bash
# Task and record layout — the ground truth for "why is Back doing that":
adb shell dumpsys activity activities | findstr /i "Task{ ActivityRecord{"

# Reproduce a notification tap without the server:
adb shell am start -n com.example.shop/.HomeActivity --es order_id A-1729 \
    -f 0x24000000     # CLEAR_TOP (0x04000000) + SINGLE_TOP (0x20000000)
```
Developer options → **Show taps** plus the Recents screen shows the task/document split directly. `am start -W` reports `LaunchState: HOT` when an existing instance was brought back, and `WARM` when the process was alive but the Activity had to be created.

### 11 · 📚 References
- <https://developer.android.com/guide/components/activities/tasks-and-back-stack>
- <https://developer.android.com/guide/topics/manifest/activity-element>
- <https://developer.android.com/guide/components/activities/activity-lifecycle>

---

## Package visibility

🔴 **Hard rule:** declare a narrow `<queries>`; `QUERY_ALL_PACKAGES` is a Play policy-restricted permission, not a shortcut.

### 1 · In one line
On Android 11 and later, your app sees only a few of the other installed apps, unless you declared in the manifest that you need to know about more.

### 2 · The problem it solves
You want to show an "Open in PDF viewer" button only if there is a viewer. You ask the system, and it answers `null`, on a phone with three PDF viewers. Nothing is broken. You were not allowed to know.

The reason is privacy. A list of installed apps says a great deal about a person: their religion, health, bank, employer, whom they date. Advertising libraries used to read that list freely, and with no permission prompt.

Android could not simply remove the feature, because file managers, launchers and antivirus apps need it. So the default became "you see your own app, some system apps, and apps that have dealt with you", with a declaration, `<queries>`, for what you really work with.

### 3 · Example
Three attempts at the PDF button: the one that misleads, the one that asks properly, and the one that does not need to ask. The second needs this in the manifest, directly inside `<manifest>`. It must describe the same request that the code makes, here `VIEW`:

```xml
<queries>
    <intent>
        <action android:name="android.intent.action.VIEW" />
        <data android:scheme="content" android:mimeType="application/pdf" />
    </intent>
</queries>
```

```kotlin
// ❌ Pre-API-30 idiom that silently degrades: null means "not visible", not
//    "not installed", so this reports "no PDF viewer" on a device that has three.
fun canOpenPdfBroken(context: Context, pdf: Uri): Boolean =
    Intent(Intent.ACTION_VIEW).setDataAndType(pdf, "application/pdf")
        .resolveActivity(context.packageManager) != null

// ✅ With the <queries> declaration above. MATCH_DEFAULT_ONLY asks for the apps that
//    startActivity() could really open. An empty list is still a possible answer.
fun pdfViewers(context: Context, pdf: Uri): List<ResolveInfo> {
    val intent = Intent(Intent.ACTION_VIEW).setDataAndType(pdf, "application/pdf")
    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        context.packageManager.queryIntentActivities(
            intent,
            PackageManager.ResolveInfoFlags.of(PackageManager.MATCH_DEFAULT_ONLY.toLong()),
        )
    } else {
        @Suppress("DEPRECATION")
        context.packageManager.queryIntentActivities(intent, PackageManager.MATCH_DEFAULT_ONLY)
    }
}

// ✅ For "open this thing", do not ask first. Starting needs no <queries>;
//    the chooser handles "nothing installed", and catch covers stripped-down devices.
fun openPdf(context: Context, pdf: Uri) {
    val view = Intent(Intent.ACTION_VIEW)
        .setDataAndType(pdf, "application/pdf")
        .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    runCatching { context.startActivity(Intent.createChooser(view, null)) }
        .onFailure { Log.w(TAG, "No PDF handler visible or installed", it) }
}
```

### 4 · Why it was designed this way
The declaration lives in the manifest rather than in a runtime permission prompt because the answer must be computable by `PackageManagerService` at install time with no UI and no per-call cost. It is a *filter*, not a *permission check*: invisible packages produce empty results and nulls, never `SecurityException`.

That is a deliberate trade — it keeps old code from crashing, at the cost of turning a security boundary into a class of **silent** bugs. The debugging tax is real and was the loudest complaint about Android 11.

### 5 · 🏗️ How it works internally
`PackageManagerService` maintains a per-app visibility set. A package is visible to you if **any** of these hold:

- It is your own package, or shares your UID.
- It is your installer, or you installed it (via the Session API).
- It matches an `<intent>`, `<package>` or `<provider>` element in your `<queries>`.
- It declares `android:forceQueryable="true"` (pre-installed apps only, in practice).
- It has interacted with you: started an activity for result, bound to your service, accessed your provider, or you hold a URI grant from it.
- You hold `QUERY_ALL_PACKAGES`.

```xml
<queries>
    <!-- 1. A named package we integrate with directly. -->
    <package android:name="com.example.partnerapp" />

    <!-- 2. Any app that can handle this kind of request. -->
    <intent>
        <action android:name="android.intent.action.SEND" />
        <data android:mimeType="application/pdf" />
    </intent>

    <!-- 3. A provider authority we read from. -->
    <provider android:authorities="com.example.partnerapp.documents" />
</queries>
```

**What is filtered, and what is not.** The filter applies to *questions about* other apps and to binding or starting their services. It does **not** apply to `startActivity()`. The documentation says so for both implicit and explicit intents: opening another app's screen needs no `<queries>`. That is why the usual advice is to try, and to catch `ActivityNotFoundException`.

The failures below all look like "not installed":

| Call | Symptom without `<queries>` |
|---|---|
| `intent.resolveActivity(pm)` | `null` even though the handler is installed |
| `startActivity(intent)` | **None.** It works if a suitable app is installed |
| `pm.getPackageInfo("com.other", 0)` | `NameNotFoundException` |
| `pm.getInstalledPackages(0)` | A short list of your own + system packages |
| `pm.getLaunchIntentForPackage("com.other")` | `null` |
| `bindService(explicitIntent, …)` / `startService` | Returns `false` / `null`; `onServiceConnected` never fires |
| Custom Tabs provider discovery | No provider found → falls back to a plain browser intent |

`QUERY_ALL_PACKAGES` exists but Play restricts it to a narrow set of use cases where broad awareness is *core* functionality (device management, anti-malware, accessibility, file managers, some financial anti-fraud). Declaring it without an approved declaration blocks the release.

### 6 · ⚠️ Caveats & gotchas
- Filtering needs both a device on Android 11+ and **your** `targetSdk` at 30+. An old emulator will never show the bug.
- `<queries>` is additive across the manifest merger: a library can widen your visibility set without you noticing. Audit the merged manifest.
- Visibility is per-package, not per-component: seeing a package means seeing its exported components, nothing more.
- `forceQueryable` is effectively unavailable to Play-distributed apps; it is honoured for pre-installed/sideloaded packages.
- Instant apps, work profiles and multi-user add further filtering that `<queries>` does not lift.

### 7 · 🧠 Misconceptions
- *"It throws a `SecurityException` so I'll see it in Crashlytics."* — Filtering never throws a security error. It answers with null, an empty list or "name not found", which is why these bugs reach production.
- *"`<queries>` grants access."* — It grants *awareness*. Calling an exported component still needs that component to be exported, and reading a provider still needs a permission or a grant.
- *"`QUERY_ALL_PACKAGES` is just a normal permission."* — It is a Play **policy**-restricted permission; using it for convenience gets releases blocked.
- *"I'm safe because I use explicit intents."* — True for `startActivity`, false for services: `bindService` to another package's explicit component fails without visibility.
- *"Only Android 11 devices are affected."* — Every version since Android 11 filters, and Play has required a `targetSdk` above 30 for years.

### 8 · ✅❌ Pros & cons

| Aspect | With narrow `<queries>` | With `QUERY_ALL_PACKAGES` |
|---|---|---|
| Play review | No declaration needed | Sensitive-permission declaration, review, possible rejection |
| Privacy | Reveals only the interoperations you declared | Full installed-app fingerprint |
| Runtime cost | A pre-computed visibility set; no per-call cost | Same |
| Maintenance | Must be updated when integrations change | Never changes |
| Failure mode | Empty result if a query is missing — debuggable via `<queries>` diff | None, which is exactly why it is restricted |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `<intent>` query for "some app that can do X" | `QUERY_ALL_PACKAGES` |
| `<package>` query for a named partner/companion app | Enumerating packages and string-matching names |
| `<provider>` query when you read a specific authority | Assuming a provider exists because the app is installed |
| `Intent.createChooser` + `try/catch` for user-facing opens | `resolveActivity() != null` as a feature flag |
| `QUERY_ALL_PACKAGES` for a file manager / anti-malware / MDM app | It for analytics, attribution or "which competitor is installed" |

### 10 · 🔍 How to observe it
```bash
# What the resolver knows, independent of your app's visibility set —
# results here + a null in-app points to <queries>, if URI, type, flags and user are the same.
adb shell cmd package query-activities -a android.intent.action.VIEW -t application/pdf

# What your app can see:
adb shell dumpsys package com.example.app | findstr /i "queries"
```
Android Lint's `QueryPermissionsNeeded` check flags `queryIntentActivities`/`getInstalledPackages` calls that have no matching `<queries>`, and is the cheapest way to catch this before release.

### 11 · 📚 References
- <https://developer.android.com/training/package-visibility>
- <https://developer.android.com/guide/topics/manifest/queries-element>
- <https://developer.android.com/training/package-visibility/use-cases>

---

## Deep linking & App Links

🟢 **Do this:** ship verified HTTPS App Links for anything a user or a server can send; keep custom schemes for internal plumbing only.

### 1 · In one line
A **deep link** is a web-style address that opens a particular screen in your app. An **App Link** is a deep link to a website that you have proved is yours, so Android opens your app without asking the user.

### 2 · The problem it solves
You email customers a link, `https://shop.example.com/orders/42`. On a phone with your app installed it should open that order.

The simple method is to invent your own scheme, `myshop://orders/42`, and declare it in the manifest. It works, but *any* app can declare the same scheme. For an order number that is a nuisance. For a password-reset or sign-in link it is a security hole: a malicious app declares `myshop://` and receives the secret. The user sees at most a list of apps to choose from, and will not read it.

App Links fix this by using something that already has an owner: a web domain. You put a small file on your website that names your app. Only the owner of the site can do that. Android fetches the file, sees that site and app agree, and from then on trusts your app with links to that site.

### 3 · Example
The Activity that receives the link. The long comment is a checklist for the most common complaint, "the browser opens instead of my app" (before Android 12, a chooser appeared); `get-app-links` and the file it refers to are explained under the internals below.

```kotlin
// Diagnosing "the browser opens instead of my app", in order.
//
//   adb shell pm get-app-links --user cur com.example.shop
//
//   com.example.shop:
//     ID: 0d3a…
//     Signatures: [AA:BB:…:FF]
//     Domain verification state:
//       shop.example.com: verified          <- good
//       help.example.com: 1026              <- failed; numeric = not verified
//
// Root causes, in the order they actually occur:
//   1. sha256_cert_fingerprints holds the local/debug keystore, not the Play
//      App Signing certificates (Play Console -> Protected with Play -> Play Store
//      protection -> Manage Play app signing). A new app has three: list them all.
//   2. assetlinks.json is behind a redirect, a 403, or not served as JSON.
//   3. The filter is missing android:autoVerify, CATEGORY_BROWSABLE, or the host
//      differs (www.shop.example.com is NOT shop.example.com).
//   4. The file was fixed recently — Android 15+ takes up to 7 days; Android 14
//      and below only re-check on install/update. Use verify-app-links to retest.

class HomeActivity : ComponentActivity() {

    private var requestedOrder by mutableStateOf<String?>(null)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (savedInstanceState == null) route(intent)      // not again after a rotation
        setContent { AppRoot(openOrder = requestedOrder, onOpened = { requestedOrder = null }) }
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent); setIntent(intent); route(intent)
    }

    private fun route(intent: Intent) {
        val uri = intent.takeIf { it.action == Intent.ACTION_VIEW }?.data ?: return
        // ❗ A deep link is untrusted input even when verified: verification proves
        //    domain ownership, never that THIS user may see THIS order.
        val orderId = uri.pathSegments.getOrNull(1)?.takeIf(::isWellFormedOrderId) ?: return
        requestedOrder = orderId                      // the server re-checks entitlement
    }
}
```
```bash
# Test the link exactly as a browser would hand it over:
adb shell am start -a android.intent.action.VIEW \
    -c android.intent.category.BROWSABLE \
    -d "https://shop.example.com/orders/A-1729"
```

### 4 · Why it was designed this way
The verification had to work with **zero** server-side cooperation from Google and no new PKI, so it reuses TLS: if you can serve a file at `https://yourdomain/.well-known/assetlinks.json`, you control the domain, and if the fingerprint in it matches the installed APK's signing certificate, you control the app. Two facts the platform can already check.

The cost is a deployment coupling that surprises teams every single time: **the app's release signing certificate must be in a file on the web server**. With Play App Signing the signing key is Google's, not your keystore's, so the fingerprint you test with locally is not the one that ships.

### 5 · 🏗️ How it works internally
```xml
<activity android:name=".HomeActivity" android:exported="true">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="shop.example.com"
              android:pathPrefix="/orders" />
    </intent-filter>
</activity>
```
`CATEGORY_DEFAULT` makes it implicitly startable at all; `CATEGORY_BROWSABLE` tells the system a browser may hand it a URL. Both are required — omitting `BROWSABLE` produces a filter that works from `adb` and fails from Chrome.

At install (and, on **Android 15+**, periodically in the background), the `DomainVerificationService` fetches `https://<host>/.well-known/assetlinks.json` for every `autoVerify` host and looks for a statement:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": { "namespace": "android_app",
              "package_name": "com.example.shop",
              "sha256_cert_fingerprints": ["AA:BB:…:FF"] }
}]
```
If the fingerprint matches the installed APK's signer, the host moves to state **verified** and your app becomes the sole handler with no chooser. Otherwise it stays unverified and the link goes to the browser (the user can still associate it manually in **Settings → Open by default**).

Update latency differs by version: on **Android 15 (API 35) and higher** the system re-verifies periodically, and a changed `assetlinks.json` can take **up to seven days** to propagate. On **Android 14 and lower** there is no periodic re-verification — changes are picked up only at install/update. Neither is instant, which is why "we fixed the file, why is it still broken" is the second most common report.

To test a corrected file without reinstalling, reset the state and ask for a new check, then read the result after a few seconds:

```bash
adb shell pm set-app-links --package com.example.shop 0 all
adb shell pm verify-app-links --re-verify com.example.shop
adb shell pm get-app-links com.example.shop
```

Your app can query and prompt at runtime with `DomainVerificationManager.getDomainVerificationUserState()` (states `DOMAIN_STATE_VERIFIED`, `DOMAIN_STATE_SELECTED`, `DOMAIN_STATE_NONE`) and send the user to `Settings.ACTION_APP_OPEN_BY_DEFAULT_SETTINGS` with a `package:` URI.

**Deferred deep links** — "install the app, then land on the product page" — are **not** a platform feature. They are implemented with the Play Install Referrer API or an attribution SDK, which carries an opaque token through the Play install and reads it on first launch. Nothing in the framework preserves a URL across an install.

### 6 · ⚠️ Caveats & gotchas
- The fingerprint must be the **Play App Signing** certificate. Everything works in debug and fails in production otherwise — the single most common App Links failure.
- `assetlinks.json` must be served over HTTPS with a valid certificate, return 200 without redirects, and be reachable without a user agent check or bot filter. CDNs and WAFs break this routinely.
- Every host is verified independently, and subdomains are not covered by the parent. `example.com` and `www.example.com` are two entries.
- `pathPrefix` compares the start of the *decoded* path. Plain `<data>` elements cannot match query parameters; since API 35 a `<uri-relative-filter-group>` can match paths, queries and fragments.
- A verified App Link still needs authorisation on the server. Verification says "this app owns this domain", never "this user may see this record".
- `adb shell am start` bypasses the browser's own link-handling logic, so it can succeed while a real tap on a web page still stays in the browser. Confirm with `pm get-app-links`, not with `am start`.

### 7 · 🧠 Misconceptions
- *"`autoVerify` makes it verified."* — It only *requests* verification. Success depends entirely on the file and the fingerprint.
- *"Custom schemes are fine if they're unusual."* — Uniqueness is not ownership. Any app can declare the same string, and the platform will not stop it.
- *"Verified links are authenticated."* — They are attributed, not authenticated. Treat every path segment and parameter as hostile input.
- *"Updating `assetlinks.json` fixes it immediately."* — Up to seven days on Android 15+, and only on install/update below that.
- *"App Links and deep links are the same."* — Every App Link is a deep link; a deep link is only an App Link when the domain is verified.

### 8 · ✅❌ Pros & cons

| Aspect | Custom scheme `myapp://` | Verified HTTPS App Link |
|---|---|---|
| Ownership | None — any app may claim it | Proven by TLS + signing certificate |
| Chooser | Shown whenever more than one app claims it | None; opens your app directly |
| Fallback when the app is absent | Nothing happens, or a browser error | The URL loads your website |
| Setup cost | One manifest filter | Manifest filter + a file on the web server + release-signing coordination |
| Failure latency | Immediate | Up to 7 days to propagate a fix (API 35+) |
| Safe for OAuth redirects | ❌ No — token interception is documented | ✅ Yes, and it is the recommendation |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| Verified App Links for marketing, email, notifications, sharing | Custom schemes for anything a third party can trigger |
| Custom schemes for purely internal, non-sensitive plumbing | Custom schemes as OAuth redirect URIs — see [23 · Authentication & identity](23-authentication-and-identity.md) |
| Play Install Referrer for deferred deep links | Expecting the platform to preserve a URL across install |
| `DomainVerificationManager` + `ACTION_APP_OPEN_BY_DEFAULT_SETTINGS` to prompt | Silently accepting the unverified state |
| Navigation deep links for in-app routing | One Activity per link target |

### 10 · 🔍 How to observe it
```bash
# Ground truth for verification state, per host:
adb shell pm get-app-links --user cur com.example.shop

# What the server is actually serving (check redirects and content type):
curl -sSIL https://shop.example.com/.well-known/assetlinks.json

# The fingerprint of the APK on the device, to compare against the JSON:
adb shell dumpsys package com.example.shop | findstr /i "signatures"
```
Android Studio's **App Links Assistant** generates the filter and the JSON and runs the comparison. Google's Digital Asset Links API can validate the statement list from the server side.

### 11 · 📚 References
- <https://developer.android.com/training/app-links>
- <https://developer.android.com/training/app-links/verify-applinks>
- <https://developer.android.com/guide/navigation/design/deep-link>
- <https://developer.android.com/reference/android/content/pm/verify/domain/DomainVerificationManager>

---

## Fragment

🟠 **Depends:** essential in View-based and hybrid apps; for a new Compose app it is usually one `ComponentActivity` and no fragments at all.

### 1 · In one line
A Fragment is a piece of a screen, with its own lifecycle, that lives inside an Activity. Older apps are built from them; a new Compose app rarely needs one.

### 2 · The problem it solves
In 2011 tablets arrived. A mail app shows a list on a phone and opens the message as a second screen. On a tablet both fit side by side. If each were an Activity, they could not be placed in one window. Fragments made a part of a screen into something you can place, swap and reuse.

They turned out to be useful for a second reason. Opening an Activity involves the system and a new window, while swapping a Fragment happens inside your own process. "One Activity, many Fragments" became the standard design, and most existing Android code is written that way.

The part to understand is this. When you move from the list Fragment to a detail Fragment, the list goes onto a back stack. Its **object stays alive, but its views are destroyed** to save memory. When the user returns, new views are created for the same object. So a Fragment has two lifetimes, and most Fragment bugs come from treating them as one.

### 3 · Example
Three things matter here: the list is observed for as long as the *view* lives, the reference to the views is cleared in `onDestroyView`, and an answer from another Fragment arrives through a named result. `FragmentOrderListBinding` is a generated class that holds the views (chapter 08).

```kotlin
class OrderListFragment : Fragment(R.layout.fragment_order_list) {

    private val viewModel: OrderListViewModel by viewModels()

    // Nullable backing field + non-null accessor is the standard binding pattern.
    private var _binding: FragmentOrderListBinding? = null
    private val binding get() = _binding!!

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        _binding = FragmentOrderListBinding.bind(view)
        val orders = OrderAdapter()          // local: an adapter keeps hold of its list view
        binding.list.adapter = orders

        // ❌ viewLifecycleOwner replaced by `this` here would register a NEW observer
        //    on every return from the back stack, each holding a dead view tree.
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.orders.collect { orders.submitList(it) }
            }
        }

        // Result delivered when THIS fragment is STARTED, even if the filter
        // sheet finished while we were stopped.
        setFragmentResultListener(FILTER_KEY) { _, bundle ->
            viewModel.applyFilter(bundle.getString(ARG_FILTER))
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null            // ❗ omit this and the whole view tree leaks
    }
}
```

### 4 · Why it was designed this way
Fragments had to survive configuration change, which meant the `FragmentManager` had to own instantiation (hence the no-arg constructor requirement and `FragmentFactory`) and had to be able to re-create fragments from a saved state without your code.

That in turn forced the two-lifecycle design: on the back stack the fragment **instance** is kept (so its state and `ViewModel` survive) while its **view** is destroyed to free memory. Two lifetimes, one object — a genuinely necessary complexity, and also the source of the single most common Android memory leak.

### 5 · 🏗️ How it works internally
`FragmentManager` holds a `FragmentStore` of active fragments and a list of `BackStackRecord`s. A `FragmentTransaction` is a recorded list of ops (`add`/`replace`/`remove`/`show`/`hide`/`setMaxLifecycle`) that is *not* executed when you build it:

| Call | Execution | Back stack | Throws after state saved? |
|---|---|---|---|
| `commit()` | Posted to the main looper, runs on the next pass | Allowed | ✅ `IllegalStateException` |
| `commitNow()` | Synchronous, immediately | ❌ Not allowed (throws if `addToBackStack` was used) | ✅ `IllegalStateException` |
| `commitAllowingStateLoss()` | Posted | Allowed | ❌ Silently drops the transaction from saved state |
| `executePendingTransactions()` | Forces all pending commits to run now | — | — |

`IllegalStateException: Can not perform this action after onSaveInstanceState` means the `FragmentManager` has already parcelled its state; a transaction after that point cannot be represented in the saved state, so restoring would silently lose it. The exception is the framework refusing to lose user data quietly. `commitAllowingStateLoss()` accepts the loss — legitimate only when the transaction is genuinely disposable (dismissing a transient progress dialog), never for navigation.

**The two lifecycles:**

| | Fragment lifecycle | `viewLifecycleOwner` |
|---|---|---|
| Created at | `onAttach`/`onCreate` | `onCreateView` returning non-null |
| Destroyed at | `onDestroy`/`onDetach` | `onDestroyView` |
| On the back stack | **Stays alive**, state intact | **Destroyed and recreated** on return |
| Instances per fragment | 1 | N (one per view creation) |

**What goes wrong with `this`.** Observing with `this` binds the observer to the *fragment* lifetime. Push the fragment onto the back stack and come back: `onCreateView` runs again, a **second** observer is registered against the same still-alive lifecycle, and the first one is still holding the old, destroyed view hierarchy. The symptom is a leak plus duplicated emissions plus `NullPointerException` on a stale binding. `viewLifecycleOwner` exists precisely to scope observers to the view.

**`FragmentContainerView`** replaced `<fragment>` tags and plain `FrameLayout` hosts. It routes `WindowInsets` to *all* children rather than only the first, fixes the z-ordering of exiting fragments during transitions, and ensures the `FragmentManager` — not the layout inflater — creates the fragment, so `FragmentFactory` and state restoration behave.

**`setFragmentResult` / `setFragmentResultListener`** replaced target-fragment and interface-callback patterns. Results are stored in the `FragmentManager` under a `requestKey` and delivered when the receiving fragment reaches `STARTED`, so a result produced while the receiver was stopped is not lost — the thing interface callbacks always got wrong.

**`DialogFragment`** exists because a bare `AlertDialog` is not lifecycle-aware: it leaks its `Activity` and vanishes on rotation. `DialogFragment` gives the dialog a `FragmentManager`-owned lifetime.

### 6 · ⚠️ Caveats & gotchas
- `viewLifecycleOwner` throws `IllegalStateException` when there is no view — do not touch it in `onCreate`, `onAttach` or after `onDestroyView`.
- Fragments must have a no-arg constructor; the `FragmentManager` re-creates them after process death. Constructor arguments are lost. Use `arguments: Bundle` or a `FragmentFactory`.
- Fragment `arguments` are parcelled into the same saved-state Binder transaction as everything else — they count toward the ~1 MB budget.
- `childFragmentManager` and `parentFragmentManager` are different stacks. Committing to the wrong one produces fragments that survive the wrong lifetime.
- `setRetainInstance(true)` is 🔴 deprecated; `ViewModel` replaces it and does not resurrect a fragment with a stale view.
- Fragment transitions and shared-element transitions do not compose with Compose animations; mixing both in one screen is a known source of flicker.

### 7 · 🧠 Misconceptions
- *"A fragment is destroyed when I navigate away."* — On the back stack the instance survives; only the view is destroyed. That asymmetry *is* the leak.
- *"`commit()` executes immediately."* — It is posted. Code after `commit()` runs before the transaction. Use `commitNow()` or `executePendingTransactions()` if you need it applied.
- *"`commitAllowingStateLoss()` fixes the crash."* — It hides it, and the state that would have been lost is now lost silently.
- *"Fragments are obsolete because of Compose."* — They remain the interop boundary for existing View screens, `PreferenceFragmentCompat`, and third-party SDKs with Fragment APIs.
- *"`onDestroyView` means the fragment is gone."* — It means only the view is gone. `onDestroy` is the instance.

### 8 · ✅❌ Pros & cons

| Aspect | Fragment | Activity per screen | Compose destination |
|---|---|---|---|
| Screen switch cost | In-process transaction | Binder round trip + window + theme inflation | None of these; Compose redraws part of the same window |
| Config-change survival | Manager re-creates from saved state | Full activity recreation | Handled by `ViewModel` + `rememberSaveable` |
| Lifecycles to reason about | **2** per fragment | 1 | 1 (the host activity) |
| Back stack | `FragmentManager`, independent of the task stack | The task stack itself | Navigation's own stack |
| Result passing | `setFragmentResult` (lifecycle-aware) | `ActivityResultContracts` | Plain function parameters |
| New Compose code | Not needed | Not needed | 🟢 the default |

### 9 · 🎯 When to use / avoid

| Use a Fragment when… | Use instead… |
|---|---|
| You are hosting existing View/XML screens | `@Composable` destinations for anything new |
| A library's API is a Fragment (maps, some payment SDKs) | — no choice |
| You need `PreferenceFragmentCompat` | A Compose settings screen if you are not tied to the preference XML |
| You need a lifecycle-safe dialog in a View app | `Dialog`/`AlertDialog` composables in Compose |
| Migrating incrementally | A single `ComponentActivity` + Navigation 3 for a new app |

### 10 · 🔍 How to observe it
```bash
# Live fragment tree and back-stack records:
adb shell dumpsys activity com.example.app | findstr /i "Fragment"
```
`FragmentManager.enableDebugLogging(true)` (or `adb shell setprop log.tag.FragmentManager VERBOSE`) traces every transaction. LeakCanary reports the classic chain as `Fragment → Binding → View`. Android Studio's **Layout Inspector** shows the live view tree so you can confirm a destroyed fragment's views are gone.

### 11 · 📚 References
- <https://developer.android.com/guide/fragments>
- <https://developer.android.com/guide/fragments/lifecycle>
- <https://developer.android.com/guide/fragments/fragmentmanager>
- <https://developer.android.com/guide/fragments/communicate>

---

## Service

🔴 **Hard rule:** if the work is deferrable, it is `WorkManager`, not a `Service`. A foreground service is a promise to the user, not a scheduling trick.

### 1 · In one line
A Service is a component without a screen. Today it has two uses: work the user can see happening through a notification (a **foreground service**), and letting other code call into it (a **bound service**).

### 2 · The problem it solves
The user starts a podcast and locks the phone. Your Activity is no longer visible, and soon the process may be killed. Something has to tell the system "this process is doing something the user cares about". That is a Service.

At first any app could start one at any time and stay alive as long as it liked. Dozens did, and batteries died by the afternoon. Since Android 8 the rules have become tighter with each version, and they amount to one idea: **if you want to stay alive, the user must be able to see it.** A foreground service must show a notification, must say what kind of work it does, and must hold the permission for that kind.

If the work can wait until the phone is charging or online, it does not need a service at all. `WorkManager` runs such work when conditions are right, even after a restart (chapter 13).

### 3 · Example
The user pressed "Export" and watches the progress in a notification. Note the order in `onStartCommand`: the notification comes first, before anything that could be slow. The notification needs a channel, and on Android 13+ the `POST_NOTIFICATIONS` permission, for the user to see it.

```kotlin
// Legitimate FGS: the user pressed "Export", sees a progress notification,
// and can cancel. Not "I want my sync to run".
class ExportService : LifecycleService() {

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        super.onStartCommand(intent, flags, startId)

        // ❗ FIRST statement. Any I/O before this risks the 5-second timeout.
        try {
            ServiceCompat.startForeground(
                this, NOTIFICATION_ID, buildProgressNotification(0),
                ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC,
            )
        } catch (e: IllegalStateException) {
            // Refused, for example because the daily dataSync hours (API 35+) are used up.
            // Chapter 13 shows how to hand the work to WorkManager instead.
            Log.w(TAG, "Not allowed to run in the foreground", e)
            stopSelf(startId); return START_NOT_STICKY
        }

        val exportId = intent?.getStringExtra(EXTRA_EXPORT_ID) ?: run {
            stopSelf(startId); return START_NOT_STICKY
        }

        lifecycleScope.launch {
            try {
                exporter.run(exportId) { p -> updateNotification(p) }
            } catch (e: IOException) {
                Log.e(TAG, "Export $exportId failed", e)
            } finally {
                // stopSelf(startId), not stopSelf(): a newer start must not be cancelled.
                stopSelf(startId)
            }
        }
        return START_NOT_STICKY
    }

    // API 35+: dataSync is capped at 6h/24h. Handle it or the system kills us.
    override fun onTimeout(startId: Int, fgsType: Int) {
        exporter.checkpoint()
        // Not stopSelf(startId): if a newer start exists, that would leave the service
        // running, and the system then crashes the app.
        stopSelf()
    }
}
```
```xml
<service
    android:name=".export.ExportService"
    android:exported="false"
    android:foregroundServiceType="dataSync" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
```

### 4 · Why it was designed this way
The design tension is that a service is a lifetime extension request, and lifetime extension is exactly what the memory killer and Doze exist to prevent. The platform's answer was to make the *user* the arbiter: work that keeps the process alive must be visible in the notification shade, and from API 34 it must additionally declare **which kind** of work it is (`foregroundServiceType`) and hold a matching permission — so the promise is machine-checkable, not just a claim.

Binding was left comparatively untouched because a bound service's lifetime is derived from a *live* client that already has its own priority; it extends nothing on its own.

### 5 · 🏗️ How it works internally
**Started services.** `startService()` → `onCreate()` (first time) → `onStartCommand(intent, flags, startId)` on the **main thread**. The return value tells `ActivityManagerService` what to do if the process is killed:

| Return | After a kill |
|---|---|
| `START_NOT_STICKY` | Not restarted. 🟢 Correct for almost everything — the work is re-triggered by whatever triggered it originally. |
| `START_STICKY` | Restarted with a **null** intent. Your `onStartCommand` must handle `intent == null`. |
| `START_REDELIVER_INTENT` | Restarted with the last intent redelivered. For work that must not be lost. |

`stopSelf(startId)` stops only if no newer start command arrived — bare `stopSelf()` races with a concurrent start and kills work you just accepted. It has a limit of its own: it compares only with the *newest* start. If exports 1 and 2 run at the same time and 2 finishes first, `stopSelf(2)` stops the service while 1 is still running. When starts can overlap, run them one after another or count them.

**Foreground services.** `startForegroundService()` gives you a **5-second** window to call `startForeground(id, notification, type)`. Miss it and API 31+ throws `ForegroundServiceDidNotStartInTimeException`. Since **API 34** `android:foregroundServiceType` is mandatory and each type requires its permission:

| Type | Permission |
|---|---|
| `mediaPlayback` | `FOREGROUND_SERVICE_MEDIA_PLAYBACK` |
| `location` | `FOREGROUND_SERVICE_LOCATION` |
| `dataSync` | `FOREGROUND_SERVICE_DATA_SYNC` |
| `camera` / `microphone` | `FOREGROUND_SERVICE_CAMERA` / `…_MICROPHONE` |
| `connectedDevice` | `FOREGROUND_SERVICE_CONNECTED_DEVICE` |
| `shortService` | None; for urgent work of up to about 3 minutes |

Since **API 35**, `dataSync` and the new `mediaProcessing` type are capped at **6 hours per 24-hour period**. The allowance is counted per type, is shared by all of your services of that type, and starts again when the user brings your app to the front. At the limit the system calls `Service.onTimeout(startId, fgsType)`, and you have a few seconds to call `stopSelf()` before a `RemoteServiceException` crashes the app. Android 15 also restricts which FGS types a `BOOT_COMPLETED` receiver may launch.

**Background-start restrictions.** API 26 blocks `startService()` from a background app (`IllegalStateException: Not allowed to start service Intent … app is in background`). API 31 blocks `startForegroundService()` from the background too (`ForegroundServiceStartNotAllowedException`), with a documented exception list (visible app, high-priority FCM, exact alarm, `BOOT_COMPLETED`, Bluetooth/companion-device events, and a few more).

**Bound services.** The service's `onBind()` returns an `IBinder`, the object through which clients call it. `bindService(intent, connection, BIND_AUTO_CREATE)` returns a boolean and is asynchronous: `ServiceConnection.onServiceConnected(name, binder)` arrives later on the main thread. The service lives while ≥1 client is bound. Cross-process binding needs a marshallable interface — **Messenger** (a single `Handler`, serialised, simple) or **AIDL** (generated stub, concurrent on the Binder pool, needed for real throughput or callbacks).

**`IntentService`** 🔴 (deprecated API 30) queued intents onto a single `HandlerThread` and stopped itself when the queue drained. `JobIntentService` 🔵 was the interim shim. Both are dead ends because they cannot be started from the background at all on modern releases. `WorkManager` replaces them and adds constraints, retry with backoff, reboot persistence and observability — see [13 · Concurrency & background work](13-concurrency-and-background-work.md).

### 6 · ⚠️ Caveats & gotchas
- Every service callback is on the **main thread**. A `Service` is not a thread; it is a lifetime.
- The 5-second `startForeground()` window includes `onCreate()`. Dependency-injection graph construction in `onCreate` has caused real timeout crashes.
- `bindService()` returning `true` only means the request was accepted. Failure arrives later as `onNullBinding`/`onServiceDisconnected`, or never.
- Forgetting `unbindService` leaks both the connection and the service; `ServiceConnection` holds a `Context`.
- `START_STICKY` restarts with a **null** intent. Code that dereferences `intent` crashes only after a low-memory kill — invisible in testing, common in production.
- A service that starts from `BOOT_COMPLETED` on Android 15+ may not use several FGS types at all.
- Service ANR timeouts are 20 s foreground / 200 s background — long enough that a blocked service looks like a hang rather than a crash.

### 7 · 🧠 Misconceptions
- *"A `Service` runs in the background."* — It runs on the main thread of your process. "Background" refers to the absence of UI, not to threading.
- *"A foreground service makes my work reliable."* — It makes it *visible*. It is also typed, permissioned, time-capped (API 35+) and unstartable from the background (API 31+).
- *"`START_STICKY` guarantees my work resumes."* — It requests a restart with a null intent, subject to background-start restrictions. It is not a durability mechanism.
- *"`IntentService` is fine for small jobs."* — Deprecated in API 30 and unstartable from the background since API 26.
- *"Binding keeps the service alive forever."* — Only while a client is bound; the last `unbindService` (with `BIND_AUTO_CREATE` and no `startService`) destroys it.

### 8 · ✅❌ Pros & cons

| Aspect | Foreground service | Bound service | `WorkManager` |
|---|---|---|---|
| User visibility | Mandatory notification | None | None |
| Background start | Blocked API 31+ except on a documented list | Allowed while a client is alive | Always — it is the point |
| Survives reboot | ❌ Needs `BOOT_COMPLETED` (restricted on API 35+) | ❌ | ✅ Persisted in its own database |
| Retry / backoff | You write it | N/A | Built-in `BackoffPolicy` |
| Time limit | 6 h/24 h for `dataSync`/`mediaProcessing` on API 35+ | Client-scoped | ~10 min per `Worker`, then re-enqueue |
| Payload | Intent extras (Binder-limited) | Binder interface | `Data`, 10 KB cap |
| Right for | Music, navigation, active call, user-watched export | IPC to your own or a partner process | Everything deferrable |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `mediaPlayback` FGS for audio the user started | A plain service for background sync → `WorkManager` |
| `location` FGS for an active navigation session | An FGS to "make work reliable" → constraints on `WorkManager` |
| Bound service + AIDL for real cross-process IPC | A bound service inside one process → a plain object |
| `Messenger` when the protocol is a few one-way messages | AIDL, whose generated concurrency you then have to reason about |
| `WorkManager` with `setExpedited` for urgent deferrable work | `startForegroundService` from the background — it throws |

### 10 · 🔍 How to observe it
```bash
# Every service in your app: started/bound state, client count, restart policy:
adb shell dumpsys activity services com.example.app

# Foreground-service state and type enforcement:
adb shell dumpsys activity processes | findstr /i "com.example.app fg"

# The timeout crash, by name:
adb logcat | findstr /i "ForegroundServiceDidNotStartInTime ForegroundServiceStartNotAllowed"
```
Perfetto's `binder` and `sched` tracks show whether `onStartCommand` blocked the main thread. Play Console Vitals reports excessive wakeups and background wake locks attributable to services.

### 11 · 📚 References
- <https://developer.android.com/develop/background-work/services>
- <https://developer.android.com/develop/background-work/services/fgs>
- <https://developer.android.com/about/versions/14/changes/fgs-types-required>
- <https://developer.android.com/about/versions/15/behavior-changes-15#datasync-timeout>
- <https://developer.android.com/guide/components/aidl>

---

## BroadcastReceiver

🟠 **Depends:** a receiver is a doorbell, not a worker. Do under 10 ms of routing and hand off.

### 1 · In one line
A `BroadcastReceiver` is a small object that the system calls to tell you something happened. One declared in the manifest is created for each message and thrown away afterwards.

### 2 · The problem it solves
Your app must reschedule its reminders after the phone restarts, because a restart clears alarms. Nothing of yours is running at that moment. The system announces "the phone has started", and wakes your app to hear it.

Originally any app could be woken for any announcement. Plug in a charger, and dozens of processes started at once. On a train with a flickering signal, "the network changed" (`CONNECTIVITY_ACTION`) did the same every few seconds. So Android 8 limited it. A receiver in the *manifest* can now be woken only for a short list of rare events, while a receiver registered *in code*, by an app that is already running, can still hear most of them.

A receiver runs on the main thread and has seconds, not minutes. Think of it as a doorbell. It tells you someone is there; it is not the place to hold the conversation.

### 3 · Example
Four receivers: a wrong one, one that is woken when the phone starts and hands the work to `WorkManager`, one that needs a moment of background work, and one that listens only while a screen is showing.

```kotlin
// ❌ Slow work inside onReceive. It runs on the main thread, so the app freezes for
//    8 seconds, and close to the deadline the system reports an ANR.
class BadReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        database.rebuildIndex()          // 8 seconds
    }
}

// ✅ Manifest receiver: route only, hand off durable work to WorkManager.
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != Intent.ACTION_BOOT_COMPLETED) return   // ❗ always check
        WorkManager.getInstance(context).enqueueUniqueWork(
            "resync-after-boot",
            ExistingWorkPolicy.KEEP,
            OneTimeWorkRequestBuilder<ResyncWorker>()
                .setConstraints(
                    Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build(),
                )
                .build(),
        )
    }
}

// ✅ goAsync when the work is short but genuinely asynchronous.
class ConfigReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val pending = goAsync()
        CoroutineScope(Dispatchers.IO).launch {
            try { configStore.refresh() } finally { pending.finish() }  // ❗ always finish
        }
    }
}

// ✅ Context-registered, API 34-safe: listens only while the screen is visible.
class BatteryActivity : ComponentActivity() {

    private val receiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) = showCharging()
    }

    override fun onStart() {
        super.onStart()
        ContextCompat.registerReceiver(
            this, receiver, IntentFilter(Intent.ACTION_POWER_CONNECTED),
            // targetSdk 34+ requires a flag unless every action is sent only by the system,
            // as this one is. Always passing one means you never have to check.
            ContextCompat.RECEIVER_NOT_EXPORTED,
        )
    }

    override fun onStop() {
        unregisterReceiver(receiver)
        super.onStop()
    }

    private fun showCharging() { /* update the screen */ }
}
```
```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<receiver android:name=".boot.BootReceiver" android:exported="false">
    <intent-filter><action android:name="android.intent.action.BOOT_COMPLETED" /></intent-filter>
</receiver>
```

### 4 · Why it was designed this way
API 26 could not simply delete manifest receivers — millions of apps depended on them — so it split the mechanism by *cost*: **context-registered** receivers cost nothing when your app is not running (there is nothing to deliver to), while **manifest** receivers cost a process fork per app per event. So manifest receivers were restricted to explicit broadcasts and a short allowlist of genuinely rare, genuinely important events.

API 34 then closed the other hole: a context-registered receiver was implicitly exported, so any app could forge your internal events. Forcing `RECEIVER_EXPORTED`/`RECEIVER_NOT_EXPORTED` makes that a decision instead of a default.

### 5 · 🏗️ How it works internally
`AMS.broadcastIntent()` resolves the intent against the manifest receiver index **and** the live runtime-registered receiver list, builds a `BroadcastRecord`, and enqueues it. For each target the system may fork a process, instantiate the receiver class, call `onReceive(context, intent)` on the **main thread**, and then drop the instance. That describes a *manifest* receiver. For one registered in code, the system calls the same object, which you created, as often as needed.

| | Manifest (`<receiver>`) | Context-registered |
|---|---|---|
| Can start a dead process | ✅ (allowlisted broadcasts only) | ❌ |
| Implicit broadcasts | 🔴 Banned since API 26 except the documented exceptions | ✅ Allowed |
| Lifetime | Per delivery | Until `unregisterReceiver` |
| API 34 requirement | `android:exported` | `RECEIVER_EXPORTED` / `RECEIVER_NOT_EXPORTED` |
| Right for | `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, explicit app-to-app | Everything scoped to a live screen |

**The API 26 exception list** (documented; not exhaustive here) keeps `ACTION_BOOT_COMPLETED`, `ACTION_LOCKED_BOOT_COMPLETED`, `ACTION_MY_PACKAGE_REPLACED`, `ACTION_LOCALE_CHANGED`, SMS/MMS delivery, USB accessory attach, and a few connectivity/telephony actions available to manifest receivers. Explicit broadcasts (targeting your component by name) and broadcasts guarded by a signature permission were never restricted.

**Ordered vs normal.** `sendBroadcast()` delivers to all receivers in unspecified order, concurrently. `sendOrderedBroadcast()` delivers one at a time in descending `android:priority`, and each receiver can `setResultData()`/`setResultCode()` for the next or `abortBroadcast()` to stop the chain. Ordered is far slower, because each receiver waits for the one before it. Use it only when passing a result along is the point. Since Android 16, priority is respected only among receivers in the *same process*, so you cannot use it to run ahead of another app.

**Cached apps wait.** Since Android 14 the system may hold broadcasts for context-registered receivers while your process is cached, then deliver them, sometimes merged into one, when it wakes. Do not count them. Read the current state instead.

**The deadline.** `onReceive` must return within roughly **10 seconds** for a foreground broadcast and **60 seconds** for a background one (about 10–20 s and 60–120 s on Android 14+, depending on how busy the processor is). Overrunning is an ANR, an "App Not Responding" error, of type "BroadcastReceiver timeout".

`goAsync()` returns a `PendingResult` that keeps the process at raised priority until you call `finish()` — it buys a *little* more time and, critically, keeps the process alive while a coroutine finishes; it does **not** remove the deadline, and leaking the `PendingResult` keeps your process pinned.

**Deprecated in-app buses.** Sticky broadcasts 🔴 (deprecated API 21) had no delivery guarantees and no security. `LocalBroadcastManager` 🔴 was deprecated by AndroidX because it is an app-wide event bus with no lifecycle awareness, no ordering, and no type safety — `SharedFlow`/`StateFlow` gives all three plus cancellation. See [03 · Coroutines & Flow](03-coroutines-and-flow.md).

### 6 · ⚠️ Caveats & gotchas
- Always check `intent.action`. One receiver class registered for several filters, or a forged explicit broadcast, will otherwise run the wrong branch.
- The `Context` handed to a manifest receiver is a `ReceiverRestrictedContext`: `registerReceiver` and `bindService` from it throw.
- `BOOT_COMPLETED` is delivered to every registered app at once, on a device that is also finishing boot. Anything expensive there is contended and slow, and on Android 15+ a `BOOT_COMPLETED` receiver may not launch several foreground-service types.
- A manifest receiver's instance is discarded after `onReceive`. Callbacks captured inside it fire into a dead object; coroutines launched without `goAsync()` are killed when the process is deprioritised.
- Registering in `onCreate` and unregistering in `onDestroy` does not leak, but it keeps listening while the screen is hidden. Pair `onStart`/`onStop` for anything that only updates the screen. Forgetting to unregister does leak the Activity. (In a Compose screen, `DisposableEffect` does the pairing; chapter 04.)
- Exported receivers with no permission are directly callable by any app — treat `intent` as attacker-controlled.

### 7 · 🧠 Misconceptions
- *"Manifest receivers no longer work."* — They work for explicit broadcasts and the documented exception list. Only *implicit* ones were banned.
- *"`goAsync()` gives me unlimited time."* — It raises priority and defers completion; the ANR deadline and the low-memory killer still apply.
- *"`onReceive` runs on a background thread."* — It runs on the main thread of your process.
- *"`LocalBroadcastManager` is a lightweight in-app bus."* — It is deprecated; `SharedFlow` is typed and cancellable, and `repeatOnLifecycle` makes collecting it lifecycle-aware.
- *"Ordered broadcasts are just prioritised."* — They are **serialised**: each receiver's latency is added to every later receiver's deadline.

### 8 · ✅❌ Pros & cons

| Aspect | Manifest receiver | Context-registered | `SharedFlow` (in-app) |
|---|---|---|---|
| Works when the app is dead | ✅ (allowlisted broadcasts) | ❌ | ❌ |
| Cost per event | Possible process fork per app | Near zero | An object allocation |
| Deadline | ~10 s fg / ~60 s bg, then ANR | Same | None |
| Security | `exported` + optional permission | `RECEIVER_NOT_EXPORTED` | In-process; no IPC surface |
| Type safety | `Intent` extras, untyped | `Intent` extras, untyped | Fully typed |
| Lifecycle awareness | None | Manual register/unregister | `repeatOnLifecycle` |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| Manifest receiver for `BOOT_COMPLETED` / `MY_PACKAGE_REPLACED` | Manifest receivers for connectivity → `WorkManager` constraints or `NetworkCallback` |
| Context-registered receiver for a live screen observing a system event | `LocalBroadcastManager` 🔴 → `SharedFlow` |
| Explicit broadcast between two of your own apps (signature permission; needs [one signing key for both](18-security-and-privacy.md#permission-protection-levels)) | Implicit broadcast for in-app events — any app can hear it |
| `goAsync()` for sub-second async work | `goAsync()` for anything slow → `WorkManager` |
| `ContextCompat.registerReceiver` with an explicit export flag | `registerReceiver` without a flag → `SecurityException` on targetSdk 34+ for anything but system broadcasts |

### 10 · 🔍 How to observe it
```bash
# Registered receivers, pending broadcasts, and the historical broadcast log:
adb shell dumpsys activity broadcasts | findstr /i com.example.app

# Send a test broadcast to your own component (explicit, so the ban does not apply).
# Only the system may send BOOT_COMPLETED, and the receiver is not exported, so this needs
# root: an emulator image WITHOUT the Play Store. On a real phone, restart it instead.
adb root
adb shell am broadcast -a android.intent.action.BOOT_COMPLETED -n com.example.app/.boot.BootReceiver

# Broadcast ANRs name the receiver:
adb logcat | findstr /i "BroadcastReceiver timeout ANR in"
```

### 11 · 📚 References
- <https://developer.android.com/develop/background-work/background-tasks/broadcasts>
- <https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions>
- <https://developer.android.com/about/versions/14/behavior-changes-14#runtime-receivers-exported>
- <https://developer.android.com/reference/android/content/BroadcastReceiver>

---

## ContentProvider

🟠 **Depends:** essential at the UID boundary (`FileProvider`, SAF, search, sync); pure overhead inside one app.

### 1 · In one line
A `ContentProvider` lets another app read or write data that your app owns, through addresses that start with `content://`.

### 2 · The problem it solves
You want to email a report your app generated. The file is in your app's private folder, which the mail app cannot open. Making the folder public would expose everything in it to everyone.

What you want is narrower: *this app* may read *this file*, for *this* job. A provider makes that possible. The mail app receives an address such as `content://com.example.app.fileprovider/reports/may.pdf`, asks for its contents, and the request goes through your provider, which checks that permission was given.

Three things make this better than a shared folder:

1. Permission can be given for a single address, for as long as the receiving screen is open.
2. The address stays the same when you change how the data is stored. The phone's contacts database has been redesigned several times without breaking the apps that read it.
3. Large results are passed through shared memory a window at a time, so a list of 100,000 rows does not have to fit in one message.

For sharing files you do not write a provider at all. AndroidX has a ready-made one, `FileProvider`. Inside a single app you do not need one either; read your database directly.

### 3 · Example
First the everyday case, sharing a file with `FileProvider`. Then a provider written by hand, which you need only when you publish your own data. `Cursor` is the platform's type for reading rows one at a time.

```kotlin
// ❌ FileUriExposedException on API 24+, and it hands out a permanent raw path.
fun shareBroken(context: Context, report: File) {
    context.startActivity(Intent(Intent.ACTION_SEND).apply {
        type = "application/pdf"
        putExtra(Intent.EXTRA_STREAM, Uri.fromFile(report))
    })
}

// ✅ FileProvider + a grant scoped to the receiving task.
fun shareReport(context: Context, report: File) {
    val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", report)
    val send = Intent(Intent.ACTION_SEND).apply {
        type = "application/pdf"
        putExtra(Intent.EXTRA_STREAM, uri)
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }
    context.startActivity(Intent.createChooser(send, null))
}

// A provider you publish. Note: query() runs on a Binder thread — thread safety
// is yours, and the caller is another UID, so every argument is untrusted.
class ExportProvider : ContentProvider() {

    private val matcher = UriMatcher(UriMatcher.NO_MATCH).apply {
        addURI(AUTHORITY, "reports", CODE_REPORTS)
        addURI(AUTHORITY, "reports/#", CODE_REPORT_ID)
    }

    // Returning true must be cheap: this runs before Application.onCreate().
    override fun onCreate(): Boolean = true

    override fun query(
        uri: Uri, projection: Array<String>?, selection: String?,
        selectionArgs: Array<String>?, sortOrder: String?,
    ): Cursor = when (matcher.match(uri)) {
        // ❗ Never interpolate `selection` into SQL — it is caller-controlled.
        //    Fixed queries + bound arguments only.
        CODE_REPORTS -> db.reportDao().cursorAll()
        CODE_REPORT_ID -> db.reportDao().cursorById(ContentUris.parseId(uri))
        else -> throw IllegalArgumentException("Unknown URI: $uri")
    }

    override fun getType(uri: Uri): String = when (matcher.match(uri)) {
        CODE_REPORTS -> "vnd.android.cursor.dir/vnd.com.example.report"
        CODE_REPORT_ID -> "vnd.android.cursor.item/vnd.com.example.report"
        else -> throw IllegalArgumentException("Unknown URI: $uri")
    }

    override fun insert(uri: Uri, values: ContentValues?): Uri? = null
    override fun update(u: Uri, v: ContentValues?, s: String?, a: Array<String>?) = 0
    override fun delete(uri: Uri, s: String?, a: Array<String>?) = 0
}
```

### 4 · Why it was designed this way
The interface is deliberately CRUD-shaped (`query`/`insert`/`update`/`delete`/`openFile`) rather than arbitrary RPC because it had to be *generic*: `ContentResolver`, sync adapters, `CursorAdapter`, `SearchManager` and the Storage Access Framework are all written against that fixed shape. Arbitrary RPC would have required every consumer to know every provider.

The startup ordering — providers before `Application.onCreate()` — exists because another app may call your provider without ever starting your UI; the process must be able to answer a `ContentResolver` call the moment it is bound. That guarantee is what libraries then exploited.

### 5 · 🏗️ How it works internally
`ContentResolver.query(uri, …)` asks `ActivityManagerService` for the provider owning the authority (starting the process if necessary), receives an `IContentProvider` Binder proxy, and calls through `ContentProvider.Transport` in the target process, which enforces permissions before dispatching to your method. Provider methods run on the **Binder thread pool**, so they must be thread-safe — unlike every other component callback.

A `Cursor` is not copied through the transaction. The provider fills a `CursorWindow` — an ashmem shared-memory region, **2 MB** by default — and the client reads directly from it; scrolling past the window triggers a re-fill. A single row larger than the window throws `SQLiteBlobTooBigException` ("Row too big to fit into CursorWindow"), which is why you never `SELECT` a column of large binary data (a **BLOB**). The similarly named `CursorWindowAllocationException` is different: the window itself could not be created, usually because cursors were opened and never closed.

**Permissions and grants:**

| Mechanism | Scope |
|---|---|
| `android:readPermission` / `writePermission` | Blanket, install-time |
| `android:grantUriPermissions` + `<grant-uri-permission>` | Enables per-URI temporary grants |
| `FLAG_GRANT_READ_URI_PERMISSION` on the intent | Grant lives until the receiving task finishes |
| `takePersistableUriPermission()` | Survives reboot; used by SAF for "remember this folder" |

**`FileProvider`** is the sanctioned answer to `FileUriExposedException`, thrown since API 24 whenever a `file://` URI crosses to another app. It maps configured directories to `content://` URIs so the receiver gets a revocable handle instead of a raw path:

```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data android:name="android.support.FILE_PROVIDER_PATHS"
               android:resource="@xml/file_paths" />
</provider>
```
The other half is `res/xml/file_paths.xml`, which says which folder may be shared. Name one narrow folder, never the root:

```xml
<paths>
    <!-- context.filesDir/reports/ appears as content://…fileprovider/reports/ -->
    <files-path name="reports" path="reports/" />
</paths>
```

A file outside the listed folders makes `getUriForFile()` throw `IllegalArgumentException: Failed to find configured root`.

Note `exported="false"` **and** `grantUriPermissions="true"`: nobody may query it directly; access exists only through a grant you attached to an intent.

**`DocumentsProvider`** is the SAF variant — it exposes a document tree to the system file picker so users pick from your app's storage as if it were a drive.

**Startup cost.** `ActivityThread.installContentProviders()` runs before `Application.onCreate()`. Each provider is class-loaded, constructed, given a context and has `onCreate()` called on the main thread, and publishing must complete in roughly **10 seconds** or the process is killed. Ten SDK auto-init providers is ten class loads and ten `onCreate()`s that no profiler attributes to your code — see [App Startup](#app-startup-androidxstartup).

### 6 · ⚠️ Caveats & gotchas
- Provider methods run on Binder pool threads. Unsynchronised mutable state in a provider is a genuine race, not a theoretical one.
- A provider whose `onCreate()` opens a database or reads preferences puts synchronous disk I/O on every cold start of every entry point, before you can defer anything.
- `selection`/`selectionArgs` from another app are untrusted. Joining them into an SQL string lets another app run its own SQL in your database (**SQL injection**).
- `exported` defaults to **true** below `targetSdk` 17 and false at 17+. State it anyway, so that nobody has to remember. An accidentally exported provider is a full data leak.
- URI grants persist for the life of the receiving *task*, which can be far longer than the user expects. Use `revokeUriPermission` for sensitive one-shot shares.
- A cursor row larger than the 2 MB `CursorWindow` throws. Stream blobs with `openFile`/`ParcelFileDescriptor`, never a BLOB column.

### 7 · 🧠 Misconceptions
- *"A provider is how you access a database."* — Room is how you access a database. A provider is how you expose data across a **process boundary**.
- *"Providers only start when queried."* — Every provider declared for your process is created at process start, whether or not it is ever used.
- *"`exported="false"` means nobody can read my `FileProvider`."* — Correct, and that is the point: access is exclusively via grants you attach to intents.
- *"`FileProvider` encrypts or copies the file."* — It only translates a path to a revocable `content://` handle.
- *"`CursorLoader` is the way to observe a provider."* — 🔵 Historical. Use `ContentResolver.registerContentObserver` with a Flow, or Room's own observation.

### 8 · ✅❌ Pros & cons

| Aspect | `ContentProvider` | Direct Room/file access in-process |
|---|---|---|
| Cross-UID sharing | ✅ The only sanctioned structured mechanism | ❌ Impossible |
| Per-call cost | Binder round trip + parcel + `CursorWindow` fill | A function call |
| Cold-start cost | `onCreate()` on the main thread before `Application.onCreate()` | None |
| Type safety | Untyped `Cursor` + `ContentValues`, strings everywhere | Compile-checked Room entities |
| Security | URI grants, per-provider permissions, path-level control | Process sandbox only |
| Threading | Binder pool — you own the synchronisation | Room enforces main-thread rules |

### 9 · 🎯 When to use / avoid

| Use a provider when… | Use instead… |
|---|---|
| Sharing files with other apps → `FileProvider` | `file://` URIs, which throw since API 24 |
| Exposing app storage to the system picker → `DocumentsProvider` | Custom file-browser intents |
| A platform feature requires one (search suggestions, sync adapters, widgets) | — no alternative |
| Publishing data to a companion app you also ship | A signature-permission-guarded `Service` with AIDL if the API is not CRUD-shaped. Google Play signs each app with a key of its own, so either way choose a shared key for the two apps before the first public release, or the permission is not granted |
| Library auto-initialisation | `androidx.startup`, or an explicit `init()` call |
| In-app data access | Room / DataStore — see [11 · Data & persistence](11-data-and-persistence.md) |

### 10 · 🔍 How to observe it
```bash
# Every provider your process publishes — including the ones libraries added:
adb shell dumpsys package com.example.app | findstr /i "Provider"

# Query your own provider from the shell (it must be exported, or you get a SecurityException):
adb shell content query --uri content://com.example.app.export/reports

# Prove the startup cost: providers appear inside bindApplication, before
# any Application.onCreate slice, in a Perfetto startup trace.
adb shell am start -W -S -n com.example.app/.HomeActivity
```
An app that targets API 24+ crashes with `FileUriExposedException` as soon as it sends a `file://` URI to another app, so this mistake shows itself. `StrictMode`'s `detectContentUriWithoutPermission()` (API 26+) reports the quieter one: a `content://` URI sent without the grant flag.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/providers/content-provider-basics>
- <https://developer.android.com/reference/androidx/core/content/FileProvider>
- <https://developer.android.com/guide/topics/providers/document-provider>
- <https://developer.android.com/guide/topics/manifest/provider-element>

---

## The manifest, line by line

🔴 **Hard rule:** review the **merged** manifest for every release variant, not the file you wrote.

### 1 · In one line
The manifest that ships in your app is not the file you wrote. The build combines yours with one from every library you use, and the result is the only description of your app that Android and Google Play ever read.

### 2 · The problem it solves
You release an update. Play now says your app needs the `READ_PHONE_STATE` permission. You never asked for it. You search your project and find nothing.

It came from a library. Libraries need components and permissions too, and it would be tedious if every app had to copy their XML by hand. So the build **merges** the manifests automatically. Adding a dependency is one line in Gradle, and you do not see what else came with it.

Two skills follow: knowing what each important line means, and knowing how to see and control the merged result.

### 3 · Example
First the Gradle settings that end up in the manifest, then a realistic manifest. `${deepLinkHost}` is a **placeholder** that the build replaces with the value from Gradle. Anything starting with `tools:` is an instruction to the build and does not ship.

```kotlin
// build.gradle.kts — the numbers that end up in <uses-sdk>, plus placeholders.
android {
    namespace = "com.example.shop"       // where relative android:name values resolve
    compileSdk = 37                      // build against the newest API surface
    defaultConfig {
        applicationId = "com.example.shop"
        minSdk = 26                      // install gate
        targetSdk = 36                   // behaviour gate; Play floor since 31 Aug 2026
        manifestPlaceholders["deepLinkHost"] = "shop.example.com"
    }
    buildTypes {
        debug {
            applicationIdSuffix = ".debug"   // so both builds can be installed at once
            manifestPlaceholders["deepLinkHost"] = "staging.example.com"
        }
    }
}
```
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
                     android:maxSdkVersion="28" />
    <uses-permission android:name="android.permission.CAMERA" />
    <!-- Without this, Play delists every device with no camera. -->
    <uses-feature android:name="android.hardware.camera" android:required="false" />

    <application
        android:name=".ShopApplication"
        android:label="@string/app_name"
        android:allowBackup="false"
        tools:replace="android:allowBackup"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:networkSecurityConfig="@xml/network_security_config"
        android:localeConfig="@xml/locales_config"
        android:supportsRtl="true"
        android:theme="@style/Theme.Shop">

        <activity android:name=".HomeActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter android:autoVerify="true">
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="https" android:host="${deepLinkHost}" />
            </intent-filter>
        </activity>

        <!-- An SDK's auto-init provider we do not want on the cold-start path. -->
        <provider
            android:name="com.acme.ads.AdsInitProvider"
            android:authorities="${applicationId}.acme-init"
            tools:node="remove" />
    </application>
</manifest>
```

### 4 · Why it was designed this way
Two design choices dominate. First, **behaviour is gated on `targetSdk`, not on the device's API level**, so a five-year-old APK keeps most of its five-year-old behaviour after an OS update. Not all of it: each release also has a list of changes that affect *every* app, whatever its target. That is why `targetSdk` bumps are real work: they opt you into every behaviour change at once.

Second, the merger **fails loudly on attribute conflicts** rather than picking a winner. It cannot know whether a library's `allowBackup="true"` is a considered decision or a copy-paste, so it stops and makes a human choose. `tools:replace` is that human's signature on the decision.

### 5 · 🏗️ How it works internally

**`<uses-sdk>` — three numbers, three completely different jobs:**

| Setting | Where it lives | What it actually does |
|---|---|---|
| `minSdkVersion` | Gradle → manifest | Install gate on Play; enables/disables desugaring and lint API checks; the *floor* for every API you call unqualified |
| `targetSdkVersion` | Gradle → manifest | **Behaviour gate.** Declares "I was tested against API N", so the platform applies N's semantics. Play requires **API 36+** for new apps and updates since 31 Aug 2026 |
| `compileSdk` | Gradle **only** — you never write it in the manifest | The `android.jar` you compile against. Can (and normally should) be newer than `targetSdk`; affects nothing at runtime |

**`<uses-permission>`** installs an install-time permission or declares a runtime one. `android:maxSdkVersion` retires a permission that a newer API replaced — the canonical case being `WRITE_EXTERNAL_STORAGE` with `android:maxSdkVersion="28"`, after which scoped storage and `MediaStore` took over. Leaving it unbounded requests a sensitive permission on modern devices for nothing.

**`<uses-feature android:required>`** drives **Play filtering**: `required="true"` removes your app from the store for devices lacking the hardware. The trap is *implicit* features — declaring `CAMERA` permission implies `android.hardware.camera` is required unless you say otherwise, which hides your app from every device without a suitable camera, such as many TVs, cars and Chromebooks:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
```

**`<application>` attributes worth an explicit decision:**

| Attribute | Default | Why it matters |
|---|---|---|
| `allowBackup` | **`true`** | Opts your app data into cloud backup. Auth tokens, databases and preferences leave the device unless excluded. Set `false`, or scope precisely with `android:dataExtractionRules` (API 31+) / `android:fullBackupContent`. For apps targeting 31+, `false` stops cloud backup but, on some manufacturers' devices, not a direct phone-to-phone transfer; exclude secrets in the rules as well. |
| `usesCleartextTraffic` | `false` at targetSdk 28+ | Setting `true` re-enables plaintext HTTP app-wide. Use `networkSecurityConfig` for a single legacy host instead. |
| `networkSecurityConfig` | none | Per-domain trust anchors, certificate pinning, and debug-only overrides. See [18 · Security & privacy](18-security-and-privacy.md). |
| `largeHeap` | `false` | 🔺 Requests a bigger heap **limit**. It lengthens GC pauses and hides leaks; justified only for genuinely large working sets (photo/video editing). |
| `enableOnBackInvokedCallback` | `true` at targetSdk 36+ on Android 16+, otherwise `false` | Predictive back. Below target 36, `true` opts in. At 36, `false` is a documented *temporary* opt-out. Migrate to `OnBackPressedDispatcher` / `BackHandler` instead. |
| `supportsRtl` | `false` | Without it, `start`/`end` attributes silently behave as `left`/`right`. |
| `localeConfig` | none | Required for the system per-app language picker (API 33+). |
| `intentMatchingFlags` | none | API 36+ Safer Intents opt-in; also settable per `<activity>`. |

**`android:exported`** is mandatory for every component with an `<intent-filter>` at `targetSdk` 31+ — a build error otherwise. The fix is a decision, not a value: `false` unless another app genuinely must reach it.

**Manifest merger.** Documents are merged lowest-priority first, highest last, so the highest priority wins:

1. Build-variant manifests: the full variant first (`src/freeDebug/`), then the build type (`src/debug/`), then the flavour (`src/free/`)
2. The app module's `src/main/AndroidManifest.xml`
3. Library manifests, including those of the libraries your libraries bring with them, in dependency order (earlier dependencies outrank later ones)

| Directive | Effect |
|---|---|
| `tools:node="merge"` | Default — combine attributes and children |
| `tools:node="replace"` | Your element wholly replaces the lower-priority one, **discarding its children** |
| `tools:node="remove"` | Delete the element from the merged output |
| `tools:node="removeAll"` | Delete every matching element of that type |
| `tools:replace="a,b"` | Your values for these attributes win |
| `tools:remove="a"` | Strip this attribute from the merged element |
| `tools:overrideLibrary="pkg"` | Accept a library whose `minSdkVersion` is higher than yours |

> **Worked conflict.** Your app sets `android:allowBackup="false"`; `com.acme:sdk:1.0` declares `true`. The build fails:
> ```
> Manifest merger failed : Attribute application@allowBackup value=(false) from AndroidManifest.xml:12:9-36
>   is also present at [com.acme:sdk:1.0] AndroidManifest.xml:8:9-35 value=(true).
>   Suggestion: add 'tools:replace="android:allowBackup"' to <application> element
>   at AndroidManifest.xml:9:5-41:19 to override.
> ```
> The merger refuses because both are explicit and it cannot rank intent. The fix records the decision:
> ```xml
> <manifest xmlns:android="http://schemas.android.com/apk/res/android"
>           xmlns:tools="http://schemas.android.com/tools">
>     <application
>         android:allowBackup="false"
>         tools:replace="android:allowBackup">
> ```
> ⚠️ The wrong fixes are (a) changing your value to match the library — which silently opts your users' tokens into cloud backup — and (b) `tools:node="replace"` on `<application>`, which discards every child element the library contributed, including its provider.

**Placeholders** are substituted by AGP at merge time: `manifestPlaceholders["deepLinkHost"] = "shop.example.com"` in `build.gradle.kts`, `${deepLinkHost}` in the manifest. `${applicationId}` is always available and is why library provider authorities are written `${applicationId}.fileprovider` — two apps built from the same library must not collide on an authority, which is a hard install failure (`INSTALL_FAILED_CONFLICTING_PROVIDER`).

### 6 · ⚠️ Caveats & gotchas
- `allowBackup` defaults to **`true`**. Every app that never thought about it is backing user data to the cloud.
- `tools:node="replace"` on `<application>` silently drops library-contributed children. Prefer the narrowest directive that works.
- A misspelled placeholder fails an app build: `requires a placeholder substitution but no value for <typo> is provided`. A *wrong value* does not. `deepLinkHost = "shop.exmaple.com"` builds happily and your links never open the app.
- Two apps on one device cannot share a provider authority. Hard-coding one in a library breaks any user who installs both your app and your debug build.
- `android:name=".Foo"` resolves against `namespace`, which is decoupled from `applicationId`. Changing `applicationId` per flavour is safe; changing `namespace` is not.
- A library can add a permission you never requested. Users see it on the Play listing and in Settings; only the merged manifest reveals it.
- `targetSdk` 36 turns on edge-to-edge (your app draws behind the status and navigation bars, with no way to opt out) and predictive back, and makes orientation/resize locks advisory on displays at least 600 dp wide. Bumping it is a UI project, not a one-line change.

### 7 · 🧠 Misconceptions
- *"`compileSdk` changes runtime behaviour."* — It only changes which APIs compile. `targetSdk` is the behaviour gate.
- *"Raising `targetSdk` is a version-number change."* — It opts you into every behaviour change between your old and new target simultaneously.
- *"The manifest I wrote is the manifest that ships."* — The merged one ships. Libraries add components, permissions and metadata to it.
- *"`<uses-permission>` and `<uses-feature>` are the same list."* — Permissions gate access; features gate **Play distribution**. Getting `required` wrong removes you from the store for whole device classes.
- *"`largeHeap` gives my app more memory."* — It raises a limit. Real memory comes from the same constrained device, and GC pauses grow with heap size.

### 8 · ✅❌ Pros & cons

| Aspect | Declarative manifest | Cost |
|---|---|---|
| Install-time decisions | Play filtering and permission grants with zero app CPU | Wrong `required` flags silently delist device classes |
| Compatibility | `targetSdk` keeps most old behaviour per app | Every bump is a batch of behaviour changes to test |
| Library ergonomics | Dependencies bring their own components automatically | Your attack surface, permissions and startup cost grow invisibly |
| Conflict handling | Merger fails loudly rather than guessing | `tools:` directives are a second language with sharp edges |
| Build cost | Merging is milliseconds | The merger report is a build artefact nobody reads until an incident |

### 9 · 🎯 When to use / avoid

| Do | Don't |
|---|---|
| `tools:replace="android:allowBackup"` — narrow and explicit | `tools:node="replace"` on `<application>` |
| `tools:node="remove"` on a specific `<meta-data>` to disable one initialiser | `tools:node="removeAll"` on `<provider>`, which strips `FileProvider` too |
| `${applicationId}.authority` for any provider in shared code | A literal authority string in a library |
| `maxSdkVersion` on permissions superseded by newer APIs | Requesting a legacy storage permission unbounded |
| Read `manifest-merger-<variant>-report.txt` when anything is surprising | Guess which manifest won |

### 10 · 🔍 How to observe it
```bash
# What actually shipped, decoded from the binary manifest in the APK/AAB:
# (Android Studio: Build -> Analyze APK -> AndroidManifest.xml)

# The merger's decision log, per variant — every element, and who won:
type app\build\outputs\logs\manifest-merger-release-report.txt

# The final merged XML before packaging:
type app\build\intermediates\merged_manifests\release\processReleaseManifest\AndroidManifest.xml
```
Android Studio's manifest editor has a **Merged Manifest** tab that colour-codes each element by its originating manifest — the fastest way to answer "where did this permission come from".

### 11 · 📚 References
- <https://developer.android.com/guide/topics/manifest/manifest-intro>
- <https://developer.android.com/build/manage-manifests>
- <https://developer.android.com/guide/topics/manifest/uses-sdk-element>
- <https://developer.android.com/guide/topics/manifest/uses-feature-element>
- <https://developer.android.com/google/play/requirements/target-sdk>

---

## Process start & `ActivityThread`

🟢 **Do this:** treat cold start as a fixed framework protocol you can only make *shorter*, never reorder.

### 1 · In one line
This is what happens, step by step, between "the system wants your app" and your first line of code, and why each step can make your app slow to open.

### 2 · The problem it solves
Your app takes two seconds to open. You time `MainActivity.onCreate()`, and it takes 80 ms. Where is the rest?

Most of it is spent before your Activity exists. The process has to be created, your code loaded, every `ContentProvider` started, and your `Application` object created. To shorten that, you have to know what is in it.

Android has already removed the largest part. Loading the framework's own classes from scratch would cost every app hundreds of milliseconds and tens of megabytes. So at boot the phone prepares one process, **Zygote**, with the framework loaded, and copies it for each app. Copying a process is called a **fork**, and it is quick because the copy shares its memory with the original until one of them changes something (**copy-on-write**).

The copy knows nothing about *your* app, though. The rest of the sequence, called `bindApplication`, loads your code and creates your `Application`. `ActivityThread` is the class that runs it.

### 3 · Example
An `Application` class that does very little, on purpose. `attachBaseContext` is the earliest point where your code can run. `Trace` puts a named mark in a performance recording. The process check matters only for apps that use more than one process, covered in [Processes](#processes).

```kotlin
class ShopApplication : Application() {

    // Static since API 28 — reliable, no ActivityManager scan, safe before onCreate.
    private val isMainProcess: Boolean
        get() = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            getProcessName() == packageName
        } else {
            // Pre-28 fallback: the process name is the cmdline of this pid.
            File("/proc/self/cmdline").readText().trim('\u0000') == packageName
        }

    override fun attachBaseContext(base: Context) {
        super.attachBaseContext(base)
        // Runs before onCreate and before any provider. Dynamic-feature resources
        // must be installed here or later code will not see split assets.
        SplitCompat.install(this)
    }

    override fun onCreate() {
        // Trace before super so the section covers the whole callback in Perfetto.
        Trace.beginSection("ShopApplication.onCreate")
        super.onCreate()
        try {
            if (!isMainProcess) return          // :playback process needs none of this
            CrashReporter.install(this)         // must be first: it reports the rest
            ProcessLifecycleOwner.get().lifecycle.addObserver(SessionTracker)
            // Everything else is deferred until after the first frame is on screen.
        } finally {
            Trace.endSection()
        }
    }
}
```

### 4 · Why it was designed this way
The design trades **flexibility for start latency and memory**. Because the framework is pre-loaded before the fork, apps cannot choose their framework version — but they start in tens of milliseconds instead of seconds, and a hundred processes share one copy of framework code.

The second trade-off is that `system_server` drives your lifecycle over Binder rather than your process polling for work. That keeps policy (who may start what, when, and at what priority) in one privileged place, at the cost of your app never knowing *why* a callback arrived.

### 5 · 🏗️ How it works internally
The same story as in the opening, now with the real names:

```mermaid
sequenceDiagram
    participant L as Launcher
    participant ATMS as ActivityTaskManagerService
    participant PMS as PackageManagerService
    participant Z as Zygote
    participant AT as AppProcess
    L->>ATMS: startActivity MAIN/LAUNCHER
    ATMS->>PMS: resolve component, check exported + permission
    ATMS->>Z: no process, so fork
    Z->>AT: RuntimeInit then ActivityThread.main
    AT->>AT: Looper.prepareMainLooper
    AT->>ATMS: attachApplication with ApplicationThread binder
    ATMS->>AT: bindApplication
    AT->>AT: LoadedApk, Instrumentation, Application.attachBaseContext
    AT->>AT: installContentProviders, every provider onCreate
    AT->>AT: Application.onCreate
    ATMS->>AT: ClientTransaction - LaunchActivityItem, ResumeActivityItem
    AT->>AT: Activity onCreate, onStart, onResume, first frame
```

`ActivityTaskManagerService`, `ActivityManagerService` and `PackageManagerService` are three parts of `system_server`: they manage screens and tasks, processes and services, and installed apps.

1. **Fork.** `ZygoteInit` accepts a socket command from `system_server`, forks, and the child runs `RuntimeInit.applicationInit()` which reflects into `ActivityThread.main(String[])`.
2. **Main looper.** `main()` calls `Looper.prepareMainLooper()`, constructs `ActivityThread`, calls `attach(false, startSeq)`, then `Looper.loop()`. If `loop()` ever returns, the framework throws `RuntimeException("Main thread loop unexpectedly exited")` — the main thread is *defined* as the thread running that loop.
3. **Attach.** `attach()` calls `IActivityManager.attachApplication(mAppThread, startSeq)`. `mAppThread` is an `ApplicationThread`, an `IApplicationThread.Stub` — a **Binder stub, not a Java `Thread`**. This is the single most-misread class name in the framework.
4. **Bind.** `system_server` calls back into `ApplicationThread.bindApplication(...)`, which posts `H.BIND_APPLICATION` to the main looper. `handleBindApplication()` then, in order: sets the process name via `Process.setArgV0`, builds `LoadedApk` (your `ClassLoader`, your resources), creates `Instrumentation`, creates the app `ContextImpl`, and calls `Instrumentation.newApplication()`.
5. **`attachBaseContext`.** `Application.attach(context)` invokes `attachBaseContext(context)`. Apart from the constructor of your `Application` class, this is the earliest code of yours that can run, and the first place where a `Context` is usable — it is where `SplitCompat.install()` goes (and where `MultiDex.install()` went, 🔵 obsolete since minSdk 21 + AGP native multidex).
6. **Providers.** `installContentProviders()` runs **before** `Application.onCreate()`. Each declared provider for this process is class-loaded, constructed, `attachInfo()`-ed and its `onCreate()` called on the main thread. Publishing must finish within roughly **10 s** or the process is killed.
7. **`Application.onCreate()`.** `Instrumentation.callApplicationOnCreate(app)`.
8. **Activity.** `system_server` sends a `ClientTransaction` carrying `LaunchActivityItem` (+ `ResumeActivityItem`), executed by `TransactionExecutor`. `performLaunchActivity()` calls `Instrumentation.newActivity()`, `Activity.attach()` (base context, window, token, `mMainThread`), then `callActivityOnCreate()`.
9. **First frame.** `onResume` → `WindowManagerGlobal.addView` → `ViewRootImpl` → first `Choreographer#doFrame` traversal. Only now does the user see anything; `ActivityTaskManager` logs `Displayed com.example/.MainActivity: +NNNms`.

**Multi-process:** steps 1–7 repeat *in full* for every process. `Application.onCreate()` runs once **per process**, not once per app — an `:remote` service start pays your entire DI graph, logging setup and SDK init again.

**`Instrumentation`** is the seam the whole test stack hangs on: `AndroidJUnitRunner` *is* an `Instrumentation`, and because it owns `newActivity`/`callActivityOnCreate`, `ActivityScenario` and Espresso can drive lifecycle deterministically. See [19 · Platform internals](19-platform-internals.md) for `system_server`, Binder threading and `ClientTransaction` details.

### 6 · ⚠️ Caveats & gotchas
- Work in `Application.onCreate()` is charged to **every** entry point: a widget refresh, a `BOOT_COMPLETED` receiver and a Firebase message all pay it, not just app launch.
- `attachBaseContext` runs before resources are fully configured; calling `getString()` there can return the wrong locale under per-app language settings.
- `Application.onTerminate()` is never called on a real device — it exists for the emulator's simulated process teardown only. There is no process-shutdown hook.
- Blocking I/O in `Application.onCreate()` is the single most common cause of "startup ANR" reports, because the 5 s input-dispatch timer can start before your first frame.
- `Instrumentation` is replaceable, so anything that assumes `newActivity` produces exactly your class breaks under Robolectric and instrumentation test runners.

### 7 · 🧠 Misconceptions
- *"`ApplicationThread` is a background thread."* — It is a Binder stub. Its methods run on a Binder thread pool thread and immediately post to the main looper.
- *"Zygote forks a copy of my app."* — Zygote contains only the framework. Your dex is loaded after the fork, in `bindApplication`.
- *"`Application.onCreate()` is the earliest hook."* — `attachBaseContext` and every `ContentProvider.onCreate()` run before it. Libraries exploit exactly that ordering.
- *"Cold start ends at `onCreate()`."* — Vitals and `am start -W` measure to first frame. Heavy `onCreate` work that defers layout still counts.

### 8 · ✅❌ Pros & cons

| Aspect | Zygote + `ActivityThread` model | Cost |
|---|---|---|
| Start latency | Framework pre-loaded and pre-verified before fork | App dex load, verification and provider init still on the critical path |
| Memory | Copy-on-write sharing of framework heap/classes across all app processes | Every extra process re-pays app-level init (DI graph, SDKs) with no sharing |
| Determinism | One fixed sequence, identical on every device | You cannot reorder it — provider init before `Application.onCreate` is not negotiable |
| Testability | `Instrumentation` is a clean substitution point | Anything caching `Application` statically breaks between tests |
| Framework version | Locked to the device image | No per-app framework upgrades; hence the AndroidX compat layer |

### 9 · 🎯 When to use / avoid

| Do this in `Application.onCreate()` | Put it somewhere else |
|---|---|
| Crash reporter installation (must precede everything it reports) | Analytics/session SDKs → after first frame, via `Lifecycle` observer or `Handler.post` |
| Cheap process-wide singletons with no I/O | Anything touching disk, network or `SharedPreferences` → lazy or coroutine after draw |
| `StrictMode` policy in debug builds | Feature-specific setup → the feature's entry point |
| A process-name guard around all of the above | Library init → an `androidx.startup` lazy `Initializer` |

### 10 · 🔍 How to observe it
```bash
# Authoritative cold-start number, including first frame:
adb shell am start -W -S -n com.example.app/.MainActivity   # TotalTime / WaitTime

# The framework's own measurement, on every launch:
adb logcat -s ActivityTaskManager:I | findstr Displayed
```
From API 35, `ActivityManager.getHistoricalProcessStartReasons()` returns `ApplicationStartInfo` objects on the user's own device: why the process started, whether it was cold, warm or hot, and a timestamp for each phase. That is the way to measure real starts in production.

**Perfetto** is Android's trace viewer: it draws what each thread did, millisecond by millisecond, as named bars called slices. With the "app startup" preset it shows `bindApplication`, `activityStart` and `Choreographer#doFrame` slices; your `Trace.beginSection` names appear inline. Macrobenchmark's `StartupTimingMetric` is the regression gate for CI.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/vitals/launch-time>
- <https://developer.android.com/reference/android/app/Application>
- <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/app/ActivityThread.java>
- <https://developer.android.com/guide/components/processes-and-threads>

---

## App Startup (`androidx.startup`)

🟢 **Do this:** use it to make library initialisation *ordered and lazy*; do not expect the consolidation alone to be a win.

### 1 · In one line
App Startup is a small library that lets several libraries share one start-up `ContentProvider`, run in a stated order, and run later instead of at launch.

### 2 · The problem it solves
You add an analytics library. You write no code to start it, and yet it works. How?

It added a `ContentProvider` to your merged manifest. Firebase, WorkManager, Lifecycle, Emoji2 and many advertising SDKs have all used this. Providers are created before `Application.onCreate()`, so a library can use one as a hook to start itself. It shares no data; it is a trick.

One is harmless. An app with ten such libraries has ten extra `<provider>` entries, each with its own unique authority, and creates ten objects on the main thread at every launch, before your `Application.onCreate()`. The order between them is not defined, there is no standard way to delay them, and a library that opens a database or reads preferences there delays every start.

### 3 · Example
An `Initializer` has two methods: `create()` does the work, and `dependencies()` says what must be ready first. Logging is wanted from the beginning, so it is listed in the manifest. The catalogue is expensive, so it is not listed, and runs only when a screen asks for it.

```kotlin
// 1. Cheap, must be eager: everything else logs through it.
class LoggingInitializer : Initializer<Logger> {
    override fun create(context: Context): Logger =
        Logger.install(context.applicationContext, level = if (BuildConfig.DEBUG) VERBOSE else WARN)

    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}

// 2. Expensive: opens the catalogue DB. Declared but NOT listed in the manifest,
//    so it never runs eagerly — the first screen that needs it triggers it.
class CatalogInitializer : Initializer<CatalogRepository> {
    override fun create(context: Context): CatalogRepository {
        val logger = AppInitializer.getInstance(context).initializeComponent(LoggingInitializer::class.java)
        return CatalogRepository(CatalogDatabase.open(context), logger)
    }

    // Declaring the edge is what guarantees Logger exists inside create().
    override fun dependencies(): List<Class<out Initializer<*>>> =
        listOf(LoggingInitializer::class.java)
}

// 3. Lazy trigger, off the cold-start path, on a background dispatcher.
class CatalogViewModel(app: Application) : AndroidViewModel(app) {
    private val repo = viewModelScope.async(Dispatchers.IO) {
        AppInitializer.getInstance(getApplication()).initializeComponent(CatalogInitializer::class.java)
    }
}
```
```xml
<!-- src/main/AndroidManifest.xml — only LoggingInitializer is eager. -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data android:name="com.example.log.LoggingInitializer"
               android:value="androidx.startup" />
    <!-- Third-party SDK auto-init we do not want before consent: -->
    <meta-data android:name="com.acme.ads.AdsInitializer"
               tools:node="remove" />
</provider>
```

### 4 · Why it was designed this way
The constraint is that the *hook* must stay a `ContentProvider` — nothing earlier exists. So App Startup keeps exactly one provider and turns the rest into **metadata**. That converts N provider registrations into 1 provider + N `<meta-data>` entries, adds a dependency edge model the platform never had, and — crucially — makes "eager" an opt-in property of each initialiser rather than a property of the mechanism.

Honest framing: the per-provider saving is small (a few hundred microseconds to a couple of milliseconds each). **The real win is that `dependencies()` gives you a safe way to move work off the eager path**, which the raw provider model did not.

### 5 · 🏗️ How it works internally
`startup-runtime` declares one provider:

```xml
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge" />
```

`InitializationProvider.onCreate()` calls `AppInitializer.getInstance(context).discoverAndInitialize()`, which reads its **own** `<meta-data>` entries via `PackageManager.getProviderInfo(..., GET_META_DATA)`. Every entry whose value is the string `androidx.startup` names an `Initializer` class. (`tools:node="merge"` is an instruction to the build, explained in [the manifest section](#the-manifest-line-by-line).)

```xml
<meta-data android:name="com.example.log.LoggingInitializer"
           android:value="androidx.startup" />
```

For each discovered class `AppInitializer` runs a depth-first walk: it adds the class to a set of those being initialised, recurses into `dependencies()` first, then calls `create(context)` and caches the result in `mInitialized` keyed by class. (`mDiscovered` is a different set: the classes named in the manifest.) Re-entering a class already on the stack throws `IllegalStateException("Cannot initialize … Cycle detected.")`. Lazy consumers call `AppInitializer.getInstance(context).initializeComponent(Foo::class.java)`, which runs the same walk on demand and returns the cached instance thereafter.

Two levels of opt-out, both merger directives:

| Goal | Directive |
|---|---|
| Disable one library's initialiser, keep App Startup | `<meta-data android:name="…Initializer" tools:node="remove" />` inside a `tools:node="merge"` provider element |
| Remove App Startup's provider entirely | `<provider android:name="androidx.startup.InitializationProvider" android:authorities="${applicationId}.androidx-startup" tools:node="remove" />` |

⚠️ Removing `WorkManagerInitializer` without supplying `Configuration.Provider` on your `Application` (or calling `WorkManager.initialize()`) makes the first `WorkManager.getInstance()` throw `IllegalStateException: WorkManager is not initialized properly`. That is the intended contract, not a bug.

### 6 · ⚠️ Caveats & gotchas
- `create()` runs **on the main thread** during provider init. `androidx.startup` does not make anything asynchronous; it only lets you not run it yet.
- Cycles are detected at runtime, not compile time, and only on the path that is actually initialised — a cycle behind a lazy initialiser can ship undetected.
- The metadata name must be the **fully qualified class name** and is not refactor-safe: renaming the class in Kotlin does not rewrite the manifest string. Failure mode is `StartupException: Unable to instantiate …` at cold start.
- `tools:node="remove"` on a `<meta-data>` only works if your `<provider>` element uses `tools:node="merge"`; a bare provider element with `tools:node="replace"` drops every other library's entry too.
- App Startup does not remove providers you do not control — a library that ships its own provider still ships its own provider. Check the merged manifest, not the dependency list.

### 7 · 🧠 Misconceptions
- *"Adding App Startup speeds up cold start."* — Adding it changes nothing by itself. Moving work behind `initializeComponent()` is what speeds it up.
- *"Initialisers run in declaration order."* — They run in dependency order; anything not expressed in `dependencies()` has undefined relative order.
- *"`dependencies()` injects the dependency."* — It only orders creation. You still fetch the instance yourself via `initializeComponent`.
- *"It replaces dependency injection."* — It has no scopes, no qualifiers, no lifetimes beyond process. Hilt/Dagger own that; see [10 · Dependency injection](10-dependency-injection.md).

### 8 · ✅❌ Pros & cons

| Aspect | With `androidx.startup` | Without (per-library providers) |
|---|---|---|
| Manifest entries | 1 provider + N `<meta-data>` | N providers, N unique authorities |
| Cold-start cost | Provider overhead paid once; eager initialisers still on critical path | Provider overhead × N, all eager, all before `Application.onCreate` |
| Ordering | Explicit DAG, cycle-checked at runtime | Undefined; libraries work around it with retries and static flags |
| Laziness | `initializeComponent()` opt-in per initialiser | Impossible without forking the library |
| Binary size | ~10 KB library | Zero extra |
| Opt-out | `tools:node="remove"` on one `<meta-data>` | `tools:node="remove"` on the whole provider, often breaking the SDK |

### 9 · 🎯 When to use / avoid

| Use `androidx.startup` when… | Use instead… |
|---|---|
| You publish a library that needs zero-config init | Require an explicit `Foo.init(context)` call — clearer, and app authors control timing |
| Several initialisers have a real ordering constraint | Hilt/Dagger with `@Singleton` providers if the graph is app-internal |
| You want SDK init to be lazy without forking the SDK | `tools:node="remove"` plus a manual call at the point of first use |
| The work must complete before the first frame | Nothing — if it must be eager, it is cold-start cost either way; make it cheaper instead |

### 10 · 🔍 How to observe it
```bash
# Which providers actually shipped (the ground truth, after merging):
adb shell "dumpsys package com.example.app | sed -n '/ContentProvider Authorities/,/^$/p'"
```
`Build → Analyze APK → AndroidManifest.xml` lists every merged `<meta-data>`. In Perfetto, provider work appears inside the `bindApplication` slice **before** any `Application.onCreate` slice you added — that gap is exactly the auto-init cost.

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/app-startup>
- <https://developer.android.com/reference/androidx/startup/Initializer>
- <https://developer.android.com/build/manage-manifests>

---

## Processes

🔺 **Rarely correct:** multi-process is justified by isolation, never by a wish for "more background".

### 1 · In one line
One app can run in more than one process. It buys isolation, and it costs a second copy of everything.

### 2 · The problem it solves
Your photo app uses a native library that sometimes crashes on damaged files. A native crash ends the process, and the whole app closes.

If the decoder ran in a process of its own, only that process would die, and your screen could say "this photo could not be opened". There are two more reasons of the same kind: a feature with a very large memory peak, which you want to release completely afterwards, and content you do not trust, which should run with **no** permissions at all.

The last has its own switch, `android:isolatedProcess="true"`. The service gets a separate user id with no permissions and no access to your files, and can talk only through the connection you give it. The browser engine inside Chrome and `WebView` is protected in this way.

What does *not* work is using a second process to keep background work alive. It is the most common reason people try it, and the internals below show why it does the opposite.

### 3 · Example
`:playback` runs in its own process, so it also runs `Application.onCreate()` again. The class below asks which process it is in and starts only what that one needs.

```kotlin
// Guarding init is not optional in a multi-process app — without it, every
// :playback start pays the full main-process initialisation.
class ShopApplication : Application() {

    override fun onCreate() {
        super.onCreate()
        // Static since API 28; no ActivityManager scan, works before anything else.
        val process = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) getProcessName()
                      else File("/proc/self/cmdline").readText().trim('\u0000')

        // Crash reporting belongs in EVERY process, tagged so you can tell them apart. The
        // isolated :render process below has no files and no network, so a reporter that
        // needs either must be skipped there (Process.isIsolated(), API 28+).
        CrashReporter.install(this, processTag = process.substringAfter(':', "main"))

        when (process) {
            packageName -> initMainProcess()                  // DI graph, analytics, UI deps
            "$packageName:playback" -> initPlaybackProcess()   // ExoPlayer + notification only
            else -> Unit
        }
    }
}
```
```xml
<!-- Media playback survives a UI-process crash and keeps its own heap budget. -->
<service
    android:name=".playback.PlaybackService"
    android:exported="false"
    android:process=":playback"
    android:foregroundServiceType="mediaPlayback" />

<!-- Untrusted content rendering: no permissions, no filesystem, no network. -->
<service
    android:name=".preview.UntrustedRenderService"
    android:exported="false"
    android:isolatedProcess="true"
    android:process=":render" />
```

### 4 · Why it was designed this way
Android's security and memory model is already per-process — UID, sandbox, heap limit and `oom_score_adj` are all process properties — so extending the manifest with a process name gave apps access to the *existing* isolation primitives with no new machinery.

The trade the platform declined to make was sharing: two processes of the same app share **nothing** in the Java heap. There is no shared-memory object model, so all coordination is Binder, `ContentProvider`, or a file. That is a deliberate simplification — a shared mutable heap across processes would need distributed GC — and it is exactly what makes multi-process expensive in practice.

### 5 · 🏗️ How it works internally
`android:process=":playback"` on a component creates a **private** process named `com.example.app:playback` (the leading colon means private to your UID and not accessible to other apps). A name that starts with a lower-case letter creates a *global* process with that exact name. It works, but its only extra ability is letting another app with the same shared user id run inside it, and shared user ids are 🔴 deprecated. Use the colon form.

The full `bindApplication` sequence from [Process start](#process-start--activitythread) repeats for each process:

| Cost | Consequence |
|---|---|
| `Application.onCreate()` | Runs **again**, in full — SDKs, logging, DI graph |
| `ContentProvider.onCreate()` | Every provider declared for that process is created again |
| Class loading | Dex files are mmapped and shared, but `Class` objects, statics and JIT profiles are per-process |
| Singletons | Two instances. `object Foo` in Kotlin is per-process, and each sees its own state |
| Heap | Two separate heaps, each with its own per-app limit; no object sharing |
| Shared state | Only via Binder (including `Messenger`), `ContentProvider`, or files — never a field |
| Crash reporting / StrictMode / LeakCanary | Must be initialised per process, or the `:remote` process reports nothing |

**Priority.** `ActivityManagerService` assigns each process an `oom_score_adj` from its most important component: foreground activity, then visible activity, foreground service, other things the user can notice, background service, and last of all cached. Low scores are safest. When memory runs short, a system daemon called `lmkd` (the low-memory killer) kills the highest score first.

A `:remote` process running only a *started background* service sits far down that list. It dies **before** your main process while the user is looking at your app. (Once your app is in the background with nothing running, its main process is cached, and that ranks lower still.) A *bound* service is different: it is lifted to roughly the importance of the client bound to it, for as long as the binding lasts. While your visible Activity is bound to `:remote`, that process is well protected; when the Activity unbinds, the protection ends.

`ActivityManager.RunningAppProcessInfo.importance` reports the current bucket, but it is a diagnostic snapshot, not a lifecycle contract.

### 6 · ⚠️ Caveats & gotchas
- Kotlin `object` singletons, Hilt `@Singleton` bindings and in-memory caches are **per process**. Two processes silently diverge, and the bug looks like data corruption.
- Room's default invalidation is per-process; multi-process access needs `enableMultiInstanceInvalidation()` and a shared-file locking story.
- `SharedPreferences.MODE_MULTI_PROCESS` is 🔴 broken by design — each process caches the file independently and nothing guarantees that one sees what the other wrote. An ordinary DataStore must also be used from one process only; `MultiProcessDataStoreFactory` (DataStore 1.1+) exists for sharing.
- A separate process does **not** exempt you from background execution limits, Doze, or app standby buckets. They are per-app policies.
- Debugging: Android Studio attaches to one process at a time; `adb logcat` mixes them. Tag your logs with the process name or you will chase ghosts.
- Two processes of one app cannot use the same `WebView` data directory since API 28. Call `WebView.setDataDirectorySuffix("render")` in the second process before creating a `WebView` there, or it crashes.
- Each process re-pays cold-start cost, so a `:remote` service start can be surprisingly slow the first time — often hundreds of milliseconds of pure initialisation.

### 7 · 🧠 Misconceptions
- *"A separate process makes work more reliable in the background."* — It makes it *more* killable: a process with no visible component ranks lower and dies first.
- *"Two processes share memory because it's one app."* — They share nothing on the Java heap. Only mmapped dex/resources pages are shared, and only because they are read-only.
- *"Multi-process doubles my heap."* — It gives you two heap *limits*, but also two copies of every framework and app object you initialise twice. Net gain only if the split is real.
- *"`isolatedProcess` is just another process."* — It runs under an isolated UID with essentially no permissions and no filesystem access. Most code will not run there at all.
- *"I can share a singleton via a static field."* — Statics are per-`ClassLoader`, and there is one `ClassLoader` per process.

### 8 · ✅❌ Pros & cons

| Aspect | Single process | Multi-process |
|---|---|---|
| Crash blast radius | Whole app | Contained to one process |
| Memory | One heap, one limit | Two heaps; duplicate framework + app init in each |
| Startup | One `Application.onCreate()` | One per process, on every entry into that process |
| Shared state | Field access, free | Binder/provider/file, with parcelling on every call |
| DI | One graph | One graph **per process**, each with its own scopes |
| Debuggability | One logcat stream, one debugger | Interleaved logs, one debugger attach at a time |
| Security | App sandbox | Plus isolated UID via `isolatedProcess` |

### 9 · 🎯 When to use / avoid

| Use `android:process` when… | Use instead… |
|---|---|
| Hosting native code or a decoder that can segfault | For "background work" → `WorkManager` |
| Rendering untrusted content → `isolatedProcess` | For memory pressure → fix the leak; see [14 · Performance & memory](14-performance-and-memory.md) |
| A genuinely long-lived media/navigation session that must survive UI crashes | For a large feature module → dynamic feature delivery, same process |
| Exposing a service to *other* apps that must not be able to crash your UI | For "faster startup" → it is strictly slower |

### 10 · 🔍 How to observe it
```bash
# Which of your processes exist right now, with pids:
adb shell ps -A | findstr com.example.app

# Priority (oom_score_adj) and importance per process — who dies first:
adb shell dumpsys activity processes | findstr /i "com.example.app adj="

# Per-process memory, including what is actually shared:
adb shell dumpsys meminfo com.example.app
```
In Android Studio, **Logcat** has a process selector, and the Profiler attaches per process — profile `:playback` separately or you will see nothing.

### 11 · 📚 References
- <https://developer.android.com/guide/components/processes-and-threads>
- <https://developer.android.com/guide/topics/manifest/service-element>
- <https://developer.android.com/reference/android/app/ActivityManager>

---

## Resources

🟢 **Do this:** treat `res/` as a compiled, configuration-indexed database — because that is exactly what `resources.arsc` is.

### 1 · In one line
Resources are the texts, images, colours, sizes and layouts in your `res/` folder. You may provide several versions of the same one, and Android picks the version that suits the phone.

### 2 · The problem it solves
You write "Pay now" on a button. A French user needs "Payer", a user in the dark needs a lighter colour, and a tablet has room for two columns. With `if` statements in code, every screen would be full of them, and a translator could not work on it.

Instead you put each version in a folder whose name says when to use it:

```text
res/values/strings.xml          <string name="pay">Pay now</string>
res/values-fr/strings.xml       <string name="pay">Payer</string>
res/values-night/colors.xml     colours for dark mode
res/layout-sw600dp/home.xml     layout for screens at least 600 dp wide
```

The part after the dash is a **qualifier**. Your code says only `R.string.pay`. `R` is a class the build generates, with a number for each resource. If nothing more specific fits, Android uses the folder without a qualifier, which is why you must always have one.

This also makes downloads smaller, since Play can send each phone only the languages and image sizes it needs. And when the user changes the language or switches to dark mode, the system can choose everything again.

One rule causes most of the confusion: when several folders fit, Android does **not** pick "the most specific". It follows a fixed list of priorities. The worked example below shows a tablet layout losing to a French one.

### 3 · Example
A class with three common mistakes, and the corrected version. `prefs` is a `SharedPreferences`, a small key-value file.

```kotlin
// ❌ Three bugs in three lines.
class BadIcons(private val context: Context) {
    fun iconFor(name: String): Int =
        // 1. getIdentifier is a runtime string lookup: slow, and the resource
        //    shrinker can only guess which drawables it needs.
        context.resources.getIdentifier(name, "drawable", context.packageName)

    fun remember(id: Int) =
        // 2. R ints are build-local. After the next release this row points
        //    at a random drawable — or at nothing.
        prefs.edit().putInt("last_icon", id).apply()

    fun titleSizePx(sp: Float) =
        // 3. Wrong since API 34: font scaling is non-linear, so this over-scales.
        sp * context.resources.configuration.fontScale * context.resources.displayMetrics.density
}

// ✅ Fixed: exhaustive mapping, semantic persistence, platform conversion.
enum class Category(@DrawableRes val icon: Int, @StringRes val label: Int) {
    GROCERY(R.drawable.ic_grocery, R.string.category_grocery),
    PHARMACY(R.drawable.ic_pharmacy, R.string.category_pharmacy);
}

class Icons(private val context: Context) {
    // R8 sees every reference, so shrinking still works.
    fun iconFor(category: Category): Int = category.icon

    // Persist the semantic key, never the int.
    fun remember(category: Category) =
        prefs.edit().putString("last_category", category.name).apply()

    // Platform conversion honours non-linear scaling on API 34+.
    fun titleSizePx(sp: Float): Float = TypedValue.applyDimension(
        TypedValue.COMPLEX_UNIT_SP, sp, context.resources.displayMetrics,
    )
}

// Theme attributes must be resolved against a themed Context (Activity/View),
// never the Application context.
@ColorInt
fun View.themeColor(@AttrRes attr: Int): Int = TypedValue().let { out ->
    check(context.theme.resolveAttribute(attr, out, true)) { "Attribute is not in this theme" }
    // The theme may point at a colour resource or contain the colour itself.
    if (out.resourceId != 0) ContextCompat.getColor(context, out.resourceId) else out.data
}
```

### 4 · Why it was designed this way
Lookup happens constantly during inflation and drawing, so the design optimised hard for **read speed and zero parsing at runtime**. Hence: XML is compiled to a binary table at build time; every string lives in one shared pool so repeated strings cost one entry; and resources are addressed by a packed integer rather than a name, so a lookup is an array index rather than a hash of a string.

The price is paid in exactly the places that surprise people. Integer IDs are assigned at link time, so they **change between builds**. And qualifier precedence must be a fixed table rather than "most specific wins", because "most specific" is not well-defined when a device matches `sw600dp` and `night` and `fr` simultaneously.

### 5 · 🏗️ How it works internally
**The table.** AAPT2 compiles each `res/` file to a flat intermediate, then *links* them into `resources.arsc`: one chunk per package containing, per resource type, a type-spec (which configurations exist for each entry) and one type chunk per configuration holding the actual values — plus a global string pool. A resource ID is packed as `0xPPTTEEEE`:

| Field | Width | Meaning |
|---|---|---|
| `PP` | 8 bits | Package: `0x01` = the framework (`android.R`), `0x7f` = your app, other values for shared/overlay packages |
| `TT` | 8 bits | Type index: 1-based index of `string`/`drawable`/`layout`/… **in this build** |
| `EEEE` | 16 bits | Entry index within that type **in this build** |

Read `0x7f0b0002` as: your app (`7f`), type 11 (`0b`, perhaps `string` in this build), entry 2. Both indices are assigned at link time. Add one string and every later entry's ID can shift. **Resource IDs are therefore build-local and must never be persisted** to disk, a database, a server or an analytics event.

**The selection algorithm** (the documented one, in order):

1. Eliminate every candidate whose qualifiers *contradict* the device configuration. (`values-fr` is eliminated on a Japanese device; unqualified `values` never is.)
2. Take the next qualifier from the fixed precedence table.
3. If no surviving candidate uses that qualifier, go to step 2.
4. Otherwise eliminate every candidate that does **not** use it, and go to step 2.

Precedence, highest first: **MCC/MNC (mobile country and network code) → language+script+region → grammatical gender (API 34+) → layout direction → smallestWidth → available width → available height → screen size → screen aspect → round → wide colour gamut → HDR → orientation → UI mode → night mode → density → touchscreen → keyboard availability → primary text input → navigation availability → primary non-touch navigation → platform version.**

Density is the exception: it is never eliminated, because a bitmap from any bucket can be scaled. The system picks the closest bucket, preferring to downscale.

> **Worked resolution.** Device: `fr-rCA`, `sw720dp`, landscape, night mode on, `xxhdpi`. Candidates for `@layout/dashboard`: `layout/`, `layout-fr/`, `layout-sw600dp/`, `layout-sw720dp-land/`, `layout-night/`.
>
> 1. Nothing contradicts the config, so all five survive. (`layout-de/` would have been eliminated here.)
> 2. MCC/MNC: no candidate uses it → skip.
> 3. Language: `layout-fr/` uses it → eliminate `layout/`, `layout-sw600dp/`, `layout-sw720dp-land/`, `layout-night/`. **Only `layout-fr/` remains.**
> 4. Done — `layout-fr/dashboard.xml` wins.
>
> This is the result that shocks people: the carefully built `layout-sw720dp-land/` is discarded because **language outranks screen size**, and the French layout is a phone layout. The fix is not reordering folders — precedence is not configurable — it is `layout-fr-sw720dp-land/`, or (far better) not having language-specific layouts at all: put translations in `values-fr/strings.xml` and keep one layout.

The rest of this subsection covers the rules you meet every week.

**Density and `dp`.** Screens pack different numbers of dots into an inch (dpi), so a size given in pixels would look different on every phone. A `dp` is a pixel on a 160 dpi screen, scaled for every other. `mdpi` = 160 dpi is the baseline, so `px = dp × (dpi / 160)`: `ldpi` 0.75×, `mdpi` 1×, `hdpi` 1.5×, `xhdpi` 2×, `xxhdpi` 3×, `xxxhdpi` 4×. A 48 dp touch target is 144 px on `xxhdpi`.
**`sp` vs `dp`.** `sp` is `dp` adjusted for the text size the user chose in Settings. Since **API 34** the adjustment is **non-linear**: with scaling up to 200%, text that is already large grows less than small text. Body text becomes readable and headings do not overflow.

So let the platform convert. `TypedValue.applyDimension(COMPLEX_UNIT_SP, …)` and Compose's `.sp` are correct. Hand-written `spValue * configuration.fontScale * density` is now **wrong**, and gives oversized headings. Use `sp` for text and `dp` for everything else, but do not put `sp` text in a container with a fixed `dp` height: at 200% the text is cut off.

**Vector vs bitmap.** A `VectorDrawable` stores shapes and draws them when needed (keeping the result in a bitmap internally), so one file serves every density and the app is smaller. The cost is the drawing. Complex paths, many gradients or large sizes are measurably slow, so keep vectors small and simple. Photographs and complex art stay as bitmaps: WebP rather than PNG, one per density bucket you need.

**Styles, themes and `?attr/`.** A *style* is a set of attribute values applied to one view. A *theme* is a style attached to a whole `Context`, so everything inside can refer to it. `?attr/colorPrimary` means "whatever `colorPrimary` is in the current theme". It is looked up **when it is read**, by searching the current theme and then its parents.

That late lookup is what makes dark mode and dynamic colour work without duplicate layouts. It is also why inflating a view with the `Application` context fails: that context has no Material theme, so the lookup ends in `IllegalStateException` or `UnsupportedOperationException`. Putting `android:theme` on a view wraps its context in a `ContextThemeWrapper` for everything beneath it.

**Configuration changes** destroy and recreate the Activity by default, so that every resource is chosen again. `android:configChanges` suppresses that and calls `onConfigurationChanged` instead. The resources have *still* changed, so anything you kept (a resolved colour, a dimension, an inflated drawable) is now out of date.

**Shrinking.** `isShrinkResources = true` (with `isMinifyEnabled = true`) removes resources that nothing refers to. AGP 9.3 adds a shorter form, `optimization { enable = true }`, that turns on both. The trouble is `Resources.getIdentifier()`, which finds a resource by a *name built at runtime*. The shrinker cannot know that name. In its default "safe" mode it guesses, keeping every resource whose name could match a string in your code. The result is that unused files stay in, and that a name it did not guess is removed and missing at runtime. Where a dynamic lookup is unavoidable, state what to keep in `res/raw/keep.xml` (`tools:keep`, `tools:discard`, `tools:shrinkMode="strict"`).

### 6 · ⚠️ Caveats & gotchas
- Every qualified resource needs an **unqualified default**, or you get `Resources.NotFoundException` on the first device whose configuration you did not anticipate. (Images that differ only by density are the exception: Android scales the nearest one.)
- Qualifiers in a directory name must appear in precedence order (`values-fr-night`, not `values-night-fr`). The documentation says a wrongly ordered directory is ignored; a current build (tried with AGP 9.5) stops with "Invalid resource directory name".
- `R` fields are not compile-time constants (in library modules always, and in app modules by default since AGP 8), so they cannot be used in Java `switch` cases or annotation arguments. With `nonTransitiveRClass` (default since AGP 8) a module's `R` contains only its **own** resources.
- Caching a resolved colour, dimension or drawable across a configuration change gives you yesterday's theme. Re-read from `Resources` after `onConfigurationChanged`.
- `Resources.getSystem()` carries the *device* configuration: no per-app locale, no app theme, no app density overrides.
- Large `VectorDrawable`s are re-rendered on size change; a full-screen illustration as a vector is measurably slower than a WebP.
- Resource shrinking is not verification. When any lookup is dynamic, list those resources in `keep.xml` and test the release build. `shrinkMode="strict"` goes further and switches the guessing off; use it once the list is complete.

### 7 · 🧠 Misconceptions
- *"The most specific folder wins."* — Precedence is a fixed table. Language outranks screen size, which outranks orientation, which outranks density.
- *"`R.id` values are stable."* — They encode a type index and an entry index assigned at link time. Adding one resource shifts them.
- *"`sp` is `dp` times `fontScale`."* — True only below API 34. Since 34 the curve is non-linear by design.
- *"Vectors are always better."* — Better for simple, scalable icons. Worse for complex art and large surfaces, where path rendering costs real frame time.
- *"`android:configChanges` avoids the resource problem."* — It avoids *recreation*. Resources still change, so your cached values are stale and you must handle it yourself.
- *"Resource shrinking removes everything unused."* — Only what the tools can tell is unused. With `getIdentifier()` in the app (your code or a library's), they must also keep whatever *might* be looked up by name.

### 8 · ✅❌ Pros & cons

| Aspect | Compiled resource table | Cost |
|---|---|---|
| Lookup | Integer index into a mapped table; no parsing at runtime | IDs are build-local and unusable as durable keys |
| APK size | Shared string pool; AAB splits by density and language | `resources.arsc` stays large when libraries bring in dozens of languages; limit them with `localeFilters` |
| Selection | One declarative mechanism for locale, size, density, night mode, RTL | Fixed precedence produces "wrong folder won" bugs that reproduce on one device |
| Tooling | Resource shrinking, translation export, lint | Dynamic lookup makes the shrinker keep too much, or remove what you needed |
| Theming | `?attr/` resolves late, so day/night and dynamic colour need no duplication | Resolution requires a themed `Context`; the wrong one crashes at inflation |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `values-night`, `?attr/` for theming | Duplicate layouts per theme |
| `layout-sw600dp` for genuine layout differences | `layout-<lang>`, which outranks every size folder and has to be maintained for each language |
| `dp` for sizes, `sp` for text | `px` anywhere in app code |
| Vector drawables for icons and simple shapes | Vectors for photographs or full-screen art → WebP |
| A `@DrawableRes` mapping or enum | `Resources.getIdentifier()` |
| Compose `WindowSizeClass` / `BoxWithConstraints` for adaptive UI | Layout qualifiers in a Compose-only app — see [05 · Compose UI performance & adaptive](05-compose-ui-performance-and-adaptive.md) |

### 10 · 🔍 How to observe it
```bash
# The configuration that resources are being matched against right now:
adb shell am get-config

# Force configurations and watch which resource wins:
adb shell cmd uimode night yes
adb shell wm density 480
adb shell settings put system font_scale 2.0
```
**Build → Analyze APK → resources.arsc** shows every entry, its configurations and its size — the fastest way to find the 400 KB of unshrunk drawables. `aapt2 dump resources` prints the same table from the command line. Layout Inspector resolves `?attr/` values live against the running theme.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/resources/providing-resources>
- <https://developer.android.com/training/multiscreen/screendensities>
- <https://developer.android.com/about/versions/14/features#non-linear-font-scaling>
- <https://developer.android.com/develop/ui/views/theming/themes>
- <https://developer.android.com/build/shrink-code>

---

## Localisation & i18n

🟢 **Do this:** `<plurals>`, positional format args, `start`/`end`, and pseudolocales in CI. All four are cheap and all four are usually missing.

### 1 · In one line
Translating the words is the easy half. The rest is plurals, word order, numbers, dates and right-to-left languages, and you prepare for those before the first translation exists.

### 2 · The problem it solves
Your app says `"Deleted " + count + " items"`. The translator receives three pieces: "Deleted ", " items", and no idea what goes between them.

Then the languages differ in ways English does not prepare you for. Russian needs `1 файл`, `2 файла`, `5 файлов`, and again `21 файл`. Arabic has six plural forms and is written from right to left. Japanese has one form and no spaces. In German, one thousand two hundred and a half is `1.200,5`.

You cannot learn every language, and you do not have to. Android includes the rules, from a public collection called **CLDR**, and the code that applies them, a library called **ICU**. Your job is to hand over whole sentences with marked gaps, and never to build text by joining pieces.

("i18n" is short for "internationalisation": i, 18 letters, n. It means making the app *able* to be translated. Localisation is doing it for one language.)

### 3 · Example
One sentence, built wrongly and then properly. The three numbered bugs work perfectly in English, which is why they survive.

```kotlin
// ❌ Every line is a different localisation bug.
fun summaryBroken(res: Resources, name: String, count: Int, total: Double): String {
    val items = if (count == 1) "item" else "items"        // 1. binary plural
    val money = "$" + String.format("%.2f", total)         // 2. hard-coded currency + separators
    return "$name ordered $count $items for $money"        // 3. untranslatable concatenation
}

// ✅ Plural via CLDR, positional args, ICU currency, locale from the app config.
// strings.xml:
//   <plurals name="order_summary">
//     <item quantity="one">%1$s ordered %2$d item for %3$s</item>
//     <item quantity="other">%1$s ordered %2$d items for %3$s</item>
//   </plurals>
fun summary(context: Context, name: String, count: Int, total: BigDecimal): String {
    // ❗ Not Locale.getDefault(): under per-app languages this may be the SYSTEM
    //    locale on a background thread. Read it from the (UI) context's config.
    val locale = ConfigurationCompat.getLocales(context.resources.configuration)[0]
        ?: Locale.getDefault()

    val money = NumberFormat.getCurrencyInstance(locale).apply {
        currency = Currency.getInstance("EUR")
    }.format(total)

    return context.resources.getQuantityString(
        R.plurals.order_summary,
        count,              // selects the CLDR category
        name, count, money, // the %1$s, %2$d, %3$s arguments
    )
}

// Per-app language switch. For the versions before Android 13 to follow it, your
// Activities must extend AppCompatActivity. It persists by itself on API 33+, and below that only
// with the autoStoreLocales manifest entry shown further down.
fun setAppLanguage(tag: String) {
    AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags(tag))
}
```

### 4 · Why it was designed this way
Android delegates the linguistics to **CLDR/ICU** rather than inventing rules, because plural categories, date patterns and number formats are data that changes with real-world usage and must be shared across platforms. That is why the plural keys are `zero`/`one`/`two`/`few`/`many`/`other` — CLDR's category names, not counts.

Per-app language (API 33+) was added because the OS-wide locale was the only lever for two decades, and multilingual users genuinely want their banking app in one language and their news app in another. Making it a **platform** setting rather than an in-app one means the setting survives reinstall, is discoverable in system Settings, and is one implementation instead of a thousand.

### 5 · 🏗️ How it works internally
**Directories.** `values-fr`, `values-fr-rCA`, and BCP-47 form `values-b+sr+Latn`, `values-b+zh+Hant+TW` (API 24+, needed for scripts). Since API 24 the user has an ordered `LocaleList`, and resolution walks it in order with CLDR parent fallback (`fr-CA` → `fr` → default) before giving up on the unqualified `values/`.

**Per-app language (API 33+).**

```xml
<!-- res/xml/locales_config.xml -->
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="en" />
    <locale android:name="fr" />
    <locale android:name="ar" />
</locale-config>
<!-- <application android:localeConfig="@xml/locales_config" ...> -->
```
AGP can generate this from your `values-*` directories with `androidResources { generateLocaleConfig = true }`. It then also needs a file `res/resources.properties` containing `unqualifiedResLocale=en`, to say which language your plain `values/` folder is in. The platform API is `LocaleManager.setApplicationLocales(LocaleList)`; `AppCompatDelegate.setApplicationLocales(LocaleListCompat)` is the back-compatible entry point, for apps whose Activities extend `AppCompatActivity`. On API 33+ it delegates to `LocaleManager`, and the system remembers the choice. Below 33 AppCompat remembers it only if you ask, by adding this to the manifest; otherwise you must store it yourself:

```xml
<service
    android:name="androidx.appcompat.app.AppLocalesMetadataHolderService"
    android:enabled="false"
    android:exported="false">
    <meta-data android:name="autoStoreLocales" android:value="true" />
</service>
```

**`<plurals>` — why `if (n == 1)` is a bug.**
```xml
<plurals name="unread_messages">
    <item quantity="one">%1$d unread message</item>
    <item quantity="other">%1$d unread messages</item>
</plurals>
```
`resources.getQuantityString(R.plurals.unread_messages, count, count)` — `count` appears **twice**: once to select the CLDR category, once as the format argument. Which categories exist is a property of the *language*, so `values-ru/` supplies `one`/`few`/`many`/`other` and `values-ja/` supplies only `other`. English code branching on `n == 1` hard-codes a two-category world into a six-category problem, and no translator can repair it.

- **Positional arguments.** `"%1$s ordered %2$d items"` lets a translator write `"%2$d articles commandés par %1$s"`. Bare `%s`/`%d` are matched in the order they occur, so a translator who swaps them gives a number to `%s` and a name to `%d`, which throws `IllegalFormatConversionException`. The build helps here: two or more bare arguments in one string are rejected with "multiple substitutions specified in non-positional format". Use `%%` for a literal percent, and never concatenate translated fragments.
- **RTL.** `android:supportsRtl="true"` on `<application>` is the master switch; without it `start`/`end` silently behave as `left`/`right`. Then: `paddingStart`/`paddingEnd`, `layout_marginStart`/`End`, `textAlignment="viewStart"`, `drawableStart`, and `android:autoMirrored="true"` on directional drawables (a back arrow must flip; a checkmark must not). In Compose, `Modifier.padding(start =, end =)` is layout-direction aware while `Modifier.absolutePadding` is not, and `LocalLayoutDirection` exposes the current direction.
- **Pseudolocales.** `en-XA` renders `[Ĥéļļö Ŵöŕļð one two]` — accented, bracketed and roughly 30% longer, which exposes truncation and hard-coded strings in one pass. `ar-XB` renders a fake bidi locale that exposes every hard-coded `left`/`right`. Enable with `buildTypes { debug { isPseudoLocalesEnabled = true } }`, then pick the pseudolocale in Developer options.

**ICU formatting.** `android.icu.*` has been available since API 24 and is what the platform itself uses. Never hand-format:

| Need | Use |
|---|---|
| Currency | `NumberFormat.getCurrencyInstance(locale)` |
| Numbers, percent, compact | `NumberFormat` / `CompactDecimalFormat` |
| Dates and times | `java.time` + `DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM).withLocale(locale)` |
| Relative time ("3 days ago") | `android.icu.text.RelativeDateTimeFormatter` |
| Lists ("A, B and C") | `android.icu.text.ListFormatter` |
| Complex plural/select messages | `android.icu.text.MessageFormat` |

**`Locale.getDefault()` on background threads.** `Locale.getDefault()` returns a **process-wide** default. Under per-app languages, AppCompat updates it as part of activity creation on the main thread — so a background thread, a `Worker`, or a `ContentProvider.onCreate()` running *before* any activity can legitimately observe the system locale rather than the app's. The reliable sources are `LocaleManager.getApplicationLocales()` / `AppCompatDelegate.getApplicationLocales()`, or `context.resources.configuration.locales[0]` from a UI context. Note also that `Locale.getDefault(Locale.Category.FORMAT)` and `Category.DISPLAY` can differ.

### 6 · ⚠️ Caveats & gotchas
- `getQuantityString` needs the quantity **and** the format argument. Passing it once compiles, and the user reads the raw text `%1$d unread messages`.
- CLDR `one` is not "exactly 1": in French `0` is `one`; in Russian `21` is `one`. Never reason about the keys as numbers.
- `values-in` (Indonesian), `values-iw` (Hebrew) and `values-ji` (Yiddish) are older ISO codes that Android resource folders still use. `values-id`, `values-he` or `values-yi` builds without complaint but may never be chosen; Lint reports it as `LocaleFolder`.
- Without `android:supportsRtl="true"`, all your `start`/`end` attributes behave as `left`/`right` and RTL testing shows nothing wrong.
- `String.format()` without an explicit `Locale` uses the default locale — which produces Arabic-Indic digits in `ar` and commas as decimal separators in `de`. That breaks any string later parsed as a number or sent to a server.
- `translatable="false"` on protocol constants, brand names and format patterns saves translators from "translating" your API keys.
- Text expansion is real: German averages 20–35% longer than English, and `en-XA` deliberately overshoots to catch it.

### 7 · 🧠 Misconceptions
- *"Two plural forms is enough with a fallback."* — `other` alone is grammatically wrong in most languages; the fallback produces text a native speaker reads as broken.
- *"RTL is just mirroring the layout."* — Numbers, Latin-script brand names and phone numbers stay LTR inside RTL text; that is bidi, and it needs `BidiFormatter`, not mirroring.
- *"Per-app language is an in-app preference."* — Since API 33 it is a **platform** setting exposed in system Settings, keyed by `locales_config.xml`.
- *"`Locale.getDefault()` is the app's locale."* — It is the process default, which can lag or diverge from the app locale on background threads.
- *"Translators just need the strings."* — They need the plural categories, the argument positions and the context. `<plurals>` and `%1$s` are what make that possible.
- *"Pseudolocales are a novelty."* — `en-XA` and `ar-XB` find truncation and hard-coded strings in minutes, before any translation exists.

### 8 · ✅❌ Pros & cons

| Aspect | Resource-based i18n + ICU | Hand-rolled formatting |
|---|---|---|
| Correctness | CLDR rules for 100+ locales, updated with the platform | Correct for English, wrong nearly everywhere else |
| Translator workflow | XML export/import, positional args, plural categories | Fragments with no context and no reorder capability |
| APK size | AAB language splits ship only the user's locales | Everything ships to everyone |
| Runtime cost | One resource lookup + one ICU format | String concatenation and allocations per call |
| Failure mode | A missing translation falls back to default | Garbled text, wrong separators, or a format exception |
| Testing | Pseudolocales expose problems without translations | Requires real translations before anything is testable |

### 9 · 🎯 When to use / avoid

| Use | Use instead |
|---|---|
| `<plurals>` + `getQuantityString` | `if (n == 1)` |
| `%1$s` positional args | Bare `%s` or string concatenation |
| `NumberFormat` / `DateTimeFormatter` with an explicit locale | `String.format("%.2f")` and manual currency symbols |
| `start`/`end` + `supportsRtl` + `autoMirrored` | `left`/`right` |
| `AppCompatDelegate.setApplicationLocales` | A custom in-app locale store plus `Configuration` surgery |
| `en-XA` / `ar-XB` in the debug build | Waiting for translations to start testing |
| `BidiFormatter.getInstance().unicodeWrap(name)` around user content in RTL | Assuming mirroring is sufficient |

### 10 · 🔍 How to observe it
```bash
# Switch the whole device:
adb shell am start -a android.settings.LOCALE_SETTINGS

# Per-app locale state (API 33+):
adb shell cmd locale get-app-locales com.example.app
adb shell cmd locale set-app-locales com.example.app --locales fr-FR

# Which locales actually shipped in the APK:
# Build -> Analyze APK -> resources.arsc, group by configuration.
```
Enable `isPseudoLocalesEnabled` in the debug build type and select **Accented English (en-XA)** / **Bidi English (ar-XB)** in Developer options. Android Lint's `MissingTranslation`, `StringFormatMatches`, `RtlHardcoded` and `Untranslatable` checks catch most of this at build time — turn them into errors.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/resources/localization>
- <https://developer.android.com/guide/topics/resources/app-languages>
- <https://developer.android.com/about/versions/13/features/app-languages>
- <https://developer.android.com/guide/topics/resources/string-resource>
- <https://developer.android.com/guide/topics/resources/pseudolocales>

---

## Exercises

Try each one before opening the answers. The first four need only paper.

**1. Which door?** For each, name the component, or say that none is needed: (a) opening your app from a home-screen icon; (b) resizing 200 photos overnight, some time before morning; (c) playing an audiobook with the screen off; (d) letting a mail app attach a PDF you created; (e) rescheduling alarms after a restart; (f) moving from the product list to a product inside a Compose app.

**2. Predict the callbacks.** A ride app's map screen is open. List the lifecycle methods it receives when the user (a) presses Home, (b) returns, (c) rotates the phone, (d) presses Home and Android then kills the process, (e) returns after that.

**3. Find the bug.** A chat app posts one notification per conversation. Whichever notification the user taps, the most recent conversation opens.

```kotlin
val open = Intent(context, ChatActivity::class.java).putExtra("chatId", chat.id)
val pending = PendingIntent.getActivity(
    context, 0, open, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
)
```

**4. Which file wins?** The phone is set to French, dark mode, and is 411 dp wide in portrait. `@color/surface` is defined in `values/`, `values-night/`, `values-fr/` and `values-sw600dp/`. Which is used, and is that what the designer wanted?

**5. Two taps, one result.** `HomeActivity` reads `intent.getStringExtra("order_id")` in `onCreate`. Tapping a notification works when the app is closed. When the app is open on `Home`, the tap does nothing. The notification uses `CLEAR_TOP or SINGLE_TOP`. Explain it and fix it.

**6. Build it.** Make an app with two Activities, `MainActivity` and `ReceiveTextActivity`. The second must appear in the share sheet when the user shares *text* from a browser, and must show that text. Then check it with `adb`, without a browser.

<details>
<summary>Answers</summary>

**1.** (a) `Activity`. (b) None of your own; use `WorkManager` with a charging constraint. (c) A foreground `Service` of type `mediaPlayback`, in practice Media3's `MediaSessionService`. (d) A `ContentProvider`, and `FileProvider` already is one. (e) A manifest `BroadcastReceiver` for `BOOT_COMPLETED`. (f) None. It is navigation inside one Activity.

**2.** (a) `onPause`, `onStop`, then `onSaveInstanceState`. (b) `onRestart`, `onStart`, `onResume`; the same object, so no `onCreate`. (c) `onPause`, `onStop`, `onSaveInstanceState`, `onDestroy`, then on a *new* object `onCreate` with the saved `Bundle`, `onStart`, `onRestoreInstanceState`, `onResume`. (d) The same three as (a), and nothing for the kill. (e) A new process and a new object: `onCreate` with the saved `Bundle`, `onStart`, `onRestoreInstanceState`, `onResume`.

**3.** Extras are not part of a `PendingIntent`'s identity. With request code `0` every time, all notifications share one record, and `FLAG_UPDATE_CURRENT` overwrites its extras for all of them. Give each conversation its own identity: `open.setData("myapp://chat/${chat.id}".toUri())`, because `data`, unlike the extras, *is* part of it. A request code of `chat.id.hashCode()` usually works too, but two ids can have the same hash.

**4.** `values-fr/`. `values-sw600dp/` contradicts the 411 dp screen and is eliminated first. Language is then the highest-priority qualifier that any remaining folder uses, so everything without `fr` goes, including `values-night/`. French users get a light surface in dark mode. Colours have no business in `values-fr/`; remove that definition.

**5.** `SINGLE_TOP` reuses the existing `HomeActivity`, so `onCreate` does not run. The new intent goes to `onNewIntent()`. Move the reading into `handleIntent(intent)` and call it from both methods, with `setIntent(intent)` in `onNewIntent`. In `onCreate`, call it only when `savedInstanceState` is null, or every rotation opens the order again.

**6.** The manifest entry:

```xml
<activity android:name=".ReceiveTextActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="text/plain" />
    </intent-filter>
</activity>
```

```kotlin
class ReceiveTextActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val shared = intent.getStringExtra(Intent.EXTRA_TEXT)   // null if the sender left it out
        setContent { Text(shared ?: "Nothing was shared") }
    }
}
```

`adb shell am start -a android.intent.action.SEND -t text/plain --es android.intent.extra.TEXT hello com.example.shop` should open it and show "hello". (A package name at the end limits the search to your app.) If you see an error saying that the Activity could not be found, check `CATEGORY_DEFAULT` first.

</details>

---

## Precise definitions

This is a reference list, to come back to. The words are often used loosely, and the loose use causes bugs.

**App component.** One of exactly four kinds of class (`Activity`, `Service`, `BroadcastReceiver`, `ContentProvider`) that `system_server` can create in your process and call. It is addressed by a `ComponentName`: package plus class name, taken from the manifest at install. `Application`, `Fragment`, `ViewModel` and `Worker` are not components; nothing outside your app can address them.

**Task.** A stack of Activities that represents one job for the user and appears as one card in Recents. `system_server` owns it as a stack of `ActivityRecord`s, gives it a `taskId`, and groups by `taskAffinity`. A task is neither a process nor an app: when you open another app's contact picker, *its* screen sits in *your* task while running *its* code.

**Back stack.** The order of Activities inside one task, which Back walks through. `FragmentManager` and the Navigation library each keep a separate stack of their own, so three different things share this name.

**Process.** A Linux process copied from a template process called Zygote. It has one `ActivityThread`, one main `Looper` (the loop that runs work on the main thread), one `Application` object, one memory heap and one `ClassLoader`. One app can have several, and one process can hold Activities belonging to several tasks.

**Exported.** `android:exported="true"` means that other apps can reach the component. Each app has its own user id, or **UID**, and "another app" means "another UID". Exported does not mean unprotected, because `android:permission` can still restrict callers. And `exported="false"` does not cancel access to a URI that you explicitly granted.

**Enabled.** `android:enabled`, or `PackageManager.setComponentEnabledSetting()` at runtime, decides whether the component exists at all as far as the system is concerned. A setting made at runtime **persists** across reboots and app updates. Disable your launcher alias and the icon is gone until you enable it again.

**Intent filter.** A declaration of which requests a component understands, by action, category and data. The system evaluates it before your code runs. It advertises; it does not protect. `exported` and permissions protect.

**Resource qualifier.** A suffix on a `res/` folder, such as `-night` or `-sw600dp`, saying when that folder applies. Qualifiers have a **fixed order of precedence**, and must be written in that order in the folder name.

**Configuration.** The device's current settings: languages, density, layout direction, night mode, window size, font scale and more. The `Configuration` object is what qualifiers are matched against. `Resources.getSystem()` holds the *device* configuration, so per-app language and night-mode overrides are missing from it.

**Cold, warm and hot start.** Cold: no process, so Zygote forks one and `ActivityThread.main()` runs. Warm: the process is alive and the Activity must be created. Hot: both are alive and the Activity is only resumed. "Cold" is about the process, not about whether the user has opened the app before.

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
    Caller[Launcher / other app / OS event] --> I[Intent]
    I --> R[ComponentResolver in system_server]
    R --> C[Activity / Service / Receiver / Provider]
    C --> L[Framework lifecycle callbacks]
    Cfg[Configuration] --> Res[ResourcesImpl]
    Res --> Entry[Selected resource entry]
```

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `Intent` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) 🟡 | A request is reified as a first-class parcelable object, decoupling the caller from the handler. Not canonical: the object has no `execute()`, and the receiver is chosen by a broker rather than bound at construction. | Command = `Intent` · Invoker = `Context.startActivity`/`sendBroadcast` · Broker = `ActivityTaskManagerService` + `ComponentResolver` · Receiver = the resolved component. The invoker depends on the broker, never on the receiver. |
| `PendingIntent` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) + object-capability 🟡 | A deferred, re-triggerable operation carrying the *creator's* authority to a different process. The capability half is not GoF at all. | Token = `PendingIntent` · Real state = `PendingIntentRecord` owned by `system_server` · Invoker = SystemUI / `AlarmManagerService` / launcher · Receiver = target component. The invoker holds only the token; authority stays with the record. |
| `Activity` lifecycle | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) ✅ | The framework owns the invariant algorithm (`performLaunchActivity` → `attach` → `callActivityOnCreate` → resume) and calls overridable hooks in a fixed order. | Algorithm owner = `ActivityThread` + `Instrumentation` · Hooks = `onCreate`/`onStart`/`onResume`/… · Concrete class = your `Activity`. Dependency points from framework to your subclass, never back. |
| `ContextWrapper` / `ContextThemeWrapper` | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) ✅ | Same interface, wraps a delegate, forwards everything and overrides selected behaviour (theme, resources). | Component = `Context` · ConcreteComponent = `ContextImpl` · Decorator = `ContextWrapper` · ConcreteDecorators = `ContextThemeWrapper`, `Activity`, `Service`, `Application`. Every `Activity` **is** a decorated `ContextImpl`. |
| `ContentResolver` → `ContentProvider` | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) ✅ | A local object with the remote object's interface stands in for a subject in another process — the textbook remote proxy. | Proxy = `ContentResolver` + the `IContentProvider` Binder proxy · RealSubject = your `ContentProvider` · Boundary/permission check = `ContentProvider.Transport`. Callers depend only on the proxy. |
| `Bundle` saved state | [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) ✅ | An opaque externalised snapshot, produced and consumed only by the originator, held by a caretaker that never inspects it. | Originator = `Activity`/`View`/`SavedStateProvider` · Memento = `Bundle` · Caretaker = `ActivityRecord` in `system_server`. `rememberSaveable` is the Compose-level originator. |
| `Instrumentation` | [Factory Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#factory-method) 🟡 | `newActivity`/`newApplication` are overridable creation methods that let a subclass decide what gets instantiated. Approximate: the creator is concrete and the product type is fixed. | Creator = `Instrumentation` · Products = `Activity`, `Application` · Client = `ActivityThread` · Substitute creator = `AndroidJUnitRunner`. This is the seam the whole test stack hangs on. |
| Resource qualifier resolution | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) 🟡 | A family of interchangeable variants selected at runtime by external state. Approximate: the "strategies" are data rows, not objects with a common interface. | Context = `ResourcesImpl` · Strategy family = qualified resource entries in `resources.arsc` · Selector = `Configuration`. |
| `IntentFilter` matching | Specification 🟡 (not GoF) | A composable declarative predicate, evaluated by a separate engine over candidate objects. | Specification = `IntentFilter` (action ∧ categories ∧ data) · Candidate = `Intent` · Evaluator = `ComponentResolver`. |
| `androidx.startup` `Initializer` | **Not** a GoF pattern | It is a topologically ordered dependency graph, not Builder, Factory or Chain of Responsibility. | Node = `Initializer<T>` · Edges = `dependencies()` · Resolver = `AppInitializer` · Eager trigger = `InitializationProvider`. |
| `UriMatcher` | **Not** a GoF pattern | A path-segment trie used as a dispatch table. Calling it Strategy stretches the term past usefulness. | Trie = `UriMatcher` · Key = URI path segments · Value = your integer code. |
| Manifest merger | **Not** Chain of Responsibility | Chain of Responsibility stops at the first handler that accepts. The merger visits **every** document and resolves by declared priority, failing loudly on conflicts. | Documents = variant > main > libraries · Resolver = the merger's priority model · Overrides = `tools:` directives. |
| `Application` | **Not** the Singleton pattern | One instance exists *per process* because the framework creates exactly one — the class has a public constructor and no `getInstance()`. It enforces nothing. | Creator = `Instrumentation.newApplication` · Holder = `LoadedApk`. In a multi-process app there are several instances. |

Full pattern write-ups live in the sibling guide: [Creational](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) · [Structural](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) · [Behavioral](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

---

## 🎤 Senior-level questions

1. **Why does Android require manifest declarations instead of discovering components at runtime?**
   Because every interesting decision happens *before* your code can run. The launcher draws your icon before your process exists; Play filters devices before download; `ActivityTaskManagerService` must decide whether a cross-UID start is legal without executing anything you wrote. `PackageManagerService` parses the manifest at install into `system_server` state and indexes the intent filters, so resolution is an index lookup against data the app cannot alter post-install. Runtime scanning would require forking the process first (which is the thing being authorised) and would let a compromised app change its own contract. The cost is manifest complexity and merger surprises — which is why reviewing the merged manifest is a release gate, not a nicety.

2. **Why are `ContentProvider`s initialised before `Application.onCreate()`?**
   Because a provider is a cross-process entry point: another app can call `ContentResolver.query()` on your authority without ever starting your UI, and your process must be able to answer as soon as it is bound. `ActivityThread.handleBindApplication()` therefore calls `installContentProviders()` before `callApplicationOnCreate()`. Libraries then exploited that ordering as the only guaranteed zero-config init hook, which is how a dependency-list change becomes an unattributable cold-start regression. `androidx.startup` consolidates it into one provider plus an ordered `Initializer` graph — but eager initialisers still run on that same pre-`Application` path.

3. **Why is `PendingIntent` mutability a mandatory choice since API 31 rather than a sensible default?**
   A `PendingIntent` is a capability: whoever holds it can trigger an operation with *your* UID. If the wrapped intent has unset fields, the holder supplies them at send time via `Intent.fillIn()` — so an untrusted process co-authors an operation that runs as you, reaching your non-exported components and honouring your URI grants. That is a confused deputy. The platform could not silently flip the default to immutable without breaking inline-reply notifications, and leaving it implicit had produced a long tail of real vulnerabilities. Forcing an explicit `FLAG_IMMUTABLE`/`FLAG_MUTABLE` converts a silent default into a reviewable decision at every call site.

4. **Production: cold start regressed 180 ms after a dependency bump. No Activity or Application code changed. Diagnose it.**
   Start from the merged manifest, not the source: `Build → Analyze APK → AndroidManifest.xml`, and diff `<provider>` and `<meta-data>` entries against the previous release. A new auto-init `ContentProvider`, or a new eager `androidx.startup` initialiser, runs inside `bindApplication` **before** `Application.onCreate()` — so a Perfetto startup trace shows the extra time inside `bindApplication` with no slice in your own code. Confirm with `adb shell am start -W -S` and Macrobenchmark `StartupTimingMetric`. The fix is `tools:node="remove"` on the offending `<meta-data>` (or the provider) plus explicit lazy initialisation via `AppInitializer.initializeComponent()` at first use — after checking what the SDK needs instead. WorkManager, for example, starts itself on first use if your `Application` implements `Configuration.Provider`.

5. **Production: `TransactionTooLargeException` in `onStop()`, but the only recent change added an extra to a navigation intent. Explain.**
   Binder gives each process roughly a **1 MB** transaction buffer shared by *all* in-flight transactions. When the activity stops, `onSaveInstanceState` parcels view state, fragment state and fragment arguments into one transaction to `system_server`. An intent's extras are not saved there by themselves, but this app copies them: the navigation code puts the extra into fragment `arguments` (or a `SavedStateHandle`), and those are. That pushed the total over the limit, so the failure surfaces at the save, far from the line that added the payload — and only on devices where some other transaction happened to be in flight, which is why it looks random. Fix: pass an ID or a `content://` URI and reload from Room; audit `onSaveInstanceState`, fragment `arguments` and `ActivityResult` bundles; and log the size of the saved `Bundle` in debug builds, as [chapter 07](07-lifecycle-viewmodel-navigation.md#savedstatehandle--process-death) shows, to see it earlier. Tens of KB is the honest working ceiling.

6. **Production: an "Open in partner app" button disappeared for everyone after a release, and the partner app is definitely installed. What happened?**
   `targetSdk` reached 30, which enables package-visibility filtering, and the button is shown only when `resolveActivity()` or `getLaunchIntentForPackage()` returns something. Both now return null, with no `SecurityException` anywhere, because filtering returns emptiness rather than errors. Calling `startActivity()` without asking first would still work, since starting an Activity is not filtered. Prove it by running `adb shell cmd package query-activities` for the same action: the shell is unfiltered, so results there plus nothing in-app, for the same URI, type, flags and user, points to visibility. If the UI only needs to open the app, drop the check and catch `ActivityNotFoundException`. If it must know in advance, add a narrow `<queries>` element (`<package>` for a named partner, `<intent>` for a capability), not `QUERY_ALL_PACKAGES`, which is a Play policy-restricted permission. Lint's `QueryPermissionsNeeded` catches this before release.

7. **Production: the app opens correctly from `adb shell am start -d <url>` but a tap on the same link in Gmail opens the browser (or, before Android 12, a chooser). Where is the bug?**
   `am start` bypasses browser link handling, so it proves the intent filter matches and proves nothing about verification. Run `adb shell pm get-app-links --user cur com.example.app`: a numeric state such as `1026` instead of `verified` means Digital Asset Links verification failed. In order of likelihood: the `sha256_cert_fingerprints` in `/.well-known/assetlinks.json` is your local keystore rather than the **Play App Signing** certificate; the file is behind a redirect, a 403 or a WAF; the filter lacks `android:autoVerify` or `CATEGORY_BROWSABLE`; or the host differs (`www.` is a separate entry). Note the propagation delay — on Android 15+ the system re-verifies periodically and a fix can take up to seven days; on Android 14 and below re-verification only happens on install or update. `adb shell pm verify-app-links --re-verify` forces a check while testing.

8. **A `Fragment` leaks its entire view hierarchy after the user navigates away and comes back. Diagnose it precisely.**
   A fragment on the back stack keeps its **instance** while its **view** is destroyed. If observers were registered against `this` (the fragment `LifecycleOwner`) instead of `viewLifecycleOwner`, they are still active, still holding the destroyed view tree, and `onCreateView` on return registers a *second* set — so the leak grows per navigation and emissions duplicate. The second half is the binding: without `_binding = null` in `onDestroyView`, the fragment holds the old view root directly. LeakCanary reports the chain as `Fragment → Binding → View`. Fix: `viewLifecycleOwner.lifecycleScope` + `repeatOnLifecycle(STARTED)` for collection, `viewLifecycleOwner` for `LiveData`, and null the binding in `onDestroyView`.

9. **Why is `android:process` almost never the right answer to "this work keeps getting killed"?**
   A separate process is *more* killable, not less. `ActivityManagerService` assigns `oom_score_adj` from the most important component in each process, and a `:remote` process hosting only a background service ranks below your UI process while that is visible — so `lmkd` kills it first exactly when the user is using your app. It also does not exempt you from any per-app policy: background execution limits, Doze and standby buckets apply to the app, not the process. Meanwhile you pay a second full `Application.onCreate()`, the providers assigned to that process, a second DI graph, and IPC for anything previously shared by a field. The legitimate reasons are isolation-shaped: crash containment for native code, a reclaimable memory peak, or `isolatedProcess` for untrusted content. For reliability, use `WorkManager`.

10. **A `layout-sw720dp-land/` file is ignored on a French tablet in landscape. Why, and what is the fix?**
    Resource selection applies a **fixed precedence table**, not "most specific wins". Language ranks above smallest-width and orientation, so as soon as any surviving candidate carries a language qualifier — `layout-fr/` — every candidate without one is eliminated, including the tablet layout. Diagnose by listing all candidate directories for that resource and walking the precedence list top-down. The mechanical fix is `layout-fr-sw720dp-land/`, but the design fix is to stop having language-qualified layouts: put translated text in `values-fr/strings.xml` and keep one layout per size class. Folder names must list qualifiers in the same precedence order; current build tools reject the folder otherwise.

11. **Why does the platform expose `<plurals>` with CLDR category names instead of letting apps branch on the count?**
    Because plural category is a property of the *language*, not of the number, and there is no branch an app author can write that is correct in a language they do not speak. Russian selects `one`/`few`/`many` from the last one and two digits; Arabic uses all six categories including `zero` and `two`; Japanese has only `other`; French treats `0` as `one`. Android delegates to CLDR/ICU so the rules are shared data updated with the platform rather than app logic. Practically: `getQuantityString(id, count, count)` passes `count` twice — once to pick the category, once as the format argument — and each `values-<lang>/` file supplies exactly the categories its language needs.

12. **Why does `targetSdk` gate behaviour instead of the device's API level?**
    So that most of an APK's behaviour stays as it was in the version it was tested against. If everything followed the device, every OS update would break unmaintained apps, and users would blame the OS. Gating on `targetSdk` means an app from 2018 keeps most of its 2018 behaviour on Android 17 (each release also changes a few things for all apps), while a new app opts into current behaviour in one deliberate step. The cost is a compatibility matrix inside the framework and a `targetSdk` bump that opts you into *every* behaviour change at once — at 36 that includes mandatory edge-to-edge, predictive back by default (`onBackPressed()` is no longer called unless you use the temporary opt-out), and orientation/resize locks being ignored on `sw≥600dp` displays. It is a UI project, not a version bump. Play now requires API 36+ for new apps and updates.

13. **A context-registered `BroadcastReceiver` started throwing `SecurityException` on `registerReceiver` after a `targetSdk` bump to 34. What changed, and what is the correct fix?**
    Before API 34, a context-registered receiver was implicitly exported, so any app could send it a forged broadcast. At `targetSdk` 34 the platform requires an explicit `RECEIVER_EXPORTED` or `RECEIVER_NOT_EXPORTED` flag for receivers listening to non-system broadcasts, and throws otherwise. The correct fix is `ContextCompat.registerReceiver(context, receiver, filter, ContextCompat.RECEIVER_NOT_EXPORTED)` — `NOT_EXPORTED` unless another app genuinely must deliver to you, in which case the broadcast should also be guarded by a signature permission. Adding `RECEIVER_EXPORTED` to make the exception disappear reinstates exactly the vulnerability the change was introduced to close.

---

## ✅ Best practices checklist

- 🔴 Declare `android:exported` explicitly on every component; default to `false` and add a permission when it must be `true`.
- 🔴 Create every `PendingIntent` with `FLAG_IMMUTABLE`, an explicit component, and an identity unique per target (a `data` URI or a truly unique request code).
- 🔴 Never start an `Intent` you received from another app without validating its component; never dereference a caller-supplied file path.
- 🔴 Pass IDs and `content://` URIs through intents and bundles — never bitmaps, lists, or serialised documents.
- 🔴 Share files with `FileProvider` (`exported="false"` + `grantUriPermissions="true"`) and `FLAG_GRANT_READ_URI_PERMISSION`, never `file://`.
- 🔴 Call `startForeground(id, notification, type)` as the first statement of `onStartCommand`, with a declared `foregroundServiceType` and its matching `FOREGROUND_SERVICE_*` permission.
- 🔴 Register runtime receivers with `ContextCompat.registerReceiver` and an explicit `RECEIVER_NOT_EXPORTED`/`RECEIVER_EXPORTED` flag.
- 🔴 Observe with `viewLifecycleOwner` in fragments and clear the binding in `onDestroyView`.
- 🔴 Set `android:allowBackup="false"` or scope it precisely with `dataExtractionRules`; the default is `true`.
- 🔴 Provide an unqualified default for every resource, and write qualifiers in platform precedence order.
- 🔴 Never persist an `R` integer; persist a semantic key and map it in code.
- 🔴 Use `<plurals>` + `getQuantityString`, positional format args (`%1$s`), and an explicit `Locale` in every formatter.
- 🔴 Use `start`/`end` with `android:supportsRtl="true"` and `android:autoMirrored` on directional drawables.
- 🔴 Review the merged manifest and `manifest-merger-<variant>-report.txt` for every release variant.
- 🟠 Keep `Application.onCreate()` to a `getProcessName()` guard plus crash reporting in *every* process; defer everything else past the first frame.
- 🟠 Prefer intent flags at the call site (`CLEAR_TOP or SINGLE_TOP`) over a manifest `launchMode`, which applies to every start forever.
- 🟠 Factor deep-link routing into a `handleIntent()` called from both `onCreate` and `onNewIntent`, and call `setIntent()` in `onNewIntent`.
- 🟠 Ship verified HTTPS App Links with the **Play App Signing** fingerprint; keep custom schemes off anything a third party can trigger.
- 🟠 Declare a narrow `<queries>` block; treat `QUERY_ALL_PACKAGES` as requiring a Play policy justification.
- 🟠 Return `START_NOT_STICKY` unless redelivery is genuinely required, and stop with `stopSelf(startId)`; in `onTimeout()`, use `stopSelf()`.
- 🟠 Keep `onReceive` under ~10 ms; hand off to `WorkManager`, or `goAsync()` and always `finish()` the `PendingResult`.
- 🟠 Add `android:process` only for crash containment, a reclaimable memory peak, or `isolatedProcess` — never for background reliability.
- 🟠 Mark optional hardware `<uses-feature android:required="false">` so Play does not delist device classes.
- 🟠 Enable `isPseudoLocalesEnabled` in debug and test `en-XA` / `ar-XB` before translations exist.
- 🟠 Turn Lint's `QueryPermissionsNeeded`, `MissingTranslation`, `StringFormatMatches` and `RtlHardcoded` into build errors.

---

You can now say what Android does between a tap and a first frame, choose the right component for a job, connect screens and apps with intents safely, and read a merged manifest. Chapter 07 takes up the question this one left open: how a screen keeps its place when its Activity, or its whole process, disappears.

**Previous:** [← 05 · Compose UI, Performance & Adaptive Design](05-compose-ui-performance-and-adaptive.md) · **Index:** [README](README.md) · **Next:** [07 · Lifecycle, ViewModel, Navigation & Process Death →](07-lifecycle-viewmodel-navigation.md)
