# 🤖 Advanced Android — The Deep Guide (Kotlin · Compose · Platform)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This guide takes you from your first line of Kotlin to professional Android work: building an app that survives rotation and bad networks, finding out why it is slow, shipping it safely, and explaining your decisions. Each subject starts with a concrete situation, builds up to real code, and then goes down to what the compiler and the operating system do.

It covers how Android itself works. Its companion, [Design Patterns for Android Developers](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md), covers how to structure code.

---

## 🧭 Choose Your Path (Start in 2 Minutes)

**New to Android or Kotlin? Open [00 · Introduction](00-introduction.md)** and then follow this route.

The guide has 32 chapters and about a million words, code included. At 200 words a minute, that is some 85 hours of reading alone. So do not aim to finish it. Work through a stage, use it in an app of your own, and come back for the next one.

| Stage | Read, in this order | Afterwards you can | Leave for later |
|---|---|---|---|
| **1. The language** | [00](00-introduction.md) → [01](01-kotlin-language-deep-dive.md) Part 1 → [02](02-kotlin-stdlib-and-apis.md) Parts 1–2 → [03](03-coroutines-and-flow.md) | Read ordinary app code, model data, run slow work without freezing the screen | The other parts of 01 and 02 |
| **2. A screen that survives** | [06](06-app-components-manifest-resources.md) → [07](07-lifecycle-viewmodel-navigation.md) → [04](04-compose-internals-and-state.md) → [05](05-compose-ui-performance-and-adaptive.md) | Build a screen that keeps its state through rotation and after Android stops the app | Compose compiler and snapshot internals |
| **3. An app with data** | [09](09-architecture-and-modularization.md) → [10](10-dependency-injection.md) → [11](11-data-and-persistence.md) → [12](12-networking-serialization-images.md) → [13](13-concurrency-and-background-work.md) | Structure an app, store data, call a server, schedule background work | Splitting an app into many modules |
| **4. Ready to ship** | [16](16-gradle-build-r8-delivery.md) → [17](17-testing.md) → [18](18-security-and-privacy.md) → [23](23-authentication-and-identity.md) → [27](27-cicd-github-actions-jenkins-release.md) | Build a release, test it, protect it, sign users in, automate publishing | Writing Gradle plugins; Jenkins unless you use it |
| **5. Healthy in production** | [14](14-performance-and-memory.md) → [15](15-crash-anr-and-observability.md) → [19](19-platform-internals.md) → the rest of [01](01-kotlin-language-deep-dive.md) and [02](02-kotlin-stdlib-and-apis.md) | Find the cause of slowness, leaks, crashes and freezes | |
| **6. When you need it** | [08](08-view-system-and-recyclerview.md) XML screens · [20](20-firebase-and-play-services.md) Firebase · [21](21-library-ecosystem.md) libraries · [22](22-kmp-and-beyond.md) other devices · [24](24-library-design-and-publishing.md) publishing · [28](28-media-exoplayer-mediaplayer-pipeline.md) media · [29](29-ndk-jni-native-and-16kb-pages.md) native code · [30](30-graphics-shaders-camera-and-connectivity.md) camera, graphics, Bluetooth | Work in that area | Whatever your app does not use |
| **7. Judgement** | [25](25-best-practices-and-design-process.md) → [31](31-ab-testing-and-experimentation.md) → [26](26-cheatsheet-and-interview.md) | Lead a design, review code, find out whether a change worked, explain your choices in an interview | The second half of 31 |

```mermaid
flowchart LR
    A["1 · Language<br/>00 01 02 03"] --> B["2 · Screens<br/>06 07 04 05"]
    B --> C["3 · Data<br/>09 10 11 12 13"]
    C --> D["4 · Shipping<br/>16 17 18 23 27"]
    D --> E["5 · Production<br/>14 15 19"]
    E --> G["7 · Judgement<br/>25 31 26"]
    B -.->|"when needed"| F["6 · Specialist topics<br/>08 20 21 22 24 28 29 30"]
    F -.-> G
```

The order follows the chapter numbers with a few exceptions. 06 and 07 come before 04, because a Compose screen runs inside an Activity and you need to know how long that lives. If your app has XML layouts, read 08 straight after stage 2. The **Next** link at the end of a chapter follows the numbers, so use this table on your first pass.

