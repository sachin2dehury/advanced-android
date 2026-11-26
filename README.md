# 🤖 Advanced Android — The Deep Guide (Kotlin · Compose · Platform)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A **beginner-accessible, staff-depth, internals-first** guide to Android engineering. This is the advanced
sibling of [`android-design-patterns`](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md): where that
guide teaches *how to structure code*, this one teaches **how the platform actually works,
why every API is shaped the way it is, and what breaks at scale**—starting every chapter with a **60-second beginner mental model and everyday analogy** before diving into bytecode, runtime mechanics, and production state traces.

> **Every major topic answers the same 11 questions** (plus 🌍 real-world analogies and 🔍 step-by-step dry-run traces on core mechanisms): one-line summary · the problem it
> solves · **why it was designed this way (forcing constraint & invariant)** · **🏗️ how it works internally** · 💻 concrete example ·
> ⚠️ caveats · 🧠 misconceptions · ✅❌ pros & cons · 🎯 when to use / avoid ·
> 🔍 how to observe it with a tool · 📚 official references.

> **New here? Start with [00 · Introduction](00-introduction.md)** — it gives you the Plain-English Jargon Translator and the one
> mental model ("the five forces") that makes the other 30 chapters derivable rather than
> memorisable.

---

## 🧭 Choose Your Path (Start in 2 Minutes)

