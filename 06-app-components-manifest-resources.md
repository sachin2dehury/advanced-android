# 06 · App Components, Manifest & Resources

> Android apps are not desktop programs. They are install-time declarations of entry points, resources, permissions, and process boundaries that the OS can activate after your heap has disappeared.

**In this chapter:** [Four components](#the-four-app-components) · [Launch internals](#activitythread--applicationthread--instrumentation) · [Application](#application-class) · [App Startup](#app-startup-library-androidxstartup) · [Activity](#activity) · [Intent](#intent) · [Deep linking](#deep-linking-and-app-links) · [Fragment](#fragment) · [Service](#service) · [BroadcastReceiver](#broadcastreceiver) · [ContentProvider](#contentprovider) · [Processes](#processes) · [Manifest](#the-manifest-line-by-line) · [Resources](#resources) · [Localisation](#localisation--i18n)

---

```mermaid
sequenceDiagram
participant Launcher
participant ATMS
participant AMS
participant Z as Zygote
participant App
Launcher->>ATMS: MAIN/LAUNCHER Intent
ATMS->>AMS: ensureProcess
AMS->>Z: fork
Z-->>App: new process
App->>App: ActivityThread.main + Looper.prepareMainLooper
AMS->>App: bindApplication via ApplicationThread
App->>App: install providers, Application.onCreate, launch Activity
```

## The four app components

**In one line:** Activities, services, receivers, and providers are entry points the system can start without your app already running.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for the four app components.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Activity: user-visible window/task entry; system_server owns ActivityRecord and task membership.
- Service: no-UI component for started work or Binder endpoints; modern background limits are strict.
- BroadcastReceiver: tiny event callback; manifest receivers can start a dead process for allowed broadcasts.
- ContentProvider: structured cross-process data/file boundary; initialized before Application.onCreate.
- Manifest root reason: the OS must know entry points before loading your code.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Activity | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Service | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| BroadcastReceiver | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| ContentProvider | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Manifest root reason | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
class ShareActivity : ComponentActivity() { override fun onCreate(s: Bundle?) { super.onCreate(s); handle(intent) } }
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/components/activities/intro-activities>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## ActivityThread / ApplicationThread / Instrumentation

**In one line:** Cold launch is a framework protocol: Zygote fork, ActivityThread main loop, bind application, then lifecycle dispatch.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for activitythread / applicationthread / instrumentation.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- ActivityThread.main(): creates the app main Looper and enters Looper.loop forever.
- ApplicationThread: Binder stub receiving commands from AMS/ATMS; not a Java Thread.
- Instrumentation: creates Application/Activity and calls lifecycle; tests hook here.
- ContentProviders are installed before Application.onCreate, explaining provider auto-init startup cost.
- Cross-link: see 19-platform-internals.md for system_server, Zygote, Binder, and ClientTransaction internals.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| ActivityThread.main() | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| ApplicationThread | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Instrumentation | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| ContentProviders are installed before  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Cross-link | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
class StartupTraceApp : Application() { override fun onCreate() { Trace.beginSection("app-init"); super.onCreate(); Trace.endSection() } }
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/topic/performance/vitals/launch-time>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Application class

**In one line:** Application is one instance per process; it is a lightweight process hook, not durable storage or a startup dumping ground.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for application class.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- attachBaseContext runs before onCreate and before many wrappers/split installs.
- onCreate runs once per process, including :remote services/providers.
- Heavy work here delays every cold start and many background component starts.
- Application.onTerminate is not a real production shutdown callback.
- Singletons are per-process; multi-process apps do not share them.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| attachBaseContext runs before onCreate | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| onCreate runs once per process, includ | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Heavy work here delays every cold star | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Application.onTerminate is not a real  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Singletons are per-process; multi-proc | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
class App : Application() { override fun onCreate() { super.onCreate(); if (isMainProcess()) initTinyThings() } }
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/reference/android/app/Application>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## App Startup library (`androidx.startup`)

**In one line:** App Startup replaces many library auto-init providers with one ordered Initializer graph you can make lazy.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for app startup library (`androidx.startup`).
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Problem: each SDK once added its own ContentProvider because providers run before Application.onCreate.
- Initializer<T>.create returns a component; dependencies() forms a topological order.
- Eager initialization happens from InitializationProvider metadata; lazy uses AppInitializer.initializeComponent.
- Use tools:node="remove" on metadata to disable a library initializer without removing the whole provider.
- This is a commonly missed cold-start win because provider work is invisible in app code.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Problem | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Initializer<T>.create returns a compon | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Eager initialization happens from Init | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Use tools | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| This is a commonly missed cold-start w | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
class LoggingInitializer : Initializer<Unit> { override fun create(c: Context) { Timber.plant(ReleaseTree()) }; override fun dependencies() = emptyList<Class<out Initializer<*>>>() }
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/topic/libraries/app-startup>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Activity

**In one line:** An Activity is a task/back-stack entry plus a window lifecycle, not merely a screen class.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for activity.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Lifecycle order: onCreate → onStart → onResume; leaving: onPause → onStop; onDestroy is not guaranteed before process death.
- isFinishing means final finish; isChangingConfigurations means recreation for config change.
- Launch modes standard/singleTop/singleTask/singleInstance and flags NEW_TASK/CLEAR_TOP/SINGLE_TOP/CLEAR_TASK mutate task history.
- taskAffinity and documentLaunchMode affect Recents and multi-document tasks; rarely correct casually.
- ComponentActivity adds Lifecycle, SavedStateRegistry, ActivityResultRegistry, OnBackPressed/OnBackInvoked, and Compose owners.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Lifecycle order | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| isFinishing means final finish; isChan | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Launch modes standard/singleTop/single | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| taskAffinity and documentLaunchMode af | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| ComponentActivity adds Lifecycle, Save | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
private val pick = registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri -> viewModel.use(uri) }
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/components/activities/activity-lifecycle>
- <https://developer.android.com/guide/components/activities/tasks-and-back-stack>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Intent