**How to read a chapter.** On a first visit read the opening and, in each topic, the summary, the problem, the example and the caveats. Skip the sections about internals. Go back to them when something surprises you, because then you will have a question that they answer.

---

## 🗺️ Reading paths

These shorter paths are for people who already build Android apps and have one goal. They assume stages 1 and 2 above.

| Your goal | Path |
|---|---|
| **Interview preparation (senior or staff)** | 00 → 01 → 03 → 04 → 07 → 09 → 14 → 19 → 27 → 28 → 31 → 26 |
| **Make an existing app faster** | 14 → 05 → 04 → 16 → 13 → 29 |
| **Find the cause of crashes and freezes** | 14 → 15 → 13 → 16 |
| **Modernise an app with XML views or RxJava** | 08 → 03 → 04 → 09 → 07 → 16 |
| **Start a new production app** | 25 → 09 → 10 → 11 → 12 → 05 → 17 → 27 |
| **Design a single feature** | 25 → 09 → 06 → 07 → 17 |
| **Find out whether a change worked (A/B testing)** | 15 → 20 → 31 |
| **Understand the operating system and native layer** | 19 → 29 → 06 → 13 → 14 → 18 |
| **Automate builds and releases** | 27 → 16 → 17 → 15 → 20 → 24 |
| **Build audio or video playback** | 28 → 13 → 14 → 12 → 30 |
| **Build camera, custom graphics, Bluetooth or NFC features** | 30 → 29 → 14 → 18 |
| **Choose libraries** | 21 → then the chapter on that subject |
| **Know Kotlin thoroughly** | 01 → 02 → 03 |
| **Publish a library or SDK** | 24 → 09 → 16 → 17 → 27 |
| **Strengthen security and sign-in** | 18 → 23 → 16 → 19 → 27 |

---

## 📚 The 32 chapters

Grouped by subject, for looking things up. The names in the last column are topics you will learn there; you are not expected to know them already.

### Foundations
| # | Chapter | What's inside |
|---|---------|---------------|
| 00 | [Introduction](00-introduction.md) | What happens when you tap an app, the words every chapter uses, the five pressures behind Android's design, and your reading route |
| 01 | [Kotlin Language Deep Dive](01-kotlin-language-deep-dive.md) | From a first program to classes, null safety, lambdas and errors · then generics and delegation · then what the compiler generates (K2, `inline`, value classes) · Java interop and library design |
| 02 | [Kotlin Stdlib & Everyday APIs](02-kotlin-stdlib-and-apis.md) | Collections, text, numbers and ranges · failures, time, dates and files · `SystemClock` and `java.time` · then sequences, `ArrayMap`/`SparseArray`, persistent lists, threads and the memory model, and what the library costs |
| 03 | [Coroutines & Flow](03-coroutines-and-flow.md) | CPS state machines · `Job` lifecycle · structured concurrency · cooperative cancellation · dispatchers · cold vs hot · `StateFlow`/`SharedFlow`/`Channel` · `WhileSubscribed(5_000)` · testing |

### UI
| # | Chapter | What's inside |
|---|---------|---------------|
| 04 | [Compose Internals & State](04-compose-internals-and-state.md) | The `Composer` & `$changed` bitmasks · the **gap-buffer `SlotTable`** · the snapshot MVCC system · `derivedStateOf` · side effects · stability & strong skipping · the three phases · `Modifier.Node` |
| 05 | [Compose UI, Performance & Adaptive](05-compose-ui-performance-and-adaptive.md) | Recomposition debugging · compiler metrics · lazy layouts · animation · gestures · Material 3 · **edge-to-edge** · **predictive back** · window size classes · foldables · accessibility |
| 08 | [The Classic View System & RecyclerView](08-view-system-and-recyclerview.md) | A width of zero and a star that will not go away, explained · **measure, layout, draw** · custom views · touch dispatch · View Binding · **RecyclerView and its four-level cache** · `DiffUtil` · mixing Views and Compose · then Data Binding, Epoxy and Lottie, for code you inherit |