| Who you are / What you want right now | Start here | Recommended follow-up track |
|---|---|---|
| 🌱 **New to Android internals** (*"Explain how Android works without drowning me in jargon"*) | [00 · Introduction & Jargon Translator](00-introduction.md#beginner-quick-start--plain-english-jargon-translator) | `00 → 01 → 03 → 04 → 06 → 07 → 09 → 11 → 12` (read each chapter's **🌱 Beginner Mental Model** first) |
| 🛠️ **Building a new production app from scratch** (*"Give me the right defaults & architecture"*) | [25 · Best Practices & Design Process](25-best-practices-and-design-process.md) | `25 → 09 → 10 → 11 → 12 → 05 → 17 → 27` |
| 🚀 **Automating CI/CD, GitHub Actions, Jenkins & releases** (*"Set up fast PR gates & safe Play rollouts"*) | [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) | `27 → 16 → 17 → 15 → 24` |
| 🎬 **Building video/audio, CameraX, shaders, BLE or NDK apps** (*"Master ExoPlayer, MediaPlayer, GPU & native 16 KB pages"*) | [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) | `28 → 30 → 29 → 14 → 13` |
| ⚡ **Debugging jank, slow startup, or ANRs** (*"My app stutters or crashes in Play Vitals"*) | [14 · Performance, Memory & Leaks](14-performance-and-memory.md) | `14 → 15 → 04 → 05 → 13 → 16` |
| 🎤 **Preparing for Senior / Staff interviews** (*"I need crisp mental models, trade-offs & dry runs"*) | [26 · Cheatsheet & Interview Bank](26-cheatsheet-and-interview.md) | `00 → 01 → 03 → 04 → 07 → 09 → 14 → 19 → 27 → 28 → 26` |

---

## 🗺️ How the 31 Chapters Fit Together

```mermaid
flowchart TD
    F["1. Foundations & Kotlin<br/>00 Intro · 01 Kotlin · 02 Stdlib · 03 Coroutines & Flow"] --> UI["2. UI & Lifecycle<br/>04 Compose Runtime · 05 Compose UI · 06 Components · 07 Lifecycle/Nav · 08 Views"]
    UI --> ARCH["3. Architecture & Data<br/>09 Modularization · 10 DI/Hilt · 11 Room/DataStore · 12 Network/Images"]
    ARCH --> RT["4. Runtime, OS & Native<br/>13 Background/Looper · 14 Perf/Memory · 15 ANR/Crashes · 19 OS/Binder/ART · 29 NDK/JNI/16KB"]
    RT --> MEDIA["5. Media, Graphics & Hardware<br/>28 Media3/ExoPlayer/MediaPlayer · 30 AGSL Shaders/CameraX/BLE/NFC · 22 KMP/Glance/AI"]
    MEDIA --> ENG["6. Build, CI/CD, Testing & Security<br/>16 Gradle/R8 · 27 CI/CD/Actions/Jenkins · 17 Testing · 18 Security · 20 Firebase · 21 Libraries · 23 Auth · 24 Publishing"]
    ENG --> MASTERY["7. Synthesis & Interview Mastery<br/>25 Design Process & Checklists · 26 Cheatsheet & Interview Bank"]
```

---

## 📐 Version baseline

Verified **August 2026**. See [00 · Introduction](00-introduction.md#version-baseline-for-this-guide) for the full table.

| | |
|---|---|
| **Platform** | Android 17 · **API 37** (`CINNAMON_BUN`) · previous: Android 16 · API 36 (`BAKLAVA`) |
| **Play `targetSdk` floor** | **API 36+** for new apps & updates (since 31 Aug 2026) |
| **Build** | **AGP 9.3** · **Kotlin 2.4.10** (K2) · **KSP2** (KAPT is legacy) |
| **UI** | Compose via **BOM** (compiler ships with Kotlin) · **Navigation 3** stable |
| **Enforced** | Edge-to-edge · predictive back · 16 KB pages · adaptive layouts on `sw≥600dp` |

---

## 📚 The 31 chapters

### Foundations
| # | Chapter | What's inside |
|---|---------|---------------|
| 00 | [Introduction](00-introduction.md) | The five forces that shaped every Android API · version baseline · how to verify any claim |
| 01 | [Kotlin Language Deep Dive](01-kotlin-language-deep-dive.md) | K2/bytecode · null-safety internals · variance & erasure · `inline`/`reified` · value classes & boxing rules · delegation · **extensions are static** · contracts · annotation use-site targets · interop |
| 02 | [Kotlin Stdlib & Everyday APIs](02-kotlin-stdlib-and-apis.md) | Read-only ≠ immutable · operator allocation costs · sequences · `ArrayMap`/`SparseArray` · `Result` traps · `kotlin.time` vs `SystemClock` · desugared `java.time` · Okio |
| 03 | [Coroutines & Flow](03-coroutines-and-flow.md) | CPS state machines · `Job` lifecycle · structured concurrency · cooperative cancellation · dispatchers · cold vs hot · `StateFlow`/`SharedFlow`/`Channel` · `WhileSubscribed(5_000)` · testing |

### UI
| # | Chapter | What's inside |
|---|---------|---------------|
| 04 | [Compose Internals & State](04-compose-internals-and-state.md) | The `Composer` & `$changed` bitmasks · the **gap-buffer `SlotTable`** · the snapshot MVCC system · `derivedStateOf` · side effects · stability & strong skipping · the three phases · `Modifier.Node` |
| 05 | [Compose UI, Performance & Adaptive](05-compose-ui-performance-and-adaptive.md) | Recomposition debugging · compiler metrics · lazy layouts · animation · gestures · Material 3 · **edge-to-edge** · **predictive back** · window size classes · foldables · accessibility |
| 08 | [The Classic View System & RecyclerView](08-view-system-and-recyclerview.md) | `MeasureSpec` & double-taxation · touch dispatch · custom views · ViewBinding/DataBinding · **RecyclerView's 4-level cache** · `DiffUtil` · Epoxy · Lottie · Compose interop |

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
| 11 | [Data & Persistence](11-data-and-persistence.md) | SharedPreferences ANRs · **DataStore** · **Room internals & `InvalidationTracker` triggers** · migrations & `MigrationTestHelper` · WAL · Paging 3 · scoped storage · Firestore modelling · sync |
| 12 | [Networking, Serialization & Images](12-networking-serialization-images.md) | **OkHttp interceptor chain & connection pool** · Retrofit's dynamic proxy · Ktor · kotlinx.serialization vs Moshi vs **Gson's null hole** · **Coil vs Glide** · bitmap memory · Chucker · connectivity |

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
| 24 | [Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md) | Binary vs source compatibility · `explicitApi` · **`binary-compatibility-validator`** · **AAR anatomy & consumer ProGuard rules** · **`maven-publish`, POM, signing, Sonatype Central Portal** · KMP publishing · shipping lint rules |
| 25 | [Best Practices & Design Process](25-best-practices-and-design-process.md) | The master checklist · **designing an app / a feature / a library** · design-doc & ADR templates · Android-specific code-review checklist · quality gates · staged rollout · team conventions |

### Security, identity & services
| # | Chapter | What's inside |
|---|---------|---------------|
| 18 | [Security & Privacy](18-security-and-privacy.md) | UID/SELinux sandbox · **runtime permissions & the rationale truth table** · location & background-location policy · Keystore & StrongBox · network security config & pinning · **the vulnerability catalogue** · Play Integrity · Privacy Sandbox · data safety |
| 23 | [Authentication & Identity](23-authentication-and-identity.md) | OAuth2 + **PKCE** · **Credential Manager** · **passkeys/WebAuthn** · Sign in with Google · **BiometricPrompt + `CryptoObject`** · token storage · **the concurrent-401 refresh stampede** · logout & revocation |
| 20 | [Firebase & Google Play Services](20-firebase-and-play-services.md) | GMS as the fragmentation answer · BOM & init cost · Analytics/GA4 · Crashlytics · Performance · **Remote Config** · **FCM notification vs data messages** · Firestore rules · **Play Billing & server verification** · In-App Review/Updates |

### Media, native, graphics & breadth
| # | Chapter | What's inside |
|---|---------|---------------|
| 28 | [Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) | **`MediaPlayer` state-machine hazards vs `SoundPool` vs Jetpack `Media3` (`ExoPlayer`)** · Main-Looper invariant & `PlaybackThread` · **`LoadControl` watermarks & Reels/TikTok `SimpleCache` preloading** · **`SurfaceView` vs `TextureView` & Compose `PlayerSurface`** · **`MediaSessionService` & `AudioFocus`** · HLS/DASH ABR · **Widevine `L1`/`L3` DRM** · Media3 `Transformer` |
| 29 | [NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) | JNI cost model & zero-copy `DirectByteBuffer` · **`JavaVM*` vs thread-local `JNIEnv*`** · the 5 JNI traps (512-ref overflow, `FindClass`, pending exceptions, R8 `@Keep`) · **mandatory 16 KB ELF & zipalign migration (`targetSdk 36+`)** · CMake, Prefab, ABI splits & Rust (`jni-rs`/`UniFFI`) · **symbolizing `SIGSEGV` tombstones, HWASan & GWP-ASan** |
| 30 | [Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md) | **`RenderNode` display lists, `graphicsLayer` & `drawWithCache`** · **AGSL `RuntimeShader` at 120 Hz** · **CameraX `ImageProxy` ring-buffer starvation & `YUV_420_888` strides** · **BLE GATT single-in-flight queue, `CompanionDeviceManager` & `status = 133`** · **NFC `NDEF` & `HostApduService` (HCE)** · sensor FIFO batching |
| 21 | [The Library Ecosystem](21-library-ecosystem.md) | **How to evaluate a library** · category decision tables · **CameraX** · **Media3/ExoPlayer** · Apollo GraphQL · Accompanist's graduation · RxJava migration · Arrow · supply-chain hygiene · starter stacks |
| 22 | [KMP, Form Factors & On-Device AI](22-kmp-and-beyond.md) | **Kotlin Multiplatform** & `expect`/`actual` · Compose Multiplatform · large screens & foldables · Wear/TV/Auto/XR · **Glance widgets & the RemoteViews process boundary** · Gemini Nano · ML Kit · LiteRT |
| 26 | [Cheatsheet & Interview Bank](26-cheatsheet-and-interview.md) | One-line summaries · decision tables · commonly-confused pairs · a graded question bank with model answers |

---

## 🗺️ Reading paths

| Your goal | Path |
|---|---|
| **Interview prep (senior/staff)** | 00 → 01 → 03 → 04 → 07 → 09 → 14 → 19 → 27 → 28 → 26 |
| **Make an existing app faster** | 14 → 05 → 04 → 16 → 13 → 29 |
| **Modernise a legacy View/RxJava app** | 08 → 03 → 04 → 09 → 07 → 16 |
| **Build a new app correctly** | 25 → 09 → 10 → 11 → 12 → 05 → 17 → 27 |
| **Understand the OS & native layer** | 19 → 29 → 06 → 13 → 14 → 18 |
| **Automate CI/CD, GitHub Actions, Jenkins & Play releases** | 27 → 16 → 17 → 15 → 20 → 24 |
| **Build video/audio streaming & media pipelines** | 28 → 13 → 14 → 12 → 30 |
| **Build CameraX, custom shaders, BLE or NFC features** | 30 → 29 → 14 → 18 |
| **Choose libraries** | 21 → then the matching deep-dive chapter |
| **Pure Kotlin mastery** | 01 → 02 → 03 |
| **Publish a library / SDK** | 24 → 09 → 16 → 17 → 27 |
| **Design a feature or app from scratch** | 25 → 09 → 06 → 07 → 17 |
| **Harden security & auth** | 18 → 23 → 16 → 19 → 27 |

---

## 🔎 Topic index

Jump straight to what you're looking for.

### App model & components
[Activity](06-app-components-manifest-resources.md) ·
[Application](06-app-components-manifest-resources.md) ·
[App Startup](06-app-components-manifest-resources.md) ·
[BroadcastReceiver](06-app-components-manifest-resources.md) ·
[ContentProvider](06-app-components-manifest-resources.md) ·
[Deep links & App Links](06-app-components-manifest-resources.md) ·
[Fragment](06-app-components-manifest-resources.md) ·
[Intent & IntentFilter](06-app-components-manifest-resources.md) ·
[Launch modes & tasks](06-app-components-manifest-resources.md) ·
[Localisation / i18n / RTL](06-app-components-manifest-resources.md) ·
[Manifest & merger](06-app-components-manifest-resources.md) ·
[Notifications](13-concurrency-and-background-work.md) ·
[PendingIntent](06-app-components-manifest-resources.md) ·
[Processes](06-app-components-manifest-resources.md) ·
[Resources & qualifiers](06-app-components-manifest-resources.md) ·
[Service & foreground services](06-app-components-manifest-resources.md)

### Lifecycle & state
[Configuration changes](07-lifecycle-viewmodel-navigation.md) ·
[Lifecycle-aware components](07-lifecycle-viewmodel-navigation.md) ·
[LiveData](07-lifecycle-viewmodel-navigation.md) ·
[Navigation 3](07-lifecycle-viewmodel-navigation.md) ·
[Predictive back](07-lifecycle-viewmodel-navigation.md) ·
[Process death](07-lifecycle-viewmodel-navigation.md) ·
[SavedStateHandle](07-lifecycle-viewmodel-navigation.md) ·
[ViewModel](07-lifecycle-viewmodel-navigation.md)

### UI
[Accessibility](05-compose-ui-performance-and-adaptive.md) ·
[Animation](05-compose-ui-performance-and-adaptive.md) ·
[Compose internals](04-compose-internals-and-state.md) ·
[CompositionLocal](04-compose-internals-and-state.md) ·
[Custom views](08-view-system-and-recyclerview.md) ·
[DataBinding](08-view-system-and-recyclerview.md) ·
[Edge-to-edge & insets](05-compose-ui-performance-and-adaptive.md) ·
[Epoxy](08-view-system-and-recyclerview.md) ·
[Foldables & window size classes](05-compose-ui-performance-and-adaptive.md) ·
[Lottie](08-view-system-and-recyclerview.md) ·
[Material 3](05-compose-ui-performance-and-adaptive.md) ·
[Modifiers](04-compose-internals-and-state.md) ·
[Recomposition & stability](04-compose-internals-and-state.md) ·
[RecyclerView & DiffUtil](08-view-system-and-recyclerview.md) ·
[Snapshot state](04-compose-internals-and-state.md) ·
[View measure/layout/draw](08-view-system-and-recyclerview.md) ·
[ViewBinding](08-view-system-and-recyclerview.md) ·
[Widgets & Glance](22-kmp-and-beyond.md)

### Concurrency
[AlarmManager](13-concurrency-and-background-work.md) ·
[Choreographer](13-concurrency-and-background-work.md) ·
[Coroutines](03-coroutines-and-flow.md) ·
[Doze & standby buckets](13-concurrency-and-background-work.md) ·
[Executors & thread pools](13-concurrency-and-background-work.md) ·
[Flow / StateFlow / SharedFlow](03-coroutines-and-flow.md) ·
[Handler / Looper / MessageQueue](13-concurrency-and-background-work.md) ·
[JobScheduler](13-concurrency-and-background-work.md) ·
[Threads](13-concurrency-and-background-work.md) ·
[WorkManager](13-concurrency-and-background-work.md)

### Data & network
[Coil](12-networking-serialization-images.md) ·
[DataStore](11-data-and-persistence.md) ·
[EncryptedSharedPreferences](11-data-and-persistence.md) ·
[Firestore](11-data-and-persistence.md) ·
[Glide](12-networking-serialization-images.md) ·
[Gson](12-networking-serialization-images.md) ·
[GraphQL / Apollo](21-library-ecosystem.md) ·
[Ktor](12-networking-serialization-images.md) ·
[Moshi](12-networking-serialization-images.md) ·
[OkHttp](12-networking-serialization-images.md) ·
[Paging 3](11-data-and-persistence.md) ·
[Retrofit](12-networking-serialization-images.md) ·
[Room](11-data-and-persistence.md) ·
[Scoped storage](11-data-and-persistence.md) ·
[SharedPreferences](11-data-and-persistence.md) ·
[kotlinx.serialization](12-networking-serialization-images.md)

### Quality, CI/CD & tooling
[ANRs](15-crash-anr-and-observability.md) ·
[Baseline Profiles](14-performance-and-memory.md) ·
[Benchmarking](14-performance-and-memory.md) ·
[Build cache & configuration cache](16-gradle-build-r8-delivery.md) ·
[CI/CD pipelines](27-cicd-github-actions-jenkins-release.md) ·
[Crashlytics](15-crash-anr-and-observability.md) ·
[Fastlane & Gradle Play Publisher](27-cicd-github-actions-jenkins-release.md) ·
[GitHub Actions & Merge Queues](27-cicd-github-actions-jenkins-release.md) ·
[Gradle Managed Devices (GMD)](27-cicd-github-actions-jenkins-release.md) ·
[Gradle plugins](16-gradle-build-r8-delivery.md) ·
[HWASan & GWP-ASan](29-ndk-jni-native-and-16kb-pages.md) ·
[Jenkins (`Jenkinsfile` & Shared Libraries)](27-cicd-github-actions-jenkins-release.md) ·
[KAPT vs KSP](16-gradle-build-r8-delivery.md) ·
[LeakCanary](14-performance-and-memory.md) ·
[Lint / ktlint / detekt](16-gradle-build-r8-delivery.md) ·
[Memory leaks](14-performance-and-memory.md) ·
[Perfetto & tracing](14-performance-and-memory.md) ·
[ProGuard / R8](16-gradle-build-r8-delivery.md) ·
[Screenshot testing](17-testing.md) ·
[Staged rollouts & Vitals halt](27-cicd-github-actions-jenkins-release.md) ·
[StrictMode](15-crash-anr-and-observability.md) ·
[Timber](15-crash-anr-and-observability.md) ·
[Version catalogs](16-gradle-build-r8-delivery.md)

### Media, native, graphics & hardware
[16 KB memory pages](29-ndk-jni-native-and-16kb-pages.md) ·
[AGSL & `RuntimeShader`](30-graphics-shaders-camera-and-connectivity.md) ·
[AudioFocus](28-media-exoplayer-mediaplayer-pipeline.md) ·
[BLE & GATT queue](30-graphics-shaders-camera-and-connectivity.md) ·
[CameraX & `ImageProxy`](30-graphics-shaders-camera-and-connectivity.md) ·
[ExoPlayer / Jetpack Media3](28-media-exoplayer-mediaplayer-pipeline.md) ·
[HLS / DASH adaptive streaming](28-media-exoplayer-mediaplayer-pipeline.md) ·
[Media3 `Transformer`](28-media-exoplayer-mediaplayer-pipeline.md) ·
[`MediaPlayer` & `SoundPool`](28-media-exoplayer-mediaplayer-pipeline.md) ·
[`MediaSessionService` & `MediaController`](28-media-exoplayer-mediaplayer-pipeline.md) ·
[NDK, JNI & CMake](29-ndk-jni-native-and-16kb-pages.md) ·
[NFC (`NDEF` & Host Card Emulation)](30-graphics-shaders-camera-and-connectivity.md) ·
[`RenderNode` & `graphicsLayer`](30-graphics-shaders-camera-and-connectivity.md) ·
[`SurfaceView` vs `TextureView`](28-media-exoplayer-mediaplayer-pipeline.md) ·
[Tombstones & `SIGSEGV`](29-ndk-jni-native-and-16kb-pages.md) ·
[Widevine DRM (`L1` / `L3`)](28-media-exoplayer-mediaplayer-pipeline.md)

### Security, identity & delivery
[App Bundles & splits](16-gradle-build-r8-delivery.md) ·
[Biometrics](23-authentication-and-identity.md) ·
[Credential Manager](23-authentication-and-identity.md) ·
[FCM](20-firebase-and-play-services.md) ·
[Keystore](18-security-and-privacy.md) ·
[Location](18-security-and-privacy.md) ·
[Maven publishing & AAR](24-library-design-and-publishing.md) ·
[OAuth2 & PKCE](23-authentication-and-identity.md) ·
[Passkeys](23-authentication-and-identity.md) ·
[Permissions](18-security-and-privacy.md) ·
[Play App Signing & upload keys](27-cicd-github-actions-jenkins-release.md) ·
[Play Billing](20-firebase-and-play-services.md) ·
[Play Integrity](18-security-and-privacy.md) ·
[Remote Config](20-firebase-and-play-services.md)

---

## 🏷️ Honesty tags used throughout

| Tag | Meaning |
|---|---|
| ✅ **Canonical** | Genuinely, textbook this thing — safe to cite |
| 🟡 **Approximate** | Shape is right, implementation deviates |
| 🔵 **Historical / legacy** | Was true; know it for legacy code and interviews |
| 🔴 **Deprecated / anti-pattern** | Shown so you recognise and remove it |
| 🧪 **Experimental** | API may change — don't bet a product on it |
| 🟢 **Do this** | Current Google-recommended default |
| 🟠 **Depends** | A legitimate trade-off; both sides explained |
| 🔺 **Rarely correct** | There is a narrow valid case and you're probably not in it |

---

## ⚠️ A caveat about this guide

Version numbers and "current recommendation" claims rot fastest. Concepts, internals, and
trade-offs are durable. When they conflict, trust
[developer.android.com](https://developer.android.com),
[AndroidX release notes](https://developer.android.com/jetpack/androidx/versions/all-channel),
and [kotlinlang.org](https://kotlinlang.org/docs/home.html).

**Related guide:** [Design Patterns for Android Developers](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md) — OOP, SOLID, and the full GoF catalogue with Android examples.

## 📄 License

Licensed under the [MIT License](LICENSE).
