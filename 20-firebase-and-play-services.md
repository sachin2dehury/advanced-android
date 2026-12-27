# 20 · Firebase & Google Play Services

> Your app sometimes needs help from outside the phone: a server that can wake it, a setting you can change without a release, a shop that takes payments. Google offers all of these. Using them takes an hour. Using them well means knowing where each part runs, and what your app does on the day it does not answer.

You need coroutines ([03](03-coroutines-and-flow.md)), Services and the manifest ([06](06-app-components-manifest-resources.md)), a little networking ([12](12-networking-serialization-images.md)) and WorkManager with notifications ([13](13-concurrency-and-background-work.md)). You need no Firebase experience.

1. **Start here:** [one push notification and one remote setting](#-beginner-mental-model--60-second-intuition), from the console to the phone, and what happens when they fail.
2. **The ground they stand on:** [Google Play services](#what-google-play-services-actually-is) · [Firebase setup](#firebase-setup-and-initialisation)
3. **The two services from part 1 in depth:** [Cloud Messaging](#cloud-messaging-fcm) · [Remote Config](#remote-config) · [Exercises](#exercises)
4. **Seeing what users experience:** [Analytics](#firebase-analytics-and-ga4) · [Crashlytics](#crashlytics) · [Performance Monitoring](#firebase-performance-monitoring)
5. **Users and their data:** [Auth](#firebase-auth) · [Firestore, Realtime Database and Storage](#firestore-realtime-database-and-cloud-storage)
6. **Releasing and earning:** [Play Console](#play-console-and-the-release-model) · [App Distribution and Test Lab](#app-distribution-and-test-lab) · [Play Billing](#play-billing) · [Play Integrity](#play-integrity-api) · [Review and updates](#in-app-review-and-in-app-updates)
7. **Judgement:** [Other Google APIs](#other-google-apis-worth-knowing) · [Costs and risks](#costs-and-risks-of-building-on-googles-stack)

For looking things up later: [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do parts 1 to 3. After that, each section stands on its own; read the one your app needs, up to its example, and come back for the internals.

Checked in December 2026 against the documentation, with Firebase BoM 35.3.0 and Play Billing Library 9.2.1. The code in this chapter was checked by reading it against that documentation. It was not compiled or run against a live Firebase project or the Play Store for this edition. The coloured marks are explained in [chapter 00](00-introduction.md#honesty-tags).

---

## 🌱 Beginner Mental Model & 60-Second Intuition

Parcel, a delivery app, has two wishes that its code alone cannot fulfil.

1. A parcel arrives at 14:10. The user should hear about it **now**, although the app is closed.
2. The new "photograph the damage" feature turns out to be broken on some phones. It should disappear **today**, without a new release.

Both need something outside the phone. **Firebase** is Google's collection of such services for apps, managed on a website called the **Firebase console**. **Cloud Messaging** (FCM) delivers messages to phones, and **Remote Config** hands out settings. We will build one of each.

### Step 0: connect the app

In the [console](https://console.firebase.google.com) create a *project*, add an Android app with your app's package name, and download the file `google-services.json` into the `app/` folder. The file says which project this app belongs to. It contains no password and may be in your repository.

```kotlin
// build.gradle.kts (project)
plugins { id("com.google.gms.google-services") version "4.6.0" apply false }

// app/build.gradle.kts
plugins { id("com.google.gms.google-services") }      // reads google-services.json while building

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:35.3.0"))   // one version for all of Firebase
    implementation("com.google.firebase:firebase-messaging")
    implementation("com.google.firebase:firebase-config")
}
```

You do not call anything to start Firebase. It starts by itself, before your `Application.onCreate()`; [Firebase setup](#firebase-setup-and-initialisation) shows how, and what that costs.

### Part A: one push notification

**Step A1: an address.** To send something to one phone you need its address. On the first start Firebase gives this installation of your app an id, the **Firebase installation ID** (FID), and registers it with FCM. A service in your app is told about it:

```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<application>
    <meta-data android:name="firebase_messaging_installation_id_enabled" android:value="true" />

    <service android:name=".PushService" android:exported="false">
        <intent-filter><action android:name="com.google.firebase.MESSAGING_EVENT" /></intent-filter>
    </service>
</application>
```

```kotlin
class PushService : FirebaseMessagingService() {
    override fun onRegistered(installationId: String) {
        Log.d("Push", "address: $installationId")     // real app: send it to your server
    }
}
```

(In older code you will see `onNewToken` and a **registration token** in place of the FID. It served the same purpose. The token functions have been deprecated in favour of the FID; both still work. One installation uses one of the two.)

From Android 13 on, an app must also ask the user before it may show notifications. Request `POST_NOTIFICATIONS` like any other permission ([chapter 18](18-security-and-privacy.md#runtime-permissions)), at a moment that explains itself, for example after the first order.

**Step A2: send from the console.** Start the app, copy the address from the log, and press Home. In the console open *Messaging*, create a notification with the title "Your parcel is here", choose *Send test message*, paste the address and confirm. A moment later the notification is on the phone, although you wrote no code to show one.

Who showed it? None of your code. Every phone with Google's services has one connection to Google, kept open by a system app called **Google Play services**. The message came down that connection and was passed on to your app. Android started the app's process for it if necessary, and there Google's FCM library, which you added in step 0, saw a finished notification and put it on the screen. (For some urgent messages Play services does even that itself.)

**Step A3: the first surprise.** Open the app and send the same message again. This time nothing appears. While your app is on the screen, FCM gives the message to your code and leaves the decision to you, because a banner over the very screen that shows the parcel might be silly. Your `PushService` has no code for it yet, so it is lost. If you use such messages, read `message.notification?.title` and `?.body` in `onMessageReceived` and show them yourself. We will go another way, which treats both cases alike.

**Step A4: send from a server.** A person clicking in a console does not scale. Your server sends a web request to FCM instead:

```http
POST https://fcm.googleapis.com/v1/projects/parcel-demo/messages:send
Authorization: Bearer <access token of your server's service account>
Content-Type: application/json

{
  "message": {
    "fid": "<the address from step A1>",
    "data": { "event_id": "evt-8812", "parcel_id": "42" },
    "android": { "priority": "high", "ttl": "3600s" }
  }
}
```

Notice what is missing. There is no `notification` block with a finished text, only `data`, a few words for your code. That changes who handles the message:

| The message contains | App on the screen | App in the background |
|---|---|---|
| `notification` | Your `onMessageReceived` | **Google's library shows it. Your function is not called** |
| only `data` | Your `onMessageReceived` | Your `onMessageReceived` |

The bold cell is the most common misunderstanding about FCM. A developer tests with the app open, sees his code run, and wonders why it "stops working" for users, whose app is closed.

`priority: high` allows FCM to wake a sleeping phone, and is meant for things the user should see now. `ttl`, time to live, says how long FCM should keep trying: an hour here, because "the courier is at your door" is useless tomorrow.

**Step A5: receive it.** Android gives `onMessageReceived` a few seconds. Fetching details over a slow network may take longer, so the service only writes down the job and returns. **WorkManager** then does it, and tries again if the network is missing:

```kotlin
class PushService : FirebaseMessagingService() {

    override fun onMessageReceived(message: RemoteMessage) {
        val parcelId = message.data["parcel_id"] ?: return
        val eventId = message.data["event_id"] ?: return

        val request = OneTimeWorkRequestBuilder<ParcelArrivedWorker>()
            .setInputData(workDataOf("parcel_id" to parcelId))
            .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)    // start soon
            .build()
        // The same event delivered twice gets the same name; KEEP ignores the second
        // while the first is still waiting or running.
        WorkManager.getInstance(this)
            .enqueueUniqueWork("event-$eventId", ExistingWorkPolicy.KEEP, request)
    }

    override fun onRegistered(installationId: String) { /* as before */ }
}

class ParcelArrivedWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result {
        val parcelId = inputData.getString("parcel_id") ?: return Result.failure()
        return try {
            val parcel = parcelRepository(applicationContext).refresh(parcelId)   // server → database
            showParcelNotification(applicationContext, parcel)                    // chapter 13
            Result.success()
        } catch (e: IOException) {
            Result.retry()                                                        // later, by itself
        }
    }
}
```

On phones before Android 12, expedited work also needs `getForegroundInfo()` in the worker; [chapter 13](13-concurrency-and-background-work.md#workmanager) shows it.

Compare what travels with what is shown. The push carries an id. The text comes from your own server, over your own login. So a push that arrives late cannot show an old address, and Google sees two ids, but not the customer's name or address.

**Step A6: when it does not arrive.** Sooner or later one will not:

| What happened | What the user sees | What you do |
|---|---|---|
| The user refused notifications | Nothing, and FCM reports no error | Show the news in the app; explain the benefit before you ask |
| Phone switched off | It arrives later, if the `ttl` has not run out | Choose a `ttl` that fits the news |
| Phone asleep, `normal` priority | It may come much later | `high`, but only for what the user must see now |
| App uninstalled, or the address is out of date | Nothing; your server gets the error `UNREGISTERED` | Delete that address |
| The user *force-stopped* the app in Settings | Nothing until he opens it again | Nothing; that was his decision |
| Phone without Google's services | Nothing, ever | Decide whether you support such phones, and how |

No line of this table can be repaired by sending harder. So a professional treats push as a **doorbell**. It says "something changed". It is not the parcel. When the app is opened it asks the server for the truth, whether or not the bell rang. If Parcel does that, every row above costs the user a little time and never the information.

### Part B: one remote setting

**Step B1: a value that ships with the app.** Begin with what happens when Firebase cannot be reached, because on the first start it has not been reached yet.

```xml
<!-- res/xml/remote_config_defaults.xml -->
<defaultsMap>
    <entry><key>damage_photo_enabled</key><value>false</value></entry>
</defaultsMap>
```

```kotlin
class ParcelViewModel : ViewModel() {
    private val config = Firebase.remoteConfig
    private val _damagePhoto = MutableStateFlow(false)
    val damagePhoto: StateFlow<Boolean> = _damagePhoto.asStateFlow()

    init {
        config.setDefaultsAsync(R.xml.remote_config_defaults)     // runs in the background …
            .addOnSuccessListener { readSettings() }              // … so read when it is done
    }

    private fun readSettings() {
        _damagePhoto.value = config.getBoolean("damage_photo_enabled")
    }
}

// in the screen
val damagePhoto by viewModel.damagePhoto.collectAsStateWithLifecycle()
if (damagePhoto) DamagePhotoButton()
```

Remote Config does not tell the screen when a value changes. So the ViewModel copies the value into a `StateFlow`, and `readSettings()` has to run again after each change.

The button is off. `false` is the careful choice for a new feature: if no answer ever comes, nothing breaks.

**Step B2: change it from the console.** Open *Remote Config* in the console, add a parameter with exactly the same name, set it to `true`, and **publish**. Nothing happens on the phone. The app has not asked.

**Step B3: fetch, then activate.** Asking and using are two separate steps:

```kotlin
config.fetch().addOnSuccessListener {                             // downloaded; old values still count
    config.activate().addOnSuccessListener { readSettings() }      // the new ones count: show them
}
```

Why two? Suppose a price is changed while a user is at the checkout. If downloaded values counted at once, the price on the button could differ from the one a screen earlier. With two steps you choose the moment. A simple and good rule is to *activate* at the next start what was *fetched* during the last one.

Now the second surprise. You change the value back in the console, run the app again, and it still shows the button. A fetch is answered from the phone's own copy if the last one was less than **12 hours** ago, so that millions of apps do not ask all the time. While developing, shorten the interval:

```kotlin
config.setConfigSettingsAsync(remoteConfigSettings {
    minimumFetchIntervalInSeconds = if (BuildConfig.DEBUG) 0 else 43_200     // 12 hours
})
```

For the broken camera feature 12 hours is too long. Apps that are open can be told at once by a **real-time listener**, which the [Remote Config](#remote-config) section adds.

**Step B4: when it does not arrive.** Which value does `getBoolean` return?

| Situation | Value read |
|---|---|
| First start, nothing fetched yet | The default in the app: `false` |
| Fetched, not activated | Still the old one |
| No network today, but a value was activated last week | Last week's value |
| The parameter was deleted in the console, then fetched and activated | The default in the app |
| You typed `damage_photo_enable` in the console | The default in the app. Nobody reports the typing error |
| Someone runs a modified app | Whatever he likes |

The last row draws a line. A remote setting may hide a button. It must never decide what someone is *allowed* to do. If only paying users may upload photos, your server has to refuse the others.

### What the two have in common

```mermaid
flowchart LR
    subgraph Google["Google's servers"]
        FCM["Cloud Messaging"]
        RC["Remote Config"]
    end
    You["Console or your server"] --> FCM
    You --> RC
    FCM -->|"one connection per phone"| GMS["Google Play services<br/>on the phone"]
    GMS -->|"wakes your service"| App["Your app"]
    RC -->|"your app asks over HTTPS"| App
    App -->|"fetches the real data"| API["Your own server"]
```

They reach your app by different roads. FCM depends on Google Play services. Remote Config talks to Google directly from inside your app and also works on phones without them. For each Google product it is worth asking three questions, and the rest of the chapter answers them again and again: *where does it run, what does my app do without it, and what must my server check?*

| Product | Where the work happens | Needs Google Play services? | The rule that prevents most trouble |
|---|---|---|---|
| Cloud Messaging | Google Play services, then your `FirebaseMessagingService` | Yes | `data` only when your code must run; pass the work to WorkManager |
| Remote Config, Crashlytics, Performance | Inside your app, over HTTPS | No | A good default; never make the user wait for an answer |
| Analytics | Inside your app | Mostly no; a few reports need them | Fixed event names, no personal data |
| Firestore, Storage, Auth | Your app talks to Google's database directly | No, apart from some sign-in methods | The security rules are your only guard |
| Play Billing | The Play Store app and Google's payment system | Needs the Play Store | Your server confirms each purchase within three days |
| Play Integrity | Google Play services and Google's servers | Yes | A hint about risk, judged on your server |

The five pressures from [chapter 00](00-introduction.md#the-five-forces-that-shaped-every-android-api) are here too:

| Pressure | Where you meet it in this chapter |
|---|---|
| Memory | Libraries added one by one, code that runs at start-up, machine-learning models inside or outside the app |
| The next frame | Never waiting for Remote Config at launch; the cost of measuring performance |
| The process can end | The few seconds in `onMessageReceived`, crash reports sent at the next start, purchases found again later |
| Apps are strangers | Security rules, App Check, Play Integrity, tokens and purchases checked on the server |
| Many different phones | Google Play services updated without a system update, phones without them, test tracks |

---

## What Google Play services actually is

The push in part 1 was received by an app that you did not write and that the user never opened. This section explains what that app is, why Google put so much into it, and what to do on phones that do not have it.

### 1 · In one line
Google Play services (package `com.google.android.gms`, often called **GMSCore**; GMS stands for Google Mobile Services) is a system app that contains many of Google's features. Google updates it through the Play Store, so a phone with an old Android version can still get new ones. Your app contains only a thin client that talks to it.

### 2 · The problem it solves
Between 2010 and 2013 the platform-update problem was existential. A new Maps API or location improvement could only reach users through an OS upgrade that OEMs and carriers took 18 months to ship, if ever. Push had the same history: at first each app kept its own connection open, then Google offered one shared connection (C2DM, later GCM, today FCM).

Google's answer was to move implementations out of the platform image: put them in an app, ship it through the Play Store, and let the library in your APK be a thin stand-in that passes calls on through **Binder**, Android's way of calling another process ([chapter 19](19-platform-internals.md#binder)). A supported GMSCore API can therefore update across many Android releases without an OEM system update.

### 3 · Example
Ask before you use a feature that depends on Play services. There are three answers, not two: it works, the user can repair it (for instance by updating), or it is not possible on this phone.

```kotlin
// Gate an optional GMS-backed feature instead of assuming it exists.
class GmsGate(private val availability: GoogleApiAvailability = GoogleApiAvailability.getInstance()) {

    fun state(context: Context): GmsState =
        when (val status = availability.isGooglePlayServicesAvailable(context)) {
            ConnectionResult.SUCCESS -> GmsState.Available
            else ->
                if (availability.isUserResolvableError(status)) GmsState.Resolvable(status)
                else GmsState.Unavailable
        }

    // Only ever show resolution UI from a foreground Activity, and only once per session.
    fun offerResolution(activity: Activity, status: Int, requestCode: Int) {
        availability.getErrorDialog(activity, status, requestCode)?.show()
    }
}

sealed interface GmsState {
    data object Available : GmsState
    data class Resolvable(val status: Int) : GmsState
    data object Unavailable : GmsState
}
```

The important part is the third branch. `GmsState.Unavailable` must lead somewhere real — a WebView map instead of the Maps SDK, a polling sync instead of FCM, a hard "unsupported device" screen — decided by product, written down, and tested.

### 4 · Why it was designed this way
The **fragmentation** force dominates. A framework API is frozen at the API level it shipped in; a GMSCore API is versioned by the installed GMSCore. The trade-offs Google accepted:

| Constraint | Consequence you inherit |
|---|---|
| Implementation must live outside AOSP | It is proprietary and licensed, so a device can legally be Android without having it. |
| Must survive independent updates | The API surface is Binder/AIDL, not in-process calls — every call crosses a process boundary. |
| One shared runtime for all apps | One persistent FCM socket serves every app on the device — a large battery win. |
| Must degrade on old devices | Client libraries carry availability checks and resolution UI instead of just throwing. |

### 5 · 🏗️ How it works internally
Your APK contains client libraries (`com.google.android.gms:play-services-*`), not the service implementation. Many expose `GoogleApi`-style clients that serialise requests, cross Binder into GMSCore, and complete a `Task<T>` when a reply arrives; exact plumbing varies by API. Internal connection-management classes own the `ServiceConnection`s and recovery across GMSCore restarts. 🟡 Those internals are obfuscated and unstable; treat each API's public client and `Task<T>` results as the contract.

Availability is a first-class API rather than an exception:

```mermaid
flowchart LR
  App[Your app process] -->|play-services-* stub| API[GoogleApi client]
  API -->|Binder / AIDL| GMS[com.google.android.gms process]
  GMS --> Net[Google backends]
  App --> Avail[GoogleApiAvailability]
  Avail -->|SUCCESS| API
  Avail -->|SERVICE_MISSING / VERSION_UPDATE_REQUIRED / DISABLED| Fallback[Resolution UI or non-GMS path]
```

`GoogleApiAvailability.isGooglePlayServicesAvailable()` returns a `ConnectionResult` status code — `SUCCESS`, `SERVICE_MISSING`, `SERVICE_VERSION_UPDATE_REQUIRED`, `SERVICE_DISABLED`, `SERVICE_INVALID` — and `isUserResolvableError()` tells you whether Play can fix it with a dialog.

**Cost side.** Play services artifacts are modular precisely because they used to be one jar: `play-services-base` alone is small, but `play-services-maps`, `play-services-location`, `play-services-auth` and friends each contribute dex method references against the 64K-per-dex ceiling, plus resources, manifest entries and, in several cases, a startup `ContentProvider`.

**The non-GMS reality.** Huawei devices since 2019 ship HMS Core with a parallel API family (Push Kit, Map Kit, Account Kit). De-Googled ROMs ship nothing, or `microG`'s partial reimplementation. Most China-market devices have no Play Store and use vendor push channels. If your app "requires Google Play services" you have made a market decision, not a technical one.

### 6 · ⚠️ Caveats & gotchas
- Blocking app launch on a GMS check is 🔴 wrong unless the entire product is GMS-dependent; check at the feature boundary instead.
- `SERVICE_VERSION_UPDATE_REQUIRED` is common on long-offline devices and cheap tablets. It is resolvable, but the resolution needs the Play Store, which those devices often also lack.
- GMSCore is not AOSP. Behaviour you observe on a Pixel emulator image *with* Play services will differ from an AOSP image, and both differ from a Huawei device.
- Depending on a broad artifact to get one class is a silent size regression. Run `./gradlew :app:dependencies` and check what a "small" SDK dragged in.
- GMSCore runs as a different UID with its own permissions; a location fix from the fused provider is subject to *your* app's granted permissions, not GMSCore's.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Play services is part of Android." | It is a licensed app. AOSP is Android; GMS is a commercial layer on top. |
| "Every Firebase SDK requires Play services." | Requirements are product-specific: FCM and the App Check Play Integrity provider require it; Analytics recommends it; Auth, Firestore, Storage, Crashlytics, Performance, RTDB and Remote Config do not. |
| "The `play-services-*` version is the GMSCore version." | The client library version is what you compile against; the installed GMSCore version is what actually executes. They are independent. |
| "If `isGooglePlayServicesAvailable` returns SUCCESS, every API works." | It reports package presence and minimum version, not per-API availability, quota, or account state. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Reach | Broad cross-version coverage, with the exact minimum SDK set per API/library | Zero coverage on non-GMS devices |
| Battery | One multiplexed connection for all apps | You cannot inspect or tune that connection |
| Binary size | Modular artifacts; only what you declare | Each module adds dex method refs, resources and sometimes a startup provider |
| Update cadence | Server-side fixes reach users without an app update | Behaviour can change under you with no release of yours |
| Debuggability | `Task<T>` gives uniform async/error handling | Failures happen in another obfuscated process; you get a status code, not a stack |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| FCM, Play Integrity, Billing — things with no alternative | Assuming availability inside library code | Inject a capability check; expose a no-GMS path |
| Fused location for battery-efficient location | `play-services-location` when `LocationManager` suffices for a coarse one-shot | Platform `LocationManager` |
| Maps SDK for interactive maps | Pulling in Maps to render one static image | Static Maps image request, or an OSM-based renderer |
| ML Kit for on-device vision | Play-services-delivered models where first-use must never fail | Bundled ML Kit models (larger APK, no download) |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package com.google.android.gms | Select-String versionName` — the GMSCore version actually installed.
- `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` — what each Play/Firebase artifact really pulls in.
- APK Analyzer in Android Studio for dex method counts per package prefix, and for the merged manifest's providers/services.
- `adb shell dumpsys activity providers | Select-String firebase` — startup providers contributed by SDKs.

### 11 · 📚 References
- Play services overview: <https://developers.google.com/android/guides/overview>
- Adding the client libraries: <https://developers.google.com/android/guides/setup>
- `GoogleApiAvailability`: <https://developers.google.com/android/reference/com/google/android/gms/common/GoogleApiAvailability>
- `ConnectionResult` status codes: <https://developers.google.com/android/reference/com/google/android/gms/common/ConnectionResult>
- Play services release notes: <https://developers.google.com/android/guides/releases>
- Firebase SDK Play-services requirements: <https://firebase.google.com/docs/android/android-play-services>

---

## Firebase setup and initialisation

Step 0 connected the app with one file and one plugin, and Firebase then started by itself. Here you see what "by itself" means. You need to know it when the start of your app is slow, or when no data may be collected before the user agrees.

### 1 · In one line
🟢 Take one version for all Firebase libraries from the **BoM** (bill of materials), let the Gradle plugin turn `google-services.json` into resources, and remember that Firebase's start-up code runs before `Application.onCreate()` and is part of your launch time.

### 2 · The problem it solves
Firebase is not one library; it is a dozen libraries that share common foundations such as a component graph, an installations id and an options object. Before the BoM, teams pinned versions individually and hit `NoSuchMethodError` at runtime when `firebase-analytics` and `firebase-crashlytics` disagreed about the version of `firebase-common` they resolved to. Before the Gradle plugin, project configuration was hand-copied strings that silently pointed a release build at a debug project.

### 3 · Example
The first block is a complete dependency list with crash reports and performance measurement. The second is for apps that must ask before they collect anything: the manifest switches collection off (shown under *How it works internally*), and this class switches it on after the user has agreed.

```kotlin
// build.gradle.kts (app) — the BoM constrains versions; artifacts are declared without one.
plugins {
    id("com.android.application")
    id("com.google.gms.google-services")
    id("com.google.firebase.crashlytics")
    id("com.google.firebase.firebase-perf")
}

dependencies {
    implementation(platform(libs.firebase.bom))   // version lives in libs.versions.toml
    implementation("com.google.firebase:firebase-analytics")
    implementation("com.google.firebase:firebase-crashlytics")
    implementation("com.google.firebase:firebase-config")
    implementation("com.google.firebase:firebase-perf")
}
```

```kotlin
// Consent gate. The manifest disables collection by default; this turns it on once, after consent.
class FirebaseConsentGate(private val context: Context) {

    fun apply(consent: ConsentState) {
        FirebaseAnalytics.getInstance(context)
            .setAnalyticsCollectionEnabled(consent.analytics)
        FirebaseCrashlytics.getInstance()
            .setCrashlyticsCollectionEnabled(consent.diagnostics)
        FirebasePerformance.getInstance()
            .setPerformanceCollectionEnabled(consent.diagnostics)
    }
}

data class ConsentState(val analytics: Boolean, val diagnostics: Boolean)
```

🔵 Older projects use artifacts ending in `-ktx`. Their Kotlin functions moved into the main modules. Since July 2025 there are no new `-ktx` versions, and BoM 34.0.0 and later do not list them, so delete the suffix when you raise the BoM version. `com.google.firebase:firebase-analytics` contains everything.

### 4 · Why it was designed this way
Three separate design decisions, each with a visible trade-off:

| Decision | Why | Cost |
|---|---|---|
| BoM as a Gradle `platform()` | Version alignment is a *constraint* problem, not a dependency problem — you should still declare only what you use | One more indirection; the BoM does not tell you what you depend on |
| Config as generated resources | Resources are per-variant, so debug and release can differ without runtime branching | Config is baked into the APK and visible to anyone who unzips it |
| Auto-init via `ContentProvider` | The framework creates providers before `Application.onCreate`, so `Firebase.analytics` is usable there | You pay on every cold start; application construction/class initialisation and `attachBaseContext` can run earlier, still too early for a normal consent UI |

### 5 · 🏗️ How it works internally
**Build time.** The `com.google.gms.google-services` plugin selects the `client` whose package name matches the current variant, then generates `values.xml` (and `global_tracker.xml` when that legacy Analytics configuration is present). Resources include `google_app_id`, `gcm_defaultSenderId`, `google_api_key` and `project_id`, plus optional values such as `google_storage_bucket`, `firebase_database_url`, `default_web_client_id` and service-specific keys. It fails the build if no client matches — which is exactly why `applicationIdSuffix ".debug"` breaks a build until you register the debug app in the console.

**Runtime.** `firebase-common` contributes `FirebaseInitProvider` to the merged manifest. The exact ordering inside `ActivityThread.handleBindApplication` is:

```mermaid
sequenceDiagram
  participant AT as ActivityThread
  participant App as Your Application
  participant P as FirebaseInitProvider
  participant FA as FirebaseApp
  AT->>App: newApplication() + attachBaseContext()
  AT->>P: installContentProviders() → onCreate()
  P->>FA: FirebaseApp.initializeApp(context)
  FA->>FA: read generated resources → FirebaseOptions
  FA->>FA: discover ComponentRegistrars from manifest meta-data
  FA-->>P: default FirebaseApp ready
  AT->>App: Application.onCreate()
```

So Firebase initialisation happens **after** `attachBaseContext` and **before** `Application.onCreate`. If your startup trace begins in `onCreate`, Firebase's cost is invisible to it — you have to measure from process start.

`FirebaseApp` then runs **component discovery**: participating SDKs declare a `ComponentRegistrar` in manifest `<meta-data>` under the `com.google.firebase.components` namespace. `FirebaseApp` builds a lazy graph of `Component`s with declared dependencies, so most product SDKs are only *instantiated* on first use — but the registrar list itself is parsed eagerly, and a few products (Analytics, Crashlytics' handler installation) do real work immediately.

**Consent-gated startup.** Rather than removing the provider, disable collection declaratively and enable it after consent:

```xml
<meta-data android:name="firebase_data_collection_default_enabled" android:value="false" />
<meta-data android:name="firebase_analytics_collection_enabled"    android:value="false" />
<meta-data android:name="firebase_crashlytics_collection_enabled"  android:value="false" />
<meta-data android:name="firebase_performance_collection_enabled"  android:value="false" />
```

**Multiple projects.** `FirebaseApp.initializeApp(context, options, name)` creates a named secondary app. Products that support named apps expose a `FirebaseApp`-aware factory; support is product-specific, so verify it rather than assuming every SDK can use the secondary app. This is how one APK can, for example, read databases from two Firebase projects.

### 6 · ⚠️ Caveats & gotchas
- The provider runs before `Application.onCreate`, so any startup measurement that starts there under-reports Firebase by design. Measure from `Process.getStartUptimeMillis()` or use the `_app_start` trace.
- Debug and release must use different resources, not different runtime code. Put `google-services.json` in `app/src/debug/` and `app/src/release/`, or register both application ids in one project.
- Adding a Firebase artifact is a *runtime* change even if you never call it: it adds a registrar, possibly a provider, and possibly a service to the merged manifest.
- Pinning one Firebase artifact above the BoM is legal and occasionally necessary, but it silently disables the guarantee the BoM exists to provide. Comment it and set a removal date.
- `google-services.json` in the repo is normal, not a leak — but the same is *not* true of a service-account JSON for the Admin SDK or the Play Developer API.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The BoM adds all Firebase libraries." | It adds none. It only constrains the versions of the ones you declare. |
| "Firebase initialises in `Application.onCreate`." | It initialises in a `ContentProvider`, strictly earlier. |
| "The API key in `google-services.json` is a secret." | It is a project identifier subject to per-API restrictions. Authorisation comes from security rules, App Check and backend token verification. |
| "Removing `FirebaseInitProvider` is the way to gate consent." | It works but is brittle across SDK updates; the documented collection flags achieve the same result with far less risk. |

### 8 · ✅❌ Pros & cons
| Approach | ✅ Pros | ❌ Cons |
|---|---|---|
| BoM + auto-init (default) | Zero config code; a Google-tested aligned version set; SDKs usable from `Application.onCreate` | Cold-start cost before normal app startup tracing; collection starts before consent unless flagged off |
| Collection flags off + runtime enable | Consent-correct; startup cost still present but harmless | Two sources of truth (manifest + runtime); easy to forget a product |
| Manual `initializeApp` with the provider removed | Full control of when initialisation happens | Every SDK that assumed a default app can throw `IllegalStateException`; breaks on SDK upgrades |
| Named secondary `FirebaseApp` | Two projects in one APK | Every call site must pass the right app; easy to mix up in tests |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| BoM for every Firebase dependency | Individually pinned Firebase versions | `platform(libs.firebase.bom)` |
| Variant-specific `google-services.json` | Runtime branching on `BuildConfig.DEBUG` to pick a project | Source-set config files |
| Collection flags for consent (GDPR/consent-mode apps) | Shipping analytics-on-by-default into the EU | Manifest flags off, runtime enable after the consent dialog |
| Secondary `FirebaseApp` for a second project | Two full Firebase initialisations to separate environments | Two build variants, one project each |

### 10 · 🔍 How to observe it
- Merged manifest (Android Studio → `AndroidManifest.xml` → *Merged Manifest* tab): find `FirebaseInitProvider` and every registrar `<meta-data>`.
- Generated config: a `values.xml` under `app/build/generated/res/`. The folder's name depends on the plugin version (newer ones name it after the task, such as `processReleaseGoogleServices`), so search for `google_app_id` there.
- `adb logcat -s FirebaseApp FirebaseInitProvider` during a cold start.
- Perfetto / `Debug.startMethodTracing` from process start — provider `onCreate` appears before `Application.onCreate` in the trace.

### 11 · 📚 References
- Add Firebase to an Android project: <https://firebase.google.com/docs/android/setup>
- BoM and library list: <https://firebase.google.com/docs/android/setup#available-libraries>
- Google services Gradle plugin: <https://developers.google.com/android/guides/google-services-plugin>
- `FirebaseApp` reference: <https://firebase.google.com/docs/reference/android/com/google/firebase/FirebaseApp>
- Multiple projects in one app: <https://firebase.google.com/docs/projects/multiprojects>
- Android setup FAQ: <https://firebase.google.com/docs/android/troubleshooting-faq>

---

## Cloud Messaging (FCM)

Part 1 sent one message and listed the ways it can get lost. This section adds what you need for real traffic: priorities, sleeping phones, address changes, repeated messages, and the newer message format that Google is introducing.

### 1 · In one line
FCM brings messages for all apps on a phone through **one** connection that Play services keeps open. The rule to remember from step A4: a message with a `notification` block that arrives while your app is in the background is shown by Google's code, and `onMessageReceived` is not called.

### 2 · The problem it solves
Before a shared push channel, each app that wanted server-initiated updates held its own TCP socket with its own keepalive timer. Ten such apps meant ten radio wakeups on ten independent schedules — the classic "my phone is dead by lunchtime" pathology of 2011. C2DM, then GCM, then FCM collapsed that into one socket owned by GMSCore, so the radio wakes once and fans out to every app.

The second problem is delivery under Doze and App Standby. A socket that the OS is allowed to suspend needs a first-class way to say "this message is urgent enough to wake the device" — hence message priority.

### 3 · Example
This is part 1's service grown up. New are: a job that waits for the network, a normal or an urgent start depending on the message, an id that makes repeated delivery harmless, and `onDeletedMessages`, which says "you missed some, look for yourself".

```kotlin
class PushService : FirebaseMessagingService() {        // same name, so the manifest stays

    // Called on start-up syncs and whenever the id changes. Upload it every time (or at least
    // weekly) with a timestamp: the server then knows which addresses are still alive.
    // Needs firebase_messaging_installation_id_enabled=true in the manifest.
    override fun onRegistered(installationId: String) {
        RegistrationWorker.enqueue(applicationContext, installationId)
    }

    override fun onMessageReceived(message: RemoteMessage) {
        // Short execution window on a worker thread: classify, enqueue, return.
        val data = message.data
        if (data.isEmpty()) {
            // A notification-only message while the app is on the screen, e.g. from the console.
            message.notification?.let { InAppBanner.show(it.title, it.body) }
            return
        }

        // Prefer your server's event id: if the server sends the same event twice,
        // FCM gives the two messages different messageIds.
        val messageId = data["event_id"] ?: message.messageId ?: return

        val requestBuilder = OneTimeWorkRequestBuilder<PushSyncWorker>()
            .setInputData(
                workDataOf(
                    "type" to data["type"],                  // may be missing: then null
                    "parcel_id" to data["parcel_id"],
                )
            )
            .setConstraints(
                Constraints.Builder()
                    .setRequiredNetworkType(NetworkType.CONNECTED)
                    .build()
            )

        // High-priority FCM gets a brief expedited-work quota exemption when enqueued promptly.
        if (message.priority == RemoteMessage.PRIORITY_HIGH) {
            requestBuilder.setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
        }
        val request = requestBuilder.build()

        // KEEP drops a repeat while the first job is waiting or running. After it has finished,
        // a repeat runs again, so the worker itself must also be harmless to run twice.
        WorkManager.getInstance(applicationContext).enqueueUniqueWork(
            "fcm-$messageId",
            ExistingWorkPolicy.KEEP,
            request,
        )
    }

    // FCM discarded queued messages: local state is now unknown.
    override fun onDeletedMessages() {
        FullSyncWorker.enqueue(applicationContext)
    }
}

@HiltWorker
class PushSyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val repository: ParcelRepository,
    private val notifier: Notifier,
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val parcelId = inputData.getString("parcel_id") ?: return Result.failure()
        return try {
            val parcel = repository.refresh(parcelId)   // network + DB, no time pressure here
            notifier.show(parcel)                        // implementation checks POST_NOTIFICATIONS
            Result.success()
        } catch (e: IOException) {
            Result.retry()                               // WorkManager applies backoff
        }
    }
}
```

`RegistrationWorker`, `FullSyncWorker`, `InAppBanner`, `ParcelRepository` and `Notifier` stand for classes of your app. The injected worker constructor requires `androidx.hilt:hilt-work` and a `HiltWorkerFactory` installed in the app's WorkManager configuration. Without a custom `WorkerFactory`, WorkManager can instantiate only a `(Context, WorkerParameters)` constructor.

🔴 The anti-pattern this replaces is doing the network call inline in `onMessageReceived` — downloading a rich-notification image, for instance. The callback's window is short and variable (process startup and earlier slow callbacks consume it), and when it is exceeded the work can be terminated with no durable retry.

**Permission.** On API 33+, `POST_NOTIFICATIONS` is a runtime permission. Without it, tray notifications are silently dropped — including the SDK-rendered ones — while data messages still reach `onMessageReceived`. Request it at a moment where the value is obvious, not on first launch.

### 4 · Why it was designed this way
| Constraint | Design response | What it costs you |
|---|---|---|
| One radio wakeup for N apps | GMSCore owns the connection; apps get callbacks over Binder | You cannot tune, inspect, or replace the connection |
| Doze must not be defeated by every app | `normal` vs `high` priority, with abuse monitoring | High priority is a budget, not a switch |
| Notifications must work even if the app cannot run | The FCM library or GMSCore renders `notification` payloads in the background | `onMessageReceived` is skipped in exactly that case |
| Devices go offline for weeks | Server-side store with TTL and collapse keys | Delivery is best-effort; ordering is not guaranteed |
| Message store cannot grow unbounded | 4,096-byte payload limit; >100 pending messages can be deleted | Push is a signal to sync, not a data transport |

### 5 · 🏗️ How it works internally
- **Ingress & routing.** Your server calls the FCM HTTP v1 API (`POST /v1/projects/{project}/messages:send`) with a target (`fid`, the older `token`, `topic` or `condition`), a priority, a TTL, an optional collapse key, and a payload of at most 4,096 bytes. FCM stores the message, then delivers it over the device's existing GMSCore connection when connectivity and Doze policy allow. GMSCore routes it to your app's `FirebaseMessagingService` via the `com.google.firebase.MESSAGING_EVENT` intent action — where the FCM library either calls your `onMessageReceived` or shows the notification, depending on payload shape and app state. Certain high-priority notification messages are shown by GMSCore itself, without starting the app (**delegation**); messages from the console are not.
- **Addresses.** Today's address is the Firebase installation ID, delivered to `onRegistered()` and used in the request as `fid`. It stands for one installation on one device, and changes when the app is reinstalled, its data is cleared, or it is restored to another phone. The older **registration token** (`FirebaseMessaging.getInstance().token`, `onNewToken()`, `token` in the request) did the same job. Those functions are deprecated 🔵, but servers and apps that use them still work, and a server can hold both kinds while your users update; each installation has moved or it has not. `unregister()` stops delivery to an installation until it registers again, and with automatic registration on, the default, that is the next start of the app. To stop it for longer, also set `isAutoInitEnabled = false`.
- **Cleaning up.** Store a timestamp with each address. FCM treats an installation that has not connected for a month as stale, and deletes an Android registration after 270 days without contact. Delete an address on `UNREGISTERED` (HTTP 404). `INVALID_ARGUMENT` can also mean a malformed payload, so delete the address only after independently validating the message.
- **Priority and Doze.** `high` priority can wake a device in Doze and is delivered promptly; `normal` may be batched until the next maintenance window. High priority is for time-sensitive, user-visible content. FCM can deprioritise later messages when an app abuses it, and may proxy eligible notification messages through Play services.
- **TTL and collapse.** TTL (0 to 4 weeks) tells FCM how long to retry; in HTTP v1, `ttl: "0s"` means "deliver now or drop". A collapse key makes a new message replace an undelivered older one with the same key — ideal for "you have 3 unread" style state, useless for events you must not lose.
- **`onDeletedMessages`.** If more than 100 messages are pending, or the device has not connected to FCM for over a month, FCM may discard them and the app may receive `onDeletedMessages()`. If no message was sent to that app instance in the last four weeks, FCM does not issue the callback. When it arrives, perform a full sync.

#### Step-by-Step Dry Run: FCM Payload × App State Delivery Trace

Four messages, followed from the request to the phone. They use today's standard format, the `android` block of the request.

| Scenario | HTTP v1 JSON Payload Keys | App Process State & Priority | GMSCore Action | `onMessageReceived()` Invoked? | Where the `data` Map Ends Up |
|---|---|---|---|---|---|
| **1. In-app banner** | `{"notification": {...}, "data": {"orderId": "99"}}` | **Foreground** (`RESUMED`) | Binds `FirebaseMessagingService` over Binder | ✅ **Yes** (worker thread, a few seconds) | `remoteMessage.data["orderId"]` inside `onMessageReceived()` |
| **2. Silent background trap** | `{"notification": {...}, "data": {"orderId": "99"}}` | **Background** or **Killed** (Cached / Dead) | Hands it to the FCM library, or shows it itself (delegation); either way it goes to `NotificationManager` | ❌ **No** (your function is not called) | Attached as `Intent` extras delivered to your launcher `Activity` **only if the user taps** the tray notification |
| **3. Urgent custom sync / call** | `{"data": {"type": "sync", "orderId": "99"}}` + `android.priority = HIGH` | **Dozing & Killed** (`oom_score_adj` N/A) | Wakes device from Doze; starts app process; delivers `MESSAGING_EVENT` | ✅ **Yes** (temporary wake & expedited-work window) | `remoteMessage.data` → immediately pass to `WorkManager.enqueueUniqueWork(..., KEEP)` |
| **4. Throttled / normal data** | `{"data": {"type": "badge"}}` + `android.priority = NORMAL` | **Background (Doze)** | Held in FCM queue until next Doze maintenance window or screen-on | ✅ **Yes**, once maintenance window opens | `remoteMessage.data` delivered when batch releases (or `onDeletedMessages()` if >100 pile up) |

#### The delivery walkthrough — all three payload shapes

```mermaid
sequenceDiagram
  participant S as App server
  participant F as FCM backend
  participant G as GMSCore (shared connection)
  participant A as FirebaseMessagingService
  participant W as WorkManager
  S->>F: messages:send (target, priority, ttl, collapse_key, payload ≤ 4,096 bytes)
  F->>G: deliver when connectivity + Doze policy allow
  alt notification-only, app backgrounded
    G->>G: FCM library or GMSCore posts it, onMessageReceived NOT called
  else notification + data, app backgrounded
    G->>G: posted the same way, data arrives in launcher Intent extras on tap
  else data-only (any state) or any payload while foregrounded
    G->>A: onMessageReceived(RemoteMessage) — short window, worker thread
    A->>W: enqueueUniqueWork(...) and return immediately
    W->>W: run the real work, survive process death, retry on failure
  end
```

**A new format is on its way.** 🧪 In December 2026 Google offers `AndroidConfigV2` as a *preview*. The request carries `android_v2` in place of `android`, and you no longer set a priority but say what the message *is*. A `remote_notification` is something the user should see. It is delivered without delay and shown in the foreground as well, unless your app changes or suppresses it in `onNotificationReceived()`. A `background_sync` is a quiet hint to refresh data, which may be delayed, and arrives in `onBackgroundSyncReceived()`. FCM translates these messages for apps with older libraries, so a server can move first. The library with the new callbacks is still an early-access build, so learn the standard format above now, and check the state of the new one before you start a large project.

**The trap in one sentence.** If you send both blocks and read `data` in `onMessageReceived`, it works in every test with the app open and never for a user whose app is closed. If your code has to run, send `data` only.

### 6 · ⚠️ Caveats & gotchas
- 4,096-byte payload ceiling. Push carries an id and a type; the app fetches the content.
- No ordering guarantee and no exactly-once guarantee. Design every handler to be **idempotent**, meaning that running it twice has the same effect as once. `enqueueUniqueWork` with `KEEP` removes most repeats; writing by id into the database and reusing the notification's id takes care of the rest.
- Topics fan out server-side and are not instantaneous for large audiences; do not use a topic when timing matters.
- Aggressive OEM battery managers (several large Chinese and Korean vendors) kill background services regardless of FCM priority. High priority helps; it does not win.
- An address is per app installation. Signing out must remove the user from it on the server, or the next user of that device receives the previous user's notifications.
- Non-GMS devices get nothing. If push is core to the product, that is a second push provider, not a fallback.
- Your `FirebaseMessagingService` needs the `MESSAGING_EVENT` intent filter, or your code silently never gets a message. Keep it `android:exported="false"`: nothing outside your app has to start it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`onMessageReceived` is called for every message." | Not for `notification` payloads while backgrounded — the tray handles those. |
| "High priority guarantees instant delivery." | It permits waking a Dozing device. Network, OEM policy and FCM throttling all still apply. |
| "The address identifies the user." | FID or token, it identifies an app installation and can change. Keying anything durable on it is a bug waiting for a device restore. |
| "Push is a transport." | It is a doorbell: 4,096 bytes, best-effort, collapsible, and subject to queue deletion above 100 pending messages. |
| "I can process in `onMessageReceived`, it's just a quick call." | It is annotated `@WorkerThread`, but still has a short execution window. Hand durable or extended work to WorkManager. |
| "Sending `notification` + `data` gives me the best of both." | It gives you a tray notification and a callback that never fires in the state you care about. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Battery | One shared connection for all apps — a genuine platform-level win | Zero visibility or control over it |
| Cost | Free at effectively any volume | Server-side token hygiene is your problem and grows with scale |
| Reach | Every GMS device, all API levels | Nothing on non-GMS devices |
| Reliability | Store-and-forward with TTL and retry | Best-effort: no ordering, no exactly-once, silent drops past 100 pending |
| Latency | Seconds for high priority | Minutes-to-hours for normal priority in Doze |
| Complexity | Client integration is ~50 lines | Correctness requires WorkManager, handlers that may run twice, and looking after addresses |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| "Something changed, come and sync" signals | Sending the payload itself | Send an id; fetch over your API |
| Data-only messages when code must run | `notification` payloads when you need a callback | Data-only + build the notification yourself |
| High priority for user-visible, time-critical events | High priority for background housekeeping | `normal` priority, or `WorkManager` periodic work |
| Topics for broadcast (news, sports scores) | Topics for per-user messages | Per-token sends, or user-scoped topics |
| `enqueueUniqueWork` for every handler | Long work inside the callback | `CoroutineWorker` — see [13 · Concurrency & Background Work](13-concurrency-and-background-work.md) |

### 10 · 🔍 How to observe it
- `adb logcat -s FirebaseMessaging FirebaseMessagingService` for token issuance and message receipt.
- `adb shell dumpsys deviceidle force-idle` to force Doze and prove your `normal` vs `high` behaviour, then `unforce`.
- Firebase console → Messaging → Reports: sends, deliveries and opens, split by platform.
- Send a test message from the console *and* from the HTTP v1 API — the console always sends a `notification` payload, so console-only testing hides the data-message path entirely.
- Log `intent.extras` in the launcher Activity's `onCreate` and `onNewIntent`, then tap the tray notification to confirm the combined-payload path. A fresh `adb shell am start` does not contain FCM's extras.

### 11 · 📚 References
- FCM overview: <https://firebase.google.com/docs/cloud-messaging>
- Architecture: <https://firebase.google.com/docs/cloud-messaging/fcm-architecture>
- Android client setup: <https://firebase.google.com/docs/cloud-messaging/android/get-started>
- Receiving messages (the state/payload table): <https://firebase.google.com/docs/cloud-messaging/android/receive-messages>
- Notification vs data messages: <https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type>
- Message priority and processing: <https://firebase.google.com/docs/cloud-messaging/android-message-priority>
- Managing addresses: <https://firebase.google.com/docs/cloud-messaging/manage-tokens>
- Moving from tokens to installation IDs: <https://firebase.google.com/docs/cloud-messaging/migrate/tokens-to-fids>
- `AndroidConfigV2` (preview): <https://firebase.google.com/docs/cloud-messaging/send/v2-api>
- Topics: <https://firebase.google.com/docs/cloud-messaging/topic-messaging>
- HTTP v1 `messages:send`: <https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages>
- `FirebaseMessagingService`: <https://firebase.google.com/docs/reference/android/com/google/firebase/messaging/FirebaseMessagingService>
- Notification runtime permission: <https://developer.android.com/develop/ui/compose/notifications/notification-permission>
- Doze and App Standby: <https://developer.android.com/training/monitoring-device-state/doze-standby>

---

## Remote Config

Part 1 used one switch with a careful default. Real apps have dozens, for different groups of users, and sometimes need a change to arrive in seconds. This section covers the three sets of values, the real-time listener and rollouts, and where Remote Config must not be used.

### 1 · In one line
Remote Config is a list of named values that you edit in the console and the app downloads (**fetch**) and starts to use (**activate**) in two separate steps. It is made for switching features on and off and for gradual rollouts. It is **not** for security, for deciding who has paid, or for anything the user has to wait for at launch.

### 2 · The problem it solves
Shipping a constant in an APK means changing it takes a release, a review, and a rollout that reaches everyone only weeks later. Every serious app therefore ends up building "a small config endpoint", then discovers it needs caching, defaults, offline behaviour, percentage targeting, per-country conditions and a rollback story. Remote Config is that system, already built, with Analytics-based targeting attached.

### 3 · Example
First the mistake that does the most harm, then a version you can ship. The second one follows the rule from step B3 and adds the listener.

🔴 **Broken** — the most damaging Remote Config mistake there is. `fetchAndActivate` has a **60-second default timeout**; `runBlocking` can therefore hold the main thread for up to a minute and trigger an ANR after only a few seconds.

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        runBlocking { Firebase.remoteConfig.fetchAndActivate().await() }  // up to 60 s on main
        startNormalAppFlow()
    }
}
```

🟢 **Fixed** — activate the template fetched on the previous run at a startup boundary, fetch the next one without blocking UI, and leave real-time updates pending until the app reaches a boundary where swapping the whole template is safe.

```kotlin
class RemoteFlags(
    private val config: FirebaseRemoteConfig,
    private val onTemplatePending: (Set<String>) -> Unit,
) {
    // Screens collect this. It is updated only when a template has been activated.
    private val _checkoutV2 = MutableStateFlow(false)
    val checkoutV2: StateFlow<Boolean> = _checkoutV2.asStateFlow()

    private fun republishFlags() {
        _checkoutV2.value = config.getBoolean("checkout_v2_enabled")
    }

    private var updateRegistration: ConfigUpdateListenerRegistration? = null

    fun initialise() {
        if (updateRegistration != null) return

        Tasks.whenAll(
            config.setDefaultsAsync(R.xml.remote_config_defaults),
            config.setConfigSettingsAsync(
                remoteConfigSettings {
                    // 12 h in production; zero in debug so QA is not blocked by the interval.
                    minimumFetchIntervalInSeconds = if (BuildConfig.DEBUG) 0 else 43_200
                    fetchTimeoutInSeconds = 15
                }
            ),
        ).onSuccessTask {
            config.activate() // Local: make the template fetched on the previous run active.
        }.onSuccessTask { _ ->
            republishFlags()   // also without a new template: the defaults are loaded now
            config.fetch() // Network: persist a template for a later safe activation boundary.
        } // Never block cold-start UI on the network fetch.

        updateRegistration = config.addOnConfigUpdateListener(object : ConfigUpdateListener {
            override fun onUpdate(configUpdate: ConfigUpdate) {
                // The SDK already fetched it. updatedKeys is advisory; activation is not selective.
                onTemplatePending(configUpdate.updatedKeys)
            }
            override fun onError(error: FirebaseRemoteConfigException) {
                // Real-time is best effort: the next cold-start fetch is the backstop.
            }
        })
    }

    // Call at navigation/foreground/startup — never halfway through a transaction.
    fun activatePendingAtSafeBoundary() {
        config.activate().addOnSuccessListener { activated ->
            if (activated) republishFlags()
        }
    }

    fun close() {
        updateRegistration?.remove()
        updateRegistration = null
    }
}
```

The one defensible reason to await a fetch is a first-run onboarding gate — and even then with an explicit short timeout and a default fallback, never `runBlocking` on the main thread.

### 4 · Why it was designed this way
The **fetch/activate split** is the key design decision and the one most teams misunderstand. If fetched values became live immediately, config could change under a user in the middle of a checkout — the price on screen would not match the price at submit. By separating "download the new template" from "start reading the new template", the app chooses a safe moment (next screen, next cold start, next foreground) to swap.

`minimumFetchInterval` exists for the server's benefit as much as yours: without it, an app with 50 million installs polling on every launch would overload the server all by itself. The default is 12 hours; a fetch inside that interval reuses the fetched cache without contacting the backend. Separate rapid-fetch throttling can fail with `FirebaseRemoteConfigFetchThrottledException`.

Real-time Remote Config was added because the polling model gave "hours" latency for an incident-response tool that needs "seconds".

### 5 · 🏗️ How it works internally
Three distinct value sets live in the SDK, and confusing them is the source of most bugs:

```mermaid
flowchart LR
  D[Defaults<br/>XML or map, in-APK] --> A[Active set<br/>what get* reads]
  S[Server template] -->|fetch, subject to<br/>minimumFetchInterval| F[Fetched set<br/>on disk, not yet visible]
  F -->|activate| A
  S -.->|real-time invalidation<br/>while foregrounded| RT[ConfigUpdateListener]
  RT -->|auto-fetch bypasses<br/>the interval| F
```

- **Defaults** — packaged in `R.xml.remote_config_defaults` or supplied as a map. Installing them is a local asynchronous task with no network dependency; they cover first run before activation and any key missing from the active template. Offline/throttled fetches retain existing active values.
- **Fetched** — persisted on disk after a successful fetch, invisible to `getString`/`getBoolean` until activated.
- **Active** — what the getters read. `FirebaseRemoteConfigValue.getSource()` returns `VALUE_SOURCE_REMOTE`, `VALUE_SOURCE_DEFAULT` or `VALUE_SOURCE_STATIC`, which is how you tell "the server said false" from "we never got an answer".

`fetchAndActivate()` is a convenience that does both, and returns `true` if newly fetched values were activated.

**Targeting.** Conditions evaluate on the server against app version, platform, language, country, Analytics audiences, user properties, and a percentage bucket derived from a stable per-installation randomised id — so the same install stays in the same bucket across fetches, which is what makes percentage rollouts monotonic instead of flickering.

**Real-time.** `addOnConfigUpdateListener` opens a long-lived HTTP connection while the app is foregrounded. On a template publish the server pushes an invalidation; the SDK fetches immediately, bypassing `minimumFetchInterval`, and hands you a `ConfigUpdate` with `updatedKeys`. You still call `activate()` — and it activates the **whole fetched template**, not only those keys.

**A/B Testing** is Remote Config plus Analytics. The conditions decide who may take part, and a hash of the experiment's id and the Firebase installation id decides the variant. Analytics stores the membership as a user property (`firebase_exp_<id>`), an optional *activation event* limits who is counted, and the goal is an Analytics metric. This is why A/B Testing silently produces nothing if Analytics collection is disabled. [Chapter 31](31-ab-testing-and-experimentation.md) follows one experiment from the idea to the decision and starts the statistics from nothing. Its [Firebase section](31-ab-testing-and-experimentation.md#6--firebase-ab-testing-and-other-tools) has the console steps and the limits, says how a Firebase test differs from one that counts orders on your own server, and explains the traps in reading the p-value.

### 6 · ⚠️ Caveats & gotchas
- 🔴 **Never** gate security, entitlement or paid access on Remote Config. The values arrive at a client you do not control, and a modified client reads whatever it likes.
- A first run begins from packaged/static values and may switch to remote values if fetch and activation complete. Defaults must therefore be shippable, but a successful first fetch is not forbidden from affecting that session.
- With the minimum interval set to zero, a QA device that fetches aggressively can still be throttled per app instance; handle `FirebaseRemoteConfigFetchThrottledException` and keep serving active/default values.
- N boolean flags means 2ⁿ reachable configurations. Nobody tests 2ⁿ. Keep flags few, short-lived, and owned.
- Real-time updates only arrive while the app is foregrounded and connected — treat them as an accelerator, not a delivery guarantee.
- Activating mid-session can change UI under the user's finger, and activation is template-wide. Treat `updatedKeys` as a hint, not permission to selectively activate one key; choose a boundary safe for the whole template.
- Flags that outlive their rollout become permanent branching complexity. Give every flag an owner and an expiry date at creation.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Publishing a template updates clients immediately." | Only foregrounded clients with a real-time listener see it quickly. Everyone else waits for their next fetch *and* activate. |
| "`fetch()` makes the values live." | It only downloads them. Nothing changes until `activate()`. |
| "Percentage rollout is random per fetch." | It is a stable hash of a per-installation id, so an install stays in its bucket. |
| "A kill switch in Remote Config protects users." | It reduces blast radius for cooperating clients. It stops nobody who has modified the app. |
| "Defaults are only for offline." | They cover first run before activation and keys absent from the active template. A failed or throttled fetch does not erase an already-active remote value. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Latency | Real-time listener delivers in seconds while foregrounded | Backgrounded/offline clients can be hours or days stale |
| Cost | Free at app scale | Encourages flag sprawl, which has a real complexity cost |
| Targeting | Conditions, percentages, Analytics audiences, personalisation | Targeting logic lives in a console, outside code review and version control |
| Safety | Fetch/activate split prevents mid-flow changes | Only if you actually use it instead of `fetchAndActivate` everywhere |
| Testing | Defaults make offline behaviour deterministic | Combination testing is on you; the console offers none |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Feature flags, kill switches, tunables (timeouts, page sizes) | Authorisation, entitlements, pricing that must be trusted | Server-side entitlement; see [Play Billing](#play-billing) |
| Staged rollouts and A/B tests | Blocking cold start on a fetch | Local defaults + async fetch |
| Incident response (disable a broken feature) | Delivering large payloads or content | Your CDN/API; the template is not a content store |
| Per-country / per-version behaviour | Long-lived permanent branching | Delete the flag and the dead branch |

### 10 · 🔍 How to observe it
- `FirebaseRemoteConfig.getValue(key).getSource()` — proves whether a value came from the server or a default. Surface it in a debug screen.
- `config.info.lastFetchStatus` and `fetchTimeMillis` for the last fetch outcome and age.
- `adb logcat -s FirebaseRemoteConfig` for fetch, throttle and activation events.
- Firebase console → Remote Config → *Change history*: which template version is live and what changed. Compare with <https://status.firebase.google.com/> during an incident.

### 11 · 📚 References
- Remote Config overview: <https://firebase.google.com/docs/remote-config>
- Get started on Android: <https://firebase.google.com/docs/remote-config/get-started?platform=android>
- Loading strategies (fetch/activate patterns): <https://firebase.google.com/docs/remote-config/loading>
- Parameters, conditions and personalisation: <https://firebase.google.com/docs/remote-config/parameters>
- Real-time Remote Config: <https://firebase.google.com/docs/remote-config/android/real-time>
- A/B Testing: <https://firebase.google.com/docs/ab-testing> · in this guide: [31 · A/B Testing & Experimentation](31-ab-testing-and-experimentation.md)

---

## Exercises

These use Parcel from the opening. The first three need only thinking.

**1.** A tester reports: "With the app open, tapping the notification opens the right parcel. With the app closed, the notification appears, but a tap opens the start screen." The server sends `notification` *and* `data`. Explain both halves, and give two different repairs.

<details>
<summary>Answer</summary>

With the app open, `onMessageReceived` runs, and your own code builds a notification whose tap opens the parcel. With the app closed, Google's code shows the notification from the `notification` block. A tap starts your launcher Activity, and the `data` values arrive as extras of its Intent, where nobody looks.

Repair one: read the extras in the launcher Activity, in `onCreate` and in `onNewIntent`, and go to the parcel. Repair two: send `data` only and always build the notification yourself. The first shows the text even if your code cannot run in time. The second gives you full control and makes both cases the same.

</details>

**2.** Asha signs out on a shared tablet and Ravi signs in. That evening the tablet shows "Asha, your parcel is here". What was forgotten? Name the place where the repair belongs, and what happens if the tablet is offline at the moment of signing out.

<details>
<summary>Answer</summary>

The address belongs to the *installation*, not to the person. The server still has "Asha → this tablet". Signing out must remove that pair on the server, and signing in must store "Ravi → this tablet".

Offline, the removal cannot be sent. So the server should allow only one user per address: when Ravi's registration arrives, it replaces Asha's. The app can also stop delivery on its side with `FirebaseMessaging.getInstance().unregister()`, and put the user's id into `data`, so that the receiving code ignores a message that is not for the person signed in.

</details>

**3.** The team wants to turn on "Express checkout" for 10% of users with Remote Config, then 50%, then all. During the first day the crash rate rises for those 10%. They set the value back to `false`. How long until the crashes stop, for whom do they not stop, and what would you have prepared?

<details>
<summary>Answer</summary>

Without a real-time listener, an app fetches again after up to 12 hours, and uses the value only once it activates it, perhaps at the start after that. Someone who opens the app once a day may meet the broken checkout again tomorrow. With a listener, apps on the screen get the change within seconds; the others when they are next opened and fetch.

It does not stop for phones that cannot reach Firebase and still hold the activated `true`, nor for a crash that happens at launch *before* the new value is fetched and activated.

Prepare: a real-time listener, a value the server checks as well (if express checkout is off, its endpoint refuses politely), and a rule in the app such as "after two crashes at start, use the defaults".

</details>

**4.** Which of these belong in Remote Config, and why? (a) the text of a banner about a strike at the post office, (b) the key for a paid address-lookup service, (c) the delivery fee shown at the checkout, (d) the lowest app version that still works with your server, (e) the e-mail addresses of the administrators.

<details>
<summary>Answer</summary>

(a) Yes. It changes quickly, and if it is missing nothing breaks. (d) Yes, to show a friendly "please update" screen early. The server must still refuse old versions itself, since a phone may hold an old value.

(b) No. Every value reaches every phone, where anyone can read it. The app should call your server, which holds the key. (e) No, for the same reason, and worse: such a list invites people to attack those accounts. Who is an administrator is decided on the server.

(c) At most as a hint. The fee that is charged has to come from the server with the order, or a user with an old value, or a changed app, pays the wrong amount. If the server sends the price anyway, a second source in Remote Config only creates a chance to disagree.

</details>

**5.** Try part A yourself with a test project. Then switch the phone to flight mode, send two messages with `"ttl": "60s"` and `"ttl": "3600s"`, wait two minutes, and switch flight mode off. Which one arrives?

<details>
<summary>What to expect</summary>

Only the second. FCM drops the first after 60 seconds, because the phone was not reachable in that time. The server got a success answer for both, since "success" from FCM means *accepted for delivery* and not *delivered*. If you need to know that a user has seen something, the app has to tell your server.

</details>

---

## Firebase Analytics and GA4

You switched a feature on for 10% of users. Do they finish more orders than the others? A crash report cannot tell you, because nothing crashed. Analytics counts what users do, and its hardest part is not the code but agreeing on names.

### 1 · In one line
The app reports named **events** (`checkout_started`) with a few **parameters** (`item_count = 3`), and Google shows how many users did what. There are limits, such as 500 different event names per app installation and 25 properties per user, and one misspelt name splits a report in two. So put one small class of your own between your screens and the library, and let the compiler check the names. (**GA4** is the name of the current version of Google Analytics.)

### 2 · The problem it solves
Product questions ("did the new checkout increase conversion?") cannot be answered from crash rates or server logs alone, because the interesting failures are the ones where nothing breaks and the user leaves anyway. Firebase Analytics gives a free, app-shaped event pipeline with retention, funnels, audiences and BigQuery export — the thing teams used to build badly in-house with a `/track` endpoint and no schema.

### 3 · Example
🔴 **Broken** — stringly-typed calls scattered through UI code. Nothing prevents `"checkout_start"` in one screen and `"checkoutStarted"` in another; both count as distinct names on instances that emit them and neither is comparable.

```kotlin
@Composable
fun CheckoutButton(cart: Cart) {
    Button(onClick = {
        Firebase.analytics.logEvent("checkout_start") {      // typo'd variants proliferate
            param("value", cart.totalMinor.toString())        // string where a number is meant
        }
        navigateToCheckout()
    }) { Text("Checkout") }
}
```

🟢 **Fixed** — one sealed taxonomy, one adapter, one place to enforce naming. Tests assert the wire format; the vendor is swappable.

```kotlin
sealed interface AppEvent {
    val name: String
    fun params(): Bundle
}

data class CheckoutStarted(
    val cartValueMinor: Long,
    val itemCount: Int,
    val paymentMethod: PaymentMethod,
) : AppEvent {
    override val name: String = "checkout_started"
    override fun params(): Bundle = bundleOf(
        "cart_value_minor" to cartValueMinor,   // integer, so BigQuery can SUM it
        "item_count" to itemCount,
        "payment_method" to paymentMethod.wireName,
    )
}

interface Analytics {
    fun track(event: AppEvent)
    fun setUser(id: String?)
}

class FirebaseAnalyticsAdapter(
    private val delegate: FirebaseAnalytics,
) : Analytics {
    override fun track(event: AppEvent) = delegate.logEvent(event.name, event.params())
    override fun setUser(id: String?) = delegate.setUserId(id)
}

// Tests use a recording fake; no Firebase, no Robolectric, no network.
class RecordingAnalytics : Analytics {
    val events = mutableListOf<AppEvent>()
    override fun track(event: AppEvent) { events += event }
    override fun setUser(id: String?) = Unit
}
```

### 4 · Why it was designed this way
GA4 unified web and app under one event model — everything is an event with up to 25 parameters, and there is no separate "screen view" primitive with different semantics. The consequences you feel:

- Events are **batched and uploaded on the SDK's own schedule** (roughly hourly, sooner when the app backgrounds), because per-event uploads would wreck battery and radio state. This is why Analytics is not a transport for anything the app needs back.
- The app-stream limit is 500 distinctly named events **per app user/app instance**. Different instances can emit different names, so a property can show more than 500 overall; typoed names are still costly because they fragment reports and can exhaust an individual instance's limit.
- Consent Mode exists because the same SDK ships to jurisdictions with incompatible legal defaults.

### 5 · 🏗️ How it works internally
- **Event logging & batching.** `FirebaseAnalytics.logEvent(name, bundle)` validates the name and parameters, writes the event into a local store with the current session id and user properties attached, and returns. A background upload worker batches events and ships them when the network and app state allow. `setUserId`/`setUserProperty` do not send anything on their own; they change what is attached to subsequent events.
- **Automatically collected events** you get without writing code include `first_open`, `session_start`, `user_engagement`, `screen_view`, `app_update`, `app_remove`, `app_exception` and in-app purchase events. Automatic events do **not** consume your 500 custom event types.
- **Screen tracking** is automatic for `Activity` transitions via `ActivityLifecycleCallbacks`. It is *not* automatic for Compose destinations or fragment-per-screen apps — a single-Activity Compose app reports one screen forever unless you log `screen_view` yourself with `SCREEN_NAME` and `SCREEN_CLASS`.
- **Limits that bite.** 500 distinct event names per app user/app instance; 25 custom user properties per project; 25 parameters per event; name and value lengths are capped (event and parameter names in the tens of characters, parameter values around 100). 🟡 The exact character counts differ slightly between GA4 property types — check the GA4 limits page before designing a schema close to the edge.
- **Advertising id.** An app that **targets API 33+** must declare `com.google.android.gms.permission.AD_ID` to read the advertising id. `firebase-analytics` declares it for you through manifest merging. If your app must not collect it — children's apps, or a Data safety declaration you do not want to make — remove it explicitly:

```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove" />
```

**DebugView** bypasses batching for one device: `adb shell setprop debug.firebase.analytics.app <your.package>`, and `adb shell setprop debug.firebase.analytics.app .none.` to stop. Events then stream to the console within seconds.

**BigQuery export** is the only view of raw, unsampled, unaggregated events (`events_YYYYMMDD` tables, plus streaming intraday). Anything that matters commercially should be answered there, not from a console card.

### 6 · ⚠️ Caveats & gotchas
- Never log PII or free-text into parameters. "Search query" is a classic accidental PII leak, and Analytics needs an explicit deletion/export path rather than automatically joining your application database's.
- Dynamic event names (`"view_$screenId"`) can exhaust an app instance's 500-name limit and make property-wide reports unusable.
- `setUserId` is a *cross-device analytics key*, not an authentication fact and not a device identifier. Setting it to an email address is a policy violation.
- Console reports are processed and aggregated, and can apply sampling, thresholding or cardinality limits; BigQuery is the event-level reference. Small discrepancies are therefore expected.
- Analytics delivery is best-effort and delayed. If a business decision depends on an event arriving, that event belongs on your own backend as well.
- Compose apps need explicit `screen_view` logging; the automatic Activity-based tracking sees one screen.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Analytics is real time." | It is batched, roughly hourly. DebugView and the realtime card are deliberate exceptions with reduced fidelity. |
| "500 events is a permanent project-wide pool." | It is enforced per app user/app instance, not as 500 lifetime slots for the whole property. Governance still matters because inconsistent names fragment analysis. |
| "Adding a parameter is free." | Parameter cardinality drives BigQuery cost and reporting usability; high-cardinality parameters are effectively unusable in the console. |
| "Consent Mode is a checkbox." | It changes which signals are sent and how modelling works; it must be wired to your actual consent state, not hardcoded. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Cost | Event collection is free; audiences and Remote Config targeting come with it | BigQuery storage/query is billed and grows with parameter cardinality |
| Integration | Feeds Remote Config conditions, A/B Testing and Crashlytics breadcrumbs for free | Deeply couples product analytics to one vendor unless you abstract it |
| Schema | Enforced ceilings discourage unbounded per-instance growth | Different names still fragment reports across versions and instances |
| Latency | Batching is battery-friendly | Unusable for anything operational |
| Debuggability | DebugView is genuinely good | Requires an adb command most engineers do not know exists |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Product funnels, retention, audiences | Operational/monitoring events | Your backend telemetry, or [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) |
| Feeding Remote Config conditions and A/B Testing | Anything the app must read back | Remote Config, or your own API |
| Attribution and cohort analysis | Storing user-identifying values in parameters | An opaque internal id containing no PII, or nothing |
| Serious analysis via BigQuery | Making revenue decisions from console cards | BigQuery export on raw events |

### 10 · 🔍 How to observe it
- `adb shell setprop debug.firebase.analytics.app <package>` then watch DebugView; `.none.` to disable.
- `adb shell setprop log.tag.FA VERBOSE` and `adb shell setprop log.tag.FA-SVC VERBOSE`, then `adb logcat -v time -s FA FA-SVC` for local SDK-level event logging.
- BigQuery: ``SELECT event_name, COUNT(*) FROM `<project>.analytics_<property id>.events_*` WHERE _TABLE_SUFFIX >= '20261201' GROUP BY 1 ORDER BY 2 DESC`` (the date limits how many days are read, and billed) to find taxonomy drift and near-duplicate names.
- A unit test over your `AppEvent` taxonomy that asserts every name matches `^[a-z][a-z0-9_]{0,39}$` and is unique.

### 11 · 📚 References
- Get started with Analytics: <https://firebase.google.com/docs/analytics/android/get-started>
- Events reference: <https://firebase.google.com/docs/analytics/android/events>
- User properties: <https://firebase.google.com/docs/analytics/android/user-properties>
- DebugView: <https://firebase.google.com/docs/analytics/debugview>
- Configure data collection and consent: <https://firebase.google.com/docs/analytics/android/configure-data-collection>
- GA4 limits: <https://support.google.com/analytics/answer/9267744>
- Advertising ID permission when targeting API 33+: <https://developer.android.com/identity/ad-id>

---

## Crashlytics

Numbers say that something is wrong. When the app crashes, you want to know where, on which phones, and what the user did just before.

### 1 · In one line
Crashlytics collects crashes from your users' phones and groups those with the same cause. Release builds have shortened names, so it can only show readable reports if your build uploads the file that translates them back (the **mapping file**). For C++ code the same role is played by **symbol files**. It can also record errors that you caught, called **non-fatals**.

> Stack decoding, ANR analysis, `ApplicationExitInfo` and the wider observability strategy live in [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md). This section covers only what is specific to the Firebase product.

### 2 · The problem it solves
Play Vitals tells you *that* your crash rate crossed the bad-behaviour threshold, aggregated per day, with no product context. It cannot tell you which cart, which feature flag, which A/B variant, or what the user did in the ten seconds before. Crashlytics closes that gap by attaching app-defined breadcrumbs and keys to each report and grouping by root cause rather than by exception message.

### 3 · Example
The first class adds context to later crash reports: the last screen, the checkout stage. The two functions after it show when to report a caught error. Not each time the train enters a tunnel, but when the app has given up and the user sees a failure.

```kotlin
// Custom keys are low-cardinality dimensions you can filter on. They are NOT a dump file.
class CrashContext(private val crashlytics: FirebaseCrashlytics) {

    fun onScreenEntered(route: String) {
        crashlytics.setCustomKey("last_route", route)      // dimension: filterable
        crashlytics.log("enter:$route")                    // breadcrumb: ordered, capped buffer
    }

    fun onCheckoutFailed(stage: CheckoutStage, cause: Throwable) {
        crashlytics.setCustomKey("checkout_stage", stage.wireName)
        // Non-fatal: a real user outcome failed, but the process survived.
        crashlytics.recordException(cause)
    }
}

// 🔴 Wrong: this makes every transient network blip a "non-fatal", burying real defects.
suspend fun loadFeed(): Feed = try {
    api.feed()
} catch (e: IOException) {
    FirebaseCrashlytics.getInstance().recordException(e)   // fires on every subway tunnel
    Feed.EMPTY
}

// 🟢 Right: record only when the retry policy has given up and the user sees a failure.
suspend fun loadFeedOrFail(): Feed = retry(times = 3) { api.feed() }
    .onFailure { FirebaseCrashlytics.getInstance().recordException(it) }
    .getOrDefault(Feed.EMPTY)
```

```kotlin
// build.gradle.kts — make symbolication a build guarantee, not a CI convention.
import com.google.firebase.crashlytics.buildtools.gradle.CrashlyticsExtension

android {
    buildTypes {
        getByName("release") {
            isMinifyEnabled = true
            ndk { debugSymbolLevel = "FULL" }

            configure<CrashlyticsExtension> {
                mappingFileUploadEnabled = true
                nativeSymbolUploadEnabled = true
            }
        }
    }
}
```

For standard CMake/`ndkBuild` layouts the plugin finds unstripped libraries itself. Set `unstrippedNativeLibsDir` only for custom or third-party native-library locations, and run `assembleRelease` plus `uploadCrashlyticsSymbolFileRelease` in the release pipeline.

### 4 · Why it was designed this way
A crash reporter has one hard constraint: **the process is dying while it works.** So the design is deliberately minimal at crash time and does everything expensive later.

| Constraint | Design response |
|---|---|
| Cannot allocate freely or do network I/O in a dying process | Write a compact session file to disk; upload on the *next* launch |
| Native crashes destroy the JVM | A separate signal-handling layer writes native crash data independently |
| Symbols are build artifacts, not runtime state | Mapping and symbol upload are Gradle tasks, decoupled from the SDK |
| Consent may forbid collection | A runtime toggle that persists across process death |

### 5 · 🏗️ How it works internally
On initialisation the SDK installs its own `Thread.UncaughtExceptionHandler`, **chaining** to whatever handler was already installed — which is why Crashlytics coexists with a second reporter, and why installing your own handler *after* Crashlytics can swallow reports if you fail to delegate.

At crash time it writes the stack, thread dump, custom keys, the rolling log buffer and device state to a session file. A dying process cannot count on sending it. On the next process start the SDK finds unsent sessions and uploads them — so a device that crashes and is never opened again may report nothing, and your first-launch crash rate is systematically slightly under-reported.

Adding `firebase-crashlytics-ndk` installs native signal handlers (SIGSEGV, SIGABRT, SIGBUS…) that capture native stack state to disk from a constrained signal context; the base `firebase-crashlytics` artifact alone does not capture NDK crashes.

**Symbolication is entirely separate from capture.** Two independent pipelines:

| Artifact | Produced by | Uploaded by | Failure symptom |
|---|---|---|---|
| R8 mapping file | R8/minification | Crashlytics Gradle plugin; `mappingFileUploadEnabled` in the per-variant `CrashlyticsExtension` controls it | Obfuscated JVM frames (`a.b.c()`) |
| Native debug symbols | NDK build, unstripped `.so` | `nativeSymbolUploadEnabled = true` plus the `uploadCrashlyticsSymbolFile<Variant>` task | Native frames shown as raw addresses |

Miss either one and the report arrives, is grouped, counted — and is useless.

### 6 · ⚠️ Caveats & gotchas
- Reports upload on the *next* launch. Uninstall-after-crash is invisible, and so is a crash during a forced update.
- Custom keys are bounded in count and value length; they are dimensions. Dumping a JSON blob into one is a 🔴 anti-pattern that also risks logging PII.
- Non-fatal spam is the most common way teams destroy their own signal. Every `recordException` should correspond to a user-visible failure.
- `setCrashlyticsCollectionEnabled(false)` must be honoured *before* a crash, not after — combine it with the manifest default-off flag if consent is required.
- Crashlytics groups by stack signature; a change in inlining or R8 configuration can split one issue into several between releases.
- ANRs are surfaced from `ApplicationExitInfo` on Android 11+, so ANR coverage and crash coverage have different device populations.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Crashlytics and Play Vitals should agree." | They measure different populations — Vitals covers all Play installs including sessions with no SDK init; Crashlytics covers sessions where the SDK started. Disagreement is expected. |
| "Uploading mapping is automatic." | It is automatic *if* the plugin is applied, the flag is on and the task ran in the same build that produced the artifact. All three fail independently. |
| "`recordException` catches crashes." | It records a handled exception. Uncaught crashes are captured by the installed handler, with no call from you. |
| "Adding a second crash reporter is fine." | Only if every handler in the chain delegates. Whoever fails to call the previous handler wins, and the others get nothing. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Cost | Free at any volume | Data lives in Google's estate; deletion/export is on their terms |
| Coverage | JVM + NDK + ANR (API 30+) | Nothing before SDK init; nothing if the app is never reopened |
| Context | Keys, logs, user id, breadcrumbs from Analytics | Bounded; deliberately not a heap dump |
| Build cost | Plugin only touches release-ish variants | Symbol upload adds minutes to release builds and needs CI credentials |
| Alerting | Velocity and regression alerts out of the box | Thresholds are coarse; real SLOs need your own pipeline |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Default crash reporting for consumer apps | As the single source of release-health truth | Cross-check with Play Vitals |
| `recordException` for terminal user-facing failures | `recordException` in retry loops | Metric counters on your backend |
| Custom keys for release/flag/variant dimensions | Custom keys as an event log | `log()` breadcrumbs, or real analytics |
| NDK reporting for apps with native code | Enabling NDK reporting without symbol upload | Fix the upload first; the reports are worthless otherwise |

### 10 · 🔍 How to observe it
- Force a test crash behind a debug-only entry point and confirm it appears **after** a relaunch.
- Crashlytics console → the issue's *Deobfuscation* banner tells you whether the mapping file was found for that exact version code.
- `./gradlew :app:uploadCrashlyticsMappingFileRelease --info` to see whether the task actually ran and what it uploaded.
- `adb logcat -s FirebaseCrashlytics` during startup to confirm initialisation and pending-session upload.

### 11 · 📚 References
- Get started: <https://firebase.google.com/docs/crashlytics/get-started?platform=android>
- NDK reports: <https://firebase.google.com/docs/crashlytics/android/get-started-ndk>
- Customise reports (keys, logs, non-fatals): <https://firebase.google.com/docs/crashlytics/customize-crash-reports>
- Play Vitals for comparison: <https://developer.android.com/topic/performance/vitals>
- Vitals crash-rate thresholds: <https://developer.android.com/topic/performance/vitals/crash>

---

## Firebase Performance Monitoring

The app does not crash, and users still leave because the checkout is slow, on phones and networks that you do not have on your desk.

### 1 · In one line
Performance Monitoring measures durations on a sample of real users' phones: the start of the app, screens, network calls and sections you mark. It tells you *that* something became slower and for whom. It does not tell you why. Its Gradle plugin rewrites code during the build, which takes time, so leave it off in debug builds.

### 2 · The problem it solves
Macrobenchmark measures a device you chose, on a network you control, in a state you set up. It cannot tell you that your checkout screen takes 4 seconds on a mid-tier device in Jakarta on a saturated 3G cell. Field measurement is the only way to see the distribution you actually ship into — and the only way to notice that a change hurt the slowest tenth of your users while the median stayed the same. (The **median**, or P50, is the value that half of the users stay below; for P90 it is 90%.)

### 3 · Example
```kotlin
// A custom trace around a business-meaningful span, with bounded names and attributes.
class CheckoutTracer(private val performance: FirebasePerformance) {

    suspend fun <T> traceSubmit(
        paymentMethod: PaymentMethod,
        block: suspend () -> T,
    ): T {
        val trace = performance.newTrace("checkout_submit")   // constant name: aggregatable
        trace.putAttribute("payment_method", paymentMethod.wireName)  // low cardinality
        trace.start()
        return try {
            block().also { trace.incrementMetric("success", 1) }
        } catch (e: CancellationException) {
            throw e
        } catch (e: Throwable) {
            trace.incrementMetric("failure", 1)
            throw e
        } finally {
            trace.stop()   // stop() in finally, or a cancelled coroutine leaks the trace
        }
    }
}

// 🔴 Wrong: a per-user or per-entity trace name creates unbounded trace cardinality and
// makes every trace a sample size of one.
val trace = performance.newTrace("checkout_${order.id}")
```

```kotlin
// HttpMetric for a transport the plugin cannot rewrite.
val metric = Firebase.performance.newHttpMetric(url.toString(), FirebasePerformance.HttpMethod.POST)
metric.start()
try {
    val response = customTransport.send(request)
    metric.setHttpResponseCode(response.code)
    metric.setResponsePayloadSize(response.bodyLength.toLong())
} finally {
    metric.stop()
}
```

### 4 · Why it was designed this way
Sampling is the central trade-off. Instrumenting every session of every user would cost battery, bandwidth and backend storage in proportion to your daily active users (**DAU**), so Firebase samples sessions. That single decision explains most of the product's limitations: rare events are invisible, per-user debugging is impossible, and the numbers are distributions rather than facts about any individual.

HTTP/S and `@AddTrace` instrumentation is done at **build time** rather than by a runtime agent. App-start, foreground/background and screen-rendering traces come from the runtime SDK. The bytecode cost lands on your build instead of your users, which is the right side to put it on, but it is not free.

### 5 · 🏗️ How it works internally
Performance Monitoring has two collection paths:

| Trace | Source | What it measures |
|---|---|---|
| `_app_start` | Runtime SDK/provider | Process start until the first `Activity` reaches `onResume` — this is why it captures Firebase's own provider init |
| Screen traces | Runtime SDK | Per-`Activity` slow frames and frozen frames while the screen is displayed |
| Network request traces | Gradle bytecode instrumentation | Response time, payload size and response code for supported HTTP clients |
| `@AddTrace` methods | Gradle bytecode instrumentation | Entry-to-exit duration for annotated methods |

Custom measurement uses two runtime types:

- `Trace` — a named span with `putMetric`/`incrementMetric` counters and `putAttribute` string dimensions (at most **five** custom attributes per trace).
- `HttpMetric` — manual network timing for clients the plugin cannot instrument (gRPC, Ktor's CIO engine, custom transports).

Collected data is aggregated per app version, country, device class, radio type and OS version. The console can show sampled session timelines, but exposes no user identity and cannot retrieve a named user's session.

**The build cost.** Bytecode rewriting runs over the whole app plus dependencies on every non-incremental build. On large multi-module projects this is measured in tens of seconds to minutes. The standard mitigation is to disable instrumentation for specific local/debug variants:

```kotlin
// build.gradle.kts
import com.google.firebase.perf.plugin.FirebasePerfExtension

android {
    buildTypes {
        getByName("debug") {
            configure<FirebasePerfExtension> {
                setInstrumentationEnabled(false)
            }
        }
    }
}
```

The project property `firebasePerformanceInstrumentationEnabled=false` disables instrumentation for **all** variants, not just debug. Keep runtime collection off in debug via `firebase_performance_collection_enabled` so local runs never pollute production percentiles.

### 6 · ⚠️ Caveats & gotchas
- The automatic `_app_start` trace ends at the first `onResume`, which for many apps is a splash screen — it is not "time to usable content". Add your own trace for that.
- Dynamic trace names destroy aggregation and are the single most common misuse.
- Sampling means a P99 problem affecting 0.1% of sessions may simply not appear. Absence of a spike is not evidence of absence.
- `trace.stop()` must run in `finally`; otherwise coroutine cancellation can leave the trace open until the process dies.
- Measuring a debuggable build gives numbers that are wrong in both directions (no R8, but also JIT/profile differences). Compare release-like builds only.
- Network traces only cover clients the plugin recognises; a custom engine silently reports nothing, which reads as "no network problems".

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Performance Monitoring replaces Macrobenchmark." | Field trends versus controlled measurement. Field tells you *whether*, benchmarks and Perfetto tell you *why*. |
| "The plugin only affects release builds." | By default it instruments every variant, including debug, and taxes every build. |
| "Traces let me debug a named user." | Sampled anonymous session timelines exist, but there is no user lookup or guarantee that the affected session was collected. |
| "Adding traces is free at runtime." | Each trace allocates and does work at start/stop. Hundreds of fine-grained traces on a hot path are measurable. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Signal | Real devices, real networks, real distributions | Sampled; rare and per-user issues invisible |
| Setup | Automatic app-start, screen and network traces with zero code | Automatic traces rarely match product-meaningful boundaries |
| Build | Instrumentation is compile-time, so runtime overhead is small | Adds real minutes to build times unless disabled per variant |
| Cost | Free | Data resolution and retention are fixed by the product |
| Diagnosis | Good at "when did this regress" | Cannot answer "which function"; you still need Perfetto |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Detecting field regressions across releases | Root-causing a specific jank frame | Perfetto / systrace — see [14 · Performance & Memory](14-performance-and-memory.md) |
| Comparing device tiers and countries | Proving a fix works before release | Macrobenchmark in CI |
| Custom traces around business flows | Traces named after ids or user input | Constant names with low-cardinality attributes |
| Network timing for unsupported clients | Duplicating traces you already emit to your own APM | One system of record |

### 10 · 🔍 How to observe it
- Enable local logging with the `firebase_performance_logcat_enabled` manifest flag, then `adb logcat -s FirebasePerformance` to see traces as they are recorded.
- Firebase console → Performance → compare percentile bands across app versions, not just means.
- `./gradlew :app:assembleRelease --profile` with and without `firebasePerformanceInstrumentationEnabled` to quantify the plugin's build tax.
- Cross-check `_app_start` against a Macrobenchmark `startup` measurement on the same version.

### 11 · 📚 References
- Performance Monitoring overview: <https://firebase.google.com/docs/perf-mon>
- Get started on Android: <https://firebase.google.com/docs/perf-mon/get-started-android>
- Custom code traces: <https://firebase.google.com/docs/perf-mon/custom-code-traces?platform=android>
- Disabling the SDK and instrumentation: <https://firebase.google.com/docs/perf-mon/disable-sdk?platform=android>
- Troubleshooting: <https://firebase.google.com/docs/perf-mon/troubleshooting?platform=android>
- Macrobenchmark: <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>

---

## Firebase Auth

The address of an installation is not a person. To show Asha *her* parcels on any phone, someone has to establish that this is Asha. The next section, Firestore, builds on the answer.

### 1 · In one line
Firebase Auth signs users in and gives your app an **ID token**, a short text signed by Google that says who the user is and is valid for about an hour. Your server and Firebase's security rules check that signature. The `FirebaseUser` object in your app is only a convenience and proves nothing to anyone else.

> Passkeys, Credential Manager, biometric gating and the wider identity design live in [23 · Authentication & Identity](23-authentication-and-identity.md). This section covers the Firebase-specific mechanics.

### 2 · The problem it solves
Implementing sign-in properly means password hashing, email verification, phone OTP delivery, OAuth flows with half a dozen identity providers, token refresh, session revocation and account recovery. Almost none of that is product differentiation, and most of it is a security incident when done badly. Firebase Auth provides it as a managed service that also plugs straight into Firestore/Storage rules through `request.auth`.

### 3 · Example
Three everyday tasks. Send the token (and never the bare user id) with each call to your server. Fetch a fresh token after the server has given the user a new role. And turn a guest who has been trying the app into a real account without losing his data.

```kotlin
class SessionRepository(
    private val auth: FirebaseAuth,
    private val pendingMerges: MergeQueue,      // your class: keeps the merge until it succeeds
) {
    // Attach the current valid, verifiable token to every backend call. Never send the UID.
    suspend fun authorisedHeader(): String {
        val user = auth.currentUser ?: throw NotSignedIn()
        val token = user.getIdToken(false).await().token ?: throw NotSignedIn()
        return "Bearer $token"
    }

    // After the backend grants a role, the claim is not in the client's token yet.
    suspend fun refreshAfterClaimChange() {
        auth.currentUser?.getIdToken(true)?.await()   // force refresh, do not wait an hour
    }

    // Upgrade an anonymous user in place where possible: same UID, existing data survives.
    suspend fun upgradeAnonymous(googleIdToken: String): Result<FirebaseUser> {
        val anonymous = auth.currentUser
        require(anonymous?.isAnonymous == true) { "Not an anonymous session" }
        val guestIdToken = anonymous.getIdToken(false).await().token ?: throw NotSignedIn()
        val credential = GoogleAuthProvider.getCredential(googleIdToken, null)
        return try {
            val user = try {
                anonymous.linkWithCredential(credential).await().user!!
            } catch (e: FirebaseAuthUserCollisionException) {
                // The Google account already has a Firebase user. We kept proof of the guest
                // session above. The request is sent as the new user (authorisedHeader()), so the
                // server reads both UIDs from tokens and trusts neither from a parameter.
                val existing = auth.signInWithCredential(e.updatedCredential ?: credential).await().user!!
                // Retried by WorkManager if it fails. The guest token is a credential: store it
                // encrypted and outside backup (chapter 18), never in WorkManager's input data.
                pendingMerges.enqueue(guestIdToken)
                existing
            }
            Result.success(user)
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

If the merge fails after signing in, the user is signed in but his guest data is not there yet, so tell him that it is on its way. The guest's ID token is valid for about an hour, so the server should accept the merge request at once and do the copying later.

🔴 The failure this guards against: `api.sync(userId = auth.currentUser!!.uid)`. A client-supplied UID is an attacker-supplied UID. The backend must derive identity from the verified token, never from a parameter.

### 4 · Why it was designed this way
The architecture is deliberately **token-based, not session-based**, because the client talks to Google's data backends directly. There is no server of yours in the middle to hold a session, so the credential has to be a self-contained, signature-verifiable, short-lived bearer token that Firestore's rule engine can validate without a round trip to your infrastructure.

That forces two properties: ID tokens expire in about an hour (limiting the damage from theft), and a long-lived refresh token stored on the device silently mints new ones. Revocation is not encoded into an already-issued JWT: rules and ordinary verification can accept it until expiry, while a sensitive backend can opt into the Admin SDK's revoked-token check.

### 5 · 🏗️ How it works internally
- **ID token & refresh token lifecycle.** Sign-in with any provider exchanges a provider credential for a Firebase **ID token** (a JWT signed by Google) plus a **refresh token**. The SDK persists both, refreshes the ID token in the background before expiry, and exposes the current one via `FirebaseUser.getIdToken(forceRefresh)`.
- **Server-side verification.** The token payload carries `sub` (the Firebase UID), `aud` (your project id), `iss`, `exp`, sign-in provider information, and any **custom claims** you set from the Admin SDK. Your backend verifies it with the Admin SDK's `verifyIdToken`, which checks the signature against Google's rotating public certificates and validates `aud`, `iss` and `exp`; revocation checking is an explicit, additional option.
- **The custom-claims latency trap.** Claims set server-side do not appear in the client's token until the token is refreshed — up to an hour later, or immediately on `getIdToken(true)`. A "user is now premium" claim that the client never force-refreshes appears to not work, intermittently.
- **Custom tokens** run the bridge the other way: your existing backend authenticates the user however it likes, mints a JWT signed with a service-account key, and the client calls `signInWithCustomToken`. That is how a legacy identity system gains access to Firestore rules without migrating users.
- **Account linking.** `FirebaseUser.linkWithCredential` attaches a second provider to the same UID. Its most important use is upgrading an **anonymous** user to a permanent one *without losing their data* — because if you instead sign out the anonymous user and sign in fresh, the UID changes and every document keyed by the old UID is orphaned and, under your own rules, unreachable forever.
- **Credential Manager** (`androidx.credentials`) is the modern entry point on Android: it returns a Google ID token, which you convert into a Firebase credential and exchange for a session. The old Google Sign-In SDK path is 🔵 legacy.

### 6 · ⚠️ Caveats & gotchas
- ID tokens live about an hour. Claims change on refresh; rules can accept a revoked/disabled user's existing token until expiry, unless your backend performs the optional revoked-token check.
- Anonymous users are real users with real data. Losing the anonymous UID (reinstall, data clear, failed link) loses that data permanently.
- Phone auth costs money per verification and is a standard SMS-pumping target. Configure an SMS region policy and quotas, and keep Firebase Auth's Play Integrity/reCAPTCHA app verification working; that check is separate from App Check, whose enforcement for Firebase Authentication is a preview in December 2026 🧪.
- Email enumeration protection changes the error codes returned on sign-in; error handling written against the old behaviour breaks silently.
- Multi-provider users need a linking UX designed up front. Retrofitting it means UID migration, which means data migration.
- The Admin SDK service-account key is a full-project credential. It never goes in the app, and never in the repo.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`FirebaseUser` proves the user is signed in." | It proves the SDK has a cached session. Only a verified ID token proves anything to a server. |
| "Auth is authorisation." | Auth establishes *who*. Rules, claims and your backend decide *what they may do*. |
| "Signing out revokes access." | It clears local state. Outstanding ID tokens stay valid until they expire. |
| "Anonymous auth is a placeholder." | It creates a durable UID that may own data. Treat it as a real account with a fragile key. |
| "Custom claims are instant." | They land on the next token refresh — force one, or wait up to an hour. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Scope | Providers, OTP, email verification, recovery — all managed | Identity data lives in Google's directory |
| Integration | `request.auth` works in rules with no glue code | Ties your authorisation model to Firebase's UID shape |
| Cost | Free for most providers | Phone auth is billed per verification and abusable |
| Security | Short-lived signed tokens, rotating keys | Revocation is eventually-consistent by design |
| Migration | Custom tokens bridge an existing backend | Migrating *away* means re-authenticating every user |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Consumer apps using Firestore/Storage rules | Apps with an existing identity provider and no Firebase data products | Your own OIDC/OAuth stack |
| Anonymous → linked upgrade for try-before-signup | Anonymous sessions with no upgrade path | Require sign-in, or accept the data loss explicitly |
| Custom tokens to bridge a legacy backend | Client-supplied UIDs anywhere | Verified ID token on the server |
| Credential Manager for the Android sign-in UI | The legacy Google Sign-In SDK for new work | `androidx.credentials` — see [23 · Authentication & Identity](23-authentication-and-identity.md) |

### 10 · 🔍 How to observe it
- Decode an ID token (any JWT decoder) and inspect `aud`, `exp`, `firebase.sign_in_provider` and custom claims — the fastest way to diagnose "the claim isn't working".
- Firebase console → Authentication → Users: provider list per UID makes linking bugs obvious.
- `adb logcat -s FirebaseAuth` for token refresh and sign-in failures.
- Rules emulator tests with a mocked `request.auth` containing the exact claim shape you expect in production.

### 11 · 📚 References
- Get started on Android: <https://firebase.google.com/docs/auth/android/start>
- Verify ID tokens on a server: <https://firebase.google.com/docs/auth/admin/verify-id-tokens>
- Account linking: <https://firebase.google.com/docs/auth/android/account-linking>
- Custom authentication: <https://firebase.google.com/docs/auth/android/custom-auth>
- Phone auth and app verification: <https://firebase.google.com/docs/auth/android/phone-auth>
- Credential Manager: <https://developer.android.com/identity/credential-manager>

---

## Firestore, Realtime Database and Cloud Storage

Firebase can also hold your data, and then your app talks to the database directly, without a server of yours in between. That saves months of work, and moves one question to a new place: who stops a user from reading other people's orders?

### 1 · In one line
Firestore and Realtime Database store records, Cloud Storage stores files, and each is billed differently. In all three the only guard is a set of **security rules** that Google checks for every request. Your app's code is no guard, because anyone can send requests without your app.

> Data modelling, offline-first architecture, conflict resolution and the local-database side of this live in [11 · Data & Persistence](11-data-and-persistence.md). This section is about choosing correctly and not getting billed or breached.

### 2 · The problem it solves
A conventional mobile backend is an API server, a database, an auth layer, a websocket tier for live updates, and an offline cache in the app. Firebase's data products collapse that into an SDK that syncs, caches, works offline and pushes live updates — so a small team ships a real-time collaborative product without operating any of it.

The cost of removing the API server is that the *only* place left to enforce authorisation is a declarative rules layer, evaluated by Google on every request.

### 3 · Example
Two ways of reading: once, for a list of recent orders, and continuously, for one order that is on the screen. Below them are the rules that belong to it. Look at `ownerId`: it appears in the query *and* in the rule, and both are necessary. A create rule must also limit *which fields* a client may write, because a modified app sends whatever it likes; the price of the order is worked out by the server.

```kotlin
// One-shot read where a listener would be wasteful, with the query constrained so
// the security rule can actually authorise it.
class OrderRepository(private val db: FirebaseFirestore, private val auth: FirebaseAuth) {

    suspend fun recentOrders(): List<Order> {
        val uid = auth.currentUser?.uid ?: error("Not signed in")
        return db.collection("orders")
            .whereEqualTo("ownerId", uid)          // required by the rule, not just an optimisation
            .orderBy("createdAt", Query.Direction.DESCENDING)
            .limit(20)                             // hard bound on the read cost
            .get()                                 // one-shot; no long-lived listener
            .await()
            .toObjects(Order::class.java)
    }

    // A listener is right here: one document, open for the lifetime of the screen.
    fun observeOrder(orderId: String): Flow<Order?> = callbackFlow {
        val registration = db.collection("orders").document(orderId)
            .addSnapshotListener(MetadataChanges.INCLUDE) { snapshot, error ->
                if (error != null) { close(error); return@addSnapshotListener }
                // INCLUDE ensures the pending→committed metadata transition calls us again.
                if (snapshot?.metadata?.hasPendingWrites() == true) return@addSnapshotListener
                trySend(snapshot?.toObject(Order::class.java))
            }
        awaitClose { registration.remove() }        // detach with the collector, or leak reads
    }
}
```

```js
// firestore.rules — the actual authorisation layer. Hiding an admin screen in the app
// changes nothing; this is what a modified client hits.
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /orders/{orderId} {
      allow read: if request.auth != null
                  && resource.data.ownerId == request.auth.uid;
      allow create: if request.auth != null
                    && request.resource.data.ownerId == request.auth.uid
                    && request.resource.data.status == 'pending'    // clients cannot forge status
                    // … nor add fields of their own, such as "paid" or a total they chose:
                    && request.resource.data.keys().hasOnly(['ownerId', 'status', 'items', 'createdAt'])
                    && request.resource.data.createdAt == request.time;   // FieldValue.serverTimestamp()
      allow update, delete: if false;                                // server/Functions only
    }
  }
}
```

### 4 · Why it was designed this way
| Product | Data model | Optimised for | Billing driver |
|---|---|---|---|
| **Cloud Firestore** | Documents in collections; shallow queries; every field indexed by default | Structured queries, scale, multi-region | Document **reads**, writes, deletes, plus storage and egress |
| **Realtime Database** | One JSON tree per instance; deep reads pull subtrees | Very high-frequency small updates, presence, low latency | **Bandwidth** and storage, not operations |
| **Cloud Storage** | Objects in buckets with metadata | Files and blobs: images, video, user uploads | Storage, egress, operations |

Firestore's per-read billing is the design decision most likely to surprise you: a query that returns 500 documents costs 500 reads, every time it attaches. The Realtime Database charges for the bytes instead, which is why chat presence is cheap there and expensive in Firestore.

### 5 · 🏗️ How it works internally
- **Offline persistence** is enabled by default in the Firestore Android SDK. Reads are served from a local cache and every write is applied optimistically to the cache first, queued in a mutation log, then sent. Listeners fire immediately with cached data and a `metadata.isFromCache` / `hasPendingWrites` flag — which is why a naive UI shows a value, then flickers when the server disagrees.
- **Listeners versus one-shot gets.** `addSnapshotListener` costs a full read of every matched document when it attaches, then only the *changed* documents on subsequent updates — so a long-lived listener is cheap and a listener recreated on every screen entry is not. Recreating a detached listener is a new query. With offline persistence enabled, a continuously registered listener disconnected for more than 30 minutes is also billed as a new query on reconnect; without persistence, every reconnect is. `get()` accepts a `Source` — `SERVER`, `CACHE` or `DEFAULT` — and is the right call for data you read once.
- **Security rules** are evaluated server-side per request against `request.auth`, `request.resource.data` and the existing `resource.data`. The rule that trips everyone up: **rules are not filters.** Firestore will reject an entire query unless the query is provably constrained to documents the rules allow — so a rule of `allow read: if resource.data.ownerId == request.auth.uid` requires the client query to *also* carry `whereEqualTo("ownerId", uid)`, or the whole query fails.
- **App Check** attests that requests come from your genuine, unmodified app — on Android via the Play Integrity provider — and can be enforced per product. It answers "is this really my app?", never "is this really this user?".
- **Cloud Storage resumable uploads.** `putFile` returns an `UploadTask` that chunks the upload and can resume. Because the upload outlives your Activity, capture the session URI from the task snapshot and persist it, or a process death restarts a 200 MB video from zero.

### 6 · ⚠️ Caveats & gotchas
- Offline persistence means the UI can show stale data indefinitely. Surface `isFromCache` where correctness matters (balances, availability, prices).
- A listener attached in `onStart` and never removed keeps costing reads and battery while the screen is off. Bind to the lifecycle.
- Firestore documents are capped at 1 MiB. The old "one write per second per document" rule is no longer a documented limit, but a hot document can still contend; the sustainable rate depends on the workload and must be load-tested.
- 🔴 Rules that end in `allow read, write: if request.auth != null` are the most common real-world Firebase breach: any signed-in user, including a throwaway anonymous account, reads everything.
- Composite queries need composite indexes; the SDK's error message contains a console link to create one. That link is a production incident if you discover it after release.
- Cloud Functions triggered from data changes retry on failure and can fire more than once — handlers must be idempotent.
- App Check enforcement immediately rejects unverified old clients. Monitor first, watch unverified traffic decline, retain a rollback plan, and only then enforce.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Security rules filter results." | They authorise requests. An unconstrained query that *would* return unauthorised documents fails entirely. |
| "Hiding the admin UI protects admin data." | The SDK speaks to Google directly. Client UI is not in the authorisation path at all. |
| "App Check replaces authentication." | It attests the app binary and device. It says nothing about the user. |
| "Realtime listeners are free after the first read." | Updates cost reads, re-attachment after a long gap costs a full re-read, and the connection costs battery. |
| "Firestore is just a better Realtime Database." | Different billing model, different query model. RTDB is still the better fit for presence and high-frequency small writes. |
| "Offline persistence means my app works offline." | It means reads are cached and writes are queued. Business rules that need server state still fail. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Time to market | No backend to write or operate | The backend you did not write is also the one you cannot change |
| Offline | Built in, on by default | Staleness and conflict semantics become UI problems |
| Realtime | Listeners are a first-class primitive | Easy to leave attached; cost scales with carelessness |
| Security | Rules are declarative, testable, server-enforced | A new language to learn, and mistakes are catastrophic rather than degraded |
| Cost | Generous free tier | Firestore per-read billing punishes bad data models non-linearly |
| Portability | — | Query semantics and rules do not port anywhere; migration is a rewrite |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Firestore for structured, queryable, user-scoped documents | Firestore for high-frequency counters or presence | Realtime Database, or a Functions-side aggregate |
| Realtime Database for presence, cursors, live position | RTDB for anything needing rich queries | Firestore |
| Cloud Storage for user files, with resumable uploads | Storing blobs as base64 inside documents | Cloud Storage with a reference in the document |
| Rules as the authorisation layer, tested in the emulator | Client-side checks as the only guard | Rules + Cloud Functions for privileged writes |
| Local-first with Room, syncing to Firestore | Firestore as the app's only local store | [11 · Data & Persistence](11-data-and-persistence.md) |

### 10 · 🔍 How to observe it
- Firebase console → Firestore → Usage: reads/writes/deletes per day. A step change after a release is almost always a listener attached in the wrong lifecycle callback.
- `FirebaseFirestore.setLoggingEnabled(true)` then `adb logcat -s Firestore` to see every query and listener attach.
- `snapshot.metadata.isFromCache` / `hasPendingWrites` surfaced in a debug overlay.
- Emulator Suite (`firebase emulators:start`) with rules unit tests in CI — the standard way to test rules locally without production data.
- Set a **budget alert** on the Google Cloud project before launch, not after the first surprise invoice.

### 11 · 📚 References
- Cloud Firestore: <https://firebase.google.com/docs/firestore>
- Offline persistence: <https://firebase.google.com/docs/firestore/manage-data/enable-offline>
- Realtime Database: <https://firebase.google.com/docs/database>
- Cloud Storage on Android: <https://firebase.google.com/docs/storage/android/start>
- Resumable uploads: <https://firebase.google.com/docs/storage/android/upload-files>
- Security rules: <https://firebase.google.com/docs/rules>
- App Check: <https://firebase.google.com/docs/app-check>
- Emulator Suite: <https://firebase.google.com/docs/emulator-suite>

---

## Play Console and the release model

Everything so far assumed that the app is on people's phones. The **Play Console** is the website from which you put it there. What makes it interesting is the day a release is bad, because you cannot take an app back from a million phones.

### 1 · In one line
You publish to a small group first (a **track** for testers, then a small percentage of all users: a **staged rollout**), watch the numbers, and stop the rollout if they are bad. Phones that already have the bad version keep it until you publish a newer one, so have a second switch ready, such as a remote setting.

### 2 · The problem it solves
An app update reaching a hundred million devices in an hour is a distributed deployment with no rollback in the usual sense: you cannot un-install a version from users' phones. The release model exists to make the blast radius controllable *before* the mistake is discovered, because after the fact your only tool is another release, and that takes hours to propagate.

### 3 · Example
A stopped rollout does not help those who already have the broken version. This small class does: it asks Remote Config whether a feature is broken from a certain version on, and switches it off for them.

```kotlin
// Release-health gating belongs in code as well as in the Console: an app that knows its
// own rollout state can degrade instead of crashing while you halt.
class ReleaseHealthGate(
    private val config: FirebaseRemoteConfig,
    private val versionCode: Long = BuildConfig.VERSION_CODE.toLong(),
) {
    /**
     * Remotely managed client kill switch keyed by version code. Halting stops NEW installs;
     * it does nothing for the users who already updated. This is what covers them.
     */
    fun isFeatureSafe(feature: String): Boolean {
        val from = config.getLong("${feature}_broken_from_version")      // first bad version, 0 = none
        val fixedIn = config.getLong("${feature}_fixed_in_version")      // first good one, 0 = not yet
        val broken = from != 0L && versionCode >= from && (fixedIn == 0L || versionCode < fixedIn)
        return !broken
    }
}
```

The runbook this supports, in order: watch Crashlytics velocity and Play Vitals on the 1% ring → if bad, **halt the rollout** in the Console → flip the Remote Config kill switch so already-updated users stop hitting the broken path → fix forward with a new version code → resume a fresh staged rollout. Steps two and three are independent and must both exist; halting alone leaves every user who already updated on the broken build.

### 4 · Why it was designed this way
| Constraint | Design response |
|---|---|
| No true rollback on installed devices | Percentage-based **staged rollout** so a bad release reaches 1% first |
| Bad releases are discovered from telemetry, not tests | **Halt rollout** stops new users receiving it immediately, while existing recipients keep the version |
| Testing cannot cover the device population | Free automated **pre-launch report** crawl on real devices for every uploaded build |
| Signing keys get lost or leaked | **Play App Signing**: Google holds the app signing key; you hold a replaceable upload key |
| Users need pre-release channels | Four **tracks** with different audience models |

### 5 · 🏗️ How it works internally
**Tracks**, in order of audience:

| Track | Audience | Availability | Typical use |
|---|---|---|---|
| Internal testing | Up to 100 testers by email | Minutes; updates do not wait for review | CI builds, Billing/Integrity testing |
| Closed testing | Email lists or Google Groups | Hours | Alpha, dogfood, partner previews |
| Open testing | Anyone who opts in from the listing | Hours | Public beta |
| Production | Everyone, subject to rollout % | Hours to days | Release |

**Staged rollout** assigns a percentage of eligible devices. Increasing the percentage is monotonic — you cannot shrink a running rollout, only halt it. Devices that already updated are never downgraded. Play now also lets you halt a release after it reached 100% (except on the internal-test track): a previous eligible, fully rolled-out version becomes available to new users and users not already on the halted build. Already-updated users still need a forward fix.

**Pre-launch report** runs the Robo crawler across a set of real devices for every build uploaded to a track, and reports crashes, screenshots per device, accessibility findings and security scan results — before a single user sees the build.

**Play App Signing.** You sign the AAB with an *upload key*; Play verifies it, strips it, and re-signs the artifact with the *app signing key* it holds. Consequences that matter: a lost upload key is a support request rather than an extinction event, and production integrations must use the **app signing** certificate, not the upload certificate. New apps are enrolled in hybrid signing and have *three* app signing keys: one for phones up to Android 16, and a new classical one plus a post-quantum one for Android 17 ([chapter 16](16-gradle-build-r8-delivery.md)). Google says to register the fingerprints of all three. The required fingerprint is API-specific: Maps Android restrictions use SHA-1; App Check's Play Integrity provider uses SHA-256; Firebase Auth provider requirements vary. Play Integrity itself links the Play app to a Cloud project.

**Baseline (August 2026):** starting **31 August 2026**, new apps and updates must target API 36+; Wear/Automotive require API 35+, and TV/XR require API 34+. Android App Bundles have been mandatory for new apps since 2021.

### 6 · ⚠️ Caveats & gotchas
- Halting a rollout does not un-update anyone. Plan a remotely managed client switch and, where possible, a backend-enforced feature flag for users already on the bad build.
- A running staged-rollout percentage cannot be decreased; halt it instead. A halted fully rolled-out release can later be resumed at any percentage.
- The upload certificate and app signing certificate are different. Use the app-signing fingerprint each API requests: for example, SHA-1 for a Maps Android key restriction and SHA-256 for App Check.
- Version codes must increase monotonically across all tracks. A test build with a high version code can block your next production release.
- Internal-track builds are Play-installed, so Billing/Integrity/updates behave realistically — this is why App Distribution does not replace it.
- Pre-launch report findings are advisory and often noisy, but a *new* crash in the report is a genuine pre-production signal you got for free.
- Review times for policy-sensitive changes (permissions, data safety, target audience) are unpredictable. Do not schedule a launch against an unreviewed release.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Halting a release downgrades affected devices." | It changes what Play serves next; devices already on the halted version stay there until a higher-version fix is installed. |
| "Halting a rollout fixes the incident." | It stops the bleeding for new users only. Existing users need a server-side switch or a forward fix. |
| "My upload key is my app's identity." | Under Play App Signing, the app signing key is. Everything that pins a certificate pins that one. |
| "Internal testing never meets a reviewer." | Updates on that track go out without waiting for review, but Google may review them afterwards, and an app whose very first release is on the internal track is reviewed before it is published. |
| "Pre-launch reports are just Robo noise." | The crash and security findings are real, free, and run on hardware you do not have. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Risk control | Percentage rollout plus halt is genuinely effective | No un-install; forward fix is always required |
| Testing | Four tracks with realistic Play provenance | Version-code discipline across tracks is fiddly |
| Signing | Key loss is recoverable; key rotation supported | Google holds the signing key — a real trust decision |
| Free QA | Pre-launch report on every build | Robo's coverage stops at your login screen |
| Speed | Internal track is near-instant | Production review is variable and unschedulable |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Staged rollout for every production release | 100% day-one rollouts | 1% → 5% → 20% → 50% → 100% with health gates |
| Internal track for Billing/Integrity/update testing | Sideloaded builds for those flows | Internal app sharing |
| Play App Signing for new apps | Holding the only copy of your signing key | Play App Signing with key rotation |
| Remote Config kill switches alongside rollout control | Relying on halt alone during an incident | Halt **and** kill switch |
| Pre-launch report as a free gate | Treating it as sufficient QA | Instrumentation tests — see [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) |

### 10 · 🔍 How to observe it
- Play Console → Test and release → Production → Releases: rollout percentage and any halt state. (Menu names as of December 2026.)
- Play Console → Monitor and improve → Android vitals: crash rate and ANR rate per version, against the 1.09% / 0.47% per-DAU bad-behaviour thresholds.
- Play Console → Protected with Play → Play Store protection → Manage Play app signing: copy the app-signing SHA-1 or SHA-256 required by the specific integration, never the upload-key fingerprint. If three keys are listed, register all three.
- Crashlytics velocity alerts scoped to the new version code — the fastest signal that a staged rollout is going wrong.

### 11 · 📚 References
- Play App Signing: <https://developer.android.com/studio/publish/app-signing>
- Play App Signing (Console help): <https://support.google.com/googleplay/android-developer/answer/9842756>
- Prepare and roll out a release: <https://support.google.com/googleplay/android-developer/answer/9859348>
- Staged rollouts: <https://support.google.com/googleplay/android-developer/answer/6346149>
- Halt a fully rolled-out release: <https://support.google.com/googleplay/android-developer/answer/16285429>
- Use pre-launch reports: <https://support.google.com/googleplay/android-developer/answer/9842757>
- Target API requirements: <https://developer.android.com/google/play/requirements/target-sdk>
- Android vitals: <https://developer.android.com/topic/performance/vitals>
- Play Feature Delivery: <https://developer.android.com/guide/playcore/feature-delivery>
- Install Referrer: <https://developer.android.com/google/play/installreferrer>

---

## App Distribution and Test Lab

Not every build should go through the Play Store. A tester wants this morning's version now, and you want to know whether the app starts on thirty phones you do not own.

### 1 · In one line
App Distribution ships pre-release builds to named testers without the Play review queue; Test Lab runs your build on a matrix of real and virtual devices — and its Robo test taps through your app by itself, which finds crashes but cannot know whether the result was right.

### 2 · The problem it solves
The gap between "the build is green" and "the build is on a tester's phone" used to be a shared drive, an email with an APK, and a lot of "which build are you on?". Meanwhile, the gap between "it works on my Pixel" and "it works on 12,000 device models" has no local solution at all — the fragmentation that Play services exists to paper over is still there in GPU drivers, OEM skins, screen shapes, locales and API levels.

### 3 · Example
```kotlin
// build.gradle.kts — distribute a beta build from CI with the notes derived from git.
import com.google.firebase.appdistribution.gradle.firebaseAppDistribution

plugins {
    id("com.android.application")
    id("com.google.gms.google-services")
    id("com.google.firebase.appdistribution")
}

android {
    buildTypes {
        create("beta") {
            initWith(getByName("release"))
            matchingFallbacks += listOf("release")
            firebaseAppDistribution {
                groups = "qa,product"                      // groups defined in the console
                releaseNotesFile = "build/release-notes.txt"
                artifactType = "APK"                       // "AAB" needs a linked Play app and bundleBeta
            }
        }
    }
}

dependencies {
    // Not covered by the Firebase BoM; the full tester SDK must never reach production.
    "betaImplementation"("com.google.firebase:firebase-appdistribution:16.0.0-beta21")
}
```

The CI step is then `./gradlew assembleBeta appDistributionUploadBeta`, and the *interesting* design choice is which builds go to which group — a QA group on every merge to `main`, a wider product group only on release candidates, so tester fatigue does not destroy your feedback channel.

### 4 · Why it was designed this way
Both products are deliberately **sampling** tools, not correctness tools.

- App Distribution optimises for *iteration speed*: no review, instant availability, tester groups managed from the console or CI. The trade-off is that it distributes outside Play, so anything that depends on Play install provenance — Billing, licensing verdicts, in-app updates — behaves differently or not at all.
- Test Lab optimises for *breadth*: a device matrix gives coverage of the combinations you cannot own. The trade-off is minutes-per-device wall-clock cost and per-device-hour billing, which is why nobody runs their full suite there.
- Robo exists because writing tests is expensive and crawling is cheap. It finds crashes, not wrong answers.

### 5 · 🏗️ How it works internally
**App Distribution.** The Gradle plugin (`appDistributionUpload<Variant>`), the Firebase CLI or Fastlane uploads an APK or AAB with release notes and a tester-group list. Testers receive an email invite, install the Firebase App Tester app, and get new builds there. The optional `firebase-appdistribution` SDK adds in-app new-build prompts and tester feedback (screenshot plus note) — that SDK must be excluded from production builds, which is exactly what a `debugImplementation`/`betaImplementation` configuration is for.

**Test Lab.** You upload the app (and, for instrumentation runs, the test APK); Test Lab provisions each device in the matrix, installs, runs, and collects artifacts:

| Test type | What it does | What it proves |
|---|---|---|
| **Instrumentation** (Espresso / UI Automator) | Runs your tests on each device | Your assertions, on hardware you do not own |
| **Robo** | Crawls the UI automatically, building a screen graph and exercising controls | The app does not crash on that device — nothing more |
| **Robo script** | Replays a recorded sequence (e.g. a login) then crawls from there | Crawl coverage behind a gate |
| **Game Loop** | Runs your game's own scripted loop | Frame timing and stability in a real scene |

Artifacts per device: video, logcat, screenshots, performance metrics and a crash cluster view. Build-managed Test Lab devices currently require the separate `com.google.firebase.testlab` plugin (`0.0.1-alpha05` in the current docs) plus `android.experimental.testOptions.managedDevices.customDevice=true`. This remains an alpha, version-sensitive integration rather than a stable AGP contract.

The Play Console's **pre-launch report** is the same crawler run automatically against builds you upload to a Play track — free, and the reason many teams never configure Test Lab explicitly.

### 6 · ⚠️ Caveats & gotchas
- Builds distributed outside Play are not Play-installed: Play Billing test purchases, `appLicensingVerdict`, in-app updates and in-app review all behave differently or fail. Use an internal Play track for those flows.
- Robo cannot get past a login wall, cannot solve a captcha, and will happily "test" your onboarding screen a thousand times. Without a Robo script, its coverage of a gated app is close to zero.
- Robo crawls are non-deterministic: a flake in Test Lab may be unreproducible by design.
- A large device matrix is slow and billed per device-hour. A five-device smoke matrix on every merge plus a wide matrix on release candidates is the usual shape.
- Tester groups rot. Ex-employees keep receiving builds unless someone prunes the list.
- Test Lab devices have no Google account signed in by default and network conditions you do not control; tests that assume either will fail there and nowhere else.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Robo tests are automated QA." | Robo is a crash-finding crawler. It has no notion of correct behaviour. |
| "A green device matrix means the release is safe." | It means those devices did not crash in those paths. It is sampling, not proof. |
| "App Distribution replaces the internal Play track." | It replaces the *upload/notify* mechanics. Anything Play-provenance-dependent still needs a Play track. |
| "Test Lab replaces local instrumentation tests." | It runs the same tests on more hardware. It does not make slow, flaky tests good. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Speed | No review queue; testers get builds in minutes | Non-Play install breaks Play-dependent flows |
| Device coverage | Real hardware you would never buy | Billed per device-hour; slow wall clock |
| Effort | Robo needs zero test code | Robo proves almost nothing about correctness |
| CI fit | First-class Gradle/CLI/Fastlane integration | Yet another credential to manage in CI |
| Triage | Video + logcat + screenshots per device | Non-deterministic crawls produce unreproducible failures |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Distributing RC builds to internal testers fast | Validating Billing or in-app updates | Play internal test track |
| Wide device matrix before a release | Running the full suite on every commit | Small smoke matrix on CI; wide matrix on RC |
| Robo as a free crash sweep | Robo as your regression suite | Espresso/Compose UI tests — see [17 · Testing](17-testing.md) |
| Play's free pre-launch report | Paying for a matrix you get free from Play | Pre-launch report on the internal track |

### 10 · 🔍 How to observe it
- Test Lab results page: per-device video and logcat, plus the crash clustering view.
- `./gradlew appDistributionUploadBeta --info` to confirm which artifact, groups and notes were actually sent.
- Play Console → Test and release → Testing → Pre-launch report for crawler findings, accessibility issues and screenshots across the automatic matrix.
- Robo's generated screen graph tells you which parts of your UI the crawler never reached — usually everything behind sign-in.

### 11 · 📚 References
- App Distribution: <https://firebase.google.com/docs/app-distribution>
- App Distribution Gradle plugin: <https://firebase.google.com/docs/app-distribution/android/distribute-gradle>
- Test Lab: <https://firebase.google.com/docs/test-lab>
- Build-managed Test Lab devices: <https://developer.android.com/studio/test/managed-devices#use-firebase-test-lab-devices>
- Robo tests: <https://firebase.google.com/docs/test-lab/android/robo-ux-test>

---

## Play Billing

A user pays ₹199 for Parcel Pro. The payment succeeds, and at that moment his battery dies. Has he got what he paid for tomorrow? With the version most teams write first, he has not, and three days later Google gives him his money back. Payments are the part of this chapter in which the failures matter most.

### 1 · In one line
The app starts the purchase, and Google Play takes the money. Then *your server* asks Google whether the purchase is real, records what the user is now entitled to, and confirms the delivery (**acknowledges** it). If nobody confirms within three days, Google refunds the user. The record on your server, not the message in the app, decides what the user may use. (Short prepaid plans have less time; see the caveats. Google also tells your server about renewals and refunds, through **Real-time Developer Notifications**, RTDN.)

### 2 · The problem it solves
Selling digital goods in an app from Google Play normally means using Google's payment system (there are exceptions by region and programme, so read the current payments policy), across a purchase lifecycle that includes refunds, chargebacks, promo redemptions, cash payments completed hours later at a physical store, subscription renewals, grace periods, holds, pauses, upgrades and replacement modes. Every one of those events can happen while your app is not running.

The naive integration — "listener fires, unlock the feature, store a boolean in SharedPreferences" — fails on: reinstall, second device, refund, process death mid-purchase, and a rooted device with a modified APK. All five are ordinary, not exotic.

### 3 · Example
Read this class with the dead battery in mind. `onPurchasesUpdated` is the good case: the app is running and is told about the purchase. `reconcile()` is for every other case. Each time the app connects to Play or returns to the screen, it asks "what does this user own?" and sends everything to the server again. The server must therefore treat the second report of the same purchase as nothing new. The **purchase token**, which Google gives to each purchase, makes that possible.

```kotlin
class BillingRepository(
    context: Context,
    private val backend: EntitlementApi,
    private val analytics: Analytics,
    private val scope: CoroutineScope,
) {
    private val purchasesUpdatedListener = PurchasesUpdatedListener { result, purchases ->
        when (result.responseCode) {
            BillingClient.BillingResponseCode.OK ->
                purchases.orEmpty().forEach(::submitSafely)
            BillingClient.BillingResponseCode.USER_CANCELED -> Unit   // not an error
            else -> analytics.track(BillingFailed(result.responseCode))
        }
    }

    private val client = BillingClient.newBuilder(context)
        .setListener(purchasesUpdatedListener)
        .enablePendingPurchases(
            PendingPurchasesParams.newBuilder().enableOneTimeProducts().build()
        )
        .enableAutoServiceReconnection()          // PBL 8.0+: library handles reconnects
        .build()

    fun connect() = client.startConnection(object : BillingClientStateListener {
        override fun onBillingSetupFinished(result: BillingResult) {
            if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                reconcile()   // ALWAYS reconcile on connect, not just after a purchase
            }
        }
        override fun onBillingServiceDisconnected() = Unit   // auto-reconnection enabled
    })

    /**
     * Recovers purchases the listener never delivered: process death, second device,
     * promo redemptions, and pending purchases completed while the app was closed.
     */
    fun reconcile() {          // call it from the Activity's onResume as well
        listOf(BillingClient.ProductType.INAPP, BillingClient.ProductType.SUBS).forEach { type ->
            val params = QueryPurchasesParams.newBuilder()
                .setProductType(type)
                .apply {
                    if (type == BillingClient.ProductType.SUBS) {
                        includeSuspendedSubscriptions(true)
                    }
                }
                .build()
            client.queryPurchasesAsync(params) { result, purchases ->
                if (result.responseCode == BillingClient.BillingResponseCode.OK) {
                    purchases.forEach(::submitSafely)
                }
            }
        }
    }

    // A failed upload must not crash the app or cancel the scope. Nothing is lost: Play still
    // lists the purchase, and the next reconcile() sends it again.
    private fun submitSafely(purchase: Purchase) {
        scope.launch {
            try {
                submit(purchase)
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                analytics.track(PurchaseUploadFailed)
            }
        }
    }

    private suspend fun submit(purchase: Purchase) {
        // PENDING means the user has not paid yet (cash, parental approval). Grant nothing.
        if (purchase.purchaseState != Purchase.PurchaseState.PURCHASED) return

        // Suspended subscriptions can still be returned as purchases. The backend verifies the
        // current server state, derives products/account attribution from that response, treats
        // suspension as non-entitled, grants idempotently on purchaseToken, and acknowledges or
        // consumes. Sending client-reported product IDs as authority would be client-side trust.
        backend.verifyAndGrant(
            purchaseToken = purchase.purchaseToken,
        )
    }

    @MainThread
    fun launch(activity: Activity, details: ProductDetails, offerToken: String): BillingResult {
        val params = BillingFlowParams.newBuilder()
            .setProductDetailsParamsList(
                listOf(
                    BillingFlowParams.ProductDetailsParams.newBuilder()
                        .setProductDetails(details)
                        .setOfferToken(offerToken)
                        .build()
                )
            )
            // Lets Play's fraud systems and your ledger attribute the purchase to an account.
            .setObfuscatedAccountId(backend.obfuscatedAccountId)
            .build()
        return client.launchBillingFlow(activity, params).also { result ->
            if (result.responseCode != BillingClient.BillingResponseCode.OK) {
                analytics.track(BillingFailed(result.responseCode))
            }
        }
    }
}
```

🔴 The version of this class that gets shipped by teams under deadline stores `isPremium = true` in `SharedPreferences` inside `onPurchasesUpdated`. It passes QA, survives launch, and fails the first refund, the first reinstall, and the first person with a rooted device — silently, and in the direction of lost revenue.

**License testers.** Play Console → Manage account → Play apps settings → Monetization settings → License testing. Test accounts purchase for free, an unacknowledged test purchase is refunded after three *minutes* instead of three days, test subscriptions renew in minutes rather than months, and test purchases are cancelled automatically after a number of renewals. Useful for exercising renewal and cancellation logic in an afternoon; misleading if you forget the timings are unrealistic.

### 4 · Why it was designed this way
| Constraint | Design response | Consequence |
|---|---|---|
| The client is not a trust boundary | Purchase tokens are opaque handles verified server-side via the Play Developer API | Client-only integrations are forgeable by construction |
| Users must not be charged for content they never received | **Mandatory acknowledgement within three days**, else automatic refund and revocation | Acknowledgement must survive crashes and network failure |
| Purchases happen outside the app | `queryPurchasesAsync` on every connection, plus RTDN to your backend | The listener is one of several inputs, not the input |
| Payment can complete later (cash, parental approval) | `PENDING` purchase state | Granting on `PENDING` gives away free content |
| Play is a separate process | `BillingClient` is a bound-service connection with its own lifecycle | Connection loss is normal; reconnection is required |

### 5 · 🏗️ How it works internally
`BillingClient` binds to a service in the Play Store app. `startConnection` is asynchronous; `onBillingSetupFinished` means you may make calls, and `onBillingServiceDisconnected` means you may not until you reconnect. Since **Play Billing Library 8.0.0**, `enableAutoServiceReconnection()` on the builder makes the library reconnect internally before a call that needs it — which removes most `SERVICE_DISCONNECTED` handling code.

Since **Play Billing Library 8.0.0**, `queryProductDetailsAsync` returns a `QueryProductDetailsResult` carrying both a `productDetailsList` and an `unfetchedProductList` — the second one exists because a product can be missing for reasons that are not errors (not published yet, wrong country, user ineligible). `launchBillingFlow` must be called from the main thread with an `Activity`, and hands control to Play's own UI; your process may be killed while it is showing.

**Terminology note (PBL 8):** "in-app items" are now **one-time products**, and one-time products gained multiple purchase options and offers, so an offer token is required for both product types.

**Subscription states** you must model: Active, Cancelled (still entitled until expiry), In grace period, On hold, Paused, Expired — plus *suspended*, which PBL 8.1 surfaces through `Purchase.isSuspended()` and which `queryPurchasesAsync` returns only when you opt in via `QueryPurchasesParams`.

#### A purchase traced end to end

```mermaid
sequenceDiagram
  participant A as App
  participant P as Play Store (separate process)
  participant B as Your backend
  participant G as Play Developer API
  A->>P: launchBillingFlow - activity, params
  P-->>A: onPurchasesUpdated - OK, Purchase state is PURCHASED, isAcknowledged is false
  A->>B: POST /purchases {purchaseToken}
  B->>G: purchases.productsv2.getproductpurchasev2(packageName, token)
  G-->>B: {purchaseStateContext.purchaseState: PURCHASED, acknowledgementState: ACKNOWLEDGEMENT_STATE_PENDING, orderId}
  B->>B: idempotent grant keyed on purchaseToken → entitlement ledger
  B->>G: purchases.products.acknowledge(...)   ← must happen within 3 days
  A->>B: GET /entitlements
  B-->>A: entitlement state (the app renders THIS, not the Purchase object)
  Note over G,B: later — RTDN via Pub/Sub: renewal, cancellation, refund, hold
  G-->>B: subscriptionNotification / voidedPurchaseNotification
  B->>B: update ledger, app reflects it on next read
```

Two things in that diagram matter more than the rest. First, **step "app renders entitlement" reads from your backend**, not from the local `Purchase` — that is what makes reinstall, multi-device and refund all work with no extra code. Second, **acknowledgement is a server call**, so it retries independently of whether the app is still running. The diagram shows a one-time product. A new subscription is confirmed with `purchases.subscriptions.acknowledge`, and a consumable with `purchases.products.consume`, which also counts as the acknowledgement.

#### Step-by-Step State Trace: Play Billing Purchase, Process Death & Server Acknowledgement

| Step | Event / Failure Scenario | Play Store State (`Purchase`) | Backend Entitlement Ledger (`purchaseToken = "tok_88a"`) | App UI State | Why This Transition Is Safe |
|---:|---|---|---|---|---|
| **1** | User starts cash / slow payment in Play sheet | `purchaseState = PENDING`, `isAcknowledged = false` | No row yet: the app sends nothing for a `PENDING` purchase | Shows *"Payment pending confirmation"* | Prevents granting free access before funds settle |
| **2** | Payment clears while app is killed in background | `purchaseState = PURCHASED`, `isAcknowledged = false` | RTDN arrives via Pub/Sub → Backend verifies via Play Developer API | App is not running yet | RTDN + server verification progresses state even when client process is dead |
| **3** | User relaunches app (or `onPurchasesUpdated` fires) | `queryPurchasesAsync()` returns `Purchase(PURCHASED, isAcknowledged = false)` | Backend upserts `tok_88a` (idempotent primary key) → grants entitlement | Shows *"Verifying purchase…"* | Startup reconciliation catches any purchase whose live callback was lost |
| **4** | Backend calls `purchases.products.acknowledge` | `purchaseState = PURCHASED`, `isAcknowledged = true` | `status = ACTIVE`, `acknowledgedAt = t0` | App fetches `GET /entitlements` → unlocks Pro feature | Stops Play's 72-hour automatic refund timer |
| **5** | User requests refund 5 days later | Play voids purchase | `voidedPurchaseNotification` RTDN sets `status = REVOKED` | Next `GET /entitlements` revokes Pro feature | Client never trusted a permanent local boolean in `SharedPreferences` |

**Failure modes and what actually fixes them:**

| Failure | Root cause | Fix |
|---|---|---|
| Purchase auto-refunded after 3 days | Acknowledgement never completed — app crashed, network failed, or the backend call was fire-and-forget | Acknowledge from the backend with retries; on every launch, `queryPurchasesAsync` and re-submit anything with `isAcknowledged == false` |
| Consumable granted twice | `consumeAsync` retried, or the listener and `queryPurchasesAsync` both delivered the same purchase | Ledger keyed on globally unique `purchaseToken`; grant is an upsert, not an increment |
| Reinstall shows no purchases | App never called `queryPurchasesAsync`, or trusted a local flag that was wiped | Query on every successful connection; render entitlement from the backend |
| Process death between purchase and grant | `PurchasesUpdatedListener` never fired because the process was gone | `queryPurchasesAsync` on the next launch returns the unacknowledged purchase |
| User keeps access after refund | App cached entitlement locally and never re-checked | RTDN `voidedPurchaseNotification` revokes in the ledger; app re-reads |
| Free content given away | Entitlement granted while `purchaseState == PENDING` | Grant only on `PURCHASED`; show "payment pending" for `PENDING` |

### 6 · ⚠️ Caveats & gotchas
- Library versions expire. Since 31 August 2026 Play accepts new apps and updates only with version 8 or later (extensions ended on 1 November 2026). Version 8 is accepted until 31 August 2027. Plan one upgrade a year. Version 9.2.1 also deprecates `Purchase.getProducts()` in favour of `getProductsList()`.
- Three days is the general rule. A **prepaid** subscription shorter than a week must be acknowledged within half of its duration (for a 3-day plan, one and a half days), and each top-up of a prepaid plan needs its own acknowledgement.
- The three-day acknowledgement window begins when a purchase reaches `PURCHASED`; otherwise Play automatically refunds and revokes it. Subscription *renewals* do not need acknowledgement; the initial purchase does.
- `PENDING` purchases are ordinary in markets with cash payment. Enabling pending purchases is mandatory for one-time products.
- `launchBillingFlow` must run on the main thread with a live `Activity`, and returns only a launch result — the outcome arrives on the listener.
- Obfuscated account/profile ids must be stable, non-PII values of at most 64 characters; the backend must compare the value returned by the Developer API rather than trusting a client parameter.
- Test purchases behave differently from real ones (free, accelerated renewals, auto-cancel). Never conclude "acknowledgement works" from a licence-tester run alone.
- Proration/replacement mode changes when the user is charged and how much. Getting it wrong is a refund queue and a review-score event. PBL 8.1 moved this to `SubscriptionProductReplacementParams.setReplacementMode`, deprecating `SubscriptionUpdateParams.setSubscriptionReplacementMode`.
- Subscription state is not binary. Grace period means "still entitled, payment failing"; on hold means "not entitled, do not delete their data".
- RTDN requires a Pub/Sub topic and a subscriber your backend actually drains. An unmonitored dead-letter queue is a silent entitlement outage.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`onPurchasesUpdated` firing means the user paid." | It means Play told this process something. Verification is server-side via the Developer API. |
| "Acknowledgement is a formality." | Skip it for three days and Google refunds the user and revokes the entitlement. |
| "`queryPurchasesAsync` is for restore buttons." | It is the primary reconciliation path on every connection — process death, other devices, promos, completed pending purchases. |
| "Consumables are simpler than subscriptions." | They are the easiest to double-grant, because consumption and granting are two operations that can both retry. |
| "Local caching of entitlement is fine, it's just a cache." | A cache with no invalidation path is a refund the user keeps benefiting from. |
| "Server verification is for big apps." | It is what makes reinstall, multi-device and refunds work at all. It is not an anti-piracy nicety. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Trust | Play handles payment, tax, fraud, chargebacks, regional pricing | Service fee; other ways to pay are allowed only under Play's programmes for certain regions and app types |
| Correctness | The lifecycle is fully specified and observable via RTDN | The correct integration needs a backend, a ledger and a Pub/Sub consumer |
| Client API | `BillingClient` is small; auto-reconnection removed a whole class of bugs | Main-thread and Activity constraints; separate-process failure modes |
| Testing | Licence testers, test cards, accelerated renewals | Test timings and behaviour differ from production |
| Portability | — | Nothing about it ports to any other store |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Digital goods sold in a Play-distributed app (the default under Play's payments policy) | A client-only unlock | Backend verification + ledger |
| Backend ledger as the single source of entitlement truth | Local `SharedPreferences` flags | Read entitlement from your API |
| RTDN for renewals, cancellations and refunds | Polling the Developer API for every user | Pub/Sub push subscription |
| Consumables for repeatable purchases | Consumables when the grant is not idempotent | Ledger keyed on `purchaseToken` |
| Licence testers for lifecycle rehearsal | Concluding production correctness from test purchases | An internal-track run with a real card |

### 10 · 🔍 How to observe it
- `adb logcat -s BillingClient` for connection, response codes and flow launches.
- Play Console → Monetize with Play → Products (Subscriptions and One-time products), and the *Order management* page for the real state of any `orderId`.
- Call `purchases.subscriptionsv2.get` or `purchases.productsv2.getproductpurchasev2` manually with a token from a test purchase — it is the ground truth your backend sees.
- Log every RTDN message type and count them; a notification type you have never seen in the logs is one you have never handled.
- A debug screen that renders `Purchase.purchaseState`, `isAcknowledged`, `orderId` and the backend's entitlement side by side makes divergence obvious in seconds.

### 11 · 📚 References
- Play Billing overview: <https://developer.android.com/google/play/billing>
- Integrate the library (connection, products, flow, acknowledgement): <https://developer.android.com/google/play/billing/integrate>
- Release notes (the latest version in December 2026 is 9.2.1, of 8 December): <https://developer.android.com/google/play/billing/release-notes>
- How long each version is accepted: <https://developer.android.com/google/play/billing/deprecation-faq>
- PBL 9 migration guide: <https://developer.android.com/google/play/billing/migrate-gpblv9>
- One-time product lifecycle: <https://developer.android.com/google/play/billing/lifecycle/one-time>
- Subscription lifecycle: <https://developer.android.com/google/play/billing/lifecycle/subscriptions>
- Multiple purchase options and offers: <https://developer.android.com/google/play/billing/one-time-product-multi-purchase-options-offers>
- Security and verification: <https://developer.android.com/google/play/billing/security>
- Real-time Developer Notifications: <https://developer.android.com/google/play/billing/rtdn-reference>
- Play Developer API: <https://developer.android.com/google/play/developer-api>
- `purchases.productsv2:getproductpurchasev2`: <https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.productsv2/getproductpurchasev2>
- `purchases.products:acknowledge`: <https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.products/acknowledge>
- Testing and licence testers: <https://developer.android.com/google/play/billing/test>
- `BillingClient` reference: <https://developer.android.com/reference/com/android/billingclient/api/BillingClient>
- `Purchase` reference: <https://developer.android.com/reference/com/android/billingclient/api/Purchase>

---

## Play Integrity API

Someone writes a script that imitates your app and redeems the welcome voucher ten thousand times. Your server sees ten thousand well-formed requests. [Chapter 18](18-security-and-privacy.md#anti-tamper--integrity) explains the idea of asking Google to vouch for the app; this section is about building it.

### 1 · In one line
Your app asks Google for a sealed statement about itself and the phone and passes it to your server, which has it opened and decides. A check inside the app would be worthless, because whoever modifies the app removes the check. SafetyNet Attestation was fully shut down on **31 January 2025**; Play Integrity is Google's supported replacement.

### 2 · The problem it solves
Some requests are worth attacking: redeeming a promotion, submitting a high score, claiming a referral bonus, unlocking content. The attacker's cheapest move is not to break your crypto but to run a modified APK, or an emulator farm, or a repackaged build from a third-party store. Nothing inside your app can detect that reliably, because the attacker controls everything inside your app.

Play Integrity moves the judgement outside: GMSCore collects signals your process cannot forge and Google signs the result, so your server evaluates evidence the client could not have fabricated.

### 3 · Example
The expensive part happens once, in `warmUp()`. Each important request then gets its own statement, tied to its content by a hash. The two functions below show who may decide.

```kotlin
// Client: obtain a token bound to this specific action, then send it WITH the action.
class IntegrityTokens(context: Context, private val cloudProjectNumber: Long) {

    private val manager = IntegrityManagerFactory.createStandard(context.applicationContext)
    private var provider: StandardIntegrityTokenProvider? = null

    // Warm up once, well before the protected action — this is the expensive part.
    suspend fun warmUp() {
        provider = manager.prepareIntegrityToken(
            PrepareIntegrityTokenRequest.builder()
                .setCloudProjectNumber(cloudProjectNumber)
                .build()
        ).await()
    }

    // requestHash binds the verdict to this payload; the server recomputes and compares it.
    // A provider expires after some time. IntegrityGate in chapter 18 shows how to renew it.
    suspend fun tokenFor(requestBody: String): String {
        val hash = sha256Base64Url(requestBody)
        val ready = provider ?: error("warmUp() not called")
        return ready.request(
            StandardIntegrityTokenRequest.builder().setRequestHash(hash).build()
        ).await().token()
    }
}

// 🔴 Wrong: the client decides. An attacker deletes this branch in five minutes.
fun enforceOnClient(verdict: IntegrityVerdict, activity: Activity) {
    if (verdict.isDeviceCompromised()) activity.finishAffinity()
}

// 🟢 Right: the client attaches evidence; the server decides and answers accordingly.
suspend fun redeemPromo(
    api: PromoApi,
    integrityTokens: IntegrityTokens,
    requestBody: String,
): PromoResponse {
    val token = try {
        integrityTokens.tokenFor(requestBody)
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        null        // no Play services, offline, quota used up: say so, and let the server decide
    }
    return api.redeemPromo(body = requestBody, integrityToken = token)
}
```

Server-side policy should be **graduated**, not binary: log-only at first, then step up friction (extra verification, delayed reward, reduced limits) for weak verdicts, and hard-block only the combinations you have measured. A hard block on `UNLICENSED` alone will lock out users of legitimate enterprise-managed and pre-installed distributions.

### 4 · Why it was designed this way
| Constraint | Design response |
|---|---|
| The client cannot be trusted to evaluate itself | The verdict is a signed token that only your server decodes |
| A verdict must bind to a specific action | `requestHash` (standard) or `nonce` (classic) ties the token to one request |
| Attestation is expensive | **Standard** requests are cached and low-latency for frequent actions; **classic** requests are heavier, rate-limited and fresher for rare high-value ones |
| False positives lock out real users | Verdicts are multi-valued (`UNEVALUATED` is common and legitimate), and Play offers remediation dialogs rather than dead ends |

### 5 · 🏗️ How it works internally
**Standard requests** have a two-phase shape: warm up once with `prepareIntegrityToken` (which does the expensive key setup and caches it), then call `request(...)` per protected action with a `requestHash` derived from that action's payload. Latency is low enough to sit in a request path.

**Classic requests** generate a token in one call using a server-generated `nonce`. They cost more, are rate-limited per device, and are appropriate for rare, high-value operations.

The verdict is JSON decoded server-side. Google-hosted decryption works for both request types; self-managed keys and local server-side decryption are available only for classic requests.

| Field | Values | What it tells you |
|---|---|---|
| `requestDetails.requestPackageName` | your package | Must match — and note the docs warn this field alone can be spoofed mid-request, so check it *together with* the rest |
| `requestDetails.requestHash` / `nonce` | your value | Binds the verdict to one specific request; without checking it, a token can be replayed |
| `requestDetails.timestampMillis` | epoch ms | Freshness — reject tokens older than your window |
| `appIntegrity.appRecognitionVerdict` | `PLAY_RECOGNIZED`, `UNRECOGNIZED_VERSION`, `UNEVALUATED` | Whether the running binary and certificate match what Play distributes |
| `appIntegrity.certificateSha256Digest`, `versionCode`, `packageName` | populated unless `UNEVALUATED` | Which build is actually running |
| `deviceIntegrity.deviceRecognitionVerdict` | `MEETS_DEVICE_INTEGRITY`, optional `MEETS_BASIC_INTEGRITY` / `MEETS_STRONG_INTEGRITY`, and `MEETS_VIRTUAL_INTEGRITY` for Google Play Games for PC | An array when present; the field is omitted when the device meets no label |
| `accountDetails.appLicensingVerdict` | `LICENSED`, `UNLICENSED`, `UNEVALUATED` | Whether this Google account obtained the app from Play |
| `environmentDetails` | e.g. app-access-risk and Play Protect signals | Optional, opt-in signals about the runtime environment |

`UNEVALUATED` appears when the device is not trustworthy enough, when Play does not recognise the installed version, or when the user is not signed in to Play — all of which are normal on real devices.

### 6 · ⚠️ Caveats & gotchas
- Play Integrity needs Play services and the Play Store. Non-GMS devices produce no verdict at all — the absence of a verdict must have a defined policy.
- The default daily quota is 10,000 total classic requests/standard preparations and 10,000 Google-hosted decryptions per linked Cloud project. A verdict on every API call is neither scalable nor necessary.
- A prepared standard token provider can expire; handle `INTEGRITY_TOKEN_PROVIDER_INVALID` by preparing a new provider rather than permanently failing protected actions.
- `deviceRecognitionVerdict` is an array when present, but the field can be omitted when no label applies. Code that assumes it exists or reads `[0]` is wrong.
- Without checking `requestHash`/`nonce` and `timestampMillis`, a valid token from a legitimate device can be replayed by an attacker for a different action.
- Integrity is not identity and not authorisation. It is one input to a risk score, alongside auth, rate limits and behavioural signals.
- Rolling out enforcement without a telemetry-first phase reliably locks out a slice of genuine users, and you find out from store reviews.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "SafetyNet still works as a fallback." | It was fully shut down on 31 January 2025. There is no fallback. |
| "Play Integrity proves the device is not rooted." | It reports whether the device meets integrity tiers. Determined attackers still defeat it; the point is raising cost, not achieving certainty. |
| "I can check the verdict in the app." | Anything the app checks, the attacker removes. Only server-side evaluation of the signed token means anything. |
| "`UNEVALUATED` means something is wrong." | It usually means the user is not signed in to Play, or the version is unknown to Play. It is an ordinary outcome. |
| "Standard and classic are interchangeable." | Standard is cached and cheap for frequent actions; classic is fresher, rate-limited and for rare high-value ones. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Signal quality | Signed by Google from data your process cannot see | Opaque: you cannot tell *why* a verdict came out weak |
| Latency | Standard requests are fast enough for a request path | Requires a warm-up call and token caching |
| Coverage | Supported devices with Play services and the Play Store | No signal on non-GMS devices; app/licensing verdicts weaken for sideloads or signed-out users |
| Cost | No charge within the default daily preparation/classic-request and decryption quotas | Higher-volume use needs eligibility, a quota request and deliberate sampling |
| Safety | Remediation dialogs let users self-fix | Aggressive enforcement locks out legitimate users |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| High-value, low-frequency actions: promo redemption, referral payout, first purchase | Every API call | Risk-scored subset of actions |
| Standard requests for in-flow checks | Classic requests in a hot path | Standard with warm-up + `requestHash` |
| Server-side graduated policy | Client-side blocking | Server decides; client just carries the token |
| Alongside auth and rate limits | As a replacement for authentication | Firebase Auth / your IdP — see [18 · Security & Privacy](18-security-and-privacy.md) |

### 10 · 🔍 How to observe it
- Play Console → Protected with Play → Play Integrity API: request volume, verdict distribution and error rates. Look at the distribution *before* enforcing anything.
- Log the decoded verdict fields server-side (not the raw token) with the action name, and build the distribution per app version.
- Test a Play-installed build (expect `PLAY_RECOGNIZED` + `LICENSED`), a re-signed sideload (`UNRECOGNIZED_VERSION` + `UNLICENSED`), an exact Play-signed sideload (which can still be recognised but is unlicensed), and an ordinary emulator (usually no device label). `MEETS_VIRTUAL_INTEGRITY` is specifically for Google Play Games for PC.
- Alert on a sudden shift in verdict distribution after a release — it usually means a signing or upload-key change, not an attack.

### 11 · 📚 References
- Play Integrity overview: <https://developer.android.com/google/play/integrity/overview>
- Standard requests: <https://developer.android.com/google/play/integrity/standard>
- Classic requests: <https://developer.android.com/google/play/integrity/classic>
- Verdict format and field semantics: <https://developer.android.com/google/play/integrity/verdicts>
- Play Integrity setup: <https://developer.android.com/google/play/integrity/setup>
- SafetyNet Attestation shutdown announcement: <https://groups.google.com/g/safetynet-api-clients/c/qcMXTCpHReg>

---

## In-App Review and In-App Updates

Two small requests to Google Play from inside your app: "please ask this user for a rating" and "please update me". In both cases Google decides whether anything happens, and the code has to be content with that.

### 1 · In one line
Both are Play-owned UI flows your app can *request* but never control: `ReviewManager` is quota-limited and must not be triggered by a button, and `AppUpdateManager` offers a flexible (background) or immediate (blocking) update flow whose completion you must handle across process death.

### 2 · The problem it solves
**Reviews:** sending users to the Play Store to review meant a context switch most never came back from, and the resulting reviews skewed negative — people who are annoyed enough to leave the app are the ones who follow through. An in-app card raises response rate and removes the incentive to build a "rate us" dialog that filters unhappy users away from the store, which is a policy violation.

**Updates:** a meaningful share of users run months-old versions. Before in-app updates, your only lever was a hand-rolled "please update" dialog with a Play deep link, a version check against your own API, and no way to install anything.

### 3 · Example
```kotlin
// Reviews: request the flow at a natural high point; never behind a button, never rewarded.
class ReviewPrompt(
    private val manager: ReviewManager,
    private val prefs: ReviewPrefs,
) {
    fun maybeAsk(activity: ComponentActivity, signal: SatisfactionSignal) {
        // Our own gating exists because the Play quota may silently suppress the dialog.
        if (!signal.isPositiveMoment || prefs.askedWithin(days = 90)) return

        manager.requestReviewFlow().addOnCompleteListener { request ->
            if (!request.isSuccessful) return@addOnCompleteListener
            if (!activity.lifecycle.currentState.isAtLeast(Lifecycle.State.RESUMED)) {
                return@addOnCompleteListener
            }
            manager.launchReviewFlow(activity, request.result)
                .addOnCompleteListener {
                    // Completion says NOTHING about whether the card showed or what was
                    // submitted. The only correct action is to record that we tried.
                    prefs.markAsked()
                }
        }
    }
}
```

```kotlin
// Updates: flexible by default, immediate only when the old version is genuinely unsafe.
class UpdatePrompt(
    private val manager: AppUpdateManager,
    private val launcher: ActivityResultLauncher<IntentSenderRequest>,
    private val onFlexibleUpdateReady: () -> Unit,
    private val onUpdateFlowNotStarted: () -> Unit,
) {
    private val installListener = InstallStateUpdatedListener { state ->
        if (state.installStatus() == InstallStatus.DOWNLOADED) onFlexibleUpdateReady()
    }

    init {
        manager.registerListener(installListener)
    }

    fun check() = manager.appUpdateInfo.addOnSuccessListener { info ->
        if (info.updateAvailability() != UpdateAvailability.UPDATE_AVAILABLE) {
            return@addOnSuccessListener
        }

        val staleness = info.clientVersionStalenessDays() ?: 0
        val type = when {
            info.updatePriority() >= 4 && info.isUpdateTypeAllowed(AppUpdateType.IMMEDIATE) ->
                AppUpdateType.IMMEDIATE
            staleness >= 14 && info.isUpdateTypeAllowed(AppUpdateType.FLEXIBLE) ->
                AppUpdateType.FLEXIBLE
            else -> return@addOnSuccessListener
        }

        if (!start(info, type)) onUpdateFlowNotStarted()
    }

    fun onResume() = manager.appUpdateInfo.addOnSuccessListener { info ->
        when {
            info.updateAvailability() ==
                UpdateAvailability.DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS ->
                if (!start(info, AppUpdateType.IMMEDIATE)) onUpdateFlowNotStarted()
            info.installStatus() == InstallStatus.DOWNLOADED -> onFlexibleUpdateReady()
        }
    }

    private fun start(info: AppUpdateInfo, type: Int): Boolean =
        manager.startUpdateFlowForResult(
            info,
            launcher,
            AppUpdateOptions.newBuilder(type).build(),
        )

    // Call only after showing UI that lets the user choose to restart.
    fun completeFlexibleUpdate() = manager.completeUpdate()

    fun close() = manager.unregisterListener(installListener)
}
```

### 4 · Why it was designed this way
Both APIs are deliberately **advisory**. `launchReviewFlow` returns a task that completes successfully whether the dialog appeared, was dismissed, or was suppressed by quota — because telling your app what the user did would immediately be used to gate rewards on leaving a review. The API is designed so that no such logic is possible.

In-app updates come in two shapes for two different situations: flexible for "there is a better version" and immediate for "this version cannot safely continue" — the latter blocking precisely because there is no acceptable path forward.

🔵 Historical note: the monolithic `com.google.android.play:core` library is legacy. Review and update are now separate artifacts (`com.google.android.play:review` and `com.google.android.play:app-update`, each with a `-ktx` variant). Apps targeting Android 14+ had to migrate because the old library's broadcast receiver and `PendingIntent` usage violated the newer platform requirements.

### 5 · 🏗️ How it works internally
**Review.** `ReviewManagerFactory.create(context)` → `requestReviewFlow()` returns a `Task<ReviewInfo>` (pre-warming the Play UI) → `launchReviewFlow(activity, reviewInfo)` returns a `Task<Void>` that tells you only that the flow finished. The quota is time-bound, opaque and subject to change. Requirements: Android 5.0+ with the Play Store, or ChromeOS with Play.

**Updates.** `AppUpdateManagerFactory.create(context).appUpdateInfo` returns a `Task<AppUpdateInfo>` carrying:

| Field | Use |
|---|---|
| `updateAvailability()` | `UPDATE_AVAILABLE`, `UPDATE_NOT_AVAILABLE`, or `DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS` |
| `isUpdateTypeAllowed(FLEXIBLE / IMMEDIATE)` | Whether Play will permit that flow for this device/update |
| `clientVersionStalenessDays()` | Days since the update became available to this device — nullable |
| `updatePriority()` | 0–5, set per release through the Play Developer API, not in the app |

*Flexible* downloads in the background while the app stays usable; when `InstallStatus.DOWNLOADED` arrives you must prompt and call `completeUpdate()`, which restarts the app. *Immediate* shows a full-screen Play-owned UI and restarts automatically. Because an immediate update can be interrupted by process death, you must check for `DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS` in `onResume` and resume the flow.

Neither flow can be tested from a debug build sideloaded over adb: the app must be Play-installed, which in practice means internal app sharing or the internal test track.

### 6 · ⚠️ Caveats & gotchas
- 🔴 A "Rate us" button that calls `launchReviewFlow` is explicitly wrong: a quota-suppressed call produces a button that visibly does nothing. Deep-link to the store listing instead.
- 🔴 Asking "do you like the app?" before the card, or rewarding a review, violates Play policy.
- Do not modify, overlay, resize or programmatically dismiss the review card.
- Flexible updates do **not** install themselves. If you never handle `InstallStatus.DOWNLOADED`, the download sits there and the user is never updated.
- Immediate updates on a metered connection at a bad moment are a churn event. Reserve them for security fixes and hard backend incompatibilities.
- `updatePriority` is set at release time via the Developer API, not from the app, so it cannot react to something you learn later.
- Neither API works on a sideloaded build; expect `UPDATE_NOT_AVAILABLE` and a silently absent review card during local testing.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The review task result tells me if the user reviewed." | It completes identically whether the card showed, was dismissed, or was quota-suppressed. By design. |
| "Calling `launchReviewFlow` shows a dialog." | It requests one. Play decides, based on an opaque, changing quota. |
| "Flexible updates install automatically." | They download automatically. Installation needs your prompt and `completeUpdate()`. |
| "Immediate updates are safer because they force the fix." | They also force a download at a moment the user did not choose. Use priority and staleness to justify it. |
| "I can test this with `adb install`." | Both flows require a Play-installed app. Use internal app sharing or the internal track. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Review conversion | Avoids a store context switch and can improve response rate | Zero feedback signal; quota is opaque and unqueryable |
| Update reach | Real installation, not a link and a hope | Only for Play-installed apps; nothing for sideloads or other stores |
| Control | Priority and staleness let you tune aggressiveness | Priority is fixed at release; the UI is entirely Play's |
| Integration | Small, task-based APIs | Immediate updates need `onResume` resumption handling |
| Testing | Internal app sharing works well | Nothing works from a local debug install |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Review prompt after a completed, successful task | A "Rate us" menu item calling the API | Deep link to the Play listing |
| Flexible update when staleness passes a threshold | Immediate updates for ordinary releases | Flexible + your own soft prompt |
| Immediate update for a security fix or a breaking API change | Immediate updates on every launch | Priority-gated immediate |
| Your own frequency gate on top of Play's quota | Assuming the card appeared | Track "asked", never "reviewed" |

### 10 · 🔍 How to observe it
- Internal app sharing gives a Play-installed build you can genuinely test both flows against.
- `adb logcat -s PlayCore` for review/update flow lifecycle and error codes.
- Play Console → Ratings and reviews → Ratings for the review-rate effect over time (there is no per-call telemetry).
- Log which branch your update policy picked (immediate/flexible/none) plus `clientVersionStalenessDays`; this telemetry is needed to tune the thresholds.

### 11 · 📚 References
- In-app reviews (guidelines and quotas): <https://developer.android.com/guide/playcore/in-app-review>
- In-app reviews on Kotlin/Java: <https://developer.android.com/guide/playcore/in-app-review/kotlin-java>
- In-app updates: <https://developer.android.com/guide/playcore/in-app-updates>
- In-app updates on Kotlin/Java: <https://developer.android.com/guide/playcore/in-app-updates/kotlin-java>

---

## Other Google APIs worth knowing

Google offers many more ready-made parts. This section is a short tour, with one question asked of each: what do you pay for it, in download size, money, reviews by Google, or phones on which it will not work?

### 1 · In one line
A grab-bag of high-leverage APIs — ML Kit, Maps/Places, Health Connect, Nearby, Block Store, App Actions and Glance — each of which trades APK size, quota cost, policy review or GMS dependency for capability you would otherwise not ship at all.

### 2 · The problem it solves
Each of these replaces a project you could do yourself but shouldn't: an on-device OCR pipeline, a tile renderer with a routing backend, a health-data permission broker, a peer-to-peer discovery stack, a re-install credential restore path. The engineering question is never "can we build this" — it is "what does depending on it cost us in size, money, policy exposure and market coverage".

### 3 · Example
A barcode scanner from **ML Kit**, Google's library for recognising things on the phone. In its small version the recognition model is downloaded after the installation. A user standing in a shop with a bad connection may therefore meet a scanner that is not ready, and the code gives that case a name of its own.

```kotlin
// Unbundled ML Kit: the model may not be on the device yet. Feature-detect and degrade,
// never assume the first call works.
class BarcodeReader(private val scanner: BarcodeScanner) {

    suspend fun scan(image: InputImage): ScanResult = try {
        val barcodes = scanner.process(image).await()
        val values = barcodes.mapNotNull { it.rawValue }
        if (values.isEmpty()) ScanResult.NoMatch else ScanResult.Found(values)
    } catch (e: MlKitException) {
        when (e.errorCode) {
            // For the unbundled artifact this includes a model not yet available/downloaded.
            MlKitException.UNAVAILABLE -> ScanResult.ModelNotReady
            else -> ScanResult.Failed(e)
        }
    }
}

sealed interface ScanResult {
    data class Found(val values: List<String>) : ScanResult
    data object NoMatch : ScanResult
    data object ModelNotReady : ScanResult          // show "preparing scanner", offer manual entry
    data class Failed(val cause: Throwable) : ScanResult
}
```

The model-download cause of `ModelNotReady` does not exist with the bundled artifact. With an unbundled one it can occur on a fresh install before the model download completes — especially on the poor connection of a user trying to scan in a shop.

### 4 · Why it was designed this way
The recurring design axis is **where the code and models live**:

| Delivery model | Example | Trade-off |
|---|---|---|
| Bundled in the APK | `com.google.mlkit:barcode-scanning` | Larger download, works offline immediately after install |
| Delivered by Play services | `com.google.android.gms:play-services-mlkit-barcode-scanning` | Small APK, shared across apps, auto-updated — but **first use can fail or wait** while the model downloads |
| Downloaded on demand | Translation language packs, digital-ink models | Only viable model when the family is large; needs a UI for "downloading…" |
| Platform-integrated | Health Connect (part of the platform on Android 14+) | No APK cost, but behaviour depends on platform version |

The same axis appears in Maps (vector tiles rendered by GMSCore, so the SDK is thin but GMS-dependent) and in Block Store (the payload is held by Play services' backup infrastructure, not by you).

### 5 · 🏗️ How it works internally
- **ML Kit.** Bundled artifacts embed the TFLite model in the APK; unbundled artifacts call into GMSCore, which downloads and caches the model per device and shares it across apps. Unbundled builds can declare `<meta-data android:name="com.google.mlkit.vision.DEPENDENCIES" android:value="barcode" />` so the download is triggered at install time rather than at first use — which converts a first-use failure into a background install-time download. ML Kit's on-device GenAI features build on the platform's AICore/Gemini Nano runtime on supported devices only. 🧪 Treat GenAI availability as device-dependent and feature-detect it.
- **Maps and Places.** The Maps SDK renders vector tiles through Play services; restrict its Android API key by package name plus the **app-signing SHA-1** certificate fingerprint. Standard Maps SDK loads currently have an unlimited no-cost usage cap; Places, Routes and Geocoding use metered SKUs after per-SKU free caps, and Places result caching is contractually restricted. Google has changed this model before, so read the live pricing list before committing to volume.
- **Health Connect.** An on-device datastore with a permission model of its own. On Android 14+ it is part of the platform; on older versions it is an installable app. Reading health data requires per-data-type permissions *and* Play policy approval for the declared use case — a review process, not a manifest entry.
- **Nearby.** Nearby Connections gives fully offline peer-to-peer discovery and transfer over a negotiated mix of Bluetooth, BLE and Wi-Fi. It needs location-adjacent permissions and drains battery while discovering.
- **Block Store.** Stores up to **16 byte-array entries**, each at most **4 KB**, with Play services' restore infrastructure so a user restoring to a new device can be signed in without re-authenticating. Data is encrypted locally and cloud backup is optional; end-to-end encryption is used when the device and account support it.
- **App Actions, Shortcuts and Glance widgets** are surface-area APIs: they put your app into the assistant, the launcher and the home screen. Glance is the Compose-style widget API — see [22 · KMP & Beyond](22-kmp-and-beyond.md).

### 6 · ⚠️ Caveats & gotchas
- Unbundled ML models are unavailable on first use until downloaded. If your product's core flow is the scanner, bundle it.
- Maps/Places keys restricted to the wrong certificate fail only in release builds signed by Play. Register the app-signing SHA-1, not the upload-key SHA-1.
- Maps SDK loads are currently unlimited at no charge; Places, Routes and Geocoding are metered after SKU-specific free caps. Budget alerts do not cap spend, so set quota limits where the API supports them.
- Health, Wallet and some Nearby use cases require policy declarations and review; budget calendar time, not engineering time.
- Nearby discovery is a battery sink. Scope it to an explicit user-initiated session with a visible end.
- Dependency is product-specific: Maps, Nearby, Block Store and unbundled ML Kit need Play services; bundled ML Kit and Glance do not; Health Connect is platform-integrated on Android 14+ and a separate app on supported older versions.
- ML Kit is no longer a Firebase product; older tutorials referencing `firebase-ml-vision` are 🔵 obsolete.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Unbundled ML Kit is strictly better because the APK is smaller." | It trades size for a first-use availability risk that lands on your worst-connected users. |
| "Everything labelled Maps is billed the same way." | Standard Maps SDK loads are currently unlimited at no charge; Places, Routes, Geocoding and advanced map SKUs have separate meters and free caps. |
| "Health Connect is just a permission." | It is a permission model plus a Play policy review of your declared use case. |
| "Block Store is secure local storage." | It is Play-services-backed restore storage; cloud backup is optional. Local device-only secret storage is Keystore's job — see [18 · Security & Privacy](18-security-and-privacy.md). |
| "ML Kit is part of Firebase." | It was separated out; it ships under `com.google.mlkit` and `play-services-mlkit-*`. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Capability | Ships features a small team could not build | Several choices couple the feature to Play services or Google policy |
| APK size | Unbundled and on-demand options keep downloads small | First-use failure paths you must design for |
| Cost | ML Kit on-device inference and standard Maps SDK loads are currently free | Places, Routes, Geocoding and advanced map SKUs are metered |
| Policy | Standard, documented review processes | Health/Wallet reviews are slow and can reject |
| Quality | On-device models are fast and private | Model quality and API surface change between versions |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Bundled ML Kit when the feature is core | Unbundled models on a critical first-run path | Bundled, or install-time `DEPENDENCIES` metadata |
| Maps SDK for interactive maps | Maps SDK to show one fixed location | A static map image, or a geo: intent |
| Health Connect for fitness/health integrations | Health data without a reviewed use case | Do not ship it until review passes |
| Block Store for seamless re-install sign-in | Block Store for secrets needing hardware protection | Android Keystore |
| Nearby for offline P2P (queues, local multiplayer) | Nearby as a background discovery service | An explicit user-started session |

### 10 · 🔍 How to observe it
- `adb logcat -s MLKit` (and the per-feature tags) to see model download and availability transitions.
- Google Cloud console → APIs & Services → Metrics for Maps/Places request volume, plus a budget alert.
- `adb shell dumpsys package com.google.android.gms | Select-String -Pattern "module"` to see which optional GMSCore modules are actually present on a test device.
- Test every unbundled path on a **factory-reset device with a throttled network** — the most reliable way to reproduce the fresh-device `ModelNotReady` branch.

### 11 · 📚 References
- ML Kit: <https://developers.google.com/ml-kit>
- Bundled vs unbundled installation paths: <https://developers.google.com/ml-kit/tips/installation-paths>
- Maps SDK for Android: <https://developers.google.com/maps/documentation/android-sdk>
- Maps Platform pricing list: <https://developers.google.com/maps/billing-and-pricing/pricing>
- Health Connect: <https://developer.android.com/health-and-fitness/health-connect>
- Nearby: <https://developers.google.com/nearby>
- Block Store: <https://developer.android.com/identity/block-store>
- Glance widgets: <https://developer.android.com/develop/ui/compose/glance>

---

## Costs and risks of building on Google's stack

Each product in this chapter was easy to add. The last question is what it costs to have them, and what it would cost to leave.

### 1 · In one line
Firebase and Play services are the highest-leverage dependencies available to an Android team and also the deepest — the honest verdict is *use them, and pay the small ongoing tax of an abstraction layer at every boundary you might one day need to move*.

### 2 · The problem it solves
This section exists because the alternative to thinking about it is discovering it: a Firestore bill that grew 40× from one badly-placed listener, a GDPR request you cannot fulfil because the data is in an analytics estate you do not control, a market you cannot enter because push does not exist there, or a migration quote of eighteen months because `DocumentSnapshot` appears in 300 files.

### 3 · Example
The app's screens should ask "is the new checkout on?", and not "what does Firebase say?". So the app defines a small interface in its own words, a **port**. One class answers with Remote Config. A second one answers in tests, where you want no Firebase at all.

```kotlin
// A port the domain owns. Nothing Firebase-shaped crosses this line.
interface FeatureFlags {
    fun isEnabled(flag: Flag): Boolean
    fun observe(): Flow<Unit>          // "something changed", not "here is a Firebase object"
}

enum class Flag(val key: String, val default: Boolean) {
    CheckoutV2("checkout_v2_enabled", default = false),
    OfflineCart("offline_cart_enabled", default = true),
}

class RemoteConfigFlags(
    private val config: FirebaseRemoteConfig,
    // Supplied by the central fetch/activation policy; this adapter must not activate a whole
    // template merely because one consumer started collecting.
    private val activatedUpdates: Flow<Unit>,
) : FeatureFlags {
    override fun isEnabled(flag: Flag): Boolean =
        if (config.getValue(flag.key).source == FirebaseRemoteConfig.VALUE_SOURCE_STATIC) flag.default
        else config.getBoolean(flag.key)

    override fun observe(): Flow<Unit> = activatedUpdates
}

// Every feature test uses this. No Firebase project, no emulator, no network, no flakiness.
class FakeFlags(private val overrides: Map<Flag, Boolean> = emptyMap()) : FeatureFlags {
    override fun isEnabled(flag: Flag) = overrides[flag] ?: flag.default
    override fun observe(): Flow<Unit> = emptyFlow()
}
```

🔺 The version of this that is *not* worth writing is a `FirebaseAnalyticsWrapper` that exposes `logEvent(String, Bundle)`. It has the same shape as the SDK, so it buys neither testability nor portability — only an extra file.

**Balanced verdict.** For a consumer Android app primarily distributed through Play, Crashlytics, Analytics, Remote Config and FCM are strong defaults, but compare their policy, coverage and operational trade-offs with your requirements. Use Play Billing and Play Integrity where Play distribution requires them. Be genuinely deliberate about Firestore, because its billing model punishes data-model mistakes non-linearly and it is the hardest product to leave. Put a port in front of analytics, flags, push and entitlements — four small interfaces — and accept the SDK directly everywhere else. If you serve non-GMS markets, plan replacements only for the capabilities that actually require GMS/Play; do not discard Firebase SDKs that officially work without it.

### 4 · Why it was designed this way
Google's incentive is to make integration frictionless, and it succeeds: a Firebase SDK is one dependency line and works with zero configuration. Every property that makes onboarding easy — auto-initialisation, global accessors, SDK types that are convenient to pass around, a console that configures runtime behaviour — is the same property that makes exit expensive. That is not malice; it is what "batteries included" means. The counter-measure is architectural, not technical: a boundary you choose to defend.

### 5 · 🏗️ How it works internally
The four risk classes, concretely:

| Risk | Mechanism | What it looks like when it bites |
|---|---|---|
| **Lock-in** | SDK types leak into domain code: `DocumentSnapshot` in repositories, `RemoteMessage` in use cases, `Purchase` in the UI layer | Migration is a rewrite, and unit tests need Robolectric or a Firebase emulator |
| **Cost** | Firestore bills per document read; Cloud Functions bill per invocation, GB-second and egress; Places, Routes, Geocoding and advanced map SKUs are metered | A listener moved into `onStart` multiplies reads by screen entries; a Function fanning out on write multiplies invocations |
| **Privacy/policy** | Analytics ids, advertising id, crash payloads, Play Data safety declarations, deletion and export obligations | A consent regime you cannot honour because collection starts in a `ContentProvider` before your dialog |
| **Coverage** | Some capabilities require GMSCore or Play provenance; many Firebase data SDKs connect directly and do not | Non-GMS markets lose push, Maps, Integrity and Play commerce/UI, but not automatically Auth, Firestore, Storage, Crashlytics, Performance or Remote Config |

**Where the abstraction pays and where it does not.** The rule of thumb: abstract where the *domain* has a concept and the vendor has an implementation — analytics events, push messages, feature flags, entitlements, identity. Do not abstract where the vendor *is* the domain concept — there is no meaningful `PurchaseFlow` interface over `launchBillingFlow`, because nothing else could implement it.

```mermaid
flowchart LR
  UI[Feature / ViewModel] --> Port[Domain port<br/>Analytics · Push · Flags · Entitlements]
  Port --> FbAdapter[Firebase / Play adapter]
  Port --> FakeAdapter[Test fake]
  Port --> AltAdapter[HMS / self-hosted adapter]
  FbAdapter --> SDK[Firebase & Play SDKs]
  SDK --> Cloud[Google backends]
```

The measurable benefit is not hypothetical portability — it is that `RecordingAnalytics`, `FakeFlags` and `FakeEntitlements` make the majority of your feature tests plain JVM tests with no emulator, no network and no Firebase project.

### 6 · ⚠️ Caveats & gotchas
- Over-abstraction is a real cost with no payoff. A one-method interface over a one-method SDK call is ceremony.
- Free tiers end. Model your costs at 10× current traffic before launch, not after the invoice.
- Consent is not a dialog; it is a data flow. `ContentProvider` auto-init means collection can begin before your dialog exists unless you disable it declaratively.
- Play's Data safety declaration must match what your SDKs actually collect — including transitive ones you never called.
- Outages happen. Every Firebase dependency in a launch-critical path needs a defined degraded mode and a runbook entry.
- Deletion and export requests have to reach every system you feed, including Analytics and Crashlytics. Enumerate them before someone asks.
- The abstraction only helps if the domain model is vendor-neutral. A `FeatureFlags` port over a domain type called `FirestoreOrderDocument` has achieved nothing.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Firebase is free." | Analytics, Crashlytics, FCM and Remote Config are no-cost products. Firestore, Storage, Functions and paid Maps Platform SKUs are metered; standard Maps SDK loads currently have an unlimited no-cost cap. |
| "An abstraction layer means we can switch vendors." | It means you can *test*. Switching still costs; the layer decides whether it costs weeks or quarters. |
| "Lock-in is a business problem, not an engineering one." | It is created line by line, by every SDK type that crosses a module boundary. |
| "GMS-free markets are a rounding error." | They are hundreds of millions of devices. It may still be right to skip them — but as a decision, not an oversight. |
| "The SDK handles privacy compliance." | The SDK provides controls. Wiring them to your actual consent state and honouring deletion requests is entirely yours. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Velocity | Weeks of infrastructure work removed | Every removed decision is one you cannot revisit cheaply |
| Cost at small scale | Free tiers cover most apps for a long time | Metered products scale super-linearly with bad data models |
| Operations | Google runs it; no on-call for the backend | Their outage is your outage, with no lever to pull |
| Quality | Mature managed crash and push products with low setup cost | Data and delivery infrastructure live under another provider's terms |
| Portability | Ports make analytics/flags/push/entitlements replaceable | Firestore and Play Billing are not meaningfully portable at all |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Crashlytics, Remote Config and Analytics broadly; FCM where GMS is present | Rebuilding them in-house | The SDKs, behind small ports |
| Firestore for genuinely real-time collaborative data | Firestore as a general application database at scale | Your own API + Room — see [11 · Data & Persistence](11-data-and-persistence.md) |
| Ports for analytics, push, flags, entitlements | Wrapping every SDK "for symmetry" | Direct SDK use where nothing else could implement the interface |
| Budget alerts and quotas before launch | Discovering cost from an invoice | Cloud budget alerts + load-modelled estimates |
| An explicit stance on non-GMS markets | Discovering GMS dependence at launch | A capability layer, or a documented unsupported-market decision |

### 10 · 🔍 How to observe it
- Google Cloud → Billing → budget alerts on the Firebase project, plus per-service cost breakdown reviewed monthly.
- A CI check (a Konsist/ArchUnit-style rule or a plain `grep` in a build step) failing the build if `com.google.firebase.*` or `com.android.billingclient.*` types appear outside your adapter modules.
- Play Console → Monitor and improve → Policy and programs → App content → Data safety, cross-checked against the merged manifest's permissions and the SDKs listed in your dependency report.
- <https://status.firebase.google.com/> subscribed in the on-call channel, with a runbook entry per Firebase dependency.
- Count how many feature tests need Robolectric or an emulator; that number is a direct measure of how leaky your boundary is.

### 11 · 📚 References
- Firebase pricing: <https://firebase.google.com/pricing>
- Firebase privacy and data handling: <https://firebase.google.com/support/privacy>
- Firebase status dashboard: <https://status.firebase.google.com/>
- Play services availability and non-GMS considerations: <https://firebase.google.com/docs/android/android-play-services>
- Architecture and module boundaries: [09 · Architecture & Modularization](09-architecture-and-modularization.md)

---

## Precise definitions

These rows and the sections after them are for looking things up.

| Term | Precise definition | Informal gloss | Why it matters to a senior engineer |
|---|---|---|---|
| **GMS device** | A device shipping licensed Google Mobile Services — Play Store plus the `com.google.android.gms` package — having passed Google's compatibility and licensing requirements. | "Has Play services." | FCM, Play Integrity, Maps and Play-owned commerce/UI require it; core Auth, Firestore, Storage, Crashlytics, Performance and Remote Config do not, though individual Auth providers can add requirements. |
| **Non-GMS device** | An Android-compatible or Android-derived device without Google Mobile Services: AOSP builds, de-Googled ROMs, Huawei HMS devices, most China-market phones. | "Android without Google." | Either you degrade gracefully, ship a second provider, or explicitly scope those markets out. |
| **GMSCore** | The privileged, separately updated APK implementing Play services APIs in its own process, reached over Binder. | "The Google system app." | It is not part of AOSP; its version is independent of the platform API level. |
| **Firebase BoM** | A Gradle `platform()` dependency that constrains versions for the whole Firebase library family without contributing any dependency itself. | "One version table." | Prevents transitive version skew between Firebase modules; does **not** reduce dependency surface. |
| **`google-services.json`** | Build-time project configuration containing app id, project id, API key, sender id and storage bucket, converted to Android resources by the Gradle plugin. | "Config, not credentials." | The API key inside it is an identifier, not an authorisation secret. Security lives in rules, App Check and backend verification. |
| **Component discovery** | The Firebase mechanism where each SDK registers a `ComponentRegistrar` via manifest `<meta-data>`; `FirebaseApp` builds a lazy dependency graph from them at initialisation. | "Firebase's internal DI." | Explains why merely adding a dependency changes runtime behaviour and startup cost. |
| **Event taxonomy** | The governed schema of Analytics event names, parameter names and types, owners, and deprecation policy. | "The analytics contract." | Without it, typoed and dynamic names fragment reports and can exhaust the 500-name per-app-instance limit. |
| **Non-fatal** | An exception recorded deliberately while the process keeps running. | "A failure that didn't kill us." | Should represent a failed user outcome, not a retried request; otherwise it drowns the signal. |
| **Remote Config default** | The in-app fallback before a remote value for that key has been activated, or when the active template omits it. Offline/throttled fetches keep the last active remote value if one exists. | "The safe fallback." | First run and missing keys are normal, not edge cases. Defaults must be shippable on their own. |
| **Activate** | The operation that promotes an already-fetched Remote Config template into the values the app reads. | "Make fetched values live." | Splitting fetch from activate is what stops config changing under a user mid-flow. |
| **Firebase installation ID (FID)** | The id of one installation of your app, created by Firebase, and today the address to which FCM delivers. Changes on reinstall, data clear or restore. | "Push address." | It is not a user id, not a device id, and not stable enough to key anything durable. |
| **Registration token** 🔵 | The older FCM address for one app installation, subject to rotation and invalidation. Its client functions are deprecated in favour of the FID. | "Old push address." | You will meet it in existing servers, which may mix both during the move. |
| **Notification message** | An FCM payload with a `notification` key, which the SDK hands to the system tray when the app is backgrounded. | "System-drawn push." | `onMessageReceived` is **not** called for it in the background — the single most misdiagnosed FCM behaviour. |
| **Data message** | An FCM payload with only `data` keys, routed to `onMessageReceived` in foreground and background when delivered. | "App-drawn push." | The only shape you can process programmatically in every app state. |
| **Entitlement** | Durable server-side business state saying an account currently has access to a product. | "What the user may use." | A `Purchase` object is evidence for an entitlement decision, never the decision itself. |
| **Acknowledgement** | The Play Billing confirmation that your app delivered the purchased content. Not done within three days after the purchase reaches `PURCHASED` ⇒ automatic refund and revocation. | "Tell Play you delivered." | A lifecycle invariant, not an optimisation. It must survive process death and network failure. |
| **Integrity verdict** | A signed, server-decodable JSON payload describing app, device, account and environment risk signals for one request. | "Risk signal." | It says nothing about *who* the user is. Authentication and authorisation are separate concerns. |
| **Idempotence** | Applying the same logical operation twice produces the same final state as applying it once. | "Safe to retry." | FCM redelivery, RTDN redelivery, Billing reconciliation and Cloud Functions retries all require it. |

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
    Feature[Feature / ViewModel] --> Port[Domain port]
    Port --> Adapter[Firebase / Play adapter]
    Adapter --> SDK[Vendor SDK]
    SDK -->|Play-services APIs: Binder| GMS[GMSCore process]
    SDK -->|Firebase direct clients| Backend[Google backend]
    GMS --> Backend[Google backend]
```

| Component | Pattern | Why it qualifies | Participants and wiring |
|---|---|---|---|
| `GoogleApiAvailability` | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) ✅ | Collapses package presence, version comparison, signature checks and Play resolution UI into two calls. | Facade = `GoogleApiAvailability`; subsystems = `PackageManager`, GMSCore version data, Play resolution activities; client = your feature gate. Client → facade only; the facade owns the subsystems. |
| `play-services-*` client library | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) ✅ (remote proxy) | The class in your APK has the API's interface but none of its implementation; it marshals calls over Binder to another process. | Subject = the real GMSCore service; Proxy = the `GoogleApi` client class; client = app code. Dependency points app → proxy → Binder → service; the proxy owns the connection lifecycle. |
| `FirebaseApp` component discovery | [Service Locator](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#injection-or-service-locator) 🟡 | Registrars are discovered from manifest metadata and components retrieved by type from a registry. It is framework-owned, so it is *not* your app's DI container. | Registry = the Firebase component runtime inside `FirebaseApp`; services = per-product `Component`s; registrars = `ComponentRegistrar` entries; client = product SDK. |
| `FirebaseInitProvider` | [Initialisation-on-demand hook](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#singleton) 🟡 — **not** a GoF pattern | It exploits `ContentProvider` installation ordering to run before `Application.onCreate`. That is a platform mechanism, not a design pattern; `androidx.startup` generalised it. | Trigger = `ActivityThread.installContentProviders()`; initialiser = `FirebaseInitProvider`; product = default `FirebaseApp`. |
| Typed analytics port (`Analytics` + `FirebaseAnalyticsAdapter`) | [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) ✅ | A domain-shaped interface is converted into the vendor's name/`Bundle` protocol. | Target = `Analytics`; Adapter = `FirebaseAnalyticsAdapter`; Adaptee = `FirebaseAnalytics`; Client = ViewModel. Dependency points inward: the adapter depends on the SDK, the domain depends on neither. |
| `AppEvent` sealed hierarchy | Value Object ✅ + exhaustive `when` dispatch | Each event is an immutable, self-describing value that owns its own wire mapping — which is what makes the taxonomy testable. | Values = `CheckoutStarted` etc.; the sealed parent makes the taxonomy closed and the compiler enforces exhaustiveness at the adapter. |
| `FeatureFlags` port with Remote Config / fake implementations | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Interchangeable flag sources behind one interface, selected at composition time. | Context = feature/use case; Strategy = `FeatureFlags`; concrete strategies = `RemoteConfigFlags`, `FakeFlags`; client owns the interface, DI picks the implementation. |
| Remote Config fetch → activate | [Double buffering](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state) 🟡 — **not** a GoF pattern | A back buffer (fetched) is prepared while a front buffer (active) is read, and swapped explicitly. The same idea as graphics double buffering, applied to configuration. | Front = active set; back = fetched set; swap = `activate()`; producer = fetch; consumers = `getBoolean`/`getString`. |
| `ConfigUpdateListener` (real-time Remote Config) | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) ✅ | The client registers and is notified on server-side template publication. | Subject = the server-side template stream; Observer = `ConfigUpdateListener`; event = `ConfigUpdate` with `updatedKeys`; registration returns a handle you must `remove()`. |
| FCM → WorkManager handoff | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) ✅ | The push is reified into a `WorkRequest` — an object holding everything needed to run the work later, queued and executed by a separate invoker. | Command = `OneTimeWorkRequest` + input `Data`; Invoker = `WorkManager`; Receiver = `PushSyncWorker`; Client = `FirebaseMessagingService`. Uniqueness key gives idempotence. |
| `FirebaseMessagingService` | **not** a service layer despite the name 🔴 | It is an Android component callback boundary. `onMessageReceived` is a worker-thread callback with a short window and dies with the process. | Callback adapter = the service; domain receiver = a message router/use case; durable execution = WorkManager. |
| Firestore `addSnapshotListener` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) ✅ | Register a listener, receive snapshots on change, deregister via the returned registration. | Subject = the server-side query watch stream; Observer = `EventListener<QuerySnapshot>`; Event = `QuerySnapshot`; the `ListenerRegistration` is the unsubscribe token. |
| Firestore security rules | Specification 🟡 | Declarative predicates a candidate request must satisfy, composable by `match` scope. Not GoF, but a textbook specification/policy shape. | Specification = the rule expression; Candidate = `request` + `resource` + `request.auth`; Evaluator = Firebase backend; Client = SDK request. |
| `BillingClient.newBuilder(...)` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) ✅ | Optional, order-independent configuration (listener, pending purchases, auto-reconnection) assembled before a single `build()`. | Builder = `BillingClient.Builder`; Product = `BillingClient`; Director = your repository. `QueryProductDetailsParams`, `BillingFlowParams` and `AcknowledgePurchaseParams` follow the same shape. |
| Backend entitlement ledger | [Repository](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md#repository) 🟡 + Source of Truth | Durable entitlement state owned by one component; the `Purchase` object, `queryPurchasesAsync` results and RTDN are all *inputs* to it, never authorities. | Repository = server-side ledger; inputs = purchase token, Developer API response, RTDN; clients = app and backend services; authority = Play Developer API + your business rules. |
| `ReviewManager` | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) ✅ over an intentionally opaque subsystem | Two calls hide cross-process UI, quota enforcement and policy. The deliberate absence of a result is the design. | Facade = `ReviewManager`; subsystem = Play Store process + quota service; client = your app; product = a Play-owned dialog you cannot inspect. |
| `FirebaseApp` global accessors | **not** a GoF Singleton 🔴 | `FirebaseApp.getInstance()` is a registry lookup of a *named* instance; multiple named apps coexist and the lifecycle is SDK-owned. Global access is not the Singleton pattern. | Registry = `FirebaseApp`'s static name→instance map; instances = default + named apps; owner = the SDK, not your code. |

---

## 🎤 Senior-level questions

- **Q1. Why does Google Play services exist as a separate APK instead of shipping these APIs in AOSP?**
  Because a framework API is frozen at the API level it shipped in, and OEM/carrier update cycles historically added 12–18 months of latency before it reached users. Moving the implementation into a Play-updated, privileged APK decouples API availability from the platform release, so a supported capability can reach many Android versions without an OEM system update. The price is that the implementation is proprietary and licensed, which is precisely why non-GMS devices exist as a category. The secondary win was structural: one process holding one push connection for all apps instead of N sockets with N keepalive timers.

- **Q2. Why is Firebase initialised from a `ContentProvider`, and what does that cost you?**
  Providers are installed by `ActivityThread` after `Application.attachBaseContext` but before `Application.onCreate`, which guarantees `Firebase.analytics` is usable from `onCreate` onward. The cost is twofold: it runs on the cold-start critical path, and — because any startup trace beginning in `Application.onCreate` cannot see it — that cost is invisible in most teams' startup measurements. It also runs before any consent dialog can exist, which is why the documented answer for consent-gated apps is the manifest collection flags plus runtime enablement, not provider removal.

- **Q3. Why does Remote Config separate `fetch` from `activate` when `fetchAndActivate` exists?**
  So configuration cannot change under a user mid-flow. If fetched values went live immediately, the price shown on a product page could differ from the price at submit, and a feature could vanish between two screens of the same journey. The split lets the app download eagerly and swap the **whole template** at a safe boundary — next cold start, foreground, or navigation transition. `fetchAndActivate` is safe only when its completion is itself an intentional activation boundary; never block the main thread waiting for it.

- **Q4. Push notifications work in your test builds but users report that background pushes "do nothing". Diagnose it.**
  Almost certainly the payload contains a `notification` key. When the app is backgrounded, the SDK hands notification payloads to the system tray and `onMessageReceived` is not called; the `data` map, if present, arrives in the launcher `Activity`'s intent extras only when the user taps. In testing the app is in the foreground, so the callback fires and everything looks correct. The fix is to send **data-only** messages and build the notification yourself. While there, check `POST_NOTIFICATIONS` on API 33+, message priority against Doze, TTL, and whether `onDeletedMessages` is firing because more than 100 messages were pending.

- **Q5. A release ships, and 0.3% of purchases are silently refunded three days later. What happened?**
  Acknowledgement is not completing. Play auto-refunds and revokes an initial purchase left unacknowledged for three days after it reaches `PURCHASED`. The usual cause is acknowledging from the client on the `PurchasesUpdatedListener` path only: the process dies, the network fails, or the user backgrounds the app before the call lands, and nothing ever retries. The fix has two parts — acknowledge from the backend with retries after verifying with the Play Developer API, and call `queryPurchasesAsync` on every successful `BillingClient` connection so any purchase with `isAcknowledged == false` is re-submitted. Check the RTDN consumer too; an undrained Pub/Sub subscription produces exactly this signature.

- **Q6. Why is server-side verification mandatory for Play Billing rather than a best practice?**
  Because the client is not a trust boundary and, more importantly, because the client is not *present* for most of the lifecycle. Refunds, renewals, grace periods, holds, chargebacks and family-sharing changes all occur while your app is not running, and only your backend can observe them via RTDN. Even ignoring modified APKs, a client-only integration cannot answer "is this user entitled right now" after a reinstall, on a second device, or after a refund. Server verification plus a ledger is what makes those cases work at all; anti-piracy is a side effect.

- **Q7. Your Firestore bill increased 40× after a release with no user growth. Where do you look first?**
  At listener lifecycle. Firestore bills per document read, and `addSnapshotListener` charges a full read of every matched document each time it attaches — so a listener moved from a ViewModel into a Composable or into `onStart` multiplies reads by screen entries. Second: unbounded queries where a `limit()` was dropped. Third: with offline persistence enabled, a continuously registered listener disconnected for over 30 minutes is billed as a new query on reconnect (and without persistence, every reconnect is). Confirm in the Usage tab, reproduce with `setLoggingEnabled(true)`, and set a budget alert so the next one is caught in hours rather than at invoice time.

- **Q8. Crashlytics reports became unreadable after enabling R8 and adding an NDK module. What broke?**
  Two independent upload pipelines, both silently optional. Obfuscated JVM frames mean the R8 mapping file for that exact version code was not uploaded — check that the Crashlytics plugin is applied to that variant, that `mappingFileUploadEnabled` is set, and that the upload task actually ran in the same CI job that produced the artifact. Raw addresses in native frames mean the debug symbols were not uploaded — check `nativeSymbolUploadEnabled`, `debugSymbolLevel`, ABI splits, and CI credentials. Capture and symbolication are entirely separate concerns; you can have perfect capture and useless reports.

- **Q9. What is the difference between what Play Vitals and Crashlytics measure, and why do they disagree?**
  Different populations and different denominators. Vitals is measured by Play across all installs from Play, including sessions where your SDK never initialised, and expresses crash rate per daily active user against the 1.09% (crash) and 0.47% (ANR) bad-behaviour thresholds. Crashlytics only sees sessions where the SDK started, and uploads a crash on the *next* launch — so crashes followed by an uninstall are systematically under-counted, and very early startup crashes may be missed entirely. Disagreement is the expected state; use Vitals for policy and store-visibility risk, Crashlytics for diagnosis.

- **Q10. Why is Play Integrity not authentication, and what does a correct enforcement rollout look like?**
  The verdict describes the app binary, the device integrity tier, the Play licence for the signed-in Google account and optional environment signals. It never establishes *which* user is acting or what they are allowed to do. It should be one input to a server-side risk decision alongside authentication, rate limits and behavioural signals. A correct rollout is telemetry-first: collect verdicts and log the distribution without acting, understand what `UNEVALUATED` and an omitted `deviceRecognitionVerdict` look like in your real population, then introduce graduated friction, and only hard-block combinations you have measured. Note also that SafetyNet Attestation was fully shut down on 31 January 2025 — there is no fallback path.

- **Q11. Analytics dashboards stopped being comparable after a release. What is the likely cause and the structural fix?**
  Taxonomy drift: event or parameter names changed, became dynamic, or a second spelling was introduced from a different screen. Firebase Analytics enforces 500 distinct event names per app user/app instance; it is not a permanent project-wide pool, but `"view_$screenId"` can still exhaust an instance's limit and makes cross-version reports unusable. Verify what the SDK actually sends with DebugView, then confirm against BigQuery, which is the only raw export. The structural fix is a sealed `AppEvent` taxonomy behind an `Analytics` port, with a unit test asserting name uniqueness and format — so a new event is a code review, not a string literal.

- **Q12. Why does ML Kit offer both bundled and Play-services-delivered models, and how do you choose?**
  It is a download-size versus first-use-availability trade-off. Bundled models embed the TFLite model in the APK: larger download, but the feature works immediately and offline after install. Unbundled models live in Play services, shared across apps and auto-updated, so the APK stays small — but the first use can fail or wait while the model downloads, and that lands hardest on users with poor connectivity. Choose bundled when the feature is on a critical path (a scanner that *is* the product), unbundled when it is secondary, and if unbundled, declare the install-time `DEPENDENCIES` metadata so the download is requested during install rather than first requested at the initial tap.

- **Q13. How do you decide what to put behind an abstraction and what to use directly?**
  Abstract where the domain has its own concept and the vendor merely implements it — analytics events, push messages, feature flags, entitlements, identity. All four have a natural domain vocabulary, a plausible second implementation, and an obvious test fake, and it is the fake that pays for the abstraction on day one. Use the SDK directly where the vendor *is* the concept: nothing else can implement `launchBillingFlow` or Firestore's query semantics, so a wrapper with the same shape as the SDK buys nothing but a file. The observable metric is how many of your feature tests need Robolectric or an emulator.

- **Q14. A staged rollout at 5% shows a crash spike. Walk through the response.**
  Halt the rollout in the Play Console first — that stops new users receiving the build, and it is the fastest lever. It does *not* help anyone who already updated, so next disable the path with a Remote Config switch for cooperating clients and, where possible, a backend-enforced flag. Then diagnose from Crashlytics with the version-code filter, cross-check Vitals for the wider population, fix forward with a new version code, and restart a fresh staged rollout from a low percentage. Rollout percentages cannot be decreased, so "halt plus kill switch plus forward fix" is the only complete sequence.

- **Q15. Your app must ship in a market with no Google Play services. What actually breaks, and what is the plan?**
  FCM, Maps, Play Integrity, Play Billing, in-app review/updates, Block Store and unbundled ML Kit disappear. Core Auth, Firestore, RTDB, Storage, Crashlytics, Performance and Remote Config officially work without Play services, although individual Auth providers and their verification UX differ; Analytics keeps core event collection but loses some automatic insights. The plan is therefore capability-specific: replace push and store-owned commerce/UI, bundle ML models where needed, and keep the Firebase products that still meet requirements. The legitimate alternative is to declare the market unsupported — but do not base that decision on the false claim that all Firebase traffic uses GMSCore.

---

## ✅ Best practices checklist

- 🔴 **Never** trust the client. Verify Firebase ID tokens, Play purchase tokens and Play Integrity verdicts on your server, and derive identity from the token — never from a client-supplied UID.
- 🔴 **Never** gate security, entitlement or paid access on Remote Config. It is product configuration, delivered to a client you do not control.
- 🔴 **Never** block cold start on `fetchAndActivate`. Ship XML defaults that are shippable on their own and fetch asynchronously.
- 🔴 Acknowledge or consume each initial/non-renewal Play purchase within three days after it reaches `PURCHASED` (within half the duration for prepaid plans shorter than a week), from your backend with retries — and reconcile with `queryPurchasesAsync` on every successful connection.
- 🔴 Grant entitlement only after backend verification of a `PURCHASED`, non-suspended purchase. `PENDING` means the user has not paid.
- 🔴 Send **data-only** FCM messages when your code must run; a `notification` key means `onMessageReceived` is skipped whenever the app is backgrounded.
- 🔴 Hand durable or extended FCM work to `WorkManager` with `enqueueUniqueWork`; the callback is on a worker thread but its execution window is still short.
- 🔴 Test Firestore/Storage security rules in the Emulator Suite in CI. A rule ending `if request.auth != null` grants every signed-in user everything.
- 🔴 Use the **app signing** certificate, not the upload certificate, and register the fingerprint each API actually requests: Maps Android uses SHA-1; App Check uses SHA-256; Auth varies by provider.
- 🔴 Never incentivise a review, gate content or rewards on it, put the in-app review flow behind a CTA button, or ask "do you like the app?" beforehand.
- 🟠 Use the Firebase BoM and omit versions only for artifacts it actually constrains; App Distribution and other out-of-BoM SDKs still need explicit versions.
- 🟠 Depend only on the `play-services-*` and Firebase artifacts you actually use, and re-check the dependency report when adding an SDK.
- 🟠 Check `GoogleApiAvailability` at the feature boundary, not at app launch, and make the unavailable branch lead somewhere real.
- 🟠 Disable Firebase data collection in the manifest and enable it at runtime after consent; measure startup from process start so the provider's cost is visible.
- 🟠 Put a sealed, typed event taxonomy behind an `Analytics` port, with a test asserting name uniqueness and format. The 500-name limit is per app user/app instance, not a permanent project-wide pool.
- 🟠 Log `screen_view` explicitly in Compose apps; automatic screen tracking only follows `Activity` transitions.
- 🟠 Automate R8 mapping and native symbol upload in the release pipeline, and verify per release that the deobfuscation banner is clean.
- 🟠 Reserve `recordException` for failures the user actually experiences; retry-loop noise destroys the signal it is meant to provide.
- 🟠 Disable the Performance Monitoring instrumentation plugin for debug builds, and use constant trace names with low-cardinality attributes.
- 🟠 Give every feature flag an owner and an expiry date, and delete the dead branch when the rollout finishes.
- 🟠 Bind Firestore listeners to a lifecycle, bound every query with `limit()`, and prefer one-shot `get()` for data read once.
- 🟠 Treat FCM addresses (installation IDs, or tokens in older code) as things that change: upload the current one with a timestamp whenever `onRegistered` (or `onNewToken`) reports it, delete it on `UNREGISTERED`, and remove its user on sign-out.
- 🟠 Link anonymous users with `linkWithCredential` rather than signing out and in; a lost anonymous UID orphans that user's data permanently.
- 🟠 Roll out Play Integrity and App Check enforcement telemetry-first, watching the verdict distribution before acting on it.
- 🟠 Use staged rollout health gates, and pair "halt rollout" with a remotely controlled switch; enforce the switch on the backend where the affected path permits it.
- 🟠 Set Google Cloud budget alerts and quotas before launch, and model costs at 10× current traffic.
- 🟠 Keep Firebase and Play SDK types out of domain code; enforce it with a CI rule, and measure success by how few feature tests need an emulator.
- 🟠 Decide explicitly whether non-GMS markets are supported, and write the decision down where the next engineer will find it.

---

You can now send a message that your app handles correctly in every state, change a setting without a release, and say for each Google product where it runs and what your app does without it. Go on to whichever specialist chapter your app needs, or to [chapter 21](21-library-ecosystem.md), which asks the questions of the last section about every library.

---

**Previous:** [← 19 · Android Platform Internals](19-platform-internals.md) · **Index:** [README](README.md) · **Next:** [21 · The Library Ecosystem →](21-library-ecosystem.md)