### Platform & app model
| # | Chapter | What's inside |
|---|---------|---------------|
| 06 | [App Components, Manifest & Resources](06-app-components-manifest-resources.md) | Activity/Service/Receiver/Provider · launch modes & tasks · intent resolution · `PendingIntent` · **deep links & App Links** · processes · manifest merger · resource qualifiers · **localisation & per-app language** · App Startup |
| 07 | [Lifecycle, ViewModel, Navigation & Process Death](07-lifecycle-viewmodel-navigation.md) | `LifecycleRegistry` · config changes · **`ViewModel` internals** · `SavedStateHandle` vs process death · LiveData vs StateFlow · **Navigation 3** · Nav2 migration · predictive back |
| 19 | [Platform Internals](19-platform-internals.md) | Zygote & COW · `system_server` · **Binder** & the 1 MB buffer · ART (JIT+AOT+profiles) · GC · **LMKD & `oom_adj`** · the rendering pipeline · input · FBE & direct boot · SELinux |

### Architecture & data
| # | Chapter | What's inside |
|---|---------|---------------|
| 09 | [Architecture & Modularization](09-architecture-and-modularization.md) | UDF · state modelling · events debate · repository & offline-first · use cases · **module topologies** · `api` vs `implementation` · dynamic features · architecture anti-patterns |
| 10 | [Dependency Injection at Scale](10-dependency-injection.md) | **Dagger's generated graph** · scopes & `DoubleCheck` · multibindings · assisted injection · **Hilt components & bytecode transform** · Koin trade-offs · DI's cold-start cost |
| 11 | [Data & Persistence](11-data-and-persistence.md) | A note that disappears, repaired until it survives · choosing storage · **DataStore** · **Room**: tables, queries, how a `Flow` learns of changes, migrations · files and scoped storage · **offline-first & sync** · then Paging 3, encrypted storage, `SharedPreferences`, Firestore, SQLDelight |
| 12 | [Networking, Serialization & Images](12-networking-serialization-images.md) | One request from the tap to the screen, and its failures · Retrofit · kotlinx.serialization · **OkHttp**: timeouts, connections, interceptors, caching · **login & token refresh** · TLS and pinning · connectivity · bitmap memory and Coil · then Glide, Ktor, Moshi, Gson, Protobuf and gRPC |

### Runtime quality
| # | Chapter | What's inside |
|---|---------|---------------|
| 13 | [Concurrency, Background Work & Platform Limits](13-concurrency-and-background-work.md) | Threads & priorities · **`Handler`/`Looper`/`MessageQueue` internals, sync barriers, `Message` pool** · `Choreographer` · executors · **WorkManager internals** · JobScheduler · AlarmManager · Doze & standby buckets · notifications |
| 14 | [Performance, Memory & Leaks](14-performance-and-memory.md) | Cold-start timeline & TTID/TTFD · **Baseline Profiles** · jank & frame pipeline · Perfetto · Macro/Microbenchmark · ART GC · **the leak catalogue** · **LeakCanary internals** · battery · app size |
| 15 | [Crashes, ANRs & Observability](15-crash-anr-and-observability.md) | Crash paths · **ANR timeouts & reading traces** · `ApplicationExitInfo` · StrictMode · Timber · **Crashlytics internals** · Play Vitals thresholds · analytics taxonomy · Firebase Performance |

### Engineering process
| # | Chapter | What's inside |
|---|---------|---------------|
| 16 | [Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md) | The 3 phases · task inputs/outputs · **build cache, configuration cache & every other cache** · **writing Gradle plugins & convention plugins** · version catalogs · **KAPT vs KSP** · variants · **R8 & keep rules** · AAB & splits · lint/ktlint/detekt · CI |
| 27 | [CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) | Ephemeral vs stateful runners & OOM math · read-only PR vs read-write `main` remote cache · **GitHub Actions (`setup-gradle`, Merge Queues, keyless OIDC, sharded GMD)** · **Enterprise Jenkins (`Jenkinsfile`, secret hygiene, Shared Libraries)** · **Fastlane vs Gradle Play Publisher** · Play App Signing · **Play Vitals auto-halt** |
| 17 | [Testing Strategy](17-testing.md) | Fakes over mocks · coroutine/Flow testing & Turbine · **Robolectric shadows** · Espresso's idling model · Compose semantics testing · Hilt tests · MockWebServer · Room migration tests · **screenshot testing** · Maestro · managed devices |
| 24 | [Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md) | Binary vs source compatibility · `explicitApi` · **the built-in ABI check (`abiValidation`)** · **AAR anatomy & consumer ProGuard rules** · **`maven-publish`, POM, signing, Sonatype Central Portal** · KMP publishing · shipping lint rules |
| 25 | [Best Practices & Design Process](25-best-practices-and-design-process.md) | The master checklist · **designing an app / a feature / a library** · design-doc & ADR templates · Android-specific code-review checklist · quality gates · staged rollout · team conventions |
| 31 | [A/B Testing & Experimentation](31-ab-testing-and-experimentation.md) | One checkout test from idea to written decision · hypothesis, guardrails and the decision rule · **deterministic bucketing in Kotlin** · **statistics from zero**: confidence intervals, p-values, sample size · exposure logging, first launch and process death · Firebase A/B Testing · sample ratio mismatch and peeking · CUPED, consent and dark patterns |

