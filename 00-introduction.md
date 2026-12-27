# 00 · Introduction — What "Advanced Android" Actually Means

> An Android app lives in a place it does not control. The system can stop it at any moment, there is one thread for everything the user sees, and memory and battery are shared with every other app. Most of Android's strange-looking rules follow from those facts.

This guide has 32 chapters and is far too long to read straight through before doing anything. This chapter gives you the picture that the others fill in, the few words they all use, and one route through them.

**In this chapter:** [One tap, step by step](#beginner-quick-start--plain-english-jargon-translator) · [The mental model](#the-one-mental-model-that-explains-android) · [Five forces](#the-five-forces-that-shaped-every-android-api) · [The same tap in more detail](#how-a-single-user-tap-flows-through-the-stack) · [Your route](#reading-paths) · [How a topic is laid out](#how-each-topic-is-structured) · [Symbols](#honesty-tags) · [Versions](#version-baseline-for-this-guide) · [Checking claims](#how-to-verify-anything-in-this-guide) · [Check yourself](#check-yourself)

You need a computer that can run Android Studio and, if possible, a phone. You do not need to know Kotlin yet: [chapter 01](01-kotlin-language-deep-dive.md) starts from its first line. If this chapter shows a piece of code you cannot read, read the sentence beside it and move on.

---

## Beginner Quick-Start & Plain-English Jargon Translator

You tap the icon of a food-ordering app. Here is what happens, with each word introduced where it is needed.

**The app gets a process.** Android is an operating system built on Linux. Every running program has its own **process**: a private area of memory that other programs cannot read. Your app's code, its images and its data live there. If the process is stopped, everything in that memory is gone.

**A thread starts working.** A **thread** is a worker that executes code, one instruction after another. An app begins with one, called the **main thread** or UI thread. Only the main thread may change what is on the screen, and it also handles every touch. (Other threads help with the final drawing.) If it is busy with something slow, the screen cannot react.

**The code runs.** Your Kotlin was turned into Android's own instruction format, called **dex**, while the app was built. For the build you try out yourself, a tool named **D8** does that quickly. For the one you publish, **R8** does it, and also removes unused code and shortens names. On the phone, the **Android Runtime (ART)** executes dex. It translates busy parts into fast machine code while the app runs, which is called **JIT** (just-in-time) compilation. A **Baseline Profile** is a list, shipped with your app, of code to translate in advance so that the first launch is quicker.

**The screen draws.** A display shows a new picture, a **frame**, 60 times a second on many phones and 120 on others. The display's tick is called **VSYNC**. At 60 per second your app has 1000 ÷ 60 ≈ 16.7 milliseconds to prepare each frame, and at 120 it has 8.3. When a frame is late, the old one stays up a little longer and the user sees a stutter, called **jank**.

**You tap "Order".** If the main thread is stuck and does not handle the touch in time, normally 5 seconds, Android treats the app as not responding. It usually shows a dialog with the choice to close it. That is an **ANR** (Application Not Responding).

**The app asks the system for something,** such as your location. The location service lives in another process, so your app cannot simply call it. Android carries the request across with a mechanism called **Binder**. Talking between processes is **inter-process communication (IPC)**. The space for these messages is about 1 MB for the whole process, so you may send a small note but not a photo.

**You switch to a phone call.** The app is now in the background. If memory runs short, Android stops its process without asking. This is **process death**. When you come back, Android starts a new process and shows the screen you left. A small package called a **Bundle**, which the system kept for you, is all that remains of the old one. If the app put the half-finished order only in memory, the order is gone.

That last step surprises most newcomers. You can see it for yourself:

<details>
<summary>Try it: lose some state on purpose (needs Android Studio and a phone or emulator)</summary>

1. Create a new project from the *Empty Activity* template. In `MainActivity.kt`, add this function at the end of the file, outside the class:

   ```kotlin
   @Composable
   fun Counter() {
       var count by remember { mutableIntStateOf(0) }
       Button(onClick = { count++ }) { Text("Tapped $count times") }
   }
   ```

   `remember` keeps the number while the screen is running. Then, inside `setContent { … }`, replace the call to `Greeting(…)` with `Counter()`. Where a name is red, press Alt+Enter to import it: `Button` and `Text` from `material3`, the rest from `androidx.compose.runtime`. If `by` stays red, add `import androidx.compose.runtime.getValue` and `…setValue`.
2. Run it (not in the debugger) and tap five times. The button says "Tapped 5 times".
3. Press Home, so that the app is in the background.
4. In a terminal, run `adb shell am kill your.package.name`, using the `applicationId` from `app/build.gradle.kts`. `adb` is the tool that sends commands to a connected phone. This one asks Android to do what it does when memory is short. It stops only background apps, so if nothing changes, wait a few seconds after pressing Home and repeat it.
5. Open the app from the Recents screen. It says "Tapped 0 times".
6. Change `remember` to `rememberSaveable`, which also puts the number into the Bundle, and repeat. This time it says 5.

Rotating the phone in step 3 has the same effect on the first version, for a related reason that chapter 07 explains. Swiping the app away from Recents is different: that means "I am finished", and nothing is restored.

</details>

---

## The one mental model that explains Android

Three facts from that story explain a large part of the platform.

1. **Your process is borrowed.** The system may stop it whenever the user is elsewhere, and no "the app is closing" call is guaranteed to arrive first. Anything that must not be lost has to be saved outside your memory while the user is still there.
2. **One thread serves the screen.** Everything you do on it is taken out of the 8 to 16 milliseconds available for a frame. Slow work has to happen elsewhere and hand its result back.
3. **Other apps and system services are on the far side of a wall.** Crossing it takes time, has a size limit, and is subject to permission.

```mermaid
flowchart TD
    subgraph OS["Android: owns the phone"]
        KILL["Memory manager<br/>stops background processes"]
        TICK["Display tick (VSYNC)<br/>every 8 to 16 ms"]
        SVC["System services<br/>location, notifications, …"]
    end
    subgraph App["Your process: borrowed"]
        UI["Screen<br/>drawn by the main thread"]
        VM["ViewModel<br/>holds the screen's data"]
        DATA["Repository<br/>database, files, network"]
    end
    TICK -->|"next frame, please"| UI
    UI <-->|"events and state"| VM
    VM <-->|"load and save"| DATA
    DATA <-->|"Binder, about 1 MB in total"| SVC
    KILL -.->|"everything in memory is lost"| App
```

A **ViewModel** is an object that keeps a screen's data when the screen itself is rebuilt, for example after the phone is rotated. It lives in your process, so it is lost when the process is. A **repository** is ordinary code of yours that decides where data comes from. Chapters 07 and 09 cover them.

Here are the names of some tools you will meet, grouped by the fact that makes them necessary:

| Fact | What exists because of it | Chapter |
|---|---|---|
| The process can die | `rememberSaveable` and `SavedStateHandle` for small bits of screen state; a database (Room) or DataStore for real data; WorkManager for jobs that must finish later | 07, 11, 13 |
| One thread for the screen | Coroutines, which let the main thread go on while slow work is done elsewhere; `RecyclerView` and lazy lists, which build only the rows you can see | 03, 05, 08 |
| Processes are walled off | Intents, permissions, `ContentProvider`, and the `TransactionTooLargeException` you get for sending too much | 06, 18, 19 |
| The battery is shared | Doze and background limits, which delay work while the phone is idle | 13 |
| The data belongs to the user | Runtime permissions, and storage where you can reach only your own files | 11, 18 |

So your screen is a temporary drawing of data that lives somewhere safer. If you design it that way, rotation, process death and slow networks become ordinary cases instead of bugs.

---

## The five forces that shaped every Android API

When you wonder why something works the way it does, the answer is usually one of five pressures on the people who built it. Learning them saves a lot of memorising.

### 1. Memory pressure → *reuse, don't allocate*
Many apps share a few gigabytes of memory. Phones do not normally swap to disk as a laptop does; they compress some memory (**zram**) and, when that is not enough, stop processes. Each app also has a **limit on its heap**, the area where its objects live, often 128 to 512 MB (`ActivityManager.getMemoryClass()` tells you), and going over it crashes the app with an `OutOfMemoryError`. Creating many short-lived objects has a cost too: the **garbage collector** has to find and free them while your app is trying to draw.

**This explains** why `RecyclerView` reuses the rows that scroll off the top for the ones that appear at the bottom, why image libraries reuse bitmap memory, and why Android's message queue keeps a pool of old messages (`Message.obtain()`) instead of making new ones.

### 2. The frame deadline → *never block the main thread*
The next frame is due whether you are ready or not. A network call takes hundreds of milliseconds, the time of a dozen or more frames.

**This explains** why Android throws `NetworkOnMainThreadException` if you try, why coroutines are everywhere in modern code, and why Jetpack Compose, the current toolkit for building screens, does its work in separate phases so that it can skip some of them.

### 3. Process lifecycle → *state must be reconstructible*
Stopping background apps is how the phone stays quick. The price is that every screen must be able to start again from saved data.

**This explains** why there are two places for a screen's state, `ViewModel` (survives rotation) and `SavedStateHandle` (survives process death as well). It also explains why a global variable is not storage, and why WorkManager writes its list of jobs to a database.

### 4. Security sandbox → *every app is a hostile stranger*
Android gives each app its own Linux user id, so the kernel, the core of the operating system, keeps them apart just as it keeps two people's files apart on a shared computer. A second set of rules, **SELinux**, limits even privileged programs. Anything that crosses between apps has to be offered on purpose.

**This explains** permissions, why you share a file through a `FileProvider` and not by its path, why every component that others can start must declare `exported`, and why your app cannot simply list the other apps installed.

### 5. Fragmentation & compatibility → *the platform can't break apps*
Billions of phones run many Android versions, and most will never get the latest. Google does two things about it. It ships new features in libraries that travel inside your app, called **AndroidX** or **Jetpack**, so they work on old phones as well. And it ties changes in behaviour to a number in your build file, **`targetSdk`**, which says "I have tested against this version". Until you raise it, most new rules do not apply to you.

**This explains** why Compose is a library and not part of the phone, why class names end in `Compat`, and why raising `targetSdk` is a task to plan and test.

> **Using this in an interview.** When asked why something works as it does, name the pressure first. "Because the process can be stopped, a ViewModel is not enough, so `SavedStateHandle` puts a small copy where the system keeps it."

---

## How a single user tap flows through the stack

Now follow one order through the whole app. The user taps **Place order**, rotates the phone while it is being sent, and then switches to another app. Each step names the chapter that explains it. You are not expected to know the terms yet; notice where the work happens and what would be lost.

1. **The touch arrives.** The system sends it to your process, and the main thread finds which button is under the finger and runs its click code. ([04](04-compose-internals-and-state.md), [19](19-platform-internals.md))
2. **The screen changes at once.** The click code tells the ViewModel. It marks the order as "sending", which disables the button, and stores the draft's id in `SavedStateHandle` so that a restored screen knows which order this was. ([07](07-lifecycle-viewmodel-navigation.md), [09](09-architecture-and-modularization.md))
3. **The slow part does not hold the main thread.** The ViewModel starts a coroutine. It pauses while the request travels to the server, so the main thread is free to draw; the network library does the waiting on other threads. The answer is then saved in the database. ([03](03-coroutines-and-flow.md), [11](11-data-and-persistence.md), [12](12-networking-serialization-images.md))
4. **The user rotates the phone.** Android destroys the screen object and builds a new one to fit the new shape. The ViewModel is kept and given to the new screen, so the request carries on undisturbed. ([06](06-app-components-manifest-resources.md), [07](07-lifecycle-viewmodel-navigation.md))
5. **The answer appears.** The database reports that a row changed, the ViewModel produces a new state, and in the next frame Compose redraws the parts that depend on it. ([04](04-compose-internals-and-state.md), [11](11-data-and-persistence.md))
6. **The user leaves.** When the screen is no longer visible, Android asks for its saved state and keeps the Bundle outside your process. ([07](07-lifecycle-viewmodel-navigation.md))
7. **Later, Android stops the process.** No code of yours runs at that moment. When the user returns, a new process starts, the screen gets its Bundle back, reads the draft's id and loads the order from the database. ([13](13-concurrency-and-background-work.md), [14](14-performance-and-memory.md), [19](19-platform-internals.md))

One case is still open. What if the process is stopped during step 3, before the answer arrives? Nobody knows whether the server took the order. Saving the order locally before sending it, and giving it an id so that the server can recognise a repeat, is how professional apps handle this. Chapters 11 and 13 return to it.

<details>
<summary>The same trace with the real names, for your second visit</summary>

1. `InputDispatcher`, a thread in the system process `system_server`, writes the touch to a socket. The main thread's `Looper` reads it, `Choreographer` delivers it at the start of the next frame's work, and Compose searches its tree of `LayoutNode`s for the button.
2. The ViewModel calls `_uiState.update { it.copy(isSubmitting = true) }` on a `MutableStateFlow` and sets `SavedStateHandle["draftOrderId"]`.
3. A coroutine in `viewModelScope` suspends in `api.submitOrder()`. The compiler turned that function into a state machine, and a field called `label` records where to continue. OkHttp passes the request through its interceptors. Room then writes the row in a transaction.
4. `ActivityThread` destroys the old Activity. The `ViewModelStore` survives because it is handed over inside the `NonConfigurationInstances` object, so `viewModelScope` is not cancelled.
5. Room's `InvalidationTracker` sees that the table changed, the query runs again, and the `StateFlow` emits. Compose marks each `RecomposeScope` that read the state as invalid, and the `Recomposer` runs those again on the next frame.
6. After `onStop()`, the framework calls `onSaveInstanceState()` and sends the Bundle to `system_server` over Binder.
7. The low-memory killer daemon, `lmkd`, picks a process by its importance score, `oom_adj`, and sends it `SIGKILL`, which a program cannot catch. The next launch is a cold start, forked from a prepared process called Zygote.

</details>

---

## Reading paths

**Read the chapters in the order below.** It follows the chapter numbers except in a few places, where a later chapter teaches something an earlier one uses. Each stage ends with something you can do. If your work needs a specialist topic sooner, finish stage 2 and then jump to it.

| Stage | Read | Afterwards you can |
|---|---|---|
| **1. The language** | 00 → 01 (Part 1) → 02 (Parts 1 and 2) → 03 | Read ordinary app code, model data, and run slow work without freezing the screen |
| **2. A screen that survives** | 06 → 07 → 04 → 05 | Build a screen that keeps its state through rotation and process death |
| **3. An app with data** | 09 → 10 → 11 → 12 → 13 | Structure an app, store data, call a server and schedule background work |
| **4. Ready to ship** | 16 → 17 → 18 → 23 → 27 | Build a release, test it, protect it, sign users in and automate publishing |
| **5. Healthy in production** | 14 → 15 → 19, then 01 (Parts 2 to 4) and 02 (Part 3) | Find the cause of slowness, leaks, crashes and ANRs, down to what the system is doing |
| **6. When you need it** | 08 older View screens · 20 Firebase and Play services · 21 choosing libraries · 22 other devices and multiplatform · 24 publishing a library · 28 media · 29 native code · 30 graphics, camera, Bluetooth | Work in that area |
| **7. Judgement** | 25 → 31 → 26 | Lead a design, review others' work, find out with an A/B test whether a change worked, and explain your choices in an interview |

Chapters 06 and 07 come before 04 because they explain what an Activity is and how long a screen lives, and Compose screens run inside that. If your app still uses XML layouts, read chapter 08 straight after stage 2.

The **Next** link at the end of a chapter follows the chapter numbers. On your first pass, follow this table instead.

**In each chapter,** read the opening and then, topic by topic, the short summary, the problem, the example and the caveats. Leave the internals for a second visit. Every chapter covers its subject to a depth you will not need on the first day.

If you already have a specific goal, such as a slow app or an interview next month, the [README](README.md) lists shorter paths under *Reading paths*.

---

## How each topic is structured

A chapter opens with a gentle introduction and then takes its topics one at a time. Each topic answers the same questions, so you can always find the part you want by its heading:

| Heading | What it answers |
|---|---|
| **In one line** | What is it? |
| **The problem it solves** | What was painful without it? |
| **Example** | What does it look like in real code? |
| **Why it was designed this way** | What was given up to get this? |
| 🏗️ **How it works internally** | What happens underneath? Skip this on a first reading |
| ⚠️ **Caveats & gotchas** | What goes wrong in real apps? |
| 🧠 **Misconceptions** | What do people commonly believe that is not so? |
| ✅❌ **Pros & cons** | What does it cost? |
| 🎯 **When to use / avoid** | Should I use it here? |
| 🔍 **How to observe it** | How can I see it for myself? |
| 📚 **References** | Where is the original documentation? |

The order varies. In chapters 01, 02 and most of 04 and 05 the example comes before the design and the internals, as listed here. In other chapters it may come after them. The headings are numbered within each topic, so go by the name and not by the number. Small topics leave some headings out.

Near its end a chapter also has design patterns, senior-level questions with answers and a checklist, and in some chapters exercises and definitions as well. The patterns link to a companion guide, [Design Patterns for Android Developers](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md). Leave the senior questions until your second visit.

---

## Honesty tags

Coloured marks show how far to trust or copy something.

About a statement or an example:

- ✅ **Canonical**: accurate as it stands.
- 🟡 **Approximate**: the idea is right and details differ. Say "roughly" when you repeat it.
- 🔵 **Historical**: used to be the normal way. You will meet it in older code.
- 🔴 **Deprecated or harmful**: shown so that you can recognise and remove it.
- 🧪 **Experimental**: may change in the next release, so do not build a product on it.

About what to do:

- 🟢 **Do this**: the usual recommendation today.
- 🟠 **Depends**: a real trade-off, with both sides explained.
- 🔺 **Rarely correct**: there is a narrow case for it, and yours is probably not it.

---

## Version baseline for this guide

These were the current versions when this page was checked in **December 2026**. Individual chapters may have been checked against slightly older ones and say so.

| Thing | Version | What it is |
|---|---|---|
| Android | **17, API level 37** | Each Android release has a public number and an **API level**, which code uses. The previous one is 16, API 36 |
| Google Play's `targetSdk` rule | **API 36 or higher** for new apps and updates on phones, since 31 August 2026 | Play accepted extension requests until 1 November 2026. TV, Wear OS, car and XR apps have lower minimums |
| Android Gradle Plugin (AGP) | **9.5.3**, needs Gradle 9.6 or newer | **Gradle** builds your app; AGP teaches it about Android |
| Kotlin | **2.5.0**, released 2 December 2026 | The language and its compiler, called K2 since 2.0 |
| Compose | Use the **Compose BOM** | A **BOM** (bill of materials) is one version number that selects matching versions of many libraries. The Compose *compiler* comes with Kotlin |
| Navigation | **Navigation 3** | Moves between Compose screens. Navigation 2 is still common in existing apps |
| Code generation | **KSP2** | Lets libraries write code during the build. Its predecessor, KAPT, is in maintenance |

Do not copy version numbers into every build file. Keep them in one file, a **version catalog** (`libs.versions.toml`); [chapter 16](16-gradle-build-r8-delivery.md) shows how. A new Kotlin release may need newer versions of AGP, KSP and other plugins, so upgrade them together and run your tests.

### Platform changes you must know right now

| Change | When it applies | What you notice | What to do |
|---|---|---|---|
| **Edge-to-edge** | `targetSdk` 36 on Android 16+, with no opt-out | Your content is drawn behind the status and navigation bars | Add padding from `WindowInsets` ([05](05-compose-ui-performance-and-adaptive.md)) |
| **Predictive back** | `targetSdk` 36 on Android 16+ | `onBackPressed()` is no longer called, and the old `KEYCODE_BACK` key event is not sent | Use `BackHandler` or `OnBackPressedDispatcher` (`OnBackInvokedCallback` without AndroidX). The manifest has a temporary opt-out ([07](07-lifecycle-viewmodel-navigation.md)) |
| **16 KB memory pages** | Apps targeting API 35+ that contain native code (`.so` files). From 1 February 2027, Play will not release updates that lack support | Old native libraries fail to load on phones that use 16 KB pages | Update or rebuild them, including those inside SDKs ([29](29-ndk-jni-native-and-16kb-pages.md)) |
| **Orientation locks ignored** | `targetSdk` 36 on Android 16+, on displays whose *shorter* side is at least 600 dp. Target 36 has a temporary opt-out; target 37 does not | `screenOrientation="portrait"` has no effect on tablets and unfolded phones | Design for any size ([05](05-compose-ui-performance-and-adaptive.md)) |
| **Local network permission** | `targetSdk` 37 on Android 17 | Finding or connecting to devices on the home network fails without `ACCESS_LOCAL_NETWORK` | Request it, or use a system device picker |
| **`static final` fields cannot be changed** | `targetSdk` 37 on Android 17 | Old libraries that change constants fail: through reflection with an `IllegalAccessException`, from native code with a crash | Update or replace them |

Sources: [Play target API level](https://developer.android.com/google/play/requirements/target-sdk) · [16 KB pages](https://developer.android.com/guide/practices/page-sizes) · [Android 16 changes](https://developer.android.com/about/versions/16/behavior-changes-16) · [Android 17 changes](https://developer.android.com/about/versions/17/behavior-changes-17) · [AGP releases](https://developer.android.com/build/releases/gradle-plugin) · [Kotlin 2.5](https://kotlinlang.org/docs/whatsnew25.html)

---

## How to verify anything in this guide

You can check most claims here yourself, and that is a better habit than trusting any guide. You do not need these tools now. Come back when a chapter makes you ask one of the questions.

| Question | Tool |
|---|---|
| What is my app doing in each frame? | **Perfetto**, a recording of what every thread did and when |
| Why does this part of the screen redraw? | **Layout Inspector** in Android Studio, which counts **recompositions**, the times Compose ran a UI function again |
| What keeps this object in memory? | **LeakCanary**, or a heap dump in Android Studio's profiler: a snapshot of every object |
| What did the compiler write for my Kotlin? | *Tools ▸ Kotlin ▸ Show Kotlin Bytecode ▸ Decompile* |
| What is inside my app file? | **APK Analyzer**: *Build ▸ Analyze APK* |
| Which rules tell R8 what to keep? | `./gradlew :app:analyzeReleaseR8Config` (AGP 9.3+) |
| Do my native libraries support 16 KB pages? | APK Analyzer's alignment column, or `llvm-objdump -p libfoo.so`, where each `LOAD` line should say `align 2**14` or more (2¹⁴ = 16,384 bytes) |
| Which library brought in that other library? | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` |
| Is start-up really fast? | **Macrobenchmark** with `StartupTimingMetric`, which launches your app repeatedly and measures it |

**Measure the release build, on a slow phone.** Debug builds skip R8 and run less optimised code, so their timings can mislead you in either direction.

---

## Check yourself

**1.** A form has a name, an address and a photo the user picked. The user switches to another app for an hour and comes back. What can have happened, and where should each piece have been kept?

<details>
<summary>Answer</summary>

The process may have been stopped, so anything held only in a variable or a ViewModel is gone. The name and address are short text and fit in saved state (`rememberSaveable` or `SavedStateHandle`), or in a draft row in the database if they should survive for days. The photo must not go into the Bundle: a picture is easily several megabytes and the limit is about 1 MB for all of the process's messages. Copy the photo to a file of your own and save its path, or keep the picker's address for it (a `Uri`) together with a permission that lasts.

</details>

**2.** On a 90 Hz screen, reading a file takes 40 ms on the main thread. How many frames are affected?

<details>
<summary>Answer</summary>

A frame lasts 1000 ÷ 90 ≈ 11.1 ms, and 40 ÷ 11.1 ≈ 3.6. So the main thread is unavailable for three to four frame periods, and the user sees a small freeze. Moving the read off the main thread solves it even if the read itself gets no faster.

</details>

**3.** Someone suggests keeping the shopping cart in a global `object`, "because it lives as long as the app". What do you reply, and which of the five forces is behind it?

<details>
<summary>Answer</summary>

It lives as long as the *process*, which can end while the user still thinks the app is open. The cart would be empty when they return. This is force 3, the process lifecycle. The cart belongs in a database, or on the server, and an object in memory can be a quick copy of it.

</details>

---

## A note on "best practices"

Android's recommended tools change. For background work it was `AsyncTask`, then Loaders, RxJava, and now coroutines and Flow. For screens it was XML layouts and now Compose. Each was good advice in its time.

The five forces change far more slowly. If you can say which pressure a tool answers, you can judge its replacement, and you will know what still matters after the next change.

Version numbers and recommendations in this guide will go out of date first. When they disagree with [developer.android.com](https://developer.android.com) or the [AndroidX release notes](https://developer.android.com/jetpack/androidx/versions/all-channel), believe those.

You now have the picture: a borrowed process, one thread for the screen, and walls between apps. The next chapter gives you the language to work in it.

---

**Index:** [README](README.md) · **Next:** [01 · Kotlin Language Deep Dive →](01-kotlin-language-deep-dive.md)