**In one line:** Intent is a parcelled request: explicit names a component, implicit asks PackageManager to match action/category/data/MIME.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for intent.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Filter matching: action must match; every Intent category must be in the filter; activity implicit starts require CATEGORY_DEFAULT.
- Data matching combines scheme, host, port, path, and MIME; use setDataAndType to avoid clearing one.
- PendingIntent must declare FLAG_IMMUTABLE or FLAG_MUTABLE since API 31; immutable is default-safe.
- Parcelable avoids reflection-heavy Serializable; @Parcelize generates explicit marshalling.
- API 30 package visibility means resolveActivity can return null without queries visibility.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Filter matching | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Data matching combines scheme, host, p | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| PendingIntent must declare FLAG_IMMUTA | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Parcelable avoids reflection-heavy Ser | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| API 30 package visibility means resolv | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
val pi = PendingIntent.getActivity(this, 7, Intent(this, DetailActivity::class.java), PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/components/intents-filters>
- <https://developer.android.com/training/package-visibility>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Deep linking and App Links

**In one line:** Deep links map URIs to destinations; verified App Links prove HTTPS domain ownership with assetlinks.json.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for deep linking and app links.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Intent filter uses ACTION_VIEW, CATEGORY_BROWSABLE, CATEGORY_DEFAULT, data scheme/host/path.
- Custom schemes are hijackable because any app can claim them; use HTTPS App Links for public links.
- android:autoVerify requests domain verification against /.well-known/assetlinks.json signing fingerprints.
- Debug with pm get-app-links and adb shell am start -a android.intent.action.VIEW -d URL.
- Deferred deep links are attribution/install-referrer flows, not magic platform state.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Intent filter uses ACTION_VIEW, CATEGO | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Custom schemes are hijackable because  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| android | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Debug with pm get-app-links and adb sh | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Deferred deep links are attribution/in | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
// adb shell am start -a android.intent.action.VIEW -d "https://example.com/orders/42"
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/training/app-links>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Fragment

**In one line:** Fragment is a reusable UI/back-stack unit with two lifecycles: Fragment object and shorter viewLifecycleOwner.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for fragment.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Original reason: tablet UI reuse; later reusable View UI plus child FragmentManager/back stack.
- commit schedules; commitNow executes now; commitAllowingStateLoss may drop user actions after saved state.
- IllegalStateException after onSaveInstanceState means state was already snapshotted.
- The #1 leak is observing with this or keeping binding after onDestroyView instead of viewLifecycleOwner.
- FragmentFactory, FragmentContainerView, setFragmentResult, DialogFragment are modern support pieces; retained fragments are historical.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Original reason | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| commit schedules; commitNow executes n | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| IllegalStateException after onSaveInst | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| The #1 leak is observing with this or  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| FragmentFactory, FragmentContainerView | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
viewLifecycleOwner.lifecycleScope.launch { repeatOnLifecycle(Lifecycle.State.STARTED) { vm.state.collect { render(it) } } }
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/fragments/lifecycle>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Service

**In one line:** Service is no-UI work or IPC; foreground services are user-visible and type/permission constrained.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for service.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Started vs bound: startService/onStartCommand vs bindService/ServiceConnection/IBinder.
- START_STICKY, NOT_STICKY, REDELIVER_INTENT describe restart/redelivery after kill.
- API 34 requires foregroundServiceType plus matching FOREGROUND_SERVICE_* normal permission.
- startForegroundService must call startForeground quickly or ForegroundServiceDidNotStartInTimeException/crash.
- API 26+ background service limits and API 31+ foreground-service background-start hard blocks push deferrable work to WorkManager.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Started vs bound | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| START_STICKY, NOT_STICKY, REDELIVER_IN | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| API 34 requires foregroundServiceType  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| startForegroundService must call start | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| API 26+ background service limits and  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
ServiceCompat.startForeground(this, 1, notification, ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC)
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/develop/background-work/services/foreground-services>
- <https://developer.android.com/about/versions/14/changes/fgs-types-required>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## BroadcastReceiver

**In one line:** Receiver is a tiny event entry point; do near-zero work and hand off to WorkManager or state.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for broadcastreceiver.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Manifest vs context-registered: manifest can wake a dead process for allowed broadcasts; runtime lives with registration.
- API 26 banned most implicit manifest broadcasts; explicit and documented exceptions remain.
- Ordered broadcasts are serialized and can propagate result; normal broadcasts are unordered.
- Sticky broadcasts and LocalBroadcastManager are deprecated; use Flow/SharedFlow for in-app signals.
- API 34 target requires RECEIVER_EXPORTED or RECEIVER_NOT_EXPORTED for context-registered receivers.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Manifest vs context-registered | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| API 26 banned most implicit manifest b | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Ordered broadcasts are serialized and  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Sticky broadcasts and LocalBroadcastMa | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| API 34 target requires RECEIVER_EXPORT | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
ContextCompat.registerReceiver(context, receiver, IntentFilter(ACTION), ContextCompat.RECEIVER_NOT_EXPORTED)
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/develop/background-work/background-tasks/broadcasts>
- <https://developer.android.com/about/versions/14/behavior-changes-14#runtime-registered-receivers>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## ContentProvider

**In one line:** Provider is the structured Binder data/file sharing boundary and the historical library auto-init hook.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for contentprovider.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- ContentResolver calls remote IContentProvider methods query/insert/update/delete/openFile.
- UriMatcher maps content:// authority/path patterns to codes.
- FileProvider fixes FileUriExposedException with content URIs plus FLAG_GRANT_READ_URI_PERMISSION.
- DocumentsProvider integrates with Storage Access Framework; CursorLoader is historical.
- Providers are initialized before Application.onCreate, which is why auto-init hurts startup.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| ContentResolver calls remote IContentP | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| UriMatcher maps content | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| FileProvider fixes FileUriExposedExcep | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| DocumentsProvider integrates with Stor | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Providers are initialized before Appli | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
Intent(Intent.ACTION_SEND).setData(uri).addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/topics/providers/content-providers>
- <https://developer.android.com/reference/androidx/core/content/FileProvider>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Processes

**In one line:** android:process splits components into Linux processes; useful for isolation, expensive for everything else.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for processes.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- Use multi-process for isolated WebView/crash containment or true cross-process services, not ordinary background work.
- Every process runs its own Application and has separate heap, class loading, DI graph, and singletons.
- isolatedProcess runs with restricted isolated UID for services.
- oom_adj/importance changes with foreground Activity, visible UI, FGS, service, cached states.
- ActivityManager.RunningAppProcessInfo is diagnostic, not a perfect lifecycle oracle.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| Use multi-process for isolated WebView | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Every process runs its own Application | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| isolatedProcess runs with restricted i | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| oom_adj/importance changes with foregr | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| ActivityManager.RunningAppProcessInfo  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
val name = getSystemService(ActivityManager::class.java).runningAppProcesses?.first { it.pid == Process.myPid() }.processName
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/components/processes-and-threads>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## The manifest, line by line

**In one line:** Manifest is the install-time contract for SDK behavior, permissions, features, components, backup, network, and merger.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for the manifest, line by line.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- uses-sdk: minSdk installs; targetSdk gates behavior; compileSdk is build-time API access.
- uses-permission maxSdkVersion handles platform permission replacements.
- uses-feature required controls Play filtering; mark optional hardware required=false.
- application: allowBackup, usesCleartextTraffic, networkSecurityConfig, largeHeap, hardwareAccelerated, enableOnBackInvokedCallback need review.
- android:exported is mandatory for intent-filter components since API 31; manifest merger priority is app > library > dependency with tools:replace/node/remove and placeholders.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| uses-sdk | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| uses-permission maxSdkVersion handles  | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| uses-feature required controls Play fi | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| application | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| android | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
<application android:allowBackup="false" android:usesCleartextTraffic="false" android:enableOnBackInvokedCallback="true" />
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/studio/build/manifest-merge>
- <https://developer.android.com/guide/topics/manifest/uses-sdk-element>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Resources

**In one line:** Resources are compiled entries in resources.arsc selected by configuration qualifiers and referenced by build-local int IDs.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for resources.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- resources.arsc stores type specs, entries, string pools, and style bags; AAPT2 assigns package/type/entry ints.
- Qualifier precedence is fixed by Android, not longest folder name; defaults are required.
- Density buckets mdpi→xxxhdpi scale dp; sp includes font scale and API 34+ nonlinear scaling.
- VectorDrawable trades APK size for runtime path cost; 9-patch stretches bitmaps; theme attrs resolve through ?attr/current theme.
- Resource shrinking removes unreachable entries; resource IDs are not stable across builds; use @RawRes/@StringRes annotations.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| resources.arsc stores type specs, entr | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Qualifier precedence is fixed by Andro | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Density buckets mdpi→xxxhdpi scale dp; | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| VectorDrawable trades APK size for run | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Resource shrinking removes unreachable | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
fun show(@StringRes title: Int) { textView.setText(title) }
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/topics/resources/providing-resources>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Localisation / i18n

**In one line:** i18n is resources, ICU formatting, app language state, RTL, plurals, and testing — not string concatenation.

### The problem it solves
- Android must start this work even when your process is absent; a class in your APK is not enough.
- It gives the OS, Play, and other apps a declared contract for localisation / i18n.
- It prevents every app from inventing a private lifecycle, routing, state, or resource-selection protocol.

### Why it was designed this way
| Force | Design consequence |
|---|---|
| Memory pressure | Processes/components can be killed and rebuilt; store small reconstructive state, not heap truth. |
| Frame deadline | Startup/lifecycle callbacks run on the main thread; defer non-visual heavy work. |
| Process lifecycle | The manifest and saved state are usable before your objects exist. |
| Security sandbox | Exported boundaries, permissions, URI grants, and PendingIntent identity are explicit. |
| Fragmentation | AndroidX and targetSdk gates change behavior without breaking old apps. |

### 🏗️ How it works internally
- values-<locale> and BCP-47 values-b+sr+Latn support language/script/region variants.
- API 33 LocaleManager and AppCompatDelegate.setApplicationLocales provide per-app language preferences; locales_config.xml/AGP generateLocaleConfig declares support.
- Use plurals because CLDR categories are not English singular/plural; use positional args like %1$s.
- RTL needs start/end, supportsRtl, layoutDirection; pseudolocales en-XA/ar-XB reveal expansion/RTL bugs.
- Use ICU number/date/currency formatting; translatable=false for protocol/brand constants; Locale.getDefault can be wrong for per-app locale background work.
- system_server validates the manifest record before scheduling app code.
- If no process exists, Zygote forks and ActivityThread receives a Binder transaction.
- Objects are created by framework/Instrumentation, then lifecycle callbacks are posted on the main Looper.
- Binder payloads are bounded; large extras/state surface as TransactionTooLargeException.

### Precision notes
| Detail | Why it matters | How to observe |
|---|---|---|
| values-<locale> and BCP-47 values-b+sr | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| API 33 LocaleManager and AppCompatDele | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Use plurals because CLDR categories ar | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| RTL needs start/end, supportsRtl, layo | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |
| Use ICU number/date/currency formattin | Affects correctness, startup, security, or restoration. | Use merged manifest, adb dumpsys/cmd package, Perfetto, or targeted lifecycle logs. |

### Example
```kotlin
resources.getQuantityString(R.plurals.items, count, count)
```

### ⚠️ Caveats & gotchas
- Do not assume callbacks after backgrounding; `onDestroy()` is not a durable-save signal.
- Every exported component is IPC attack surface; default to not exported and require permissions where appropriate.
- Do not put large object graphs, bitmaps, or full JSON documents in Intents/Bundles.
- Cold-start work before first draw is user-visible even if it lives in a provider or initializer.
- Multi-process means duplicate Application init, duplicate singletons, and IPC for shared state.

### 🧠 Misconceptions
- “The app starts at my Activity constructor.” Actually launch is Zygote → ActivityThread → bindApplication → provider/Application init → component launch.
- “A manifest declaration is boilerplate.” It is the OS security/routing contract.
- “If it works on my device, the resolver/resource picker is deterministic enough.” It depends on installed packages and configuration.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| System-mediated entry and restoration | Lifecycle is externally driven and easy to misunderstand |
| Works across apps/processes/devices | Manifest/resource mistakes fail at runtime on specific configs |
| Tooling can inspect contracts | Merged library declarations can surprise you |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the platform contract when the OS or another app must reach you | Avoid exported or process-wide machinery for in-app-only calls |
| Use small IDs/URIs/state and reload durable data | Avoid carrying data blobs through Binder |
| Use AndroidX replacements for lifecycle-safe APIs | Avoid deprecated historical APIs except for legacy maintenance |

### 🔍 How to observe it
- Android Studio merged manifest and APK Analyzer.
- `adb shell dumpsys package <package>` and `adb shell dumpsys activity`.
- Perfetto/Macrobenchmark for startup, frame, and provider cost.
- Log lifecycle/process name only in debug builds.

### 📚 References
- <https://developer.android.com/guide/topics/resources/localization>
- <https://developer.android.com/guide/topics/resources/app-languages>
- <https://developer.android.com/guide/components/fundamentals>
- <https://developer.android.com/guide/topics/manifest/manifest-intro>

---

## Production review appendices

**In one line:** These tables are the code-review version of the chapter: what to inspect before shipping a component, manifest, resource, or localisation change.

### Activity tasks/back stack audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Activity Result API audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Intent filters audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### PendingIntent security audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Deep links and App Links audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Fragment view lifecycle audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Started and bound services audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Foreground services API 34+ audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Broadcast receivers API 26/34 audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### ContentProvider and FileProvider audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Multi-process components audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Application startup audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### App Startup initializers audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Manifest merger audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Resource qualifiers audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Density and vector assets audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Themes and attributes audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Configuration changes audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Per-app languages audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### Plural and ICU formatting audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### RTL and pseudolocales audit
| Question | Correct answer | Failure signal |
|---|---|---|
| Can the OS start it from a dead process? | Manifest/Intent/state path is explicit and tested from cold start. | Works only after navigating inside the app. |
| Is the Binder payload small? | Pass IDs, URIs, and small primitive state. | TransactionTooLargeException, lost results, slow launch. |
| Is the security boundary explicit? | exported=false by default; permissions/grants/immutable PendingIntent where needed. | Unexpected external launch, mutable PendingIntent, broad provider. |
| Is process death handled? | ViewModel is not durable truth; saved state/disk reconstruct. | Rotation works but adb am kill loses destination/form. |
| Is startup work visible in traces? | Provider/Application/Initializer work is traced and delayed if possible. | Macrobenchmark cold startup regresses without code in Activity. |
| Is there a debug command? | adb or dumpsys command is documented in PR/test notes. | Behavior cannot be reproduced outside a happy-path tap. |

### ADB cookbook
- `adb shell am start -W -n com.example/.MainActivity`
- `adb shell am start -a android.intent.action.VIEW -d "https://example.com/orders/42"`
- `adb shell pm get-app-links com.example`
- `adb shell pm verify-app-links --re-verify com.example`
- `adb shell cmd package query-intent-activities -a android.intent.action.SEND -t text/plain`
- `adb shell dumpsys activity activities`
- `adb shell dumpsys activity services com.example`
- `adb shell dumpsys activity broadcasts`
- `adb shell dumpsys package com.example`
- `adb shell ps -A ^| findstr com.example`
- `adb shell cmd uimode night yes`
- `adb shell am kill com.example`

### Honesty tags used in this chapter
| Tag | Meaning here |
|---|---|
| 🟢 | Modern default: Activity Result APIs, WorkManager for deferrable work, HTTPS App Links, ViewModel/SavedState-aware routing. |
| 🟠 | Depends: services, custom task affinities, Data/URI sharing, multi-process, Data Binding-era patterns. |
| 🔺 | Rarely correct: largeHeap, manual configChanges, exotic launch modes, custom schemes for public auth. |
| 🔵 | Historical: CursorLoader, retained fragments, JobIntentService, legacy Nav2 paths referenced for migration. |
| 🔴 | Deprecated/anti-pattern: IntentService, LocalBroadcastManager, sticky broadcasts, file:// sharing, startActivityForResult for new code. |

### Failure-mode flashcards
#### Activity duplicate instance after notification
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### singleTop onNewIntent ignored
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### CLEAR_TOP removed unsaved screens
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### PendingIntent mutable hijack
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### resolveActivity null on API 30 visibility
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### Intent extras too large
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### App Link verification stale fingerprint
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### custom scheme hijacked
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### Fragment binding leaked
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### commit after state saved
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### FGS type permission missing
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### FGS not promoted in five seconds
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### background FGS start blocked
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### receiver flag missing on API 34
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### broadcast onReceive ANR
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### provider opened database before Application
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### FileUriExposedException
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### remote process initialized full DI
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### allowBackup copied secrets
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### uses-feature filtered tablets
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### resource ID persisted to disk
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### wrong qualifier selected
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### vector too complex
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### Locale.getDefault stale
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### plural rule wrong
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### RTL left/right bug
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### pseudolocale truncation
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### largeHeap hid leak
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### configChanges stale resources
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.

#### manifest placeholder collision
- **Symptom:** production behavior differs by process state, API level, locale, device class, or installed apps.
- **Root cause:** the platform contract was treated as an implementation detail instead of tested state.
- **Fix:** reduce payloads, make boundaries explicit, move durable state to disk/server, and validate through adb/Perfetto.
- **Observation:** add a one-command repro to the PR or regression test notes.


## 🔬 Precise definitions & deeper internals

**Precise definitions used in this chapter:**

| Term | Rigorous definition | Informal gloss |
|---|---|---|
| **App component** | A manifest-addressable class whose lifecycle can be scheduled by system_server through Binder without an existing in-process object. | An OS entry point. |
| **Cold start** | Launch where the target app process does not exist, so Zygote forks and `ActivityThread.main()` runs. | Process + app + first screen startup. |
| **Warm start** | Process exists but target Activity must be recreated or brought forward. | Existing process, new screen work. |
| **Hot start** | Process and Activity object mostly exist; the system resumes/foregrounds it. | Resume from memory. |
| **Exported component** | A component whose Binder entry can be reached by callers outside the app UID, subject to permissions and intent resolution. | Cross-app callable surface. |
| **Task** | A system_server-managed stack of Activity records representing user navigation history, possibly spanning apps. | What Back walks through. |
| **Resource qualifier** | A configuration predicate attached to a resource directory and evaluated in Android's fixed precedence order. | `values-night`, `layout-sw600dp`, etc. |
| **Memory leak vs retention vs churn** | Leak = unreachable-by-design object kept by an unintended strong reference; retention = intentionally longer lifetime; churn = repeated allocation/free causing GC. | Different memory failures, different fixes. |

### End-to-end: `startActivity()` to `Activity.onCreate()`

1. App code calls `Context.startActivity(intent)`; `Instrumentation.execStartActivity()` packages the request.
2. The request crosses Binder to `ActivityTaskManagerService` in system_server.
3. ATMS asks PackageManager to resolve the component if the Intent is implicit, then checks `exported`, permissions, user/profile, package visibility, and background-start policy.
4. ATMS updates or creates a task and an `ActivityRecord`; launch flags and launch mode decide whether an existing record receives `onNewIntent()` or a new one is created.
5. If the process is missing, ActivityManager asks Zygote to fork. The child enters `ActivityThread.main()`, prepares the main `Looper`, and calls `attachApplication()`.
6. system_server calls the app's `ApplicationThread` Binder. `ActivityThread` handles `bindApplication`, creates `LoadedApk`, installs providers, creates `Application`, runs `attachBaseContext()`, then `Application.onCreate()`.
7. A `ClientTransaction` schedules Activity creation. `Instrumentation.newActivity()` constructs the class, `Activity.attach()` wires window/token/resources, and `callActivityOnCreate()` invokes your `onCreate()`.
8. The first draw is not complete at `onCreate()`; the window must traverse measure/layout/draw and report first frame.

### End-to-end: implicit Intent resolution

1. PackageManager starts with candidates whose intent filters contain the requested action.
2. It rejects filters missing any category present in the Intent. For Activity resolution, `CATEGORY_DEFAULT` is required for ordinary implicit starts.
3. It evaluates data: scheme first, then host/port/path, then MIME. `setData()` and `setType()` can clear each other; `setDataAndType()` preserves both.
4. It applies package visibility filtering from API 30+, user/profile availability, enabled state, instant app rules, domain verification state, and preferred activities.
5. The resolver returns zero, one, or many matches. Zero means `resolveActivity()` is null or `ActivityNotFoundException`; many means chooser/default handling.

### End-to-end: resource lookup

1. Kotlin/Java code references an int like `R.string.title`; that int is build-local package/type/entry identity.
2. `ResourcesImpl` receives the current `Configuration` from the app context: locale list, layout direction, density, night mode, smallest width, API level, etc.
3. Android eliminates resource candidates whose qualifiers contradict the configuration.
4. It applies qualifier groups in the platform-defined order, not by longest folder name.
5. For numeric qualifiers, the best match is usually the closest not-greater match; density has special scaling rules to prefer appropriate bitmap quality.
6. The chosen entry may be a direct value or a reference/theme attribute. `?attr/foo` resolves through the active `Theme` style bag chain at read time.
7. Caches are invalidated on configuration changes; caching resolved colors/dimensions across configuration changes causes stale UI.

### End-to-end: ContentProvider startup cost

1. During `bindApplication`, before `Application.onCreate()`, ActivityThread installs providers declared for the process.
2. Each provider class is loaded, constructed, attached to a context, and `onCreate()` runs on the main thread.
3. Library auto-init providers use this ordering to run before app code; that is why multiple SDK providers appear as cold-start cost even when no Activity references them.
4. AndroidX Startup reduces this to one provider plus metadata-discovered `Initializer` graph, but eager initializers still run on the cold path.

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
    Caller[Launcher / other app / OS event] --> Intent
    Intent --> Resolver[PackageManager resolver]
    Resolver --> Component[Activity/Service/Receiver/Provider]
    Component --> Lifecycle[Framework lifecycle callback]
    Resources --> Theme
    Initializer --> AppStartup[InitializationProvider]
```

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `Intent` resolution | [Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | The Intent is a serializable request for work, but the receiver is resolved dynamically by PackageManager rather than held directly. | Command = `Intent`; Invoker = `Context`/system_server; Receiver = component; Dispatcher = `ActivityTaskManagerService`/PackageManager. |
| Activity lifecycle callbacks | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) ✅ | Framework owns the algorithm and calls overridable hooks in fixed order. | Abstract algorithm = framework launch/resume/stop; Hooks = `onCreate`, `onStart`, `onStop`; Concrete class = your Activity. |
| `Instrumentation` creation | [Factory Method](../android-design-patterns/03-creational-patterns.md#factory-method) 🟡 | Framework delegates Activity/Application construction through overridable creation methods. | Creator = `Instrumentation`; Products = `Activity`/`Application`; Client = `ActivityThread`. |
| App Startup `Initializer` graph | [Dependency Graph / Initialization pattern](../android-design-patterns/06-architectural-patterns.md) 🟡 | Each initializer declares dependencies; AndroidX topologically orders creation. | Node = `Initializer<T>`; Owner = `AppInitializer`; Eager trigger = `InitializationProvider`; Edges = `dependencies()`. |
| `ContentResolver` → `ContentProvider` | [Proxy](../android-design-patterns/04-structural-patterns.md#proxy) ✅ | The caller talks to a local facade/proxy while Binder invokes a provider in another process. | Proxy = `ContentResolver`/Binder proxy; Real subject = provider; Boundary = `IContentProvider`. |
| `UriMatcher` inside providers | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | URI patterns select one of several query/open/update algorithms. | Context = provider method; Strategy key = matcher code; Concrete strategy = branch handling each URI. |
| `PendingIntent` | [Capability / Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | It stores a future operation executable by another UID with creator identity; not a pure GoF command because AMS owns identity and equality. | Command token = `PendingIntentRecord`; Invoker = notification/alarm/other app; Receiver = target component; Authority = system_server. |
| Manifest merger | [Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Higher-priority manifests/tools directives decide whether to accept, replace, remove, or delegate lower entries. | Handlers = app/flavor/library manifests; Context = merger model; Request = element/attribute. |
| Resource qualifier lookup | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | Runtime configuration chooses one resource variant from a family. | Context = `ResourcesImpl`; Strategies = qualified resource entries; Selector = `Configuration`. |
| `RecyclerView.Adapter` naming note | **Not relevant here** | The SDK often uses “Adapter” loosely; see chapter 08 where `RecyclerView.Adapter` is closer to factory + data source than GoF Adapter. | Misleading name = `Adapter`; actual participants differ from Target/Adaptee. |

---

## 🎤 Senior-level questions

### 1. Why does Android require manifest declarations for components instead of discovering classes at runtime?
The OS must route Intents, enforce exported/permission boundaries, filter Play installs, and start processes before your code is loaded. PackageManager parses the manifest at install time into system_server state, so ATMS/AMS can decide whether a request is legal without trusting app code. Runtime classpath scanning would be slow, impossible before process start, and unsafe because the app could lie after install. The trade-off is manifest complexity and merger surprises, which is why reviewing the merged manifest is a release requirement.

### 2. A cold start regressed after adding an analytics SDK, but no Activity code changed. Where do you look?
Inspect the merged manifest for new providers and AndroidX Startup metadata. Providers are installed during `ActivityThread.handleBindApplication()` before `Application.onCreate()`, so SDK auto-init can add class loading, disk reads, or network setup to the critical path. Use Perfetto or Macrobenchmark startup traces and add trace sections in `Application`/initializers. If safe, remove eager metadata with `tools:node="remove"` and initialize lazily after consent or first frame.

### 3. Why is `PendingIntent.FLAG_IMMUTABLE` a security default rather than just an API requirement?
A `PendingIntent` lets another process trigger an operation under the creator's identity. If it is mutable, the invoker can fill or modify parts of the wrapped Intent, which can become a confused-deputy bug. Since API 31 the platform forces developers to choose mutability so the security boundary is explicit. Use mutable only for features that require fill-in data, such as inline replies.

### 4. Production crash: `TransactionTooLargeException` appears during `onStop()`, but the developer only added extras earlier. Diagnose it.
Binder transactions share a bounded buffer, and lifecycle state saving can combine view hierarchy state, Fragment state, Intent extras, and saved-state providers into one transaction. The crash may surface during stop/save even if the oversized payload was placed in an Intent or Bundle earlier. Replace blobs with IDs or content URIs, move data to disk/Room/files, and audit `onSaveInstanceState`, Fragment arguments, and Activity results. Treat a few hundred KB total saved state as a practical ceiling.

### 5. Why are ContentProviders initialized before `Application.onCreate()`?
Providers are cross-process entry points; another app may call a provider without launching any Activity. The framework must install providers during process binding so the process can answer `ContentResolver` Binder calls immediately. Libraries exploited this guaranteed early hook for auto-initialization. The trade-off is startup cost before app code can defer or order work, which AndroidX Startup tries to centralize.

### 6. An implicit email Intent works on Android 9 but `resolveActivity()` returns null on Android 14. What changed?
Package visibility filtering introduced in API 30 means your app cannot freely query every installed package. Even if an email app exists, PackageManager may hide it unless the query is visible through `<queries>`, an explicit package, or another visibility rule. Also confirm the Intent has correct action, data scheme/MIME, and categories. The fix is to declare narrow `<queries>` entries for real integrations and still handle null/`ActivityNotFoundException`.

### 7. Why are App Links safer than custom schemes?
Custom schemes are first-come, many-app claimable strings; Android cannot know that `mybank://` belongs to your bank. App Links use HTTPS plus Digital Asset Links at `/.well-known/assetlinks.json` to bind a domain to a package name and signing certificate. The system can then prefer verified handlers and reduce hijacking. Verification does not authorize the user or validate business data; the app still must authenticate and check server-side permissions.

### 8. A Fragment leaks after navigating away from a View screen. What is the most likely lifecycle mistake?
The Fragment object may remain on the back stack after its view is destroyed. If LiveData/Flow observation uses the Fragment as `LifecycleOwner`, or a binding is kept after `onDestroyView()`, the destroyed view tree remains strongly reachable. Use `viewLifecycleOwner`, `viewLifecycleOwner.lifecycleScope`, and clear `_binding` in `onDestroyView()`. LeakCanary will usually show a path from Fragment/observer to the old View.

### 9. Why is `android:process` rarely the right answer for background work?
A separate process does not bypass background execution limits or LMKD. It duplicates `Application` initialization, class loading, DI graphs, caches, and singletons, then forces Binder/Parcel/ContentProvider IPC for shared state. It is justified for isolation, crash containment, or true remote IPC, not for making work “more background.” Use WorkManager, foreground services with valid type, or user-initiated jobs depending on the user-visible requirement.

### 10. Why must resource IDs not be persisted?
`R` integers are assigned by the build's resource table and can change when resources are added, removed, split, or optimized. They are stable enough within one installed build for code references, not as database/server/file identifiers. Persist semantic names, server IDs, enum strings, or your own stable keys. If dynamic lookup is unavoidable, store a resource entry name and resolve carefully with fallbacks.

## ✅ Best practices checklist

- [ ] [Hard rule] Declare every OS-startable component in the manifest with the narrowest `android:exported` value.
- [ ] [Hard rule] Keep `Application.onCreate()`, providers, and App Startup initializers tiny; defer non-critical SDK work until after first draw.
- [ ] [Hard rule] Use immutable `PendingIntent`s unless a platform feature explicitly requires mutation.
- [ ] [Hard rule] Pass IDs, URIs, and small primitives through `Intent`/`Bundle`; never pass bitmaps, large lists, or full JSON.
- [ ] [Hard rule] Use `FileProvider` plus URI grants instead of `file://` paths.
- [ ] [Hard rule] Declare foreground-service types and matching `FOREGROUND_SERVICE_*` permissions for API 34+ targets.
- [ ] [Hard rule] Register runtime receivers with `RECEIVER_EXPORTED` or `RECEIVER_NOT_EXPORTED` for API 34+ targets.
- [ ] [Hard rule] Provide default resources for all required strings/layouts/drawables; qualifiers are alternatives, not replacements.
- [ ] [Hard rule] Never persist generated resource IDs across installs/builds; persist semantic keys instead.
- [ ] [Hard rule] Use plurals, positional formatting, ICU formatters, and `start`/`end` for localized UI.
- [ ] [Judgement call] Use custom schemes only for private/fallback integrations; prefer verified HTTPS App Links for public links.
- [ ] [Judgement call] Add `android:process` only for isolation/crash-containment cases that justify duplicate initialization and IPC.
- [ ] [Judgement call] Use manifest merger directives surgically and review the merged manifest for every release variant.
- [ ] [Judgement call] Prefer vector drawables for simple scalable art; rasterize or simplify complex hot-path vectors.
- [ ] [Judgement call] Use `largeHeap` only after profiling proves a narrow, unavoidable memory requirement.

**Next:** [07 · Lifecycle, ViewModel, Navigation & Process Death →](07-lifecycle-viewmodel-navigation.md)