### Security, identity & services
| # | Chapter | What's inside |
|---|---------|---------------|
| 18 | [Security & Privacy](18-security-and-privacy.md) | UID/SELinux sandbox · **runtime permissions & the rationale truth table** · location & background-location policy · Keystore & StrongBox · network security config & pinning · **the vulnerability catalogue** · Play Integrity · privacy rules & data safety |
| 23 | [Authentication & Identity](23-authentication-and-identity.md) | One user followed from sign-in to sign-out · OAuth2 + **PKCE** · **Credential Manager** · **passkeys/WebAuthn** · Sign in with Google · **BiometricPrompt + `CryptoObject`** · token storage · **the concurrent-401 refresh stampede** · logout & revocation · **account recovery** |
| 20 | [Firebase & Google Play Services](20-firebase-and-play-services.md) | GMS as the fragmentation answer · BOM & init cost · Analytics/GA4 · Crashlytics · Performance · **Remote Config** · **FCM notification vs data messages** · Firestore rules · **Play Billing & server verification** · In-App Review/Updates |

### Media, native, graphics & breadth
| # | Chapter | What's inside |
|---|---------|---------------|
| 28 | [Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) | **`MediaPlayer` state-machine hazards vs `SoundPool` vs Jetpack `Media3` (`ExoPlayer`)** · Main-Looper invariant & `PlaybackThread` · **`LoadControl` watermarks & Reels/TikTok `SimpleCache` preloading** · **`SurfaceView` vs `TextureView` & Compose `PlayerSurface`** · **`MediaSessionService` & `AudioFocus`** · HLS/DASH ABR · **Widevine `L1`/`L3` DRM** · Media3 `Transformer` |
| 29 | [NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) | JNI cost model & zero-copy `DirectByteBuffer` · **`JavaVM*` vs thread-local `JNIEnv*`** · the common JNI traps (local references, `FindClass`, pending exceptions, R8 `@Keep`) · **16 KB page support, which Play requires of 64-bit apps targeting API 35+** · CMake, Prefab, ABI splits & Rust (`jni-rs`/`UniFFI`) · **symbolizing `SIGSEGV` tombstones, HWASan & GWP-ASan** |
| 30 | [Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md) | **`RenderNode` display lists, `graphicsLayer` & `drawWithCache`** · **AGSL `RuntimeShader` at 120 Hz** · **CameraX `ImageProxy` ring-buffer starvation & `YUV_420_888` strides** · **BLE GATT single-in-flight queue, `CompanionDeviceManager` & `status = 133`** · **NFC `NDEF` & `HostApduService` (HCE)** · sensor FIFO batching |
| 21 | [The Library Ecosystem](21-library-ecosystem.md) | One library from idea to removal · **how to evaluate a library** · category decision tables · **CameraX** · **Media3/ExoPlayer** · Apollo GraphQL · Accompanist's graduation · RxJava migration · Arrow · supply-chain hygiene · starter stacks |
| 22 | [KMP, Form Factors & On-Device AI](22-kmp-and-beyond.md) | One feature on two phones · **Kotlin Multiplatform** & `expect`/`actual` · Compose Multiplatform · large screens & foldables · Wear/TV/Auto/XR · **Glance widgets & the RemoteViews process boundary** · Gemini Nano · ML Kit · LiteRT |
| 26 | [Cheatsheet & Interview Bank](26-cheatsheet-and-interview.md) | One-line summaries · decision tables · commonly-confused pairs · a graded question bank with model answers |

---

## 🔎 Topic index

Each link opens the section about that topic.

### Kotlin and the standard library
[Classes & interfaces](01-kotlin-language-deep-dive.md#classes-interfaces-and-visibility) ·
[Null safety](01-kotlin-language-deep-dive.md#null-safety-and-platform-types) ·
[`data class`](01-kotlin-language-deep-dive.md#data-class-and-data-object) ·
[`sealed` & `enum`](01-kotlin-language-deep-dive.md#sealed-class-vs-sealed-interface-vs-enum) ·
[Extensions](01-kotlin-language-deep-dive.md#extension-functions-and-properties) ·
[Lambdas & `fun interface`](01-kotlin-language-deep-dive.md#function-types-sam-conversion-fun-interface-and-invoke) ·
[Scope functions](01-kotlin-language-deep-dive.md#scope-functions) ·
[Exceptions](01-kotlin-language-deep-dive.md#exceptions-result-and-runcatching) ·
[Generics & variance](01-kotlin-language-deep-dive.md#generics-variance-star-projection-erasure-and-reified) ·
[Delegation & `lazy`](01-kotlin-language-deep-dive.md#delegation) ·
[`inline` & `reified`](01-kotlin-language-deep-dive.md#inline-noinline-crossinline-and-reified) ·
[Value classes](01-kotlin-language-deep-dive.md#value-class-and-jvminline-boxing-rules) ·
[K2, KSP & bytecode](01-kotlin-language-deep-dive.md#compilation-model-k2fir-ir-bytecode-ksp2-and-kapt) ·
[Java interop](01-kotlin-language-deep-dive.md#java-interop) ·
[Context parameters](01-kotlin-language-deep-dive.md#context-parameters) ·
[Collections](02-kotlin-stdlib-and-apis.md#collections-read-only-vs-immutable) ·
[Sequences](02-kotlin-stdlib-and-apis.md#sequences) ·
[Strings & locale](02-kotlin-stdlib-and-apis.md#strings--text) ·
[Money & numbers](02-kotlin-stdlib-and-apis.md#numbers) ·
[Durations](02-kotlin-stdlib-and-apis.md#kotlintime-duration--timesource) ·
[Clocks](02-kotlin-stdlib-and-apis.md#the-three-android-clocks) ·
[Dates & time zones](02-kotlin-stdlib-and-apis.md#dates-javatime-desugaring--kotlinx-datetime) ·
[Files & Okio](02-kotlin-stdlib-and-apis.md#io-kotlinio-closeable--okio) ·
[Atomics & memory model](02-kotlin-stdlib-and-apis.md#concurrency-primitives--the-jmm)

### App model & components
[Activity](06-app-components-manifest-resources.md#activity--its-lifecycle) ·
[Application](06-app-components-manifest-resources.md#process-start--activitythread) ·
[App Startup](06-app-components-manifest-resources.md#app-startup-androidxstartup) ·
[BroadcastReceiver](06-app-components-manifest-resources.md#broadcastreceiver) ·
[ContentProvider](06-app-components-manifest-resources.md#contentprovider) ·
[Deep links & App Links](06-app-components-manifest-resources.md#deep-linking--app-links) ·
[Fragment](06-app-components-manifest-resources.md#fragment) ·
[Intent & IntentFilter](06-app-components-manifest-resources.md#intent--intent-resolution) ·
[Launch modes & tasks](06-app-components-manifest-resources.md#launch-modes--tasks) ·
[Localisation / i18n / RTL](06-app-components-manifest-resources.md#localisation--i18n) ·
[Manifest & merger](06-app-components-manifest-resources.md#the-manifest-line-by-line) ·
[Notifications](13-concurrency-and-background-work.md#notifications) ·
[PendingIntent](06-app-components-manifest-resources.md#pendingintent) ·
[Processes](06-app-components-manifest-resources.md#processes) ·
[Resources & qualifiers](06-app-components-manifest-resources.md#resources) ·
[Service & foreground services](06-app-components-manifest-resources.md#service)

### Lifecycle & state
[Configuration changes](07-lifecycle-viewmodel-navigation.md#configuration-changes) ·
[Lifecycle-aware components](07-lifecycle-viewmodel-navigation.md#lifecycle-aware-components) ·
[LiveData](07-lifecycle-viewmodel-navigation.md#livedata-) ·
[Navigation 3](07-lifecycle-viewmodel-navigation.md#navigation-3-) ·
[Predictive back](07-lifecycle-viewmodel-navigation.md#predictive-back) ·
[Process death](07-lifecycle-viewmodel-navigation.md#savedstatehandle--process-death) ·
[SavedStateHandle](07-lifecycle-viewmodel-navigation.md#savedstatehandle--process-death) ·
[ViewModel](07-lifecycle-viewmodel-navigation.md#viewmodel-internals)

### UI
[Accessibility](05-compose-ui-performance-and-adaptive.md#accessibility) ·
[Animation](05-compose-ui-performance-and-adaptive.md#animation) ·
[Compose internals](04-compose-internals-and-state.md#the-slottable) ·
[CompositionLocal](04-compose-internals-and-state.md#compositionlocal) ·
[Custom views](08-view-system-and-recyclerview.md#custom-views) ·
[DataBinding](08-view-system-and-recyclerview.md#data-binding-) ·
[Edge-to-edge & insets](05-compose-ui-performance-and-adaptive.md#edge-to-edge-mandatory-at-targetsdk-36) ·
[Epoxy](08-view-system-and-recyclerview.md#airbnb-epoxy-) ·
[Foldables & window size classes](05-compose-ui-performance-and-adaptive.md#adaptive--large-screens) ·
[Lottie](08-view-system-and-recyclerview.md#lottie-) ·
[Material 3](05-compose-ui-performance-and-adaptive.md#theming--material-3) ·
[Modifiers](04-compose-internals-and-state.md#modifiers) ·
[Recomposition & stability](04-compose-internals-and-state.md#stability--skipping) ·
[RecyclerView & DiffUtil](08-view-system-and-recyclerview.md#recyclerview-architecture) ·
[Snapshot state](04-compose-internals-and-state.md#the-snapshot-system) ·
[View measure/layout/draw](08-view-system-and-recyclerview.md#the-view--viewgroup-rendering-pipeline) ·
[ViewBinding](08-view-system-and-recyclerview.md#view-binding) ·
[Widgets & Glance](22-kmp-and-beyond.md#app-widgets--glance)

### Concurrency
[AlarmManager](13-concurrency-and-background-work.md#alarmmanager) ·
[Choreographer](13-concurrency-and-background-work.md#choreographer-and-frame-scheduling) ·
[Coroutines](03-coroutines-and-flow.md) ·
[Doze & standby buckets](13-concurrency-and-background-work.md#power-management--background-limits) ·
[Executors & thread pools](13-concurrency-and-background-work.md#executor--executorservice) ·
[Flow / StateFlow / SharedFlow](03-coroutines-and-flow.md#stateflow-sharedflow-livedata-and-events) ·
[Handler / Looper / MessageQueue](13-concurrency-and-background-work.md#handler) ·
[JobScheduler](13-concurrency-and-background-work.md#jobscheduler) ·
[Threads](13-concurrency-and-background-work.md#threads-on-android) ·
[WorkManager](13-concurrency-and-background-work.md#workmanager)

### Data & network
[Coil](12-networking-serialization-images.md#coil-3-) ·
[DataStore](11-data-and-persistence.md#datastore-) ·
[EncryptedSharedPreferences](11-data-and-persistence.md#encrypted-storage-) ·
[Firestore](11-data-and-persistence.md#firestore--cloud-data) ·
[Glide](12-networking-serialization-images.md#glide-picasso--fresco) ·
[Gson](12-networking-serialization-images.md#gson-) ·
[GraphQL / Apollo](21-library-ecosystem.md#apollo-graphql) ·
[Ktor](12-networking-serialization-images.md#ktor-client-) ·
[Moshi](12-networking-serialization-images.md#moshi-) ·
[OkHttp](12-networking-serialization-images.md#okhttp-architecture) ·
[Paging 3](11-data-and-persistence.md#paging-3) ·
[Retrofit](12-networking-serialization-images.md#retrofit-internals) ·
[Room](11-data-and-persistence.md#room-architecture) ·
[Scoped storage](11-data-and-persistence.md#files--storage) ·
[SharedPreferences](11-data-and-persistence.md#sharedpreferences-) ·
[kotlinx.serialization](12-networking-serialization-images.md#kotlinxserialization-)

### Quality, CI/CD & tooling
[A/B testing](31-ab-testing-and-experimentation.md) ·
[A/B testing: sample size](31-ab-testing-and-experimentation.md#how-many-people-derive-it-once) ·
[A/B testing: exposure logging](31-ab-testing-and-experimentation.md#exposure-once-at-the-fork-the-same-in-both-arms) ·
[ANRs](15-crash-anr-and-observability.md#anrs) ·
[Baseline Profiles](14-performance-and-memory.md#baseline-profiles--startup-profiles) ·
[Benchmarking](14-performance-and-memory.md#benchmarking) ·
[Build cache & configuration cache](16-gradle-build-r8-delivery.md#the-build-cache) ·
[CI/CD pipelines](27-cicd-github-actions-jenkins-release.md) ·
[Crashlytics](15-crash-anr-and-observability.md#crash-reporting--crashlytics) ·
[Fastlane & Gradle Play Publisher](27-cicd-github-actions-jenkins-release.md#signing-fastlane-gradle-play-publisher--staged-release-trains) ·
[GitHub Actions & Merge Queues](27-cicd-github-actions-jenkins-release.md#github-actions-for-android--internals-workflows--matrix-sharding) ·
[Gradle Managed Devices (GMD)](27-cicd-github-actions-jenkins-release.md#github-actions-for-android--internals-workflows--matrix-sharding) ·
[Gradle plugins](16-gradle-build-r8-delivery.md#writing-gradle-plugins) ·
[HWASan & GWP-ASan](29-ndk-jni-native-and-16kb-pages.md#tombstones-posix-signals-hwasan--gwp-asan) ·
[Jenkins (`Jenkinsfile` & Shared Libraries)](27-cicd-github-actions-jenkins-release.md#jenkins-for-enterprise-android--controlleragent-architecture-declarative-jenkinsfile--shared-libraries) ·
[KAPT vs KSP](16-gradle-build-r8-delivery.md#kapt-vs-ksp) ·
[LeakCanary](14-performance-and-memory.md#leakcanary-internals) ·
[Lint / ktlint / detekt](16-gradle-build-r8-delivery.md#lint-ktlint--static-analysis) ·
[Memory leaks](14-performance-and-memory.md#memory-leaks--the-catalogue) ·
[Perfetto & tracing](14-performance-and-memory.md#tracing--profiling) ·
[ProGuard / R8](16-gradle-build-r8-delivery.md#r8-shrink-optimise-obfuscate-dex) ·
[Screenshot testing](17-testing.md#screenshot--snapshot-testing) ·
[Staged rollouts & Vitals halt](27-cicd-github-actions-jenkins-release.md#signing-fastlane-gradle-play-publisher--staged-release-trains) ·
[StrictMode](15-crash-anr-and-observability.md#strictmode) ·
[Timber](15-crash-anr-and-observability.md#logging--timber) ·
[Version catalogs](16-gradle-build-r8-delivery.md#version-catalogs)

### Media, native, graphics & hardware
[16 KB memory pages](29-ndk-jni-native-and-16kb-pages.md#16-kb-memory-page-architecture--migration) ·
[AGSL & `RuntimeShader`](30-graphics-shaders-camera-and-connectivity.md#compose-custom-graphics-rendernode-drawwithcache--agsl-shaders) ·
[AudioFocus](28-media-exoplayer-mediaplayer-pipeline.md#background-playback-mediasessionservice-mediacontroller--audio-focus) ·
[BLE & GATT queue](30-graphics-shaders-camera-and-connectivity.md#bluetooth-low-energy-ble--permissions-companiondevicemanager--the-gatt-command-queue-invariant) ·
[CameraX & `ImageProxy`](30-graphics-shaders-camera-and-connectivity.md#camerax--camera2-pipeline--lifecycles-imageproxy-backpressure--yuv_420_888-strides) ·
[ExoPlayer / Jetpack Media3](28-media-exoplayer-mediaplayer-pipeline.md#exoplayer-media3-internals--renderers-trackselector-loadcontrol--threading) ·
[HLS / DASH adaptive streaming](28-media-exoplayer-mediaplayer-pipeline.md#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer) ·
[Media3 `Transformer`](28-media-exoplayer-mediaplayer-pipeline.md#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer) ·
[`MediaPlayer` & `SoundPool`](28-media-exoplayer-mediaplayer-pipeline.md#legacy-mediaplayer-vs-jetpack-media3-exoplayer-vs-soundpool--aaudio) ·
[`MediaSessionService` & `MediaController`](28-media-exoplayer-mediaplayer-pipeline.md#background-playback-mediasessionservice-mediacontroller--audio-focus) ·
[NDK, JNI & CMake](29-ndk-jni-native-and-16kb-pages.md#jni-internals-javavm-jnienv-references-threads--r8) ·
[NFC (`NDEF` & Host Card Emulation)](30-graphics-shaders-camera-and-connectivity.md#nfc-ndef--host-card-emulation--high-rate-sensor-batching) ·
[`RenderNode` & `graphicsLayer`](30-graphics-shaders-camera-and-connectivity.md#compose-custom-graphics-rendernode-drawwithcache--agsl-shaders) ·
[`SurfaceView` vs `TextureView`](28-media-exoplayer-mediaplayer-pipeline.md#video-surfaces-compose-integration--short-form-video-feeds-reels-architecture) ·
[Tombstones & `SIGSEGV`](29-ndk-jni-native-and-16kb-pages.md#tombstones-posix-signals-hwasan--gwp-asan) ·
[Widevine DRM (`L1` / `L3`)](28-media-exoplayer-mediaplayer-pipeline.md#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer)

### Security, identity & delivery
[Account recovery](23-authentication-and-identity.md#account-recovery) ·
[App Bundles & splits](16-gradle-build-r8-delivery.md#app-bundles--split-delivery) ·
[Biometrics](23-authentication-and-identity.md#biometricprompt) ·
[Credential Manager](23-authentication-and-identity.md#credential-manager) ·
[FCM](20-firebase-and-play-services.md#cloud-messaging-fcm) ·
[Keystore](18-security-and-privacy.md#android-keystore) ·
[Location](18-security-and-privacy.md#location-precision-background-and-the-fused-provider) ·
[Maven publishing & AAR](24-library-design-and-publishing.md#maven-publishing-end-to-end) ·
[OAuth2 & PKCE](23-authentication-and-identity.md#pkce-mechanics) ·
[Passkeys](23-authentication-and-identity.md#passkeys-webauthn-and-fido2) ·
[Permissions](18-security-and-privacy.md#runtime-permissions) ·
[Play App Signing & upload keys](27-cicd-github-actions-jenkins-release.md#signing-fastlane-gradle-play-publisher--staged-release-trains) ·
[Play Billing](20-firebase-and-play-services.md#play-billing) ·
[Play Integrity](18-security-and-privacy.md#anti-tamper--integrity) ·
[Remote Config](20-firebase-and-play-services.md#remote-config)

---

## 📐 Version baseline

Checked in **December 2026**: Android 17 (API 37), Kotlin 2.5.0, Android Gradle Plugin 9.5.3. New phone apps and updates on Google Play must target API 36 or higher. [The introduction](00-introduction.md#version-baseline-for-this-guide) has the full list, the platform changes that break existing apps, and links to the sources. A chapter that was checked against another version says so.

---

## 🏷️ Honesty tags used throughout

| Tag | Meaning |
|---|---|
| ✅ **Canonical** | Accurate as it stands |
| 🟡 **Approximate** | The idea is right; details differ |
| 🔵 **Historical / legacy** | Used to be normal; you will meet it in older code |
| 🔴 **Deprecated / harmful** | Shown so that you recognise and remove it |
| 🧪 **Experimental** | May change; do not build a product on it |
| 🟢 **Do this** | The usual recommendation today |
| 🟠 **Depends** | A real trade-off; both sides explained |
| 🔺 **Rarely correct** | There is a narrow case for it, and yours is probably not it |

---

## ⚠️ A caveat about this guide

Version numbers and "use this today" advice go out of date first. Explanations of how things work last longer. If they disagree with [developer.android.com](https://developer.android.com), the [AndroidX release notes](https://developer.android.com/jetpack/androidx/versions/all-channel) or [kotlinlang.org](https://kotlinlang.org/docs/home.html), believe those.

## 📄 License

Licensed under the [MIT License](LICENSE).
